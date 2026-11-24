# Task còn lại · thống kê 2026-11-24

Nguồn: 41 issue GitHub (Epic #1 + 40 task P0 #2–#41), [[Directive-Gap-20261123]] (ma trận + đường găng), merge #114–#125, [[Quality-Audit-20261124]]. Số liệu chỉ lấy từ các nguồn đó; chỗ nào là ước lượng được ghi rõ. **Release verdict: NOT PRODUCTION READY.**

## 1. Tổng quan

| Hạng mục | Số liệu | Ghi chú |
| --- | --- | --- |
| Issue V2 (Epic + 40 task P0) | **41/41 mở, 0 đóng/ACCEPTED** | task V2-0nn = issue #(nn+1) |
| Phân loại gate 40 task | core 40 · M 32 · H 16 · B 12 · S 13 | (một task có thể thuộc nhiều gate; 7 task chỉ `core`) |
| Cognee A3 (brain-real) | **0/33 đủ điều kiện** | 19 hàng PASS lịch sử @066f5ed (không tính), 14 BLOCKED |
| Trusted Admission | **0/8 receipt guest** | image sẵn sàng, chờ pin merge |
| Golden Scenario | **chưa PASS E2E** | bước 7, 8 NOT_IMPLEMENTED |
| Issue mở ngoài V2 task | #81 (12 hàng BR BLOCKED) · #82 (TA tracking) · #126 (flake) | |
| GO/NO-GO (R0, chưa đổi) | DEV cô lập GO · pilot NO-GO · cutover NO-GO | |

## 2. Đường găng: P0/P1 → A3 → Trusted Admission → G4/G5 → Golden

### 2.1 Trusted Admission / chuỗi tin cậy (#82)
Đã xong sau R0: ledger+publisher (#97), shadow E2E (#100), producer identity (#105), brain preflight S5 (#117), guest image build 7 8/8 (#110, #115, #120–#122, #125).

| Còn lại | Chờ |
| --- | --- |
| **Merge PR pin `guest-image.json`** → 8 receipt guest per-PR (nghiệm thu TA) | Owner (lệnh merge) |
| S6 runner recovery · S7 recorder proxy trước Cognee | Sol/Astra |
| App key + pin numerical `ownerIds` · O-3 flip required checks | Owner |
| O-7 rollout (X-01 agent=admin Owner, P1) | Owner |
| Issue #82: bảng S1–S7 lỗi thời (ghi `todo` dù đã merge) | DEV cập nhật |

Finding: CI-62-01 / CI-71-01 **P1 mở** · R03-SEC-01 P2 mở · X-01 P1 mở · R03-SEC-01b CLOSED.

### 2.2 Cognee A3 — 33 hàng
Đã có (dormant, chưa tạo receipt): S1 sampler, S2 side-door/JWT/BR18 (#102), S3/S4 candidate cases (#118), S5 Temporal control (#119), S10 root + durable audit (#94).

| Nhóm còn lại | Hàng | Điều kiện |
| --- | --- | --- |
| Cần Temporal thật trong lane (Part 2b #75) | BR-02, 07, 10, 20, 27, 28 | **BR-20 BLOCKED**: Owner chọn custom authorizer tại Temporal frontend; thiết kế Astra (`a3-temporal-authorizer-design`) chưa có; chưa implement |
| Hợp đồng / fixture | BR-15, 16, 18, 26 | S2→S4 control đã merge, còn chạy lane B thật |
| Gate 0 sampler / recorder | BR-24, BR-32 (P1-C, cần TA S7) | S7 recorder, S8/S9, D-12 |
| Lane C (phiên Owner cô lập) | BR-21, BR-22 | D-10 |
| 19 hàng PASS lịch sử | cần **chạy lại** trên candidate đã admit | S11 receipt |

Còn code: **S6, S7-K, S8, S9, S11**, Gate 0 sessions, capture container A3 (D-11). Không hàng nào đủ điều kiện cho tới khi S11 có receipt.

### 2.3 G4 (PR-D) / G5 / Golden
| Mảnh | Đã có | Còn lại |
| --- | --- | --- |
| G4 PR-D | D1 registry 0033 (#116), A-06 recovery 0034 (#123) | **D2** routes/credential/JWT · **D3** entry · **D4** shard `integration-cognee` · **D5** parity TA; D1 admission **vẫn đóng** (S-09: inventory, custodian, baseline 0033) |
| G5 | #18 slice 1 (#98), #19 slice 2 (#103), launcher credential delivery rootless (#124) | CLI uỷ quyền, probe 019 + macOS, nguồn tenant binding tại root G5, Docker Desktop lane chưa chứng minh |
| Golden | bước 3, 5 PASS ở biên | bước 6 EXPECTED_DENY, bước 7–8 NOT_IMPLEMENTED; thiếu production composition root |

## 3. 40 task P0 theo trạng thái (ước lượng từ ma trận)

Chưa có task nào ACCEPTED. Ma trận 2026-11-23: 1 hàng ACCEPTED, 3 INTEGRATED, 4 IMPLEMENTING, 60 BLOCKED (đếm ô trạng thái trong toàn tài liệu, **không** phải đếm theo task). Từ đó đến nay: INTEGRATED/IMPLEMENTING thêm các slice #116, #123, #124, #125 (xem §2). Kết luận hợp lệ duy nhất: **0/40 task P0 đạt ACCEPTED** (cần DoD + bằng chứng thật + Owner acceptance).

## 4. Việc Owner phải làm (đã biết)

1. Lệnh merge PR pin `guest-image.json` (hiệu ứng: executor bắt đầu boot guest KVM per PR).
2. O-7 rollout; App key + `ownerIds`; O-3 flip.
3. Quyết D1: inventory, custodian, loại key, import hay retire baseline 0033.
4. BR-20: ký phương án/topology/cap authorizer và Gate 0.
5. Phiên cô lập A3 (capture container D-11, Lane C D-10).
6. Telegram bot/chat, repo/branch/env test, CLI accounts cho Golden.
7. Nếu muốn: yêu cầu Fable đọc lại #120 (vòng tìm), #121, #122 (thiếu hồ sơ review).

## 5. Việc DEV/Sol/Astra làm tiếp (thứ tự phụ thuộc)

1. PR pin: host check → review → Owner merge → theo dõi receipt đầu tiên.
2. Astra: thiết kế authorizer BR-20 → Sol/Opus implement + probe thật.
3. A3 S6–S9 (+ TA S7 recorder) → S11 → Lane B thật trên candidate admit.
4. G4 PR-D D2–D5; G5 slice tiếp.
5. #126 (flake), cập nhật #82, wiki mỗi mốc.
