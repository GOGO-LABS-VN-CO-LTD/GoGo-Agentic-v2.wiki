# GoGo-Agentic V2

Wiki này là **nơi lưu trữ duy nhất** để theo dõi GoGo-Agentic V2 (decisions-log 2026-11-21): trạng thái, quyết định, rủi ro mở, thiết kế, bằng chứng, runbook. Cập nhật mỗi khi trạng thái đổi.

## V2 là gì

Viết lại production của GoGo-Agentic bằng strict TypeScript: lý luận đa agent, lập kế hoạch/replan, thực thi bền vững (Epic #1: "Production rewrite — TypeScript, multi-agent reasoning, plan/replan & durable execution").

| Mục | Giá trị |
| --- | --- |
| Repo | `GOGO-LABS-VN-CO-LTD/GoGo-Agentic-v2` (private), nhánh mặc định `develop`, `master` = init `08828ed` |
| V1 | `GOGO-LABS-VN-CO-LTD/GoGo-Agentic` `master`, không đụng |
| Plan | PlanVersion v2, sha256 `33ac171d…90fe`, Owner duyệt 2026-11-19 phạm vi **CORE ONLY** (+ addendum A1/A2/A3) |
| Issue | 40 task, 8 nhóm (G1–G8), Epic #1; task V2-0nn = issue #(nn+1) |
| Release verdict | **NOT PRODUCTION READY** (ADR 0001, 0004) |

## Giai đoạn hiện tại (2026-11-21)

G1, G2, G3 đã merge; R02 (#55) đã merge `c67d025`; Gate 0 đã ký 09:27 ICT. Đang làm: R03 (Cognee brain provider, #64/#69/#73), G4 V2-014 (access control, #15), tăng tốc CI Temporal (#71/#72). Chi tiết ở [[Status]].

## Cách dùng wiki

| Cần biết | Trang |
| --- | --- |
| Việc nào xong, đang chờ gì, Owner phải làm gì | [[Status]] |
| Owner đã quyết gì, ngày nào | [[Owner-Decisions]] |
| Blocker, rủi ro chấp nhận | [[Risks-and-Open-Items]] |
| ADR, Brain provider, route model, CI | [[Architecture]] |
| Từng tài liệu thiết kế | [[Designs]] |
| Số đo Gate 0, R02 PASS/FAIL | [[Evidence]] |
| Cách chạy R02/Gate 0/brain-real | [[Runbooks]] |
| Vai trò, review, commit/PR | [[Team-and-Process]] |

Nguồn gốc dữ liệu: thư mục workspace `dev/handoffs/agentic-v2/` và `dev/policy/decisions-log.md`. Mâu thuẫn thì decisions-log (dòng mới hơn) thắng.

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: `dev/handoffs/agentic-v2/STATE.md`, `dev/policy/decisions-log.md`
