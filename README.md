# Yuanfei Tang · tangyf07

哈工大 · 数据科学与大数据技术

**C++ / Systems Software · Distributed Engineering**

Building systems software with attention to memory management, concurrency, fault recovery and correctness.

## Systems

Focus: **BatchLab → RucBaseLab → GameStream → SQLGuard**

| Repo | What it is | Run |
| --- | --- | --- |
| [BatchLab](https://github.com/tangyf07/BatchLab) | C++17 in-process inference request scheduler: multi-producer / single worker, bounded queue, dynamic batching, deadline-aware early dispatch, timeout drop and graceful shutdown. CPU toy network (256→32→4); no accelerator | `make -j2 && make test && make compare` |
| [RucBaseLab](https://github.com/tangyf07/RucBaseLab) | HIT database-kernel coursework on the RUCBase teaching framework, Lab 0–6: buffer pool and LRU replacement, B+ tree, two-phase locking with no-wait abort, query execution | `mkdir build && cd build && cmake .. && make -j` |
| [GameStream](https://github.com/tangyf07/GameStream) | Realtime game analytics: Kafka → Flink → Doris; event-time, dedup, checkpoint recovery; Golden Path | `docker compose up -d && bash scripts/demo_golden_path.sh` |
| [SQLGuard](https://github.com/tangyf07/SQLGuard) | Deterministic SQL write/execution gate (AST policy): `make seal` prints ALLOW/BLOCK + `rule_id` + evidence | `make seal` |

## Other work

[ChangeLake](https://github.com/tangyf07/ChangeLake) · [RetailDW](https://github.com/tangyf07/RetailDW) · [DataPilot](https://github.com/tangyf07/DataPilot) · [DocPilot](https://github.com/tangyf07/DocPilot) · [AgentOpsLite](https://github.com/tangyf07/AgentOpsLite)

- **ChangeLake** — Reproducible CDC lakehouse: MySQL → Flink CDC → Paimon on MinIO; schema evolution, recovery, backfill, time travel, reconcile, compaction
- **RetailDW** — Offline retail warehouse on PySpark (ODS→DWD→DWS→ADS): quality gates, refund semantics, `dt`-partition idempotent reruns, cross-layer GMV reconcile

## Correctness & engineering

- **BatchLab** — 10 functional and exception checks; bounded-queue rejection, expiry before dispatch, backend errors; bundled 45-run CPU comparison across batch limits and wait windows
- **RucBaseLab** — course tests for storage, index, query, transaction and concurrency
- **GameStream** — metrics keyed by `metric_id` / ADS tables; Golden Path six beats (incl. late/dup/kill-TM)
- **SQLGuard** — unsupported SQL fail-closed; seal cases are deterministic and evidence-bearing
