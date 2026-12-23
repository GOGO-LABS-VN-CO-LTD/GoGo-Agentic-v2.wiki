# Production Telegram Flow — Scope 2026-12-23

Tracking: [#557](https://github.com/GOGO-LABS-VN-CO-LTD/GoGo-Agentic-v2/issues/557). Issues labelled `must-now` / `deferred`.


**Owner-approved deferrals (not PASS, AC kept):** clone to another Mac, independent-host qualification, cross-host migration/portability, multi-host failover, kit refactor, kit framework/CI. **Not deferred:** single-host recovery/restart (same logical Run, durable resume, zero duplicate effects, no DB edits, no gate bypass).

**Owner decisions 2026-12-23:** (1) one-time versioned *delegation envelope*; a service on the mini issues short-lived grants, attests and mints GitHub tokens per Run; `owner.key` stays off the mini; per Run the Owner only taps buttons (plan, Run confirmation if policy requires, material replan, acceptance). (2) Intake: Owner opens an empty forum Topic and sends the request; that Topic becomes the Goal Topic (one request per Topic). (3) Legacy pilot run `pilot-ff4a29b-…-6d442249` continues to terminal **in parallel** (separate lane). Earlier: approval via Telegram buttons, Mini App/Face ID deferred (2026-12-22).

Issues are labelled `must-now` / `deferred` from the SA triage (`dev/handoffs/agentic-v2/night/prodflow-brief.md` §D, snapshot 2026-12-22). Flakes/infra stay `deferred` unless they block a must-now candidate.

## Critical path (SA brief §C)
1. Parallel now: **A1/A2** Telegram intake → Goal + logical Run + Topic (#269/#352/#16, #376/#271/#351) · **PR1 #355** outbound card/outbox → **PR2 #12/#356** four inline decisions · **B1** delegation envelope + window (#6/#246/#326) · land reviewed qualification PRs **#512** (lost push ACK), **#513** (P06→P07), **#510** (P08), **#514** (P09 report/usage), **#516** (P12 delivery), one at a time.
2. Head of flow: **A3** clarification (#8/#9/#354) + PR1/PR2 → planner/critic → Owner decision → **B2** approval→claim→grants/export (#245/#365) → **B3** attest→handover→prepare (#327/#232). In parallel **#341/#362** A→B witness (#339/#358), **#511** successor proof prompt.
3. Business task instead of the proof file (#487/#499), target repo `GoGo-Agentic-v2-sandbox` (to confirm).
4. **B4** QA/review/fix loop (#22/#443/#504) → **B5** publish→snapshot/import→reconcile + required CI (#20/#384) → **B6** report → Accept/Request changes → terminal (#12/#29/#355/#384).
5. **B7** recovery on the same mini, seven faults (#377/#385/#505/#359), then live UAT on the mini.

## GO / NO-GO (single-host scope)
NO-GO for daily use today. GO when one business Goal completes from Telegram with evidence for all six gates: P0-1 intake · P0-2 review/decision · P0-3 unattended execution incl. A→B · P0-4 output (finding→fix→independent pass, PR + required CI, readback, one settlement) · P0-5 seven single-host faults, zero duplicates · P0-6 report → Owner Accept → terminal exactly once.

Sources: `qualification/uat-20261222/uat-readiness-audit.md`, `night/tgbtn-design.md`, `night/prodflow-brief.md`. Decisions: `dev/policy/decisions-log.md` 2026-12-23.
