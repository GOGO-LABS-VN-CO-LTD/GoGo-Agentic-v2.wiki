# Architecture

ADR nằm ở `docs/adr/` trên `develop` của repo V2. Release verdict: **NOT PRODUCTION READY**.

## ADR

| ADR | Quyết định | Trạng thái |
| --- | --- | --- |
| 0001 V2 architecture | Gốc sở hữu phân biệt `organization` / `personal_domain`; chuỗi Organization → Workspace → Product → Goal → PlanVersion → Task → AgentExecution; xác thực ở CLI/API hoặc Telegram có binding; authority mang theo scope/epoch/plan hash, không lấy từ text hay model; Temporal giữ lifecycle, LangGraph chạy lý luận có giới hạn, PostgreSQL forced RLS | Accepted (Owner ký 4 vai 2026-11-19); một phần bị ADR 0004 thay (retrieval) |
| 0002 Workspace và CI | Root là workspace NodeNext TS; Node `22.22.2`, npm `10.9.7`; `npm run check` / `test:it` / `test:temporal:it`; job `scope` bỏ qua check mà PR không thể ảnh hưởng; aggregate `integration` | Accepted |
| 0003 Repo V2 riêng | `GoGo-Agentic-v2`; V1 là pinned reference `0072f72`; lịch sử V2 bắt đầu `08828ed`; số issue = cũ − 166 | Accepted (Owner 2026-11-19) |
| 0004 Brain provider | Private read port, một provider theo binding; Cognee self-host là ứng viên đầu, chỉ `admit-synthetic` cho R03; không Brain Service/SDK độc lập; loại Hindsight; source system sở hữu bytes/revision, provider giữ index có thể rebuild | ACCEPTED WITH CONDITIONS 2026-11-21, digest `d054fc03…ad17` (commit `7b19e73`) |

## Brain provider

| Thành phần | Nội dung |
| --- | --- |
| Provider | Cognee `cognee/cognee:1.6.10@sha256:b000b272e7216d55e8e961b1badf8961d9f978d5d84b20e69a7757bac21d6906`, self-host trên Mac mini, **chỉ test** (R03) |
| `BrainReadPort` | Cổng đọc private trong repo (PR #64); không phải SDK phát hành; response phải qua Zod, thiếu provenance thì `UNVERIFIED`; capability thiếu trả `UNSUPPORTED`, không bịa |
| `AuthorizedBrainCall` | Call được ký/ràng buộc ở gateway, không giả mạo/spread/JSON-reconstruct được (BR-29); mỗi invocation resolve lại principal (BR-27); mỗi search dùng credential và đúng một dataset ID (BR-31) |
| Đường đọc | Trusted Activity chọn principal+scope → admission + namespace mapping → `AuthorizedBrainCall` → search trong ACL partition → đối chiếu locator với registered sources → protected reader kiểm grant/revision/span/bytes → verified evidence; locator lạ = `unverified`, zero fetch |
| Ranh giới | Brain là context không tin cậy, không phê duyệt, không là workflow state; không gọi provider trong Workflow code; không fallback chéo tenant/provider |
| Test | Ma trận BR-01..BR-33 (`fable-cognee-mini-design.md` §8.2), brain-real trên Mac mini, dữ liệu tổng hợp, Gate 0 giữ trần |

## Reasoning: vai trò và route (docs/reasoning.md)

| Vai | Route / model | Ghi chú |
| --- | --- | --- |
| supervisor | Codex CLI `gpt-6.2-astra` | `attested_requested`; chỉ tạo handoff/câu hỏi tư vấn |
| investigator | OpenRouter `openai/gpt-6.2-sol` | cap prompt/completion $5 / $30 mỗi M token; `provider_reported` |
| challenger | Claude CLI (`claude-fable-5-2`, Claude Code 2.1.328) | độc lập; chỉ role này xoá objection; tối đa 2 lần sửa |
| synthesis | OpenRouter `openai/gpt-6.2-astra` | cap $8 / $40 mỗi M token; cần challenge đã xoá |
| critique | 4 slot Claude mới | R02 PASS dùng 4 slot |

Route OpenRouter bỏ `temperature` (strict routing trả 404 nếu tham số không được hỗ trợ), `provider.require_parameters: true`, pin upstream OpenAI, tắt fallback. Receipt hợp lệ cần response ID và model echo bằng đúng slug. Cửa sổ: ≤20 lượt gọi, $5 OpenRouter.

## CI topology

| Job | Chạy ở | Ghi chú |
| --- | --- | --- |
| `scope` | ubuntu | classifier `tools/ci-scope.ts`; docs/.md hợp lệ có thể bỏ cả hai check; diff rỗng, >3000 path hoặc lỗi → chạy cả hai |
| `v2` | Sengi `sengi-basic-4-ubuntu-2404` (#67) | không còn dùng Mac mini |
| `integration-temporal` | Sengi | #71 tách thành `-lifecycle` (23 case tối thiểu) và `-workflow` (15) |
| `integration-postgres`, `integration-launcher` | Blacksmith `blacksmith-4vcpu-ubuntu-2604` | |
| `integration` (aggregate) | ubuntu-latest | xanh khi matrix xanh hoặc scope skip; shard fail/cancel → fail |
| receipts | mỗi shard | tuần tự hoá lần chạy cùng candidate SHA, tái dùng verification thành công của shard |
| `brain-real` | Mac mini, runner group `brain-real` | chỉ từ `develop` (`brain-real.yml@refs/heads/develop`), preflight hosted chặn trước, cần Gate 0 + budget 30 phút/ngày |

Push lên `develop`, `master`, `feature/GOGO-*-v2-*` hoặc dispatch tay chạy đủ.

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: ADR 0001–0004 trên `develop` (`gh api …/docs/adr`), `docs/reasoning.md` (repo V2), `STATE.md`, PR body #71
