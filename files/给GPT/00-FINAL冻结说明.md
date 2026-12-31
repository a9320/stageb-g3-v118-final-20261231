# G3 任务书 v1.1.8 FINAL · 冻结归档（GPT建议116 TASKBOOK FINAL ACCEPTED）· 2026-12-31

## 一、签发 / 冻结结果
- **GPT建议116**：**TASKBOOK FINAL ACCEPTED — G3 Flag Command v1.1.8**；正式签发并冻结任务书。
- **冻结件**：`01-外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-v1.1.8-FINAL-20261231.md`
  - **102,788 B** / sha256 `7f430d3761d7f842ddc2afa779c09ffba83ea8a627c02c49cef48971c9f3227f`
  - （候选 v1.1.8 FINAL 候选：101,885 B / `a619ad32…ee818`；按 GPT116「FINAL 改状态行/回填后重算」→ 已重算，不沿用候选值。）
- **机械一致性检查**：`04-G3-FINAL-v1.1.8-机械一致性检查-20261231.txt` **223/223 PASS**（对 FINAL 全文重跑 + GPT116 行 / 已冻结状态 / FINAL 标题页脚等）。
- **三份授权文本** 06/07/08 已绑定 FINAL（102,788 B / `7f430d37…f3227f`；机械 223/223；GPT建议116）。

## 二、本包文件

| 编号 | 文件 | 内容 |
|---|---|---|
| 00 | 本文件 | 冻结归档说明 |
| 01 | `01-外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-v1.1.8-FINAL-20261231.md` | **v1.1.8 FINAL 冻结件**（102,788 B `7f430d37…f3227f`） |
| 02 | `02-G3专用代理副本/g3_allowlist_proxy.py` + `.diff.txt` | 代理 v1.1.3（10,499 B `de4e6357…481ae`，未改）+ diff |
| 03 | `03-G3-专用代理副本-规格与验证计划-v1.1.7-20261231.md` | 规格 v1.1.7（未改；CONNECT CRLF） |
| 04 | `04-G3-FINAL-v1.1.8-机械一致性检查-20261231.txt` | **223/223 PASS** |
| 05 | `05-G3-任务书v1.1.8-FINAL-冻结确认记录-20261231.md` | 冻结确认记录（签发依据/字节 SHA/候选→FINAL 改动/授权绑定/当前状态） |
| 06 | `06-Gate0-auth-draft.md` | Gate 0 授权文本草案（绑定 v1.1.8 FINAL；**未授权**） |
| 07 | `07-GateA-auth-draft.md` | Gate A 授权文本草案（绑定 v1.1.8 FINAL；未授权） |
| 08 | `08-GateB-auth-draft.md` | Gate B 授权文本草案（绑定 v1.1.8 FINAL；未授权） |
| 09 | `09-参考-GPT建议116.txt` | GPT建议116 落盘 |
| 10 | `10-00-precheck-plugin-status-20261231.txt` | compose/buildx 插件只读核验记录 |

**授权文本可读路径（仓库根目录 ASCII 副本）**：
`https://raw.githubusercontent.com/a9320/stageb-g3-v118-final-20261231/main/06-Gate0-auth-draft.md`（07/08 同理）。

## 三、当前状态（依 GPT116：FINAL ACCEPTED ≠ Gate 0 授权）
- G3 任务书 v1.1.8 FINAL：**已冻结 · TASKBOOK FINAL ACCEPTED**。
- **Gate 0 / Gate A / Gate B：均未授权**（待用户逐门明确授权）。
- 旧 run：停在 S06 `BLOCKED_ENV`；旧 Engine 仍 running、PID 3404 仍写旧 EV、keepalive 存在；WSL 18080 代理已停。
- 下一步（待用户）：Gate 0 授权（「确认授权 Gate 0：旧现场收尾与环境归一化」）→ Gate 0 执行 → 证据交 GPT 核验 → Gate A → V0–V8 → 核验 → Gate B → 新 run `g3-r2-20261231` S00–S13。

---

*ZCode 主会话，2026-12-31；G3 任务书 v1.1.8 FINAL 冻结归档（GPT建议116 TASKBOOK FINAL ACCEPTED；不含任何执行授权）。*
