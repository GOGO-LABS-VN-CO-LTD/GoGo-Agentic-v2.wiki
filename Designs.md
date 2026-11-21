# Designs

Đường dẫn là trong workspace `/Users/maxnguyen/MyWorks/GoGo/`.

## Cognee trên Mac mini (R03) — `dev/handoffs/agentic-v2/fable-cognee-mini-design.md`

Trạng thái: **final, rev 2** (Fable, 2026-11-20). Owner duyệt kế hoạch test về cơ bản; Gate 0 đã ký.

| Quyết định chính | Nội dung |
| --- | --- |
| Phạm vi | Mac mini là môi trường **test only** (§R2); không production |
| Cài đặt | Image pin theo digest, model cache volume `gogo-brain_models` seed một lần, egress local-only |
| Tài nguyên | Cognee ≤ 2 CPU / 3 GiB / 10 GiB; CI reservation/window (§5) |
| Gate 0 | Đo trước khi gọi cap là an toàn (§5.5) |
| Ma trận BR (§8.2) | BR-01..BR-10 từ `fable-g3p-design.md`; BR-11/12 DoD Owner (xoá/restore, thu hồi memory); BR-13..26 do review thêm; BR-27..33 thêm khi ADR 0004 (reauth, reviewer sau coder, call integrity, UUID binding, scoped search fail closed, ranking non-interference). Row cần real-path: forged-call, mixed-hits |

## G4 V2-014 access control — `dev/handoffs/agentic-v2/fable-g4-v2-014-design.md`

Trạng thái: **final, revision 3** (sau Astra vòng 1 + xác nhận; không có vòng 3). Owner chấp nhận OQ-1..OQ-5.

| Hạng mục | Quyết định (rev 3) |
| --- | --- |
| Bản chất | 014 là delta lên RBAC hiện có, không phải RBAC mới; `decide()` deny-by-default |
| Ba lớp authority | `owner_signature`; `scope_owner_signature` (rev 3: role owner đúng scope, không cần Goal); `consumes_owner_approval` (approve hiện hành cho đúng digest/revision/epoch) |
| Receipt | Hàm tách riêng cho deny (principal cũ vẫn ghi được "bị từ chối", không ghi được gì khác) |
| Migration | `0026_policy.sql` (+ `0027` recovery release); `PolicyAdmin.revoke` gọi `Recovery.apply` trực tiếp với `commandId` ổn định, ba nhánh new/pending/applied |
| Contract | S1b delta D-1..D-19 (D-1, D-9, D-12, D-14 đổi; D-16..D-19 mới) |
| Chứng minh | I-DLG-3 hai connection thật trên PostgreSQL thật, `pg_blocking_pids`, mutant bỏ `deployment` khỏi trigger |
| Mở | Self-asserted session settings; admission guard vs head transitions; `v2_provision` runtime; `admission_open` (xem [[Risks-and-Open-Items]]) |

## R03 rebase review — `dev/handoffs/agentic-v2/fable-r03-rebase-review.md`

Trạng thái: **final** (Fable, read-only, 2026-11-21), verdict **changes-required**. Basis develop `c67d025`; #64 head `20aa48e`, #69 head `86b47c0`.

| Điểm | Kết luận |
| --- | --- |
| Q1 production có dựng OpenRouter turn? | Trước và sau rebase đều không có composition root; không có gì ngừng chạy |
| Q2 bảo đảm của #55 còn giữ? | Có, byte-for-byte (`tools/openrouter-turn.ts` so với `src/reasoning/api-turn.ts` cũ) |
| F-41 (P2) | Guard giờ cấm module `src` import bản cài đặt duy nhất, trong khi repo chưa có composition root để chỉ ra nơi import |
| Test | `npm run check:brain` exit 0; coder báo #64 304 pass/3 skip, #69 305 pass/3 skip (Python 3.11); một test Gate 0 trượt ở Python khác phiên bản |

## Các thiết kế khác (chỉ liệt kê)

| File | Nội dung |
| --- | --- |
| `fable-g3p-design.md` | G3P R01–R03: R02 real-node (CLI + OpenRouter), R03 Cognee test |
| `a3-implementation-rev2.md` | A3 rev2, Owner chốt 12 mục §7 |
| `plan-v2.md` + `plan-v2-addendum-A1/A2/A3.md` | Plan CORE ONLY; A1 branch/baseline, A2 repo riêng, A3 Brain provider |

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: `fable-cognee-mini-design.md`, `fable-g4-v2-014-design.md`, `fable-r03-rebase-review.md` (trong `dev/handoffs/agentic-v2/`)
