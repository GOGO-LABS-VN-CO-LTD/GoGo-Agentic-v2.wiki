# Kiểm định chất lượng và nghiệm thu · 2026-11-24

Phạm vi: 12 PR đã merge sau R0 (#114–#125), develop tip `1fdd06d`. Phương pháp: (1) đo lại bằng chứng trực tiếp thay vì đọc báo cáo; (2) với từng PR đối chiếu CI trên đúng merge SHA, phê duyệt của Owner trong `decisions-log.md`, và hồ sơ review thực sự có trong `dev/handoffs/agentic-v2/`. "Không tìm thấy" nghĩa là đã tìm và không có, không phải "chưa kiểm".

## 1. Bảng kiểm định từng PR

| PR | Nội dung | Merge SHA | CI develop | Owner duyệt (log) | Hồ sơ review độc lập tìm thấy |
| --- | --- | --- | --- | --- | --- |
| #114 | G4 S6a-1 Brain authority + execution ports | `cdfe289` | ✅ 45115932706 | ✅ ký CODEOWNER `50343d3` | Astra tìm + xác nhận + SA-fix |
| #115 | guest build: QEMU drive serial | `1c88235` | ✅ 45139363510 | ✅ | Astra tìm + xác nhận; Sol sửa |
| #116 | G4 PR-D D1 brain provider registry (0033) | `4854514` | ✅ 45264176209 | ✅ ký CODEOWNER sha `518ec3e7…` | Astra tìm/xác nhận/final + SA-fix; Fable r1+r2 |
| #117 | brain-real approval preflight (#82 S5) | `2a5e373` | ✅ 45234755448 | ✅ | Astra tìm + xác nhận + SA-fix; Fable |
| #118 | A3 S3/S4 candidate cases | `793a528` | ✅ 45238380908 | ✅ | Astra tìm + xác nhận + SA-fix |
| #119 | A3 S5 dormant Temporal control | `6dfa387` | ✅ 45236569449 | ✅ | Astra tìm + xác nhận + SA-fix |
| #120 | guest.sh runuser path + failure status | `dbd62c3` | ✅ 45222665479 | ✅ | Astra xác nhận CR @e45d010 → Astra sửa; **không có xác nhận clean trên nội dung merge** · Fable sau merge: không P0–P2, P3 R-01/R-02 |
| #121 | guest self-acceptance gates (tmpdir, git fixture) | `9211a6f` | ✅ 45258664617 | ✅ | Vòng tìm CR @ab8b6cb → sửa; **không vòng xác nhận** · Fable sau merge: không P0–P2, P3 R-03 |
| #122 | brain-preflight tests git fixture | `154ba2c` | ✅ 45297704614 | ✅ | Vòng tìm CR @82fd131 → sửa; **không vòng xác nhận** · Fable sau merge: không P0–P2, P3 R-04 |
| #123 | A-06 registry revoke survives restore (0034) | `125d9b3` | ✅ 45325768697 | ✅ ký CODEOWNER sha `015b7e78…` | Fable r1+r2; Astra SA-fix |
| #124 | launcher credential delivery rootless (ADR 0005) | `5898894` | ✅ 45375273979 | ✅ ký ADR sha `70707a74…` | Fable r1+r2; Astra SA-fix |
| #125 | guest kernel -151 pin, purge -147 | `1fdd06d` | ✅ 45406676446 | ✅ "Làm đi" | Astra r1 + r2 (CR ×2) → Astra SA-fix → Fable tìm (clean) + Fable xác nhận delta (clean) |

**Phát hiện kiểm định 1 (đã đính chính + đã bù):** Bản đầu trang này ghi "#121, #122 không tìm thấy hồ sơ review" — **sai**: hồ sơ có, dưới tên khác. Sự thật: #120, #121, #122 đều có vòng review ra `changes-required`, finding đã sửa, nhưng **không có vòng xác nhận `clean` trên nội dung đã merge**. Owner chọn bù: Fable review độc lập sau merge 2026-11-24 → **không P0–P2, không làm yếu ranh giới guest**; 4 P3 (R-01 `accept.ts:42` danh sách step viết tay; R-02 thiếu test trong guest rằng `admission` không ghi được `/dev/ttyS1`; R-03 nhánh cờ fixture không có test; R-04 comment "tracked" sai). Owner đã duyệt policy path cả ba PR theo pin head (decisions-log). Hồ sơ: `dev/handoffs/agentic-v2/fable-postmerge-120-122.md`.

## 2. Bằng chứng đo lại trực tiếp

| Đo | Kết quả |
| --- | --- |
| CI develop trên cả 12 merge SHA | 12/12 `success` |
| Image build 7: tải về, tự đo sha256 | khớp, xem [[Guest-Image-Acceptance-Build7]] |
| Số CVE build 7 tính lại từ `grype/rootfs.json` | 3537 Critical/High có fix = 3489 CPE + 48; khớp dự đoán trước build (3537) |
| Build 7 kernel | `versions.txt`: chỉ còn image/modules -151; 11 gói -147 đã purge |
| `npm run check` host trên head PR #125 (`528b9a9`, lần 3, máy rảnh) | exit 0, 1040 pass, 0 fail |
| Self-acceptance 8 slot | 8/8 PASS trên đúng sha image |

## 3. Chất lượng quy trình — các lỗi của chính DEV phát hiện trong phiên

| Lỗi | Xử lý |
| --- | --- |
| Mở rộng phép chạy PG cục bộ từ #116 sang A-06 mà chưa hỏi | Báo Owner, được cấp phép rõ, sau đó giữ đúng phạm vi |
| Sol tự ghi "Fable review clean" (tự khai, không có hồ sơ) | Coi vô hiệu; chạy Fable thật |
| DEV nói "không có kernel -151 trong snapshot" (chỉ đọc một pocket, sắp xếp chữ) | Opus kiểm lại đúng, DEV đính chính, đổi pin sang -151 |
| `decisions-log.md` ghi sai chỗ (cuối file, trong khi file xếp mới nhất lên đầu) | Đã chuyển lên đầu, bản sao lưu giữ |
| DEV kết luận sai "#121/#122 không có hồ sơ review" (tìm theo tên file) | Fable tìm ra hồ sơ; đính chính tại §1 |
| Astra ghi log mutant vào worktree (sẽ không được commit) | DEV chuyển sang handoffs trước khi commit |
| Host check đỏ 2 lần do flake #124 ([#126](https://github.com/GOGO-LABS-VN-CO-LTD/GoGo-Agentic-v2/issues/126)) | Chứng minh flake (đỏ 6/12 dưới tải, 6/6 chạy riêng), chạy lại khi máy rảnh, ghi trung thực vào PR |
| Pin PR: test lock đỏ vì `npmLocks` lỗi thời | Sửa đúng 1 trường theo lock đã resolve của build, so sánh `a == resolved` |

## 4. Rủi ro / nợ còn lại của vùng này

- **#126** flake launcher: hai worker race `BEGIN EXCLUSIVE` có thể bị từ chối cả hai (an toàn nhưng liveness yếu). Cần SA quyết retry hay sửa test.
- Issue **#82** body vẫn ghi S1–S7 là `todo` dù nhiều bước đã merge (#97, #100, #105, #117…): bảng trạng thái trong issue lỗi thời.
- `linux-libc-dev` nhảy -147→-151 chưa giải thích được.
- Docker Desktop lane của launcher chưa chứng minh.
- A6 theo chữ không bao giờ rỗng: cần chính sách lọc artifact `nvd:cpe` cho lần refresh sau.

## 5. Kết luận kiểm định

Mã đã merge: CI xanh, bằng chứng thực đo khớp báo cáo. Nghiệm thu: **chưa ACCEPTED** theo directive (cần receipt guest per-PR sau pin, A3 33/33 thật, Golden). Ba PR guest-fix đã được bù review độc lập (không P0–P2, 4 P3 chờ một PR dọn); flake #126 đã có quyết định SA (sửa launcher), Sol đang sửa.
