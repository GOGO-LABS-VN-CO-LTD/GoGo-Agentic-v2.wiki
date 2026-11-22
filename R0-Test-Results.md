# Phase 1 — Baseline test suite (R0, af76f57e5d529234f3240363628fb1ce8c269002)

Nguồn: receipt CI đúng SHA, run 45046434922 (push develop, 2026-11-22T16:54Z), tái sử dụng theo yêu cầu "không chạy trùng". Không chạy container trên MacBook. Dependency thật xác nhận từ log job (grep image): PostgreSQL `pgvector/pgvector`, Temporal `temporalio/server` + `temporalio/admin-tools`, `testcontainers/ryuk`; job v2 chạy trong `node:22.22.2` (Node v22.22.2, npm 10.9.7 theo package.json).

| Lệnh (package.json) | CI job | Job ID | Runner | Kết quả | Pass/Fail/Skip | Thời gian | Dependency thật |
|---|---|---|---|---|---|---|---|
| `npm ci + npm run check` | v2 | 137282028293 | blacksmith-4vcpu-ubuntu-2604 | success | 762/0/5 | 133s | node:22.22.2 container; PG/Temporal suites skip by env |
| `npm run test:temporal-workflow:it` | integration-temporal-workflow | 137282028341 | blacksmith-4vcpu-ubuntu-2604 | success | 17/0/0 | 83s | PostgreSQL + Temporal |
| `npm run test:launcher:it` | integration-launcher | 137282028373 | blacksmith-4vcpu-ubuntu-2604 | success | 4/0/0 | 44s | PostgreSQL + Temporal + Docker |
| `npm run test:g5-stop:it` | integration-g5-stop | 137282028401 | blacksmith-4vcpu-ubuntu-2604 | success | 13/0/0 | 84s | PostgreSQL + Docker (Linux) |
| `npm run test:temporal-brain:it` | integration-temporal-brain | 137282028405 | blacksmith-4vcpu-ubuntu-2604 | success | 3/0/0 | 35s | PostgreSQL + Temporal (Brain adapter giả) |
| `npm run test:it` | integration-postgres | 137282028406 | blacksmith-4vcpu-ubuntu-2604 | success | 183/0/0 | 83s | PostgreSQL |
| `npm run test:temporal-lifecycle:it` | integration-temporal-lifecycle | 137282028420 | blacksmith-4vcpu-ubuntu-2604 | success | 29/0/0 | 149s | PostgreSQL + Temporal |

Aggregate `integration` job 137282755374: success. Tổng: 1011 pass, 0 fail, 5 skip (5 skip đều trong v2 = các suite cần PG/Temporal, được chạy ở shard riêng).

Giới hạn: đây là E3 (CI exact SHA, dependency thật). Không có lượt chạy local riêng trong R0 vì đã có receipt cùng SHA; 5 skip của v2 là env-gated, không phải thiếu coverage.

## Addendum — mốc cuối R0: c9d7ccf3e82dcd7d96d0bb447bcb421733e4071c (= af76f57 + PR #103, merge theo lệnh Owner)
Run 45049461704 (push develop, 2026-11-22T17:26Z), runner Blacksmith, tất cả success:
| Suite | Job ID | Pass/Fail | Dependency thật |
|---|---|---|---|
| v2 (`npm run check`) | 137291216802 | 782/0 | node:22.22.2 |
| integration-postgres (`test:it`) | 137291216881 | 183/0 | pgvector/pgvector |
| integration-temporal-lifecycle | 137291216894 | 29/0 | PG + temporalio/server |
| integration-temporal-workflow | 137291217004 | 17/0 | PG + temporalio/server |
| integration-temporal-brain | 137291216963 | 3/0 | PG + temporalio/server (Brain adapter giả) |
| integration-launcher | 137291217008 | 4/0 | PG + temporalio/server + Docker |
| integration-g5-stop | 137291216888 | 13/0 | PG + Docker |
| **integration-g5-workspace (mới, #103)** | 137291216985 | 11/0 | pgvector/pgvector (PostgreSQL 17) |
Tổng tại mốc cuối: 1042 pass, 0 fail. Delta so với af76f57: chỉ PR #103 (G5 workspace/lease, dormant) + shard mới.
