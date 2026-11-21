# Owner-Decisions

Nguyên văn theo ngày: `dev/policy/decisions-log.md` (số dòng là tại 2026-11-21, có thể dịch chuyển khi log dài thêm; tra bằng `rtk grep -n '<từ khoá>' dev/policy/decisions-log.md`).

## Quyết định V2, 2026-11-21

| Ngày | Quyết định (rút gọn) | decisions-log |
| --- | --- | --- |
| 2026-11-21 | Nơi lưu trữ duy nhất = GitHub Wiki của repo V2; org nâng GitHub Team để bật wiki private; nháp ở `dev/handoffs/agentic-v2/wiki/` | dòng 5 |
| 2026-11-21 | Chia việc xen kẽ: Opus code ngang Sol, Fable review ngang Astra; reviewer khác người viết; thay `no-fable-unless-asked` cho V2; vẫn 1 vòng tìm + 1 vòng xác nhận | dòng 6 |
| 2026-11-21 | G4 V2-014 (#15) theo thiết kế Fable; chấp nhận 5 mặc định OQ-1..OQ-5 (V1 ACL owner→owner, member→employee, viewer→employee read-only; grant gốc chỉ Owner của scope qua provisioning; nhánh `feature/GOGO-14-v2-agent-access`; đổi policy: digest cũ không đọc gì tới khi redeploy; deny receipt chỉ owner/admin scope đọc) | dòng 7 |
| 2026-11-21 | R02: giới hạn ≤20 lượt gọi model **mỗi lượt chạy** (phương án A), trần OpenRouter $5 cho cả cửa sổ; lượt trước quyết định (tổng >20) được chấp nhận | dòng 8 |
| 2026-11-21 | `BRAIN_REAL_GATE0` là biến repo GitHub (không SSM); Owner duyệt trước có điều kiện: DEV bật `approved` khi #70 merge và #69 verdict clean, báo Owner khi bật; tắt = đổi giá trị hoặc xoá biến | dòng 9 |
| 2026-11-21 | Owner ký Gate 0 run `20261121T022238Z` @`da542f8`: giữ trần Cognee 2 CPU / 3 GiB / 10 GiB, S-1..S-9; `SEARCH_MS=1000`, `INGEST_MS=120000`, `REBUILD_MS=120000`, driver ≤30 phút/ngày; ghim OpenAPI `03806e12…fdc01`; chấp nhận rủi ro phase a 0 worker | dòng 10 |
| 2026-11-21 | R02 trần giá OpenRouter theo từng route (BLK-R02-PRICE, A): synthesis `openai/gpt-6.2-astra` $8/$40 mỗi M token, investigator $5/$30; trần $5 và ≤20 lượt không đổi | dòng 11 |
| 2026-11-21 | Gate 0 phase a đo baseline 0 CI worker (BLK-G0-A, A) vì CI V2 đã rời mini; báo cáo ghi "CI interference not measured by phase a" | dòng 12 |
| 2026-11-21 | Chấp nhận ADR 0004 có điều kiện, digest `d054fc03…`; thêm BR-27..BR-33; ADR accepted là gate trước merge adapter R03; PM/Architect/Security là disposition của agent, không phải chữ ký người | dòng 13 |

## Quyết định V2, 2026-11-19..2026-11-20 (nền)

| Ngày | Quyết định (rút gọn) | decisions-log |
| --- | --- | --- |
| 2026-11-20 | Chính sách blocker READY/CONDITIONAL/BLOCKED: BLOCKED chỉ khi không có phương án an toàn + có bằng chứng; mỗi blocker có ID, AC, bằng chứng, cách gỡ; cấm "waiting for Owner" chung chung; AC `[M]` cần real-data = `CHECKPOINT-GATED` | dòng 14 |
| 2026-11-20 | Chốt 12 mục §7 A3 rev2 (doc digest `a2645fa3…b140d`, DAG 173 `912abd1c…a55df8`): ADR 0004 accepted trước merge adapter; real-path test cho forged-call/mixed-hits; Gate 0 đo rồi Owner duyệt trước `BRAIN_REAL_GATE0=approved`; real-data host DEFER; không Hindsight, ngân sách thêm 0; local-only egress; `admit-synthetic` cho R03 test-only | dòng 15 |
| 2026-11-20 | Cognee chạy self-host trên Mac mini **chỉ để test** (R03 real); Owner duyệt pre-install A-1..A-6 (Fable rev 2) | dòng 26-30 |
| 2026-11-20 | Test thật trước merge là bắt buộc (G3P): R02 giữ CLI và thêm OpenRouter cho bước cần identity xác minh, ≤20 lượt, ≤$5, Owner duyệt live trong lượt chạy thật | dòng 28-31 |
| 2026-11-19 | Plan v2 duyệt CORE ONLY; A1 (branch/baseline), A2 (repo riêng `GoGo-Agentic-v2`, issue #167–#207 thành #1–#41, V2 ở root) | `plan-v2-addendum-A1.md`, `A2.md`; (chưa tra số dòng log) |
| 2026-11-19 | Agentic `test` về lại Mac mini (Colima) — về sau CI V2 chuyển sang Sengi/Blacksmith (#65/#67) | dòng 43 |
| 2026-11-19 | ADR 0001–0003 Owner ký 4 vai | ADR 0003 Dispositions |

Ghi chú: biến repo `BRAIN_REAL_GATE0=approved` đặt 2026-11-21 10:53 ICT bởi Owner (gh variable set) sau khi #70 merge (`cac0c89`) và #69 kết thúc vòng review (Astra SA sửa finding cuối F-06 tại `73c150b`, không có vòng ba theo policy). F-41 (P2) phát hiện sau đó ở bước rebase #64, đã sửa `cfaf740`.

Khoản mục sau không có dòng log riêng đã đọc: "Owner chọn Sengi cho `v2` và `integration-temporal`" (STATE.md, #67) và "Owner yêu cầu cắt thời gian CI Temporal" (PR body #71/#72).

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: `dev/policy/decisions-log.md` (dòng 5–15, 26–31, 43), `dev/handoffs/agentic-v2/STATE.md`
