# Evidence

## Gate 0 (ký 2026-11-21 09:27 ICT)

Run `308a75dfd2014f5ba4b8aa5c4b1f7a10` (thư mục `20261121T022238Z`), host Maxs-MacMini, SHA `da542f83b743371841554f5f66fcd2ff40e8cf4c`. Mọi ô MEASURED, evidence complete: yes, scoped cleanup verified: yes.

Image: cognee `cognee/cognee:1.6.10@sha256:b000b272…d6906`; node `node:22.22.2-alpine@sha256:8ea2348b…683f`; postgres `pgvector/pgvector:0.8.1-pg17`; temporal `temporalio/server:1.32.2`; temporal-schema `temporalio/admin-tools:1.32.2`.

| Phase | Host RSS (GB) | Host CPU (% core) | Cognee RSS (GB) | Cognee CPU (% core) | Swap Δ | Ingest (ms) | Cold start (ms) | Max search (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| a (baseline, 0 worker) | 13.01 | 55.0 | — | — | 0 | — | — | — |
| b | 13.19 | 145.7 | 0.68 | 100.0 | 0 | — | 12598 | — |
| c | 13.24 | 218.4 | 2.62 | 205.0 | 0 | 21689 | — | — |
| d | 12.71 | 184.0 | 2.49 | 162.5 | 0 | — | — | 215 (100 search) |
| e | 12.72 | 229.3 | 2.50 | 164.8 | 0 | — | — | 184 (100 search) |

| Stop rule | Ngưỡng | Đo được |
| --- | --- | --- |
| Cap | Cognee ≤ 2 CPU / 3 GiB / 10 GiB | RAM đỉnh 2.62 GB (~19% dư); CPU chạm trần khi cognify; footprint 1.73 GB + 0.81 GB model |
| S-1/S-2 | 0 CI worker trước và trong b–e | 0 |
| S-3 | host ≥ 40 GiB, Colima ≥ 8 GiB free | min 63.0 GB / 13.5 GB |
| S-4 | swap ≤ 512 MiB, tăng ≤ 256 MiB | đỉnh 120 MB, tăng 0 |
| S-5 | host memory free ≥ 25% | min 58% |
| S-6 | Colima PSI some avg60 ≤ 10 | đỉnh 0.09 |
| S-7 | ingest ≤ 600 s, search ≤ 5 s | 21.7 s / 215 ms |
| S-8 | 0 Cognee OOM | 0 |
| S-9 | mini và Colima reachable | đạt |

brain-real budgets: `SEARCH_MS=1000`, `INGEST_MS=120000`, `REBUILD_MS=120000`, driver ≤30 phút/ngày. OpenAPI pin sha256 `03806e124e1c1b7ebde3546155f9fa0beb29217879324006555c29188fdfdc01`.

**Sign-off:** CI interference not measured (phase a baseline 0 worker, BLK-G0-A) · Owner approved the DEV proposal in session · 2026-11-21 09:27 ICT. `BRAIN_REAL_GATE0=approved` đặt 2026-11-21 10:53 ICT bởi Owner (gh variable set) sau khi #70 merge (`cac0c89`) và #69 kết thúc vòng review (Astra SA sửa finding cuối F-06 tại `73c150b`, không có vòng ba theo policy). F-41 (P2) phát hiện sau đó ở bước rebase #64, đã sửa `cfaf740`.

Thăm dò thụ động phase a trước đó (02:16–02:46 ICT, 180 mẫu/10 s): `gate0/mini-phase-a-20261121T0216.csv`.

## R02 real-node (#55, merged `c67d025`)

| | FAIL-before | PASS-after |
| --- | --- | --- |
| Code | `1b69606` + baseline patch v3 (sha `080bd5f6…`), `V2_REAL_NODE=g3-verified-author-before` | `658ee24`, `V2_REAL_NODE=g3-verified-author` |
| Kết quả | Challenger vào queue với `independent_served_family_unverified` (identity_unverified) sau 2 lượt CLI; không dispatch challenger; 2 calls, reserved 0 | critique `passed`, admission `open`, 8 calls, reserved 712704 micros, OpenRouter known $0, 0 unknown charge |
| Vai trò | supervisor Codex `gpt-6.2-astra` (attested_requested); investigator **Codex** `gpt-6.2-sol` (attested_requested) | supervisor Codex `gpt-6.2-astra`; investigator OpenRouter `openai/gpt-6.2-sol` (provider_reported); challenger Claude `claude-fable-5-2` (provider_reported); synthesis OpenRouter `openai/gpt-6.2-astra`; 4 critique slot |
| Plan digest | — | `b943ee10…` (Owner duyệt) |
| Log | `r02-run-baseline-FAILBEFORE-1b69606.log` | `r02-run-candidate-PASS-658ee24.log` |

Chạy 2026-11-21 10:31 ICT (cửa sổ `v2-r02-candidate-20261120` / `v2-r02-baseline-20261120`); egress sidecar đã gỡ. Bằng chứng đầy đủ nằm trong PR body #55.

## Vị trí log

| Loại | Đường dẫn (`dev/handoffs/agentic-v2/`) |
| --- | --- |
| Gate 0 report ký | `gate0/report-20261121T022238Z.md` |
| R02 | `r02-run-*.log`, `r02-live-baseline-v3.patch`, `r02-state/`, `realnode-*.log` |
| Review Codex | `review-*.out`, `sol-*.out`, `astra-*.out` |
| CI | `ci-*.log`, `ci-*-excerpt.txt` |
| Integration | `it-*.log`, `g2-*.log`, `v2repo-*.log` |
| Cognee mini | `cognee-mini-evidence/` |
| Issue/sync | `issues*/`, `issue-transfer-map.tsv`, `renumber/` |
| Chi phí | `usage-ledger.md` |

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: `gate0/report-20261121T022238Z.md`, `r02-run-candidate-PASS-658ee24.log`, `r02-run-baseline-FAILBEFORE-1b69606.log`, `STATE.md`

## Rehearsal R0 (2026-11-23, mốc c9d7ccf)
Workspace: `dev/handoffs/agentic-v2/rehearsal-R0-af76f57/` — inventory.md, test-results.md (+addendum c9d7ccf), integration-matrix.md, golden-scenario.md, failure-injection.md, security-gates.md, resource-usage.md, blockers.md, addendum-c9d7ccf.md, final-report.md, ci/ + ci-c9d7ccf/ (log job đúng SHA). CI receipts: run 45046434922 @af76f57, run 45049461704 @c9d7ccf. Audit P0/P1: `audit-p0p1-20261122.md` (+ phụ lục R03-SEC-01b, TA E2E, A1/A1b/A3).
