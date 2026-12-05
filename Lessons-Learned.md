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
