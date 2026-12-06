# Production reference mechanisms (fetched 2026-12-06 from official docs; links per claim)

## Temporal
- Workflow ID = business ID; at most one open execution per Workflow ID. Run ID = system-generated, mutable across retry/continue-as-new; do not store/branch on it. https://docs.temporal.io/workflow-execution/workflowid-runid
- Execution chain shares Workflow ID (continue-as-new, retries, cron, reset). https://docs.temporal.io/workflow-execution
- Reuse policy (Allow Duplicate / Allow Duplicate Failed Only / Reject Duplicate / Terminate if Running); conflict policy (Fail default / Use Existing / Terminate Existing). IDs plain text — no secrets. https://docs.temporal.io/workflow-execution/workflowid-runid
- Continue-As-New: same Workflow ID, new Run ID, new history; used for long histories and moving to new code. https://docs.temporal.io/workflow-execution/continue-as-new
- Replay re-executes workflow code from history; completed Activity results are reused, Activities are not re-run during replay; crash → state recreated. https://docs.temporal.io/workflows
- Retry policy fields/defaults (initial 1s, backoff 2.0, max interval 100×, max attempts unlimited, non-retryable error types); Activities retry by default, Workflows do not. https://docs.temporal.io/encyclopedia/retry-policies
- Timeouts: set Start-To-Close; heartbeats carry progress details to next attempt; cancellation delivered only via heartbeat; server detects dead worker only via timeouts. https://docs.temporal.io/encyclopedia/detecting-activity-failures
- Signals (async), Updates (sync, validators), Queries (read-only, even after completion); Update-With-Start not atomic. https://docs.temporal.io/sending-messages
- Versioning: patched()/deprecatePatch() markers; worker versioning (build IDs). https://docs.temporal.io/develop/typescript/workflows/versioning
- Activities should be idempotent; idempotency key owned by external service (e.g. workflow id + activity id); don't hand-roll retries. https://docs.temporal.io/activity-definition

## LangGraph (JS)
- thread_id is the checkpointer primary key; required to resume; new thread_id = empty state. invoke(null) retries unfinished work; Command({resume}) answers an interrupt. https://docs.langchain.com/oss/javascript/langgraph/checkpointers
- Checkpoint per super-step (values, next, config{thread_id, checkpoint_ns, checkpoint_id}, metadata, parent); per-node pending writes stored in checkpoint_writes; successful sibling writes not re-run after failure. https://docs.langchain.com/oss/javascript/langgraph/persistence
- Durability modes exit/async/sync; crash before first durable checkpoint is indistinguishable from never-run → record admission outside the checkpointer (outbox row). https://docs.langchain.com/oss/javascript/langgraph/checkpointers
- interrupt() resume re-executes the node from the start: side effects before interrupt must be idempotent; put effects after interrupt or in their own node; re-read external state after long pauses; replay re-triggers LLM/API calls after the checkpoint. https://docs.langchain.com/oss/javascript/langgraph/interrupts
- PostgresSaver recommended for production; InMemory lost on restart. (durable-execution page returned persistence text — unverified separately.)

## Open SWE / Robin (MIT)
- Follow-ups reuse the thread's context and sandbox; independent threads run in parallel; persistent per-thread sandboxes; unreachable sandbox is not silently replaced; durable execution via LangGraph. https://github.com/langchain-ai/open-swe , https://github.com/langchain-ai/open-swe/blob/main/docs/reference/execution.md

## OpenHands (MIT)
- Conversations + workspace persisted on a Docker volume; per-conversation containers; workspace/history survive container replacement; auto-recovery needs restart policy. https://github.com/OpenHands/OpenHands
- SDK: ConversationState with immutable append-only EventLog; auto-save & resume (debounced, incremental); local vs remote conversation. https://docs.openhands.dev/sdk/arch/conversation.md
- Resume procedure / cost continuity across resume: unverified.

## Claude Code / Codex CLI
- Claude session = saved transcript per project (JSONL, 30-day retention, format unstable); --continue/--resume/--fork-session; resume restores history/model/permission mode but not background tasks, MCP/plugins/settings flags; two concurrent resumes of one session can lose messages; budget cap not restored across resume. https://code.claude.com/docs/en/sessions.md , https://code.claude.com/docs/en/cli-reference.md
- Codex CLI Apache-2.0; resume details unverified (docs moved off-repo). https://github.com/openai/codex
- Limit: conversational resume restores a transcript into one process; it does not restart in-flight work, has no fencing, no effect ledger → not a durable workflow recovery mechanism.

## GitHub Actions
- GITHUB_RUN_ID stable across re-runs; GITHUB_RUN_ATTEMPT increments per re-run. https://docs.github.com/en/actions/reference/workflows-and-actions/variables
- Re-run failed jobs: dependents re-run; untouched jobs keep previous outputs; same SHA/ref; original actor privileges; ≤30 days, ≤50 re-runs. https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/re-running-workflows-and-jobs
