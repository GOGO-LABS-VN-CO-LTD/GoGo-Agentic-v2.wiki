# Addendum — mốc cuối R0 `c9d7ccf3e82dcd7d96d0bb447bcb421733e4071c` (af76f57 + PR #103)

Owner yêu cầu merge #103 rồi kiểm luôn. Delta duy nhất so với `af76f57`: PR #103 (G5 #19 slice 2, worktree lease mechanism, dormant) và shard CI mới `integration-g5-workspace`. Các file inventory/integration-matrix/golden/failure/security viết tại `af76f57` vẫn đúng cho mọi module khác (không đổi source).

## G5 Workspace/Lease (cập nhật inventory)
- Production entry point: **NONE** — code nằm dưới `src/execution/internal`, deny-only façade `submitExecution` không đổi; `check:execution` vẫn xanh.
- Real integration: job **137291216985** (run 45049461704), PostgreSQL 17 + pgvector thật, 10 case con + suite, **11/0**:
  `WriterContentionAliasAndCrossGoal`, `FixRoundResumesSameSessionAndTree`, `MutationCallbackHoldsBothPostgresLocks`, `RetryBlockedWhilePriorProcessUnconfirmedAndExpired`, `PublishRetakesFenceAfterStaging`, `HandoffOnlyFromImmediatePredecessor`, `FullMigrationRegistryAndReleaseFenceArePresent`, `RegrantDuringStagingFencesOldPublisher`, `TenantRootsRemainPrivate`, `ProductionDenyHasZeroWorkspaceEffects`.
- Mức bằng chứng: **E3** cho cơ chế lease/fencing/saved-work; **không** E4 (chưa chạy trên MacBook/host thật), không production composition.
- Còn lại (DoD #19): slice tích hợp (global ownership, renewal/rebinding, provisioning, authorized mount, migration ≥0033), nối vào authorized launch (#18 integration slice).

## Cập nhật failure-injection
- **Stale workspace lease**: trước đây NOT COVERED (draft). Nay **COVERED E3**: `RetryBlockedWhilePriorProcessUnconfirmedAndExpired`, `RegrantDuringStagingFencesOldPublisher`, `PublishRetakesFenceAfterStaging` chứng minh holder cũ/hết hạn không publish được, không nhả slot khi process trước chưa xác nhận dừng.
- **Concurrent Goals / wrong tenant (workspace)**: thêm E3 `WriterContentionAliasAndCrossGoal`, `TenantRootsRemainPrivate`.

## Cập nhật integration-matrix
Luồng 6 (Execution → supervisor → durable inventory) vẫn **BLOCKED** ở mức E2E (không có authorized launch), nhưng thêm bằng chứng E3 cho lớp workspace dưới nó.
