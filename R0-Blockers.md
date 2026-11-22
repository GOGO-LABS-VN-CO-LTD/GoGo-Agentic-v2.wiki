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
