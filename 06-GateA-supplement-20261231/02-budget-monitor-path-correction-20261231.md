# Gate A 补件 2 · 预算监控证据引用路径更正 · 2026-12-31

> 回应 GPT建议119：`00-budget-monitor-verify.txt` 不在 `02-evidence/`；文件实际存在且在 `03-attempt1-pre-isolation/`。**只改引用与说明，不移动/不改任何已封文件。**

## 1. 更正
- 原引用（`00-说明与提问.md`、`01-gateA-summary.md`）：`02-evidence/00-budget-monitor-verify.txt` ❌
- **实际路径：`03-attempt1-pre-isolation/00-budget-monitor-verify.txt`** ✅
- 原因：该文件于 22:39:44（Gate A 步 1 核验时）写入当时的 `proxy-v11/` 目录，22:46 归档移动该目录 → 随 attempt1 一起进 `03-attempt1-pre-isolation/`；最终 `02-evidence/` 是隔离重跑目录，不含它属正常。
- 内容完整（GPU 说明见下）；`02-evidence/MANIFEST.sha256` 不含它也是正确状态，无需改。

## 2. PID / FILETIME 对照（Gate 0 与 Gate A 记录一致）
| 记录 | 文件位置 | PID | proc_start_utc_filetime | StartTime | 关键点 |
|---|---|---|---|---|---|
| Gate 0 ② 启动 | Gate 0 核验仓库 `stageb-g3-r2-gate0-20261231` → `files/给GPT/02-evidence/02-budget-monitor-start.txt`（本地 `ic27-tmp/g3-r2-20261231/00-precheck/gate0-env-normalize/02-budget-monitor-start.txt`） | 18552 | 134431996576110310 | 2026-12-31 22:07:37 | 首样本 age 4.96s ≤10s；cmdline --log/--state→新 EV `g3-r2-20261231/08-budget/` |
| Gate A 步 1 核验 | 本仓库 `03-attempt1-pre-isolation/00-budget-monitor-verify.txt` | 18552 | 134431996576110310 | 22:07:37.6110310 | age 0.77s ≤10s；同一 PID/FILETIME；明确「只核验（不启动第二个监控实例）」 |

结论：Gate A 授权要求「核验 Gate 0 启动的同一预算监控实例仍在运行、不得启第二实例」有原始证据支持；所缺只是摘要/说明里的引用路径写错。

## 3. 修正的文档（新增，不改原件）
- `00-说明与提问-v1.1.md`（引用改为 `03-attempt1-pre-isolation/00-budget-monitor-verify.txt`）
- `01-gateA-summary-v1.1.md`（同）
- 原件 `files/给GPT/00-说明与提问.md`、`files/给GPT/01-gateA-summary.md`、`02-evidence/gateA-summary.md` 保持原样（已封 MANIFEST 不变）。
