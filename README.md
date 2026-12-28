# russh-ffi

[russh](https://github.com/warp-tech/russh)（本專案使用
[cybernhl/russh](https://github.com/cybernhl/russh) fork，已同步 upstream
v0.67.1）的 FFI 橋接層：把 russh 的 async SSH client 包成

- **JNI**（JVM / Android，`RusshNative`），以及
- **C ABI**（`cb_russh_*`，見 [`include/cb_russh.h`](include/cb_russh.h)，
  給 Kotlin/Native cinterop / iOS staticlib 用，iOS 不能 JNI）

兩條路共用同一份 connect/auth/channel 邏輯與 callback 形狀
（`src/lib.rs` 的 `Callbacks` trait），行為一致。主要消費者是
[connectcmpbot_rust](https://github.com/cybernhl/connectcmpbot_rust)
（ConnectBot 的 Compose/KMP terminal UI + 可插拔 SSH 引擎）的
`shared-communication` 模組 `RusshTransport`；本 crate 2026-12-28 自該
repo 抽出獨立維護（來源 master `3e18fdc`，版號 0.A.D 時的狀態）。

## 功能

對齊 ConnectBot 原生 cbssh/sshlib 的 capability 聯集，目前接通
**共通 26 項、Desktop 28 項**（cbssh 為 25 項）：

| 類別 | 功能 |
|---|---|
| 認證 | password、publickey（簽名外包，私鑰不進 Rust）、keyboard-interactive、OpenSSH certificate、外部 ssh-agent（Desktop：unix UDS / Windows named pipe・Pageant） |
| Host key | 驗證回呼（SHA-256 fingerprint）、host key certificate（opt-in 廣告，CA 信任由 app 判斷）、hostkeys extension 學習（prove 驗證通過才回報） |
| Channel | PTY shell、多 channel、exec、subsystem、env、signal、resize |
| 轉發 | local / remote port forwarding、SOCKS5 dynamic（TCP CONNECT）、Unix socket（direct-streamlocal + streamlocal-forward，Windows 無 UDS relay）、agent forwarding（identities/sign only）、X11（Desktop） |
| 連線 | jump host 多跳（上限 32，錯誤歸因第幾跳）、proxy 連出 SOCKS5 / HTTP CONNECT、IP version 位址族選擇、keepalive、rekey 門檻 |
| 演算法 | crypto preset 對照表（DEFAULT/FUTURE/FIPS/LEGACY，FIPS 僅清單符合、非認證模組）、演算法順序指定、壓縮 |
| 檔案 | SFTP（russh-sftp，handle 制 request/response） |

### 未支援（明確回報，不假裝成功）

- **FIDO2 / PIV**：需實體金鑰，簽名外包形狀不含 sk flags/counter 與 PIV 流程。
- **GSSAPI**：russh 只有 gssapi-with-mic 協定層，平台 Kerberos 機制未內建。
- **ed448**：russh 本體無此演算法（cbssh 有），指定會明確拋未知演算法。

## 支援平台

| 平台 | 產物 | 建置方式 |
|---|---|---|
| linux-x86_64 / linux-aarch64 | `librussh_ffi.so` | cargo-zigbuild（zig cc） |
| windows-x86_64 | `russh_ffi.dll` | llvm-mingw（zigbuild 的 dll 不 export JNI symbol，故 Windows 走 mingw） |
| macos-x86_64 / macos-aarch64 | `librussh_ffi.dylib` | cargo-zigbuild |
| Android arm64-v8a / x86_64 | `librussh_ffi.so` | cargo-zigbuild + NDK |
| iOS arm64 / simulator arm64 | `librussh_ffi.a`（staticlib，`--no-default-features` 關 jni） | cargo（macOS host） |

CI（`.github/workflows/build.yml`）在 Linux runner cross 產齊五個 JVM
target + Android 兩 ABI、檢查 JNI/C ABI symbol 真的 export、上傳
artifact；macOS runner 產 iOS staticlib 並驗證 symbol。Windows/macOS
真載入驗證在 connectcmpbot_rust 的 smoke-cross job 做。

## 建置

```sh
# 本機 host（JNI 版）
cargo build --release

# iOS staticlib（關 jni feature）
cargo build --release --target aarch64-apple-ios --no-default-features
cargo build --release --target aarch64-apple-ios-sim --no-default-features

# cross 五 target 需 zig + cargo-zigbuild，Windows 需 llvm-mingw，
# 完整指令見 .github/workflows/build.yml
```

russh 依賴釘在 cybernhl fork 的固定 rev，`default-features = false`
改 ring backend 逐項加回演算法（避免 aws-lc-rs 原生 C 建置的
cross compile 陷阱）。

## API 形狀

### C ABI（`cb_russh_*`）

入口 `cb_russh_connect` 阻塞到認證與 PTY shell channel 建立完成，
成功回 handle（>0），失敗回 -1 並把錯誤寫入 err buffer。之後以
handle 操作：`cb_russh_write` / `cb_russh_resize` / `cb_russh_close`，
多 channel 用 `cb_russh_open_channel` + `cb_russh_channel_*`
（exec/subsystem/env/signal/pty/shell/write/eof/close），轉發用
`cb_russh_forward_*`，SFTP 用 `cb_russh_open_sftp` +
`cb_russh_sftp_request`。完整簽名與參數約定見
[`include/cb_russh.h`](include/cb_russh.h) 檔頭註解。

### JNI

`idv.neo.communication.russh.RusshNative` 的 external 函數，形狀與
C ABI 對應（connect/write/resize/close/channel/forward/sftp 等），
callback 經 `SshCallbacks` 介面回 Kotlin。

### Callback / prompt 流程

callback 在 Rust tokio thread 上同步呼叫，app 側以 runBlocking
橋接 suspend 介面：

- `verify_host_key`：回傳是否信任（app 做 known-hosts 比對與
  prompt UI；cert 時附 is_certificate，CA/validity/principal 由
  app 判斷，ffi 不代驗）。
- `password_needed` / `keyboard_interactive`：app 彈 prompt 或回
  已儲存密碼，寫入 out buffer，回 -1 表示放棄。
- `public_keys_needed` + `sign_request`：app 列出可用 key、
  簽名外包回 app 執行，**私鑰永遠不進 Rust**。
- `on_data` / `on_exit` / `on_closed` / `on_banner` /
  `on_auth_methods` / `on_connection_info` /
  `on_host_keys_updated`：事件通知。
- Agent forwarding 另有 `CbRusshAgentCallbacks`
  （identities/sign only，add/remove/lock/extension 回 agent failure）。

字串一律 NUL 結尾 UTF-8；需要回傳字串/bytes 的 callback 由 Rust
提供 out buffer，buffer 不足回 -1（不截斷密碼/簽名）。

## 如何被 connectcmpbot_rust 使用

connectcmpbot_rust CI 以 actions/checkout 釘版 tag 到 `russh-ffi/`，
JitPack before_install clone 釘版 tag，本機以 `-PrusshFfiDir=<path>`
指 checkout；Gradle 建置時 cross compile 五 target 進
JVM jar 的 `/native/<os>-<arch>/`、Android jniLibs 與 iOS
cinterop staticlib。版號字母遞增（0.0.A 起），已推 tag 不覆寫。

## Smoke server

`src/bin/russh_smoke_server.rs` 是 CI 真連線測試用的 SSH server
（password/publickey/cert/agent/hostkeys 等情境），
`cargo build --release --bin russh_smoke_server` 後以 port 為參數啟動。

## 授權

Apache-2.0（與 russh、ConnectBot 一致）。見 [LICENSE](LICENSE)。

<!-- CI ios capacity retrigger -->
