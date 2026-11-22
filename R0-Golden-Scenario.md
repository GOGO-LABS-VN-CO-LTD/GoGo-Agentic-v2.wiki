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
