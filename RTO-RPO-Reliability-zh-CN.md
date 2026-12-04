# AWS 部署方案：RTO、RPO 与数据可靠性

*2026 年 12 月 4 日 · 流副本因子 RF = 1 / 2 / 3 · 单区域，Amazon S3 Standard · [English](RTO-RPO-Reliability)*

## 目录

1. [结论总览](#结论总览)
2. [计算前提与部署拓扑](#计算前提与部署拓扑)
3. [度量口径说明](#度量口径说明)
4. [恢复时间目标（RTO）](#恢复时间目标rto)
5. [恢复点目标（RPO）](#恢复点目标rpo)
6. [数据可靠性（持久性）](#数据可靠性持久性)
7. [写入可用性（Uptime）](#写入可用性uptime)
8. [建议对外公布的 SLA 指标](#建议对外公布的-sla-指标)
9. [参考来源](#参考来源)

---

## 结论总览

在单个 AWS 区域内，**`RF = 2`（配第三可用区热备节点）是可实现零 RPO 且活跃写入切换 ≤ 100 ms 的配置**，而 **`RF = 3` 的年度数据持久性由 S3 决定（11 个 9）**。`RF = 1` 在任意节点崩溃时会丢失尚未落盘的活跃 Extent，且无法自动完成故障切换。

| | RF = 1 | RF = 2（含第三 AZ 热备） | RF = 3 |
|---|---|---|---|
| **活跃流写入 RTO（TCP 关闭 / `SIGKILL`）** | 不支持自动故障切换 | ≤ 100 ms *（实测 26–36 ms）* | Secondary 0 ms；Primary ≤ 100 ms *（实测 23–33 ms）* |
| **空闲流 Primary 写入 RTO** | 阻塞直至原节点恢复 | Fast 配置 ≤ 2.5 s；默认配置 ≤ 10.5 s | 与 RF = 2 相同 |
| **单节点或单 AZ 故障 RPO** | ≤ 60 s 已确认数据 | **0 条记录** | **0 条记录** |
| **单流年均已确认数据丢失量** | `6.1 min` | `8.5 ms` | RAM 层 `10.8 µs` |
| **端到端数据持久性** | **4.9 个 9** | **9.6 个 9** | **11 个 9（S3 上限）** |
| **节点宕机导致的年均写入不可用时长** | 若同 Epoch 恢复约 1.0 h/年；内存清空则保持 fail-closed | `2.5 s/年`（**7.1 个 9**） | `3.7 s/年`（**6.9 个 9**） |
| **建议对外承诺的可用性 SLA** | 月度 99.5% *（EC2 单实例 SLA）* | **月度 99.99%** | **月度 99.99%**（Secondary 所在 AZ 故障无写入停顿） |

*规划基准假设：单台 ExtentNode 平均每 30 天发生一次非计划内存丢失，`flush_interval_secs = 60`，存活副本刷盘窗口 30 s，节点替换时间 5 min，三个可用区各常驻至少一台热备 ExtentNode。持久性“几个 9”定义为年度已确认数据丢失时间占比的 `−log10`，并计入数据刷入 S3 后的 `10^-11` 设计年丢包率。*

---

## 计算前提与部署拓扑

- **单 AWS 区域部署。** ExtentNode 运行在 EC2 实例（或基于 EC2 的 Pod）上，三个可用区（AZ）中每个 AZ 至少已启动一台常驻节点。
- 每个节点均配置了 `availability_zone`，因此 `Allocator::select_fault_domain_diverse` 会将同一条流的各个副本分散调度到不同 AZ。
- **热数据 Extent 驻留在多副本内存中。** 节点本地无磁盘 WAL；进程重启、实例停止或宿主机故障都会丢失该副本的内存状态。
- **已封口（Sealed）的 Extent 上传至同区域 Amazon S3 Standard**（设计年持久性 99.999999999%，设计可用性 99.99%，数据跨至少三个 AZ 冗余存储）。
- **流元数据**（Epoch、Extent 目录、副本集）存储于跨至少两个 AZ 部署的 **Amazon Aurora MySQL**。Aurora Multi-AZ 月度 SLA 为 99.99%，主备切换耗时通常在 30 秒量级，期间会阻塞新的 Seal、创建流以及 `UpdateExtentFlushed` 确认。已注册 Extent 的持续写入会继续进行，直至流攒满 `cache`（默认 4 个）未刷盘 Extent 触发 S3 背压。
- **至少部署两个无状态 StreamManager 实例。** 仅 Leader 负责心跳超时检测与主动故障切换；Leader 租约时长为 10 s。
- **存储类型为 S3。** `flush_interval_secs` 默认 60 s，`replication_timeout_ms` 为 500 ms。Primary Seal 探测超时在 `RF >= 2` 时为 100 ms，在 `RF = 1` 时为完整的 SM 请求超时（2 s）。优雅关机刷盘预算为 30 s。

> **说明：** 下文区分两套基准。故障切换耗时（RTO）来自协议机制与 [docs/sla.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/sla.md)（commit `b4480d8`）的三节点真实集群实测数据，并在需要跨 AZ RPC 与 Aurora 提交的路径上增加约 15 ms 裕量。数据持久性与工程可用性估算则基于规划故障率——AWS 并未公开 EC2 实例重启率，EC2 单实例 SLA（99.5%/月）与多 AZ SLA（99.99%/月）属于服务信用赔付底线，而非故障率统计值。

---

## 度量口径说明

**写入 RTO（Write RTO）** 指故障前最后一次成功 Append ACK 到故障后首次成功 ACK 之间的时间间隔。**读取 RTO（Read RTO）** 指成功读取之间的同类间隔。**RPO** 指已向客户端确认（ACK）但最终无法恢复的数据量；尚未收到 ACK 的在途写入属于客户端重试窗口，不计为数据丢失。

仅当写法定人数 `RF/2 + 1` 个副本持有该记录后（即 Primary 加 `RF/2` 个 Secondary），客户端才会收到 ACK。

| RF | 写法定人数（Write quorum） | 已 ACK 字节所在位置 | Primary 失联时的 Seal 法定人数 |
|---:|---:|---|---:|
| 1 | 1 | 仅在 Primary | 1，且无任何 Secondary 可响应 |
| 2 | 2 | Primary 及唯一的 Secondary | 1 个 Secondary |
| 3 | 2 | Primary 及至少 1 个 Secondary；另一台 Secondary 通常在一个复制 RTT 内完成同步 | 2 个 Secondary |

*已确认字节落盘前的副本分布。Primary 不可达时，StreamManager 必须联系到的 Secondary 数量为：`fallback_seal_quorum(rf) = rf - (rf/2 + 1) + 1`。*

若响应的 Secondary 数量少于 Seal 法定人数，StreamManager 将拒绝推进 Epoch（fail-closed），避免静默截断日志。以 `RF = 3` 为例，仅封口 1 台 Secondary 仍可能让失联的 Primary 与另一台 Secondary 凑齐 2 副本写多数派，因此单个 Secondary 的响应会被严格拒绝。

定时封口（`flush_interval_secs`）限定了已确认数据仅停留在内存中的最长时间。对于因定时触发封口的低速流，随机崩溃发生时活跃 Extent 的存续时长近似服从 `[0, T]` 均匀分布，平均损失为 `T/2`。按容量滚动的高速流实际暴露窗口更短，因此下文给出的是低速流保守上界。

---

## 恢复时间目标（RTO）

下表中的实验室数据取自 [docs/sla.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/sla.md) 在 `b4480d8` 的 24 组实测（min / med / max），共校验 461,702 条已 ACK 记录且丢失为 0。AWS 目标值在需要跨 AZ RPC 与 Aurora 事务提交的路径上增加约 15 ms；由定时器主导的路径（100 ms Primary 探测、500 ms 复制超时、心跳周期）不随网络 RTT 放大。

心跳配置档位：**Fast** 为 `heartbeat_interval_ms = 1000`、`heartbeat_check_interval_ms = 1000`；**默认（Default）** 为 `5000` 与 `3000`。空闲流 Primary 检出上界约为 `1.5 × heartbeat + check`（即目标 2.5 s 与 10.5 s），实验室实测更快（约 1.2 s 与 6.2 s）。

| 故障场景 | RF = 1 | RF = 2（含第三 AZ 热备） | RF = 3 |
|---|---|---|---|
| **活跃写入，TCP 关闭或 `SIGKILL`** | 无自动切换。2 s Primary 探测失败，无 Secondary 可满足 Seal 法定人数，Epoch 停滞。 | **≤ 100 ms。** 实验室 Fast 档：Primary 26/27/30 ms，Secondary 31/34/36 ms；默认档：26/27/29 ms 与 29/30/36 ms。 | **Secondary：0 ms 切换**（实测间隔 4–6 ms，处于正常抖动内）。**Primary：≤ 100 ms**（实测 Fast 23/24/27 ms，默认 24/27/28 ms）。 |
| **活跃写入，宿主机静默失联（无 TCP RST）** | 2 s 探测超时后同样停滞。 | Secondary 约 **530 ms**（首个 `replication_timeout_ms` 触发 `HealReplica`）；Primary 约 **150–200 ms**（100 ms 探测 + Secondary Seal + MySQL + `RegisterExtent`）。 | **Secondary：0 ms**（另一台 Secondary 维持写多数派）。**Primary：约 150–200 ms。** |
| **空闲流，Primary 宕机** | 阻塞直至原 ExtentNode 带原 Epoch 恢复。 | Fast **≤ 2.5 s** *（实测 1.20–1.24 s）*；默认 **≤ 10.5 s** *（实测 6.22 s）*。 | 与 RF = 2 相同。 |
| **空闲流，Secondary 宕机** | — | **≤ 300 ms。** Primary 下游连接读到 EOF 后立即调用 `HealReplica`（实测 Fast 60–237 ms，默认 55–57 ms）。 | **0 ms。** 多数派仍完整，不驱逐空闲 Secondary。 |
| **单个 AZ 不可达，其余 AZ 存在热备节点** | 若唯一副本在该 AZ，写入中断且未刷盘 Extent 不可恢复。 | 与单副本崩溃一致，因第三 AZ 热备节点已就绪。 | Secondary AZ：**0 ms**；Primary AZ：同 Primary 崩溃。节点回归恢复第 3 副本耗时约 **40 ms** *（实测 32–40 ms）*，客户端 0 写入报错。 |
| **RF = 2 且集群仅有两台副本节点（无热备）** | — | `HealReplica` 返回 `SkippedNoSpare`，写入暂停直至节点恢复。因法定人数等于 RF，单点故障即整体暂停。 | — |
| **尾部热读（Tail read）** | 跟随单节点可用性。 | **≤ 50 ms** *（实测约 20 ms）*。 | **≤ 50 ms**；只要任一尾部副本存活即为 **0 ms**。 |
| **已落盘冷读（Flushed extent）** | 任意存活 ExtentNode 均可直接从 S3 读取。冷读可用性由 S3 Standard 99.99% 设计可用性 + 任一健康 ExtentNode 决定。 | *（同左）* | *（同左）* |
| **StreamManager Leader 崩溃** | 已注册 Extent 的写入不受影响（**0 ms** 数据面 RTO）。建流、Seal 与空闲流切换需等待新 Leader 选出：默认 **≤ 13 s**（10 s 租约 + 3 s 检查），Fast 档 **≤ 11 s**。 | *（同左）* | *（同左）* |
| **Aurora 主备切换** | 低速流在切换期间可持续写入（按 60 s 滚动一次具备 `4 × 60 s = 240 s` 的 `cache` 缓冲余量）。高速流若在约 30 s 切换窗口内写满 `cache`（默认 4 个）未刷盘 Extent，因 `UpdateExtentFlushed` 无法提交会触发 S3 背压（`SealedOnly`）并暂停写入，直至 Aurora 恢复写服务。新的 Seal 与建流同样阻塞约 30 s。 | *（同左）* | *（同左）* |
| **优雅关闭 `SIGTERM`** | 存活的 Primary 执行 `isolate_self` 封口并刷盘至 S3（30 s 内完成即 RPO = 0）。在三 AZ 集群下会自动迁移到其他存活节点；即使单节点排空进入 `SealedOnly`/`Flushed`，一旦节点重新上线，`heartbeat_checker` 也会通过持久化元数据自动重开新 Epoch（`ReopenSealedOnly`）。仅非计划硬崩溃会保持 fail-closed。 | **RPO = 0。** 实验室 Fast 档：Primary 20/20/21 ms，Secondary 24/28/39 ms。 | **RPO = 0。** 实验室：Primary 18 ms，Secondary 4–5 ms（0 ms 切换）。 |

*客户端可见恢复时间。“热备（Spare）”指位于第三 AZ、且当前不承载该流副本的已启动 ExtentNode。*

实验室中活跃 Primary 故障切换的毫秒级拆解大致如下：`+0.4 ms` 客户端感知 TCP EOF；`+2.5 ms` StreamManager 收到 `Connection refused` 或 `UnknownStream`；`+2.8 ms` Secondary 封口完成；约 `+15 ms` 完成 Aurora/MySQL Epoch 递增及并行 `RegisterExtent`；因 Seal 响应已携带最新 Epoch 与 Primary，客户端跳过退避等待直接重试并成功写入。在 AWS 上 MySQL 步骤为跨 AZ 的 Aurora 提交，这是预留 15 ms 裕量的主要原因，整体仍在 ≤ 100 ms 目标之内。

---

## 恢复点目标（RPO）

| 故障场景 | RF = 1 | RF = 2 | RF = 3 |
|---|---|---|---|
| **单台 ExtentNode 崩溃或单 AZ 故障（副本跨 AZ 分布）** | ≤ `flush_interval_secs`（默认 60 s）。活跃 Extent 仅存在于该节点。 | **0。** 存活副本完成封口，StreamManager 立即下发 DR 刷盘命令上传 S3。 | **0。** 单 AZ 仅损失 1 个副本。写多数派为 2 副本：若丢失的是 Secondary，其余两台仍在线；若丢失的是 Primary，两台 Secondary 同时响应 Seal 并保留最高水位。 |
| **存活副本刷盘完成前，活跃 Extent 的所有内存副本全部销毁** | 同上（唯一副本即全部副本）。 | ≤ 一个刷盘周期。两台副本必须同时在刷盘窗口（规划值 30 s）内先后宕机。 | ≤ 一个刷盘周期，且仅当持有该 ACK 的全部副本均丢失时发生。只要仍有任一持有者内存存活，数据即未丢失；若无法凑齐 Seal 法定人数，Epoch 不会推进，日志不会被截断覆盖。 |
| **`UpdateExtentFlushed` 完成之后** | S3 Standard，设计年持久性 **11 个 9**，此时不再依赖 RF。若发生区域级 S3 灾难，除非配置了跨区域复制，否则对象将随之丢失。 | *（同左）* | *（同左）* |
| **整区域重启并清空所有节点内存** | 所有 RF 下的热数据 RPO 均为一个刷盘周期。副本因子无法抵御同时波及全部副本的关联故障；已落盘数据只要该区域 S3 存活即安全。 | *（同左）* | *（同左）* |

*仅统计已确认（ACK）数据。未 ACK 的在途写入由客户端重试并可能重复，不在本表统计范围内。*

---

## 数据可靠性（持久性）

数据刷入 S3 之后，所有 RF 配置的年度丢数概率均为 S3 的设计指标 `10^-11`。落盘之前的丢数概率取决于持有该字节的全部内存副本在暴露窗口内同时损毁的概率。规划基准采用单节点每 30 天发生一次非计划内存丢失（`λ = 12.2` 次/节点/年），用以综合代表进程崩溃、OOM 与宿主机退役（并非 AWS 官方统计值）；下文同时给出 7 天与 90 天档位便于按需缩放。

当 `RF >= 2` 的流丢失第一个副本后，存活副本需将封口后的 Extent 上传至 S3。规划上传窗口 `W = 30 s`（覆盖故障检出、Epoch 推进及同区域 S3 PUT 含重试）。独立 AZ 级整区内存丢失按每 AZ 每年 `0.1` 次（约十年一次）单独校核。

### 计算公式

令 `Y = 31,557,600 s`（365.25 天），`T` 为 `flush_interval_secs`，`W = 30 s` 为存活副本刷盘窗口，`R = 300 s` 为节点替换窗口。单流每年的期望已确认数据丢失秒数如下：

```text
RF = 1:              λ · (T / 2)
RF = 2:              2 · λ² · (W / Y) · (T / 2)
RF = 3, caught up:   [ λ · (λ · W / Y)²
                     + 2 · λ · (λ · R / Y) · (λ · W / Y)
                     + 2 · λ · (λ · R / Y)² ] · (T / 2)

end-to-end annual loss fraction = (lost seconds) / Y + 10⁻¹¹
nines = −log10(fraction)
```

`RF = 2` 仅在第一台副本宕机后的窗口 `W` 内第二台副本也宕机时才丢数。在规划基准（30 天、`T = 60 s`）下，该事件年发生率为 `2.8 × 10^-4`（约每 3,500 年一次），平均每次损失半个刷盘周期（30 s），折合 **8.5 ms/年**。（在第三 AZ 具备热备节点时，新 Epoch 约 35 ms 后即重新建立双副本，因此暴露窗口被锁定在 `W` 而非 `R`。）

`RF = 3` 包含三条三副本全毁路径：若 *Primary* 最先宕机（速率 `λ`），StreamManager 立即封口，两台 Secondary 在 `W` 内完成刷盘；若 *Secondary* 最先宕机（速率 `2λ`），LakeStream 不触发封口，而是以 2 副本降级态继续运行整个节点替换窗口 `R = 300 s`，直至第三台节点回归并由 `ReexpandDegraded` 恢复 3 副本。在此降级窗口 `R` 内，若剩余的 Secondary 第二个宕机，存活的 Primary 仍在 `W` 内刷盘；若 *Primary* 第二个宕机，fail-closed 机制 `fallback_seal_quorum(3) = 2` 会阻止 StreamManager 对唯一存活的 Secondary 执行封口或 DR 刷盘，使该最后副本在内存中滞留最长 `R`。即便按这一保守的 fail-closed 上界计算，规划基准下 RAM 层持久性仍达 **12.5 个 9（`10.8 µs/年`）**，远高于 S3 的 11 个 9，因此端到端持久性仍由 S3 决定，保持 **11 个 9**。（第三副本尚未同步完成的单个复制 RTT 仅涉及约 1 ms 数据，折合约 0.3 ns/年，相较 300 s 降级窗口可忽略不计；被隔离的滞后 Secondary 会在 `secondary_heal_grace_secs` 默认 5 s 后自动愈合。）

独立的单 AZ 故障在 `RF = 1` 下约增加 `3 s/年` 损失（`0.1 × 30 s`），在跨 AZ 分布的 `RF = 2` 与 `RF = 3` 下均远小于 1 毫秒/年，因此单机崩溃主导了 `RF = 1` 与 `RF = 2` 的总损失。关联性的整区域重启已单独列于 RPO 表，不纳入本泊松独立故障模型。

### 规划基准结果

| RF | 单流年均期望丢失量 | 仅 RAM 层（几个 9） | 端到端（含 S3，几个 9） |
|---|---:|---:|---:|
| 1 | `6.1 min (365 s)` | `4.94` | `4.94` |
| 2 | `8.5 ms` | `9.57` | `9.56` |
| 3（第 3 副本已追平） | `10.8 µs` | `12.47` | **`10.99（11）`** |

*`T = 60 s`、`W = 30 s`、`R = 300 s`、`λ = 12.175 次/节点/年`（MTTF 30 天）。“仅 RAM 层”不计 S3；“端到端”叠加 `10^-11`。*

### 敏感性分析

| 节点内存丢失间隔（MTTF） | 刷盘间隔 `T` | RF = 1 | RF = 2 | RF = 3（已追平） |
|---|---:|---|---|---|
| 7 天（`λ = 52.2 / 年`） | 60 s | 4.3 个 9 · 26 min | 8.3 个 9 · 155 ms | 10.4 个 9 · 851 µs |
| 7 天 | 10 s | 5.1 个 9 · 4.3 min | 9.1 个 9 · 26 ms | 10.8 个 9 · 142 µs |
| **30 天（规划基准）** | **60 s** | **4.9 个 9 · 6.1 min** | **9.6 个 9 · 8.5 ms** | **11.0 个 9 · 10.8 µs** |
| 30 天 | 10 s | 5.7 个 9 · 61 s | 10.3 个 9 · 1.4 ms | 11.0 个 9 · 1.8 µs |
| 90 天（`λ = 4.06 / 年`） | 60 s | 5.4 个 9 · 2.0 min | 10.4 个 9 · 0.94 ms | 11.0 个 9 · 0.40 µs |
| 90 天 | 10 s | 6.2 个 9 · 20 s | 10.8 个 9 · 0.16 ms | 11.0 个 9 · 0.07 µs |

*不同节点故障率与刷盘间隔下的端到端持久性与年均丢失量。存活副本刷盘窗口保持 `W = 30 s`（对 `T = 10 s` 偏保守），节点替换窗口保持 `R = 300 s`。缩短 `T` 可按比例降低丢失量。除 7 天极端档位受 300 s 降级窗口影响降至 10.4–10.8 个 9 外，`RF = 3` 均稳定在 S3 的 11 个 9 上限。*

---

## 写入可用性（Uptime）

当三个 AZ 各有一台已启动的热备 ExtentNode 时，只有当存活节点少于 2 台时，`RF = 2` 或 `RF = 3` 的流才会彻底无法写入；单节点故障仅产生短暂切换间隙，而无需等待整个节点替换完成。模型采用 5 分钟节点替换时间（`R = 300 s`）与单次切换间隙 50 ms（`g = 0.05 s`）。对于 `RF = 2`，流所在的 2 台副本每次崩溃各产生 1 次切换间隙（`2 · λ · g`）；对于 `RF = 3`，Primary 崩溃产生 2 次间隙（故障切换 + 节点回归时的 `ReexpandDegraded`），2 台 Secondary 崩溃各产生 1 次间隙（宕机时 0 ms，回归重扩约 40 ms），合计 `4 · λ · g`。

```text
u = λ · R / Y
time with fewer than 2 of 3 nodes up = (3 · (1 − u) · u² + u³) · Y

RF = 1 downtime = λ · R
RF = 2 downtime = overlap + 2 · λ · g
RF = 3 downtime = overlap + 4 · λ · g
```

`RF = 1` 的公式仅计入节点重启/替换等待时长（适用于同 Epoch 可恢复或优雅 `SIGTERM` 刷盘后自动重开的情况）。若发生硬崩溃清空内存，由于无法完成封口，流将持续不可写直至人工介入；因此 `RF = 1` 的估算小时数仅为下界，对外承诺应以 EC2 单实例 SLA（99.5%/月）为准。

| 节点内存丢失间隔（MTTF） | RF = 1 | RF = 2（含热备） | RF = 3 |
|---|---:|---:|---:|
| 7 天 | `4.3 h · 3.3 个 9` | `29 s · 6.0 个 9` | `34 s · 6.0 个 9` |
| **30 天（规划基准）** | **`1.0 h · 3.9 个 9`** | **`2.5 s · 7.1 个 9`** | **`3.7 s · 6.9 个 9`** |
| 90 天 | `20 min · 4.4 个 9` | `0.55 s · 7.8 个 9` | `0.95 s · 7.5 个 9` |

*由 ExtentNode 内存丢失导致的年均写入不可用时长（按 TCP 正常关闭 `g = 50 ms` 计算；若全部为无 TCP RST 的静默 EC2 黑洞故障，30 天 MTTF 下 `RF = 2` 约 `9.9 s/年` / 6.5 个 9，而 `RF = 3` 仅约 `5.2 s/年` / 6.8 个 9）。该指标与刷盘周期 `T` 无关；规划基准下多节点重叠宕机为 `1.3 s/年`，其余均为切换与重扩间隙。*

**为何表中 `RF = 3` 的年均切换耗时略高于 `RF = 2` 加热备（`3.7 s` vs `2.5 s`）：** 两者共享完全相同的三选二多节点重叠不可用时长（`1.3 s/年`）；在干净的 TCP RST 崩溃下，`RF = 2` 经由一次约 35 ms 的切换（`2λg`）即可迁移至热备节点并恢复满副本，无需回归封口；而 `RF = 3` 横跨全部三台节点，故障节点恢复上线时会再执行一次约 40 ms 的 `ReexpandDegraded` 封口以重建三副本（`4λg`）。但在非理想故障下该关系会立刻反转：面对无 TCP RST 的静默 EC2 黑洞，`RF = 3` 的不可用时长仅为 `RF = 2` 的约一半（`~5.2 s/年` vs `~9.9 s/年`），因为 Secondary 失联停顿为 `0 ms` 而非等待 500 ms `replication_timeout_ms`；此外，若 Secondary 在 Aurora 约 30 s 主备切换期间宕机或出现丢包/高延迟，`RF = 3` 可依靠剩余 2/3 多数派持续写入不受影响，而 `RF = 2` 则会阻塞。

上述约 7 个 9 属于针对独立节点故障（带热备）的工程估算，并非 AWS 合同 SLA。对外承诺 **月度 99.99%** 可用性（每月约 4.4 分钟预算）远高于 `RF = 2` 与 `RF = 3` 的工程损耗，并与 EC2 多 AZ SLA 和 Aurora Multi-AZ SLA 对齐。冷读可用性上限仍为 S3 Standard 的 99.99% 设计可用性。

若 `RF = 2` 不配置第三台热备节点，任一副本宕机即导致写入暂停。按规划故障率与 5 分钟替换计算，年不可用时长约 2 小时（约 99.98%），无法满足 99.99% 目标。`RF = 3` 在恰好三台节点上则无需第四台节点即可满足上述公式：单节点宕机后仍保留 2 副本写多数派。

---

## 建议对外公布的 SLA 指标

| | RF = 1 | RF = 2 | RF = 3 |
|---|---|---|---|
| **活跃流写入 RTO（单 EN 或单 AZ）** | 尽力而为；硬崩溃需运维介入恢复 | **≤ 100 ms**（前提：另一 AZ 存在已启动的热备节点） | Secondary **0 ms**；Primary **≤ 100 ms** |
| **空闲流 Primary RTO** | 尽力而为 | 默认 ≤ 10.5 s；Fast ≤ 2.5 s | 默认 ≤ 10.5 s；Fast ≤ 2.5 s |
| **单 EN 或单 AZ 故障 RPO** | 60 s | **0** | **0** |
| **已确认字节持久性** | 规划基准下 4.9 个 9 | 规划基准下 9.6 个 9 | 第 3 副本应用批次后达 **11 个 9（S3）** |
| **建议承诺的写入可用性** | 月度 99.5% | **月度 99.99%**（至少跨 3 AZ 部署 3 台 ExtentNode） | **月度 99.99%**（Secondary AZ 故障无写入停顿） |

*适用于本文拓扑的对外 SLA 表述。持久性一行基于规划基准（30 天内存丢失间隔，60 s 刷盘周期）。*

> **副本放置是前提条件。** 上述 `RF = 2` 与 `RF = 3` 指标仅在每个节点正确注册各自 `availability_zone` 且 `RF = 2` 具备第三台存活 ExtentNode 时成立。若副本落在同一 AZ，则共享同一故障域，单 AZ RPO 将退化为一个刷盘周期；仅有两台节点的 `RF = 2` 在单节点替换全程都会暂停写入。

---

## 参考来源

- LakeStream 故障切换实测、法定人数与刷盘默认值：[docs/sla.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/sla.md) 与 [docs/design.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/design.md)。三节点实测基于 commit `b4480d8`。写法定人数与 `fallback_seal_quorum` 实现位于 `components/stream-manager/src/store.rs`；`flush_interval_secs` 默认 60、`replication_timeout_ms` 默认 500 定义于 `components/common/src/config.rs`；`RF >= 2` 的 Primary Seal 探测超时为 100 ms（`PRIMARY_SEAL_PROBE_TIMEOUT`）。
- Amazon EC2 服务级别协议（2022 年 5 月 25 日更新）：单实例月度 99.5%，跨两个及以上 AZ 部署月度 99.99%。[aws.amazon.com/compute/sla](https://aws.amazon.com/compute/sla/)。
- Amazon S3 数据保护：S3 Standard 设计年持久性 99.999999999%，设计可用性 99.99%，跨至少三个 AZ 存储。[Data protection in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html)。
- Amazon Aurora 服务级别协议（2025 年 3 月 12 日更新）：跨两个及以上 AZ 部署集群月度 99.99%。[aws.amazon.com/rds/aurora/sla](https://aws.amazon.com/rds/aurora/sla/)。

---

*规划故障率、30 s 存活副本刷盘窗口、5 分钟节点替换时间与 15 ms AWS 延迟裕量均为模型输入假设，并非 AWS 区域实测值，也非 EC2 官方故障统计。可按上述公式替换 `λ` 与 `T` 重新计算持久性表格。*
