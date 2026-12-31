# Gate A 补件 1 · V1 字节计数口径说明与冻结规格勘误 · 2026-12-31

> 回应 GPT建议119：V1 冻结验收标准「normal_eof（bytes_upstream_to_client == size）」与实际测量不一致。**只做口径说明/勘误；不改代理代码、不改已封原始证据、不重跑 V0–V8。**

## 1. 原始观测（原样，未改）
- V1（clean rerun，隔离已应用；`02-evidence/V1-long-download.txt`、`02-evidence/V1-proxy.log`）：
  - curl：`http=200`，`size_download=2,513,528` B，`time_total=97.940271` s（>60），speed≈25,663 B/s（`--limit-rate 25k`）
  - `Content-Length=2,513,528`（与 size_download 相等）
  - proxy log：`CONNECT allowed` 22:46:25 → `normal_eof` 22:48:03，`duration_s=98.037`，`bytes_client_to_upstream=818`，`bytes_upstream_to_client=2,525,115`
- 差值：`2,525,115 − 2,513,528 = 11,587 B`（≈ **0.461%**）
- 旁证（V2b，同文件同参数）：`size_download=2,513,528`，`bytes_upstream_to_client=2,525,114`，差 11,586 B（≈0.461%，与 V1 同量级）

## 2. 两个指标不是同一口径（因此不应相等）
- **代理 `bytes_client_to_upstream` / `bytes_upstream_to_client`**：代理 `recv()` 在 **TCP socket** 上读到的**加密字节量**（TLS 记录/分帧层 + HTTP/2 帧头等传输开销都在内；v1.1.3 docstring 已写明 "bytes RECEIVED from each side via recv(); received volume, not confirmed-delivered bytes"）。
- **curl `size_download` / `Content-Length`**：**解密后的 HTTP 响应体字节**。
- 2.5MB 响应体经 TLS 记录层（每记录 5B header + 16B AEAD tag）与 HTTP/2 分帧封装后，TCP 侧多出 ~0.46% 属正常；V1/V2b 两次差值一致（11,587 / 11,586 B）支持这是系统性的协议开销，不是字节丢失或重复。

## 3. 对冻结规格的正式解释 / 勘误
- 原句（`G3-专用代理副本-规格与验证计划-v1.1.7-20261231.md` V1 行）：「…日志 `normal_eof`（`bytes_upstream_to_client == size`）」
- **勘误**：括号内 `==` 关系为**口径表述错误**（TCP 接收字节 vs 解密后 HTTP body 字节，两者本不应相等）。
- **替代判据（同口径）——V1 通过条件**：
  1. `curl_rc == 0`；
  2. `size_download == Content-Length`（HTTP 响应体完整；本例 2,513,528 == 2,513,528）；
  3. `time_total > 60 s`（本例 97.94 s）；
  4. `new_connects == 1`（单 CONNECT，未断）；
  5. 代理日志出现 `normal_eof`，且 `duration_s ≈ time_total`（98.037 vs 97.94 s）。
  6. **代理字节计数仅作佐证**：`bytes_upstream_to_client ≥ size_download`（TCP 接收量 ≥ 解密 body），差额为 TLS/HTTP2 传输开销（本例 0.461%；V2b 同量级），**不得以「两者相等」为判据**，也不得改代理计数语义制造相等。
- 本勘误仅修正该验收判据的表述；代理 v1.1.3 源码/其 SHA（`de4e6357…481ae`）与已封证据（`02-evidence/` + `MANIFEST.sha256`）保持不变。

## 4. 结论
按第 3 节同口径判据，**V1 PASS**（原始数据已支持）；冻结规格该行以后以本勘误为准。
