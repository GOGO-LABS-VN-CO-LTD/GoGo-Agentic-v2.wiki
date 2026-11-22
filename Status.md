# Status

Trạng thái tại 2026-11-23. `origin/develop` = `c9d7ccf` (#103).

## Đã merge 2026-11-22 → 23

| PR | Nội dung | Merge |
| --- | --- | --- |
| #94 | A3 S10 production reasoning root + durable Brain audit | `6d54107` |
| #97 | Trusted admission S3 ledger + publisher | `905bbaa` |
| #98 | G5 #18 slice 1 — CLI process lifecycle (dormant) | `a752b0f` |
| #99 | G4 S4b — policy cho Effects/Reasoning | `63f35b8` |
| #100 | Trusted admission S4 — shadow E2E, docs-only skip, master invalidation, sweep hằng ngày | `b611a6b` |
| #101 | G4 S5 — RLS matrix 2.728 ô, GATE_CASES 52/52 operation | `49cbfb5` |
| #102 | A3 S2 — side-door, JWT fixture (D-3), cleanup, BR-18 (dormant) | `a76bb0e` |
| #103 | G5 #19 slice 2 — worktree lease (dormant), shard `integration-g5-workspace` | `c9d7ccf` |
| #104 | Runner job guard (R03-SEC-01b) | `3d8e60b` |
| #105 | Trusted admission producer identity per event (TA-NEW-01/01b) | `87ef996` |
| #106, #107 | Docs (host controls; ADR 0001/0004 citations) | `2682140`, `df552e7` |
| #108 | KVM probe (PASS: KVM usable, 6 GiB prealloc ok, headroom 986 MiB) | `ccba0f7` |
| #109 | Guest run split + KVM step + download timeout | `8bcd300` |
| #112 | CI job `v2` chạy trên Blacksmith | `af76f57` |

## Đang mở

| PR | Nội dung | Trạng thái |
| --- | --- | --- |
| #110 | Guest image builder | Astra (SA) sửa phần còn lại sau confirm |
| #111 | C1 closed Brain ports | Astra (SA) sửa phần còn lại (guard bị nới F-06) |
| #113 | G4 S6a-2 snapshot store + migration 0032 | Sol sửa vòng 1; cần Owner ký sha256 migration |
| #114 | G4 S6a-1 authority + executions | Astra review vòng tìm; cần CODEOWNER |

## Rehearsal R0 (2026-11-23, mốc `c9d7ccf`)

- Baseline: 8/8 suite CI exact SHA xanh, 1042 pass / 0 fail, PostgreSQL + Temporal + Docker thật (run 45049461704).
- Integration matrix 9 luồng: 2 PASS (E3), 1 PARTIAL, 6 BLOCKED.
- Golden Scenario: **không PASS E2E** — bước 3, 5 PASS ở biên; bước 6 EXPECTED_DENY (`submitExecution` → `policy_unavailable`); bước 7, 8 NOT_IMPLEMENTED; còn lại BLOCKED vì thiếu production composition root.
- GO/NO-GO: Isolated DEV **GO** · Owner-supervised pilot **NO-GO** · Full cutover **NO-GO**.
- Điểm: code quality 9.5/10 · production readiness 5.5/10.
- Báo cáo đầy đủ: [[Rehearsal-R0]] · Evidence: [[Evidence]].

## Security (audit P0/P1 2026-11-22 + cập nhật)

| Finding | Trạng thái |
| --- | --- |
| CI-62-01 / CI-71-01 | P1 mở — trusted admission chạy live shadow E2E (#107); còn guest pin, App key + ownerIds, O-3 |
| R03-SEC-01 | P2 mở — chờ #82 S5 (sau O-7) |
| R03-SEC-01b | **CLOSED — VERIFIED** (group restriction, canary âm, hook, A1/A1b/A3) |
| X-01 (agent = admin Owner) | P1 mở — kế hoạch O-7 đã chốt, chờ rollout |

## Chờ Owner

O-7 rollout · ký bước B guest image · CODEOWNER #114 + migration 0032 · capture container A3 (D-11) · tiêu chí pilot OD đã chốt (OD-4 O-3 trước S1, OD-5 Brain hẹp, C1 tới 2026-12-31).
