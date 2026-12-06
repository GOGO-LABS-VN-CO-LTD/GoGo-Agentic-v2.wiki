# Run Lifecycle, Durable Resume & Recovery — báo cáo Owner (2026-12-06)

Nguồn chi tiết: [yêu cầu Owner](Run-Lifecycle-Report-20261206) · [tham chiếu chính thức](Run-Lifecycle-References-20261206) · [audit hiện trạng A01–A13](Run-Lifecycle-Audit-20261206) · [thiết kế đề xuất T1–T10, C01–C21](Run-Lifecycle-Design-20261206). Develop `8956a1f504d0…` (D), PR #375 head `883b5d54…` (P). Soạn: Astra (SA, audit + thiết kế), Opus (điều phối, tham chiếu). Chưa có cross-review độc lập.

## 1. Kiến trúc hiện tại
Ingress (CLI/Telegram) → PostgreSQL (command, dedupe, inbox/outbox/audit, authority) → Temporal (thứ tự phase, wait, admission; Workflow ID `goal-<digest>` ổn định theo Goal) → reasoning (LangGraph trong Activity; G5 pilot có caller `prepare` riêng) → scheduler claim → export/issuer/attest → exec (Docker, inventory/SQLite) → publisher (marker, ref/PR readback) → importer 0060. Cognee chỉ là memory có provenance. **Shell kit đang nối các chặng ở pilot** — chính là chỗ vi phạm "không để shell thành orchestrator song song".

## 2. Đối chiếu tham chiếu
Temporal: Workflow ID nghiệp vụ ổn định, Run ID kỹ thuật đổi; replay dùng lại kết quả Activity; signal/update cho chờ người; activity phải idempotent. LangGraph: thread_id + checkpoint per super-step, pending writes; resume chạy lại node → side effect phải idempotent/tách node; ghi admission ngoài checkpointer. GitHub Actions: RUN_ID ổn định, RUN_ATTEMPT tăng, job thành công giữ output. Open SWE/OpenHands: thread/conversation + workspace bền. Claude Code/Codex resume chỉ là khôi phục transcript, **không** là durable recovery.

## 3. Đã có và tái sử dụng (không làm lại)
Workflow ID ổn định theo Goal; command dedupe; ordered Owner approval + admission (#365); scheduler claim + reclaim pre-lease nguyên tử (#290/#297/#307); supersession (#308); dispatch marker + mở khoá trước GitHub I/O (#288); cancel fence (#289); authoritative completion 0060 + readback (#315); canary custody (#364); exec home custody (#366); receipts planner/critic (0061/0062); core PAUSED/BLOCKED, retry budget, heartbeat, patch, continue-as-new.

## 4. GAP theo mức độ
**P0:** A01 request identity (prep tự sinh runId → cùng yêu cầu có thể thành Goal khác) · A03 giữ nguyên · A04 **không có renewal grant** cho run · A05 manifest/budget window (D sai; P mới sửa run độc lập, chưa successor window) · A06 resume kit dùng lại claim cũ, không nối reclaim · A07 shell giữ state bằng file/lock, `G5_RESUME` xoá evidence cần đối soát · A11 unknown effect chưa gom xuyên run · A12 terminal Goal chưa nối.
**P1:** A02 deadline planning tuyệt đối từ lúc tạo Goal · A08 LangGraph không dùng checkpointer/thread_id/interrupt · A09 advisory lock giữ xuyên I/O model/Temporal · A10 pilot từ chối replan (`pilot_replan_requires_new_run`).
**P2:** A13 CLI/Telegram chưa chỉ ra checkpoint/quyền thiếu/hành động tiếp.

## 5. Nguyên nhân gốc (file:line, D)
A01 `tools/g5-pilot-dispatch.ts:57` (goal = digest(scope,runId)) + kit `g5-run-pilot-prep.sh:19` (runId timestamp+random). A02 `tools/g5-pilot-dispatch.ts:551`. A04 builder grant TTL từ config, approval ghim exact GrantRef `src/execution/adapter.ts:183`, `migrations/0060…:96`. A05 `src/reasoning/routes.ts:63-65`, `src/persistence/effects.ts:583`. A06 `src/scheduler/claim.ts:101,132,162` (có reclaim) nhưng kit `g5-pilot-60-dispatch.sh:69`. A10 `src/planning/replan.ts:59` vs pilot reject. Chi tiết toàn bộ ở audit.

## 6. Thay đổi đề xuất (tối thiểu, tận dụng framework)
Không engine mới. Temporal giữ vai orchestration (thêm recovery intents + Owner wait vào Goal driver hiện có, Update/Signal sau domain commit); LangGraph dùng checkpointer PG + thread_id gắn tenant/Goal/track; PostgreSQL thêm mapping request identity, checkpoint manifest cấp Goal, wire `RenewRunAuthorization` Owner ký, BudgetWindow có predecessor/successor + trần xuyên window, logical effect key; kit thành thin client theo projection/command, bỏ delete-to-resume.

## 7. Identity & lifecycle (mapping)
Goal = `(scope,goal_id)`; Logical Run = request identity tường minh gắn Goal (thiếu, T1); Temporal Workflow ID = `goal-<digest>` (có); Temporal Run ID = kỹ thuật (có); Attempt = claim request + attemptIds (có, successor đổi technical IDs giữ Goal/plan/approval); PlanVersion có digest/parent (có); Checkpoint (từng miền có, thiếu manifest nối xuyên claim/custody/effect — T3); Provider session (worker session ≠ provider; Codex ephemeral); Grant (có, thiếu renewal — T4); BudgetWindow (P sửa run độc lập; successor — T5); Lease/Epoch (có); Effect ID (marker có, logical key xuyên run — T9). Lifecycle mục 5 yêu cầu ánh xạ đầy đủ ở thiết kế §Lifecycle.

## 8. Khôi phục RUN 1 (`pilot-8956a1f-20261206T001717Z-137311e1`)
Checkpoint durable cuối: **claim đã admit của plan đã duyệt** (Goal `g5-2b3be449…`, plan digest `bf690705…`, claim `fef74b6b-…`, run-card `not_required`), sau đó có issuer/attest/handover 4 file; journal handover chưa xong (`BLOCKED Custody key`); proof hết 00:39:55Z, grant 02:17Z.
Hướng: (1) read-only inventory PG/Temporal/host/GitHub; (2) nếu claim hết hạn **pre-lease**, không execution/unknown → dựng checkpoint legacy, `resumeFrom=claim_successor`, `WAITING_AUTHORIZATION`, **bỏ qua toàn bộ planning/critique (0 model call mới)**; (3) Owner ký renewal có phạm vi (hoặc scoped reapproval cùng Goal nếu binding cũ không forward được) → successor claim qua Scheduler, issuer/attest mới; (4) handover có journal receipt → execution → verify → reconcile → terminal. Nhánh khác (đã lease / remote applied / terminal) xử lý theo reconcile; chỉ khi mọi đường cùng run không hợp lệ mới trình Owner replacement run có `replacesLogicalRunId`. RUN 1 không bị bỏ.

## 9. Task, phụ thuộc, DoD
T1 request identity → T2 ordered recovery (Temporal) → T3 checkpoint store → T4 grant renewal → T5 window/account continuity (dùng phần an toàn của #375) → T6 recovery planning/critique → T7 successor claim + handover receipt → T8 material revision → T9 effect reconciliation + terminal → T10 migration #246 + qualification (C01–C21 + một Golden Scenario ngắt có chủ ý → terminal). Ưu tiên T1–T4 + preflight read-only RUN 1; T7/T9 cho đường cứu RUN 1. DoD từng task trong thiết kế.

## 10. Evidence thật cần thu
FAIL-before/PASS-after trên PG/Temporal thật cho C01–C21; live: RUN 1 resume → terminal với 0 planner/critic call mới, một remote branch + một PR đúng base/head/file, claim succeeded, settlement đủ, budget lịch sử không đổi, Logical Run ổn định; exact-SHA CI + TA; cross-review độc lập.

## 11. Tác động
Security: thêm bề mặt đọc checkpoint/renewal → RLS, broker, nonce/expiry, Owner ký off-host, không secret vào Temporal history. Performance: checkpoint sync ở biên rủi ro, bỏ lock xuyên I/O. Cost: mục tiêu 0 call bổ sung khi evidence hợp lệ; giữ nguyên ledger. Maintainability: một owner mỗi fact, kit mỏng, migration additive reader-first, rollback giữ receipts.

## 12. Owner cần quyết
1. Chính sách renewal tương đương cho plan legacy (ADR) — hoặc chọn scoped reapproval cùng Goal.
2. Grant thực tế: TTL/cap/account cho phần việc còn lại của RUN 1.
3. Cross-review độc lập bản thiết kế (Fable cần Owner duyệt).
4. Quyền đọc read-only để inventory RUN 1 (PG/Temporal) qua principal phù hợp.
5. (Chỉ khi chứng minh không thể cứu RUN 1) cho phép replacement run.

## 13. GO / NO-GO
| Đối tượng | Verdict |
|---|---|
| #375 | NO-GO merge ở head hiện tại (kit F-04, thiếu RED PG). Giữ làm bước sửa run độc lập; không coi là giải pháp renewal. |
| RUN 1 | GO cho inventory read-only, reconciliation, rehearsal migration. NO-GO launch bằng kit hiện tại. |
| Production activation | NO-GO cho tới C01–C21 + live interrupted Golden Scenario → terminal + receipts + CI/TA + cross-review + Owner sign-off. |
