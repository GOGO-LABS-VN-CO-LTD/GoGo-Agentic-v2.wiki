# R0 A · Kiểm kê theo module

**Kết luận tại `af76f57e5d529234f3240363628fb1ce8c269002`.** Có thể xác minh Goal, policy receipt, approval, recovery và audit bằng dữ liệu được commit trên PostgreSQL thật. Chưa có composition đưa một yêu cầu của Owner qua PM đến agent thực thi. Entry G5 công khai chỉ trả deny. Vì vậy rehearsal chưa đủ điều kiện nghiệm thu pilot hay production.

## Phạm vi và cách đọc

Đường dẫn `src/…`, `test/…`, `tools/…`, `migrations/…`, `.github/…` bên dưới tính từ **gốc checkout** `./src/`. Đường dẫn `ci/…` tính từ thư mục chứa báo cáo. Các design ở thư mục cha. Chỉ tính code tại SHA trên. PR #103, #110, #111, #113, #114 nằm ngoài baseline.

E1 là source. E2 là test đã đối chiếu, gồm cả test với fixture. E3 đòi hỏi receipt đúng SHA và dependency thật đối với hành vi được kết luận. E4 là qualification live. E5 là production đã nghiệm thu. “Có” ở từng mục ghi rõ entry làm được gì với dependency đã khai báo. Factory cần host truyền port được phân biệt với dịch vụ có thể nhận yêu cầu của Owner. `package.json:10` liệt kê script kiểm tra, build và test. Checkout không có script khởi động ứng dụng ghép ingress, worker và adapter vận hành.

## Sổ CI · run 45046434922

| Job | ID | Kết quả TAP | Vị trí trong receipt |
|---|---:|---:|---|
| v2 | 137282028293 | 762 pass, 5 skip, 0 fail | `ci/job-137282028293.log:5525` |
| integration-postgres | 137282028406 | 183/183 | `ci/job-137282028406.log:1615` |
| integration-temporal-lifecycle | 137282028420 | 29/29 | `ci/job-137282028420.log:4369` |
| integration-temporal-workflow | 137282028341 | 17/17 | `ci/job-137282028341.log:360` |
| integration-temporal-brain | 137282028405 | 3/3 | `ci/job-137282028405.log:546` |
| integration-launcher | 137282028373 | 4/4 | `ci/job-137282028373.log:353` |
| integration-g5-stop | 137282028401 | 13/13 | `ci/job-137282028401.log:341` |

`ci/jobs.txt:1` và `ci/jobs.txt:9` là scope và job tổng hợp. Mỗi log suite có cùng `CANDIDATE_SHA` ở dòng 73 (riêng v2 ở dòng 72). Số trên gồm cả TAP subtest cha. PostgreSQL dùng image pgvector pin digest tại `test/integration/pg-fixture.ts:19`, khởi động tại `test/integration/postgres.test.ts:329`. Topology Temporal và PostgreSQL dùng Testcontainers tại `test/integration/temporal-topology.ts:42` và `:49`. CI launcher và G5 có Docker thật. Không có job Brain-real, phiên Telegram live hoặc Trusted Admission live trong bảy receipt này.

### 1. G1 Foundation

- **Entry và dependency.** `src/persistence/postgres.ts:255` cung cấp `ConnectionBroker`, `:297` cung cấp `migrate`. Contract scope và đường dẫn Goal/plan/task/run ở `src/contracts/scope.ts:13` và `:33`. Phụ thuộc PostgreSQL, pgvector, migration, tenant context và denial journal. Đây là thư viện dùng chung. ADR, V1 parity, AC register và V1 delta được lập danh mục tại `docs/README.md:5`.
- **Test và fixture.** `CatalogForcedRLS and MissingContextPoolReuse`, `test/integration/postgres.test.ts:428`, job 137282028406, log dòng 247. `RestoreBeforeTombstoneStillDenies`, cùng file dòng 4692, log dòng 1093. DB và RLS thật, identity, tenant và dữ liệu được seed.
- **Trạng thái và khả năng gọi.** **Có** ở phạm vi persistence. Policy root tạo pool và broker tại `src/persistence/policy.ts:386`. Các invariant trên có E3. **DoD còn lại:** đối soát gate G1 với AC register, trace GoGo từ identity tới plan và usage reservation, V1 baseline, watermark và restore/tombstone trên migration đích (`../plan-v2.md:1152`).

### 2. G2 Temporal/LangGraph

- **Entry và dependency.** `src/temporal/ingress.ts:69` commit command rồi đánh thức workflow. `src/temporal/workflows/goal.ts:4`, `src/temporal/worker.ts:28` và `:80` tạo/chạy worker. Reasoning Activity nạp LangGraph tại `src/reasoning/activity.ts:102`. Cần Temporal, SQL, GoalOrder, hai queue, Owner notice receiver và reasoning root.
- **Test và fixture.** `Process kill preserves same Goal and Owner wait, duplicate delivery and compatible replay`, `test/integration/temporal.test.ts:170`, job 137282028420, log dòng 551. `G2-05 Temporal schedules the approved trigger after a usage projection`, `test/temporal/workflow.test.ts:326`, job 137282028341, dòng 275. `G2-02 combined Temporal to #43 to Docker launcher with stub credentials`, `test/integration/launcher.test.ts:90`, job 137282028373, dòng 341. Worker fixture trả checkpoint có sẵn ở `test/integration/temporal-worker.ts:99`.
- **Trạng thái và khả năng gọi.** **Không** cho chuỗi orchestration + model của ứng dụng. Workflow, control worker và launcher đã chạy tích hợp với hạ tầng thật. Factory đòi notice adapter hoặc reasoning activity được truyền vào (`src/temporal/worker.ts:39`, `:73`). **DoD còn lại:** boot worker từ composition vận hành, cấp Brain ports và notice receiver, xác minh một read-only node đi từ ingress thật qua restart với citation, usage receipt và impact lên V1 (`../plan-v2.md:1153`).

### 3. G3 Planning/Critique/Approval

- **Entry và dependency.** `assembleCandidates` ở `src/planning/candidates.ts:286`, `PlanCritic` ở `src/planning/critique.ts:111`, `PostgresCritiqueLedger` ở `src/planning/critique-ledger.ts:118`, `OwnerReview` và CLI handler ở `src/planning/review-ingress.ts:67`, `:386`. Cần evidence có provenance, model route, critique dispatcher, grant hiện hành, ordering và PostgreSQL.
- **Test và fixture.** `MaterialReplanPersistsTaskFenceAndKeepsPriorEvidence` và `G3-02 rejection runs the stubbed successor critic through #43, then fresh approval admits`, `test/integration/postgres.test.ts:3108`, `:3936`, job 137282028406, dòng 833 và 942. Case thứ hai tạo successor trong test, dùng launcher fixture tại dòng 3984, kiểm `admission_open` tại dòng 4030. `G3-02/G3-24 Temporal critique confirmed`, `test/integration/temporal.test.ts:1109`, job 137282028420, dòng 4107.
- **Trạng thái và khả năng gọi.** **Không** cho PM tự tạo plan và replan từ Goal. Ledger, reject, vô hiệu approval cũ và kiểm approval mới có E3. **DoD còn lại:** nối PM, context và critic có danh tính độc lập vào worker, chuyển plan kế tiếp qua Owner ingress và chứng minh toàn chuỗi trên cùng Goal với cross-repo DAG, critique độc lập và benchmark theo gate G3 (`../plan-v2.md:1154`).

### 4. G4 Policy/RBAC

- **Entry và dependency.** `createPolicyPersistence`, `src/persistence/policy.ts:370`, ghép ba login app/runtime-admin/recovery, deployment policy, verifier và denial journal thành `PrincipalBroker`, `PolicyGate` và `PolicyAdmin` tại dòng 390–394. `PolicyGate.authorizeIn` tại dòng 96 ràng buộc quyết định vào transaction.
- **Test và fixture.** `V2-014 S5 policy matrix and boundaries`, `test/integration/postgres.test.ts:1062`, job 137282028406, dòng 402. Hai case `I-GATE-1` tại dòng log 389, 396 kiểm receipt ở entry và cả operation chưa nối/đóng. `S4a R-APR-1/R-APR-2 Owner Telegram signature and current worker admission have linked receipts`, cùng file dòng 1051, log dòng 329. Principal, verifier và grant được cấp trong fixture, SQL/RLS/receipt thật.
- **Trạng thái và khả năng gọi.** **Có** ở root policy với cấu hình deployment. S5 đã có trong SHA này. **DoD còn lại:** nối worker identity, authority, snapshot và registrar vào reasoning root theo R3.9, hoàn thành bằng chứng G4 tích hợp. R3.8 giao caller `cli.read` cho 017, `repository.read` cho 018, `connector.read` cho 036. Ba operation còn đóng trước khi slice tương ứng có allow/deny proof (`../fable-g4-v2-014-design.md:664`, `:683`, `:697`).

### 5. G5 Process Lifecycle

- **Entry và dependency.** `submitExecution`, `src/execution/index.ts:14`, sử dụng `denyExecutionPolicy` ở `src/execution/policy.ts:12`. Nội bộ có `ProcessLifecycle`, supervisor và `ExecutionInventory` (`src/execution/internal/process-lifecycle.ts:95`, `src/execution/internal/supervisor.ts:70`, `src/execution/internal/inventory.ts:52`). Inventory là file ghi qua fsync, rename và fsync thư mục. Cơ chế dùng daemon, container, provider slot và host process probe.
- **Test và fixture.** `VerifiedStopUnder20ContendedRuns`, `LostAckDaemonLossAndWorkerRestart`, `PublicEntryZeroSideEffectsWithDetectionControl`, `test/integration/execution-stop.test.ts:129`, `:220`, `:418`, job 137282028401, dòng 262, 280, 328. Các case stop dùng workload thử và admission tại `test/execution/fixtures.ts:21`. Case public đo DB, mount, container, volume, inventory, slot, worktree và remote call tại dòng 426–454.
- **Trạng thái và khả năng gọi.** **Có** cho public deny, **không** cho launch hoặc supervisor từ public entry. Kết quả probe là `{"status":"denied","reason":"policy_unavailable"}`. **DoD còn lại:** authorized launch sau acceptance 014, nối reservation và inventory vào cùng attempt, stop/reconcile và probe phù hợp host đích trước khi cấp lại quyền ghi (`../astra-g5-phase1-design.md:27`, `:65`, `:104`).

### 6. G5 Workspace/Lease

- **Entry và dependency.** **NONE** cho allocator/provisioner worktree được phép ghi. Các thao tác `claim_lease`, `create_worktree`, `restore_artifact`, `grant_mount` đi vào public deny (`src/contracts/execution.ts:11`, `src/execution/index.ts:14`). Có state transition lease, bảng lease và execution binding, kiểm fence trước effect (`src/contracts/transitions.ts:78`, `migrations/0003_control.sql:179`, `:318`, `src/persistence/effects.ts:318`). Phụ thuộc 017, repo/ref, lease epoch, stop receipt, snapshot/saved work.
- **Test và fixture.** `StaleLeaseAndDispatchBoundaries`, `I-EFF-1 dispatch requires a fresh start allow and exact lease binding before invoke`, `test/integration/postgres.test.ts:1902`, `:2303`, job 137282028406, dòng 567, 658. SQL thật trên binding dựng sẵn. Job 137282028401, `PublicEntryZeroSideEffectsWithDetectionControl`, dòng 328, kiểm việc từ chối tạo tài nguyên. Snapshot read-only của launcher ở `src/launcher/snapshot.ts:34`.
- **Trạng thái và khả năng gọi.** **Không** cho cấp tree/lease thực. **DoD còn lại:** 018 phải cấp tree đúng tenant/repo/ref, khóa writer, bảo toàn dirty work và khôi phục có kiểm chứng, nối quarantine/release/mount với 017 (`../astra-g5-phase1-design.md:76`). Chưa có receipt tích hợp allocator tại SHA này.

### 7. Brain Gateway/Cognee

- **Entry và dependency.** `createProductionReasoning` tạo `PostgresBrainAudit` rồi tạo Brain gate (`src/reasoning/root.ts:56`). Root kiểm năm port `executions`, `policy`, `snapshots`, `credentials`, `routes`, collector và audit tại dòng 27–48. Gate được gọi trước khi dùng evidence ở `src/reasoning/activity.ts:221`. Adapter Cognee pin 1.6.10, có entry kích hoạt tại `src/brain/adapters/cognee.ts:15`, `:192`.
- **Test và fixture.** `S10 the production root records each Temporal turn durably and the audit reads back after a restart`, `test/temporal/brain.test.ts:108`, job 137282028405, dòng 534. Root và audit SQL thật. Harness truyền `world.ports` ở `test/brain/reasoning-harness.ts:145`. `S10 the durable BrainRecord sink commits, reads back after a restart and stays append-only`, `test/integration/postgres.test.ts:898`, job 137282028406, dòng 296.
- **Trạng thái và khả năng gọi.** **Không** cho turn production hoặc retrieval Cognee live. Root có code nhưng thiếu bộ port được ghép từ nguồn authority/config thật. **DoD còn lại:** S6a-1/2/3 cho repo-context `none` qua chính root, đóng tường minh ba port G8 theo C1, hạn 2026-12-31 và điều kiện hết hiệu lực của Owner. Retrieval cần route, credential, registrations và Brain-real qualification riêng tại đúng SHA (`../fable-g4-v2-014-design.md:697`, `../../../policy/decisions-log.md:9`, `:11`). Audit từng ghi 19 PASS hợp lệ ở SHA cũ. Phụ lục xác nhận guard và cleanup, không cấp BR credit cho R0 (`../audit-p0p1-20261122.md:131`, `:285`, `:287`).

### 8. Trusted Admission

- **Entry và dependency.** GitHub Actions có composition thực cho controller → executor/collect → observer → publisher (`.github/workflows/trusted-admission-controller.yml:39`, `.github/workflows/trusted-admission-executor.yml:80`, `:109`, `.github/workflows/trusted-admission-observe.yml:28`, `.github/workflows/trusted-admission-publish.yml:96`). Cần protected policy/roster, artifact và run/attempt identity, ledger, guest image cho tier chạy code, App và quyền publish.
- **Test và fixture.** `C4 binds the current PR target/base, candidate, policy, roster and both artifacts`, `test/tools/trusted-admission-receipt.test.ts:184`, job 137282028293, dòng 5323. `S2 requires a complete guest image pin before enabling suites`, `test/tools/trusted-admission-workflow.test.ts:385`, cùng job dòng 5483. Đây là E2 cho receipt/policy. Không có integration job admission live trong run này. Phụ lục ghi #107 tier `none` có shadow decision và #106 tier `v2` dừng vì guest pin, ở candidate khác (`../audit-p0p1-20261122.md:279`).
- **Trạng thái và khả năng gọi.** **Có** cho workflow và nhánh shadow. **Không** đủ bằng chứng cho admission thực thi candidate rồi enforce trên protected ref. `tools/trusted-admission/guest-image.json:1` là `null`, `tools/trusted-admission/approval-policy.json:4` có `ownerIds: null`. Publisher chọn shadow khi thiếu App key (`tools/trusted-admission/publisher.ts:525`, `:544`). **DoD còn lại:** ký pin cụ thể bước B, chạy tier có code, xác minh App độc lập, owner IDs và required check O-3. KVM probe và hosting có sẵn trong thiết kế (`../fable-guest-image-design-20261122.md:62`, `:65`).

### 9. GitHub Integration

- **Entry và dependency.** **NONE** cho product effect 019 tạo branch/push/PR, theo dõi exact head và báo kết quả về Goal. GitHub API client `tools/trusted-admission/github.ts:64` phục vụ control plane admission. `src/persistence/effects.ts:90` là điểm generic nhận adapter. Product path cần App broker O-7, repo/ref được cấp, worktree, remote readback, CI và reviewer độc lập.
- **Test và fixture.** Chưa có test PR thật qua 019 trong bảy job. Job 137282028406 kiểm `I-EFF-1 dispatch requires a fresh start allow and exact lease binding before invoke`, `test/integration/postgres.test.ts:2303`, dòng log 658. Callback invoke trong test và receipt fixture ở `test/tools/trusted-admission-receipt.test.ts:184` chỉ xác minh các biên kế cận.
- **Trạng thái và khả năng gọi.** **Không** cho product PR. **DoD còn lại:** hoàn tất rollout danh tính agent/O-7, ghép 018 và adapter 019, chứng minh PR trên ref đã duyệt, readback sau mất ACK, review và CI đúng head (`../astra-g5-phase1-design.md:29`, `../o7-final-plan-20261122.md:150`, `../plan-v2.md:1412`).

### 10. Telegram Integration

- **Entry và dependency.** Handler `telegramReview`, relay và kiểm topic tại `src/planning/review-ingress.ts:354`, `:241`, `:76`. Cần `TelegramReviewGateway`, identity/session/topic binding, callback token, PostgreSQL và transport nhận/gửi update.
- **Test và fixture.** `V2-011 Telegram card relay recovers a lost reply and commits one exact-digest approval`, `test/integration/postgres.test.ts:3893`, job 137282028406, dòng 936. Có linked receipt tại dòng 329 cùng log. `RecordingTelegram` lưu update/message trong fixture (`test/fixtures/telegram-review.ts:18`). SQL commit và chống callback lặp có E3.
- **Trạng thái và khả năng gọi.** **Không** cho bot live. Có handler, card và relay, thiếu poller/gateway vận hành nối vào Owner ingress. **DoD còn lại:** chứng minh workspace/topic, exclusive polling, cursor, restart và rollback trong cửa sổ Telegram được phép (`../plan-v2.md:1510`). Owner chọn CLI/API cho pilot S1 (`../../../policy/decisions-log.md:12`).

### 11. Observability/Recovery

- **Entry và dependency.** `src/temporal/ingress.ts:34`, `:75` liệt kê Goal parked và redrive. `src/temporal/workflows/recovery.ts:30`, `src/temporal/store.ts:71` phục hồi cursor. `src/persistence/journal.ts:152`, `src/persistence/usage.ts:9`, `src/persistence/brain-audit.ts:32` cung cấp recovery journal, usage ledger và audit. Cần history Temporal, SQL, order/incident ID và receiver xác nhận notice.
- **Test và fixture.** `Server outage retains ingress and replays the same waiting history on persistent SQL` và `Raw provider, CLI, Personal and Company canaries never enter recorded history`, `test/integration/temporal.test.ts:979`, `:1083`, job 137282028420, dòng 3593, 4014. `Compatible unmarked recovery history replays with the marked bundle`, `test/temporal/workflow.test.ts:719`, job 137282028341, dòng 342. Lỗi, nội dung canary và notice receiver do harness điều khiển.
- **Trạng thái và khả năng gọi.** **Có** cho recovery/query/redrive khi host cung cấp worker và context đã xác thực. **Không** có composition quan sát toàn task từ yêu cầu đến PR và chi phí thật. **DoD còn lại:** nối Owner receiver, correlated trace, task/Goal usage, SLO và alert drill tới execution/QA/PR thực, rồi phục hồi và đối soát một run ID (`../plan-v2.md:1457`, `:1497`).
