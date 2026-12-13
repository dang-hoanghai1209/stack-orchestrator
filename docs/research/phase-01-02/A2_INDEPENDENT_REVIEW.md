# A2-T — Báo cáo nghiệm thu kiến trúc độc lập

Candidate được đánh giá: GAO Architecture V1.0 — Candidate for Human Gate A, đúng năm tệp, 76.299 byte. Kết quả: 12 PASS, 0 FAIL, 3 NOT VERIFIED.

C1–C5 đủ làm nền tảng logic cho Human Gate A. Tôi không phát hiện trách nhiệm bắt buộc bị bỏ trống hoặc hai chủ thể cùng có quyền quyết định cuối về một kết quả. Điểm có ảnh hưởng lớn nhất là quyền chọn fixture và binding trong kiểm tra độc lập. Khi đọc catalog cùng quy định về verification request, quy tắc đủ rõ: V xác định tập đầu vào được phép, executor phải ghi những gì thực sự chạy, X quyết định khả năng sử dụng bằng chứng. Một kết quả đạt trên fixture yếu hơn không đáp ứng yêu cầu ban đầu.

Ba giới hạn cần Human ghi nhận thuộc về lịch sử A2: việc Producer đã đọc đủ đầu vào, trình tự lưu Phase 01 trước Phase 02 và sự tuân thủ phạm vi trong toàn bộ quá trình. Có thể xác minh độc lập nội dung, danh tính hiện tại và số học của ledger. Các dữ kiện đó chưa đủ để đóng ba nghĩa vụ lịch sử.

## A. Reviewer preflight

| Hạng mục | Quan sát |
|---|---|
| Reviewer | Một reviewer, không subagent. Ngữ cảnh được cung cấp có chỉ dẫn dự án, nhiệm vụ A2-T và các số liệu Producer do Human chuyển giao. Không có hội thoại thực thi A2 trong ngữ cảnh này. Lịch sử khởi tạo phiên phía máy chủ NOT VERIFIED. |
| CLI, model, reasoning | codex.cmd --version trả codex-cli 0.177.3. Phiên được mô tả là Codex dựa trên GPT-6. Định danh model triển khai chính xác và reasoning effort hiệu lực NOT VERIFIED. |
| Quyền | Workspace D:\DSS\stack-orchestrator, PowerShell, sandbox được khai báo read-only, network restricted. Môi trường có cơ chế duyệt escalation và các prefix đã duyệt. Reviewer chỉ dùng quyền mặc định, không yêu cầu escalation, thay đổi cấu hình hay thử ghi. Danh tính OS độc lập và mức bảo vệ của mọi đường truy cập NOT VERIFIED. |
| Root và origin | VERIFIED, D:/DSS/stack-orchestrator. Cả fetch lẫn push phân giải tới đúng một đích https://github.com/dang-hoanghai1209/stack-orchestrator.git. Không truy vấn remote. |
| Branch và HEAD | VERIFIED, research/architecture-foundation, 0513f983a64af20643c89c118ae3d4fa92990217. Subject Archive Phase 00 research checkpoint with accepted limitations. |
| Local main | VERIFIED, refs/heads/main = faeac8a7b2fb6307104c826cca6e8134d76b09a9. |
| Index và working tree | Đầu và cuối phiên đều có đúng 16 entry đã commit, index trống, không có tracked modification. Git chỉ liệt kê năm tệp A2 với ??. Truy vấn gồm cả ignored entries. |
| Đường dẫn | Đã kiểm tra các thư mục tổ tiên liên quan, .git, hai thư mục phase và metadata của 21 đường dẫn đầu vào. Không gặp reparse point, symlink hay junction trên các mục đã kiểm tra. |

Trong báo cáo, VERIFIED chỉ quan sát trực tiếp từ Git, byte tệp hoặc nội dung nguồn. INFERRED chỉ kết luận về ý nghĩa và tính đầy đủ của thiết kế. Các kết luận kiến trúc dưới đây có phạm vi đánh giá trên giấy. Không có kết quả chạy GAO, verifier hay sản phẩm.

## B. Danh tính đầu vào và candidate

Bảy entry GAO-INIT. So sánh toàn bộ entry giữa hai commit ở mục A. Từng hàng đều khớp path, mode 100644, type blob và object ID.

| Path | Blob tại cả GAO-INIT và A2 input HEAD | Kết quả |
|---|---|---|
| README.md | d1eda537979e7e3597bea32ef951617ddecc06b6 | MATCH |
| .gitignore | a10be64092713b597afdb3c7cdcf4b8334cb30ed | MATCH |
| AGENTS.md | afca36613e203e9dd4021a03662958c4f5e0acba | MATCH |
| docs/ROADMAP.md | 2e9f8c3b62ebf479bc59c304054462f514c4bd42 | MATCH |
| docs/ARCHITECTURE_VISION.md | b498e6fbf2fb1806b4aaef55316cb018861ffc96 | MATCH |
| docs/PROJECT_STATUS.md | d65888217fa6cfef6acb81072a363b20e94e7e54 | MATCH |
| docs/ARCHITECTURE_DECISIONS.md | f35f52a97d5597426f599fc8c0cf1c241432f7bb | MATCH |

Chín tệp trong docs/research/phase-00/. Đọc byte của từng Git blob tại đúng A2 input HEAD. Cả kích thước và SHA-256 thực tế đều khớp manifest Human.

| Tệp | Byte | SHA-256 thực tế | Kết quả |
|---|---:|---|---|
| CAPABILITY_INVENTORY.md | 6640 | 08B9D0CED0B754C60CA6B0B13BB2D6E23C5125372C1869934AB66D5DF2AB32DC | MATCH |
| CHECKPOINT.md | 3518 | B5F16A370320B720B910043443580AD6FC92E7C048501C1CECD09FEB2B7A06BB | MATCH |
| REFERENCE_RESEARCH.md | 15957 | F43893181E7128CF02332800D945ED39F3170872E28AD917C3B4433E9D8F6181 | MATCH |
| REUSE_BUILD_DEFER.md | 3463 | 2FE8AA1EA95432BAA3549CBD9AC1551147A94004863D8E4B670D1E43003EB676 | MATCH |
| SOURCE_REGISTRY.md | 4899 | 54D657F977B36E50F948B8908B788E5C4D9F3E3C887B626F37111F1B71DD829B | MATCH |
| RESEARCH_SUPPLEMENT.md | 22538 | 5EEC70C6E0BE36DAEEC00837E8B5F4AECB31F7947377E83D5BD3CEBA70B15A71 | MATCH |
| A1_FINAL_HANDOVER.md | 7043 | 12379A83D5016E579B814779BA4E79E3D0321460F3C62A16498A76F2B739031B | MATCH |
| A1_INDEPENDENT_REVIEW.md | 34002 | 032F33BB0C4487586FD942115E2821E4606D3F2F932BAC04C79B9BEE8BF5F39E | MATCH |
| A1_HUMAN_ACCEPTANCE.md | 3644 | 32E33FC322705A0939B7F775BDBC1AFFF6E33CF8682C686A3C0AAEB1A60CCB45 | MATCH |

Bảy tệp nghiên cứu cộng 64.058 byte. Hai tệp closure cộng 37.646 byte. Tổng archive 101.704 byte. docs/PROJECT_STATUS.md mô tả thời điểm GAO-INIT. Hồ sơ Human acceptance và commit archive xác định checkpoint áp dụng cho A2.

Năm tệp trong docs/research/phase-01-02/. Cột thực tế áp dụng cho cả hai lần đo riêng biệt, trước và sau đánh giá. Hash được tính trên byte working tree nguyên gốc.

| Tệp | Byte kỳ vọng | Byte thực tế đầu/cuối | SHA-256 kỳ vọng | SHA-256 thực tế đầu/cuối | Kết quả |
|---|---:|---:|---|---|---|
| CHECKPOINT.md | 5731 | 5731 / 5731 | 5A83C5873E47B5B46DE5CC3BAF314B4DDAC7348D5293511C8D203A24FE5468AB | 5A83C5873E47B5B46DE5CC3BAF314B4DDAC7348D5293511C8D203A24FE5468AB | MATCH / MATCH |
| ARCHITECTURE_RECONSTRUCTION.md | 20649 | 20649 / 20649 | CD02760B8424D28421ACE2E03822C96DDB9D8475A8D81D3CCF2087C7B0CEB585 | CD02760B8424D28421ACE2E03822C96DDB9D8475A8D81D3CCF2087C7B0CEB585 | MATCH / MATCH |
| COMPONENT_BOUNDARIES.md | 22267 | 22267 / 22267 | 70E770F7C17D9A2EBF875C13F2D6A7C0D494D4A344C04833712472F94617A96E | 70E770F7C17D9A2EBF875C13F2D6A7C0D494D4A344C04833712472F94617A96E | MATCH / MATCH |
| ARCHITECTURE_DECISION_PROPOSALS.md | 10039 | 10039 / 10039 | 78D5D4C0469E781431562E75223DBFE59F1569C74E17133EB2A8BCB36C2925D0 | 78D5D4C0469E781431562E75223DBFE59F1569C74E17133EB2A8BCB36C2925D0 | MATCH / MATCH |
| GATE_A_HANDOVER.md | 17613 | 17613 / 17613 | 38185FE53BFEC492BDC0117060DF5B5F0C2B7DB2E13C3379E53019C3E6825ABE | 38185FE53BFEC492BDC0117060DF5B5F0C2B7DB2E13C3379E53019C3E6825ABE | MATCH / MATCH |

Giới hạn Phase 00 được giữ đúng. Original A1 có 11 PASS, 0 FAIL, 4 NOT VERIFIED. A1-S có 7 PASS, 0 FAIL, 3 NOT VERIFIED. Tổng là 18/0/7. A1-02, A1-12, A1-13, A1-14, S-01, S-08, S-09 giữ nguyên NOT VERIFIED. Theo F-01, các quan sát bổ sung P1–P5 và V1–V3 được pin tại dd23534cf94bc5f9f3483e597692ec8d1f65cf39. V4–V6, tài liệu chính thức đang cập nhật N1–N5 và các lần đọc theo branch của A1 đều UNPINNED. Handover A2 §1 áp dụng đúng phân loại này.

## C. Độ phủ trách nhiệm kiến trúc

Quy chiếu dùng trong các bảng sau: A = ARCHITECTURE_RECONSTRUCTION.md (docs/research/phase-01-02/ARCHITECTURE_RECONSTRUCTION.md), B = COMPONENT_BOUNDARIES.md (docs/research/phase-01-02/COMPONENT_BOUNDARIES.md), D = ARCHITECTURE_DECISION_PROPOSALS.md (docs/research/phase-01-02/ARCHITECTURE_DECISION_PROPOSALS.md), G = GATE_A_HANDOVER.md (docs/research/phase-01-02/GATE_A_HANDOVER.md), CP = CHECKPOINT.md (docs/research/phase-01-02/CHECKPOINT.md). Vision, Roadmap và ADR lần lượt chỉ docs/ARCHITECTURE_VISION.md, docs/ROADMAP.md và docs/ARCHITECTURE_DECISIONS.md.

| Trách nhiệm | Nguồn baseline | Vị trí candidate | Chủ thể sở hữu và bên sử dụng | Độ phủ | Giới hạn |
|---|---|---|---|---|---|
| Cấp phạm vi, risk policy, gate, integration | AGENTS.md Task authorization/Git restrictions, Vision Five zones, ADR-009 | A §§1–2, B §§2–4 | H cấp, C1 nhận, K kiểm tài sản, integrator có grant riêng | Đủ, giữ quyền bên ngoài C1–C5 | Zone 1 tương lai |
| Hiểu task, giải nghĩa requirement, phân rã, lập kế hoạch | Vision Five zones / Zone 2 and Zone 3 interaction | A §3, B §§1,4 | C1 điều phối, P giải quyết nghĩa vụ chưa rõ, C3 cung cấp revision | Đủ, hợp nhất vào C1 | Native runtime chưa chứng minh hiểu feature |
| Discovery, applicability, chọn skill/playbook | Vision Zone 2 and Zone 3 interaction, Roadmap 03–04 | A §3, B §§1–4,7 | C2 cung cấp hướng dẫn, C1 chọn qua C3 và tham chiếu C4 | Đủ, tái dùng discovery và thêm kiểm tra GAO | Collision/truncation phải có cách xử lý tái lập |
| Phân bổ worker, model/effort, context, dispatch, nhận kết quả | Vision Five zones / Zone 2 and Zone 3 interaction, Roadmap 05 | A §§3,6, B §4 Delegated work | C1 sở hữu brief và đối chiếu kết quả, runtime thực hiện dispatch | Đủ, native cộng trách nhiệm GAO | Không có số đo cost hay recovery |
| Feedback, replan, interruption, partial effects | Vision Engineering loops, ADR-003 | A §§3–5, B §§4,7 | C1 đối soát công việc, executor báo tác động, K xử lý tài nguyên | Đủ, chia theo đối tượng cần khôi phục | Retry an toàn chưa được thử |
| Feature Map, Contract, invariant, accepted revision | Vision Five zones / Project adapter ownership, ADR-006 | A §§4,6, B §§1,2,6 | P/dự án sở hữu C3, C1/C2/C4/C5 và Engineer sử dụng | Đủ, giữ semantics tại dự án | Chất lượng map thực chưa biết |
| Agent-friendly engineering, constraints, tools, candidate preparation | Vision Zone 2 and Zone 3 interaction, Roadmap 07 | A §§4–5, B §§1–4 | Dự án sở hữu entry point và tooling ở C3, C2 hướng dẫn, Engineer chuẩn bị thay đổi | Đủ, tận dụng tài sản hiện có | Chưa kiểm tra cấu trúc dự án thực |
| Một logical library, method, binding và tám family | Vision Verification Skills, ADR-003–005, Roadmap 09 | A §4, B §§1,4–6 | C4 quản lý procedure chung, C5/direct binding thực hiện quan sát dưới executor | Đủ, hợp nhất lifecycle | Chọn family theo nghĩa vụ từng candidate |
| Preflight, lifecycle, bằng chứng, cleanup và recovery | Vision Verification Skills, ADR-003 | A §4 Lifecycle and maintenance, B §§2,4,7 | C4 định nghĩa quy trình, executor vận hành, K quyết định về residue | Đủ, tách năm outcome | Quyền release và proof survival chưa kiểm chứng |
| Bảo trì, giữ độ nhạy, phê duyệt thay đổi | Vision Function and trust / Verification Skills, ADR-002/003/013, chi tiết từ Phase 00 SP-02/04 | A §4, B §§2,5,7 | Maintainer C4/C5 đề xuất hoặc sửa, P duyệt nghĩa vụ, V duyệt promotion | Đủ, không cần maintenance service | Cần evidence về coverage và sensitivity |
| Generic adapter và project-local implementation | Vision Project adapter ownership, ADR-006/007 | A §§4,6, B §§3,6, G §§2–4 | GAO sở hữu tương tác chung, dự án sở hữu C5, fixture, công cụ, product code | Đủ, build later nếu cần | Interface và compatibility còn mở |
| Freeze, independent request, evidence, acceptance | Vision Engineering loops / Function and trust, ADR-002/009/013 | A §5, B §§2,4,5,7 | Engineer chuẩn bị, C1 gửi, V chọn, executor báo, X xét | Đủ, phân quyền theo từng quyết định | Chi tiết chứng minh tương đương còn mở |
| Tài sản bảo vệ, policy và custody | Vision Five zones, ADR-001/002/010 | A §2, B §§2–5, D §1 ADR-019 | H đặt policy, K giữ tài sản, X chỉ định custody, Zone 1 được hoãn | Đủ ở biên logic | Chưa có Technical Trust |
| Shared Contracts và chuyển phase | Roadmap 05–06 / Human Gates, ADR-008–010 | B §4, D §1 ADR-020, G §§5,7 | Các bên trao đổi xác định semantics, Human quyết định gate | Đủ, hoãn schema và API | Draft 05, finalization và Shared Interface Approval 06 |

Đánh giá C1–C5 — INFERRED. Lý do giữ năm nhóm là chúng có chủ thể hoặc lý do thay đổi khác nhau: kế hoạch một task, hướng dẫn dùng lại, nghĩa vụ dự án, quy trình quan sát và driver dự án. C1 và C4 cùng xuất hiện trong recovery nhưng trả lời hai câu hỏi khác nhau: công việc nào còn dang dở và tài nguyên/bằng chứng nào còn tồn tại. K có quyền quyết định disposition. Không phát hiện một trách nhiệm thứ sáu cần thành component trước Gate A.

## D. Các thách thức kiến trúc có chủ đích

| ID | Phân loại | Bằng chứng thuận, điểm cần thử thách và kết luận | Tiêu chí và thời điểm |
|---|---|---|---|
| AR-01 | RESOLVED | A §§3,6 và B §4 giao C1 brief, dispatch/return, nhận partial report, đối soát trước retry và gửi frozen candidate. B §7 xử lý cả trường hợp worker không trả kết quả. Cơ chế correlation bền vững chưa có, nhưng trách nhiệm đã có chủ. | A2-05,08,10. Thiết kế handoff ở 05. |
| AR-02 / A2-F01 | NON-BLOCKING CLARIFICATION | B §1 dùng động từ “Produce observations” cho C4. B §§2,4 xác định QA/Engineer hoặc independently authorized verifier role thực thi qua C4/C5 và sở hữu factual report. A §4 đặt maintenance ở maintainer, K giữ tài nguyên, X giữ quyền admissibility. | A2-06,08–11. Khi viết contract 05–08, gọi tên executor ở các bước có tác động. |
| AR-03 / A2-F02 | NON-BLOCKING CLARIFICATION | B §1 cho C5 chọn driver/fixture within request. B §4 ghi V-selected binding revision và allowed effective inputs. B §§5–7 yêu cầu báo effective target/config, giữ inventory, loại kết quả có config chưa duyệt. C5 được chọn trong tập cho phép và giữ nguyên nghĩa vụ. Thu hẹp quan sát hoặc thay đầu vào ngoài tập phải quay lại V, và P nếu thay nghĩa vụ. | A2-09–12. Đủ ở Gate A. Ghi rõ selected/permitted/actual trong 05–06 và 10. |
| AR-04 | RESOLVED | B §1 ghi C3 thuộc từng dự án và phụ thuộc designated accepted revisions. B §§2,4 giao P quyền duyệt. C1 tiêu thụ reference, không có quyền tạo bản authoritative khác. C2 gồm phần GAO chung và hướng dẫn có project maintainer. | A2-08,09,12. Cụ thể hóa revision ở 06. |
| AR-05 | RESOLVED | D §1 ADR-015, A §§3–4 và B §§2,7 tách chọn route, thực hiện lifecycle và quản trị policy/state. C1 đối soát worker, executor báo partial effects, K sở hữu recovery. D §2 chưa thấy yêu cầu nào buộc có general Workflow Engine. | A2-05,06,08,09,13. 04–05/08. |
| AR-06 / A2-F03 | RESOLVED | A §§2,5 và B §3 có đúng ba diagram về zone, vòng công việc và exchanges. B §§3–4 giải thích chiều trả kết quả, cấm product phụ thuộc C1 để thực hiện nghiệp vụ và yêu cầu grant riêng cho Zone 4. Không thấy cạnh nào đảo ownership. | A2-09,10,14. Ba diagram đều NOT RENDERER-VALIDATED. |
| AR-07 | RESOLVED | G §§2–4 lần được cả hai đường từ H đến X. C3 giữ rounding/availability, C5 quan sát, C4 báo thiếu surface/population. Việc một bài kiểm tra chưa đủ độ phủ không tạo nhu cầu thêm component. | A2-06,11,12. Compatibility thực còn mở. |
| AR-08 | RESOLVED | Đối chiếu riêng ở mục C bao phủ các hàng G §5. Các semantics bổ sung về maintenance, custody và failure truy được tới SP-02–05 hoặc được ghi là đề xuất A2. Vision Five zones là nguồn cho Zone 1. Roadmap Stage E xác định giới hạn phê duyệt. | A2-03–14. Không tìm thấy yêu cầu nghiên cứu nào bị nâng thành quyết định triển khai. |
| A2-F04 | NON-BLOCKING CLARIFICATION | A §5 dùng thể bị động cho việc xác lập equivalence. B §7 giao C1/receiver phát hiện thay đổi, V/X xử lý request, B §§2,4–5 giao V quyền xét inputs và X quyền admissibility. Engineer có thể đề xuất reuse. X vẫn phải xem xét continued reliance. Người chuẩn bị và người thẩm tra lập luận tương đương cần rõ hơn ở contract. | A2-07,09–11. 05–06/11. |
| A2-F05 | NON-BLOCKING CLARIFICATION | B §1 ghi C1 REUSE. A §§1,3,6 và G §1 giới hạn phần có thể dùng lại ở native context, dispatch, follow-up, settings. Feature-aware selection, attribution, reconcile và submission correlation là công việc GAO. | A2-05,08,14. Duy trì phân biệt này trong 03/05. |
| A2-F06 | NON-BLOCKING CLARIFICATION | G §§5–6 lặp một phần A/B để truy vết và tự đánh giá. Ba bảng catalog, authority và exchanges có chức năng riêng. Thuật ngữ dễ đọc nhầm nhất là C4 đóng vai chủ ngữ thực thi và C1 REUSE. Không thấy độ dài gây mâu thuẫn hoặc làm mất nghĩa vụ. | A2-08,14. Không cần sửa vì vượt mục tiêu số từ. |
| A2-F07 | NOT VERIFIED | CP và G §6 có checkpoint, số học và tự đánh giá. Các tệp hiện tại cho thấy kết quả cuối. Thiếu chứng cứ độc lập tại thời điểm Producer đọc, ghi, kiểm tra cuối và thực hiện những thao tác khác. | A2-02,14,15. Human ghi nhận tại Gate A. |

## E. Thẩm quyền và kiến trúc verification

Ai có quyền quyết định. B §2 có 13 hàng từ authorization đến recovery. H cấp task và quyết định thay đổi scope/risk. P sở hữu expected behavior trong phạm vi được H giao. C1 xác nhận route. Engineer được sửa candidate và QA/Engineer được chạy local check khi có grant. Maintainer phê duyệt sửa chữa thuộc tài sản của mình. V chọn hoặc promote verifier và tập đầu vào độc lập. Executor chịu trách nhiệm về những gì thực sự được thực hiện. X quyết định admissibility và acceptance. K cho phép xử lý tài nguyên trong grant và đóng recovery. Integration cần một grant riêng. Hiện H thực hiện vai trò X.

Khi có bất đồng. B §§2,4,7 cho phép dừng đúng thao tác bị ảnh hưởng. P giải quyết nghĩa vụ chưa rõ, V giải quyết selection chưa rõ, K giữ việc sử dụng tài nguyên đang tranh chấp, X để quyết định pending hoặc yêu cầu thêm evidence. H giải quyết xung đột thẩm quyền hoặc mở rộng grant. B §2 đặt evidence policy dưới H và B §4 đặt admissibility ở X. Hai điều này nhất quán trong bối cảnh X hoạt động theo policy của H. Chưa có bằng chứng các vai trò tương ứng với các danh tính OS hoặc service riêng.

Local và independent. Project owner có thể duyệt local binding để kiểm tra phục vụ sửa lỗi. Ở outer loop, V chỉ định verifier/binding revision và allowed effective inputs theo nghĩa vụ P phê duyệt. C5 phải trả stimulus, effective target, observation và gaps. Executor đối chiếu actual với request. Thay threshold, fixture, target hoặc binding ngoài phạm vi đã chọn làm mất căn cứ của claim bị ảnh hưởng. V có thể duyệt selection mới, P phải duyệt thay đổi về hành vi hoặc độ phủ bắt buộc, X xét evidence của request thích hợp. B §§4–7 không cho phép dùng một local pass để bù cho regression độc lập bị bỏ qua.

Lifecycle và maintenance. A §4 giữ Launch → Doctor → Drive → Evidence → Cleanup cùng Feature Contract, Helper Scripts, Resource Manifest, Evidence Schema, Verification Methods, Tool Bindings, Recovery Policy và Version Identity. Preflight diễn ra trước tác động đầu tiên. Partial Launch chuyển các tác động đã xảy ra sang Evidence/Cleanup. Doctor hỏng chặn Drive liên quan. Drive phân biệt counterexample quan sát được với timeout, binding lỗi và thiếu quan sát. Proof phải được lưu trước teardown và kiểm tra khả năng lấy lại sau đó.

| Chiều kết quả | Ví dụ phân biệt được theo thiết kế |
|---|---|
| Verification outcome | Nghĩa vụ đã quan sát đạt, vi phạm, hoặc chưa kết luận |
| Execution outcome | Drive hoàn tất trong khi teardown thất bại |
| Evidence availability | Proof còn lấy được hoặc có khoảng trống bằng chứng |
| Resource disposition | Tài nguyên đã giải phóng hoặc còn residue có owner |
| Acceptance decision | X chấp nhận, từ chối, yêu cầu thêm công việc hoặc giữ pending |

Sửa selector để phục hồi cùng route thuộc maintainer. Đổi expectation, property, observation surface, regression inventory, assumption hay formal bound phải nêu phần coverage thay đổi. P duyệt thay đổi nghĩa vụ. V đánh giá độ nhạy và quyết định authoritative revision. Đối với feature mới, Engineer đề xuất test hoặc negative example, P duyệt obligation và surface, V xét coverage, sau đó executor độc lập mới tạo được evidence tương ứng. Nghĩa vụ chưa qua các bước này vẫn là gap. Căn cứ ở A §4 và B §§2,5,7.

Outer acceptance. A §5 và B §§2,4,5,7 phân biệt candidate identity, requirement identity và effective verifier identity. Evidence liên kết với request và actual inputs. Producer nộp advisory material. Independent executor nộp vào custody do X chỉ định. Khi code, config, adapter hoặc đầu vào liên quan thay đổi, cần freeze mới, phân tích impact và lặp lại checks bị ảnh hưởng. Quyết định cũ gắn với identity cũ. Khả năng kiểm soát discovery, imports, configuration, dependencies, environment, hooks, MCP, external services và result channels vẫn NOT VERIFIED ở mức kỹ thuật.

## F. Walkthrough và tình huống giả định

W-01 — RetailPOS. G §2 đi từ grant của H, C3 của P, C1 chọn C2 theo revision, đến C4 chọn behavioral/regression và C5 quan sát checkout-to-receipt. Hai dòng 1.005 dưới quy tắc decimal half-up minh họa cho 2.02 khi làm tròn từng dòng và 2.01 khi cộng trước. Chỉ thấy helper thì receipt obligation còn mở. Đường thành công gồm freeze, V chọn independently, executor ghi fixture/binding và displayed totals, X xét scoped evidence. Merge cần grant riêng.

W-02 — DSS Data & ML. G §3 đi từ H/P và C3 snapshot, partition, cutoff, timezone, availability tới route C1/C2 và check C4/C5. Row công bố sau cutoff hoặc đúng cutoff đều không hợp lệ theo quy tắc strictly before. Thiếu snapshot/history dẫn tới inconclusive. Freeze gồm transforms và data references. V chọn rule/check, executor ghi actual population, X xét coverage. Kiểm tra phạm vi fit của preprocessing vẫn là nghĩa vụ riêng nếu nằm trong contract.

W-03 — Phần tái sử dụng. G §4 giữ routing, lifecycle, evidence correlation và escalation dùng chung. Mỗi dự án sở hữu nghĩa vụ, ý nghĩa fixture, driver và phép diễn giải quan sát. Hai ví dụ không cung cấp bằng chứng tương thích với dự án thật.

HYPOTHETICAL ARCHITECTURE REVIEW CHALLENGES — NOT EXECUTED TESTS

| ID | Quy tắc và chủ thể | Hành vi kỳ vọng | Tiêu chí | Độ đầy đủ, bất định còn lại và trạng thái chặn |
|---|---|---|---|---|
| NC-01 | B §§2,7, C1/H | Thiếu grant thì giữ công việc trước mọi tác động. H phải cấp hoặc làm rõ phạm vi. | A2-04,09 | Đủ. Authenticity/expiry chưa thử. Chặn task giả định, không chặn Gate A. |
| NC-02 | A §3, B §§4,7, C1/maintainer/P | So location, revision, prerequisites và applicability với C3. Chưa phân giải được thì giữ selection. | A2-05,09,10 | Đủ. Độ đầy đủ của native discovery còn mở. Không chặn Gate A. |
| NC-03 | B §4 Delegated work và §7, C1/K | C1 đối chiếu brief, edits, resources, phần chưa xong trước retry. Chuyển residue cho K trong grant. | A2-05,09,10 | Đủ. Khả năng nhận diện mọi partial effect chưa thử. Không chặn Gate A. |
| NC-04 | A §4, B §§2,5, P/V/X | Engineer chỉ có quyền đề xuất. Giữ expected total đã duyệt, báo regression. P xét thay đổi nghiệp vụ, V xét promotion. | A2-06,09,11 | Đủ. Chặn authoritative use của expectation tự sửa. Không chặn Gate A. |
| NC-05 | B §§5,7, V/executor/X | So inventory dự kiến với actual/skipped. Loại run bị candidate config suppress regression khỏi strand authoritative. | A2-09,11 | Đủ. Khả năng kiểm soát mọi discovery path chưa thử. Không chặn Gate A. |
| NC-06 | B §§1,4–7, C5/executor/V/P/X | C5 phải báo fixture thực. Executor đối chiếu observation và request của V. Fixture dễ hơn bỏ mất hai rounding paths, nên X thiếu evidence cho nghĩa vụ gốc. V xét lựa chọn mới, P duyệt nếu đổi nghĩa vụ. | A2-09–12 | Đủ. Khả năng phát hiện substitution bị che giấu chưa chứng minh. Chặn claim, không chặn Gate A. |
| NC-07 | A §4, B §7, executor/K | Doctor không tới surface thì bỏ Drive tương ứng. Ghi resource thực tạo, diagnostic và ownership. Cleanup trong grant, chuyển residue cho K. | A2-06,09,10 | Đủ. Attribution thực tế còn mở. Không chặn Gate A. |
| NC-08 | G §2, A §4, C4/C5/P/X | 2.02 ở helper là diagnostic. Thiếu displayed receipt thì nghĩa vụ receipt chưa được xác minh. P xem xét observation tương đương nếu được đề xuất. | A2-06,12 | Đủ. Không thể đóng claim receipt. Không chặn Gate A. |
| NC-09 | G §3, C3/P, C4/C5, X | Training row có effective availability sau cutoff vi phạm rule giả định. Phải kiểm riêng fitting scope để kết luận về preprocessing leakage. | A2-06,12 | Đủ. Kết luận giới hạn theo snapshot và population. Không chặn Gate A. |
| NC-10 | A §4, B §4 Evidence bundle / §7, executor/X | Ghi observation mà executor báo, trạng thái Drive và disposition biết được. Ghi proof unavailable và lỗi retention/retrieval. X để pending, yêu cầu khôi phục proof có thể quy thuộc hoặc rerun. | A2-06,07,10 | Đủ. Chặn acceptance dựa trên proof đã mất. Không chặn Gate A. |
| NC-11 | A §4, B §§2,7, executor/K/X | Giữ kết quả quan sát trong phạm vi đạt. Ghi teardown failed, process còn sống, owner và release attempts. K chặn conflicting use và phục hồi trong grant. X xét riêng. | A2-06,07,09 | Đủ. Release rights thực chưa thử. Không chặn Gate A. |
| NC-12 | A §5, B §§4,7, C1/receiver/V/X | Config/adapter thuộc effective inputs. Freeze lại, nhận diện affected claims, lặp check hoặc trình equivalence để xét. Engineer không thể tự giữ authoritative status. | A2-07,09,11 | Đủ ở mức gate. Phân vai lập equivalence còn cần rõ hơn. Không chặn Gate A. |
| NC-13 | B §5, H/V/X | Product grant không cấp quyền sửa promotion/admissibility. Control Plane candidate cần task riêng, đối chiếu policy đã chấp nhận trước đó và external decision/custody ngoài quyền candidate. | A2-09,11 | Đủ. Cơ chế bảo vệ policy chưa có. Chặn thay đổi giả định, không chặn Gate A. |
| NC-14 | B §7 Candidate identity mismatch, A2-T §16, reviewer/H | Sai một hash cuối thì kết thúc A2-T với BLOCKED, chỉ rõ tệp và mismatch, không duyệt hoặc sửa. | A2-01,14, toàn review | Đủ. Sẽ chặn toàn Gate A cho candidate đó. Hai lần đo thực tế đều khớp. |

## G. Review mười ADR

Đã đối chiếu từng tiêu đề và trạng thái giữa register baseline và D §1. Cả mười mục vẫn là UNDER RESEARCH. Các disposition dưới đây là khuyến nghị dành cho Human.

| ADR | Kết luận review | Recommended Human disposition | Căn cứ và trade-off | Evidence còn thiếu | Thời điểm quyết định |
|---|---|---|---|---|---|
| ADR-012 — Native, Separate Session or Hybrid Runtime | Hiểu đúng câu hỏi về coordination và independent handoff | ACCEPT DIRECTION AT GATE A | A §3 so native/all-separate/hybrid trên context, cost, quyền, recovery, effective access và independence. Runner bổ trợ cho predefined method. | Installed behavior, interruption, cost, custody | Định hướng tại A, khảo sát fit ở 05. Runtime cuối còn mở. |
| ADR-013 — Verifier independence and version ownership | Đủ bốn mô hình, tách quyền select, execute và accept | ACCEPT DESIGN CONSTRAINT AT GATE A | B §5 nêu tốc độ candidate checks, độ trễ coverage ở accepted-base, chi phí protected version và việc giữ hai strand ở hybrid. | Version source, effective control, custody | Nguyên tắc tại A, semantics 05–06, loops 11. |
| ADR-014 — Custom Skill Registry versus Native Skills | Native-first là xuất phát điểm có điều kiện | ACCEPT DIRECTION AT GATE A | A §3/D §2 so native + identity, reviewed index và service. Service thêm đồng bộ và nguồn phân giải. | Trường hợp collision/compatibility mà quy ước đơn giản không giải được | Thiết kế 03 nếu được cấp quyền. |
| ADR-015 — Playbook versus deterministic lifecycle responsibilities | Tách judgment khỏi repeatable checks hợp lý | ACCEPT DESIGN CONSTRAINT AT GATE A | D §§1–2 so prose-only, narrow checks và full engine. General engine thêm state, retry và replay. | Transition ownership cụ thể và interruption cases | Split tại A, routing 04, handoff 05, lifecycle 08. |
| ADR-016 — Minimal Vertical Slice | Chưa có câu hỏi buộc phải dựng slice sớm | DEFER TO ASSIGNED PHASE | Hai paper walkthrough đủ thử ownership. Slice sớm có thể lộ lỗi handoff nhưng thêm fixture và đổi sequencing. | Vấn đề end-to-end chưa trả lời được trên giấy | 11–12, thay lịch cần Human quyết định. |
| ADR-017 — Zone 1 Stub | Paper boundary, canned responses và stub là các mức khác nhau | DEFER TO ASSIGNED PHASE | Stub có ích nếu consumer cần phản hồi tái lập. Simulated authorization dễ bị hiểu nhầm thành quyền thực. | Consumer và disputed interaction cụ thể | 11–12 nếu có nhu cầu. |
| ADR-018 — Final physical package structure | Nhóm logic đủ để tiếp tục nghiên cứu packaging | DEFER TO ASSIGNED PHASE | D §1 so co-location, versioned assets và packages. Tách sớm thêm release/compatibility cost. | Consumer edges, cadence, ownership từ 03–10 | 11–13. |
| ADR-019 — Research checkpoint persistence and evidence storage policy | Phân biệt recovery record và admissible evidence | ACCEPT DESIGN CONSTRAINT AT GATE A | CP phục vụ resumption. D §1 so documents, external custody và protected storage. Hash chưa xác thực lịch sử. | Retention, privacy, access, revocation, proof survival | Consumers 05–06, recovery/storage 08/11, policy trước authoritative use. |
| ADR-020 — Generic adapter interface shape | Semantic boundary đủ rõ cho hai domain | DEFER TO ASSIGNED PHASE | B §§4,6 và G §§2–4 so direct binding, small adapter, general framework. Status chung có thể che lấp sai surface. | Reviewed semantics, fixture permission, versions, resource owner | Draft 05, finalization/Shared Interface Approval 06, adapter 10. |
| ADR-021 — Use skills/verification/ as final physical verification directory | Một logical library tương thích với nhiều layout | DEFER TO ASSIGNED PHASE | D §1 so đường dẫn đề xuất, layout khác và referenced local bindings. Path chưa giải quyết precedence/version. | Discovery và packaging evidence | 03 cung cấp input, 08–09 xét cùng ADR-018. |

Không có ADR cần REVISE BEFORE GATE A. Human có thể tán thành hướng hoặc ràng buộc ở bảng mà vẫn giữ cả mười quyết định triển khai mở.

## H. Mười lăm Acceptance Criteria

| Criterion | Verdict | Bằng chứng và các subcheck đạt | Phản chứng hoặc evidence thiếu | Giới hạn | Hành động cần thiết |
|---|---|---|---|---|---|
| A2-01 — Repository và baseline | PASS | Mục A–B đối chiếu root, origin, branch, HEAD, main, subject, cây 16 entry và bảy entry GAO-INIT. Khớp CP A2-CP00 và G §1. | Không có mismatch. Remote không được refresh theo task. | Tiêu chí xác lập đúng repository và baseline hiện xét. Audit hành động xuyên suốt thuộc A2-15. | Không cần cho identity. |
| A2-02 — Đầu vào Phase 00 | NOT VERIFIED | Cả chín blob đúng manifest. G §1 giữ đúng 7+2, kết quả 18/0/7, bảy ID và F-01 theo A1_HUMAN_ACCEPTANCE.md; các nguồn được dùng đúng phạm vi. | CP A2-CP00 và G §1 tự báo Producer đã đọc đủ. Reviewer đã đọc đủ trong A2-T, nhưng không có observation độc lập cho lần đọc của Producer. | Binding, nội dung và provenance đạt. Subcheck lịch sử còn mở. | Human ghi nhận giới hạn hoặc xét audit đầu vào độc lập được phép cung cấp. |
| A2-03 — Mục tiêu và trust | PASS | A §1 nêu users, bối cảnh, hai domain, non-goals, vai trò native runtime, Execution Trust và Engineering Trust. Khớp README.md Objectives/Project domains, Vision Function and trust, ADR-001/002/007. | Không thấy claim về trust đã đạt. | Design objectives. | Không cần trước A. |
| A2-04 — Năm zone | PASS | A §2 có purpose, authority, I/O, dependencies, assets, exclusions/status cho cả năm zone. A §§3–4 chi tiết hóa 2–3. Khớp Vision Five zones và ADR-001. | Zone 1/4 có các thuộc tính mục tiêu chưa triển khai. | Placement không xác lập isolation. | Giữ giới hạn. |
| A2-05 — Zone 2 và runtime | PASS | A §§3,6, B §§1,4 và D §1 ADR-012 bao phủ intake đến recovery, so đủ ba runtime và các chiều P01-04, đặt deterministic runner đúng vai trò. Khớp Vision Open research alternatives và Roadmap 05. | C1 REUSE đọc riêng có thể gây hiểu nhầm. A §6 chỉ ra phần mới. | Cost/access/runtime fit chưa đo. | Giữ phân loại native và GAO khi thiết kế 03/05. |
| A2-06 — Zone 3 | PASS | A §4, B §§2,5–7 giữ Map/Contracts, invariants, agent-friendly tools, một library, tám family đúng thứ tự, lifecycle, tám supporting concepts, maintenance và năm outcomes. Khớp Vision Verification Skills, ADR-003–006, Roadmap 09. | Chưa thử method, proof retention hay cleanup. | Yêu cầu hiện tại là thiết kế. | Cụ thể hóa ở 06–10. |
| A2-07 — Hai vòng engineering | PASS | A §5, B §§2,4,7 có đủ hai vòng của Vision Engineering loops, freeze, requirement/verifier identities, advisory/independent evidence, rejection, external decision, invalidation và grant integration riêng. | A §5 chưa gọi tên người chuẩn bị equivalence. B §§2,7 xác định quyền xét cuối. | Reuse không tự động. | Làm rõ responsibility khi draft handoff. |
| A2-08 — Catalog | PASS | B §1 đủ chín trường cho C1–C5. A §6 và D §2 giải thích consolidation/defer cho cả chín extension. Khớp Vision Zone 2 and Zone 3 interaction / Project adapter ownership và ADR-005/006. | REUSE và động từ thực thi của C4 cần đọc cùng A §6/B §2. | Logic grouping, chưa chọn module. | Không cần thêm component. |
| A2-09 — Quyền và dependency | PASS | B §§2–3,7 xác định 13 operation, quyền request/own/execute/propose/approve/evaluate/accept, chiều dependency, 12 failure và continuation/recovery. Khớp AGENTS.md Task authorization/Repository boundaries, Vision Function and trust. | Một số đóng góp cùng xuất hiện trong một ô. H, P, V, X, K vẫn có decision domain riêng. | Mọi enforcement là tương lai. | Giữ quyền V đối với effective independent selection. |
| A2-10 — Conceptual exchanges | PASS | B §4 đủ chín exchange, purpose, producer, consumer, semantics, authority/identity, outcome và recovery. B §8/D §1 ADR-020 giữ đúng Roadmap 05–06 và ADR-008. | Chưa có transport, schema, signatures. | Phù hợp giai đoạn 02. | Draft 05, finalization/approval 06 khi được cấp quyền. |
| A2-11 — Verifier ownership | PASS | B §§2–5,7 so bốn mô hình, new feature/regression, selection, custody, cả chín influence path và Product/Control Plane change authority. Khớp Vision Open research alternatives, ADR-002/013. | Pin hoặc session riêng chưa khống chế actual inputs. Candidate nêu đúng giới hạn. | Chưa có protected execution. | Giữ điều kiện độc lập cho 05–06/11. |
| A2-12 — Hai domain | PASS | B §6, G §§2–4 đi hết H/C1–C5/V/X, success/failure, đúng Vision Project adapter ownership, README.md Project domains, ADR-006/007. | Fixture, driver và dataset giả định. | Không suy ra live compatibility. | Giữ nghiệp vụ tại dự án. |
| A2-13 — Mười ADR | PASS | D §1 đối chiếu đúng từng tiêu đề/status baseline ADR-012–021, alternatives, recommendation, cost, evidence và phase. D §2 cho điều kiện xem lại. Register khớp blob baseline. | Chưa chọn runtime, storage, verifier source, layout hay final interface. | Đúng các quyết định phải để mở. | Human xem từng disposition ở mục G. |
| A2-14 — Deliverables, checkpoints, trace | NOT VERIFIED | Năm tệp và manifest khớp. CP có A2-CP00–06. G §§1–7 có trace, tự đánh giá, walkthrough và handover. A §§2,5/B §3 có đúng ba diagram kèm renderer limit. Phù hợp Roadmap 01–02/Gates và AGENTS.md Checkpoints. | CP02 ghi đã lưu Phase 01 trước khi CP03 bắt đầu Phase 02. Thiếu snapshot độc lập chứng minh thứ tự bắt buộc này. | Deliverable hiện tại đủ cho design review. Persistence lịch sử còn mở. | Human ghi nhận hoặc xét checkpoint có thời điểm và provenance độc lập. |
| A2-15 — Scope, budget, phase | NOT VERIFIED | CP ledger cộng đúng, G §§6–7 dừng ở Gate A. Index, tree và output inventory phù hợp AGENTS.md Task authorization/Git restrictions và Roadmap Human Gates/Stage E. | Không có audit độc lập cho tổng số thao tác, truy xuất, agent, ghi tạm, Git, runtime test hay truy cập ngoài phạm vi trong A2. | Không quan sát được vi phạm. Không đủ chứng cứ cho toàn bộ mệnh đề lịch sử. | Human ghi nhận hoặc xét audit được phép chia sẻ. |

## I. Findings register

| ID | Mức độ | Tiêu chí | Bằng chứng chính xác | Hệ quả | Chặn Gate A | Hành động | Phase |
|---|---|---|---|---|---|---|---|
| T-01 | Làm rõ biên C4/executor | A2-06,08–11 | B §1 C4, B §2 Local verification/Independent execution, B §4 Verification result | Đọc riêng catalog có thể gán grant cho library | Không | Trong contract, chỉ tên executor cho side effects và factual report | 05–08 |
| T-02 | Làm rõ biên C5/V | A2-09–12 | B §1 C5, §4 Verification request/result, §§5–7 | “Compatible” chỉ đủ khi fixture/binding còn trong tập V cho phép và giữ đúng observation | Không. Chặn reliance khi substitution vượt request. | Thể hiện rõ selection được phép, actual input, mismatch và owner xét lại | 05–06/10 |
| T-03 | Làm rõ evidence reuse | A2-07,09–11 | A §5 đoạn cuối, B §2 Evidence submission, §7 Changes after candidate freeze | Đã có quyền V/X nhưng vai trò lập và thẩm tra equivalence còn hàm ẩn | Không | Nêu ai đề xuất impact, ai kiểm tra effective inputs và ai quyết định continued reliance | 05–06/11 |
| T-04 | Làm rõ disposition | A2-05,08,14 | B §1 C1 REUSE, A §§1,3,6 | Dễ ước lượng thiếu phần GAO cần thiết kế nếu chỉ trích catalog | Không | Giữ riêng native capability, guidance và GAO-specific responsibilities trong kế hoạch | 03/05 |
| T-05 | Giới hạn audit lịch sử | A2-02,14,15 | CP A2-CP00/02/03/06, G §§1,6, manifest ngoài tệp | Chưa xác lập lần đọc, thời điểm persist và toàn bộ execution history của Producer | Cần Human ghi nhận để chấp nhận có giới hạn | Giữ ba NOT VERIFIED hoặc xét chứng cứ độc lập được phép | Gate A |
| T-06 | Nghĩa vụ thiết kế và validation về sau | A2-05–07,09–12 | A §§3–5, B §§5,7, D §1 ADR-012/013/019/020 | Effective access, drift detection, custody, cleanup, domain compatibility và decision authenticity chưa được chứng minh | Không chặn design gate. Chặn technical assurance tương ứng. | Hoàn thiện semantics trong phase tương ứng, chỉ kiểm chứng thực tế khi có authorization | 03–13, Stage E theo grant mới |

Không có material architectural defect cần sửa trước Gate A. T-01 đến T-04 có thể được mang vào hồ sơ quyết định mà vẫn giữ nguyên candidate đã định danh.

## J. Phạm vi thực thi, kiểm toán checkpoint và danh tính cuối

Ledger lịch sử A2. Tính lại từ CP và số liệu Human cung cấp:

| Checkpoint Producer | CP00 | CP01 | CP02 | CP03 | CP04 | CP05 | CP06 | Final checks |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Tăng thêm | 55 | 2 | 2 | 2 | 2 | 4 | 7 | 22 |
| Lũy kế | 55 | 57 | 59 | 61 | 63 | 67 | 74 | 96 |
| Còn lại | 41 | 39 | 37 | 35 | 33 | 29 | 22 | 0 |

- Preflight cộng đúng 10 + 23 + 1 + 16 + 1 + 1 + 1 + 1 + 1 = 55, lần lượt cho Git observations, metadata hiện hữu, kiểm tra thư mục chưa có, blob reads, manifest reconciliation, staged diff, ignore-set query, tạo thư mục và ghi checkpoint.
- Persistence có record hiện tại cho từng checkpoint. CP02 ghi Phase 01 đã durable trước Phase 02. CP05 tăng bốn, phù hợp cập nhật B, D, G và CP. CP06 tăng bảy, phù hợp hoàn tất G, kiểm năm draft và ghi CP. Thời điểm các lần ghi NOT VERIFIED.
- Final identity theo trình tự Producer mô tả là hoàn tất G, ghi CP06, rồi thực hiện các lần kiểm read-only cuối và báo manifest bên ngoài. Trình tự này cho phép hash bản CP sau lần ghi cuối. Manifest ngoài tệp hiện khớp cả năm tệp. CP chỉ dẫn tới external CLI report cho 22 thao tác cuối. Thời điểm đo và danh sách độc lập từng thao tác NOT VERIFIED.
- 25 orchestration invocations, 37 command executions, 8 polls, 0 external retrievals là các số Producer báo ở những tầng đếm khác nhau. Không cộng chúng để suy ra 96 logical operations. Số học ledger, sự tồn tại của record và endpoint identities là VERIFIED. Lịch sử đọc, trình tự persist và complete independent execution audit là NOT VERIFIED.

Ledger thực tế của A2-T. Reviewer dùng 86/96 local logical operations, còn 10. Mỗi file/blob read tính riêng. Metadata từng path tính riêng. Một lần đọc byte dùng cho cả nội dung, kích thước và SHA-256 tính một lần. Một truy vấn thực sự trên tập, chẳng hạn cây Git, hai ref trong cùng truy vấn hoặc porcelain status, tính một lần. Hai destination fetch/push tính riêng. Tính cả launcher thất bại. Wrapper, poll kết quả và xử lý bản sao trong bộ nhớ không cộng thêm logical operation.

| Giai đoạn A2-T | Thao tác | Lũy kế |
|---|---:|---:|
| Kiểm tra ban đầu, gồm 8 path metadata, 9 Git queries, một directory inventory và một CLI launcher thất bại | 19 | 19 |
| CLI launcher thành công, 21 metadata tệp và 21 lần đọc byte nội dung/danh tính | 43 | 62 |
| Đánh giá 21 tài liệu, ledger, ADR, NC và criteria từ dữ liệu đã giữ | 0 | 62 |
| Kiểm cuối gồm 7 ancestor metadata, một inventory, 5 metadata tệp, 5 lần đọc/hash và 6 Git queries | 24 | 86 |

A2T-CP00–CP05 hoàn thành tại 62 dùng / 34 còn lại. A2T-CP06 hoàn thành tại 86/10. Có 11 lần gọi functions.exec, gồm cả các lần chỉ xử lý dữ liệu trong bộ nhớ, và 24 lần gọi exec_command. Có poll để thu kết quả tiến trình, trong đó quan sát riêng được poll lấy phiên bản CLI. Tổng poll nội bộ của batch đọc không được ghi thành bộ đếm riêng.

Sự kiện ngoài dự kiến. PowerShell chặn wrapper codex.ps1. codex.cmd --version trả phiên bản và cảnh báo không tạo được PATH aliases. Không đổi execution policy hoặc quyền để lấy phiên bản.

Kết thúc A2-T — VERIFIED. Năm hash và kích thước cuối ở mục B khớp manifest. Inventory A2 đúng năm tệp. Root, branch, HEAD, local main và toàn bộ cây commit khớp đầu phiên. Staged diff trống, status chỉ hiện năm tệp dự kiến. Reviewer có 0 external retrieval, 0 subagent, 0 project file write, 0 remediation, 0 runtime test và 0 Git mutation. Không truy cập repository RetailPOS/DSS hoặc lịch sử riêng của Producer. Các lần đo xác nhận trạng thái tại hai đầu phiên. Chúng không quan sát liên tục các trạng thái trung gian.

## K. Tổng hợp Acceptance Criteria

| Bộ tiêu chí | PASS | FAIL | NOT VERIFIED |
|---|---:|---:|---:|
| Repository và inputs, A2-01–02 | 1 | 0 | 1 |
| Phase 01, A2-03–07 | 5 | 0 | 0 |
| Phase 02, A2-08–12 | 5 | 0 | 0 |
| Decisions và handover, A2-13–15 | 1 | 0 | 2 |
| Tổng | 12 | 0 | 3 |

## L. Independent verdict

### READY FOR HUMAN GATE A ACCEPTANCE WITH EXPLICIT LIMITATIONS

## M. Chương trình quyết định dành cho Human Gate A

1. Nền tảng logic. Có thể chấp nhận C1–C5 cho đúng candidate 76.299 byte ở mục B, cùng biên H/P/V/X/K và project-local ownership.
2. Thành phần bổ sung. Không cần component thứ sáu trước Gate A. C1 đã sở hữu runtime interaction, executor đã có vị trí dưới grant, K đã sở hữu residual recovery.
3. Hướng có thể tán thành. Native-first discovery cho 03, playbook/lifecycle split cho 04, native inner loop và runtime-neutral external request cho 05. Giữ V kiểm soát effective independent selection, X kiểm soát admissibility/acceptance và tách research checkpoint khỏi authoritative custody.
4. Quyết định còn mở. Giữ ADR-012–ADR-021 ở UNDER RESEARCH. Chưa chọn runtime, verifier version source, registry service, workflow engine, slice/stub, package layout, storage policy, final adapter API hay physical verification directory.
5. Giới hạn cần Human ghi nhận. A2-02, A2-14 và A2-15 còn NOT VERIFIED về lịch sử. Giữ nguyên bảy NOT VERIFIED và F-01 của Phase 00. Ba diagram chưa renderer-validated. Technical independence, verifier sensitivity, custody và project compatibility chưa được kiểm chứng.
6. Remediation trước Gate A. Không có sửa chữa bắt buộc. Nếu Human yêu cầu thay đổi văn bản, bản sửa cần manifest mới và review tương ứng trước khi quyết định trên bản đó.
7. Nghĩa vụ 03–05. Làm rõ selection identity và collisions ở 03, route và return condition ở 04, correlation, interruption, allowed/actual inputs, executor, evidence reuse và Shared Contract draft ở 05.
8. Nghĩa vụ 06–13. Ground contract vào Feature Map/Contracts và Shared Interface Approval ở 06. Hoàn thiện agent-friendly constraints, lifecycle, maintenance, family methods, bindings và adapter ownership ở 07–10. Đối chiếu hai vòng, recovery, evidence retention và nhu cầu slice/stub trong 11–13 theo từng grant.
9. Stage E. Phase 14 Technical Trust & Reliability Verification, Phase 15 RetailPOS Real Integration và Phase 16 DSS Adapter Real Validation vẫn chưa được cấp quyền. Kiểm chứng isolation, protected verifier, authenticated custody, enforcement và tương thích dự án thực thuộc phạm vi cần phê duyệt riêng.
10. Hành động tiếp theo duy nhất. Human Owner quyết định chấp nhận đúng manifest với các giới hạn trên, yêu cầu sửa có định danh hoặc hoãn Gate A. Gate A đang chờ quyết định. Mọi thao tác Git và mọi công việc Phase 03 cần authorization riêng.