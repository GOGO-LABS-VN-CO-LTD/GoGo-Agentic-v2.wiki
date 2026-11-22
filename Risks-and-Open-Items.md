# Risks-and-Open-Items

Chính sách blocker (decisions-log 2026-11-20): mỗi blocker có ID, bằng chứng, cách gỡ; không dùng "chờ Owner" chung chung.

## Blocker / điều kiện mở

| ID | Nội dung | Bằng chứng | Cách gỡ |
| --- | --- | --- | --- |
| BR-32 BLOCKED (P1-C) | Candidate/ranking non-interference chưa có bằng chứng độc lập về partition isolation của các stage ẩn | `review-pr73.out:234` ("BR-32 remains BLOCKED under Owner condition P1-C until independent evidence"); matrix `fable-cognee-mini-design.md` §8.2 | Cung cấp bằng chứng partition-isolation độc lập theo hàng BR-32; validator ghi `searchCalls: 0` tới lúc đó |
| #64/#69 chưa merge | Adapter chỉ merge sau brain-real PASS | ADR 0004 điều kiện; Fable rebase review F-41 (P2): guard cấm `src` import `tools/openrouter-turn.ts`, repo chưa có composition root | Sửa F-41, rebase, brain-real PASS |
| #69 mở | BR-11/17 per-document delete, BR-12/mixed-hits live, BR-29 positive control; part 2b wiring | STATE.md | PR part 2b |
| V2-014 S2 | Migration `0026_policy.sql` và auth cần CODEOWNER sign-off + Astra | `gh issue view 15` | Sign-off khi S2 sẵn sàng |
| Issue #10, #7 | Giữ mở (hàng checkpoint) | STATE.md | Đóng theo AC khi có bằng chứng nghiệm thu |
| Phase C và hàng `[M]` | BLOCKED/CHECKPOINT-GATED: cần real-data; synthetic không thay thế | decisions-log dòng 15 | Quyết định real-data host sau core checkpoint |

## Rủi ro chấp nhận (residual)

| Rủi ro | Nguồn chấp nhận | Ghi chú |
| --- | --- | --- |
| **Self-asserted session settings**: tiến trình giữ `v2_app` tự đặt actor/role/channel/order proof; DB guard bắt sai đường code, không bắt tiến trình cố tình giả mạo | Fable design V2-014 (open item 1), #15 | Cần per-principal DB credentials hoặc signed settings; ngoài 014, thuộc trust boundary G1; theo dõi tới khi quyết |
| **Nhiễu CI chưa đo**: Gate 0 phase a là baseline 0 worker | Owner ký 2026-11-21 09:27 ICT, BLK-G0-A | CPU Cognee chạm trần khi cognify |
| Admission guard vs head transitions hiện có | #15 open item 2 | Việc đầu tiên của S2: chạy suite, transition hợp lệ bị chặn thì quay lại SA |
| Runtime dùng `v2_provision` (`src/persistence/commands.ts:825`, `src/planning/critique-ledger.ts:190`) | #15 open item 3 | S2 chuyển sang role `v2_runtime_admin` (đụng đường G3) |
| `goal_heads.admission_open` đặt được bởi principal có `command`/`dispatch` (`migrations/0003_control.sql:384-387`) | #15 open item 4 | Sửa bằng `goal_head_admission_guard` ở S2 |
| ADR 0004 PM/Architect/Security là disposition của agent, không phải chữ ký người | decisions-log dòng 13, 15 mục 1 | Cần chữ ký riêng nếu muốn bản "exact ADR 0004" |
| Lượt R02 trước quyết định mới tổng >20 lượt gọi | decisions-log dòng 8 | Đã chấp nhận |
| Docker Desktop VirtioFS stale handle khi xoá và tạo lại state dir | STATE.md R02 history | Runbook: dùng state path mới mỗi lượt |
| Grant chia sẻ xuyên scope không thể do chính grantor (khác scope) thu hồi; chỉ Owner của scope tài nguyên thu hồi hoặc grant hết hạn | Fable SA, thiết kế V2-014 Revision 3.1 (giữ thứ tự §2.4 để tránh existence oracle) | Task 035 có thể nới |
| Mac mini dùng chung runner CI; Cognee giới hạn 2 CPU / 3 GiB / 10 GiB | Gate 0 | S-1..S-9 stop rules ([[Evidence]]) |

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: `dev/handoffs/agentic-v2/STATE.md`, `review-pr73.out`, `fable-g4-v2-014-design.md`, `fable-r03-rebase-review.md`, `gate0/report-20261121T022238Z.md`, `dev/policy/decisions-log.md`

## Blocker từ Rehearsal R0 (2026-11-23)
| ID | Nội dung | Bằng chứng | Cách gỡ |
| --- | --- | --- | --- |
| R0-B1 | Không có production composition root/entry (reasoning root không có caller, ResolveEvidence/artifact writer thiếu) | R0 integration-matrix, root.ts:13-18 | G4 S6a PR-A/B/C/D (#114, #113, #111, PR-D) |
| R0-B2 | Execution deny-only, chưa có authorized launch/workspace, 019, probe macOS | R0 golden bước 6 EXPECTED_DENY | G5 #18/#19 integration slices, 019, probe macOS |
| R0-B3 | Gốc tin cậy chưa enforce (X-01, guest pin, App key, O-3, #82 S5) | security-gates.md | O-7 rollout → #110 → ký B → pin → key/ownerIds → O-3 |
