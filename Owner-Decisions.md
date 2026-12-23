# Owner-Decisions

Nguyên văn theo ngày: `dev/policy/decisions-log.md` (số dòng là tại 2026-11-21, có thể dịch chuyển khi log dài thêm; tra bằng `rtk grep -n '<từ khoá>' dev/policy/decisions-log.md`).

## Quyết định V2, 2026-11-23

| Ngày | Quyết định (rút gọn) |
| --- | --- |
| 2026-11-23 | Owner directive "Enforce Real Integration, Evidence-Driven Acceptance & Finish What We Start": Cognee bắt buộc, A3 33/33 PASS thật; mock không tính; P0/P1 cần FAIL-before/PASS-after/regression; 6 status chuẩn; DONE cần Owner acceptance; closed ports/NO_BRAIN chỉ là fail-closed |
| 2026-11-23 | **Không merge PR V2 nếu Owner chưa duyệt** (thay luật "đủ cổng thì merge" 2026-11-21) |
| 2026-11-23 | Phân vai V2: Sol code; Astra SA/review/QA/SA-fix; luật review 1 tìm → sửa → 1 xác nhận → SA sửa. Thay mọi luật Opus/Fable và ngưỡng quota 85%/80% |
| 2026-11-23 | Luật mới thay luật cũ thì **xoá luật cũ** (đã xoá 9 dòng: merge tự động, chia Opus/Fable, ngưỡng quota, C1/OD-5 hẹp, R3.9 O-1/O-3) |
| 2026-11-23 | Owner ký CODEOWNER migration 0032 sha256 `ddbd982357fff957572e1500fdf3ded38725953ea398f7e8cc505fa9d983e422`; duyệt merge #113 + #110 (merge ≠ nghiệm thu); dispatch build guest đầu tiên |
| 2026-11-23 | OD-5/C1 thay: port đóng chỉ là test fail-closed; nối Cognee có xác thực ngay (adapter G8 thật + shard CI `integration-cognee` Cognee 1.6.10 pin, model local, không secret, E3 không tính A3); Owner duyệt trước policy change shard; Astra thiết kế lại PR-D, Sol code |
| 2026-11-23 | **Chờ Owner:** có áp luật không-merge-khi-chưa-duyệt cho repo GoGo khác không |

## Quyết định V2, 2026-11-21

| Ngày | Quyết định (rút gọn) | decisions-log |
| --- | --- | --- |
| 2026-11-21 | Nơi lưu trữ duy nhất = GitHub Wiki của repo V2; org nâng GitHub Team để bật wiki private; nháp ở `dev/handoffs/agentic-v2/wiki/` | dòng 5 |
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

## 2026-12-23 — Production Telegram flow first
- Single objective: one production-like full flow via Telegram on the current Mac mini; Owner uses Telegram only; no operator kit per phase on the happy path.
- Deferred (Owner-approved, not PASS, AC kept): clone/other Mac, independent-host qualification, cross-host migration, multi-host failover, kit refactor, kit framework/CI. Single-host recovery stays mandatory.
- One-time delegation envelope; mini service issues short-lived grants/attest/GitHub tokens per Run; owner.key off the mini.
- Intake: Owner opens an empty forum Topic per request; that Topic is the Goal Topic.
- Legacy pilot run 6d442249 continues to terminal in parallel.
