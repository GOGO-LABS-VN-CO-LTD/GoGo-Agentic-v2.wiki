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

## Giai đoạn hiện tại (2026-11-24)

develop `1fdd06d`. Guest image build 7 đạt 8/8 (kernel -151, CVE 6341 → 3537), chưa pin. Còn: A3 0/33, Trusted Admission 0/8 receipt, Golden chưa PASS; **NOT PRODUCTION READY**. Chi tiết: [[Status]] · [[Guest-Image-Acceptance-Build7]] · [[Quality-Audit-20261124]] · [[Remaining-Tasks-20261124]].

**2026-12-05 · Chạy thử G5 pilot trên Mac mini:** tới canary rehearsal của prep; chưa chạy được task. Blocker #364/#365/#366. Chi tiết: [[G5-Pilot-Trial-20261205]].

**2026-12-06 · Run Lifecycle / Durable Resume:** audit + thiết kế + báo cáo Owner — [[Run-Lifecycle-Report-20261206]].

**2026-12-22 · End-user Workflow Audit & UAT Readiness:** NO-GO dùng hằng ngày; functional 43/100, L1/L2/live UAT/zero-operator 0%, 6 P0 + 2 P1 — [[UAT-Readiness-Audit-20261222]].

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
