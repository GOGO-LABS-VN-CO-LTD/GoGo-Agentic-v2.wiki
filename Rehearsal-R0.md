# Rehearsal R0 — Báo cáo cuối (GoGo-Agentic V2)

## Trang chi tiết
- [[R0-Final-Report]] — báo cáo cuối A–F
- [[R0-Inventory]] — kiểm kê 11 module
- [[R0-Test-Results]] — baseline 8 suite, receipt CI đúng SHA
- [[R0-Integration-Matrix]] — 9 luồng tích hợp
- [[R0-Golden-Scenario]] — Golden Scenario từng bước + probe
- [[R0-Failure-Injection]] — failure injection
- [[R0-Security-Gates]] — Trusted Admission, Brain A3, G4/G5
- [[R0-Resource-Usage]] — thời gian, runner, tài nguyên
- [[R0-Blockers]] — critical path B1–B3
- [[R0-Addendum-c9d7ccf]] — G5 Workspace/Lease (#103)

## Log CI (GitHub Actions, đúng SHA)
- af76f57: https://github.com/GOGO-LABS-VN-CO-LTD/GoGo-Agentic-v2/actions/runs/45046434922
- c9d7ccf: https://github.com/GOGO-LABS-VN-CO-LTD/GoGo-Agentic-v2/actions/runs/45049461704


- Reference SHA Owner giao: `af76f57e5d529234f3240363628fb1ce8c269002`. **Mốc cuối R0: `c9d7ccf3e82dcd7d96d0bb447bcb421733e4071c`** (= af76f57 + PR #103, merge theo lệnh Owner trong lúc R0).
- Phạm vi chạy: chỉ đọc source tại SHA (checkout `src/`, `git status` sạch), receipt CI đúng SHA (run 45046434922 @af76f57, run 45049461704 @c9d7ccf), unit/probe không container. Không container trên MacBook/mini, không ghi GitHub, không dispatch workflow, không CLI tốn phí.
- **Kết luận một dòng: R0 KHÔNG thành công ở mức full E2E.** Tất cả test hiện có đều xanh, nhưng không có đường production entry nào chạy được Golden Scenario mà không bypass.

## A. System coverage
| Component | Code delivered | Integration PASS (E3) | Live qualified (E4) | Production accepted (E5) | Missing |
|---|---|---|---|---|---|
| G1 Foundation | Có | Có (v2 job 782/0) | — | Không | — |
| G2 Temporal/LangGraph | Có | Có (temporal-lifecycle 29/0, workflow 17/0, launcher 4/0) | Không | Không | Process entry / worker composition |
| G3 Planning/Critique/Approval | Có | Một phần (G3-02 reject→replan→approve ở biên, postgres + temporal) | Không | Không | PM reasoning qua production root |
| G4 Policy/RBAC | S1–S5 | Có (2.728 ô RLS, 52/52 operation GATE_CASES trên PG thật) | Không | Không | S6a–S7 (#111/#113/#114 draft), ADR 0005 |
| G5 Process Lifecycle | Slice 1 | Có, Linux (g5-stop 13/0) | Không (macOS luôn quarantine) | Không | Authorized launch, probe macOS |
| G5 Workspace/Lease | Slice 2 (#103) | Có (g5-workspace 11/0, PG17) | Không | Không | Slice tích hợp, authorized workspace |
| Brain Gateway/Cognee | Có (port, gateway, adapter, audit) | Một phần (temporal-brain 3/0 với adapter giả; audit PG thật) | 0/33 tại SHA (19 PASS lịch sử @066f5ed) | Không | Ports thật (S6a), A3 S3–S11, BR-32 |
| Trusted Admission | S1–S4 + producer fix | Shadow E2E PASS live (#107, E3) | Không (guest pin null, App key, O-3) | Không | Guest image (#110), key/ownerIds, O-3 |
| GitHub Integration (019) | Không | — | — | — | Chưa bắt đầu |
| Telegram Integration | Có (ingress/outbox) | Một phần (notice relay E3) | Không | Không | Ngoài pilot theo OD-2 |
| Observability/Recovery | Có (outbox, restart, reconciliation) | Có cho restart/duplicate (E3) | Không | Không | Runbook kill K1–K4, đo live |

## B. Golden Scenario (chi tiết golden-scenario.md)
| Bước | Kết quả |
|---|---|
| 1 Owner gửi yêu cầu | BLOCKED (có API ingress, không có process entry production) |
| 2 PM phân tích, plan đầu | BLOCKED (reasoning root không có caller/port) |
| 3 Owner reject plan đầu | PASS ở biên xử lý quyết định (E3, G3-02) |
| 4 Replan + critique | BLOCKED (successor dựng bằng fixture) |
| 5 Owner approve plan mới → authorization | PASS ở biên (E3) |
| 6 Agent thực thi | **EXPECTED_DENY** — probe `submitExecution` → `{"status":"denied","reason":"policy_unavailable"}` |
| 7 QA test bản sửa | NOT_IMPLEMENTED |
| 8 Reviewer đánh giá | NOT_IMPLEMENTED |
| 9 Báo kết quả Owner | BLOCKED (relay E3, không có kết quả thật để báo) |
Integration matrix 9 luồng: **2 PASS (E3)** (approval→authorization; worker restart→recovery), **1 PARTIAL**, **6 BLOCKED**.

## C. Findings
| ID | Mức | Vị trí | Trigger / root cause | Evidence | DoD |
|---|---|---|---|---|---|
| R0-F-01 | P1 (qualification) | `src/reasoning/root.ts:13-18`; không caller `createProductionReasoning` | Không có production composition → Golden bước 1/2/4/9 không chạy được | inventory.md, integration-matrix.md | B1 |
| R0-F-02 | P1 (by design, chặn E2E) | `src/execution/index.ts:14-20` | Execution deny-only; slice tích hợp G5 + 019 chưa có | probe golden-scenario.md | B2 |
| R0-F-03 | P1 (security, đã biết) | CI-62-01/71-01, X-01 | Required check vẫn bind GitHub Actions; agent dùng token admin | security-gates.md, audit | B3 |
| R0-F-04 | P2 | Brain A3 | 0/33 qualified tại SHA; BR-32 cần recorder TA S7 | security-gates.md | A3 S2–S11 |
| R0-F-05 | P2 | G5 macOS | Không có host `/proc` → luôn quarantine; chưa probe macOS | inventory.md | Probe macOS (#18) |
| R0-F-06 | P3 | `integration-temporal-brain` | Shard dùng Brain adapter giả; chưa có lần Temporal thật + Cognee thật | test-results.md | BR-27 (D-4) |
Không phát hiện regression mới; không có test fail. Các finding là khoảng trống tích hợp/qualification đã nằm trong kế hoạch, R0 xác nhận lại bằng bằng chứng.

## D. Production readiness (đánh giá độc lập)
- **Code quality: 9.5/10** (baseline 9.7). Lý do: suite dày, review 1 tìm + 1 xác nhận + SA, mutant cho mọi fix, PG/Temporal thật trên CI; trừ điểm vì vài lần fixture/env để lọt (`jq` trong container, F-14 initdb, pin test phải sửa 2 vòng, guard bị nới tạm ở #111 trước khi SA sửa).
- **Production readiness: 5.5/10** (baseline 6.4; audit 2026-11-22 cho 5.0). Tăng so với audit nhờ R03-SEC-01b CLOSED, trusted admission chạy live E3, G4 S5 + G5 lease merged; thấp hơn baseline 6.4 vì R0 cho thấy 6/9 luồng BLOCKED, không có production entry path, 0 E4/E5.

## E. GoGo readiness
| Môi trường | GO/NO-GO | Lý do |
|---|---|---|
| Isolated DEV | **GO** | Test và integration E3 xanh, không credential production |
| Owner-supervised pilot | **NO-GO** | B1 + B2 + B3; OD-4 yêu cầu O-3 trước S1 |
| Full V1→V2 cutover | **NO-GO** | Không có E4/E5, Golden không chạy được |

## F. Critical path (blockers.md)
1. **B1 — Production composition root** (G4 S6a PR-A/B/C/D).
2. **B2 — Authorized execution** (G5 #18/#19 integration slices, 019, probe macOS).
3. **B3 — Gốc tin cậy** (O-7, guest pin, App key + ownerIds, O-3, #82 S5).

## Evidence package
inventory.md · test-results.md (+ addendum c9d7ccf) · integration-matrix.md · golden-scenario.md · failure-injection.md · security-gates.md · resource-usage.md · blockers.md · addendum-c9d7ccf.md · final-report.md · ci/ (logs @af76f57) · ci-c9d7ccf/ (logs @c9d7ccf). Không chứa secret hay dữ liệu cá nhân.
Chi phí R0 (đo): 1 CI ~3 phút wall / ~10–11 runner-phút mỗi SHA; Astra phân tích 129k + 156k token Codex (~9 phút song song); không dùng mini/MacBook cho workload.

---

# Blockers — R0 (mốc `c9d7ccf`)

Ba nhóm đang thực sự chặn Golden Scenario. Chi tiết bằng chứng: integration-matrix.md, golden-scenario.md, security-gates.md.

## B1 — Không có production composition root / process entry (chặn bước 1, 2, 4, 9)
- **Thiếu:** entry process gọi `createProductionReasoning` + `createGoalWorker` (không có caller nào trong `src`, không có `bin`/`start`); `ResolveEvidence` thật (chỉ in-memory `registeredEvidence`, `src/context/collection.ts:252`); writer `v2.artifacts`; Brain ports thật (`src/reasoning/root.ts:13-18` ghi "none of these ports is wired yet").
- **Code tái dùng:** `createProductionReasoning` (root.ts), `PostgresBrainAudit`, `GoalIngress`/`scopedGoalCli` (temporal/ingress.ts:69,175), `createGoalWorker` (temporal/worker.ts:27), `PolicyGate`/`PrincipalBroker` (G4 merged), store `none` path (`src/brain/activity.ts:125`).
- **Sửa tối thiểu:** G4 S6a theo design R3.9: PR-A authority/executions (#114, review), PR-B snapshot store + migration 0032 (#113, sửa vòng 1), PR-C closed ports C1 (#111, SA fix), PR-D entry `src/entry/reasoning-worker.ts` + port map + N1–N6.
- **Negative test bắt buộc:** N2/N2b (ref Brain hoặc thiếu origin → block, 0 launch), N3a/N3b (deny/route đóng, 0 credential), N4 mutants, N5 audit fail → dừng, N6 import closure; window C1 hết hạn → worker không khởi động.
- **Bằng chứng nghiệm thu:** CI `integration-temporal-brain` exact SHA với N1–N6 trên PostgreSQL + Temporal thật; một Goal repo-only đi qua entry thật ghi đúng 1 row `none` mỗi invocation.
- **Phụ thuộc / ước lượng:** Owner CODEOWNER (#114, migration 0032 sha256 921dcb82…); PR-D có điều kiện (port map). Ước lượng kỹ thuật: 2–4 PR, mỗi PR 1–2 vòng review (ước tính, chưa đo).

## B2 — Không có authorized execution (chặn bước 6, 7, 8)
- **Thiếu:** `submitExecution` deny-only (`src/execution/index.ts:14-20`, R0 probe trả `{"status":"denied","reason":"policy_unavailable"}` = EXPECTED_DENY); slice tích hợp G5 #18 (authorized launch) và #19 (authorized workspace); 019 GitHub effects (`feature/GOGO-20-github-effects` chưa bắt đầu); probe macOS (G5 luôn quarantine trên macOS).
- **Code tái dùng:** supervisor/stop proof (g5-stop E3 13/0), workspace lease (g5-workspace E3 11/0), launcher G2, Effects/PolicyGate (I-EFF-1 E3).
- **Sửa tối thiểu:** `GOGO-18-authorized-launch` → `GOGO-19-authorized-workspace` → `GOGO-20-github-effects` theo `astra-g5-phase1-design.md`; probe macOS trên MacBook (cần Owner cho phép host).
- **Negative test:** launch không có allow/lease/fence → 0 process; revoke giữa chừng → verified stop, 0 effect sau fence; PID reuse/foreign identity không signal; cleanup không rõ → giữ slot/quarantine; wrong repo/ref binding → deny trước dispatch.
- **Bằng chứng nghiệm thu:** E3 Linux + E4 trên MacBook pilot: một task docs từ approved plan → worktree lease → CLI container → push PR → readback ledger.
- **Phụ thuộc / ước lượng:** B1, G4 S6–S7, Owner duyệt repo/App scope cho 019. Ước lượng: 3 slice lớn (ước tính).

## B3 — Gốc tin cậy chưa enforce (chặn pilot S1 theo OD-4)
- **Thiếu:** O-7 (agent dùng token admin chung, X-01), guest image pin (`guest-image.json = null`; builder #110 đang SA fix), App key + `ownerIds`, O-3 flip; #82 S5 (R03-SEC-01 exact-SHA authorization brain-real).
- **Code tái dùng:** trusted admission S1–S4 + producer identity (merged; shadow E2E PASS trên #107), ledger exact-SHA/TTL/revoke, runner guard + group restriction (R03-SEC-01b CLOSED), kế hoạch O-7 (o7-final-plan-20261122.md).
- **Sửa tối thiểu:** rollout O-7 (14 bước + amendment), merge #110 → build → Owner ký B → pin PR, Owner key + ownerIds, negative E2E live, O-3 develop → master; PR-B/PR-C của #82.
- **Negative test:** PR sửa `ci.yml`/`ci-shards.ts` bị chặn; lookalike check; approval SHA khác/hết hạn/revoke; agent token không sửa variable/protection, không merge develop trước O-3.
- **Bằng chứng nghiệm thu:** check `trusted-admission/develop` từ App 5861007 chặn merge PR sai và cho PR hợp lệ; T1–T20 của O-7.
- **Phụ thuộc / ước lượng:** nhiều bước Owner (sudo, UI, key). Không ước lượng ngày khi chưa có số đo O-7/O-3 thật.

---

# R0 A · Một lỗi nhỏ trong GoGo

**Kết quả toàn kịch bản: BLOCKED.** Owner yêu cầu sửa lỗi, PM lập plan, Owner reject lần đầu, hệ thống replan, Owner approve, agent sửa mã, QA test, reviewer đánh giá và báo kết quả. Tại `af76f57e5d529234f3240363628fb1ce8c269002`, thao tác đã thực hiện trực tiếp là gọi public execution API với request hợp lệ. Kết quả là **EXPECTED_DENY**. Không phát sinh Goal, plan, thay đổi mã hay PR từ rehearsal này.

Đường dẫn source/test dưới đây tính từ checkout `./src/`. E3 tham chiếu run `45046434922`, danh sách job tại `ci/jobs.txt:2` đến `:8`. Các dòng PASS chỉ có phạm vi được ghi trong bảng và đều nêu nguồn CI. Không ghép các Goal hoặc attempt từ nhiều test thành lịch sử của một lần chạy. Kịch bản lấy CLI/API làm kênh Owner theo quyết định pilot (`../../../policy/decisions-log.md:12`).

| Bước | Kết quả | Bằng chứng và điểm dừng |
|---|---|---|
| 1. Owner gửi yêu cầu sửa lỗi vào GoGo | **BLOCKED** cho yêu cầu thực từ Owner | Có API `scopedGoalCli` và `GoalIngress.submit` (`src/temporal/ingress.ts:175`, `:69`). `S4a R-B-POS-1 CLI credential creates and reads in Product B through Temporal`, `test/integration/temporal.test.ts:147`, job 137282028420 dòng 277, chứng minh scoped ingress. Case dùng danh tính seed ở Product B. GoGo fixture tạo Goal tại cùng file dòng 156–158, 173. Thiếu host CLI/API ghép session Owner, policy, DB và worker cho yêu cầu này. |
| 2. PM phân tích và tạo plan lần đầu | **BLOCKED** | `assembleCandidates` xử lý output và evidence (`src/planning/candidates.ts:286`). `V2-R02 new Goals reject plans without planning metadata and store canonical bytes for critiqued plans`, `test/integration/postgres.test.ts:3820`, job 137282028406 dòng 924. Việc lưu plan và kiểm metadata có E3. Thiếu worker gọi PM thật qua `src/reasoning/root.ts:56`. |
| 3. Owner reject plan đầu | **PASS** ở biên xử lý quyết định đã nhận (E3) | `G3-02 rejection runs the stubbed successor critic through #43, then fresh approval admits`, `test/integration/postgres.test.ts:3936`, job 137282028406 dòng 942. Từ card fixture, callback reject lưu decision, digest của plan bị từ chối và yêu cầu replan. Test đọc lại các bản ghi và kiểm phase `replanning` tại dòng 3941–3953. Trong golden run thực tế bước 2 chưa tạo plan để Owner reject. |
| 4. Hệ thống lập plan kế tiếp và chạy critique | **BLOCKED** | Cùng case G3-02 dựng draft successor tại dòng 3967, chọn critique request, truyền launcher fixture tại dòng 3984. `MaterialReplanPersistsTaskFenceAndKeepsPriorEvidence`, `test/integration/postgres.test.ts:3108`, job 137282028406 dòng 833, chứng minh fence và bảo toàn evidence. Thiếu PM và critic được ghép thật để tạo successor từ lý do reject. |
| 5. Owner approve đúng plan mới, worker kiểm quyền | **PASS** ở biên approval → plan admission (E3) | G3-02 kiểm hai decision, digest successor, epoch mới và `admission_open` ở `test/integration/postgres.test.ts:4018` đến `:4030`, job 137282028406 dòng 942. `Owner approval is ordered, persisted across drain, and stop closes immediately`, `test/integration/temporal.test.ts:942`, job 137282028420 dòng 3500, kiểm chính worker không được ký thay Owner. Với Goal queued, `V2-011 an approved queued Goal needs a distinct Owner Run confirmation`, job 137282028406 dòng 996. Golden run chưa có successor hay approval thật. |
| 6. Agent nhận task và bắt đầu sửa mã | **EXPECTED_DENY** tại entry chính thức | Probe dưới đây gọi trực tiếp `submitExecution`. Request `start` hợp lệ đi đến deny binding ở `src/execution/index.ts:14` và `src/execution/policy.ts:12`. `PublicEntryZeroSideEffectsWithDetectionControl`, `test/integration/execution-stop.test.ts:418`, job 137282028401 dòng 328, đo zero side effects bằng DB, daemon và filesystem thật. Việc sửa mã dừng trước supervisor/worktree. |
| 7. QA chạy test trên bản sửa | **NOT_IMPLEMENTED** cho task QA xuyên suốt | CI hiện test platform. Ví dụ `VerifiedStopUnder20ContendedRuns`, `test/integration/execution-stop.test.ts:129`, job 137282028401 dòng 262, kiểm stop của G5. Chưa có QA runner từ approved task → worktree của bản sửa → bộ test repo → receipt gắn commit. Thiếu cả output bước 6. Đích nghiệm thu QA độc lập được mô tả tại `../plan-v2.md:1497`. |
| 8. Reviewer độc lập đánh giá bản sửa | **NOT_IMPLEMENTED** cho code review sau QA | Có `reviewer` trong role contract (`src/contracts/execution.ts:10`). `G3-02/G3-24 Temporal critique confirmed`, `test/integration/temporal.test.ts:1109`, job 137282028420 dòng 4107, đánh giá **plan** trong harness. Chưa có adapter 019 mở PR, lấy diff/CI đúng head và lưu code-review verdict liên kết task (`../plan-v2.md:1380`, `:1412`). |
| 9. Báo kết quả cho Owner | **BLOCKED** | Outbox/relay có E3 cho notice. `G2-09 idle worker redelivers and acknowledges a notice after the Goal enters its handoff wait`, `test/integration/launcher.test.ts:168`, job 137282028373 dòng 289. Worker cần receiver được truyền vào (`src/temporal/worker.ts:21`, `:39`). Thiếu QA receipt, review verdict, commit/PR, usage và receiver vận hành để gửi báo cáo kết thúc. |

## Probe đã chạy

Chạy từ gốc checkout với Node `v22.22.2`. Import duy nhất là public export. Các ID và digest bên dưới là dữ liệu tổng hợp để đi qua schema, không đại diện cho approval đã commit. Không cấp admission fixture và không cần DB hay container.

```sh
node --input-type=module -e '
import { submitExecution } from "./src/execution/index.ts";
const scope = { version: 1, kind: "organization", organizationId: "r0-org", workspaceId: "r0-workspace", productId: "gogo" };
const path = { scope, goalId: "r0-bug", planId: "r0-plan-2", taskId: "r0-fix", executionRunId: "r0-run" };
const outcome = await submitExecution({ version: 1, path, planDigest: "a".repeat(64), scopeEpoch: 1,
  approvalId: "r0-approval", invocationId: "r0-invocation", attemptId: "r0-attempt", reservationId: "r0-reservation",
  provider: "codex", role: "builder", sessionId: "r0-session", repositoryId: "gogo", worktreeId: "r0-tree",
  leaseId: "r0-lease", leaseEpoch: 1, operation: "start" });
console.log(JSON.stringify(outcome));
'
```

**Stdout nguyên văn**, exit code `0`:

```json
{"status":"denied","reason":"policy_unavailable"}
```

Exit code phản ánh script chạy xong. Trạng thái nghiệp vụ là `denied`. Public entry có nhánh riêng `rejected/invalid_request` cho lỗi schema tại `src/execution/index.ts:16`. Receipt CI kiểm cùng deny trên mọi operation và cả hai provider tại `test/integration/execution-stop.test.ts:450`. Rehearsal không tạo E4 hay E5.

## Tóm tắt 10 dòng

1. Bảy suite CI của run 45046434922 xanh tại đúng SHA af76f57.
2. Scoped ingress tạo và đọc Goal trên Temporal/PostgreSQL trong CI.
3. PM chưa có production composition để tạo plan cho yêu cầu này.
4. Reject lưu quyết định và yêu cầu replan đúng digest trong PostgreSQL.
5. Successor và critique có bằng chứng tích hợp với critic stub.
6. Approval mới mở đúng plan admission sau khi kiểm epoch và order.
7. Public execution trả chính xác `{"status":"denied","reason":"policy_unavailable"}`.
8. Golden run dừng trước khi cấp worktree hay thay đổi mã.
9. QA và reviewer chưa có receipt cho một bản sửa thực tế.
10. Toàn kịch bản BLOCKED, chưa có kết quả E4/E5 để nghiệm thu.
