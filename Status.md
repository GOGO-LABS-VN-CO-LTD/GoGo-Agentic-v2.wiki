# Status

Trạng thái tại 2026-11-22 chiều. `origin/develop` = `905bbaa` (#97).

## Đã merge hôm nay

| PR | Nội dung | Merge |
| --- | --- | --- |
| #55 | R02 real-node reasoning | `c67d025` |
| #66, #68, #70 | Gate 0 tooling | `8c7f1e8`, `ccb34f4`, `cac0c89` |
| #71 | Tách shard Temporal thành 2 | `3d23a41` |
| #72 | Timing ngắn trong integration test | `177dd25` |
| #73 | brain-real control plane trên develop | `dc229e6` |
| #76 | Temporal shards chạy trên Blacksmith | `c3032a9` |
| #77 | Failure summary đã redact | `e587d89` |
| #78 | `/tmp` tmpfs cho suite read-only | `52f9981` |
| #79 | Validator: warm-up, re-warm, SEARCH_MS mỗi counted search, Cognee 6 GiB, JWT secret mỗi run | `faefd87` |
| #64 | R03 part 1: BrainReadPort, gateway, boundary guard | `2773fc2` |
| #69 | R03 2a Cognee adapter + brain-real suite | `0cd1e57` |
| #80 | Drop committed pycache | `01f9370` |
| #75 | R03 2b trusted Brain Activity (BR-27 PASS) | `41dcfa7` |
| #90 | BrainRecord on every Brain turn (P2) | `07c9b04` |
| #92 | R01-a checks the product invariant first (P2) | `7e767a3` |
| #86 | AC prerequisites pinned in baseline (P2) | `d97d81d` |
| #87 | ADR 0001/0004 sync (P2) | `475b186` |
| #89 | NO_BRAIN cannot be chosen by data (P2) | `269d022` |
| #83, #84, #85, #88 | TA S1, R01-j/c, owner-decisions registry | `6af4bbc`, `3dd9d39`, `6735c09`, `30ab06b` |
| #93 | A3 S1: versioned C-OPS, read-only sampler, v2 contract dormant (2026-11-22) | `f426910` |
| #95 | Trusted admission S2: controller + executor (2026-11-22) | `e599849` |
| #96 | CI: feature branches run only via PR (no duplicate push run) | `a6b10fe` |
| #74 | G4 policy engine S1–S4a, migrations 0026–0029 (Owner: "xanh là merged") | `d16d859` |
| #91 | OpenRouter notice provider, migration 0030 | `b974ef9` |
| #94 | A3 S10: production reasoning root + durable Brain audit, migration 0031 | `6d54107` |
| #97 | Trusted admission S3: approval ledger + gogo-admission publisher (shadow, no key) | `905bbaa` |

## Đang mở

| Nhóm / task | PR | Trạng thái | Cổng còn thiếu |
| --- | --- | --- | --- |
| R03 2a Cognee adapter + brain-real suite | #69 (head `8fd91db`, base develop) | Dựng lại trên develop sau #64; Astra xác nhận R69-F-01..03 | CI, review clean, đề xuất 1 run brain-real chính thức trên head mới |
| R03 2b Activity wiring | #75 (draft) | Fable review clean (SA fix `a0f4acd`) | Rebase lên develop sau #69; chạy lại brain-real |
| G4 V2-014 access control | #74 (draft, head `2b4f924`) | S1–S3 xong, CI xanh; S2 CODEOWNER đã ký | S4a/S4b, S5, S6 (sau R03), S7; cắt `recovery/014` |
| Dọn `.pyc` lỡ commit trong #79 | #80 | Mở | CI |
| brain-real 12 dòng BLOCKED | #81 (issue) | Theo dõi | Xem issue |
| Trusted admission (CI-62-01, CI-71-01, R03-SEC-01, F-01) | — | Thiết kế Astra revision 2 xong | Kế hoạch PR nhỏ; App + environment đã tạo |

## brain-real

- Gate 0 ký lại ở 2 CPU / 6 GiB / 10 GiB (run `ba713d81`, SHA `09e7ef6`), Colima 10 GiB.
- Run chính thức `44899366622` (develop `faefd87`, candidate `012b32d`): validator chấp nhận, 21 PASS, 12 BLOCKED đúng thiết kế, 0 FAIL. Owner chấp nhận làm receipt cho #64/#69. Job đỏ tới khi đủ 33 dòng (#81).

## Owner đã làm / còn chờ

| Việc | Trạng thái |
| --- | --- |
| O-1 App `gogo-admission` (checks:write, metadata:read, chỉ repo này) + environment `trusted-admission` (chỉ `develop`) | Xong; private key chưa tạo (sau canary) |
| O-2 `enforce_admins` trên develop/master | Xong |
| O-6 runner group `brain-real` chỉ repo này + `brain-real.yml@develop` | Xác nhận |
| O-7 danh tính agent không admin | Chờ Owner tạo tài khoản |
| O-3 chuyển required checks sang `trusted-admission/<branch>` | Sau negative tests + E2E |

---
Nguồn: `dev/policy/decisions-log.md`, `dev/handoffs/agentic-v2/STATE.md`, `gh pr list` (repo V2).
