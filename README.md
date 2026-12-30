# trit-db · Rust 数据库存储与 SQL 实验

`trit-db` 用来研究两个问题：一串三值数据能压到多小，以及数据缺失时 SQL 应该选中哪些行。可以单独用命令行试打包和查询，也可以从 Rust 项目里使用存储、事务或查询模块。

[快速开始](#快速开始) · [SQL 语法](docs/specs/SQL.md) · [模块分工](#模块分工) · [基准明细](docs/results/BENCH-DASHBOARD.md)

## 存得紧和算得对是两回事

- **存储格式**：五个三值一共有 243 种组合，一个字节能表示 256 种状态，因此 `r3` 可以把五个三值打包到一个字节里。这个比例只算数据本身，文件还要保存块头和校验信息。
- **查询语义**：例如 `WHERE temperature > 30`，已知 35 的行会被选中，已知 20 的不会。温度为 `NULL` 时，比较结果是未知。它也不会被选中，但把条件取反仍然是未知，不能当成低温。
- **事务和恢复**：数据页组织存储，日志记录变更，事务决定哪些修改一起提交。SQL 执行器使用这些模块，不代表每张表都会自动压成三值。

在仓库根目录运行 `cargo run -p tritdb -- radix --radix r3 --trits 1000000` 可先试打包。要查语句支持情况，请看 [SQL 执行器](crates/tritdb-sql/src/engine.rs)。这是实验项目，不能按完整 PostgreSQL 的能力来使用。

<details>
<summary>展开历史性能对比（含未复现项目）</summary>

<!-- BENCH-SUMMARY:BEGIN -->
## 性能涨跌看板

<a href="docs/results/BENCH-DASHBOARD.md"><img alt="bench summary" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbfxh%2Ftrit-db%2Fmain%2Fdocs%2Fresults%2Fbench-badge.json"></a> <a href="docs/results/BENCH-DASHBOARD.md"><img alt="bench median delta" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbfxh%2Ftrit-db%2Fmain%2Fdocs%2Fresults%2Fbench-delta-badge.json"></a>

> `3e90ba0` → `1865f65` · `windows-x86_64` · 14 项 · 最近 5 次中位数 · A/B 40 对 · 2026-11-22 · 延迟越低越好

![bench trend](docs/results/bench-trend.svg)

![bench distribution](docs/results/bench-distribution.svg)

| 口径 | 更快 / 持平 / 更慢 | Δ% 中位数 |
|---|---|---|
| 5 次聚合（历史） | 4 / 8 / 2 | +0.8% |
| A/B 复核（全部 14 项） | 1 / 13 / 0 | +0.7% |
| 单次直比（仅参考） | 5 / 6 / 3 | 0.0% |

| 重点 | 数值 |
|---|---|
| A/B 最大提升 | `sql_subquery` -51.4%（快 2.06×） |
| A/B 最大退化 | 无（14 项均 <5%，最大 `sql_update` +4.2%） |
| A/B 未复现 | `sql_update` -7.9% → +4.2%；`ann_knn` +15.6% → +2.3%；`sql_insert` +5.4% → +0.9%；`txn_put` -11.1% → -0.8%；`sql_delete` -14.2% → -3.1% |
| A/B 全部项 | 14 项 +0.7%；1 提升 / 13 持平 / 0 退化 |
| 读 / 写（5 次） | 读 10 项 -2.3%；写 4 项 -7.0% |
| 读路径 A/B | 10 项 +0.7%；1 / 9 / 0 |
| 写路径 A/B | 4 项 0.0%；0 / 4 / 0 |
| 5 次噪声最大 | `sql_subquery` 0.1230–0.1550 ms（3.4×） |

**A/B 复核（全部可比项，交替 40 对 × 多轮）**

| 基准项 | 5 次 Δ% | A/B Δ% | A/B 中位数 (ms) | A/B p50/p90 (ms) | A/B RSS (MiB) | 交替 | 判定 |
|---|---|---|---|---|---|---|---|
| `sql_update` | -7.9%（提升） | +4.2% | 2.497 → 2.603 | 2.497/3.134 → 2.603/3.169 | 11.1 → 11.4 | 40 对 × 10 轮 | 未复现 |
| `pgwire_roundtrip` | +4.9%（持平） | +2.7% | 0.1103 → 0.1132 | 0.1103/0.1188 → 0.1132/0.1202 | 11.5 → 11.8 | 40 对 × 10 轮 | 持平 |
| `ann_knn` | +15.6%（退化） | +2.3% | 0.0440 → 0.0450 | 0.0440/0.0470 → 0.0450/0.0480 | 9.9 → 10.0 | 40 对 × 10 轮 | 未复现 |
| `sql_point` | +2.1%（持平） | +2.1% | 0.0960 → 0.0980 | 0.0960/0.1050 → 0.0980/0.1070 | 10.8 → 11.1 | 40 对 × 64 轮 | 持平 |
| `sql_window` | +2.5%（持平） | +1.3% | 0.3120 → 0.3160 | 0.3120/0.3282 → 0.3160/0.3241 | 11.1 → 11.3 | 40 对 × 10 轮 | 持平 |
| `sql_group` | +0.6%（持平） | +0.9% | 0.1675 → 0.1690 | 0.1675/0.1821 → 0.1690/0.1795 | 10.9 → 11.1 | 40 对 × 10 轮 | 持平 |
| `sql_insert` | +5.4%（退化） | +0.9% | 2.493 → 2.515 | 2.492/2.839 → 2.515/3.002 | 11.1 → 11.3 | 40 对 × 10 轮 | 未复现 |
| `sql_scan` | +3.7%（持平） | +0.5% | 0.1120 → 0.1125 | 0.1120/0.1194 → 0.1125/0.1212 | 10.8 → 11.0 | 40 对 × 10 轮 | 持平 |
| `pstore_scan` | +0.7%（持平） | -0.1% | 1.050 → 1.048 | 1.050/1.079 → 1.048/1.087 | 10.2 → 10.3 | 40 对 × 10 轮 | 持平 |
| `txn_put` | -11.1%（提升） | -0.8% | 189.3 → 187.7 | 189.3/217.9 → 187.7/210.4 | 10.4 → 10.6 | 40 对 × 10 轮 | 未复现 |
| `sql_sort` | +0.9%（持平） | -2.2% | 0.2230 → 0.2180 | 0.2230/0.2352 → 0.2180/0.2340 | 10.8 → 11.1 | 40 对 × 10 轮 | 持平 |
| `sql_join` | -2.2%（持平） | -2.7% | 0.3550 → 0.3455 | 0.3550/0.3781 → 0.3455/0.3691 | 11.1 → 11.3 | 40 对 × 10 轮 | 持平 |
| `sql_delete` | -14.2%（提升） | -3.1% | 2.554 → 2.476 | 2.554/3.379 → 2.476/3.246 | 11.1 → 11.4 | 40 对 × 10 轮 | 未复现 |
| `sql_subquery` | -51.9%（大幅提升） | -51.4% | 0.2920 → 0.1420 | 0.2920/0.4271 → 0.1420/0.1511 | 11.2 → 11.4 | 40 对 × 10 轮 | 大幅提升 |

**每轮分布与内存（5 次样本）**

| 分层 | 基准项 | 样本数 | p50 (ms) | p90 (ms) | max (ms) | 基线 RSS 前→后 (MiB) | 当前 RSS 前→后 (MiB) | 当前 RSS 最大（结束） | ΔRSS 基线 / 当前 | 中位数 Δ% |
|---|---|---|---|---|---|---|---|---|---|---|
| SQL 执行 | `sql_subquery` | 50 | 0.1433 | 0.1697 | 0.1550 | 9.9 → 11.2 | 10.1 → 11.4 | 11.6 | +1.4 / +1.4 MiB | -51.9% |
| SQL 执行 | `sql_delete` | 50 | 2.438 | 4.302 | 2.565 | 9.9 → 11.2 | 9.9 → 11.3 | 11.5 | +1.3 / +1.4 MiB | -14.2% |
| SQL 执行 | `sql_update` | 50 | 2.461 | 3.976 | 3.101 | 9.8 → 11.2 | 10.1 → 11.5 | 11.7 | +1.3 / +1.4 MiB | -7.9% |
| SQL 执行 | `sql_join` | 50 | 0.3592 | 0.4740 | 0.4350 | 9.9 → 11.2 | 9.8 → 11.2 | 11.6 | +1.3 / +1.4 MiB | -2.2% |
| SQL 执行 | `sql_group` | 50 | 0.1689 | 0.1880 | 0.1770 | 9.8 → 10.9 | 10.0 → 11.2 | 11.2 | +1.1 / +1.2 MiB | +0.6% |
| SQL 执行 | `sql_sort` | 50 | 0.2271 | 0.2574 | 0.2560 | 9.8 → 10.9 | 10.1 → 11.1 | 11.2 | +1.0 / +1.1 MiB | +0.9% |
| SQL 执行 | `sql_point` | 320 | 0.0996 | 0.1102 | 0.1060 | 9.8 → 10.9 | 10.1 → 11.1 | 11.2 | +1.1 / +1.1 MiB | +2.1% |
| SQL 执行 | `sql_window` | 50 | 0.3219 | 0.4291 | 0.3480 | 9.9 → 11.2 | 10.1 → 11.5 | 11.5 | +1.3 / +1.4 MiB | +2.5% |
| SQL 执行 | `sql_scan` | 50 | 0.1106 | 0.1237 | 0.1140 | 9.8 → 10.8 | 10.0 → 11.1 | 11.1 | +1.1 / +1.1 MiB | +3.7% |
| SQL 执行 | `sql_insert` | 50 | 2.517 | 4.758 | 3.443 | 9.9 → 11.1 | 10.1 → 11.3 | 11.5 | +1.2 / +1.3 MiB | +5.4% |
| 存储引擎 | `txn_put` | 50 | 193.2 | 222.1 | 205.3 | 9.8 → 10.5 | 10.0 → 10.7 | 10.7 | +0.6 / +0.6 MiB | -11.1% |
| 存储引擎 | `pstore_scan` | 50 | 1.060 | 1.223 | 1.183 | 9.8 → 10.8 | 10.1 → 10.3 | 11.0 | +0.9 / +0.2 MiB | +0.7% |
| 协议接口 | `pgwire_roundtrip` | 50 | 0.1190 | 0.1577 | 0.1525 | 9.8 → 11.5 | 10.1 → 11.8 | 11.9 | +1.6 / +1.8 MiB | +4.9% |
| 索引与图 | `ann_knn` | 50 | 0.0508 | 0.0564 | 0.0530 | 9.8 → 10.1 | 10.1 → 10.3 | 10.3 | +0.3 / +0.2 MiB | +15.6% |

RSS 为进程 footprint（基线约 10 MiB），不是引擎 heap 或峰值；ΔRSS 只看相对增量。

**逐项涨跌（5 次聚合 vs 单次直比）**

| 分层 | 基准项 | 基线 (ms) | 当前 (ms) | 5 次 Δ% | 单次 Δ% | 对照 | 5 次区间（基线 / 当前） | 噪声 / 区间 |
|---|---|---|---|---|---|---|---|---|
| SQL 执行 | `sql_subquery` | 0.2870 | 0.1380 | -51.9%（大幅提升） | -67.4%（大幅提升） | 一致 | 0.2770–0.4140 / 0.1230–0.1550 | 中等 / 区间分离 |
| SQL 执行 | `sql_delete` | 2.831 | 2.429 | -14.2%（提升） | -27.4%（大幅提升） | 同向 | 2.427–3.308 / 2.401–2.565 | 中等 / 区间重叠 |
| SQL 执行 | `sql_update` | 2.858 | 2.631 | -7.9%（提升） | -7.1%（提升） | 一致 | 2.719–3.499 / 2.334–3.101 | 中等 / 区间重叠 |
| SQL 执行 | `sql_join` | 0.3700 | 0.3620 | -2.2%（持平） | +1.4%（持平） | 一致 | 0.3570–0.3780 / 0.3290–0.4350 | 中等 / 区间重叠 |
| SQL 执行 | `sql_group` | 0.1660 | 0.1670 | +0.6%（持平） | -4.8%（持平） | 一致 | 0.1590–0.1760 / 0.1600–0.1770 | 稳定 / 区间重叠 |
| SQL 执行 | `sql_sort` | 0.2260 | 0.2280 | +0.9%（持平） | +0.4%（持平） | 一致 | 0.2120–0.2360 / 0.2190–0.2560 | 稳定 / 区间重叠 |
| SQL 执行 | `sql_point` | 0.0970 | 0.0990 | +2.1%（持平） | +19.8%（退化） | 不一致 | 0.0810–0.1060 / 0.0800–0.1060 | 中等 / 区间重叠 |
| SQL 执行 | `sql_window` | 0.3170 | 0.3250 | +2.5%（持平） | 0.0%（持平） | 一致 | 0.3080–0.3190 / 0.3130–0.3480 | 稳定 / 区间重叠 |
| SQL 执行 | `sql_scan` | 0.1080 | 0.1120 | +3.7%（持平） | 0.0%（持平） | 一致 | 0.0970–0.1140 / 0.1030–0.1140 | 稳定 / 区间重叠 |
| SQL 执行 | `sql_insert` | 2.481 | 2.615 | +5.4%（退化） | +12.7%（退化） | 一致 | 2.320–2.789 / 2.450–3.443 | 中等 / 区间重叠 |
| 存储引擎 | `txn_put` | 219.0 | 194.6 | -11.1%（提升） | -6.7%（提升） | 一致 | 195.5–326.6 / 185.9–205.3 | 中等 / 区间重叠 |
| 存储引擎 | `pstore_scan` | 1.043 | 1.050 | +0.7%（持平） | -5.7%（提升） | 不一致 | 1.034–1.072 / 1.011–1.183 | 稳定 / 区间重叠 |
| 协议接口 | `pgwire_roundtrip` | 0.1100 | 0.1154 | +4.9%（持平） | +0.1%（持平） | 一致 | 0.1094–0.1126 / 0.1127–0.1525 | 中等 / 区间分离 |
| 索引与图 | `ann_knn` | 0.0450 | 0.0520 | +15.6%（退化） | +9.3%（退化） | 一致 | 0.0420–0.0480 / 0.0410–0.0530 | 中等 / 区间重叠 |

**绝对值与吞吐（A/B 优先）**

| 分层 | 基准项 | 场景 | 基线 (ms) | 当前 (ms) | 吞吐（基线 → 当前） | 单位 | 每轮分母 |
|---|---|---|---|---|---|---|---|
| SQL 执行 | `sql_subquery` | 256 行 / 10 轮 | 0.2920 | 0.1420 | 3.4k → 7.0k | 查询/s | 1 查询/轮 |
| SQL 执行 | `sql_delete` | 512 行 / cutoff 64 | 2.554 | 2.476 | 391 → 404 | 语句/s | 1 语句/轮 |
| SQL 执行 | `sql_update` | 512 行 / cutoff 64 | 2.497 | 2.603 | 401 → 384 | 语句/s | 1 语句/轮 |
| SQL 执行 | `sql_join` | 512 行 | 0.3550 | 0.3455 | 2.8k → 2.9k | 查询/s | 1 查询/轮 |
| SQL 执行 | `sql_group` | 512 行 / 16 组 | 0.1675 | 0.1690 | 6.0k → 5.9k | 查询/s | 1 查询/轮 |
| SQL 执行 | `sql_sort` | 512 行 / LIMIT 16 | 0.2230 | 0.2180 | 4.5k → 4.6k | 查询/s | 1 查询/轮 |
| SQL 执行 | `sql_point` | 512 行 / 64 次查询 | 0.0960 | 0.0980 | 666.7k → 653.1k | 次/s | 64 次/轮 |
| SQL 执行 | `sql_window` | 512 行 / 10 轮 | 0.3120 | 0.3160 | 3.2k → 3.2k | 查询/s | 1 查询/轮 |
| SQL 执行 | `sql_scan` | 512 行 / 10 轮 | 0.1120 | 0.1125 | 4.57M → 4.55M | 行/s | 512 行/轮 |
| SQL 执行 | `sql_insert` | 128 行 / 每轮 reset | 2.493 | 2.515 | 51.4k → 50.9k | 行/s | 128 行/轮 |
| 存储引擎 | `txn_put` | 64 txn × 4 key | 189.3 | 187.7 | 1.4k → 1.4k | 键/s | 256 键/轮 |
| 存储引擎 | `pstore_scan` | 64 页 / 1 KiB | 1.050 | 1.048 | 61.0k → 61.0k | 页/s | 64 页/轮 |
| 协议接口 | `pgwire_roundtrip` | 32 查询 / 10 轮 | 0.1103 | 0.1132 | 290.1k → 282.7k | 查询/s | 32 查询/轮 |
| 索引与图 | `ann_knn` | 1024 点 / 8 维 / k=10 | 0.0440 | 0.0450 | 22.7k → 22.2k | 查询/s | 1 查询/轮 |

**下一步（前 3 条，完整 6 条见看板）**

| 优先级 | 动作 | 依据 |
|---|---|---|
| P0 | 降噪：A/B 交替 40 对；固定电源、绑核、Defender 排除 | `sql_subquery` 5 次 0.1230–0.1550 ms，3.4× |
| P0 | 判定统一改用 A/B：覆盖全部可比项，不看 5 次聚合判退化 | 14 项 A/B +0.7%，0 退化；`sql_delete` -3.1% |
| P0 | 微基准加轮次：全部 case 10 轮；insert 每轮 reset | 基线噪声由 2/3 轮主导；同一 10 轮口径后多数 5 次退化消失 |

完整分层 / 历史 / 建议 / 口径见 [`docs/results/BENCH-DASHBOARD.md`](docs/results/BENCH-DASHBOARD.md)；原始数据在 [`docs/results/bench-runs/`](docs/results/bench-runs/)。逐轮样本 [`bench-samples.csv`](docs/results/bench-samples.csv)；A/B 每对样本 [`bench-ab-samples.csv`](docs/results/bench-ab-samples.csv)。
<!-- BENCH-SUMMARY:END -->

</details>

## 模块分工

1. `tritdb-radix`：三值序列的 3/4/16 进制打包与解包；r3 走 10-bit 查表；逐位往返、非法输入结构化报错。
2. `tritdb-page`：8 KiB 页 + 头 + CRC32；坏 magic/版本/长度/校验和/半写检测。
3. `tritdb-format`：TRBL 块格式；20 字节头 + CRC32 + canonical padding 校验。
4. `tritdb-wal`：TRWL 日志；32 字节段头/记录头 + CRC32；torn tail 检测与截断；LSN 单调性；段达到大小上限时轮转为 `<wal>.<lsn>.seg`，归档把各段拼成单文件。
5. `tritdb-txn`：单 WAL 写者 + 多个并发逻辑事务；`Begin/Put/Delete/Commit/Abort`；提交组让一批 `Commit` 共享一次 fsync；恢复只应用已提交事务；checkpoint 把已提交键值写进 `<wal>.snap` 后重置 WAL；事务读到 begin 时的快照（读己之写），并发写同一键按 first-committer-wins 拒绝；`start_background_checkpoint` 可让后台线程定期 checkpoint；`<wal>.lock` 提供跨进程写锁；`checkpoint --archive` 把 snapshot/WAL 归档到 `<wal>.history/<lsn>.{snap,wal}`（默认保留最新 8 个，`--keep` 可改），`txn recover --to-lsn` 可只读地回到历史 LSN；`<wal>.timeidx` 记录 LSN→墙钟毫秒，`txn recover --to-time-ms` 可按时间点恢复。
6. `tritdb-store`：8 KiB 页文件 + 页缓存（M0 无淘汰、无上限）+ WAL 页镜像 redo；提交先 fsync WAL 再写页文件；只重放已提交页；崩溃留下的半页尾会被截断；checkpoint 把已落盘页写入 `<data>.ckpt` 后重置单段 WAL。
7. `tritdb` / `tritdb-bench`：CLI 与微基准；6 轮交错、min/median/max；带 `bin-u8` / `bin-u2` 二进制基线。基准子命令覆盖 radix / block / page / wal / pstore（含 `pstore-scan` 冷热扫描）/ txn（`txn-put`、`txn-group`、checkpoint）/ SQL（`sql-join`、`sql-plan`、`sql-exec`、`sql-scan`、`sql-point`、`sql-group`、`sql-sort`、`sql-insert`、`sql-update`、`sql-delete`、`sql-subquery`、`sql-window`）/ `pgwire` 往返 / `ann-knn` / `graph-reach`，每条结果额外输出一行 `{"bench_id":...}` JSON 供 CI smoke 校验；`--profile small|medium|large` 预设 `--rows` 为 4096 / 65536 / 262144（分批 `INSERT` 灌数，避免单条超大语句），`record --out <json> --markdown <md>` 把 min/median/max 写成 `docs/results/bench-baseline.json` 与 `docs/results/BENCH.md`，`check --baseline <json> [--tolerance]` 重跑同一套件并与基线比较，CI 用 3 倍阈值拦数量级回归。
8. `tritdb-testkit`：零依赖测试工具；唯一临时目录、确定性 xorshift64*、hex 编解码。
9. `tools/crosscheck/` + `testdata/vectors/`：独立 Python 字节级参考实现、确定性向量、Rust→Python 反向校验和二进制 framed bridge。
10. `tritdb-exec`：SQL 值、schema、三值逻辑真值表、比较/算术表达式求值；`ann` 模块提供 K3/Belnap/Łukasiewicz/ℕ 注解、精确 `COUNT MODELS`、最小修复 CQA（`UNDER REPAIR`）；SQL 层支持列级 `UNIQUE`、表级 `UNIQUE (a, b)`、列级/表级 `CHECK (expr)`（`INSERT` / `UPDATE` 拒绝 `FALSE`，`UNKNOWN` 通过；TRSQ v3 持久化）与多列 `UNDER REPAIR ON (a, b)`；`SUM/AVG/MIN/MAX` 支持 Łukasiewicz 与 ℕ 注解列，`PROB_SUM` 计算 `1 - Π(1-p)`；`count_models` 默认走 BDD 并按变量连通分量分解；`LOGIC K3` / `LOGIC BELNAP` / `LOGIC LUKASIEWICZ` / `LOGIC NAT` 注解列（K3 为 `TRUE/FALSE/NULL`，Belnap 为 `TRUE/FALSE/BOTH/NEITHER`，Ł 为 0.000–1.000，ℕ 为非负整数）、`truth(expr)` 三值投影、`certainty(expr [, threshold])` 答案等级（`CERTAIN`/`CONTINGENT`/`IMPOSSIBLE`，与 `UNDER REPAIR` 同一 `Certainty` 词汇；Ł 阈值按千分位、ℕ 按计数）、`SELECT count_models('<expr>'[, vars])` 与 `SELECT ... FROM t UNDER REPAIR ON (key)`（按单列 FD 返回必然行）；`graph` 模块提供 CSR 邻接表、三值可达性（`certain`/`contingent`/`impossible`，带最短见证路径）与三值 k-NN（整数平方欧氏距离，按 `T/U/F` 分组），CLI `graph build/load/reach/neighbors/knn/put-points`；`graph build` 用 `TRGR` 编码把 CSR offsets/targets/边标签写进 `TxnStore`（key `graph/<name>`），`graph put-points` 用 `TRPN` 编码把带标注向量写进 `points/<name>`；`graph load` 与带 `--wal/--name` 的 `reach/neighbors/knn` 都能重开后读回。
11. `tritdb-cas`：内容寻址 chunk（SHA-256）、版本化 manifest（`TRMF`）与 parent 哈希链验证；CLI `cas put/get/gc`、`manifest commit/verify/show/replicate/snapshot/restore/snapshot-pages/restore-pages`、`anchor write/verify`；`snapshot` 把 `TxnStore` 的 key/value 写进 CAS，`restore` 从 manifest 重建数据库；GC 按 manifest 链回收无引用 chunk，`replicate` 把链复制到另一个目录并重新校验（`--entry` 只拉指定 entry）；`anchor` 把链头写到 CAS 目录之外，可用 HMAC-SHA256 签名；`snapshot-pages` 把 `pstore` 页文件按 8 KiB 页切成 chunk 写进 manifest（`layout` entry 记录页大小与页数），`restore-pages` 重建页文件。
12. `tritdb-sql`：最小 lexer/parser/binder/executor；`CREATE/INSERT/SELECT/UPDATE/DELETE/DROP`、`WITH [RECURSIVE] cte [(cols)] AS (seed [UNION [ALL] step])`（working-table 不动点迭代：递归项只看到上一轮新行；`UNION` 去重、`UNION ALL` 保留重复；1000 轮 / 10 万行上限；CTE 物化为临时表，外层查询结束后恢复同名真实表；支持无 `FROM` 锚点如 `SELECT 1`、嵌套 `WITH`、`WITH ... INSERT/UPDATE/DELETE`、`INSERT ... SELECT`）、加法 schema 迁移 `ALTER TABLE ... ADD [COLUMN]`、`WHERE/ORDER BY/LIMIT`、`IN/BETWEEN/LIKE` 谓词、`IN (SELECT ...)` / `NOT IN (SELECT ...)` 与标量子查询 `(SELECT ...)`（`IN` / `EXISTS` / `ANY` / `ALL` 子查询，含多列 `(a, b) IN (SELECT ...)`；非相关子查询执行前物化为字面量；`WHERE`、投影与 `HAVING` 中的相关子查询按外层行替换外层限定列后执行，投影相关子查询逐行求值成隐藏列，`HAVING` 相关子查询按分组键生成 `CASE`；`IN` 必须单列，标量零行→`NULL`、多行报错；相关子查询 + `GROUP BY`/聚合（`HAVING` 除外）暂不支持；`ORDER BY` 中的相关子查询已支持）、`CASE` 表达式、`ROW_NUMBER()` / `RANK()` / `DENSE_RANK()`、`LAG/LEAD(expr)` 与 `SUM/AVG/COUNT/MIN/MAX(...) OVER (...)` 窗口函数（逐行求值成隐藏列后复用投影/排序；无 `ORDER BY` 为整分区，有 `ORDER BY` 为累计帧）、`GROUP BY`/`HAVING`、多表 `INNER JOIN` / `CROSS JOIN` / `LEFT [OUTER] JOIN` / `RIGHT [OUTER] JOIN` / `FULL [OUTER] JOIN`、`NATURAL [INNER|LEFT|RIGHT|FULL] JOIN`、`JOIN ... USING (col, ...)`、等值 JOIN 的 hash join 执行（非等值条件回退 nested loop）、基于 `ANALYZE` 统计的 `Auto` join 代价选择、内连接/交叉连接的 `WHERE` 合取项拆分与单源下推、无 `*` / `USING` / `NATURAL` 且列引用可唯一归属时的源表列裁剪（含无歧义未限定列与零列源表投影）、计划入口的常量折叠、投影常量折叠与恒真条件简化、结构化 `PlanNode`（含 join 键/残余标志/非键合取项/过滤谓词/完整 join 谓词/HAVING 谓词/Scan 表名、别名与下推谓词）、只读 `EXPLAIN SEXPR` 与带执行汇总的 `EXPLAIN ANALYZE SEXPR`、逗号分隔 `FROM`（表别名 + 限定列）、分组聚合与聚合结果排序、`ANALYZE` 表/列统计、`EXPLAIN SELECT` 静态计划与统计估算；表以 `TRSQ` 整表 value 存进 `TxnStore`，统计以 `TRSS` value 存在 `sql/stats/` 下。`ALTER TABLE ADD COLUMN` 只允许追加可空列，旧行回填 `NULL`；`DROP COLUMN` / `RENAME COLUMN` / `RENAME TO` / `ALTER COLUMN TYPE`（INT/TEXT/BOOL 间显式转换）也支持（整表在单事务中重写并失效统计）。

13. `tritdb-pgwire`：最小 PostgreSQL wire protocol v3 服务器；`tritdb serve --db <path> [--listen 127.0.0.1:5432]`，支持 startup / 认证（CLI 默认 `--auth scram-sha-256`，请传 `--password-file <path>` 或 `--scram-verifier-file <path>`。容器端口映射和反代部署应配置认证并启用 TLS。仅本地开发可显式使用 `--auth trust`，只允许回环监听，切勿通过代理转发该端口；`password` 走 `AuthenticationCleartextPassword`，`md5` 走 `AuthenticationMD5Password`，`scram-sha-256` 走 SASL `SCRAM-SHA-256`；密码来自 `--password`/`--password-file`，或用 `--scram-verifier-file` 加载持久化的 `SCRAM-SHA-256$...` verifier（`tritdb scram-verifier --password <pwd> --out <file>` 生成，运行期不需要明文密码）；明文连接下 cleartext 密码需显式 `--allow-plaintext-password`）/ `SSLRequest` 协商 TLS（`--tls-cert`/`--tls-key` 用 rustls 握手，证书文件变化时自动重载；`--tls-client-ca` 启用 mTLS 客户端证书校验，`--tls-client-revoked` 支持 X.509 CRL（PEM/DER，验签后按序列号吊销）或 SHA-256 指纹列表，`--tls-client-ocsp` 校验预取的 DER OCSP 响应，`--tls-client-ocsp-url` 在线查询（`http://` 或 `https://`，系统根 + `--tls-client-ocsp-ca`；SHA-1 CertId、16 字节 nonce 并校验回显、响应者证书链/有效期与 `thisUpdate`/`nextUpdate` 校验、60 秒缓存、失败/未命中即拒绝、吊销原因写入日志；响应者证书需带 `id-kp-OCSPSigning` EKU，`--tls-client-ocsp-allow-hold` 放行 `certificateHold`）；`--require-tls` 拒绝明文客户端）/ simple `Query` / 扩展查询（`Parse`/`Bind`/`Describe`/`Execute`/`Close`，参数用 `$n` 占位并在 `Bind` 时替换为字面量）/ `Terminate` / `Sync`；事务状态映射 `BEGIN`/`COMMIT`/`ROLLBACK` 到 `ReadyForQuery` 的 `T`/`E`/`I`；`Describe` 对 SELECT 用 `LIMIT 1` 取样并返回真实 `RowDescription`，非 SELECT 返回 `NoData`；`RowDescription` 按取样值推断真实类型 OID（`int8`=20 / `bool`=16 / 其它 `text`=25），数据默认按文本格式返回，扩展查询 `Bind` 的 result format code 可选二进制（`int8` 8 字节 BE、`bool` 1 字节、`text` UTF-8），简单查询始终文本；`COPY <table> [(cols)] FROM STDIN` / `TO STDOUT` 支持 `text`（`\N` 为 NULL）、`csv` 与 `binary` 三种格式，并接受 `(FORMAT csv|binary, HEADER, DELIMITER ';', NULL 'NULL', QUOTE, ESCAPE, FORCE_NULL (cols|*), FORCE_NOT_NULL (cols|*), ENCODING 'UTF8'|'LATIN1'|'LATIN2'..'LATIN10'|'ISO_8859_5'..'ISO_8859_8'|'WIN1250'..'WIN1258'|'WIN866'|'WIN874'|'ASCII'|'UTF16LE'|'UTF16BE'|'KOI8R'|'KOI8U'|'GBK'|'GB18030'|'BIG5'|'SJIS'|'EUC_JP'|'EUC_KR'|'UHC'（入方向解码、出方向编码，无法表示的字符报错）)` 选项；扩展查询 `Bind` 的 param format code 支持二进制参数（int/bool/float/text/numeric/date/timestamp/uuid）；多线程 accept + 共享 `SqlEngine`（语句在引擎锁上串行化）。
14. `tritdb-tritvec`：Q 三进制化的地基；`TritVec` 用 `r3` 打包（5 trit/字节）存 K3 向量，提供逐元素 `neg`/`meet`/`join` 与 `any_true`/`all_true`/`unknown_count` 归约；`TritInt` 是平衡三进制（-1/0/+1）整数，`trits`/`from_trits` 覆盖整个 `i64`（41 位），`checked_add/mul/neg` 越界返回 `None`；另有 `TernaryVec`（三值量化的 `quantize`/`dequantize`，BitNet 风格半跨度误差界与饱和语义）、`tally`（`+1/0/-1` 平衡三进制计票）与 `confidence_to_annotation`（模型置信度 `[0,1]` → Ł 注解千分位）。方向与「对模型的利好」见 `docs/VISION-AGENT-QUERY.md`。

子查询和窗口函数已有部分实现，支持范围取决于具体语句。

**尚未覆盖**：全局优化器、MVCC、Parquet/Iceberg、主从复制、增量同步、带默认值的非空列迁移、schema 迁移版本历史、OCSP 在线查询与 COPY 自定义选项。



## 发布

M0 首个版本 **v0.0.1**：<https://github.com/bfxh/trit-db/releases/tag/v0.0.1>。提供 Linux x86_64、Windows x86_64、macOS arm64 三个平台的 `tritdb` / `tritdb-bench` 压缩包；由 `v*` tag 触发的 GitHub Actions release 工作流构建和发布。

## 快速开始

```bash
cargo test --workspace
cargo test --workspace --release
python tools/crosscheck/gen_vectors.py --check
python tools/crosscheck/check_cli.py
cargo test -p tritdb-txn --test stress -- --ignored --nocapture
cargo test -p tritdb-store --test stress -- --ignored --nocapture
cargo run -p tritdb -- radix --radix r3 --trits 1000000
cargo run -p tritdb -- block make --out block.trbl --radix r3 --trits 1000000
cargo run -p tritdb -- block check --in block.trbl
cargo run -p tritdb -- page make --out page.bin --kind data --text "hello"
cargo run -p tritdb -- page check --in page.bin
cargo run -p tritdb -- txn put --wal test.wal --key alpha --value one
cargo run -p tritdb -- txn get --wal test.wal --key alpha
cargo run -p tritdb -- txn dump --wal test.wal
cargo run -p tritdb -- txn checkpoint --wal test.wal
cargo run -p tritdb -- txn checkpoint --wal test.wal --archive --keep 5
cargo run -p tritdb -- txn history --wal test.wal
cargo run -p tritdb -- txn history --wal test.wal --prune --keep 5
cargo run -p tritdb -- txn recover --wal test.wal --to-lsn 10
cargo run -p tritdb -- txn recover --wal test.wal --to-time-ms 1700000000000
cargo run -p tritdb -- wal inspect --in test.wal
cargo run -p tritdb -- pstore alloc --data pstore.pages --wal pstore.wal --text "hello"
cargo run -p tritdb -- pstore get --data pstore.pages --wal pstore.wal --id 0
cargo run -p tritdb -- pstore dump --data pstore.pages --wal pstore.wal
cargo run -p tritdb -- pstore checkpoint --data pstore.pages --wal pstore.wal
cargo test -p tritdb --test pstore_crash_recovery
python tools/crosscheck/sql_oracle.py --tritdb target/debug/tritdb
cargo run -p tritdb -- sql --db sql.db --sql "CREATE TABLE t (id INT NOT NULL, flag BOOL); INSERT INTO t VALUES (1, TRUE), (2, NULL);"
cargo run -p tritdb -- sql --db sql.db --sql "SELECT id, flag FROM t WHERE flag IS NULL;"
cargo run -p tritdb -- sql --db sql.db --sql "SELECT flag, COUNT(*) AS n FROM t GROUP BY flag HAVING COUNT(*) >= 1 ORDER BY flag;"
cargo run -p tritdb -- sql --db sql.db --sql "CREATE TABLE d (id INT NOT NULL, name TEXT); INSERT INTO d VALUES (1, 'eng'); SELECT t.id, d.name FROM t JOIN d ON t.id = d.id;"
cargo run -p tritdb -- sql --db sql.db --sql "CREATE TABLE edges (src INT NOT NULL, dst INT NOT NULL); INSERT INTO edges VALUES (0,1),(1,2); WITH RECURSIVE reach(node) AS (SELECT src FROM edges WHERE src = 0 UNION SELECT e.dst FROM edges e JOIN reach r ON e.src = r.node) SELECT node FROM reach ORDER BY node;"
cargo run -p tritdb -- sql --db sql.db --sql "EXPLAIN SELECT t.id FROM t JOIN d ON t.id = d.id;"
cargo run -p tritdb -- sql --db sql.db --sql "EXPLAIN SEXPR SELECT t.id FROM t JOIN d ON t.id = d.id;"
cargo run -p tritdb -- sql --db sql.db --sql "ANALYZE; EXPLAIN SELECT t.id FROM t JOIN d ON t.id = d.id;"
cargo run -p tritdb -- sql --db sql.db --sql "ALTER TABLE t ADD COLUMN note TEXT; SELECT id, note FROM t;"
cargo run -p tritdb -- sql --db sql.db --sql "EXPLAIN ANALYZE SELECT t.id FROM t JOIN d ON t.id = d.id;"
cargo run -p tritdb -- sql --db sql.db --sql "EXPLAIN ANALYZE SEXPR SELECT t.id FROM t JOIN d ON t.id = d.id;"
cargo run -p tritdb -- sql --db sql.db --sql "SELECT count_models('a AND (NOT b OR c)');"
cargo run -p tritdb -- models --vars 3 --expr "a AND (NOT b OR c)"
cargo run -p tritdb -- repair --facts 2 --denial 0,1 --query 0
cargo run -p tritdb -- graph reach --nodes 3 --edges 0-1,1-2 --from 0 --to 2
cargo run -p tritdb -- graph neighbors --nodes 4 --edges 0-1,0-2,1-3 --node 0 --hops 2
cargo run -p tritdb -- graph knn --points "0,0;1,0;2,0" --labels T,U,F --query "0,0" --k 2
cargo run -p tritdb -- graph build --wal graph.wal --name g --nodes 3 --edges 0-1,1-2 --label 1-2=U
cargo run -p tritdb -- graph reach --wal graph.wal --name g --from 0 --to 2
cargo run -p tritdb -- cas put --store cas-dir --file blob
cargo run -p tritdb -- manifest commit --store cas-dir --entry blob=<hash>
cargo run -p tritdb -- manifest verify --store cas-dir --head <manifest>
cargo run -p tritdb -- cas gc --store cas-dir --root <manifest>
cargo run -p tritdb -- manifest replicate --from cas-dir --to replica-dir --head <manifest> --entry blob
cargo run -p tritdb -- anchor write --out head.anchor --head <manifest> --key-file secret
cargo run -p tritdb -- anchor verify --file head.anchor --store cas-dir --key-file secret
cargo run -p tritdb -- manifest snapshot-pages --store cas-dir --data pstore.pages
cargo run -p tritdb -- manifest restore-pages --store cas-dir --head <manifest> --out restored.pages
cargo run -p tritdb -- manifest snapshot --store cas-dir --db sql.db
cargo run -p tritdb -- manifest restore --store cas-dir --head <manifest> --db restored.db
cargo run -p tritdb-bench --release -- radix --trits 1000000 --rounds 6
cargo run -p tritdb-bench --release -- baseline --trits 1000000 --rounds 6
cargo run -p tritdb-bench --release -- block --trits 1000000 --rounds 6 --radix r3
cargo run -p tritdb-bench --release -- page --payload 4096 --rounds 6
cargo run -p tritdb-bench --release -- wal --records 1000 --payload 64 --rounds 6
cargo run -p tritdb-bench --release -- wal --records 100 --payload 64 --rounds 6 --fsync
cargo run -p tritdb-bench --release -- pstore --pages 1 --payload 4096 --rounds 6
cargo run -p tritdb-bench --release -- pstore --pages 8 --payload 4096 --rounds 6
cargo run -p tritdb-bench --release -- pstore-checkpoint --txns 32 --payload 4096 --rounds 6
cargo run -p tritdb-bench --release -- pstore-checkpoint --txns 256 --payload 4096 --rounds 3
cargo run -p tritdb-bench --release -- txn-checkpoint --txns 64 --keys-per-txn 4 --rounds 3
cargo run -p tritdb-bench --release -- txn-checkpoint --txns 1024 --keys-per-txn 4 --rounds 3
cargo run -p tritdb-bench --release -- txn-group --txns 256 --threads 16 --keys-per-txn 4 --rounds 3
cargo run -p tritdb-bench --release -- txn-group --txns 1024 --threads 16 --keys-per-txn 4 --rounds 3
cargo run -p tritdb-bench --release -- sql-join --rows 1024 --rounds 3 --strategy auto
cargo run -p tritdb-bench --release -- sql-join --rows 1024 --rounds 3 --strategy nested
cargo run -p tritdb-bench --release -- sql-join --rows 2048 --rounds 3 --strategy auto
cargo run -p tritdb-bench --release -- sql-join --rows 2048 --rounds 3 --strategy nested
cargo run -p tritdb-bench --release -- sql-plan --rows 1024 --rounds 5
cargo run -p tritdb-bench --release -- sql-exec --rows 1024 --rounds 5
```

## 测试与 CI

当前 **258 个正常测试 + 4 个 ignored 压力测试**，按格式、引擎、故障注入、跨语言、跨引擎、SQL 3VL/分组聚合/JOIN/DML/谓词/CASE/源表列裁剪/投影常量折叠/结构化计划/结构化 join 键/结构化过滤谓词/结构化 join 谓词/结构化 join 残余谓词/结构化 join 非键合取项/结构化 HAVING 谓词/结构化 Aggregate 分组键与聚合项/结构化 Sort 键与方向/结构化 Project 项与表达式/结构化 Scan 表名与别名/结构化 Scan 下推谓词/解析嵌套上限/恶意输入 fuzz/执行汇总/加法 schema 迁移分层；完整矩阵见 [`docs/testing/README.md`](docs/testing/README.md)。

- `ci.yml`：`fmt` / `clippy` / 三平台 `test` / Ubuntu+Windows MSRV 1.88 / `sql-plan`+`sql-join`+`sql-exec` bench smoke / 三平台 Python 交叉校验（向量 + CLI + SQLite SQL 对拍）/ coverage / docs。
- `stress.yml`：每天 04:00 UTC 跑 release 模式压力测试与 crash matrix。
- `release.yml`：`v*` tag 构建 Linux x86_64、Windows x86_64、macOS arm64 的 `tritdb`/`tritdb-bench`，创建 GitHub Release。
- `bench.yml`：PR 上重新生成性能看板，校验 README 摘要、`docs/results/BENCH-DASHBOARD.md`、SVG 与徽章同数据一致（不跑微基准，避免共享 runner 的绝对延迟混入本机基线）。

公开仓：[`bfxh/trit-db`](https://github.com/bfxh/trit-db)



- 不是“三进制数据库”，是“多进制列存 + 多值语义数据库”。
- 不是 PostgreSQL 替代品；v1 目标是“单写者 + 快照隔离 + 只读副本”，M0 只到“单 WAL 写者 + 并发逻辑事务 + 已提交读”。
- 三值只做逻辑/位图/压缩/语义；算术走二进制。
- 依赖主库时走 git pin；不复制 `trit-codec` / `trit-texture` / `trit-ops` 源码。
- WAL 是单文件、单 WAL 写者、无段轮转；页存储用 `TRCK` sidecar、键值存储用 `TRSN` 快照，两者都能单段 checkpoint；无跨进程锁。
- 页存储与 `tritdb-txn` 是两个独立 WAL 消费者：前者是页镜像 redo，后者是 key/value 事务；M0 不合并。
- checkpoint 是单写者停顿点：要求没有活跃逻辑事务，再持久化 sidecar/快照、重置 WAL；不做后台 checkpoint。
- 键值事务允许并发逻辑事务交错写 WAL；提交组共享 fsync，但不做冲突检测，同一 key 最后 WAL 顺序获胜。
- 页存储每次提交 fsync WAL 和 data 两次；缓存无上限、无淘汰；没有页分配位图；没有快照隔离。
- 页存储没有跨页快照 API；单次 `read_page` 只保证该页来自某个已提交版本；跨页一致视图未实现。
- `tritdb-store` 的页 id 由单写者分配，提交时才推进分配器，abort 不泄漏 id；CLI `pstore put` 只允许更新已存在页，避免数据文件出现空洞。

## 目录

```
crates/tritdb-radix/   3/4/16 进制打包
crates/tritdb-page/    8 KiB 页 + CRC
crates/tritdb-format/  TRBL 块格式 + CRC
crates/tritdb-wal/     TRWL 日志 + 恢复扫描
crates/tritdb-txn/     并发逻辑事务 + 提交组 + TRSN 快照
crates/tritdb-store/   8 KiB 页文件 + 缓存 + WAL 页 redo
crates/tritdb-exec/    SQL 值/表达式/三值逻辑
crates/tritdb-sql/     最小 SQL parser/binder/executor + TRSQ 表存储
crates/tritdb-bench/   微基准
crates/tritdb/         CLI
crates/tritdb-testkit/ 测试工具（TempDir / 确定性 RNG / hex）
tools/crosscheck/      Python 独立参考实现、向量生成、反向 CLI 校验
testdata/vectors/      由 Python 参考实现生成的跨语言向量
docs/testing/          测试矩阵、CI/CD、故障注入与压力测试说明
docs/ADR/              架构决策
docs/specs/            TRBL 块格式、TRWL 日志、页存储、键值快照、提交组、SQL 子集（草案）
docs/results/          M0/M1 读数与负结果
```

## 状态词

- `已实现`：有代码、有测试、有命令。
- `已测`：有基线、有 6 轮、有机器/命令。
- `已设计`：只有文档。
- `未做`：没有代码。

当前：radix/page/format/wal/txn/store/页 checkpoint/键值 checkpoint/提交组/CLI/bench/最小 SQL 3VL/单表 GROUP BY/多表 INNER JOIN/CROSS JOIN/逗号 FROM/LEFT JOIN/RIGHT JOIN/FULL JOIN/NATURAL JOIN/USING/等值 hash join/`ANALYZE` 表统计/`Auto` join 代价选择/`WHERE` 合取项拆分与单源下推/源表列裁剪（含无歧义未限定列与零列源表投影）/常量折叠与投影常量折叠/结构化计划树与 `EXPLAIN SEXPR`/结构化 join 键/结构化过滤谓词与 join 谓词/结构化 join 残余谓词/结构化 join 非键合取项/结构化 HAVING 谓词/结构化 Aggregate 分组键与聚合项/结构化 Sort 键与方向/结构化 Project 项与表达式/结构化 Scan 表名与别名/结构化 Scan 下推谓词/解析嵌套深度上限/`EXPLAIN SELECT` 估算/`EXPLAIN ANALYZE`/JOIN 策略开关/UPDATE/IN·BETWEEN·LIKE/CASE 为 `已实现`；子查询、全局优化器/pgwire/MVCC/WAL 段轮转/后台 checkpoint/跨进程锁 为 `未做`。
