# Runbooks

Tóm tắt; bản đầy đủ ở `docs/reasoning.md` (R02), `fable-cognee-mini-design.md` §5.5 (Gate 0), `deploy/cognee/README.md` (brain-real) trên repo V2.

## R02 real-node (Owner có mặt)

| Bước | Nội dung |
| --- | --- |
| Điều kiện | Cửa sổ Owner duyệt; V1 Codex/Claude dừng (permit V1 làm mới trong 30 s, rút khi vượt ngưỡng); tối đa 20 lượt gọi mỗi lượt chạy, trần OpenRouter $5 cho cả cửa sổ |
| Image | `npm run build:reasoning-images -- build` rồi `verify` với `V2_EXPECTED_AGENT_DIGEST` / `V2_EXPECTED_EGRESS_DIGEST`; đặt `V2_REAL_AGENT_IMAGE`, `V2_REAL_EGRESS_IMAGE`; `proxy` để dựng egress |
| Claude token | `claude setup-token` một lần, lưu **một dòng** vào file mode **0600** **ngoài repo**, 32–4096 byte, do operator sở hữu; `V2_REAL_CLAUDE_TOKEN_FILE` = đường dẫn tuyệt đối. Không dán token vào chat/log/PR; không ghi nội dung file vào tài liệu |
| Biến chạy | `V2_REAL_NODE=g3-verified-author`, `V2_REAL_REPO`, `V2_REAL_STATE` (**state path mới mỗi lượt**; thư mục mode 0700), `V2_REAL_V1_PERMIT`, `V2_DOCKER`, `V2_DOCKER_HOST`; `V2_REAL_OPENROUTER_KEY` lấy từ binding SSM read-only qua môi trường operator |
| Chạy | Terminal có Owner; PostgreSQL + Temporal thật; chuỗi supervisor → investigator → challenger → synthesis → 4 critique slot |
| Duyệt digest | Owner xem canonical plan và **tự nhập đúng digest** trước lệnh approve; harness xác nhận admission trong PostgreSQL |
| Dừng | Thiếu hoặc sai model echo trả phí → dừng; vượt reservation → từ chối trước HTTP |
| FAIL-before | Checkout detached `1b69606` + `r02-live-baseline-v3.patch`, `V2_REAL_NODE=g3-verified-author-before`; cũng cần cửa sổ Owner |
| Bẫy | Docker Desktop VirtioFS stale handle nếu xoá rồi tạo lại state dir (dùng path mới); Keychain của `claude auth login` không phải file mount |

## Gate 0 (Mac mini)

1. Kiểm runner trước; chỉ hỏi Owner khi cần pause/cancel đúng runner đang chạy. DEV không tự dừng runner.
2. Phase a (baseline), b (cold start), c (ingest), d (search), e (rebuild/search lặp) bằng công cụ Gate 0 (#66/#68); phase a có `--baseline-workers 0 --owner-decision-ref "decisions-log 2026-11-21 BLK-G0-A"` (chỉ {0,2}; mặc định 2). Worker xuất hiện giữa phase → BLOCKED, chạy lại cửa sổ khác.
3. Báo cáo ghi từng ô MEASURED/BLOCKED, kèm digest image; Owner ký ngưỡng. Retry loop trên mini: `~/gogo-gate0/run-retry.sh` (≤8 lần / 4 giờ, log `~/gogo-gate0/run-retry.log`).
4. Dọn scoped; không đụng project khác hoặc model cache.

## brain-real dispatch

| Điều kiện | Nội dung |
| --- | --- |
| Workflow | `.github/workflows/brain-real.yml` chạy **chỉ từ `develop`**; runner group `brain-real`, allowlist `brain-real.yml@refs/heads/develop` (Owner xác nhận; API org trả 403 cho phiên DEV) |
| Control ref | Driver, Compose, cleanup, matrix, validator lấy từ control ref; candidate suite chạy trong container bằng Node |
| Preflight | Hosted preflight chặn trước khi chiếm mini: thiếu Gate 0/biến/bundle → `BLOCKED` |
| Ngân sách | ≤30 phút runner/ngày (ICT), tính trước cả `real` và `cleanup` |
| Merge | #73 (control) vào `develop` trước; adapter #64/#69 chỉ merge sau brain-real PASS |

Biến repo GitHub (chỉ tên và ý nghĩa; không phải secret):

| Biến | Ý nghĩa |
| --- | --- |
| `BRAIN_REAL_GATE0` | `approved` = Owner cho phép chạy brain-real; xoá/đổi giá trị = tắt. Hiện `approved` (đặt 2026-11-21T03:53Z / 10:53 ICT) |
| `BRAIN_REAL_OPENAPI_SHA256` | Pin OpenAPI của Cognee (`03806e12…fdc01`) |
| `BRAIN_REAL_NODE_IMAGE` | Node image pin (`node:22.22.2-alpine@sha256:8ea2348b…`) |
| `BRAIN_REAL_SEARCH_MS` / `BRAIN_REAL_INGEST_MS` / `BRAIN_REAL_REBUILD_MS` | Ngân sách thời gian từ Gate 0 (1000 / 120000 / 120000) |
| `BRAIN_REAL_NODE_MODULES` | Đường dẫn bundle `node_modules` offline trên host mini (đã đặt; trống thì `run-real.sh` fail closed) |

Lưu ý: decisions-log dòng 9 cho bật `approved` chỉ khi #70 merge và #69 clean; biến đã được đặt lúc 10:53 ICT (STATE.md: do Owner). Xem [[Risks-and-Open-Items]].

## Bundle `node_modules` offline

Egress của brain-real là local-only; chỉ tải một lần artifact đã duyệt và kiểm digest (decisions-log 2026-11-20 mục 8). Suite container không cài từ mạng: `BRAIN_REAL_NODE_MODULES` trỏ tới thư mục bundle trên host (thư mục con theo digest, dưới `~/brain-real-deps/`). Quy trình dựng bundle chưa có nguồn đọc được trong phiên này.

---
Cập nhật lần cuối: 2026-11-21 · Nguồn: `docs/reasoning.md` (repo V2), `STATE.md`, `gate0/report-20261121T022238Z.md`, `review-pr73.out`, `dev/policy/decisions-log.md`

## Guest image pin: rollback (từ 2026-11-24, pin `7a51eab`)

- Pin hiện tại: `tools/trusted-admission/guest-image.json` = image build 7 (`f5e69b4d…0d25`). Executor boot guest KVM cho PR có slot roster.
- Rollback: PR đặt lại `guest-image.json` = `null` → `requireGuestImage` throw trước khi fetch object ứng viên, executor bỏ bước KVM/apt; fail-closed như trước pin.
- **Bẫy (Fable P3):** PR rollback chạm `tools/**` nên chính nó cũng nhận roster và phải boot image đang pin trên develop. Nếu lý do rollback là image hỏng hoặc URL chết, admission của PR rollback sẽ fail → lối ra duy nhất là **Owner bypass** branch protection cho đúng PR đó. Ghi lý do và SHA khi bypass.
- PR đổi `package-lock.json` sau pin: test lock và `npm ci --offline` trong guest fail cho tới khi build + pin image mới (đúng thiết kế, fail-closed). Quy trình: dispatch `guest-image-build.yml` trên develop có lock mới (hoặc `extra_lock_sha`), ký B, PR pin mới.

