# Session handoff — GoGo-Agentic V2 · 2026-11-23 (~11:30 ICT)

Phiên DEV (Claude, điều phối) đóng gói để Owner mở phiên mới. Wire format English, báo Owner tiếng Việt caveman. Đọc file này + `owner-directive-real-integration-20261123.md` + `directive-gap-20261123/{gap-matrix,critical-path}.md` trước khi làm.

## 1. Luật đang có hiệu lực (V2)
- **Owner directive 2026-11-23 "Enforce Real Integration…"** (`owner-directive-real-integration-20261123.md`): Cognee bắt buộc, A3 = 33/33 PASS thật; mock/synthetic không tính qualification; P0/P1 cần FAIL-before/PASS-after/regression; status chỉ NOT_STARTED/IMPLEMENTING/INTEGRATED/QUALIFYING/BLOCKED/ACCEPTED; DONE = DoD + bằng chứng thật + Owner acceptance.
- **Không merge PR nếu Owner chưa duyệt** (thay "đủ cổng thì merge"). Trình Owner: review clean/SA final + host check + CI xanh + body cập nhật → Owner duyệt → squash `--match-head-commit <full sha>`.
- **Phân vai:** Sol code; Astra SA/review/QA + SA sửa phần còn lại sau vòng xác nhận. Luật review: 1 tìm → coder sửa → 1 xác nhận → SA sửa (final). Fable/Opus không dùng cho V2 (lần subagent cuối 22/11 23:34 ICT).
- 9 luật cũ đã xoá khỏi `dev/policy/decisions-log.md` (backup `scratchpad/decisions-log.bak-20261123`): merge tự động, chia Opus/Fable, ngưỡng quota 85%/80%, C1/OD-5 hẹp, R3.9 O-1/O-3, mệnh đề OD-5 trong dòng O-7. Giữ R3.9 O-2.
- Giữ nguyên: không Co-Authored-By, `Refs #n`, commit chỉ sau `npm run check` xanh trên host, push refspec tường minh, migration cần CODEOWNER sha256, policy-path (`.github`, `tools/**`, `test/**`, `package*`) cần Owner, không credential/branch protection/deploy/runner/SSM, container trên Mac cần hỏi (D-11/D-12), candidate CI không chạy trên mini.

## 2. Merge trong phiên (develop HEAD = `9ffb67b`)
| PR | Nội dung | Merge | Trạng thái directive |
|---|---|---|---|
| #111 | C1 closed Brain ports | `b5bdb09` | chỉ fail-closed safety, không tính A3 |
| #113 | G4 S6a-2 snapshot store + migration 0032 (CODEOWNER sha256 `ddbd9823…e422`) | squash, trước #110 | INTEGRATED (slice), chưa nối root |
| #110 | Guest image builder (dispatch-only) | `9ffb67b` | IMPLEMENTING → build thật lần 1 FAIL |

## 3. Đang dở — việc phiên mới làm tiếp
1. **Guest build fail lần 1** (run 45110972583 @9ffb67b): input supply chain PASS thật; provision QEMU chết ngay: `Block format 'raw' does not support the option 'serial'` (thông báo lỗi lại ghi nhầm "timeout"). Sol sửa ở worktree `dev-worktrees-v2-gbq`, nhánh `bugfix/GOGO-82-guest-build-qemu-drive` (đĩa `-drive if=none,id=` + `-device virtio-blk-pci,serial=`; tách mã timeout 124 vs QEMU startup fail; test FAIL-before). Output `sol-fix-gbq.out`. Còn: host `npm run check` → commit (`Refs #82`) → push → PR → Astra review → Owner duyệt policy (tools/**) + merge → dispatch `guest-image-build.yml` lại → nếu PASS gửi Owner gói bước B (sha256/URL qcow2 R2, SBOM, CVE theo A6, 8 slot) → PR pin `guest-image.json`.
2. **#114 G4 S6a-1** (worktree `dev-worktrees-v2-s6a1`, head `904ecb9`): Astra SA fix xong, chưa commit (`astra-sa-fix-114.out`, log `g4s6a1-mutants.log:61`). Còn: host check → commit (`Refs #15`) → rebase develop → push → CI → **Owner ký lại CODEOWNER cho head mới** (chữ ký cũ bind 904ecb9) → Owner duyệt merge. Gap matrix (đọc @904ecb9) ghi P1 "xác định tác giả plan khi kiểm critic độc lập" — xác minh SA fix đã đóng chưa trước khi trình.
3. **Gap matrix + critical path xong** (`directive-gap-20261123/`): A3 0/33 tại SHA (19 lịch sử @066f5ed); TA 0/8 receipt guest; pilot/production BLOCKED. Critical path: (1) P0/P1 + O-7 + guest pin + publisher/App key + O-3 + #82 S5/S6; (2) A3 S3–S11 + TA S7 recorder + Gate 0; (3) G4 PR-D + G5 authorized + Golden (Owner cấp test repo/bot/env).
4. **PR-D (G4 S6a-3 entry + port map)** chưa bắt đầu; design R3.9 còn dựa C1 → phải viết lại cho Cognee authenticated theo directive (Astra SA design trước, Sol code).

## 4. Chờ Owner quyết
- **OD-5/C1:** Astra đề nghị ghi "C1 chỉ phục vụ kiểm thử fail-closed trong DEV; pilot phải đi qua authenticated Cognee".
- Áp luật "không merge khi chưa có Owner duyệt" cho **các repo GoGo khác** không (git.md / execution-policy.md chưa sửa).
- Owner action: rollout O-7 (14 bước), ký bước B guest, App key + ownerIds, O-3 flip, phiên container A3 (BR-15/16/18/26, Gate 0), test repo/branch/env + Telegram bot cho Golden.
- Branch protection: Astra đọc bị 403 → Owner xác minh effective rules.

## 5. Tham chiếu
- Codex: `codex exec --skip-git-repo-check -m gpt-5.6-sol|gpt-6.2-astra -c model_reasoning_effort=high -s workspace-write --add-dir dev/handoffs/agentic-v2 -C <worktree> - < prompt > out`. Sandbox chặn `/bin/ps` (2 test runner-guard fail) + rebase → DEV chạy lại trên host. Watcher kiểm `pgrep`, không dựa "tokens used".
- Mini: `scratchpad/m.sh` (key `~/.ssh/gogo-mini-runner-admin`). Runner `gogo-brain-real` LaunchDaemon; hook runner-guard sha256 56200bbc….
- Wiki: https://github.com/GOGO-LABS-VN-CO-LTD/GoGo-Agentic-v2/wiki (Status, Directive-Gap-20261123, Owner-Decisions, Lessons-Learned).
- R0: `rehearsal-R0-af76f57/` (DEV GO; pilot/cutover NO-GO).
