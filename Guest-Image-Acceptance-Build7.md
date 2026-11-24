# Guest image — nghiệm thu build 7

Cập nhật 2026-11-24. Run `45406771621` trên develop `1fdd06dbd4d9ba80642039ad8f7bf25a03c14aef`. **Trạng thái: image ĐÃ BUILD + CHỨNG MINH self-acceptance 8/8; CHƯA PIN** (`guest-image.json` vẫn `null` trên develop; PR pin chờ lệnh merge của Owner). Theo directive 2026-11-23 đây là IMPLEMENTING/QUALIFYING, **chưa ACCEPTED**: nghiệm thu thật là 8 receipt guest per-PR sau khi pin.

## 1. Image

| Mục | Giá trị |
| --- | --- |
| Key / URL | `admission-guest-20261124-f5e69b4d5904.qcow2` · `https://admission.gogo.id.vn/<key>` |
| sha256 | `f5e69b4d5904348f9fd743314544859f5659b2021a3d840d645159d9df4f0d25` |
| Kích thước | 1.575.550.976 byte (virtual 25769803776 byte) |
| Built | 2026-11-24T13:53:29Z, QEMU emulator version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18), Ubuntu noble release-20261017, apt snapshot `20261120T000000Z` |
| Kernel | `6.8.0-151.151` (thay `6.8.0-147`), pin sha256 image `0100b9df…a2f8`, modules `b1784b7a…d91a` |
| Lock | `inputs.lock.json` sau PR pin = lock đã resolve của build 7 (chỉ khác `npmLocks` → `5899f698…53d8`) |

## 2. Self-acceptance 8/8 (offline, develop `1fdd06d`)

| Slot | Script | Kết quả | Thời gian |
| --- | --- | --- | --- |
| v2 | `check` | PASS | 319 s |
| integration-postgres | `test:it` | PASS | 220 s |
| integration-temporal-lifecycle | `test:temporal-lifecycle:it` | PASS | 253 s |
| integration-temporal-workflow | `test:temporal-workflow:it` | PASS | 98 s |
| integration-temporal-brain | `test:temporal-brain:it` | PASS | 39 s |
| integration-launcher | `test:launcher:it` | PASS (rootless Docker thật trong guest) | 66 s |
| integration-g5-stop | `test:g5-stop:it` | PASS | 135 s |
| integration-g5-workspace | `test:g5-workspace:it` | PASS | 39 s |

Image chỉ còn một kernel (-151) nên 8/8 suy ra guest đã boot -151 và rootless Docker chạy trên -151. `uname -r` guest **không** được đo trực tiếp (không có hook guest-only; ghi như giới hạn).

## 3. Kiểm định độc lập (không tin log CI)

| Kiểm | Kết quả |
| --- | --- |
| Tải toàn bộ từ URL công khai về máy DEV | http 200, 0 redirect, đúng 1.575.550.976 byte |
| sha256 tự đo (`shasum -a 256`) | `f5e69b4d…0d25` — **khớp** `build.json` = `publish.json` = lock |
| `acceptance.json.head` | `1fdd06d…` = develop tip lúc build |
| `build.json.inputsLockSha256` | `08d1e761…` = sha file `inputs.lock.json` lúc build (lock chưa sửa) |
| `provision.log` | sha .deb kernel `OK` ×2; `W: Removing the running kernel` (exit 0 như dự đoán) |
| `versions.txt` vs build 6 | mất đúng 11 gói kernel -147; thêm image/modules -151; dòng `kernel-installed` + `build-vm-kernel 6.8.0-147` |
| Bất ngờ | `linux-libc-dev` nhảy -147 → -151 (header userspace). Cơ chế nâng **chưa giải thích**; vô hại về loại gói |

## 4. CVE (grype DB v6.1.10, 2026-11-24T06:22:05Z)

| | Build 6 (-147) | Build 7 (-151) |
| --- | ---: | ---: |
| rootfs Critical / High | 567 / 6155 | **402 / 3246** |
| Critical+High CÓ bản vá | 6341 | **3537** |
| gói deb kernel còn match | 701 ×4 gói | **0** |

3537 = `linux-kernel` **3489** (artifact binary, `nvd:cpe`, so với version upstream; không kernel Ubuntu 6.8 nào xoá được) + **48** ngoài kernel: `golang.org/x/net` 27, `node` 12, `klauspost/compress` 2, `apt`/`apt-utils`/`libapt-pkg6.0t64` 3, `libbrotli1` 1, `needrestart` 1, `go-jose` 1, `moby/go-archive` 1. Năm gói OS (apt×3, libbrotli1, needrestart) có bản vá trong snapshot nhưng build không nâng.

**Owner chấp nhận 2026-11-24** ("Theo đề xuất đi"): phần dư 3537 kèm lý do guest offline, ngoài tầm với của code ứng viên; theo dõi ở lần refresh lock. A6 theo chữ **không bao giờ rỗng** (artifact CPE). Test image (report-only): node 9C/82H, pgvector 37/242, temporal server 1/25, admin-tools 1/32.

## 5. Nguyên nhân gốc đã sửa trên đường tới 8/8 (theo PR, đều đã merge)

| Lỗi (đo được trong guest/CI) | PR sửa |
| --- | --- |
| QEMU `serial` trên `-drive` làm build image fail | #115 |
| `guest.sh`: `runuser` ngoài PATH, status lỗi bị nuốt | #120 |
| test ghi vào cây root-owned; git "dubious ownership" (fixture G3, không đổi `control.ts`/`github.ts`) | #121, #122 |
| launcher `EACCES` trong guest rootless | #124 (ADR 0005) |
| A6: kernel -147 mang 6341 match có bản vá | #125 (kernel -151) |

Mốc: run 45297737707 @154ba2c và 45258700352 @9211a6f = **FAIL** (đối chứng trước sửa); build 6 run 45375301587 @5898894 = 8/8, image -147, A6 6341; build 7 run 45406771621 @1fdd06d = 8/8, kernel -151, A6 3537. Số lần dispatch fail ở giữa không được đánh số lại ở đây.

## 6. Chưa chứng minh

- Smoke admission **per-PR** trên image này (chỉ có sau khi pin merge và executor boot guest).
- `uname -r` trong guest cuối; Docker Desktop lane (chỉ guest rootless được chứng minh); chữ ký/attestation image (không có).
- Cơ chế `linux-libc-dev` -147 → -151.
- R2 giữ hai object (build 6 và 7); bản build 6 không dùng.

## 7. Hiệu ứng khi pin merge (cần lệnh riêng của Owner)

Executor workflow đổi từ "chặn trước guest vì pin null" sang **boot guest KVM** cho PR có slot roster: tải ~1,5 GB/slot, cài qemu trên runner, thêm thời gian CI. Đây là kích hoạt Trusted Admission (0/8 receipt hiện tại). Evidence: [[Quality-Audit-20261124]] · tồn đọng: [[Remaining-Tasks-20261124]].
