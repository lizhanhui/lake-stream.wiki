# Deployment on AWS: RTO, RPO, and Data Reliability

*4 December 2026 · Stream replication factor 1, 2, and 3 · Single region, Amazon S3 Standard · [中文](RTO-RPO-Reliability-zh-CN)*

## Contents

1. [Result](#result)
2. [Deployment this calculation assumes](#deployment-this-calculation-assumes)
3. [What is being measured](#what-is-being-measured)
4. [Recovery time](#recovery-time)
5. [Recovery point](#recovery-point)
6. [Data reliability](#data-reliability)
7. [Write uptime](#write-uptime)
8. [Figures reasonable to publish](#figures-reasonable-to-publish)
9. [Sources](#sources)

---

## Result

On one AWS region, **`RF = 2` is the zero-RPO configuration with a 100 ms active-write failover**, and **`RF = 3` is the configuration whose annual durability sits on S3**. `RF = 1` loses the open extent on any node crash and does not fail the stream over by itself.

| | RF = 1 | RF = 2, with a spare AZ | RF = 3 |
|---|---|---|---|
| **Write RTO, active stream, TCP close** | No automatic failover | ≤ 100 ms *(lab 26–36 ms)* | Secondary 0 ms. Primary ≤ 100 ms *(lab 23–33 ms)* |
| **Write RTO, idle primary** | Stuck until that node returns | ≤ 2.5 s fast profile, ≤ 10.5 s default | Same as RF = 2 |
| **RPO, one node or one AZ** | ≤ 60 s acknowledged | **0 records** | **0 records** |
| **Acknowledged data lost per stream-year** | `6.1 min` | `8.5 ms` | `10.8 µs` on the RAM layer |
| **End-to-end durability** | **4.9 nines** | **9.6 nines** | **11 nines (S3)** |
| **Write downtime from node loss** | About 1.0 h/year if the same epoch resumes. A RAM wipe stays failed closed. | `2.5 s/year` (**7.1 nines**) | `3.7 s/year` (**6.9 nines**) |
| **Availability figure to cite** | 99.5% monthly *(EC2 instance SLA)* | **99.99% monthly** | **99.99% monthly.** A secondary AZ adds no write pause. |

*Planning case: one unplanned RAM loss per ExtentNode every 30 days, `flush_interval_secs = 60`, 30 s to flush a surviving replica, 5 min to replace a node, three warm ExtentNodes across three AZs. Durability nines are `−log10` of the annual fraction of acknowledged time lost, including S3's `10^-11` design loss after flush.*

---

## Deployment this calculation assumes

- **One AWS region.** ExtentNodes are EC2 instances, or pods on EC2, with at least one node already running in each of three Availability Zones.
- `availability_zone` is set per node, so `Allocator::select_fault_domain_diverse` places the replicas of a stream in different zones.
- **The hot extent is replicated RAM.** There is no local disk WAL. A process restart, instance stop, or host loss discards that replica.
- **Sealed extents are uploaded to Amazon S3 Standard** in the same region (design durability 99.999999999% of objects over a year, design availability 99.99%, data kept across at least three AZs).
- **Stream metadata** (epoch, extent catalog, replica set) is in **Amazon Aurora MySQL**, deployed across at least two AZs. Aurora's Multi-AZ SLA is 99.99% monthly. Failover is typically on the order of 30 seconds and blocks new seals, stream creates, and `UpdateExtentFlushed` ACKs. Appends to an already-registered extent keep going until the stream fills its `cache` (default 4) unflushed extents and hits S3 backpressure.
- **At least two stateless StreamManager processes.** Only the leader runs heartbeat expiry and proactive failover. The leadership lease is 10 s.
- **Storage class is S3.** `flush_interval_secs` defaults to 60. `replication_timeout_ms` is 500. The primary seal probe is 100 ms for `RF >= 2` and the full SM request timeout (2 s) for `RF = 1`. Shutdown flush budget is 30 s.

> **Note:** Two clocks are kept apart below. Failover times come from the protocol and from the three-node lab in [docs/sla.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/sla.md) (commit `b4480d8`), with about 15 ms added for same-region cross-AZ RPC and an Aurora commit. Durability and the engineering uptime estimate use a planning crash rate. AWS does not publish an EC2 restart rate. The EC2 instance SLA (99.5% monthly) and the multi-AZ EC2 SLA (99.99% monthly) are credit floors, not that crash rate.

---

## What is being measured

**Write RTO** is the gap between the last successful append ACK before a fault and the next successful ACK. **Read RTO** is the same gap for a successful read. **RPO** is acknowledged data that cannot be recovered. Bytes still in flight, not yet ACKed, are the client's retry window and are not counted as loss.

A client ACK is returned only after a write quorum of `RF/2 + 1` replicas holds the record: the primary, plus `RF/2` secondaries.

| RF | Write quorum | Where the ACK'd byte lives | Seal quorum if the primary is gone |
|---:|---:|---|---:|
| 1 | 1 | The primary only | 1, and there is no secondary to answer |
| 2 | 2 | Primary and the only secondary | 1 secondary |
| 3 | 2 | Primary and at least one secondary. The other secondary usually applies the same batch within a replication round-trip. | 2 secondaries |

*Copies of an acknowledged byte before it is flushed. Seal quorum is the number of secondaries StreamManager must hear from when the primary is unreachable: `fallback_seal_quorum(rf) = rf - (rf/2 + 1) + 1`.*

If fewer secondaries answer than the seal quorum, StreamManager does not advance the epoch. That is fail-closed: the log is not silently shortened. For `RF = 3`, sealing only one secondary would leave the dead primary and the other secondary able to form a write quorum, so a single secondary response is rejected.

Time-based seal limits how long an acknowledged byte stays only in RAM. On a stream that seals because of the flush interval, the open extent's age at a random crash is treated as uniform on `[0, T]`, so the average loss is `T/2`. Streams that roll extents on size lose less than this bound. The figures below are the slow-stream bound.

---

## Recovery time

Lab write gaps below are the min/median/max inter-ACK gaps from [docs/sla.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/sla.md) at `b4480d8`, across 24 failover runs. Those runs lost 0 of 461,702 acknowledged records. The AWS allowance adds about 15 ms on paths that wait for cross-AZ RPC and an Aurora commit. Paths driven by a timer (the 100 ms primary probe, the 500 ms replication timeout, and the heartbeat) do not grow with round-trip time.

Heartbeat profiles: **fast** is `heartbeat_interval_ms = 1000` and `heartbeat_check_interval_ms = 1000`. **Default** is `5000` and `3000`. Idle-primary detection is about `1.5 × heartbeat + check`, which is why the goals are `2.5 s` and `10.5 s`. The lab came in faster (about `1.2 s` and `6.2 s`).

| Failure | RF = 1 | RF = 2 with a spare | RF = 3 |
|---|---|---|---|
| **Active write, TCP close or `SIGKILL`** | No automatic failover. The 2 s primary probe fails, seal quorum has nobody to ask, and the epoch stays put. | **≤ 100 ms.** Lab, fast profile: primary 26/27/30 ms, secondary 31/34/36 ms. Default profile: 26/27/29 ms and 29/30/36 ms. | **Secondary: 0 ms failover** (lab write gap 4–6 ms, inside normal latency). **Primary: ≤ 100 ms.** Lab 23/24/27 ms fast, 24/27/28 ms default. |
| **Active write, host disappears with no TCP reset** | Same stuck state after the 2 s probe. | Secondary about **530 ms**, when the first `replication_timeout_ms` fires `HealReplica`. Primary about **150–200 ms** (100 ms probe, then secondary seal, MySQL, `RegisterExtent`). | **Secondary: 0 ms.** The other secondary still completes quorum. **Primary: about 150–200 ms.** |
| **Idle stream, primary dead** | Stuck until that ExtentNode returns with the epoch still intact. | **≤ 2.5 s** fast *(lab 1.20–1.24 s)*. **≤ 10.5 s** default *(lab 6.22 s)*. | Same as RF = 2. |
| **Idle stream, secondary dead** | — | **≤ 300 ms.** The primary's downstream reader sees EOF and calls `HealReplica`. Lab 60–237 ms fast, 55–57 ms default. | **0 ms.** Quorum stays intact, so the idle secondary is not evacuated. |
| **One AZ unreachable, warm ExtentNodes in the other AZs** | If the only replica was in that AZ, writes stay down and the open extent is unrecoverable. | Same as one replica crash, because the spare is already up. | Secondary AZ: **0 ms**. Primary AZ: same as a primary crash. Restoring the third copy on rejoin is about **40 ms** *(lab restart gap 32–40 ms)* with 0 client write errors. |
| **RF = 2 with only the two replica nodes** | — | `HealReplica` returns `SkippedNoSpare`. Writes pause until a node comes back. Quorum equals RF, so a single loss is a full pause. | — |
| **Tail read** | Follows the single node. | **≤ 50 ms** *(lab about 20 ms)*. | **≤ 50 ms**, and **0 ms** while any replica of the tail is still up. |
| **Read of a flushed extent** | Any live ExtentNode can read the object from S3. Cold-read availability follows S3 Standard's 99.99% design availability plus one healthy ExtentNode. | *(same)* | *(same)* |
| **StreamManager leader crash** | Appends on an already-registered extent continue (**0 ms** data-plane RTO). Create, seal, and idle-stream failover wait for a new leader: **≤ 13 s** default (10 s lease + 3 s check), **≤ 11 s** on the fast profile. | *(same)* | *(same)* |
| **Aurora failover** | Open-extent appends continue on slow streams (rolling every 60 s gives `4 × 60 s = 240 s` of `cache` headroom). High-throughput streams that roll `cache` (default 4) extents inside the ~30 s failover hit S3 backpressure (`SealedOnly`) because `UpdateExtentFlushed` cannot commit until Aurora accepts writes again. New seals and creates also stall for the failover window. | *(same)* | *(same)* |
| **Graceful `SIGTERM`** | The live primary runs `isolate_self`, seals, and flushes to S3 (RPO 0 if the flush finishes within 30 s). On a 3-AZ cluster it migrates to another live node; even after a single-node drain to `SealedOnly`/`Flushed`, `heartbeat_checker` automatically reopens a new epoch from durable metadata (`ReopenSealedOnly`) once an ExtentNode is up. Only an unplanned hard crash stays failed closed. | **RPO 0.** Lab write gap, fast profile: primary 20/20/21 ms, secondary 24/28/39 ms. | **RPO 0.** Lab: primary 18 ms, secondary 4–5 ms (0 ms failover). |

*Client-visible recovery. "Spare" means a warm ExtentNode in a third AZ that is not already a replica of that stream.*

The active primary path in the lab is roughly: TCP EOF at `+0.4 ms`, StreamManager gets `Connection refused` or `UnknownStream` by `+2.5 ms`, secondary seal by `+2.8 ms`, Aurora/MySQL epoch bump and parallel `RegisterExtent` by about `+15 ms`, and the client retries with no sleep because the seal response already carries the new epoch and primary. On AWS the MySQL step is an Aurora commit across AZs, which is the main reason for the 15 ms allowance. The ≤ 100 ms goal still covers that.

---

## Recovery point

| Failure | RF = 1 | RF = 2 | RF = 3 |
|---|---|---|---|
| **One ExtentNode crash, or one AZ, replicas in different AZs** | ≤ `flush_interval_secs` (default 60 s). The open extent existed on that node alone. | **0.** The surviving replica seals and StreamManager issues an immediate flush of the sealed extent. | **0.** One AZ removes one replica. Write quorum was two copies, and both remaining nodes are still up when the lost AZ was a secondary. When the lost AZ was the primary, both secondaries answer the seal and the higher watermark is kept. |
| **Every RAM copy of the open extent is destroyed before the survivor flush completes** | Same as the row above. The first copy was the only copy. | ≤ one flush interval. Both replicas have to die inside the flush window (planning value 30 s). | ≤ one flush interval, and only when every replica that had stored the ACK is gone. If one holder still has RAM, the data is still there. If seal quorum cannot be formed, the epoch does not advance and the log is not truncated over the hole. |
| **After `UpdateExtentFlushed`** | S3 Standard. Design durability **11 nines** per year. RF no longer changes this term. A region-level loss of S3 takes the object with it unless the bucket is replicated cross-region. | *(same)* | *(same)* |
| **Whole region restarts and wipes RAM** | Hot RPO is one flush interval at every RF. Replication factor does not protect a failure that hits every replica at once. Flushed bytes survive if S3 in that region survives. | *(same)* | *(same)* |

*Acknowledged data. Unacked in-flight appends are retried by the client and can be duplicated; they are outside this table.*

---

## Data reliability

Once a byte is flushed, its annual loss probability is S3's design figure, `10^-11`, at every RF. Before that, loss is the chance that every RAM replica holding the byte is destroyed during its exposure. The planning rate is one unplanned RAM loss per ExtentNode every 30 days (`λ = 12.2` events per node per year). That stands in for crashes, OOMs, and host retirements. It is not an AWS statistic. A 7-day and a 90-day interval are shown so the result can be scaled.

After the first replica of an `RF >= 2` stream dies, a survivor must upload the sealed extent. The planning window for that upload is `W = 30 s`, which covers detection, the epoch bump, and a same-region S3 PUT of a modest extent with a retry. Independent AZ-wide RAM wipes are modeled separately at `0.1` per AZ per year (about once in 10 years).

### Formulas

`Y = 31,557,600 s` (365.25 days). `T` is `flush_interval_secs`, `W = 30 s` is the survivor flush window, and `R = 300 s` is the node replacement window. Expected acknowledged seconds lost per stream-year:

```text
RF = 1:              λ · (T / 2)
RF = 2:              2 · λ² · (W / Y) · (T / 2)
RF = 3, caught up:   [ λ · (λ · W / Y)²
                     + 2 · λ · (λ · R / Y) · (λ · W / Y)
                     + 2 · λ · (λ · R / Y)² ] · (T / 2)

end-to-end annual loss fraction = (lost seconds) / Y + 10⁻¹¹
nines = −log10(fraction)
```

`RF = 2` loses data only when the second replica dies inside `W` after the first. At the planning rate and `T = 60` that is `2.8 × 10^-4` events per year, about once in 3,500 years, and each event takes half a flush interval (30 s) on average: **8.5 ms per year**. (With a warm spare in a third AZ, the replacement epoch immediately opens on two copies again after ~35 ms, so exposure stays bounded by `W` rather than `R`.)

`RF = 3` has three triple-loss paths. If the *primary* dies first (rate `λ`), StreamManager seals immediately and both secondaries flush within `W`. If a *secondary* dies first (rate `2λ`), LakeStream keeps writing degraded on two replicas with zero seal for the full replacement window `R = 300 s` until a third node rejoins and `ReexpandDegraded` restores `RF = 3`. If the remaining secondary dies second during `R`, the live primary still flushes within `W`; if the *primary* dies second during `R`, fail-closed `fallback_seal_quorum(3) = 2` prevents StreamManager from sealing or DR-flushing the sole surviving secondary, leaving that copy in RAM for up to `R`. Even with that conservative fail-closed bound, the RAM layer alone is **12.5 nines (`10.8 µs/year`)** at the planning rate, which is stronger than S3, so the published number stays at **11 nines**. (Per-byte replication lag before the third replica applies a batch is only ~1 ms of data per event, ~0.3 ns/year, negligible beside the 300 s degraded-secondary window; a quarantined secondary is healed after `secondary_heal_grace_secs`, default 5 s.)

An independent AZ failure adds about `3 s/year` of loss at `RF = 1` (`0.1 × 30 s`) and well under a millisecond per year at `RF = 2` or `RF = 3`, because one AZ does not hold every copy when replicas are spread across zones. Node crashes dominate the `RF = 1` and `RF = 2` totals. A correlated regional restart is the separate row in the RPO table, not this Poisson model.

### Planning case

| RF | Expected loss / stream-year | RAM-only nines | End-to-end nines |
|---|---:|---:|---:|
| 1 | `6.1 min (365 s)` | `4.94` | `4.94` |
| 2 | `8.5 ms` | `9.57` | `9.56` |
| 3, third replica caught up | `10.8 µs` | `12.47` | **`10.99 (11)`** |

*`T = 60 s`, `W = 30 s`, `R = 300 s`, `λ = 12.175 / node / year` (MTTF 30 days). "RAM nines" ignore S3. "End to end" adds `10^-11`.*

### Sensitivity

| Node RAM-loss interval | Flush | RF = 1 | RF = 2 | RF = 3 caught up |
|---|---:|---|---|---|
| 7 days (`λ = 52.2 / year`) | 60 s | 4.3 nines · 26 min | 8.3 nines · 155 ms | 10.4 nines · 851 µs |
| 7 days | 10 s | 5.1 nines · 4.3 min | 9.1 nines · 26 ms | 10.8 nines · 142 µs |
| **30 days (planning)** | **60 s** | **4.9 nines · 6.1 min** | **9.6 nines · 8.5 ms** | **11.0 nines · 10.8 µs** |
| 30 days | 10 s | 5.7 nines · 61 s | 10.3 nines · 1.4 ms | 11.0 nines · 1.8 µs |
| 90 days (`λ = 4.06 / year`) | 60 s | 5.4 nines · 2.0 min | 10.4 nines · 0.94 ms | 11.0 nines · 0.40 µs |
| 90 days | 10 s | 6.2 nines · 20 s | 10.8 nines · 0.16 ms | 11.0 nines · 0.07 µs |

*End-to-end nines, and expected acknowledged loss, if the crash interval or the flush interval changes. Survivor flush window stays 30 s (conservative for `T = 10 s`) and replacement window stays 300 s. Shorter flushes cut loss in proportion to `T`. `RF = 3` stays on the S3 11-nine ceiling except on the 7-day rows, where the 300 s degraded-secondary window brings it to 10.4–10.8 nines.*

---

## Write uptime

With one warm ExtentNode already running in each of three AZs, an `RF = 2` or `RF = 3` stream is unable to accept writes when fewer than two of those three nodes are up. Single-node failures are a short failover gap, not the whole replacement. The model uses a 5 minute replacement (`R = 300 s`) and a 50 ms gap per transition (`g = 0.05 s`). For `RF = 2`, each of the 2 replica crashes incurs 1 failover gap (`2 · λ · g`). For `RF = 3`, a primary crash incurs 2 gaps (failover plus `ReexpandDegraded` on rejoin) and each of the 2 secondary crashes incurs 1 gap (0 ms while down, ~40 ms on rejoin), giving `4 · λ · g`.

```text
u = λ · R / Y
time with fewer than 2 of 3 nodes up = (3 · (1 − u) · u² + u³) · Y

RF = 1 downtime = λ · R
RF = 2 downtime = overlap + 2 · λ · g
RF = 3 downtime = overlap + 4 · λ · g
```

`RF = 1`'s formula counts time until the node is back. It describes a restart that finds the epoch still writable (or a graceful `SIGTERM` that flushed and reopened). A hard crash discards RAM, the seal cannot be completed, and the stream stays down until someone intervenes. Treat the `RF = 1` hours as a lower bound on the outage, and cite the EC2 instance SLA (99.5% monthly) as the contractual number.

| Node RAM-loss interval | RF = 1 | RF = 2 with spare | RF = 3 |
|---|---:|---:|---:|
| 7 days | `4.3 h · 3.3 nines` | `29 s · 6.0 nines` | `34 s · 6.0 nines` |
| **30 days (planning)** | **`1.0 h · 3.9 nines`** | **`2.5 s · 7.1 nines`** | **`3.7 s · 6.9 nines`** |
| 90 days | `20 min · 4.4 nines` | `0.55 s · 7.8 nines` | `0.95 s · 7.5 nines` |

*Expected write downtime per year from ExtentNode RAM loss (TCP-close crashes at `g = 50 ms`; if all crashes were silent EC2 blackholes without TCP RST, `RF = 2` at 30-day MTTF would be `~9.9 s/year`, 6.5 nines, versus `~5.2 s/year`, 6.8 nines for `RF = 3`). Flush interval does not appear. Overlap at the planning rate is `1.3 s/year`; the rest is failover and re-expansion gaps.*

**Why `RF = 3` shows slightly more annual gap time than `RF = 2` with a spare (`3.7 s` vs `2.5 s`) in this table:** both share the same 2-of-3 multi-node overlap (`1.3 s/year`), and on clean TCP-RST crashes `RF = 2` moves onto its warm spare in one ~35 ms step (`2λg`) with no rejoin seal, whereas `RF = 3` spans all three nodes and takes a ~40 ms `ReexpandDegraded` seal when a crashed node returns to restore three copies (`4λg`). That inversion disappears under non-ideal faults: on silent EC2 blackholes without TCP RST, `RF = 3` has roughly half the downtime of `RF = 2` (`~5.2 s/year` vs `~9.9 s/year`) because a secondary outage is `0 ms` instead of waiting `500 ms` for `replication_timeout_ms`; and if a secondary fails during an Aurora failover (~30 s) or suffers packet loss/delay, `RF = 3` keeps writing uninterrupted on its surviving 2/3 quorum while `RF = 2` stalls.

Those 7-nine figures are an engineering estimate against independent node loss with warm spares. They are not an AWS contractual SLA. A customer availability number of **99.99% monthly** (about 4.4 minutes of credit budget) sits well above this model for `RF = 2` and `RF = 3`, and it lines up with the multi-AZ EC2 SLA and the Aurora Multi-AZ SLA. Cold reads remain capped by S3's 99.99% design availability.

Without a spare, `RF = 2` is down whenever either replica is down. At the planning rate and a 5 minute replacement that is on the order of two hours per year, near 99.98%, which misses a 99.99% target. `RF = 3` on exactly three nodes does not need a fourth node for this math: one node down still leaves a quorum of two.

---

## Figures reasonable to publish

| | RF = 1 | RF = 2 | RF = 3 |
|---|---|---|---|
| **Write RTO, one EN or one AZ, active stream** | Best effort. Operator recovery after a hard crash. | **≤ 100 ms**, provided a spare node is up in another AZ | **0 ms** for a secondary. **≤ 100 ms** for the primary. |
| **Idle primary RTO** | Best effort | ≤ 10.5 s default, ≤ 2.5 s fast | ≤ 10.5 s default, ≤ 2.5 s fast |
| **RPO, one EN or one AZ** | 60 s | **0** | **0** |
| **Durability of acknowledged bytes** | 4.9 nines at the planning crash rate | 9.6 nines at the planning crash rate | **11 nines (S3)**, once the third replica has applied the append |
| **Write availability to offer** | 99.5% monthly | **99.99% monthly**, with at least three ExtentNodes across three AZs | **99.99% monthly.** Losing a secondary AZ does not pause writes. |

*Customer-facing statement for the deployment in this report. The durability row is the planning case (30-day RAM-loss interval, 60 s flush).*

> **Placement is part of the result.** These `RF = 2` and `RF = 3` numbers hold when each node registers its own Availability Zone and `RF = 2` has a third live ExtentNode. Replicas placed in one zone share that zone's fate, and the single-AZ RPO goes back to one flush interval. Two nodes at `RF = 2` pause the stream for the whole replacement.

---

## Sources

- LakeStream failover measurements, quorum, and flush defaults: [docs/sla.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/sla.md) and [docs/design.md](https://github.com/lizhanhui/lake-stream/blob/develop/docs/design.md). Lab cluster at `b4480d8`. Write quorum and `fallback_seal_quorum` are implemented in `components/stream-manager/src/store.rs`. Default `flush_interval_secs` is 60 and `replication_timeout_ms` is 500 in `components/common/src/config.rs`. The primary seal probe is 100 ms for `RF >= 2` (`PRIMARY_SEAL_PROBE_TIMEOUT`).
- Amazon EC2 Service Level Agreement, last updated 25 May 2022: 99.5% monthly for a single instance, 99.99% monthly for instances deployed across two or more AZs in a region. [aws.amazon.com/compute/sla](https://aws.amazon.com/compute/sla/).
- Amazon S3 data protection: S3 Standard is designed for 99.999999999% durability and 99.99% availability of objects over a given year, stored across a minimum of three AZs. [Data protection in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html).
- Amazon Aurora Service Level Agreement, last updated 12 March 2025: 99.99% monthly for a cluster deployed across two or more AZs. [aws.amazon.com/rds/aurora/sla](https://aws.amazon.com/rds/aurora/sla/).

---

*Planning crash rate, 30 s survivor-flush window, 5 minute node replacement, and the 15 ms AWS latency allowance are model inputs. They are not measurements from an AWS region and they are not EC2 failure statistics. Recompute the durability table by changing `λ` and `T` in the formulas above.*
