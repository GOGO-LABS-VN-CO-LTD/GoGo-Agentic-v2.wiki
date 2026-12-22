> **DEV xác minh 22/12/2026** trên `a76f73a`: card review được tạo (`src/planning/review-ingress.ts:231`) nhưng poller chỉ ghi `eventId` (`src/entry/telegram.ts:127`); transport không có `reply_markup` (`src/telegram/get-updates.ts`); `/help` không nối vì `telegramOnce` không truyền `help`; guard một task `src/entry/g5-pilot-planning.ts:72`, `tools/g5-pilot-dispatch.ts:794`; executor pilot chỉ nhận task `G5-proof-file` (`g5-pilot-planning.ts:150`). Audit chỉ đọc; không chạy bot, CLI, SSH hay UAT. Bundle nguồn: `dev/handoffs/agentic-v2/qualification/uat-20261222/`.

# End-user Workflow Audit & UAT Readiness — GoGo-Agentic V2

**Quyết định ngày 22/12/2026: NO-GO cho Owner dùng V2 hằng ngày từ điện thoại. NO-GO cho cả ba live UAT tại thời điểm audit.**

Có ba điểm đứt ngay trên happy path. Owner chưa thể gửi yêu cầu để tạo Goal qua Telegram. Với Goal đã provision, V2 có thể tạo review ticket nhưng poller không gửi card và nút cho Owner. Sau khi thực thi, chưa thấy bằng chứng một yêu cầu đi tới PR, CI, settlement, báo cáo đúng Topic và nghiệm thu trên điện thoại. Pilot hiện còn cần MacBook, SSH, CLI và bàn giao giữa các tài khoản custody. [`src/entry/telegram.ts:69–85,119–128`; `src/planning/review-ingress.ts:224–239`; `G5-PILOT-RUN.md:20–29`; qualification matrix P07–P12]

**Phạm vi bằng chứng.** Đã đọc trực tiếp worktree HEAD `a76f73aa40a02fb574284ed79e9e191797167e6e`, Wiki `74e7698a31ee0807f3a23e86290a6180dcdf3510`, bundle `qualification/uat-20261222`, kit, runbook và evidence đã lưu. Audit chỉ đọc file, không chạy CLI, test, build, SSH, mạng, bot hay UAT. Trạng thái PR lấy từ snapshot offline. Test trong source chứng minh có case và oracle. Kết quả đã chạy chỉ được ghi khi có evidence riêng.

**Quy ước nguồn.** `Q` = `dev/handoffs/agentic-v2/qualification/qualification-matrix.md`, baseline `8065bbf`; `B` = bundle `qualification/uat-20261222`; `K` = `dev/handoffs/agentic-v2/g5-host`; `RUN` = `K/G5-PILOT-RUN.md`; `I` = `test/integration`; `N` = `dev/handoffs/agentic-v2/night`. Trong bảng, **∅** nghĩa là **chưa thấy bằng chứng** ở đúng kênh, môi trường và phạm vi của ô đó.

## 1. End-user Journey Map — Current State

Các tham chiếu P01–P12 trỏ tới AC, fixture, real dependency và test case của từng phase tại `Q:13–24`. R0 là integration lịch sử `45046434922@af76f57`, dùng CLI/API. `2ec55760` và `6d442249` là hai pilot khác nhau. Không nối evidence của chúng thành một Run.

| Bước · phase | Entry point thực tế · actor | Input → output contract | Production implementation | Automated test | Integration evidence | Live evidence | Owner interaction | Operator interaction | Blocker · issue/PR |
|---|---|---|---|---|---|---|---|---|---|
| 1. Gửi yêu cầu · P01/P12 | Goal CLI · caller đã xác thực | Request có cấu trúc → create command | `src/entry/goal.ts:12–32`; Telegram parser `telegram-replay.ts:53–85` | `I/goal-cli.ts:requestIdentityCliCase`; `I/telegram-catalog-replay.ts` | R0 scoped ingress | #497 ghi Goal pilot; yêu cầu từ điện thoại ∅ | Cung cấp objective/scope ngoài Telegram | Chuẩn bị input, gọi CLI/kit | `/goal-new` chỉ fallback; text tự nhiên bị reject. #16/#272 |
| 2. Nhận diện Owner/Product/repo/scope · P01/P03/P12 | `telegramOnce` · poll operator và principal broker | Bot/user/chat/topic + Product cấu hình → Owner context, Goal path, reviewRef đã bind | `src/entry/telegram.ts:22–26,37–60,69–81`; `migrations/0091_pilot_telegram_binding.sql` | `I/telegram-binding.ts`; `g5PilotTelegramBindingCase` | Harness kiểm binding, sai route và conflict | Bot/chat/product/repo thật qua điện thoại ∅ | Dùng đúng identity và Topic | Provision deployment, route, grant và binding | Chưa có ingress chọn repo/scope cho yêu cầu mới. #271/#349–351 |
| 3. Tạo Goal và logical Run · P01 | CLI/prepare · Goal ingress | Request identity → Goal, workflow, logical Run, receipt | `src/entry/goal.ts:19–29`; `src/temporal/ingress.ts:GoalIngress` | `I/goal-cli.ts:requestIdentityCliCase` | R0 và harness scoped ingress | Pilot có Goal/Run; replay và request độc lập đủ AC trên release này ∅ | Xác định yêu cầu | Khởi tạo qua kit/CLI | Telegram resolve đòi Goal đã bind trước dispatch. #16/#246/#385 |
| 4. Phân tích yêu cầu · P02 | `prepare` · planner/Goal worker | Brief + context → candidate có evidence | `src/entry/g5-pilot-planning.ts:192,449–507,635`; `docs/adr/0007-goal-worker-reasoning.md:15–31` | `test/tools/g5-pilot-planning.test.ts`; `I/temporal-pilot-planner.test.ts` | Planner harness; Q P02 | Pilot có plan và critics; yêu cầu nghiệp vụ tự do ∅ | Cung cấp mục tiêu | Mở window, chuẩn bị brief | Objective pilot cố định `Write one G5 proof file`. #8/#9/#246 |
| 5. Hỏi lại khi thiếu thông tin · P02/P12 | Review domain · planner/Owner | `ownerQuestions` → option/text → quyết định gắn revision | `src/planning/owner-review.ts:32–49`; `review-ingress.ts:476–505` | `test/persistence/owner-review.test.ts` | Có contract question/answer; vòng hỏi–đáp qua poll ∅ | ∅ | Chọn đáp án hoặc trả lời | Chưa có vòng hội thoại qua kit/Telegram đã chứng minh | Poll chỉ chấp nhận callback `approve`. #12/#354/#477 |
| 6. Lập kế hoạch, chia task · P02/P11 | Pilot planner · planner | Candidate → immutable PlanVersion và task list | `src/entry/g5-pilot-planning.ts:57–73,465–507` | `g5-pilot-planning.test.ts`; `I/plan-source.ts` | Có canonical candidate; pilot guard một task | Plan pilot một task; đa task ∅ | Review plan sau khi lập | Khởi chạy prepare | Pilot so khớp đúng một executable task. #9/#339; PR #341 |
| 7. Dependency, role, agent, model, AC · P02/P11 | Plan/scheduler · planner và policy | Task graph, role/model pins, base, grant, AC → executable plan | `src/planning/owner-review.ts:53–77`; `src/scheduler/claim.ts`; `g5-pilot-planning.ts:150–157` | `I/scheduler-claim.ts:schedulerClaimCases`; planner tests | Consumer dependency có fixture completion; Q P11 | A→B và phân vai cho yêu cầu thật ∅ | Duyệt phạm vi, AC và thay đổi material | Provision policy/capacity | Chưa có producer A đến claim B trên pilot. #9/#21/#339/#358 |
| 8. Independent planning review · P02 | Critique dispatch · critic slots | Candidate digest → critique/objection/receipts → pass hoặc successor | `src/entry/g5-pilot-critique.ts:25–39,70`; `src/planning/critique-ledger.ts` | `I/temporal-pilot-critique.test.ts:critic-objection`; `I/successor-critic.ts` | R0 reject/replan dùng stub critic; Q P02 | `2ec55760` có critics pass; revision live đủ bốn slot và call counts ∅ | Quyết định nếu đổi scope/cap | Mở planning window | Chưa qualify đủ revision/replay. #10/#331/#332/#385 |
| 9. Gửi kế hoạch cho Owner · P03/P12 | `/goal-review` · OwnerReview | Ref đã bind → event, card, digest và buttons | `review-ingress.ts:224–232,274–299`; `src/entry/telegram.ts:119–128` | `I/telegram-replay.ts`; `owner-review.test.ts` | Tạo được card trong process; poll chỉ ghi event ID | Card tới điện thoại ∅ | Pilot đọc card trên MacBook | Mở review và đưa card ra terminal | Thiếu outbound review ticket. #12/#355 |
| 10. Approve/reject/hỏi/sửa plan · P02/P03/P12 | Pilot signer; Telegram review callback · Owner | Ticket + token/digest + quyết định → ordered event hoặc denial; thay đổi material cần plan mới | `review-ingress.ts:188–210,224–245`; `src/planning/owner-review.ts:39–50` | `owner-review.test.ts`; `I/telegram-replay.ts` | Poll nhận token `approve`; helper rộng hơn poll | Approval pilot `2ec55760`; quyết định trên điện thoại ∅ | Kiểm và ký đúng version | Đưa card/proof vào runtime | Thiếu nút gửi ra, text feedback và phone signature. #12/#354/#355/#356/#360; PR #477/#516 |
| 11. Run confirmation theo policy · P03 | `run-card`/signer · Owner và runtime | Approval + capacity/policy → admit hoặc `signature_required` → signed `action=run` | `src/planning/owner-review.ts:43–49`; `tools/g5-pilot-dispatch.ts`; `RUN:22–24` | `I/g5-pilot-dispatch.ts:g5PilotAdmissionCase` | Admission harness; Q P03 | `2ec55760` approve rồi `queued/route_busy`; phone confirmation ∅ | Ký thêm khi policy yêu cầu | Đọc card, submit, issue grants | `/goal-run` không chạy qua poll. #12/#246/#360 |
| 12. Scheduler phân công · P04/P11 | `await-claim` · scheduler/worker | Approved task + capacity → claim, lease epoch, worktree hoặc queue | `src/scheduler/claim.ts`; `src/temporal/scheduler-claim.ts`; `tools/g5-pilot-dispatch.ts:357,794` | `I/scheduler-claim.ts`; `g5-pilot-dispatch.test.ts` F-01 | PG claim/lease cases | #499 có claim/attempt; #497 có `route_busy` | Chỉ quyết định khi policy yêu cầu | Kit gọi claim/export | Cấp claim tự động trong một phase; vận hành liên tục và đa task còn thiếu. #21/#339/#359 |
| 13. Thực thi theo dependency · P04/P05/P11 | Execution entry · launcher/builder | Claim + session + manifest + attestation → attempt, verified stop, saved work | `src/entry/execution.ts`; `g5-pilot-dispatch.ts:794`; `RUN:25–26` | `test/execution/lifecycle.test.ts`; `I/g5-pilot-dispatch.ts:verifyOffHostAttempt` | Harness dùng fixture Docker/Colima; P11 có consumer với fixture | `6d442249`: builder thật exit 0, verified stop, `files=[]` | Duyệt authority/attestation theo policy | Export, handover, chạy execution | Chưa có positive output cùng Run; A→B chưa qua guard. #499/#339/#358 |
| 14. Code review, QA, security, fix loop · P02/P06/P10 | Verification/finding closure · verifier, reviewer, Owner | Prepared SHA + finding + DoD → verified check/closure hoặc denial | `src/planning/finding-closure.ts:FixReadback`; `RUN:26–27`; `src/entry/g5-pilot-planning.ts:150–157` | `I/finding-closure.ts`; `I/temporal-pilot-dispatch-policy.test.ts:F-06` | Có policy/finding cases; full independent review→fix→recheck của thay đổi nghiệp vụ ∅ | #499 có denial đúng với empty diff | Pilot đọc DoD và ký từng check | Thu evidence, record verification | Critique plan không thay thế review code. #22/#246/#504 |
| 15. Commit, push, PR, CI · P06/P07 | Execution publish · publisher và CI | Verified bytes/base/SHA/grant → commit, ref, PR; CI phải khớp head | `src/execution/internal/publisher.ts`; `K/g5-run-pilot.sh:221–229`; `K/g5-pilot-95-github.sh` | `I/postgres-g5-publication.ts:registerPublicationCases` | Harness publication có remote fixture | PR/CI của output Golden ∅; #499 dừng trước publish | Pilot ký verification | Kích publish/readback | CI của platform PR không chứng minh CI của PR do agent tạo. #20/#246/#504/#506; legacy thêm #549 |
| 16. Reconciliation, receipt, usage · P08/P10 | `receipt/reconcile` · independent reader, runtime | Remote facts + local intent/inventory → receipt gắn original attempt, một settlement | `K/g5-run-pilot.sh:229–247`; `src/execution/internal/publisher.ts:236`; `RUN:28–29` | `I/postgres-g5-publication.ts` cases #384/#411/#415 | Lost ACK và usage-crash có harness; PR #510 mở | #499 có usage observation; settlement của successful publication ∅ | Pilot xác nhận writers đã dừng | Snapshot, transfer, import, reconcile, independent readback | Thiếu chuỗi live. #384/#411/#506/#549 |
| 17. Tổng hợp và gửi kết quả · P09/P12 | Finalize/projection; kit report · runtime/reader | Run + PR/readback + usage + verdict → report, delivery ACK/message ID | `tools/g5-pilot-dispatch.ts:1492–1503`; `K/g5-pilot-98-terminal.sh:17–24`; Telegram `get-updates.ts:28–29` | `I/g5-pilot-dispatch.ts:4958–4981`; PR tests #514/#516 | Terminal assertion có; R0 outbox/relay từng phần | Owner nhận report đúng Topic ∅ | Đọc report | Kit thu report; chưa có end-to-end sender trên develop | #355/#507/#508; PR #514/#516 |
| 18. Owner nghiệm thu hoặc yêu cầu sửa · P09/P12 | Catalog `/finish`; review domain cho plan · Owner | Kỳ vọng: deliverable + AC + PR/CI → accept hoặc scoped change request | `src/planning/telegram-help.ts:telegramCommandCatalog`; fallback `telegram-replay.ts:114–121` | `I/telegram-catalog-replay.ts` kiểm routing; final-acceptance test từ điện thoại ∅ | ∅ | ∅ | Nghiệm thu kết quả nghiệp vụ | Chưa có thao tác operator thay thế đúng nghĩa nghiệm thu | Approval plan và `/accept` bàn giao task khác nghiệm thu cuối. #12/#29/#355/#508 |
| 19. Complete và lưu audit · P09/P10 | `finalize` · runtime/Goal worker | Receipt + authority + terminal conditions → claim `succeeded`, Goal `completed`, history | `tools/g5-pilot-dispatch.ts:716,1492–1503`; `docs/operator-handbook.md:5–31` | `I/g5-pilot-dispatch.ts:4958–4981` kiểm projection/claim | Có assertion terminal và replay; chưa nối đủ owner delivery/acceptance | `6d442249` chưa terminal; `RUN:35–40,90–98` | Production cần quyết định cuối theo contract | Kit/finalizer và đối soát | #246/#385/#507/#508; #549 chặn successor cụ thể |

## 2. Journey Map — Target State

| Bước | Owner nhìn thấy gì | Runtime phải đảm bảo |
|---|---|---|
| 1–3 | Gửi yêu cầu cho bot được chỉ định. Bot xác nhận Product, repo/branch, scope và trả Goal/Topic cùng logical Run ID. Khi thông tin chưa đủ, Owner chọn lại trước khi hệ thống nhận việc. | Xác thực numeric identity, chat, bot, ACL và allowlist. Tạo/bind Topic có đối soát. Redelivery trả binding cũ; yêu cầu độc lập có Run riêng. #16/#269/#271/#351; Q P01/P12 |
| 4–5 | Đọc câu hỏi cụ thể, trả lời bằng option hoặc text trong cùng Topic. | Lưu question ID, answer, revision và evidence; resume đúng điểm chờ. #9/#12/#354; `owner-review.ts:32–49` |
| 6–8 | Xem immutable plan, DAG, trách nhiệm, model, AC/DoD, chi phí dự kiến, findings và khác biệt giữa revisions. | Bảo toàn model/grant pins, independent critic identities và usage. Material change tạo successor và fresh approval. #9/#10/#13; Q P02/P11 |
| 9–11 | Nhận card, hỏi, reject, request changes hoặc approve. Khi policy yêu cầu, nhận **Run confirmation riêng**. | Mini App + Face ID ký trên điện thoại. Verifier đối chiếu key pin, action, target, digest, nonce, expiry và quyền còn hiệu lực. Private key ở điện thoại; enrollment/revocation theo #360. #12/#355/#356/#360 |
| 12–13 | Theo dõi task/agent, dependency và blocker trong Topic; chỉ cần can thiệp khi vượt scope/cap hoặc policy yêu cầu. | Scheduler, worker, issuer và executor tự bàn giao trong đúng custody. Một writer/lease hợp lệ; B chỉ chạy sau authoritative completion của A. Task độc lập có thể song song khi đủ capacity. #19/#21/#339/#358 |
| 14–16 | Nhận findings cần quyết định, PR và CI đúng head. | Independent review, QA/security và fix loop theo DoD; publish bằng authority đã duyệt, readback bằng identity độc lập. Lost ACK phải reconcile trước retry. Settle usage đúng một lần. #20/#22/#246/#505–507 |
| 17–19 | Nhận báo cáo cùng Topic gồm AC đạt/chưa đạt, PR, CI, review, chi phí và evidence. Owner nghiệm thu hoặc yêu cầu sửa; tra lại được lịch sử. | Gắn delivery, acceptance và terminal bằng cùng logical Run. Change request giữ lineage, material change đi qua reapproval. Chỉ hoàn thành khi mọi task bắt buộc đạt DoD. #12/#29/#30/#355/#385/#508 |

Trusted Admission vẫn là gate cho code/release được đưa vào vận hành. Không chuyển key của Owner sang Mac mini, không trao quyền publisher cho reader và không dùng approval giả ở production. Production sign-off còn cần correct release, cross-review, V1 intact và evidence C01–C21. [`B/issues/360.md:3–10`; Wiki `Run-Lifecycle-Design-20261206.md:159–179,197`]

## 3. Telegram Command & Interaction Matrix

**Phát hiện quyết định:** có code render review card. `OwnerReview.#card` tạo labels và `callbackData`; `replayTelegram` trả `{event, card}`. `telegramOnce` xử lý nhánh này bằng cách ghi `eventId`, bỏ qua `card`. Đường thực sự gọi Bot API chỉ nhận `chat_id`, `message_thread_id`, `text`. Vì vậy một callback hợp lệ trong test không chứng minh Owner có thể nhận và bấm nút. [`src/planning/review-ingress.ts:224–239,274–299`; `src/entry/telegram.ts:119–128`; `src/telegram/get-updates.ts:10–16,28–29`]

Các command cùng disposition, handler, PR và tình trạng live được gộp một dòng. Catalog gốc và cú pháp ví dụ từng command ở `src/planning/telegram-help.ts:telegramCommandCatalog`. **K** = trả text `chưa có trong V2`; **P** = trả `chưa hỗ trợ trong V2`. Hai fallback chỉ chạy sau khi resolve được Owner, Topic và đúng Product/scope. **∅ live** áp dụng cho từng command/callback trong dòng.

| Command / interaction / wire format | Catalog | Handler trên develop qua `telegramOnce` | Chỉ có ở PR mở / phạm vi | Live |
|---|---|---|---|---|
| `/goal-review@<botUsername> <reviewRef>` | KEEP | Exact text, đúng ref/route → issue ticket/event/card. Không gửi card. Dạng `@Bot /goal-review …` không thỏa exact review prefix | #516 mở rộng decision/delivery | ∅ |
| `callback_query.data = "<review UUID>.<token>"`, tối đa 64 ký tự | Ngoài catalog | Chỉ `approve` với token đúng ticket, Owner, epoch, revision, plan digest, còn hạn/chưa dùng. Redelivery kiểm command ID/correlation | #516 có thêm `reject`, `request_changes` trong qualification | ∅ |
| Nút `Reject`, `Request changes`, `Ask a question`, `Answer` theo option, `Reply`, `Run` | Review card model | Domain tạo token theo trạng thái; fresh poll từ chối mọi token khác `approve`. `answer_text` cần payload text mà poll không thu | #516 cho hai decision nêu trên; #477 ghi feedback. Signed request_changes thuộc #356/#360 | ∅ |
| `/help`, `/commands` | KEEP | Có renderer/replay khi inject `source.help`; composition `telegramOnce` không inject nên `rejected` | #367 là catalog theo role; chưa thấy bằng chứng bundle xác nhận cả hai hoạt động qua host live | ∅ |
| `gogo:help:0`, `:1`, `:2`, `:3`, `:4` | Help markup | Renderer sinh 5 nút; transport không gửi markup; callback không khớp `UUID.token` | ∅ | ∅ |
| `/status`, `/team` | KEEP | K | #367 thêm status/team theo role | ∅ |
| `/goal-status` | KEEP | K; `telegramReview` có API status riêng, poll không gọi | #353 là issue; không suy `/goal-status` từ PR #367 `/status` | ∅ |
| `/goal-new`, `/goal-replan`, `/goal-reopen`, `/goal-rebind`, `/goal-list`, `/goal-run`, `/goal-retry`, `/goal-resolution`, `/goal-debt`, `/goal-publish`, `/goal-close` | KEEP | K cho từng command | ∅ handler mới tương ứng trong bundle | ∅ |
| `/skills`, `/details`, `/pending`, `/pr-plan`, `/pr-audit`, `/pr-audit-status`, `/pr-merge` | KEEP | K | ∅ | ∅ |
| `/staff`, `/request-role`, `/approve-role`, `/deny-role`, `/handoff`, `/accept`, `/review` | KEEP | K | ∅ | ∅ |
| `/release-bind`, `/release-check`, `/release-status`, `/finish`, `/sprint-start`, `/sprint-close`, `/retro`, `/retro-propose`, `/retro-approve`, `/retro-reject`, `/retro-complete` | KEEP | K | ∅ | ∅ |
| `/dashboard-init`, `/dashboard-bind`, `/dashboard-repair`, `/goal-claude`, `/task`, `/pipeline`, `/pipeline-status`, `/pipeline-approve`, `/assign`, `/approve`, `/run`, `/publish` | PENDING | P cho từng command | ∅ | ∅ |
| `/cancel` | MERGE | `rejected` trước fallback | ∅ | ∅ |
| `/goal-question`, `/goal-suggest-change` | Ngoài catalog HEAD | Không có text handler trong poll | #477 ghi note/disposition theo bound reviewRef, idempotent; không tự approve/replan | ∅ |
| `/goal-review-node`, `/goal-repair`, `/goal-end`, `/goal-approve`, `/goal-reject`, `/goal-request-changes`, `/goal-answer` | Ngoài catalog HEAD | Structured helper `telegramReview` hiểu các operation tương ứng; không có text route trong `telegramOnce` | #516 xử lý thêm callback; chưa thấy các slash command này được đưa lên poll | ∅ |
| `@Bot <câu tự nhiên>`, bare `/command`, reply text tự do, `web_app_data` | Ngoài contract poll hiện hành | Không có ingress tạo Goal, collector câu trả lời hay verifier Mini App. Sai format bị reject; bot-origin được bỏ qua | #360 là issue | ∅ |
| `sendMessage` trả text về Topic | Bot API outbound | `sendTopicReply` chỉ gửi text; `getUpdates` chỉ yêu cầu `message`, `callback_query` | #516 thêm terminal `report`/message receipt trên nhánh; #355 sở hữu outbox plan/status/PR/completion | ∅ |

**Chi tiết phân biệt kênh.** Parser command chung nhận `/cmd@Bot [args]` hoặc `@Bot /cmd [args]`. Riêng review text dùng so sánh nguyên chuỗi. `telegramReview` là adapter có interface rộng hơn `telegramReviewReplay`; tài liệu `docs/owner-review.md` mô tả cả hai nên không thể lấy danh sách trong tài liệu làm danh sách production poll. [`src/planning/telegram-replay.ts:53–85,98–128`; `src/planning/review-ingress.ts:468–505`; `docs/owner-review.md`, mục *Entry points*]

| Câu hỏi sử dụng tại §3 | Kết luận trên develop |
|---|---|
| Khởi tạo Goal thế nào? Natural language hay command? Bot nào nhận? | Chưa tạo qua Telegram bằng cả hai cách. `config.bot` quyết định bot ID/username của poll; chưa thấy live bot username được Owner chọn cho UAT. `once` lấy một batch; `reset` là thao tác cursor có kiểm quyền. Không thấy daemon/launchd Telegram trong `deploy/`. #475 mô tả host polling/gate theo bot, chưa chứng minh service luôn chạy. [`src/entry/telegram.ts:29–42,83–89,137–145`; `B/prs/475.md:1–8`] |
| Product, repo, scope, Topic được chọn thế nào? | Product lấy từ **một** `deployment.telegramProduct` trong deployment đang chạy. Binding có sẵn ánh xạ sender/chat/topic/bot tới Goal/reviewRef; kiểm Owner và host authority. Chưa thấy bot tự suy repo, tự tạo forum Topic hay bind Goal mới từ câu đầu. [`src/entry/telegram.ts:22–26,47–81`; `B/issues/351.md:3–5`] |
| Hỏi, trả lời, xem/sửa/approve PlanVersion, xác nhận Run? | Mở được review nội bộ cho Goal đã bind. Chưa có vòng card→phone→quyết định đầy đủ. `approve` callback là lát duy nhất trên poll; signed mobile approval, clarification/revision và `run` còn thiếu. [`review-ingress.ts:188–239`; `B/issues/354.md`, `356.md`, `360.md`] |
| Theo dõi agent/task, blocker, resume/retry/cancel/replan? | Chưa thấy đường dùng được trên develop qua điện thoại. `/status`, `/goal-status`, `/goal-retry`, `/goal-replan` là fallback; `/cancel` bị reject; chưa có slash resume trong catalog. Recovery có product/kit entry riêng. [`telegram-replay.ts:76–85,114–121`; `tools/g5-pilot-dispatch.ts:1413`; #353/#355/#385] |
| PR, CI, review result, final report, nghiệm thu, history/cost? | Kit có independent GitHub readback; chưa thấy output tương ứng gửi từ develop tới Owner thread, acceptance ACK hoặc command truy vấn history/cost. `/finish`, `/pr-plan`, `/pr-audit-status` đều fallback. [`K/g5-run-pilot.sh:235–252`; `telegram-help.ts:telegramCommandCatalog`; #20/#29/#30/#355/#508] |

## 4. Manual Operator Intervention Matrix

Phân loại theo **ai phải khởi phát hoặc chịu trách nhiệm cho bước đó trong flow hiện tại**. Một script có thể tự thực hiện nhiều lệnh sau khi admin gọi kit. Điều này giảm công gõ nhưng vẫn để yêu cầu phụ thuộc operator.

| Thao tác | Phân loại hiện tại | Bằng chứng và đích production |
|---|---|---|
| Commission host, DB roles, images, enrollment, device login ban đầu | `ONE_TIME_SETUP` | `RUN:5–12`. Giữ ngoài happy path; có quy trình rotate/revoke riêng. |
| SSH, sudo, tunnel để chạy yêu cầu | `MANUAL_OPERATOR` | `K/g5-run-pilot.sh:38,90–91`; `RUN:15–25`. Service identities đảm nhiệm bàn giao thường lệ. |
| CLI chuyển phase | `MANUAL_OPERATOR` | `RUN:20–29`; `K/g5-run-pilot.sh:191–207,221–247`. Durable coordinator gọi operation đã phân quyền. |
| Chuẩn bị env/config theo Run | `MANUAL_OPERATOR` | `K/g5-pilot-45-window.sh:30–31`; `RUN:22`. Runtime tạo config từ deployment pin và approved request. |
| Quyết định scope, cap, window, approve/reject, conditional Run | `OWNER_DECISION` | `RUN:22–25`; `B/issues/360.md:3–10`. Đưa quyết định được phép lên Mini App; giữ distinct actions. |
| Provision planning window và issue/renew grant | `MANUAL_OPERATOR` | `K/g5-pilot-45-window.sh:7,30–37`; `RUN:24`. Runtime được phép materialize đúng terms sau approval. |
| Export claim/request/manifest | `MANUAL_OPERATOR` | `RUN:25–26`; `K/g5-run-pilot.sh:191–203`. Tự export từ durable claim; giữ pin, TTL, session và replay. |
| Mint và giao write/read token | `MANUAL_OPERATOR` | `K/g5-pilot-55-tokens.sh:13–16,28–31`. Giữ riêng publisher và independent reader, tự cấp credential ngắn hạn trong custody tương ứng. |
| Chuyển manifest, proof, usage binding, snapshot giữa accounts/hosts | `MANUAL_OPERATOR` | `RUN:26,28`; `K/g5-run-pilot.sh:229–235`. Handoff phải xác minh bytes/digest, identity và ACK; legacy chịu #549. |
| Ký attestation và verification đúng SHA | `OWNER_DECISION` cho authorization bắt buộc; `MANUAL_OPERATOR` cho chuẩn bị/chuyển proof | `RUN:25–28`. Hiện nhập digest/`SIGN` trên MacBook. Production giữ off-host custody; từng action phải được verifier hỗ trợ đúng claims. #246/#356/#360 |
| Khởi động worker/poller và đưa đúng config | `MANUAL_OPERATOR` trong pilot; `MISSING_IMPLEMENTATION` cho Telegram service vận hành liên tục trên develop | `src/entry/telegram.ts:137–145`; `docs/adr/0007-goal-worker-reasoning.md:15–27`; `RUN:22–26`; #352/#475. |
| Dispatch execution | `MANUAL_OPERATOR` gọi bước; `AUTOMATED_RUNTIME` cho claim/lease/launch có guard | `K/g5-run-pilot.sh:191–207`; `src/scheduler/claim.ts`; `src/entry/execution.ts`. |
| Publish | `MANUAL_OPERATOR` kích bước; `AUTOMATED_RUNTIME` cho effect và fence | `RUN:27`; `K/g5-run-pilot.sh:221–229`; `src/execution/internal/publisher.ts:236`. |
| Reconcile/readback | `MANUAL_OPERATOR` kích snapshot/import/recover; `AUTOMATED_RUNTIME` cho kiểm receipt trong operation | `RUN:28–29`; `K/g5-run-pilot.sh:229–247`. |
| Finalize | `MANUAL_OPERATOR` cho trigger/terminal kit; `AUTOMATED_RUNTIME` cho projection/claim | `tools/g5-pilot-dispatch.ts:1492–1503`; `K/g5-run-pilot.sh:247–252`; `K/g5-pilot-98-terminal.sh:2–24`. Bước 98 là Owner TTY trên host cô lập. |
| Resume sau gián đoạn | `MANUAL_OPERATOR`; Owner quyết định khi cần renewal/reapproval | `docs/operator-handbook.md:5–31`; `RUN:31–40,90–105`; `tools/g5-pilot-dispatch.ts:1413`. Phải reconcile outcome chưa rõ trước retry. |
| Đẩy card/report và nhận final acceptance qua điện thoại | `MISSING_IMPLEMENTATION` trên happy path develop | `src/entry/telegram.ts:119–128`; `get-updates.ts:28–29`; #12/#355/#508/#516. |

## 5. Kế hoạch UAT và acceptance criteria

**Điều kiện mở live UAT.** Owner cấp authorization cụ thể cho bot, chat, Topic/identity, Product, repository, base/branch, sandbox remote, môi trường, release, thời gian và budget/cap. Xác minh V1 handover/rollback, policy, phone-key enrollment, TA đúng candidate, custody publisher/reader, worker capacity, evidence retention và quyền fault injection cho UAT-3. Chưa thấy authorization bao trùm ba UAT trong bundle. Mọi quyết định nghiệp vụ của Owner trong UAT thực hiện từ điện thoại. [Directive §5–8, §11; #357/#359/#360; Wiki `Run-Lifecycle-Design-20261206.md:197`]

| UAT | Kịch bản và harness tái dùng | Acceptance criteria | Hiện trạng |
|---|---|---|---|
| **UAT-1 · Single-task** | Owner chọn một thay đổi nhỏ có giá trị thật, chẳng hạn sửa một thông báo lỗi kèm regression trên repo/branch được phép. Gửi yêu cầu trong Telegram, clarify nếu cần, duyệt plan và xác nhận Run theo policy. Tái dùng `requestIdentityCliCase` làm oracle ingestion, `g5PilotAdmissionCase`, `g5PilotDispatchCase`, `registerPublicationCases`, `telegramLongPollCase`; workstream A–D/F2. | Cùng một logical Run từ update đầu đến acceptance. Đúng repo/base, AC, scope, bytes, independent review/QA/security theo policy; một commit lineage/ref/PR, CI xanh đúng head, independent readback, một settlement và terminal receipt; Owner nhận report có evidence và nghiệm thu trong Topic. Không SSH/CLI/operator trên happy path. | **NOT RUN · BLOCKED**. Thiếu ingress, card/mobile signer, output nghiệp vụ ngoài proof-file, automated handoff và delivery/acceptance. #12/#16/#246/#355/#359/#360/#508. |
| **UAT-2 · Multi-task** | Chọn BE + Mobile nếu cả hai repo được cấp quyền; hoặc nhiều task cùng repo có dependency. Ví dụ A thêm API, B dùng API; thêm task độc lập nếu có đủ capacity để quan sát song song. Tái dùng `schedulerClaimCases`, `g5PilotDispatchCase`, workstream F1, #339/#341/#358/#362. | Plan ghi DAG, role/agent, AC và DoD từng task. Bị từ chối claim B trước authoritative A completion; sau commit/readback A chỉ một lease B hợp lệ. Task độc lập có thể chạy đồng thời khi tài nguyên cho phép. Review/QA, PR và CI cho từng repo; report cấp Goal; một task bắt buộc chưa đạt phải giữ Goal chưa hoàn tất. Không seed SQL completion giữa A và B. | **NOT RUN · BLOCKED**. Pilot guard `tasks.length === 1` ở `g5-pilot-planning.ts:72` và `g5-pilot-dispatch.ts:794`; #341/#362 còn mở. Còn các gate Telegram chung với UAT-1. |
| **UAT-3 · Interrupted** | Dùng cùng nghiệp vụ đã định, giữ logical Run khi gây gián đoạn. Tái dùng `registerRecoveryCases`, `registerPublicationCases`, Temporal planner/critique/dispatch recovery, `telegramReplayCases`; workstream E/C/D/F2. Chạy từng fault trong phạm vi được duyệt. | Bảy điểm dừng bên dưới phải phục hồi hoặc chờ đúng authority. So trước/sau số Goal, plan, approval, invocation, claim, launch, commit, PR, charge, terminal và delivery. Replay không nhân side effect; quyết định còn hạn được tái dùng, thay đổi material cần duyệt lại. Giữ attempt lineage/audit; không sửa DB. | **NOT RUN · BLOCKED**. Chưa có happy path Telegram để ngắt; còn thiếu evidence cross-boundary. Riêng successor của Run lịch sử dừng ở D1/#549. #385/#505/#506/#508. |

| Fault UAT-3 | Oracle bắt buộc |
|---|---|
| Agent đang chạy | Đối soát session/attempt, stop và inventory trước cấp writer mới; giữ saved work hợp lệ. |
| Worker restart | Temporal/PG khôi phục đúng phase/sequence; không phát lại planner, critic hoặc approval đã commit và còn hiệu lực. |
| Mất kết nối | Phân biệt chưa dispatch với outcome chưa rõ; giữ fence cho tới khi đọc lại được. |
| Lease/grant hết hạn | Dừng effect; renewal/reissue theo policy, ghi lineage và approval cần thiết, tiếp tục cùng logical Run. |
| Remote publication thành công, mất ACK | Independent readback xác nhận đúng commit/ref/PR của original attempt; số push/POST không tăng. |
| Reconciliation chưa xong | Retry hoàn thành receipt và usage settlement đúng một lần trước terminal. |
| Telegram redelivery | Cùng bot/generation/update và binding → cùng command/decision; sai correlation bị chặn. Với outbound ACK chưa rõ, không tự gửi lại mù. |

**Evidence packet cho mỗi lần chạy:** release/SHA, environment và policy digest; request/update/Topic, Goal/logical Run, plan revision/digest, Owner decision, grant/lease/attempt lineage, input/output artifact digest, CI đúng head, independent review/readback, usage reservation/settlement, terminal, Telegram message ID và acceptance. Ghi rõ fixture boundary ở L1/L2. L3 cần Bot API và execution path thật trong scope đã cấp. Tái dùng các slot/harness hiện có, không tạo framework mới. [`Q:28–32,66–71`; `B/issues/508.md:5–7`; directive §7–8]

## 6. Gap Analysis và issue ownership

| Gap | Issue/PR hiện có | Phạm vi còn phải đóng |
|---|---|---|
| Telegram identity, policy, routing và ingress | #16/#252/#269/#271/#272; TG-1 #349, TG-2 #350, TG-3 #351 | Tái dùng policy v3, transition và per-Run binding đã có. Thêm bootstrap cho **Goal chưa tồn tại**, trusted repo/scope selection, Topic create/bind và idempotent request. `0091_pilot_telegram_binding.sql`, `0092_telegram_transition_checkpoint.sql`; `telegram.ts:69–81`. |
| Polling vận hành, health, V1 coexistence | TG-4 #352/PR #475; TG-9 #357 | Một consumer/bot, pinned preload, gate trước poll/process/send, lease, restart và V1 handover. Kiểm supervisor/health riêng; PR title không chứng minh daemon. |
| Status, clarification, progress | TG-5 #353; #272/PR #367; TG-6 #354/PR #477; #12/#355 | Phân biệt task `/status` với bound `/goal-status`. Note feedback cần consumer, câu trả lời gắn revision, blocker notification và projection thực. |
| Review card/outbox, phone authorization | TG-7 #355, TG-8 #356, TG-12 #360, #12 | Gửi card và buttons đến đúng Topic; signed approve/reject/request changes/run đúng action. Mini App theo quyết định Owner, key trên điện thoại, pin/verifier, expiry, nonce, revoke. |
| Executor chỉ nhận proof task; đa task và witness | #9/#21/#246/#339, TG-10 #358; PR #341/#362 | Đưa approved business task vào execution có policy; giữ proof-file làm qualification case. A→B cần producer A thật và receipt authoritative. |
| Operator phải điều phối từng phase | #6/#19/#26/#246; TG-11 #359 | #359 có phạm vi kit lượt 2. Dùng #6/#246 theo dõi durable dispatch/custody handoff/reconcile/finalize. Exit criterion là một yêu cầu thường không cần operator. |
| Chất lượng output, PR/CI và settlement | #20/#22/#30/#499/#504/#506/#507; PR #513/#510/#514 | Positive saved bytes → đúng publish input → independent readback → settle → terminal. Thu CI và review của **PR nghiệp vụ**, không dùng CI của V2 thay thế. |
| Same-Run recovery và legacy custody | #385/#502/#505/#538/#544/#545/#549; PR #503/#540/#546/#547 đã merge, #512 mở | Chứng minh topology hai custody, lost ACK/restart, zero duplicate và C01–C21. Không release/abandon Run cũ để thay bằng Run mới. |
| Final report, nghiệm thu, history/cost | #12/#29/#30/#355/#507/#508; PR #514/#516 | Delivery ACK, quyết định nghiệm thu sau delivery, vòng sửa sau nghiệm thu, query history và usage theo Goal/Run. #508 chỉ qualify deterministic delivery trong scope của issue. |

**Không đề xuất issue mới.** Các gap có parent hoặc issue chuyên trách trong `B/open-issues.tsv`. Khi tách PR, ghi AC còn thiếu dưới đúng parent; đặc biệt không mở lại #549, #508 hoặc TG-7 dưới tên khác.

**PR mở không được tính vào develop.** Snapshot `B/prs/*.md:1–4` ghi #341 `7dfff1b`, #362 `53be628`, #367 `ceaf8d0`, #475 `a2e6d1f`, #477 `a22823b`, #486 `713260c` (signed G3 window close), #510 `3591b9f`, #512 `cda870c`, #514 `9a77814`, #516 `91fd1ef`. #513 xuất hiện `OPEN` trong `B/recent-prs.tsv`; chưa thấy head trong file PR của bundle. #508 là **issue**, #516 là PR cho issue đó. `N/qt-confirm.md` ghi findings tại `a3f87a5`, khác head snapshot #516; không dùng findings cũ để kết luận head mới còn cùng lỗi.

## 7. Qualification Evidence — delta từ 19/12

Giữ nguyên denominator và AC của matrix. Chỉ cập nhật chỗ bị thay đổi về pre-publish denial, same-Run successor, caller grant và legacy publisher. **Không còn dùng kết luận cũ “#503 chưa merge” làm blocker.**

| Phase | Evidence giữ lại hoặc delta | Trạng thái qualification |
|---|---|---|
| P01 | `Q:13`, CLI ingress/replay harness; R0 scoped ingress. | Chưa đủ L1; phone ingress ∅. |
| P02 | `Q:14`, planner/critique/revision; `2ec55760` có critics pass. | Chưa đủ L1; revision/call counts live ∅. |
| P03 | `Q:15`; #546 bổ sung same-deployment reissue cho expired caller grants. `migrations/0095_g5_same_deployment_caller_reissue.sql`; `I/g5-pilot-dispatch.ts:2870`. | Thêm đường recovery authorization; chưa có phone decision/receipt cả flow. |
| P04 | `Q:16`; #503 bổ sung proven first-run pre-publish release; #540 cho successor cùng Run. `migrations/0094_g5_pre_publish_release.sql`; `g5-pilot-dispatch.ts:1413`; `I/g5-pilot-dispatch.ts:1305`. | Code tiến thêm; route thực của Run cũ chưa được xác nhận an toàn để resume. |
| P05 | `Q:17`; #499 ghi builder thật exit 0, verified stop, empty pack. | Giữ **FAILED lịch sử** trên `ff4a29b`; positive attempt trên release audit ∅. |
| P06 | `Q:18`; empty diff bị chặn trước effect. #503/#547 thay bằng chứng phục vụ recovery sau denial. | Denial có evidence; positive bytes tới publisher và L1 đủ AC ∅. |
| P07 | `Q:19`; #547 bổ sung legacy signed proof, nhưng publisher tìm proof theo ledger của executor. `src/execution/internal/publisher.ts:236`; `legacy-publish-absence.ts:34,77–111`. | Legacy publisher **BLOCKED #549**; PR nghiệp vụ từ Golden ∅. |
| P08 | `Q:20`; #549 ảnh hưởng reconciliation/publication của legacy attempt; #510 là PR mở về lost ACK/independent readback. | Chưa settle/reconcile successful legacy publication trên host. |
| P09 | `Q:21`; assertion hiện ở `I/g5-pilot-dispatch.ts:4958–4981`; kit 98 kiểm report. #514/#516 còn mở. | Terminal + usage + ACK đúng Owner cho cùng live Run ∅. |
| P10 | `Q:22`; #503/#540/#546/#547 đã merge (`B/recent-prs.tsv:1–4,22`). Legacy Run thêm proof/readback; `RUN:90–105` ghi **STOP D1 trước resume**. | Lỗi cũ có fix theo lát; **BLOCKED** cho successor live. Giữ failed run lịch sử; chưa đạt C01–C21. |
| P11 | `Q:23`; hai guard một task vẫn còn; `I/g5-pilot-dispatch.ts:4328` có fixture ghi completion. | L2/L3 A→B **BLOCKED**. #339/#341/#358/#362. |
| P12 | `Q:24`; `telegramOnce`, review replay, binding và long-poll harness. #516 mở, dùng deterministic Bot API. | L1/L2 chưa đủ AC; L3 Telegram **NOT RUN**. |

**D1/#549 là blocker cụ thể của Run legacy.** Control lưu/kiểm proof ở thư mục ledger thuộc `gogo-runtime`; publisher `gogo-exec` đọc cạnh `this.ledgerPath`. Path, UID và `stateDigest` của hai directory khác nhau. Control có thể admit successor trước khi publisher trả `publish_key_conflict`. Harness #547 dùng chung state root và fixture UID nên bỏ sót topology này. `N/q549-sol.md:9–15` ghi RED trên baseline bằng SQL fixture + publisher thật, GREEN offline ở worktree chưa commit/push và còn thiếu PG/Temporal qua execution entry cùng exact-head TA. Không có cơ sở ghi #549 đã ship hoặc cho phép live resume. Nếu cần ký ràng buộc **identity thư mục exec** vào claims, đó là claims v2 và approval mới; scope claims v1 của #549 chỉ cho installer/verifier kiểm đúng signed bytes và observation trong executor custody. [`B/issues/549.md:3–16`; `src/execution/internal/publisher.ts:236`; `RUN:90–98`]

| Tầng | Kết quả được công nhận | Mẫu số |
|---|---:|---|
| L1 phase độc lập | **0/12** | Toàn bộ AC của từng P-row, production logic trong phase, provenance và artifact đúng release. Có triển khai và nhiều test từng phần. `Q:13–30`. |
| L2 integrated | **0/3** | Single-task P01–P10, A→B P11, Telegram→terminal P12. Mỗi flow dùng output thật của phase trước và giữ correlation. `Q:31`. |
| L3 Golden lịch sử | **0/1** | Một Golden single-task trên host tới remote readback, settled usage, claim `succeeded`, Goal `completed` và Owner report. `Q:32`; #499; `RUN:35–40`. |
| L3 live user acceptance của directive mới | **0/3** | UAT-1, UAT-2, UAT-3, từng kịch bản từ điện thoại qua production execution được Owner cấp phép. `B/directive.md` §5–8. |

## 8. P0/P1 blockers

Đếm theo **gate nghiệm thu độc lập**, không theo số issue. Có **6 P0** phải đóng để dùng hằng ngày và **2 P1** về vận hành/khả năng tra cứu phải đóng trước production sign-off đầy đủ.

| Mức | Gate còn mở | Điều kiện đóng |
|---|---|---|
| P0-1 | Ingress từ điện thoại và route chính xác | Một yêu cầu mới tạo đúng Goal/Run/Topic/repo; redelivery không tạo thêm; sai identity/scope bị chặn. #16/#269/#271/#351/#352 |
| P0-2 | Hai chiều plan review, clarification, signed approval và conditional Run | Card thật đến Topic, Owner thao tác toàn bộ trên điện thoại; verifier và audit đúng action/version, reject/revision không chạy nhầm plan. #12/#354–356/#360 |
| P0-3 | Execution nghiệp vụ không cần operator | Từ plan được duyệt tự đi tới worker, custody handoff và verified saved work. Có một positive business change và multi-task dependency thật. #6/#21/#246/#339/#358/#359/#499 |
| P0-4 | Output đạt DoD và hoàn tất publication | Review/QA/security/fix, đúng bytes/base/head, một PR, CI đúng head, independent readback và một settlement. #20/#22/#504/#506/#507 |
| P0-5 | Durable resume, fence và custody | Qua bảy fault UAT-3 và C01–C21 theo scope; giữ logical Run và zero duplicate. Riêng `6d442249` phải đóng D1/#549 trước bước live successor. #385/#505/#549 |
| P0-6 | Report, nghiệm thu và kết thúc Goal | Owner nhận đúng report/Topic, kiểm AC, accept hoặc request changes; terminal/audit gắn với kết quả đã nghiệm thu. #12/#29/#355/#507/#508 |
| P1-1 | Service operations và cutover | Health, alerts, poll gate, một consumer/bot, restart, rollback và V1 intact được kiểm trong deployment được duyệt. #26/#28/#352/#357 |
| P1-2 | Khả năng tự tra cứu | Owner xem được task/agent/blocker, PR/CI, history và chi phí theo Goal/Run mà không cần người đọc DB/kit. #24/#30/#272/#353/#355 |

## 9. Critical path tới full flow qua Telegram

1. **Làm song song ba nhánh độc lập.** Nhánh Telegram hoàn thiện bootstrap request→Goal/Topic và polling có gate trên nền binding/policy hiện có. Nhánh Owner hoàn thiện outbound review card, feedback và Mini App/verifier. Nhánh runtime tiếp tục A–E trên fixture/clone: builder write, saved work→publish, independent readback, settlement, terminal và recovery. Không cần mở bot thật để qualify downstream. [`Q:66–71`; #352/#354–356/#360/#504–508]
2. **Đóng đường handoff tự động trước khi gọi là user flow.** Coordinator phải điều khiển product entry qua service identities, durable receipt và retry. Kit giữ vai trò setup/diagnostics. Chứng minh một business task có giá trị ngoài `g5-proof.txt`. [#6/#19/#246/#359; `K/g5-run-pilot.sh:191–247`; `g5-pilot-planning.ts:150–157,635`]
3. **Giải quyết D1 trên nhánh recovery song song.** #549 cần hai directory/UID thật, RED-before/GREEN-after qua execution entry, negative cases, zero effect khi deny và TA đúng head. Đối chiếu historical evidence rồi mới xem xét Run cũ. Gate này không ngăn làm Telegram hoặc thử isolated downstream. [`B/issues/549.md`; `N/q549-sol.md:9–15`; `RUN:90–105`]
4. **Ghép L2 từ output thật.** Ingress→plan→review→admission→worker→publish→readback→settle→report→accept; thêm replay tại biên effect. Song song, #339/#358 chứng minh A→B với completion của producer thật. Ưu tiên harness/slot hiện có, tái dùng evidence phù hợp SHA; giữ nguyên TA và runner. [`Q:30–31,66–71`; #341/#362/#510/#512/#513/#514/#516]
5. **Chỉ mở live sau authorization.** UAT-1 trước để có happy path quan sát được. UAT-2 sau khi DAG/witness đủ. UAT-3 dùng flow đã biết, fault/window được duyệt; legacy resume có gate D1 riêng. Cross-review evidence, kiểm V1 intact, rồi Owner sign-off. [Directive §5–8, §11; #357/#359/#385; Wiki `Run-Lifecycle-Design-20261206.md:197`]

## 10. Điểm §9 và sáu chỉ số

**Quy tắc điểm.** Mỗi tiêu chí chia thành các capability có trọng số ghi dưới đây. Cho điểm khi thấy production implementation và case/evidence cho đúng lát; capability chỉ có thiết kế, fallback, PR mở hoặc thiếu đường nối nhận 0 cho phần đó. Đây là điểm **mức triển khai chức năng** do SA đánh giá. Qualification và production gate tính riêng.

| Tiêu chí | Điểm | Cách tính, bằng chứng và phần thiếu |
|---|---:|---|
| Request ingestion & user interaction | **3/10** | Identity/binding + scoped replay **3/3**; tạo yêu cầu/Topic từ điện thoại **0/4**; hội thoại/status dùng được **0/3**. `telegram.ts:22–26,69–85`; `telegram-replay.ts:76–121`. |
| Planning, clarification & decomposition | **9/15** | Candidate/version/pins **4/4**, independent critique **4/4**, question contract **1/3**, decomposition đa task đi qua execution **0/4**. `g5-pilot-planning.ts:57–73`; `g5-pilot-critique.ts:25–39`; `owner-review.ts:32–49`; Q P02/P11. |
| Owner review & authorization | **5/10** | Immutable ticket/binding **3/3**, approval/admission/conditional Run qua pilot **2/2**, phone card + signed decision/revision **0/5**. `review-ingress.ts:188–239`; `RUN:22–25`; #360. |
| Automated orchestration & execution | **9/20** | Scheduler/claim/lease **4/4**, guarded launch/verified stop **3/4**, durable Goal/worker composition **2/3**, autonomous custody handoff **0/5**, multi-task business execution **0/4**. Q P04/P05/P11; ADR 0007; #499. |
| QA, review, publication & CI | **6/15** | Verification/denial **2/3**, publication fencing **2/3**, independent readback implementation **2/3**, full change review/fix **0/3**, PR+CI của output thật **0/3**. `I/finding-closure.ts`; `I/postgres-g5-publication.ts`; #499/#506. |
| Error handling, recovery & durable resume | **8/15** | Idempotency/replay **3/3**, lost-ACK/reconcile machinery **2/3**, same-Run successor/grant reissue **3/4**, interrupted end-to-end trên topology thật **0/5**. `review-ingress.ts:201–223`; #503/#540/#546/#547; #549 còn chặn. |
| Final report & Owner acceptance | **2/10** | Terminal projection/claim audit **2/3**, report hoàn chỉnh tới đúng điện thoại **0/4**, acceptance/change loop **0/3**. `I/g5-pilot-dispatch.ts:4958–4981`; #507/#508/#516. |
| Operational usability | **1/5** | Setup/runbook có thể đối soát **1/1**, supervised unattended flow **0/2**, happy path không operator **0/2**. `RUN:5–29,90–98`; #352/#359. |
| **Tổng functional capability** | **43/100** | Tổng tám tiêu chí theo trọng số directive. |

| Chỉ số | Kết quả | Denominator / cách tính |
|---|---:|---|
| Functional capability | **43%** | 43/100 điểm capability có trọng số ở bảng trên. |
| Independent phase qualification | **0%** | 0/12 P-row đủ toàn bộ AC/evidence cùng release. |
| Integrated flow qualification | **0%** | 0/3 flow L2 định nghĩa tại `Q:31`. |
| Live user acceptance qualification | **0%** | 0/3 live UAT đạt toàn bộ AC của directive 22/12. |
| Zero-manual-operator readiness | **0%** | 0/3 loại yêu cầu đầu-cuối — single-task, multi-task, interrupted — có evidence hoàn tất chỉ bằng runtime và các quyết định Owner được phép. Setup một lần không tính là can thiệp theo Run. |
| Production readiness | **0/10 gate nghiệm thu đã đóng** | Mẫu số 10 gate: ingress; phone authorization; unattended execution; multi-task; QA/PR/CI; readback/settlement; interrupted recovery; report/acceptance; service/cutover; live sign-off. Từng gate cần evidence trọn phạm vi. Các lát đã triển khai được phản ánh ở 43/100. |

## 11. GO/NO-GO và sáu câu trả lời cho Owner

| Câu hỏi | Trả lời |
|---|---|
| **1. Hôm nay Owner dùng từ điện thoại phải làm gì?** | Chưa có chuỗi thao tác trên điện thoại để bắt đầu và hoàn thành công việc. Ngay cả `/goal-review@Bot <reviewRef>` cũng cần Goal/Topic đã provision và chưa trả card cho Owner. Pilot hiện yêu cầu MacBook/terminal để xem và ký. `telegram.ts:69–81,119–128`; `RUN:20–28`. |
| **2. Hệ thống tự xử lý được gì?** | Trong các phase đã được kích hoạt, V2 có scoped command/replay, planning/critique, approval checks, scheduler claim/lease, guarded builder launch/stop, verification, publication/reconciliation primitives và terminal projection. Có live evidence cho một phần tới builder/denial; các phần sau chủ yếu có harness. `Q:13–24`; #499; `I/g5-pilot-dispatch.ts:4958–4981`. |
| **3. Còn gì cần operator/developer?** | Chuẩn bị deployment/run config, window/grant, poll/worker, SSH/CLI, mint token, export/attest/handover, kích publish, transfer snapshot, reconcile/finalize và xử lý resume. Ngoài ra còn phải hoàn thiện Telegram ingress, outbound card/report, signer và acceptance. `RUN:20–31,90–105`; `K/g5-run-pilot.sh:191–252`; #355/#359/#360/#549. |
| **4. Đã hoàn thành được một yêu cầu thực tế chưa?** | **Chưa thấy bằng chứng.** Run `pilot-ff4a29b-20261218T133440Z-6d442249` đạt builder thật và verified stop nhưng output rỗng, bị `publish_diff_denied`. Chưa có cùng Run đi tới PR/CI, settled usage, terminal và Owner acceptance. `B/issues/499.md`; `RUN:35–40`; `Q:18–22`. |
| **5. Còn bao nhiêu blocker để dùng hằng ngày?** | **6 gate P0** ở mục 8; còn **2 P1** để production sign-off đầy đủ. #549 là một nguyên nhân cụ thể trong gate recovery, không tính thành blocker thứ bảy. |
| **6. Kế hoạch ngắn nhất bỏ thao tác thủ công?** | Ghép ba nhánh **Telegram ingress/routing**, **phone review/signing**, **durable runtime/custody handoff**; đồng thời qualify output/recovery trên harness có sẵn. Sau đó chứng minh L2 cùng Run, mở UAT-1 có phép, rồi UAT-2/3. Giữ key trên điện thoại, independent reader, TA và mọi approval bắt buộc. `Q:66–71`; #246/#339/#352/#355/#359/#360/#385/#508. |

**GO cho qualification cô lập và phát triển theo các issue hiện có. NO-GO cho kích hoạt bot thật, live same-Run successor và sử dụng hằng ngày trên release được audit.** Điều kiện đổi quyết định là evidence của một yêu cầu thực tế đi hết đường từ điện thoại đến nghiệm thu, sau đó đủ multi-task, interrupted recovery và production sign-off.
