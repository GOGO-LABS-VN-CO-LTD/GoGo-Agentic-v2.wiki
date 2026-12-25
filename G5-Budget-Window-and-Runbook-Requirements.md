# G5 pilot: budget window và yêu cầu runbook (2026-12-25)

Áp dụng cho run `6d442249` trên Mac mini (release `5b5b24a`) và mọi kit Owner chạy sau này.
Nguồn code: `tools/g5-pilot.ts` (authority, dòng 241–315), `src/entry/g5-pilot-planning.ts` (đọc window), kit `dev/handoffs/agentic-v2/g5-host/`.

## 1. Yêu cầu bắt buộc của Owner cho mọi script

| Yêu cầu | Chi tiết |
| --- | --- |
| Nhập mật khẩu một lần | Mỗi mật khẩu chỉ hỏi **một lần ở đầu lượt**. Sau đó script tự chạy hết chuỗi, không hỏi lại giữa chừng. Mật khẩu chỉ nằm trong bộ nhớ, truyền qua fd/pipe; không qua argv, env, file hay log. |
| Xác nhận một lần | Các chữ xác nhận từng bước (ARCHIVE, SIGN, REISSUE, IDENTITY, WINDOW, CHECKPOINT, …) được thay bằng **một** lần xác nhận toàn bộ kế hoạch ở đầu lượt (`RUN-ALL <8 ký tự planDigest>`). Kế hoạch bị ràng buộc bằng SHA-256; dữ liệu lệch giữa lượt thì dừng. |
| Dừng an toàn, chạy lại được | Bước nào lỗi thì dừng trước bước sau, in rõ điều kiện sai. Chạy lại cùng lệnh sẽ bỏ qua các bước đã có marker PASS (marker chỉ ghi sau validator cuối). |
| Không nới guard | Không bỏ kiểm tra, không tăng timeout để cho qua. Mọi thay đổi kit qua review của Astra (SA). |
| Agent không nhập mật khẩu | Agent không gõ mật khẩu, sudo, 2FA hay chữ duyệt thay Owner. Owner chạy lệnh trong Terminal của mình. |

Entrypoint hiện tại: `g5-rb8-rb9-run-all.sh <manifest> <nonce hết hạn>` (archive → reissue → renew → window → checkpoint).

## 2. Đơn vị

- **micros** = micro-USD = 1/1.000.000 USD.
- `5 000 000` micros = **5 USD**: trần kit đặt cho một window. Đây không phải trần của product. Owner đã duyệt trần $5 cho cả cửa sổ từ R02 (2026-11-21).
- `425 984` micros ≈ **0,43 USD**: mặc định khi tạo window đầu ngày 18/12 (`g5-run-pilot-prep.sh:99`).

## 3. Sáu số cấu hình window

| Ô | Ý nghĩa | Nguồn giá trị | Giá trị đã biết | Ràng buộc |
| --- | --- | --- | --- | --- |
| minutes | Độ dài window mới; bắt đầu từ max(bây giờ, lúc window trước kết thúc) | Owner chọn | đề xuất 1440 (24 h, khớp renew 86400 s) | kit: 180–1440 |
| maxCalls | Số lượt gọi model tối đa trong window | `v2.reasoning_windows.max_calls` của window trước | đọc thật 2026-12-26: 5, RUN đã dùng 5 | ≤ window trước nếu không có proof tăng do Owner ký; lớn hơn số call RUN đã dùng |
| openRouterCapMicros | Trần chi phí OpenRouter của window | `v2.reasoning_windows.openrouter_cap_micros` của window trước | đọc thật: 425 984, RUN đã tiêu 39 944 | ≤ window trước; ≥ số đã tiêu của RUN; kit ≤ 5 000 000 |
| accountMaxCalls | Trần số call gộp mọi RUN của account `pilot` | `v2.budget_accounts` (account_id `pilot`) | đọc thật: chưa có dòng; account đã dùng 48 call / 790 590 micros. Owner chốt 2026-12-26: **200** | Dòng đã có: phải bằng đúng, sai là `planning_account_conflict`. Chưa có: số nhập lần đầu thành trần cố định. Phải ≥ maxCalls |
| accountCapMicros | Trần chi phí gộp của account `pilot` | như trên | Owner chốt 2026-12-26: **5 000 000** ($5) | như trên; ≥ openRouterCapMicros |
| costCenterId | Mã cost center gắn vào binding | grant ngày 18/12 (`usageBinding.costCenterId`) | `g5-pilot` | khớp `G5_PILOT_COST_CENTER` của RUN và binding window trước |

## 4. Khi vượt trần

| Mục | Vượt khi nhập | Chạm trần khi chạy |
| --- | --- | --- |
| minutes | Kit chặn trên 1440 trước khi gọi product | Hết window thì RUN không được gọi model. Phải tạo window kế tiếp (rb9). Không có gì tự gia hạn. |
| maxCalls | Product từ chối nếu lớn hơn window trước mà không có proof `increase`, hoặc ≤ số call đã dùng (`planning_window_cap`) | Lần gọi kế tiếp bị từ chối **trước** khi tới provider, nên không tốn tiền. Goal dừng chờ window/cap mới. |
| openRouterCapMicros | giống maxCalls | bị từ chối trước khi gọi provider |
| accountMaxCalls / accountCapMicros | `planning_account_conflict` nếu khác dòng đã có | chạm trần thì mọi RUN của account bị từ chối gọi model |
| costCenterId | kit hoặc product chặn | không áp dụng |

Tăng trần cần proof do Owner ký. Agent không tự tăng được.

## 5. So sánh với hệ thống khác (kiến thức chung, chưa tra lại)

| Hệ thống | Cách làm |
| --- | --- |
| OpenAI, Anthropic API | Trần chi tiêu theo tháng cho org/workspace; ngưỡng mềm gửi email cảnh báo, ngưỡng cứng từ chối request |
| AWS Budgets, GCP Billing | Mặc định chỉ cảnh báo ở 50/80/100%, muốn chặn phải gắn "action" |
| GitHub Actions | Spending limit, mặc định 0 USD: hết quota là job dừng |
| Agent framework (LangSmith, …) | Giới hạn số bước/token mỗi lần chạy rồi dừng |

GoGo đang dùng trần cứng, chặn trước khi gọi. Hiện **chưa có ngưỡng mềm cảnh báo** (ví dụ ở 80%): chạm trần thì Goal dừng và Owner chỉ thấy khi Goal kẹt. Cảnh báo sớm là tính năng mới, cần issue riêng.

## 6. Trạng thái (2026-12-26)

- **Đọc budget trước khi nhập: xong.** Quyền đọc đã cấp trên mini (schema `g5_recovery`, wrapper `pilot_budget_usage`), kit in giá trị thật trước khi Owner nhập. Lượt sau không hỏi mật khẩu `g5_bootstrap`.
- **Kết quả đọc thật** (window `w-ff4a29b-20261218T133440Z-6d442249`, hết hạn 2026-12-18T14:35Z): maxCalls 5 / dùng 5; cap 425 984 / tiêu 39 944; binding null; account `pilot` chưa có dòng.
- **Owner chốt:** trần account 200 call / $5 (ghi một lần, cố định). Tăng trần window bằng proof `IncreaseBudgetLimit` do kit ký với owner.key (phương án B); Owner nhập addCalls/addMicros mỗi lượt, kit không điền sẵn.
- **Kit round 5** (đang review SA): signer `g5-increase-sign.mts`, mở chặn có điều kiện ở successor/common/resume, bước `kit-sync` cập nhật file trên mini, tự dựng ssh-agent khi chạy qua SSH.
- Cảnh báo sớm (ngưỡng mềm) vẫn chưa có; cần issue riêng.
