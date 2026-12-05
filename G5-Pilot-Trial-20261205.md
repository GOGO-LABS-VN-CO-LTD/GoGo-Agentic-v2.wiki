# Báo cáo chạy thử G5 pilot trên Mac mini — 2026-12-05

Mục tiêu: chuẩn bị và chạy Golden Scenario #246 lượt 1 (một task, đường CLI) trên Mac mini `192.168.1.168`.
Kết quả: **chưa chạy được task.** Host đi được tới **canary rehearsal của pilot prep** (bước trước credential).
Dừng ở canary live vì release thiếu chế độ canary (#364). Audit tĩnh phần còn lại tìm thêm 2 blocker code (#365, #366) và 5 việc kit (đã làm).

Vai trò: Owner chạy script trên MacBook và nhập consent/secret; Opus điều phối và sửa kit; Astra/Sol sửa code và kit (fast tier cho việc chặn #246).

## 1. Dòng thời gian (UTC)

| Giờ | Bước | Kết quả | Ghi chú |
|---|---|---|---|
| sáng | Reset pilot DB + custody | PASS | backup `/Users/gogo-runtime/g5-reset-backup.qbgATtTw` |
| ~09:05–09:15 | `g5-run-commission.sh` (release a6659c1) | **PASS** | doctor 0062, policy v2 `49c179eb…`, receiptCount 0, bootstrap rotate; config `early.eQGo9PVP` |
| 09:22 | prep #1 | BLOCKED | `EROFS` khi gate check đi tới `/` (sealed system volume) → **#347 / PR #348** |
| 11:03 | merge #348 → `b7b0432` | Merged | TA Admitted sau Owner approve (lần đầu thiếu `ttl_hours`) |
| 11:05–11:13 | `g5-run-upgrade.sh` a6659c1 → b7b0432 | **PASS** | thêm Node 22.22.2 cho admin (tarball ghim SHA); doctor 0062; pin không đổi; không reset |
| 11:14 | prep #2 | BLOCKED | namespace Temporal `g5-pilot` mất sau reset → đăng ký lại (retention 30 ngày) |
| 11:17 | prep #3 | BLOCKED | `/Users/gogo-exec` thuộc UID 502 (exec có thể rename custody dir) → `g5-exec-home-root.sh` (root:staff 0711, `~/.config` về 502) |
| 11:24 | prep #4 | BLOCKED | thiếu image `v2-006` → `g5-build-images.sh` (buildx + Node dùng chung, build 4 image) |
| 11:32 | prep #5 | BLOCKED | `Socket custody`: profile `g5rt` mode 755 → chmod 700 |
| 11:36 | `g5-g5rt-nomount.sh` | **PASS** | bỏ share virtiofs `~/g5/pgdata` không dùng (PG ở Docker volume); colima nuốt stdin heredoc → phần sau chạy lại; PG + Temporal + namespace OK |
| 11:39 | prep #6 | BLOCKED | canary argv: `docker top -eo args` thiếu cột PID → sửa `-eo pid,args` |
| 11:41 | prep #7 | **PASS tới rehearsal** | critic profile PASS, sidecar claude chạy, canary rehearsal 9/9 DENIED + cleanup |
| 11:45 | prep #7 (tiếp) | BLOCKED | chờ "lượt launcher canary thật" 180s — kit/release không có entrypoint → **#364** |

## 2. Bước prep đã PASS trên host

namespace · checkout release · directories (custody) · facts (boot/daemon g5) · pins · binding · images (4 ID dưới) · thẻ deployment `PILOT` · critic profile (daemon `9b773051…`) · canary rehearsal 9/9.

Image đã build (Owner đối chiếu ở thẻ PILOT):

| Vai | Daemon | ID |
|---|---|---|
| critic `gogo-v2-agent:v2-006` | g5rt | `sha256:675a67a2…b921` |
| egress (runtime) | g5rt | `sha256:1f7952ff…0eb0` |
| workload `gogo-v2-g5-agent:v2-006` | g5 | `sha256:6e1f581c…1a66` |
| egress (exec) | g5 | `sha256:1d87e800…c10c` |

## 3. Lỗi tìm thấy và cách xử lý

| # | Lỗi | Loại | Xử lý | Trạng thái |
|---|---|---|---|---|
| 1 | Gate check ném `EROFS` trên `/` macOS | Code | #347 → PR #348 (`b7b0432`) | Merged; xác nhận trên host (gate PASS) |
| 2 | Namespace `g5-pilot` không được commission đăng ký lại sau reset | Kit/quy trình | `g5-namespace.sh` | Xong |
| 3 | Home exec thuộc UID 502 | Host custody | `g5-exec-home-root.sh` | Xong (nhưng mâu thuẫn code → #366) |
| 4 | Admin không có Node 22.22.2 | Host | bước 3a trong `g5-run-upgrade.sh` | Xong |
| 5 | Chưa có image pilot, Colima thiếu buildx | Host | `g5-build-images.sh` | Xong |
| 6 | Profile `g5rt` 755 | Host | chmod 700 | Xong |
| 7 | VM `g5rt` còn share virtiofs | Host | `g5-g5rt-nomount.sh` (#363 mở nhầm rồi đóng: code đúng) | Xong |
| 8 | `docker top -eo args` | Kit | `-eo pid,args` | Xong |
| 9 | Không có cách chạy canary live không gọi provider | Code | **#364** canary mode | Đang code |
| 10 | Production thiếu `executionReady` (admit → claim) | Code (audit) | **#365** | Đang code |
| 11 | `privatePath` đòi home UID 502, prep đòi root | Code (audit) | **#366** | Đang chạy lại; chờ Owner chốt cách lấy bằng chứng |
| 12 | Kit thiếu runner 60–90, evidence issuer, denial custody, Codex/egress, orchestrator | Kit (audit) | `g5-run-pilot.sh` + helper | Xong (chưa chạy host) |

## 4. Trạng thái host lúc dừng

Release `b7b0432` (doctor 0062 PASS) · gate `closed` · lock prep đã gỡ · `~/.g5-model` rỗng (chưa có credential thật) · chưa tạo window/grant · g5rt chạy `pg`, `g5-temporal`, sidecar `gogo-v2-egress-claude` · đĩa **93% (14 GB trống)**.

## 5. Còn lại để chạy 1 task

- Code: merge #364, #365, #366 → một release → nâng mini một lần (`g5-run-upgrade.sh`, đổi SHA).
- Owner: approve TA ba PR; tạo login `g5_issuer_reader` (cần mật khẩu bootstrap mới); `codex login` cho `gogo-exec`; Claude token; `PILOT`, `planDigest`, ký approve/issuer; kiểm ruleset sandbox cho App tạo `g5/*` và PR.
- Chạy: prep tới `PASS pilot prep` → `./g5-run-pilot.sh "$RUN"` tới bước 95.
- Rủi ro: quota/billing (OpenRouter key hết hạn 2026-12-13), TTL proof/approval/attempt, ACL worktree hai UID, đĩa.
- Ước lượng (Astra): 3–4 vòng sửa/xác minh.

## 6. Bài học

- Mỗi lần chạy host lộ một chỗ kit/code chưa khớp host thật; audit tĩnh toàn bộ trước khi chạy tiết kiệm nhiều vòng hơn sửa từng lỗi.
- Script chạy qua `ssh … 'bash -s' <<EOF`: `colima`/`docker` đọc stdin, phải `</dev/null`.
- `sudo -i` làm hỏng quoting; dùng file script tạm.
- Lệnh approve TA cần `ttl_hours` dù workflow ghi tùy chọn.
- Reset DB làm mất namespace Temporal; commission không tạo lại.

## 7. Evidence

- Commission/doctor: `dev/test-evidence/agentic-v2/g5-commission-2026-12-05/`
- Upgrade doctor: host `/Users/gogo-runtime/g5/upgrade-b7b0432.kAlLNMeT`
- Audit: `dev/handoffs/agentic-v2/night/astra-pilot-preflight-audit.md`
- Kit: `dev/handoffs/agentic-v2/g5-host/` (`g5-run-commission.sh`, `g5-run-upgrade.sh`, `g5-run-pilot-prep.sh`, `g5-run-pilot.sh`, `g5-namespace.sh`, `g5-exec-home-root.sh`, `g5-build-images.sh`, `g5-g5rt-nomount.sh`)
