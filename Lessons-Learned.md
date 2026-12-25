# Lessons Learned — pain points, issues and resolutions

Purpose: a durable record of what went wrong while building GoGo-Agentic V2, why, and how it was fixed. Every entry is written so it can later be ingested into the Brain as a structured fact. Format per entry: **Symptom → Root cause → Resolution → Evidence → Prevention**. Append new entries at the top of each section; never rewrite history, add a correcting entry instead.

## 1. brain-real (Cognee 1.6.10 live qualification)

### LL-BR-01 · Read-only container had no /tmp (2026-11-21)
- **Symptom:** first brain-real run failed immediately: tsx `ENOENT /tmp/tsx-501`.
- **Root cause:** candidate container runs with `--read-only`; tsx needs a writable temp dir.
- **Resolution:** bounded tmpfs `--tmpfs /tmp:rw,nosuid,nodev,size=64m,nr_inodes=4096,mode=1777` (#78).
- **Evidence:** run after #78 reached the suite.
- **Prevention:** any read-only sandbox needs an explicit, size-bounded writable scratch.

### LL-BR-02 · Completion status name mismatch (2026-11-21)
- **Symptom:** ingest rows failed `ingest_completion_unconfirmed`.
- **Root cause:** Cognee 1.6.10 reports `PipelineRunCompleted`; the adapter regex did not accept it.
- **Resolution:** status regex `/^(pipeline_run_?completed|pipelineRunCompleted|completed|success)$/i` (#69).
- **Prevention:** pin provider enums from the live pinned version, not from docs.

### LL-BR-03 · Admin calls timed out at the search budget (2026-11-21)
- **Symptom:** `TimeoutError` on dataset/permission admin calls.
- **Root cause:** admin calls shared `SEARCH_MS=1000`.
- **Resolution:** admin calls bounded at 5 s; searches keep SEARCH_MS (#69).
- **Prevention:** separate budgets for control-plane vs measured data-plane calls.

### LL-BR-04 · Strict schema vs the real /search envelope (2026-11-21)
- **Symptom:** Zod strict parse failed on live search responses.
- **Root cause:** schema written from docs; real envelope has group fields (`dataset_id`, `dataset_name`, `dataset_tenant_id`, `search_result`) and 26-key hits.
- **Resolution:** pinned schema captured from the live 1.6.10 response; separate strict schema for `CHUNKS_LEXICAL` (graph node shape, `type: 'DocumentChunk'` literal) (#69, R69-F-03).
- **Prevention:** capture provider shapes from the pinned image; one strict schema per mode; never widen to make a test pass.

### LL-BR-05 · First search after cognify ~1.5 s (2026-11-21)
- **Symptom:** every row timed out in shared bootstrap.
- **Root cause:** cold dataset open on first search.
- **Resolution:** Owner decision: one warm-up per dataset after cognify, excluded from measurement, timed from control-side log stamps (±250 ms) (#79).
- **Prevention:** separate warm-up from verdict, and make the validator prove the warm-up happened where claimed.

### LL-BR-06 · LRU=2 eviction made searches slow again (2026-11-21)
- **Symptom:** ~1520 ms searches even after warm-up; repeat search 71 ms.
- **Root cause:** `DATABASE_MAX_LRU_CACHE_SIZE=2` evicted datasets; reopen ~1.5 s.
- **Resolution:** Owner option A: LRU 8 (p50 63 ms, p95 78 ms); later re-warm before every counted search (option A) because the suite uses >8 datasets.
- **Prevention:** size provider caches against the number of live tenants/datasets; reopen latency is a production finding for infra sizing (G8).

### LL-BR-07 · OOM kill caused a 401 cascade that looked like isolation failures (2026-11-21)
- **Symptom:** many rows failed `provider_http_401`, isolation rows looked broken (BR-14/15/19/26/29/31).
- **Root cause:** each open dataset spawns vector + graph child processes (~0.35–0.44 GB); worker ~2.2 GB; at 3 GiB Cognee was OOM-killed at the 5th dataset; the restarted worker generated a random JWT secret, invalidating all tokens.
- **Resolution:** Owner raised Cognee to 6 GiB and Colima to 10 GiB; per-run `FASTAPI_USERS_JWT_SECRET` passed only to the compose environment; Gate 0 re-measured and re-signed (#79).
- **Evidence:** runs 9028–9031, peak 3.8–5.0 GiB, no OOM; Gate 0 run ba713d81.
- **Prevention:** before trusting a security failure, check for a cascade (OOM, restart, auth reset). Never weaken an isolation assertion; re-measure.

### LL-BR-08 · Validator timed the warm-up but not the counted search (2026-11-21)
- **Symptom:** Astra found a 1500 ms counted search could still produce PASS.
- **Root cause:** `matches()` ignored the counted request's timestamp.
- **Resolution:** each counted search bounded by SEARCH_MS on control-side timestamps (#79, 971e2a7).
- **Prevention:** every budget claimed in a receipt must be checked against control-side evidence, not candidate-reported numbers.

### LL-BR-09 · Searches outside marker windows were invisible (2026-11-21)
- **Resolution:** reject any `POST /search` outside bootstrap/row windows (#79). Residual: client-aborted searches leave no access-log line → trusted-admission request recorder (F-01).

### LL-BR-10 · Hidden bugs behind OOM (2026-11-21)
- **Symptom:** after OOM was fixed, new failures appeared.
- **Root cause:** duplicate synthetic `key_id` (`brains_key_id_key`) and a delete route that did not exist in 1.6.10.
- **Resolution:** unique key per brain; `DELETE /api/v1/delete?data_id=&dataset_id=` with success receipt (#69).
- **Prevention:** a crash early in a run hides later defects; re-run the full matrix after every infra fix.

### LL-BR-11 · BR-27 failed only on the musl image (2026-11-21)
- **Symptom:** BR-27 FAIL in brain-real, PASS in CI.
- **Root cause:** `@temporalio/testing` loads the glibc-only core-bridge; suite image is `node:22-alpine` (musl); CI is glibc.
- **Resolution:** Activity context built from `@temporalio/activity` only; transitive + direct guard forbids worker/testing/core-bridge imports in `test/brain-real` (#75).
- **Prevention:** match test runtime libc to production; guard native deps in sandboxed suites.

### LL-BR-12 · "Red" brain-real is not always a failure (2026-11-21)
- **Fact:** the driver exits with the suite status, so BLOCKED rows make the job red even when the validator accepted every receipt (22 PASS / 11 BLOCKED / 0 FAIL). Read the TAP + validator result, not the job colour. Qualification needs 33/33 (#81).

## 2. CI and GitHub

### LL-CI-01 · Temporal shards waited on Sengi (2026-11-21)
- **Resolution:** Temporal shards moved to Blacksmith (#76); shard split (#71); short injected timings (#72).

### LL-CI-02 · A PR controls its own CI admission (security CI-62-01 / CI-71-01)
- **Root cause:** `ci.yml` runs on `pull_request` from PR content; shard matrix built by candidate code; `find-ci-receipt.ts` trusted names.
- **Resolution (in progress):** trusted-admission design (Astra Rev 2), App `gogo-admission`, environment `trusted-admission`, `enforce_admins`; S1 verifier (#83). Issue #82.
- **Prevention:** admission must be decided by a trusted revision; candidate-produced names/matrices are never authority.

### LL-CI-03 · Committed Python bytecode (2026-11-21)
- **Root cause:** `git add -A deploy` after running validator tests.
- **Resolution:** #80 removed it and ignored `__pycache__/`, `*.pyc`.
- **Prevention:** stage explicit paths; keep ignore rules for every language used.

### LL-CI-04 · Stacked PRs after squash merge (2026-11-21)
- **Symptom:** rebasing #69/#75 conflicted on control files.
- **Root cause:** stacked branches carried old copies of control files that had since landed via separate PRs.
- **Resolution:** rebuild by path: branch from develop, take only candidate paths from the old tip; retarget the child PR before deleting the parent branch.
- **Prevention:** control and candidate code never share a PR.

### LL-CI-05 · Local branch upstream pointed at develop
- **Symptom:** plain `git push` tried to push to `develop`.
- **Resolution:** push with an explicit refspec `HEAD:refs/heads/<branch>`; reset upstream. Branch protection blocked nothing here because we stopped first.
- **Prevention:** always push with an explicit refspec from worktrees.

## 3. Policy engine (G4 V2-014)

### LL-G4-01 · PL/pgSQL IF ends at its first THEN
- **Symptom:** migration 0026 parse error 42601.
- **Resolution:** compute the nested CASE into a variable before the IF.

### LL-G4-02 · pg returns custom array types as strings
- **Symptom:** 7 S3 integration tests failed with empty errors.
- **Root cause:** `v2.id[]` decoded as a string; Zod rejected it before any policy path ran.
- **Resolution:** cast to `text[]` in the query.
- **Prevention:** cast custom-domain arrays explicitly; empty error strings mean a lost error object — log the real cause.

### LL-G4-03 · A mutant test failed for the wrong reason
- **Root cause:** SQL wrapped across lines, the mutation removed only one side; PostgreSQL raised a different error and `assert.rejects` hid it.
- **Resolution:** match across line breaks; assert the intended failure.
- **Prevention:** a mutant must fail at the intended assertion, not just fail.

### LL-G4-04 · Recovery artifact vs later migrations
- **Root cause:** a recovery build cut at S2 cannot serve a DB that already applied 0028.
- **Resolution:** Astra SA Revision 3.6: two pinned artifacts by DB history; rehearse with the exact executable.

## 4. Process and collaboration

### LL-PR-01 · Reviews: one find round, one confirmation, then the SA fixes
- Prevents endless review loops; the SA fixing the remainder is accountable.

### LL-PR-02 · Alternate coders and reviewers (Opus↔Sol, Fable↔Astra); reviewer ≠ writer
- Reduces shared blind spots; recorded in `dev/handoffs/agentic-v2/plan-sec-a3-20261121.md`.

### LL-PR-03 · Agent claims need verification
- Several agent reports were partly wrong (a "byte-identical" claim covered only owned files; a FAIL-before case did not reproduce). Reviewers re-ran fault injection. Rule: verify claims with commands; record corrections in the PR.

### LL-PR-04 · Shared admin token is a residual risk
- Branch protection with `enforce_admins` stops mistakes, not a deliberate admin-token bypass. Production needs a non-admin agent identity (O-7).

### LL-PR-05 · Codex refuses to run outside a git repo
- **Symptom:** two Astra runs exited instantly; output said "Not inside a trusted directory and --skip-git-repo-check was not specified".
- **Root cause:** workspace root is not a git repo; only worktrees are.
- **Resolution / prevention:** always pass `--skip-git-repo-check` when `-C` is the workspace root; check the `.out` tail a few seconds after launch.

### LL-PR-06 · Approvals relayed agent-to-agent are not consent
- **Symptom:** Owner chose "install Colima"; the Opus agent's `brew install colima` was denied by Claude Code's permission system ("Undermining Oversight").
- **Root cause:** the Owner's choice reached the agent only as an agent message; host installs need the user's own action or a permission rule.
- **Resolution:** Owner runs `! brew install colima` in the main prompt. **Prevention:** host-level installs go to the Owner directly.

### LL-G4-05 · PostgreSQL infers one type per parameter
- **Symptom:** S4a fixture failed with `42P08 inconsistent types deduced for parameter $4` (CI only; no local PG).
- **Root cause:** the same `$4` was used as `v2.digest` and as `text` in one statement.
- **Resolution:** explicit `$4::text` casts; domain/FK checks still run on write. **Prevention:** cast reused parameters; run PG shard before claiming CI-ready.

### LL-G4-06 · Shared fixture scope turns one failure into a cascade
- **Symptom:** 10–14 PostgreSQL tests failed after one S4a case (audit counts 3≠1, revision_conflict, FK errors, closed pool).
- **Root cause:** S4a cases wrote into shared scopes/pools; the 240 s suite timeout then hid later results.
- **Resolution:** per-case database/pool for S4a ingress; suite timeout 420 s; assertions unchanged.

### LL-S0-01 · Offline rehearsal needed six runs; each failure was the runner, not the product
- **Symptoms → fixes:** Docker `--tmpfs` is `noexec` (esbuild postinstall EACCES → `exec` on that one tmpfs); cleanup aborted under `set -e` and lost logs (`set +e` in cleanup); `colima delete` kept the data disk (`--data`); `temporal-sql-tool` defaults to port 3306 (`-p 5432`); bind mountpoint inside a read-only bind must pre-exist (`mkdir`); Temporal image env-var start exited in 3 s (start like gate0 with a config file); namespace missing + frontend cache (~10 s); no Cognee readiness wait (gate0 `wait_ready`).
- **Prevention:** reuse the repo's proven start commands (gate0 / temporal-topology) instead of re-deriving; always save container logs before cleanup; never let one slow step mask a missing readiness wait.

### LL-PR-07 · Squash-merged group PR breaks follow-up merges
- **Symptom:** merging develop into the old G4 branch after #74 squash conflicted in 12 files.
- **Resolution:** `git rebase --onto origin/develop <old-head>` for the follow-up commit only (git.md stacked-PR rule).

### LL-PROC-01 — Two Claude sessions drove the same pipeline (2026-11-22)
- **Symptom:** in PR #105's worktree two Opus agents fixed PRA-F-01 at once; one agent's mutant-restore overwrote the other's `control.ts`/`publisher.ts`, the mutants log got a foreign section ending MISMATCH, and #103's worktree had 6 partial edits from an agent this session never launched.
- **Root cause:** a second session (same scratchpad, same agent IDs reachable) resumed the same subagents/worktrees with no ownership lock.
- **Resolution:** Owner named one owning session; the other stopped all writes and handed off; dirty trees backed up (scratchpad `backup-mixed-*`), reset to HEAD, fixes relaunched with one writer per worktree.
- **Evidence:** cross-session messages 2026-11-22 ~18:20 ICT; `ta-pra-mutants.log` superseded section.
- **Prevention:** one session owns `dev-worktrees-v2-*` writes; one writer per worktree; agents never run mutants in a shared tree; check `git status` before resuming an agent in a worktree.

---
Source: decisions-log 2026-11-21, PRs #64–#83, issues #81/#82, review files in `dev/handoffs/agentic-v2/`.

### LL-R0-01 — Test xanh không phải E2E (2026-11-23)
- **Symptom:** 8/8 suite exact SHA xanh (1042 pass) nhưng Golden Scenario không chạy được.
- **Root cause:** các module có E3 riêng lẻ; không có production composition root/entry nối chúng; execution deny-only theo thiết kế.
- **Resolution:** R0 ghi rõ PASS/EXPECTED_DENY/BLOCKED/NOT_IMPLEMENTED từng bước; critical path B1–B3.
- **Evidence:** `rehearsal-R0-af76f57/final-report.md`.
- **Prevention:** mỗi rehearsal phải thử entry production thật và đếm luồng E2E, không đếm số test.

### LL-R0-02 — Sandbox Codex chặn `/bin/ps` (2026-11-23)
- **Symptom:** Sol/Astra báo `npm run check` đỏ 2 test `runner-guard` dù code đúng.
- **Root cause:** sandbox `workspace-write` cấm inspect process cha.
- **Resolution:** DEV chạy lại `npm run check` trên host trước khi commit.
- **Prevention:** coi 2 test runner-guard fail trong sandbox là môi trường; luôn có lượt check trên host.

### LL-GIB-01 — QEMU 8.2 không nhận `serial=` trên `-drive` khi `format=raw`
- **Symptom:** build guest thật lần đầu (run 45110972583 @9ffb67b) chết ngay ở bước provision: `Block format 'raw' does not support the option 'serial'`; log lại ghi "124 = timeout after 3000s".
- **Root cause:** builder truyền thuộc tính device (`serial`) vào block backend `-drive ... if=virtio`. Unit/YAML test dùng fake qemu nên không bắt được. Thông báo lỗi gộp mọi exit code thành "timeout".
- **Resolution:** gắn đĩa bằng `-drive if=none,id=X` + `-device virtio-blk-pci,drive=X,serial=…`; tách exit 124 với lỗi khởi động QEMU; test khoá dạng tham số (Sol, `bugfix/GOGO-82-guest-build-qemu-drive`).
- **Evidence:** run 45110972583; `dev/handoffs/agentic-v2/guest-image-builder-mutants.log` mục "Real build fix 1".
- **Prevention:** fake tool không thay lần chạy thật — theo directive 2026-11-23, builder chỉ tính QUALIFYING sau build thật. Kiểm tham số QEMU theo đúng bản trên runner.

### LL-G5-01 — Gate check ném EROFS trên `/` của macOS (2026-12-05)
- **Symptom:** pilot prep trên Mac mini chết `EROFS: read-only file system, access '/'` tại `pilotOwnerGateOpen`.
- **Root cause:** kiểm runtime-không-ghi-được đi tới `/`; volume hệ thống macOS sealed trả `EROFS`, code chỉ coi `EACCES/EPERM` là không ghi được.
- **Resolution:** #347 → PR #348 (`b7b0432`) coi `EROFS` như không ghi được; xác nhận trên host (gate PASS).
- **Evidence:** [[G5-Pilot-Trial-20261205]].
- **Prevention:** mọi phép kiểm quyền ghi đi lên tới `/` phải xử lý `EROFS`; chạy thử trên macOS thật trước khi tin fixture.

### LL-G5-02 — Reset DB làm mất namespace Temporal (2026-12-05)
- **Symptom:** prep `5 NOT_FOUND: Namespace g5-pilot is not found` sau commission PASS.
- **Root cause:** reset pilot DB xoá persistence Temporal; commission không đăng ký lại namespace.
- **Resolution:** `g5-namespace.sh` (idempotent, retention 30 ngày).
- **Prevention:** commission/doctor phải kiểm và tạo namespace; thêm vào checklist reset.

### LL-G5-03 — Kit chờ thứ không ai tạo được (canary live, evidence issuer) (2026-12-05)
- **Symptom:** prep chờ "lượt launcher canary thật" 180s rồi BLOCKED; audit tìm thêm bước issuer cần evidence độc lập không có công cụ.
- **Root cause:** runbook mô tả bằng chứng cần có nhưng release/kit không có entrypoint sinh ra nó (critic thật luôn chạy Claude CLI).
- **Resolution:** #364 canary mode; kit `g5-issuer-evidence.mjs`, `g5-run-pilot.sh`.
- **Prevention:** audit tĩnh toàn bộ chuỗi (mỗi điều kiện → entrypoint → file:line) trước lần chạy host đầu tiên.

### LL-G5-04 — colima/docker nuốt stdin của heredoc SSH (2026-12-05)
- **Symptom:** `g5-g5rt-nomount.sh` dừng im lặng ngay sau `colima start`, các bước kiểm sau không chạy.
- **Root cause:** script chạy qua `ssh … 'bash -s' <<EOF`; `colima` đọc stdin và tiêu thụ phần còn lại của script.
- **Resolution:** chạy phần còn lại riêng; thêm `</dev/null` cho colima/docker trong script.
- **Prevention:** mọi lệnh trong heredoc SSH có thể đọc stdin phải `</dev/null`, hoặc scp file rồi chạy.

### LL-G5-05 — Lệnh approve TA bắt buộc `ttl_hours` (2026-12-05)
- **Symptom:** run publish approve thất bại `Invalid input: expected string, received undefined` ở `ttl_hours`.
- **Root cause:** workflow ghi `ttl_hours` không bắt buộc nhưng publisher schema yêu cầu.
- **Resolution:** chạy lại với `-f ttl_hours=24`.
- **Prevention:** lệnh approve gửi Owner luôn kèm `ttl_hours`; sửa mô tả workflow cho khớp schema.

### LL-TA-01 — Tách slot TA bị guard được bảo vệ chặn, dù brief đã báo trước (2026-12-20)
- **Symptom:** PR #522 (issue #521, head `eb70727`) tách 3 slot nặng thành 6. CI thường xanh (run 50604345414, 50609813860) nhưng TA request run 50610729064 và CI Guest-like run 50609814045 đỏ tất định: `Proposed integration-postgres-b-recovery minimum must be at least 13`. Không phải flake.
- **Root cause:** TA lấy policy từ develop. `effectivePolicy(active, proposed)` (`tools/trusted-admission/effective-policy.ts:25`) từ chối mọi slot có `minimum` mới thấp hơn hoặc biến mất (`:36` throw); ngoại lệ duy nhất là cách chia dispatch-planner của #458 (`preservesPilotSplit`, `:12`, `:34–35`). Candidate không thể tự bỏ slot cũ. Brief Astra (`qsp-brief.md:3`) đã gọi `effectivePolicy()` của base và ghi "Cutover qua TA hiện `BLOCKED` ở protected policy", review (`qsp-review.md`) ghi "**BLOCKED — cutover/TA evidence**. Base từ chối split trước approval", confirm (`qsp-confirm.md`) ghi "AC 2.02 vẫn chờ Owner chốt cutover" — nhưng dòng verdict vẫn `clean`. Track script chỉ dừng khi brief có `NO-GO` ở 3 dòng đầu (`~/.claude/jobs/11f98767/tmp/track-q.sh:52`; brief ghi `BLOCKED`, không phải `NO-GO`) và chỉ đọc từ khoá verdict đầu tiên (`track-q.sh:31`), nên PR được mở, `pr-flow` đưa Ready và chờ TA → mất một vòng CI + TA (`qsp.status` 07:59Z–10:30Z) mới dừng. Sol/Astra không bỏ sót guard; điều phối bỏ qua ghi chú BLOCKED.
- **Resolution:** làm hai bước như tiền lệ #458: PR #465 (`e484882`, stage) → PR #466 (`c768a52`, cutover). Issue #523 / PR #524 (head `62313eb`, draft) dạy guard đúng 3 cách chia (postgres-b-recovery 13→6+7, dispatch-planner 17→10+7, transition-close 13→6+7), chặt như `preservesPilotSplit`; sau khi #524 merge thì rebase #522. Owner 2026-12-20 đổi sang luật tách chung: #524 đóng, gộp vào #533 (issue #525) cùng tool `ta:slot-budget` báo slot vượt 70% trần. Thêm `ta-precheck.sh`: chạy `inspect()` được bảo vệ của develop cục bộ trước Ready/push, nên loại lỗi này giờ lộ ra sau vài giây thay vì sau một vòng TA. `track-q.sh` ghi mọi dòng `BLOCKED` của brief vào status, và prompt confirm phải xét mục "Bổ sung SA" của brief. #533/#522 chưa merge tại 2026-12-21 (bị LL-TA-02 chặn).
- **Evidence:** run 50610729064, 50609814045 @`eb70727`; `qsp.status` dòng STOP 10:30:36Z; `qsp-brief.md:3`; `effective-policy.ts:36` @`a053650`; issue #523.
- **Prevention:** mọi thay đổi roster/slot/minimum phải chạy `effectivePolicy(policy develop đang chạy, policy đề xuất)` cục bộ trước khi review kết thúc; throw ⇒ tách PR stage guard trước. Một ghi chú `BLOCKED` trong brief/review chặn Ready giống `changes-required` — pipeline không được chỉ đọc dòng verdict.

### LL-TA-02 — Trần QEMU 18 phút và độ dao động runner hosted (2026-12-20)
- **Symptom:** PR #519 đỏ TA hai lần do chạm trần, không phải do code: run 50587789606 slot `integration-postgres-b-recovery` 1,080,179 ms `ETIMEDOUT`; run 50589660727 slot `integration-temporal-pilot-dispatch-planner` 1,080,226 ms `ETIMEDOUT` (b-recovery cùng lượt 1,080,122 ms). Slot chạm trần báo `Admission guest host command failed`.
- **Root cause:** `guestTimeout = 1_080_000` ms cho mỗi slot (`tools/trusted-admission/gate.ts:311`, Owner 2026-11-25). Ba slot đã sát trần, và cùng một slot dao động mạnh giữa các lượt trên executor GitHub-hosted ubuntu-24.04 (`qemuElapsedMs`, #515 run 50549711387 xanh + hai run của #519): b-recovery 1,033,720–1,080,179; dispatch-planner 668,798–1,080,226; transition-close 622,735–1,011,238. Lượt xanh (#515) không chứng minh có dư địa. Nguyên nhân của độ dao động (CPU host, I/O): chưa xác định.
- **Resolution:** Owner 2026-12-20 không nâng trần; tách 3 slot nặng thành 6 (#521 → #523/#524 rồi #522, xem LL-TA-01). Thêm lane chẩn đoán chạy một slot temporal-pilot trong QEMU ngoài TA (#518 / PR #520, draft, advisory). Cả hai chưa merge tại 2026-12-20. **2026-12-21:** b-recovery vượt trần ngay trên develop: TA #531 đạt 1,050,900 ms (97%); TA #534 và Guest-like #533 (run 50664045514, không đổi code sản phẩm) đều `ETIMEDOUT` (1,080,161 ms). Mọi TA đều chạy slot này, kể cả #533 mà việc tách slot phụ thuộc, nên việc land bị deadlock. Owner chọn tăng tốc test (issue #536): không bỏ ca, không nới assertion, không nâng trần. Test lấy từ candidate nên PR tăng tốc tự qua TA được.
- **Evidence:** bảng `qemuElapsedMs` trong issue #521; `gate.ts:311` @`a053650`; tiền lệ #458 (dispatch-planner 960,090 ms ≈ 89% trần, executor 49087899539).
- **Prevention:** theo dõi `qemuElapsedMs` theo slot qua nhiều lượt và lấy giá trị lớn nhất, không lấy một lượt xanh; tách slot phải xong **trước** khi slot chạm trần, vì sau đó chính PR tách cũng không qua TA được; slot nào vượt ~60% trần (mục tiêu của #458) thì mở issue tách trước khi PR khác bị đỏ thay. Không nâng `guestTimeout` để chữa.

### LL-TA-03 — Flake chỉ đỏ trong TA guest mà không có TAP (2026-12-19 → 2026-12-20)
- **Symptom:** trên các head của #503, mỗi lượt TA đỏ một ca khác nhau trong khi CI thường xanh cùng SHA: #509 — `#497 Owner closes an approved Goal before admission` (slot dispatch-planner, executor 50519883105 @`e7f8d36`, CI 50519685148 xanh; kèm ca #450 theo #517); #517 — `#332 … critic-prestart-retry` (slot `integration-temporal-pilot-critique-b`, executor 50577339643 @`cde5a9a`, `qemuElapsedMs=533031`; CI 50578234157 slot đó xanh).
- **Root cause:** chưa xác định. Hai yếu tố làm mất bằng chứng đã xác nhận: (1) TA chỉ xuất `diagnostic` (slot, step, exit, ordinal, name, failureType, pass/fail/skip, tapBytes), không có TAP/assertion (`tools/trusted-admission/contract.ts:206–220`, `gate.ts:113–135,513–521` theo `qg-sa.md` §4); (2) helper `prepare()` biến child rejection thành giá trị `Error` rồi đưa thẳng vào `receipt.parse(...)` ở lần `prepare(pass)` thứ hai và replay, nên nếu child chết vì deadline/fence thì lỗi sẽ chỉ hiện ra như lỗi Zod (chưa chứng minh điều này xảy ra ở lượt đỏ của #517) (`test/integration/g5-pilot-dispatch.ts:2849–2862` @`cde5a9a`; nhánh concurrent đã `throw result` ở `:2502,2693`). Giả thuyết dẫn đầu (deadline bên trong ca bị guest chậm tiêu hết) chưa có assertion chứng minh; SA không gộp ba ca chung nguyên nhân (`qg-sa.md` dòng đầu, §1).
- **Resolution (đang làm):** PR #519 (head `d16ed2a`, Refs #517) giữ nguyên Error/exit code/stderr của child trước `receipt.parse`, regression FAIL-before trong `test/tools/g5-pilot-dispatch.test.ts`; PR #519 chưa qua TA (đỏ vì trần, LL-TA-02). Với #509, PR #515 (`a053650`, đã merge) giữ lỗi child exit sớm trong harness close; #509 vẫn mở. Lane QEMU một slot (#518/#520) để đọc TAP thật. Đổi manifest/log TA để xuất thêm phase/message cần Owner (`qg-sa.md` §4). #509, #517 còn mở.
- **Evidence:** issue #509, #517, #518; PR #519; `dev/handoffs/agentic-v2/night/qg-sa.md` §1–§5.
- **Prevention:** mọi helper chờ child phải truyền nguyên lỗi child trước khi parse/compare; ca guest-only mở issue ngay lần đầu (`docs/ci-policy.md`) và không rerun-until-green; cần đường lấy TAP trong QEMU ngoài TA trước khi kết luận nguyên nhân.

### LL-PROC-02 — Bước SA-fix của `pr-flow` im lặng không làm gì (phát hiện 2026-12-20)
- **Symptom:** khi CI draft đỏ, `pr-flow` ghi `flow Astra SA-fix (cifix)` rồi chỉ 3–5 giây sau đã `CI run <cùng id> watching` và lại đỏ, không có dòng `cifix check`/`pushed`. Biến thể tệ hơn: run được xem lại tự xanh mà không có fix nào (`a3-305.status:22–24`, `p458c.status:13–15`), flow đi tiếp như thể SA-fix đã sửa. Ví dụ: `p502.status:45–47` (2026-12-20T04:12:52Z, run 50578234157), `q509.status:14–16` (run 50543749379), `night-p489.status:9–11`, `tg6.status:75–77`. Dạng này sớm nhất trong log là `lc-t1.status:91` (2026-12-07T08:39:47Z); trước đó (vd `lc-t1.status:21`, 2026-12-06) SA-fix có chạy check và push.
- **Root cause:** `pr-flow.sh` gọi `cifix.sh $key "$br" $iss >/dev/null 2>&1` — 3 tham số (`pr-flow.sh.bak-20261220:42`, cùng dòng trong mọi bản `pr-flow-<n>.sh`), trong khi `cifix.sh` cần 5 (`key issue pr base title`) và chạy `set -u` (`cifix.sh:3–4`). Bash thoát ở `base=$4`; stderr bị bỏ vào `/dev/null`, và sau đó không kiểm HEAD có đổi hay không, nên flow coi như SA-fix đã chạy. Lời gọi 3 tham số không đổi qua mọi bản `pr-flow-<n>.sh`/`pf-*.sh`, và tới 2026-12-06 nó vẫn chạy được (log `cifix check …`/`cifix pushed … (caller watches CI)`); nên khả năng cao là `cifix.sh` bị viết lại sang chữ ký 5 tham số (gọi `sa-fix-t1ta.sh`, log `sa check`) mà nơi gọi không được sửa, giữa `lc-t1.status:21` và `:91`. Bản `cifix.sh` cũ không còn trên đĩa; thời điểm đổi chính xác: chưa xác định.
- **Resolution:** 2026-12-20 sửa lời gọi đủ 5 tham số, ghi output vào `$N/$key-cifix.out` và log exit code (`pr-flow.sh:43–45`); thêm guard: so HEAD trước/sau, không có commit mới thì `STOP CI red, SA-fix made no change (escalate)` (`pr-flow.sh:42,47`). Lượt đầu sau khi sửa (`qsp.status:14–17`, 08:14Z) SA-fix chạy thật: check 2709 pass, push, CI 50604345414 xanh.
- **Evidence:** diff `pr-flow.sh.bak-20261220` ↔ `pr-flow.sh`; `cifix.sh:2–4`; `qsp-cifix.out`; các file `.status` nêu trên.
- **Prevention:** script điều phối không nuốt stderr của bước con; mỗi bước "sửa" phải chứng minh có tác dụng (commit mới, hoặc STOP); đổi chữ ký script thì grep mọi nơi gọi (kể cả bản sao `pr-flow-<n>.sh`); script dùng `set -u` kiểm `$#` và in usage; chạy thử nhánh lỗi của orchestration một lần trước khi dùng qua đêm.

### LL-PROC-03 — `pr-flow` gửi run CI bị skip sang SA-fix (2026-12-21)
- **Symptom:** #533 push tay trước khi flow chạy; flow xem run `pull_request` 50664038555 (`conclusion=skipped`, mọi job skip) và coi là đỏ. Astra cifix chạy 41 phút, không đổi gì, rồi flow `STOP CI red, SA-fix made no change`.
- **Root cause:** `watch_ci` trả 3 cho run skip, nhưng `draft_ci_or_fix` coi mọi mã khác 0 là đỏ.
- **Resolution:** mã 3 thì dispatch CI draft (`ci.yml`, có label `ci:integration`) rồi xem lại; skip lần hai thì STOP. Không bao giờ gửi run skip sang SA-fix.
- **Evidence:** `qgs.status`, run 50664038555, 50668477678.
- **Prevention:** mỗi mã trả về của bước con phải có nhánh riêng; "không có bằng chứng" khác "đỏ".

### LL-KIT-STDIN-01 — `sudo -u X node … /dev/stdin <<<…` lỗi EACCES trên macOS (2026-12-23)
- **Symptom:** bước 1 successor (`g5-step1-snapshot.sh`) trên mini dừng `BLOCKED STOP B5` với `EACCES: permission denied, open '/dev/stdin'` tại `g5-successor-snapshot-ro.sh:48` (`sudo -Hu gogo-runtime node … b5-capture /dev/stdin <<<"$control"`).
- **Root cause:** bash 3.2 (macOS) hiện thực here-string bằng file tạm 0600 thuộc user gọi (root). Mở lại đường dẫn `/dev/stdin` trên macOS kiểm quyền của file gốc, nên process đã đổi UID không mở được, dù fd 0 đã được kế thừa.
- **Resolution:** `g5-pilot-successor.mjs` đọc thẳng fd 0 khi tham số là `/dev/stdin` (`fs.readFileSync(file === '/dev/stdin' ? 0 : file)`). Tái hiện local: bản cũ EACCES, bản mới OK; dry-run 28 PASS; lần chạy thứ hai trên mini PASS.
- **Evidence:** `~/g5-step1-logs/step1-20261223T000504Z.log` (PASS), `night/kit553-stdin.diff`, `night/kit553-dryrun-stdin.log`, Astra `night/step1-astra.md` (F-15 P2 clean).
- **Prevention:** qua ranh giới UID đọc fd 0, không mở lại `/dev/stdin`/`/dev/fd/N`; here-string bash 3.2 là file tạm nên không dùng cho secret (dùng pipe ẩn danh `3< <(printf %s "$X")`).

### LL-G5-06 — Runbook hỏi mật khẩu từng bước (2026-12-25)
- **Symptom:** rb8 archive hỏi sudo, mật khẩu reader hai lần và một chữ xác nhận cho mỗi bước; Owner phải ngồi chờ và gõ lại nhiều lần trong một lượt.
- **Root cause:** mỗi runbook được thiết kế như một lệnh độc lập có prompt riêng; không có lớp điều phối giữ secret và kế hoạch cho cả chuỗi.
- **Resolution:** entrypoint `g5-rb8-rb9-run-all.sh` hỏi mỗi secret một lần, giữ trong bộ nhớ, truyền qua fd3/fd4; một xác nhận `RUN-ALL` gắn với SHA-256 của kế hoạch; driver expect trả lời prompt theo bảng cho phép từng phiên.
- **Evidence:** `night/rb8-oneentry*.diff`, review Astra `night/rb8-oneentry-review.md`, `night/rb8-oneentry-confirm.md`.
- **Prevention:** yêu cầu "nhập một lần, tự chạy hết" là điều kiện bắt buộc trong brief của mọi kit Owner chạy ([[G5-Budget-Window-and-Runbook-Requirements]]).

### LL-G5-07 — Gate archive giả định cả scope chưa có receipt (2026-12-25)
- **Symptom:** rb8 archive-expired dừng `LEDGER_FAILED scopeRows=4 (cần 0)` dù nonce, proof, grants, epochs đều 0.
- **Root cause:** SQL archive thêm điều kiện "cả scope không có caller receipt" chưa từng đối chiếu dữ liệu thật; B5 source read chỉ đếm theo proof. Scope có sẵn 4 receipt cũ.
- **Resolution:** SA quyết bỏ `scopeRows==0` khỏi gate, giữ làm chẩn đoán; điều kiện an toàn là không có receipt nào cho nonce hoặc proof này.
- **Evidence:** `night/rb8-20261225T065027Z-archive-expired.log`, `night/rb8-scoperows.md`.
- **Prevention:** mỗi điều kiện của gate phải có nguồn (spec hoặc dữ liệu đo); in nguyên dòng ledger ra log để lần dừng sau tự giải thích được.

### LL-G5-08 — Identity proof của Owner trên mini hết hạn giữa chừng (2026-12-25)
- **Symptom:** rb8 reissue tới SUBMIT thì `BLOCKED owner_credential`.
- **Root cause:** proof identity Owner ký ngày 18/12 có hạn ≤ 30 phút (`verifiedIdentity`, `tools/g5-pilot.ts:108`); kit không làm mới trước bước dùng nó.
- **Resolution:** `g5-identity-refresh.sh` kiểm TTL trên đồng hồ mini và ký lại ngay trước bước cần; đo lại TTL caller sau khi cài identity.
- **Evidence:** `night/rb8-20261225T020708Z-reissue.log`, review `night/rb8-ownerproof-review.md`.
- **Prevention:** mọi proof có hạn ngắn phải được kiểm và làm mới tự động ngay trước bước dùng, không dựa vào lần ký trước.

### LL-G5-09 — TMPDIR macOS là symlink, custody realpath thất bại (2026-12-25)
- **Symptom:** signer dừng `AssertionError: Private path`.
- **Root cause:** `TMPDIR=/var/folders/...` trỏ tới `/private/var/...`; kit .mjs kiểm `realpathSync(path) === path`.
- **Resolution:** wrapper chuẩn hoá thư mục làm việc bằng `cd -P && pwd -P` ngay sau `mktemp`.
- **Evidence:** `night/rb8-*-reissue.log` lần nonce f936d046.
- **Prevention:** mọi đường dẫn tạm truyền vào kiểm custody phải là realpath.

### LL-G5-10 — Owner chạy kit qua SSH, không có ssh-agent (2026-12-26)
- **Symptom:** hai lượt chạy dừng ngay `BLOCKED SSH`; `ssh-add` báo "Could not open a connection to your authentication agent".
- **Root cause:** Owner ngồi ở mini và SSH vào MacBook để chạy kit; phiên SSH không có ssh-agent. `rb_ssh_probe` dùng `ssh -o BatchMode=yes` nên cần agent giữ `~/.ssh/gogo-g5-admin` (khoá có passphrase).
- **Resolution:** tạm thời Owner chạy `eval "$(ssh-agent -s)"; ssh-add ~/.ssh/gogo-g5-admin` trước. Kit round 5 tự dựng agent riêng (trap kill khi thoát), hỏi passphrase một lần trong khối nhập đầu lượt.
- **Evidence:** output Owner 2026-12-25T19:5xZ–20:06Z (VN 26/12 sáng sớm).
- **Prevention:** kit Owner phải chạy được cả trong Terminal local lẫn phiên SSH; thiếu agent là việc của kit, không phải bước tay.

### LL-G5-11 — Window cũ đã dùng hết call, kit không có đường tăng trần (2026-12-26)
- **Symptom:** đọc budget OK rồi `BLOCKED USAGE ≥ CAP` (calls 5 ≥ maxCalls 5).
- **Root cause:** successor window không được lớn hơn window trước nếu không có proof `IncreaseBudgetLimit` do Owner ký; release chỉ có signer trong test, kit chưa có.
- **Resolution:** Owner chọn phương án B: kit ký IncreaseBudgetLimit bằng owner.key ngay trước khi submit window (sống ≤ 25 phút), Owner nhập addCalls/addMicros, không mặc định.
- **Evidence:** `night/rb9-20261225T200618Z-ycPyRd7n-budget-read.budget.json`; `night/rb8-increase-stop/`; `night/rb8-increase.diff`.
- **Prevention:** khi tạo window đầu tiên, đặt trần đủ cho cả luồng (prepare ≈ 6 call/lượt), và đọc usage trước khi lên kế hoạch.
