# Gate A · 代理预检（V0–V8）· 执行摘要 · 2026-12-31

> **v1.1 补件（2026-12-31）**：仅修正预算监控证据引用路径（→ `03-attempt1-pre-isolation/00-budget-monitor-verify.txt`）；V1 字节计数口径见 `06-GateA-supplement-20261231/01-V1-measurement-erratum-20261231.md`。原件未改。

- **授权**：用户（Gate 0 PASS 之后）回复「**确认授权 Gate A 代理预检**」→ `G3-r2-代理预检授权文本-已授权-20261231.md`
- **依据**：G3 任务书 v1.1.8 FINAL §3.8 Gate A；规格 `G3-专用代理副本-规格与验证计划-v1.1.7-20261231.md`（V0–V8）
- **结果**：**V0–V8 全部 PASS**（在 §2.2 隔离复验 PASS 的环境下；见下「事件/偏离」）；证据目录 `ic27-tmp/g3-r2-20261231/00-precheck/proxy-v11/` + `MANIFEST.sha256`
- **预算监控（Gate A 步 1）**：核验 Gate 0 ② 启动的同一实例仍在运行——pid 18552，age 0.77s ≤10s；**未启动第二个监控实例**（`03-attempt1-pre-isolation/00-budget-monitor-verify.txt`）

## 启动隔离检查（§2.2，重跑前置）
- `00-startup-isolation-check.txt`：脚本 SHA（isolation `63eac81f…` MATCH；g3 proxy `de4e6357…` MATCH；g2 `abfaea7a…` / g1 `3b9982ed…` 未变）→ `g1c_apply_isolation.sh` apply_rc=0（GW=172.18.16.1 DEV=eth0）→ 六项复验 PASS（rule 100 `fwmark 0x1`→table 100；main 无默认路由；table 100 `default via 172.18.16.1`；IPv6 仅 fe80::/64；rp_filter 0/0）→ Docker 仍 masked/inactive、drop-in 目录不存在（重启后持久）。

## V0–V8 结果
| 步 | 结果 | 证据 |
|---|---|---|
| V0 | 部署 `/root/g3/g3_allowlist_proxy.py`：10,499 B / sha256 `de4e6357…481ae` MATCH；原 g2/g1 代理 SHA 未变；py_compile rc=0；`--idle-timeout` 传 0 / -1 / nan / inf / -inf 均 rc=2（argparse error 拒绝） | `V0-deploy-sha-argvalidate.txt` |
| V1 | >60s 单向 HTTPS 下载（curl `--limit-rate 25k` 保证时长）：rc=0；2,513,528 B == Content-Length；`time_total=97.94s` > 60；new_connects=1；proxy log：CONNECT allowed→`normal_eof`（duration 98.037s，bytes_upstream_to_client 2,525,115） | `V1-long-download.txt`、`V1-proxy.log`、`V1-headers.txt` |
| V2a | 18081 idle=5s：CONNECT 200 后两方向静默 → 5.01s 被关闭；日志 `idle_timeout_close` | `V2a-idle-close.txt`、`V2a-proxy.log` |
| V2b | 18082 idle=5s：单向下载 22.81s（>5s）完整成功（2,513,528==CL）；`normal_eof`；无 `idle_timeout_close` | `V2b-oneway-active.txt`、`V2b-proxy.log` |
| V2c | 18082 idle=30s：客户端 SO_LINGER RST → 日志 `relay_error`（`ConnectionResetError(104)` dir=client_to_upstream） | `V2c-relay-error.txt`、`V2c-proxy.log` |
| V3 | 4 探针全 403：example.com:443 / foo.cdn.alpinelinux.org:443 / cdn.alpinelinux.org:8443 / GET http://example.com/；日志含 `deny_not_allowlisted` + `deny_port` | `V3-allowlist-regression.txt`、`V3-proxy.log` |
| V4 | `proxy_start` 含 port/allow/idle_timeout:600.0；allowed/deny JSONL；conn_end 三类齐全（V1/V2b `normal_eof`、V2a `idle_timeout_close`、V2c `relay_error`）；payload 关键词 0 | `V4-log-format.txt` |
| V5 | `ss` 仅 127.0.0.1:18080；rule 100 / main 无默认 / table 100 default / IPv6 link-local / rp_filter 0/0；**直连 bypass 失败（curl rc=7）** | `V5-listen-bypass.txt` |
| V6 | g2→v113 语义 diff（`--strip-trailing-cr`）= 6 hunk，内容=预期改动集（docstring/import、idle_timeout 类属性、_cur_target×2、_relay 重写、argparse/proxy_start）；raw diff 1 hunk 系 g3 为 CRLF 227 行 / g2 为 LF 0 行所致（已说明）；包内 `g3_allowlist_proxy_v113.diff.txt` 为 v1.1.2→v1.1.3 增量 diff（3 hunk） | `V6-diff-stripcr.txt`、`V6-diff-summary.txt`、`V6-diff.txt` |
| V8 | GPT113 流程：`proxy_start` 已写→CONNECT→HTTP/1.1 200→日志 `decision: allowed` 已写→`mv 日志→bak; mkdir 同名目录`→客户端 close→`normal_eof`→**0.51s**（≤15s）`.faillog` 出现 `log_write_failed`（orig_event=normal_eof，`IsADirectoryError(21)`）+ stderr `G3_PROXY_LOG_FAIL event=normal_eof` + 代理存活 + 主日志路径为目录；清理恢复 | `V8-logfail-fallback.txt`、`V8-faillog`、`V8-stderr.txt`、`v8/` |
| V7 | 停 18080 主代理 pid 813 → WSL `ss` 18080/18081/18082 无监听、无 g3_allowlist_proxy 进程；Windows netstat 最终无 18080/81/82（wslrelay 短暂残留 ~3s 后消失，随后 curl via 127.0.0.1:18080 失败 rc=7） | `V7-stop-all-ports.txt` |

## 事件 / 偏离（如实披露，不覆盖）
- **WSL 发行版在 Gate 0 与 Gate A 之间重启**（`who -b` = 2026-12-31 22:39；/proc/1 mtime 22:39:57；原因：keepalive `sleep 14400`（18:26:02 起，pid 395）于 22:26:02 到期 → 空闲后 WSL 停止；Gate A 第一条 WSL 命令 V0 deploy（22:39:59）把它重新拉起，keepalive 395 已随重启消失）。
- **ZCode 在 Gate A 开头漏做 §2.2「每次发行版启动后」检查** → 隔离规则随重启缺失（main 恢复 default 路由、无 rule 100 / table 100）→ **第一遍 V0–V6 + V8 在隔离缺失下运行**：证据原样保留于 `../proxy-v11-attempt1-pre-isolation/`（不覆盖）；其 V5 直连测试得到 **HTTP 200**（= 隔离缺失的真实观测，按规格判 V5 FAIL）。
- **补救**：停旧主代理（pid 456）→ 归档 `proxy-v11-attempt1-pre-isolation/` → 新建 `proxy-v11/` → 按 §2.2 补做启动序列（SHA 核验 → apply isolation rc=0 → 六项复验 PASS，22:46:07）→ **在正确隔离下完整重跑 V0–V8**（即本摘要/本目录证据）。详见 `INCIDENT-distro-restart-isolation-missing.txt`。
- 其他状态未受事件影响：Docker 仍 masked/inactive、drop-in 不存在；Windows 预算监控 pid 18552 持续运行。
- 附注（证据边界）：`00-budget-monitor-verify.txt` 的进程信息来自 Windows PowerShell 读取；`V7` Windows 端口检查已直接写入证据文件（回应 GPT118 关于上一轮「WSL+Windows」表述的注记）。

## 评审要求
- Attempt1（pre-isolation）与最终证据都在包内；若 GPT 认为第一遍 V0–V6/V8 的「隔离缺失」需按偏离处理或需重做任何项，请只列最小项。
- **Gate B（S00–S13 新 run `g3-r2-20261231`）仍未授权**；Gate A 核验 PASS 后由用户单独授权。
