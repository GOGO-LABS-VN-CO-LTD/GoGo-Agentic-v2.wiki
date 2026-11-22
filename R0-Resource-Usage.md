# R0 B · Tài nguyên CI và guest image

**Run 45046434922 mất 2 phút 55 giây** từ khi job đầu bắt đầu đến khi job cuối kết thúc. Bảy suite dùng tổng cộng **10 phút 11 giây trên Blacksmith**. Hai job điều phối dùng **16 giây trên GitHub-hosted**. Tổng thời gian chiếm runner quan sát được là **10 phút 27 giây**. Các job chạy song song. Đây là hiệu giữa timestamp bắt đầu/kết thúc, chưa gồm thời gian chờ trước job đầu hoặc quy tắc làm tròn của nhà cung cấp. Nguồn `ci/jobs.txt:1–9`.

## Thời lượng từng job

Ngày 22/11/2026, giờ UTC. Snapshot `develop@af76f57e5d529234f3240363628fb1ce8c269002`. Cả chín job báo success. Cột TAP ghi số PASS/tổng của bản tổng kết Node trong từng log, tính cả suite cha nếu Node đếm. Hai job điều phối không chạy suite.

| Job | Job ID | Runner | Bắt đầu → kết thúc | Thời lượng | TAP và receipt |
|---|---:|---|---|---:|---|
| scope | 137281965724 | GitHub-hosted, ubuntu-latest | 16:54:40 → 16:54:52 | 12 s | Phân loại scope · `ci/jobs.txt:1` |
| v2 | 137282028293 | Blacksmith, 4 vCPU | 16:54:59 → 16:57:12 | 133 s | 762/767, 5 skip · `ci/job-137282028293.log:5525–5532` |
| integration-temporal-workflow | 137282028341 | Blacksmith, 4 vCPU | 16:54:59 → 16:56:22 | 83 s | 17/17 · `ci/job-137282028341.log:360–367` |
| integration-launcher | 137282028373 | Blacksmith, 4 vCPU | 16:54:59 → 16:55:43 | 44 s | 4/4 · `ci/job-137282028373.log:353–360` |
| integration-g5-stop | 137282028401 | Blacksmith, 4 vCPU | 16:55:00 → 16:56:24 | 84 s | 13/13 · `ci/job-137282028401.log:341–348` |
| integration-temporal-brain | 137282028405 | Blacksmith, 4 vCPU | 16:54:59 → 16:55:34 | 35 s | 3/3 · `ci/job-137282028405.log:546–553` |
| integration-postgres | 137282028406 | Blacksmith, 4 vCPU | 16:54:59 → 16:56:22 | 83 s | 183/183 · `ci/job-137282028406.log:1615–1622` |
| integration-temporal-lifecycle | 137282028420 | Blacksmith, 4 vCPU | 16:55:00 → 16:57:29 | 149 s | 29/29 · `ci/job-137282028420.log:4369–4376` |
| integration | 137282755374 | GitHub-hosted, ubuntu-latest | 16:57:31 → 16:57:35 | 4 s | Tổng hợp matrix · `ci/jobs.txt:9` |

Tên runner của cả bảy suite xuất hiện ở dòng 2–3 trong từng log với label `blacksmith-4vcpu-ubuntu-2604`. Runner của hai job điều phối lấy từ workflow đúng SHA và job ID từ `jobs.txt`; bộ receipt cung cấp không có hai raw log này. Bảy suite chồng lấp từ 16:55:00 đến 16:55:34, tương ứng bảy runner được cấp cùng lúc. Label 4 vCPU mô tả cấu hình cấp phát. Hồ sơ chưa có phép đo CPU/RSS peak cho cả bảy job hoặc số tiền thực trả. Nguồn `src/.github/workflows/ci.yml:10–15,53–60,99–110,252–261`, `ci/jobs.txt:1–9`.

Shard lifecycle kết thúc cuối cùng. Riêng G5 stop có số liệu nội bộ **66.727 ms** cho suite, trong đó 20 vòng tranh slot mất **29.290 ms** và negative control mất **6.176 ms**. Thời lượng cả job là 84 s. Nguồn `ci/job-137282028401.log:339`.

## KVM và chi phí guest dự kiến

| Hạng mục | Giá trị và cách đọc |
|---|---|
| Probe đã chạy | Run lịch sử **45036886367**, 15:11–15:13 UTC trên private GitHub-hosted Ubuntu 24.04, 2 vCPU. KVM usable, stock Noble boot tới login. Preallocate 6 GiB thành công, MemAvailable thấp nhất **986 MiB**, QEMU peak RSS **747 MiB ở lượt stock boot**, dung lượng trống /var/tmp trước chạy **12.815 MiB**. Số đo này chỉ cho biết dư địa khi giữ RAM cho guest. `../fable-guest-image-design-20261122.md:62–63` |
| Kích thước build dự kiến | Thiết kế dùng đĩa sparse 24 GiB khi build, qcow2 standalone nén mục tiêu **≤2,5 GiB**, contract cap **4 GiB**. Build phải tạo SBOM/scan và self-acceptance đủ bảy slot offline. Tại SHA này pin vẫn null, chưa có thời lượng, kích thước thực, peak RAM hay chi phí build binary đã ký. `../fable-guest-image-design-20261122.md:27–29,51–59`, `src/tools/trusted-admission/guest-image.json:1` |
| Thời gian dự toán | Thiết kế ước tính **8–15 phút/slot**, ngân sách khoảng **60–100 runner-phút/full admission**. Self-acceptance mỗi lần build cũng cần đủ bảy slot. Smoke ước **8–12 phút/lượt**, thời gian dựng image, scan và upload là khoản riêng chưa đo. Cần build lại và ký bước B khi thay lockfile hoặc image pin. `../fable-guest-image-design-20261122.md:15,27,47,51–52`, `../../../policy/decisions-log.md:13` |
| Máy của Owner | Không có suite R0 trên Mac mini/MacBook. Part B chỉ đọc receipt và source, không chạy lại container, Docker, unit test hay paid CLI. Các lượt cleanup/canary mini cho R03-SEC-01b và rehearsal S0 MacBook thuộc hồ sơ lịch sử khác. `ci/jobs.txt:1–9`, `src/.github/workflows/ci.yml:11,60,108,256`, `../audit-p0p1-20261122.md:283–287`, `../../../policy/decisions-log.md:25` |

## Tóm tắt 10 dòng

1. Run 45046434922 gắn với develop af76f57 và đủ bảy job suite thành công.
2. Từ đầu scope đến hết integration là 175 giây.
3. Bảy suite chiếm 611 runner-giây trên Blacksmith.
4. Hai job điều phối chiếm 16 runner-giây trên GitHub-hosted, cộng toàn run là 627 runner-giây.
5. Temporal lifecycle dài nhất, 149 giây. Job v2 mất 133 giây và có 5 test skip.
6. PostgreSQL thật xác nhận matrix G4, và CI Temporal kiểm được crash hai phía của commit.
7. G5 Linux xác minh stop với workload fixture. Public execution vẫn EXPECTED_DENY.
8. Probe KVM lịch sử còn 986 MiB khi giữ 6 GiB. Guest image ở SHA này vẫn chưa có pin.
9. Full guest admission ước 60–100 runner-phút. Brain A3 vẫn 0/33 qualified trên af76f57.
10. Mac mini và MacBook không thực thi workload R0. R0 không tạo receipt E4 hoặc E5 mới.
