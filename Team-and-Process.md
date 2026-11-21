# Team-and-Process

Nguồn luật: `.claude/rules/execution-policy.md` §2, `git.md`, decisions-log 2026-11-21 ("Opus code ngang Sol, Fable review ngang Astra").

## Vai trò

| Vai | Model | Việc |
| --- | --- | --- |
| DEV | Opus (Claude) | code, test, CI, evidence, tái hiện, merge + rollout DEV |
| Code song song | Sol (Codex `gpt-5.6-sol`) | code/fix theo brief; review diff có phạm vi hẹp (read-only, không chạy test) |
| SA | Fable (Claude) | kiến trúc, ADR, thiết kế, review kế hoạch/thiết kế; không viết production code |
| SA review | Astra 6 (Codex `gpt-6-astra`) | review thiết kế/rủi ro cao, hợp đồng dùng chung, dữ liệu, bảo mật, nhiều repo; viết kịch bản test (bước 1) |
| Docs | Sonnet (Claude) · Luna (Codex) | viết tài liệu tiếng Việt theo quyết định của SA |

Từ 2026-11-21 cho V2: Opus và Sol cùng code, Fable và Astra cùng review/thiết kế, xen kẽ để chạy song song; reviewer khác người viết. Không spawn subagent khi chưa có phê duyệt (trừ role trial đã duyệt).

## Chuỗi test 5 bước

Astra viết kịch bản → Fable review → Opus viết script có revision + dữ liệu → Fable (subagent mới) kiểm script với kịch bản → Sonnet chạy đúng từng chữ. Kết quả ngoài script = `BLOCKED (deviation)`.

## Chính sách review

| Quy tắc | Nội dung |
| --- | --- |
| Vòng | Một vòng tìm + một vòng xác nhận; còn lỗi thì SA (Fable) sửa, **không vòng ba** |
| Verdict | `clean` / `changes-required` / `incomplete`; `incomplete` chặn merge như `changes-required` |
| Finding | ID ổn định `F-nn`, P0–P3, `file:line`, `detected @<sha>`, kịch bản lỗi; disposition fixed/not-reproduced/won't-fix/superseded |
| Sửa lần hai vẫn lỗi | Dừng vá, đưa lên SA |
| Hết quota | Checkpoint và chờ; thử lại không tính vòng |
| Contract/migration/auth | Cần CODEOWNER + Astra review |

## Commit và PR

| Quy tắc | Nội dung |
| --- | --- |
| Liên kết issue | PR body ghi `Refs #n`, không `Closes` cho tới khi nghiệm thu trên bản build có fix; đóng issue bằng tay kèm bằng chứng |
| Commit | Conventional Commits, subject ≤ 50 ký tự; **không** dòng `Co-Authored-By` (git.md 2026-11-07) |
| Nhánh | `feature/GOGO-<issue#>-<tên>`; V2 dùng số issue mới (ví dụ `feature/GOGO-14-v2-agent-access`); một task = một nhánh = một PR; task phụ thuộc thì stack |
| Merge | `gh pr merge <n> --squash --match-head-commit <full-head-OID>`; chỉ khi review `clean` ở đúng head, CI xanh trên đúng cái sẽ merge; base đổi thì cập nhật và chạy lại (trừ commit base không liên quan) |
| PR body | **Cập nhật về trạng thái đã merge trước mỗi lần merge** (checkbox/nháp cũ không được để lại) |
| Ghi nhận | Base SHA, reviewed head, tested revision, CI run id, merge SHA; squash tạo SHA mới, giữ ánh xạ |
| Xoá nhánh | Sau merge; re-point PR con trước khi xoá nhánh cha |
| `develop` → `master` | Chỉ do Owner merge, sau Opus review cuối |
| Hiệu ứng ngoài DEV | Publish, production deploy, infra apply, ghi dữ liệu thật cần lệnh Owner riêng |

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: `.claude/rules/execution-policy.md`, `.claude/rules/git.md`, `dev/policy/decisions-log.md`
