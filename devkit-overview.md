# vnr-scc-dev-kit

> **VNR Plugin** — Plugin hỗ trợ quy trình phát triển phần mềm của VNR.

Plugin chạy trên harness Claude Code / agent, cung cấp một pipeline phát triển đầy đủ — từ đặc tả tính năng đến triển khai, kiểm thử, review và xuất báo cáo cuối cùng. Plugin điều phối một đội agent chuyên biệt qua các workflow có cấu trúc, từng bước.

---

## Bắt Đầu Nhanh

1. **Chuẩn bị** — copy `templates/.env.example` thành `<project-root>/.env` và khai báo `VNR_KB_DIR` / `VNR_SPECIFY_DIR`. Đảm bảo đã có BA PBI file tại `.specify/<VNR_SPECIFY_DIR>/<PBI-ID>/spec.md` (nếu BA chưa giao, tạo stub bằng `/vnr-scc-specify "<mô tả>"`).

2. **Chạy pipeline** — một lệnh duy nhất, từ spec đến code hoàn chỉnh:
   ```
   /vnr-scc-auto-pipeline <spec-path-relative>
   ```

3. **Điều gì xảy ra** — B0 đến B8 chạy tự động từ đầu đến cuối. Bạn chỉ cần duyệt **đúng 1 lần**, tại B2 (Plan Review); mọi bước trước và sau đó chạy liên tục không dừng — trong đó có 2 điểm chạy **song song** ngầm bên dưới (xem [Chạy song song ở đâu](#chạy-song-song-ở-đâu) bên dưới).

4. **Kết quả nằm ở đâu**:
   - Code → `src/FrontEnd/frontend/`
   - Báo cáo → `.specify/<VNR_SPECIFY_DIR>/<PBI-ID>/result/daily-report.md` (tóm tắt EM), `final-report.md` + `user-guide.md` (tài liệu người dùng cuối)

5. Muốn chạy từng bước riêng lẻ thay vì cả pipeline? Mỗi bước cũng là một skill độc lập — xem [Skills (Lệnh sử dụng)](#skills-lệnh-sử-dụng).

---

## Tính năng cung cấp

| Lĩnh vực | Nội dung |
|---|---|
| **Đặc tả** | Tạo và kiểm tra chất lượng đặc tả tính năng kèm checklist |
| **Lập kế hoạch** | Kế hoạch triển khai theo kiến trúc, data model và API contracts |
| **Phân rã task** | Danh sách task có thứ tự, phân tách phụ thuộc, tổ chức theo PBI và phase |
| **Triển khai** | Thực thi code từng phase dựa trên tasks.md |
| **Kiểm thử** | Unit test + kiểm tra sẵn sàng release; fix bug từ testcase do `vnr-qckit` sinh (Mode 2) |
| **Code Review** | Review kiến trúc và bảo mật với kết quả PASS / PASS+WARN / FAIL |
| **Tài liệu** | Báo cáo tóm tắt EM 1 phút (`daily-report.md`, tự động ở B7), cộng thêm báo cáo kỹ thuật / user guide sinh tự động ở B7.5 bởi `vnr-scc-tech-writer` |
| **Cơ sở tri thức** | Đọc wiki/docs, đồng bộ LLM-wiki, và hook tự động load context wiki trước khi plan và implement |
| **Tự động hóa** | Pipeline đầy đủ: spec → plan → tasks → implement → test → review → report |
| **Tùy chỉnh** | Ghi đè skill và agent ở phạm vi project |

---

## Skills (Lệnh sử dụng)

| Skill | Lệnh | Mục đích |
|---|---|---|
| `vnr-scc-specify` | `/vnr-scc-specify` | **Fallback** — tạo stub PBI (`<PBI-ID>_*.md`) từ mô tả ngôn ngữ tự nhiên khi BA chưa giao file. Quy trình chuẩn: BA tạo PBI file và dev copy vào `specs/<PBI-ID>/`. |
| `vnr-scc-clarify` | `/vnr-scc-clarify` | Đặt tối đa 5 câu hỏi làm rõ các vùng chưa xác định trong spec |
| `vnr-scc-analyze` | `/vnr-scc-analyze` | Phân tích chéo các artifact (spec, plan, tasks) để tìm thiếu sót và mâu thuẫn |
| `vnr-scc-checklist` | `/vnr-scc-checklist` | Sinh checklist kiểm tra chất lượng đặc tả ("unit test cho spec") |
| `vnr-scc-plan` | `/vnr-scc-plan` | Tạo `plan.md`, `data-model.md` và `contracts/` từ đặc tả tính năng. **Có EM Readiness Checklist** — 7 điều kiện tối thiểu bắt buộc trước khi plan. |
| `vnr-scc-migration` | `/vnr-scc-migration` | Phân tích Data Dictionary trong spec, so sánh với DB hiện có, phân loại bảng (EXIST / NEED-ALTER / NEED-CREATE), sinh SQL migration script + ERD + migration log. **READ-ONLY** — Dev chạy SQL thủ công. |
| `vnr-scc-tasks` | `/vnr-scc-tasks` | Phân rã kế hoạch thành `tasks.md` có thứ tự và phụ thuộc rõ ràng |
| `vnr-scc-implement` | `/vnr-scc-implement` | Thực thi kế hoạch triển khai từng phase theo `tasks.md`; dispatch đến `vnr-scc-frontend-developer` cho task FE (dự án không có backend riêng — xem "Agents") |
| `vnr-scc-wiki` | `/vnr-scc-wiki` | Đọc và điều hướng `$KB_DIR/` (topic chung + trang feature) để lấy context nghiệp vụ / domain |
| `vnr-scc-wiki-sync` | `/vnr-scc-wiki-sync` | Global Sync mode: biên dịch `vnr-wiki/swe/raw/` thành topic file. Feature Wiki Sync mode: sinh trang wiki cho 1 feature (business flow / domain handling / database handling) từ spec dir — tự chạy 2 lần/feature: bản draft (`status: in-progress`) ngay sau B2 (plan approved), overwrite bằng bản final (`status: done`) tại B8 (sau report). Lần gọi final cũng cập nhật `implementation-registry.md` (module → model/function/component + Change Log append-only). Lần gọi trùng (cùng target status, source file không đổi) tự động bị skip — không đọc lại, không ghi đè |
| `vnr-scc-constitution` | `/vnr-scc-constitution` | Tạo hoặc cập nhật constitution dự án và đồng bộ template phụ thuộc |
| `vnr-scc-decision` | `/vnr-scc-decision` | Ghi lại quyết định kỹ thuật đã chốt vào `memory/decisions.md` — từ bảng Complexity Tracking trong plan.md (RAW mode, theo path hoặc tên feature), hoặc nhập tự do (FREE mode). Còn được **tự động** gọi (kèm checkpoint xác nhận) bởi `vnr-scc-plan` bước 4c và `vnr-scc-auto-pipeline` khi approve ở B2 |
| `vnr-scc-gap-check` | `/vnr-scc-gap-check` | So sánh spec PBI với source code hiện tại để phân loại EXIST / MISMATCH / MISSING trước khi plan |
| `vnr-scc-review` | `/vnr-scc-review` | Review toàn diện code theo 7 chiều (thiết kế, logic nghiệp vụ, tài liệu, maintainability, ảnh hưởng, sẵn sàng release, bảo mật) — trả về PASS / WARN / FAIL kèm bảng findings |
| `vnr-scc-fix-bug` | `/vnr-scc-fix-bug` | Fix bug từ `review-report.md` (chỉ kỹ thuật) hoặc từ testcase do `vnr-qckit` sinh (kỹ thuật + nghiệp vụ); ghi thêm vào `fix-report.md` |
| `vnr-scc-report` | `/vnr-scc-report` | Sinh báo cáo tóm tắt 1 phút cho EM: done/chưa done, bug còn mở, blocker, rủi ro |
| `vnr-scc-auto-pipeline` | `/vnr-scc-auto-pipeline` | Chạy pipeline tự động đầy đủ: validate → gap-check → migration → plan → tasks → implement → review → fix-bug → report → wiki-sync |

---

## Pipeline Tự Động (`vnr-scc-auto-pipeline`)

Skill chủ đạo chạy toàn bộ pipeline phát triển theo trình tự có checkpoint:

```
/vnr-scc-auto-pipeline <spec-path-relative>
        │
        ▼
B0   Validate Spec        ← Kiểm tra spec hợp lệ trước khi bắt đầu
        │
        ▼
B1   Gap Check             ← Cần làm gì? Cái gì đã có rồi?
        │
        ├─ B1.2: Nothing to do → DỪNG (feature đã xong)
        │
        ▼
B1.5 Migration Analysis    ← Phân tích Data Dictionary → sinh SQL script cho Dev
        │                     (READ-ONLY; Dev chạy thủ công rồi xác nhận [done/skip])
        │
        ▼
B2   Plan              🛑  ← HITL checkpoint duy nhất (tối đa 3 lần duyệt)
        │                     plan review (tự động) chạy ngay trước checkpoint này
        ▼
B3   Tasks                 ← Break plan thành tasks theo dependency
        │
        ▼
B4   Implement              ← Phase 1 (Service) → Phase 2 (Components)
        │                      → ⑂ Phase 3 (Routing) ∥ Phase 4 (i18n) ⑂ → Phase 5 (Tests)
        │                      + autofix build fail 1 lần
        ▼
B5   Review                 ← ⑂ vnr-scc-code-reviewer (chiều 1-6) ∥ vnr-scc-sec-reviewer (chiều 7) ⑂
        │                      Review 7 chiều: design/logic/docs/maintain/impact/release-ready/security
        ▼
B6   Fix Bug                ← Fix bugs kỹ thuật, auto-retry ≤3 vòng
        │
        ▼
B7   Report                 ← Sinh daily-report.md cho EM
        │
        ▼
B7.5 Tech Writer  [auto]    ← Sinh final-report.md + user-guide.md
        │
        ▼
B8   Wiki Sync  [auto]      ← Nạp tri thức PBI vào SWE wiki
```

Mỗi giai đoạn uỷ quyền cho agent chuyên biệt tương ứng. Checkpoint HITL duy nhất dừng tại B2 (Plan Review) — `vnr-scc-plan-reviewer` chạy tự động ngay trước khi hiển thị checkpoint, cho human reviewer thấy verdict PASS/WARN/FAIL ngay lập tức. Các bước Tasks, Implement và các bước còn lại tiếp tục tự động.

### Bảng tổng quan các bước

| Bước | Tên | Mô tả |
|---|---|---|
| B0 | Validate | Kiểm tra spec hợp lệ, đủ điều kiện chạy pipeline |
| B1 | Gap Check | Phân tích source code hiện tại vs spec (EXIST / MISMATCH / MISSING) |
| B1.5 | Migration Analysis | Phân tích DB schema vs Data Dictionary — sinh SQL migration script (READ-ONLY) |
| B2 | Plan 🛑 | Thiết kế kỹ thuật — Plan Review tự động (tham khảo) rồi tới **HITL checkpoint duy nhất** |
| B3 | Tasks | Phân rã plan thành tasks.md |
| B4 | Implement | Viết code + build check tự động — Phase 3 (Routing) ∥ Phase 4 (i18n) chạy song song |
| B5 | Review | Code review 7 chiều (thiết kế, logic nghiệp vụ, tài liệu, maintainability, ảnh hưởng, sẵn sàng release, bảo mật) — `vnr-scc-code-reviewer` ∥ `vnr-scc-sec-reviewer` |
| B6 | Fix Bug | Tự động fix findings, tối đa 3 vòng |
| B7 | Report | Sinh báo cáo tóm tắt EM (`daily-report.md`) |
| B7.5 | Tech Writer | Sinh `final-report.md`, `user-guide.md` |
| B8 | Wiki Sync | Cập nhật knowledge base từ PBI vừa xong |

### Chạy song song ở đâu

- **B4 Implement** — Phase 3 (Routing) và Phase 4 (i18n) chạy đồng thời, không chờ nhau tuần tự (xem "Execution flow" trong `vnr-scc-implement`).
- **B5 Review** — `vnr-scc-code-reviewer` (chiều 1-6: thiết kế, logic nghiệp vụ, tài liệu, maintainability, ảnh hưởng, sẵn sàng release) và `vnr-scc-sec-reviewer` (chiều 7: bảo mật) được `vnr-scc-review` dispatch song song, sau đó gộp lại thành 1 verdict.
- **Task nào có marker `[P]`** — các task cùng phase trong `tasks.md` được đánh dấu `[P]` (không chung file, không phụ thuộc nhau) chạy song song; xem `templates/tasks-template.md`.

---

## Tích Hợp Wiki (`vnr-scc-wiki` / `vnr-scc-wiki-sync`)

Mọi agent đều được "ground" vào tri thức dự án qua 1 knowledge base duy nhất — `$KB_DIR/` (resolved từ `VNR_KB_DIR` trong `.env`, default `vnr-wiki/swe/wiki`) — đọc trước khi làm việc, ghi lại sau khi hoàn thành.

**Luồng đọc** — tự động load trước plan/implement, và được reviewer/tech-writer đọc trực tiếp theo phase riêng:

```
$KB_DIR/_index.md                      ← catalog: Global Reference + bảng Features
  ├── architecture.md, coding-standards.md,
  │   security-guidelines.md, ...       ← topic file chung (phẳng, không subfolder)
  ├── implementation-registry.md        ← module → model/function/component/service + Change Log
  └── features/<PBI-ID>.md               ← 1 trang / feature (business flow / domain / database)
        │
        │ hook before_plan / before_implement forward $ARGUMENTS sang /vnr-scc-wiki
        ▼
  planner · plan-reviewer · frontend-developer · sec-reviewer · code-reviewer · tech-writer
```

Nếu wiki chưa cover 1 topic nào đó, agent fallback đọc thẳng `vnr-wiki/swe/raw/` (nguồn BA gốc, immutable) và ghi chú lại gap.

**Luồng ghi** — pipeline tự động nạp tri thức của PBI vừa xong ngược lại vào wiki, 2 lần:

```
B2  Plan approved      → vnr-scc-wiki-sync <spec-dir> → features/<PBI-ID>.md  (status: in-progress — draft)
        │                                                  để B4 Implement đã có sẵn self-context
        ▼
B8  Wiki Sync  [auto]  → vnr-scc-wiki-sync <spec-dir> → features/<PBI-ID>.md  (status: done — overwrite draft)
                                                         + bảng Features trong _index.md cập nhật
                                                         + implementation-registry.md cập nhật
                                                         (chỉ lần gọi final — section module + Change Log append-only)
```

Cả 2 lần gọi đều là **Feature Wiki Sync mode**, do `vnr-scc-auto-pipeline` dispatch trực tiếp tại B2 và B8. Hook `after_implement` / `after_report` trong `extensions.yml` kích hoạt cùng logic sync này khi 1 skill (`/vnr-scc-implement`, `/vnr-scc-report`) được chạy độc lập, ngoài pipeline đầy đủ.

Riêng **Global Sync mode** (`/vnr-scc-wiki-sync`, không tham số hoặc tên raw file) biên dịch `vnr-wiki/swe/raw/` thành các topic file chung (`$KB_DIR/`) — chạy thủ công/theo yêu cầu, không nằm trong pipeline tự động.

---

## Agents

Plugin đi kèm một đội agent chuyên biệt. Mỗi agent có vai trò, hợp đồng I/O và ràng buộc riêng.

> **Dispatch tự động**: cả 8 agent đều được một skill gọi tự động ở đâu đó trong pipeline — `vnr-scc-planner` (bởi `vnr-scc-plan`), `vnr-scc-plan-reviewer` (bởi `vnr-scc-auto-pipeline`, trước checkpoint B2), `vnr-scc-task-breaker` (bởi `vnr-scc-tasks`), `vnr-scc-frontend-developer` (bởi `vnr-scc-implement`, chỉ task FE — dự án không có agent backend riêng), `vnr-scc-code-reviewer` và `vnr-scc-sec-reviewer` (bởi `vnr-scc-review`, chiều 1-6 và chiều 7), `vnr-scc-bug-fixer` (bởi `vnr-scc-fix-bug`), `vnr-scc-tech-writer` (bởi `vnr-scc-auto-pipeline`, tại B7.5). Mỗi mục dưới đây được đánh dấu rõ trạng thái.

### `vnr-scc-planner` — Software Architect / Tech Lead ✅ auto-dispatch

> Tạo kế hoạch triển khai từ đặc tả tính năng, tuân theo quy ước dự án và constitution.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Software Architect / Tech Lead |
| **Đầu vào** | BA PBI file (`<PBI-ID>_*.md`), `memory/constitution.md`, `memory/rules.md`, wiki context, templates |
| **Đầu ra** | `plan.md`, `data-model.md`, `contracts/api-commitments.md`, `research.md` |

**Ràng buộc:** Chỉ đọc so với triển khai (không viết code). Báo lỗi khi có điểm chưa giải quyết. Phải tuân theo templates và kiểm tra constitution.

---

### `vnr-scc-plan-reviewer` — Người Review Kế Hoạch ✅ auto-dispatch

> Được `vnr-scc-auto-pipeline` dispatch tự động ngay trước khi hiển thị checkpoint B2 (HITL). Review `plan.md` đối chiếu PBI để kiểm tra spec coverage, alignment kiến trúc và tính khả thi. Chỉ mang tính tham khảo — verdict hiển thị cho human reviewer cùng checkpoint, không tự block.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Plan Quality Reviewer |
| **Đầu vào** | `plan.md`, `data-model.md`, `contracts/api-commitments.md`, BA PBI file, architecture standards, constitution |
| **Đầu ra** | Verdict review (PASS/WARN/FAIL) + bảng findings (18 checks: spec coverage, API contracts, architecture alignment, feasibility) |

**Ràng buộc:** Chỉ đọc — không sửa plan. Chỉ report. Human quyết định approve/reject/modify.

---

### `vnr-scc-task-breaker` — Tech Lead (Phân rã Task) ✅ auto-dispatch

> Phân rã kế hoạch giao hàng thành task chi tiết, đặc định file-path, có phụ thuộc rõ ràng.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Tech Lead |
| **Đầu vào** | `plan.md` (bắt buộc), `data-model.md`, `contracts/`, standards |
| **Đầu ra** | `specs/<feature>/tasks.md` — tổ chức theo phase và PBI, có T-ID, phụ thuộc và marker song song |

**Ràng buộc:** Task phải đủ nhỏ và đặc định file-path. Không được gộp các layer không liên quan vào một task.

---

### `vnr-scc-frontend-developer` — Frontend Developer ✅ auto-dispatch

> Triển khai code Angular 21 Standalone từng phase theo tasks.md. Chỉ xử lý các task `src/FrontEnd/frontend/`.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Frontend Developer |
| **Đầu vào** | `tasks.md` (bắt buộc), `plan.md`, `contracts/api-commitments.md` (đọc đầu tiên để lấy API shape), wiki context |
| **Đầu ra** | Code trong `src/FrontEnd/frontend/`; đánh dấu FE task `[x]` khi hoàn thành; báo cáo build status |

**Ràng buộc:** Không thêm tính năng ngoài tasks. Tuân theo Angular 21 Standalone conventions (Signals, `@if`/`@for`, `inject()`, ng-zorro). Không đụng vào `src/backend/` hay `src/app-mobile/`.

---

### `vnr-scc-sec-reviewer` — Security Reviewer ✅ auto-dispatch

> Được `vnr-scc-review` dispatch tự động là chiều review thứ 7 (Bảo mật), thuộc B5 trong pipeline tự động. Review thay đổi code về lỗ hổng bảo mật.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Security Reviewer |
| **Đầu vào** | Phạm vi git diff, standards bảo mật (checklist OWASP trong agent doc), file đã thay đổi |
| **Đầu ra** | Markdown review bảo mật với kết quả **PASS** / **PASS+WARN** / **FAIL**, phát hiện ánh xạ theo danh mục OWASP |

**Ràng buộc:** Chỉ đọc. Bất kỳ finding CRITICAL nào đều luôn tính là 🔴 BLOCKER trong verdict tổng hợp của `vnr-scc-review` — vòng fix B6 xử lý như mọi blocker khác (tự retry tối đa 3 vòng, pipeline dừng nếu vẫn fail).

---

### `vnr-scc-code-reviewer` — Code Reviewer ✅ auto-dispatch

> Đảm nhiệm 6 trong 7 chiều review code sau implement (thiết kế, logic nghiệp vụ, tài liệu, maintainability, ảnh hưởng, sẵn sàng release) — chiều thứ 7 (bảo mật) do `vnr-scc-sec-reviewer` đảm nhiệm. Được `vnr-scc-review` gọi.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Senior Code Reviewer |
| **Đầu vào** | BA PBI file, `memory/constitution.md`, source code đã thay đổi, tasks.md |
| **Đầu ra** | Verdict (PASS/WARN/FAIL) + bảng findings, phân 2 tier: 🔴 BLOCKER (block merge/bàn giao vnr-qckit) / 🟡 NOTE (human quyết định) |

**Ràng buộc:** Chỉ đọc — không sửa code. Tập trung vào lỗi chặn release, không phải quality polish.

---

### `vnr-scc-tech-writer` — Technical Writer ✅ auto-dispatch

> Được `vnr-scc-auto-pipeline` dispatch tự động tại B7.5, ngay sau B7 (Report) và trước B8 (Wiki Sync). Tổng hợp kết quả pipeline và tạo báo cáo kỹ thuật, hướng dẫn người dùng.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Technical Writer |
| **Đầu vào** | Kết quả review kiến trúc + bảo mật, kết quả unit & E2E test, screenshots, spec/plan, wiki context |
| **Đầu ra** | `final-report.md`, `user-guide.md` |

**Ràng buộc:** Chỉ dựa trên kết quả thực tế (không suy đoán). Ưu tiên Tiếng Việt cho tài liệu người dùng. Chỉ tham chiếu các file/screenshot đã tồn tại.

---

### `vnr-scc-bug-fixer` — Bug Fixer ✅ auto-dispatch

> Sửa đúng bug được liệt kê từ `review-report.md` hoặc testcase do `vnr-qckit` sinh — không refactor, không thêm feature, không đổi tên file/function ngoài yêu cầu bug. Được `vnr-scc-fix-bug` dispatch tự động.

| Thuộc tính | Chi tiết |
|---|---|
| **Vai trò** | Bug Fixer |
| **Đầu vào** | `review-report.md` (Mode 1 — review) hoặc testcase do `vnr-qckit` sinh (Mode 2 — vnr-qckit), `memory/constitution.md`, `memory/rules.md`, `fix-report.md` lần chạy trước (nếu có) |
| **Đầu ra** | Code đã fix + `FEATURE_DIR/result/fix-report.md` (Fixed/Remaining/Skipped mỗi lần chạy) |

**Ràng buộc:** Diff nhỏ nhất có thể. Không refactor code xung quanh dù thấy xấu. BA Spec là nguồn sự thật cho bug nghiệp vụ.

---

## Cấu Trúc Đầu Ra

Mỗi feature nằm trong 1 folder PBI duy nhất, gốc tại `.specify/<VNR_SPECIFY_DIR>/` (resolve từ `.env`, mặc định `specs` → `.specify/specs/`). File BA PBI được giao (hoặc tạo stub bằng `/vnr-scc-specify`) thẳng vào folder này, và mọi bước pipeline ghi artifact ngay bên cạnh nó:

```
.specify/
 └── <VNR_SPECIFY_DIR>/                  # từ .env, mặc định `specs` → .specify/specs/
      └── <PBI-ID>/                      # mỗi folder = một PBI (vd E01-F08-PBI01)
           ├── <PBI-ID>_<slug>.md        # BA PBI file — nguồn sự thật (SWE chỉ đọc)
           ├── gap-check.md              # kết quả gap analysis (vnr-scc-gap-check output)
           ├── research.md               # phân tích & background (tùy chọn)
           ├── data-model.md             # phụ thuộc dữ liệu (chỉ đọc với hầu hết agent)
           ├── plan.md                   # kế hoạch triển khai + Checklist Dev (vnr-scc-planner output)
           ├── tasks.md                  # phân rã task (vnr-scc-task-breaker output)
           ├── checklists/               # checklist chất lượng yêu cầu
           ├── contracts/
           │    └── api-commitments.md
           ├── migration/                # vnr-scc-migration output — READ-ONLY, Dev tự chạy SQL
           │    ├── <slug>_migration.sql
           │    ├── erd.md
           │    └── migration-log.md
           └── result/
                ├── review-report.md     # kết quả code review (vnr-scc-review output)
                ├── fix-report.md        # kết quả fix bug (vnr-scc-fix-bug output)
                ├── daily-report.md      # báo cáo tóm tắt EM (vnr-scc-report output, B7)
                ├── final-report.md      # vnr-scc-tech-writer output (B7.5)
                └── user-guide.md        # vnr-scc-tech-writer output (B7.5)

src/
 └── FrontEnd/
      └── frontend/                     # Angular 21 SPA (vnr-scc-frontend-developer output)
```

---

## Sử dụng

Hướng dẫn sử dụng chi tiết cho các skill thuộc pipeline chính — lệnh, đầu vào, đầu ra và điểm dừng chờ Dev của từng skill. Xem toàn bộ danh sách skill (kể cả các skill phụ/tiện ích không nêu chi tiết ở đây) tại [Skills (Lệnh sử dụng)](#skills-lệnh-sử-dụng) bên trên; xem lệnh chủ đạo chạy toàn bộ pipeline tại [Pipeline Tự Động](#pipeline-tự-động-vnr-scc-auto-pipeline).

### `vnr-scc-specify`

- **Lệnh**: `/vnr-scc-specify "<mô tả tính năng>"`
- **Đầu vào**: mô tả bằng ngôn ngữ tự nhiên
- **Đầu ra**: stub PBI file `.specify/<VNR_SPECIFY_DIR>/<PBI-ID>/<slug>.md` + `checklists/requirements.md`
- **Dừng khi**: còn tối đa 3 marker `[NEEDS CLARIFICATION]` chưa giải quyết — chờ bạn trả lời trước khi hoàn tất spec
- **Lưu ý**: chỉ dùng fallback. Quy trình chuẩn là BA giao thẳng file PBI và bạn bỏ qua bước này.

### `vnr-scc-plan`

- **Lệnh**: `/vnr-scc-plan [ghi chú tùy chọn]`
- **Đầu vào**: BA PBI file (`<PBI-ID>_*.md`), `memory/constitution.md`, `memory/rules.md`
- **Đầu ra**: `plan.md`, `research.md`, `data-model.md`, `contracts/api-commitments.md`, `quickstart.md`
- **Dừng khi**: EM Readiness Checklist (hard gate) fail — PBI thiếu mục tiêu, phạm vi hoặc mockup UI rõ ràng (điều kiện 🔴 BLOCK) — dừng trước khi bắt đầu plan. Nếu qua được, dừng sau Phase 2 (Design & Contracts) để review.

### `vnr-scc-migration`

- **Lệnh**: `/vnr-scc-migration <spec-path-relative>`
- **Đầu vào**: mục Data Dictionary trong spec
- **Đầu ra**: `<spec-dir>/migration/<slug>_migration.sql`, `erd.md`, `migration-log.md`
- **Dừng khi**: Phase 4 — chờ Dev xác nhận phân loại từng bảng (EXIST / NEED-ALTER / NEED-CREATE / REVIEW-NEEDED) trước khi sinh SQL
- **Lưu ý**: READ-ONLY — không tự chạy DDL; Dev chạy script sinh ra thủ công.

### `vnr-scc-tasks`

- **Lệnh**: `/vnr-scc-tasks [ràng buộc tùy chọn]`
- **Đầu vào**: `plan.md` + BA PBI file (bắt buộc); `data-model.md`, `contracts/`, `research.md` (tùy chọn)
- **Đầu ra**: `tasks.md` (Phase 0–5, định dạng checklist `T-xx` chặt chẽ)
- **Dừng khi**: `tasks.md` được sinh xong — chờ user duyệt trước khi bắt đầu implement

### `vnr-scc-implement`

- **Lệnh**: `/vnr-scc-implement [filter task tùy chọn]`
- **Đầu vào**: `tasks.md`, `plan.md`, BA PBI file
- **Đầu ra**: code trong `src/FrontEnd/frontend/`; task trong `tasks.md` đánh dấu `[x]` khi hoàn thành
- **Dừng khi**: file trong `checklists/` còn mục chưa hoàn thành — hỏi yes/no trước khi tiếp tục
- **Chạy song song**: Phase 3 (Routing) và Phase 4 (i18n)

### `vnr-scc-review`

- **Lệnh**: `/vnr-scc-review [feature] [--scope=design|logic|docs|maintain|impact|release-ready|security|all]`
- **Đầu vào**: phạm vi git diff (hoặc artifact trong `FEATURE_DIR` nếu chưa commit gì), `tasks.md`, `plan.md`, BA PBI file
- **Đầu ra**: `result/review-report.md` — kết quả PASS / WARN / FAIL trên 7 chiều
- **Dừng khi**: không bao giờ — chạy đến khi xong và trả kết quả; không cần nhập gì giữa chừng
- **Chạy song song**: `vnr-scc-code-reviewer` (chiều 1–6) và `vnr-scc-sec-reviewer` (chiều 7, bảo mật)

### `vnr-scc-fix-bug`

- **Lệnh**: `/vnr-scc-fix-bug --source=review` (mặc định) hoặc `/vnr-scc-fix-bug --source=qc <path-testcase|mô tả>`
- **Đầu vào**: `result/review-report.md` (Mode 1 — chỉ bug kỹ thuật) hoặc testcase/bug list từ `vnr-qckit` (Mode 2 — kỹ thuật + nghiệp vụ)
- **Đầu ra**: `result/fix-report.md`, ghi thêm mỗi lần chạy
- **Dừng khi**: sau 3 vòng auto-retry, nếu bug vẫn `⛔ FAILED` — dừng và yêu cầu Dev can thiệp thủ công

### `vnr-scc-wiki-sync`

- **Lệnh**: `/vnr-scc-wiki-sync [FEATURE_DIR | tên raw file | (để trống)]`
- **Đầu vào**: artifact trong `FEATURE_DIR` (Feature Wiki Sync mode) hoặc `vnr-wiki/swe/raw/*.md` (Global Sync mode, khi để trống hoặc truyền tên raw file)
- **Đầu ra**: `$KB_DIR/features/<PBI-ID>.md` + `$KB_DIR/_index.md` (+ `$KB_DIR/implementation-registry.md`, chỉ khi status chuyển thành `done`)
- **Dừng khi**: không bao giờ — có idempotency check tự động skip toàn bộ lần chạy nếu status đích và file nguồn không đổi so với lần sync trước
- **Lưu ý**: thường được `vnr-scc-auto-pipeline` tự động gọi 2 lần/feature (draft ở B2, final ở B8) — gọi thủ công dùng cho trường hợp chạy độc lập.

---

## Cài đặt

1. **Sao chép plugin** vào thư mục plugins của harness (hoặc đường dẫn harness quét để tìm plugin).

2. **Xem xét quyền** — `settings.json` đặt `defaultPermissionMode: "acceptEdits"`. Điều chỉnh theo chính sách của nhóm.

3. **Khởi động lại harness** để harness nhận plugin từ `.claude-plugin/plugin.json`.

4. **Kiểm tra** bằng cách chạy `/vnr-scc-wiki` — skill sẽ điều hướng `$KB_DIR/` và trả về context.

---

## Cấu Trúc Thư Mục Plugin

Cây thư mục nội bộ của plugin (repo này) — khác với [Cấu Trúc Đầu Ra](#cấu-trúc-đầu-ra) ở trên, vốn mô tả artifact được sinh ra bên trong project *sử dụng* plugin:

```
vnr-scc-dev-kit/
 ├── .claude-plugin/
 │    ├── plugin.json           # metadata plugin (tên, phiên bản, mô tả, tác giả)
 │    └── marketplace.json      # metadata hiển thị trên marketplace
 ├── agents/                    # 8 agent chuyên biệt, mỗi agent 1 file *.md
 ├── skills/                    # 17 skill — skills/<skill-name>/SKILL.md (monolithic, không tách sub-step)
 ├── templates/                 # template chuẩn được agent/skill render
 │    ├── wiki/                 # feature-wiki.md, implementation-registry.md
 │    └── .env.example          # template config env theo từng project
 ├── memory/                    # constitution, rules, sổ quyết định/phán xét, glossary
 ├── scripts/
 │    ├── bump-version.ps1
 │    ├── check-consistency.ps1
 │    └── powershell/           # helper dùng chung (common.ps1, setup-plan.ps1, ...)
 ├── standards/                 # standard bổ sung về kiến trúc/cấu trúc
 ├── docs/                      # pipeline-reference.md
 ├── hooks/                     # dự phòng — hook được khai báo thẳng trong extensions.yml, không phải script ở đây
 ├── extensions.yml             # khai báo hook + extension
 ├── settings.json              # chế độ quyền mặc định của harness
 ├── integration.json           # cấu hình tích hợp bên ngoài
 ├── init-options.json          # tùy chọn khởi tạo plugin
 ├── package.json, CHANGELOG.md
 └── README.md, README.vi.md
```

Xem [Templates](#templates), [Memory System](#memory-system) và [Các File Cấu Hình](#các-file-cấu-hình) bên dưới để biết chi tiết từng file trong `templates/`, `memory/` và các file config ở root.

---

## Templates

Thư mục `templates/` cung cấp các template chuẩn được dùng bởi agents và skills:

| Template | Mục đích |
|---|---|
| `pbi-template.md` | Cấu trúc BA PBI file (`<PBI-ID>_*.md`) — nguồn sự thật SWE chỉ đọc |
| `spec-template.md` | Cấu trúc đặc tả tính năng |
| `plan-template.md` | Cấu trúc kế hoạch triển khai |
| `tasks-template.md` | Định dạng phân rã task (path prefix: `src/FrontEnd/frontend/`) |
| `checklist-template.md` | Checklist chất lượng đặc tả |
| `constitution-template.md` | Constitution / quản trị dự án |
| `agent-file-template.md` | Template định nghĩa agent |
| `decision-record.md` | Định dạng 1 entry của `memory/decisions.md` |
| `judgement-entry.md` | Định dạng 1 entry của `memory/judgement-log.md` |
| `wiki/feature-wiki.md` | Định dạng 1 trang `$KB_DIR/features/<PBI-ID>.md` |
| `wiki/implementation-registry.md` | Định dạng 1 module section trong `$KB_DIR/implementation-registry.md` |
| `.env.example` | Template config env theo từng project — copy thành `<project-root>/.env` (KHÔNG copy vào root của plugin này). Khai báo `VNR_KB_DIR` (thư mục knowledge-base/wiki, mặc định `vnr-wiki/swe/wiki`) và `VNR_SPECIFY_DIR` (tên thư mục con nằm trong `.specify/`, chứa `.specify/<VNR_SPECIFY_DIR>/<PBI-ID>/spec.md` theo từng PBI, mặc định `specs` → `.specify/specs/<PBI-ID>/spec.md`). Được `scripts/powershell/common.ps1` resolve và mọi skill/agent/script đọc wiki hoặc specs đều dùng giá trị này. |

---

## Memory System

Thư mục `memory/` là nguồn sự thật duy nhất về chuẩn, luật, và tri thức tích lũy của dự án — được agent/skill đọc trước khi plan, implement hoặc review.

| File | Mục đích |
|---|---|
| `constitution.md` | Tech stack, cấu trúc thư mục và quy ước code (tham khảo thuần, không chứa luật MUST/MUST NOT) |
| `rules.md` | Critical Rules — MUST / MUST NOT, mỗi luật có mã `R<n>` (Frontend, DB/PostgREST, Specs & Process, Git, Giao tiếp/Ngôn ngữ, Bảo trì Plugin) |
| `language-rules.md` | Chuẩn ngôn ngữ output của skill (tiếng Việt là chính, giữ nguyên thuật ngữ kỹ thuật tiếng Anh) |
| `decisions.md` | Sổ cái quyết định kỹ thuật đã chốt (`D-<seq>`, append-only). Ghi thủ công qua `/vnr-scc-decision`, hoặc tự động bởi `vnr-scc-plan` bước 4c (standalone: ngay khi `plan.md` hoàn tất; qua `vnr-scc-auto-pipeline`: một lần khi approve ở B2) — luôn có checkpoint xác nhận |
| `judgement-log.md` | Sổ cái phán xét khi 1 finding bị bypass/defer (`J-<seq>`, append-only), tự động ghi bởi `vnr-scc-review` (Quality Note deferred) và `vnr-scc-plan` bước 4b (violation Constitution/Complexity Tracking được justify — hoãn đến khi approve ở B2 nếu chạy qua `vnr-scc-auto-pipeline`) |
| `glossary.md` | Từ điển thuật ngữ kỹ thuật/dev-process (Angular, PostgREST, spec-kit) — xem `vnr-bakit/memory/glossary.md` cho thuật ngữ nghiệp vụ |

`decisions.md` và `judgement-log.md` là append-only, có thể phình to theo thời gian — chỉ đọc phần liên quan, không load toàn bộ file vào context.

---

## Các File Cấu Hình

| File | Mục đích |
|---|---|
| `.claude-plugin/plugin.json` | Metadata plugin (tên, phiên bản, mô tả, tác giả) |
| `settings.json` | Chế độ quyền mặc định của harness |
| `extensions.yml` | Định nghĩa extension của plugin |
| `integration.json` | Cấu hình tích hợp bên ngoài |
| `init-options.json` | Tùy chọn khởi tạo plugin |

---

## Versioning

Plugin dùng [SemVer](https://semver.org/) — `MAJOR.MINOR.PATCH`:

| Bump | Khi nào | Ví dụ |
|---|---|---|
| PATCH | Fix typo, cải thiện prompt (cùng interface) | 1.0.0 → 1.0.1 |
| MINOR | Thêm skill/agent/standard mới, đổi output format | 1.0.1 → 1.1.0 |
| MAJOR | Đổi tên/xóa skill, đổi args interface, đổi artifact path | 1.1.0 → 2.0.0 |

### Bump version

```powershell
cd vnr-scc-dev-kit
.\scripts\bump-version.ps1 -Version "1.1.0"
```

Script tự update cả 3 file: `package.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`.

### Quy trình

1. Hoàn thành thay đổi
2. Chạy `.\scripts\check-consistency.ps1` — kiểm tra skill list (README ↔ `skills/`) và hook carve-out coverage; fix trước khi tiếp tục nếu có FAIL
3. Chạy `bump-version.ps1` với version mới — **không manual edit JSON**
4. Cập nhật `CHANGELOG.md` (thêm entry lên đầu)
5. Commit khi sẵn sàng

---

## Quy tắc bắt buộc của EM

### Checklist Dev — Điều kiện trước khi bắt đầu plan

Pipeline sẽ **từ chối bắt đầu plan** nếu PBI chưa đạt đủ điều kiện tối thiểu. Kết quả tự động ghi vào `plan.md` mục "Checklist Dev".

| # | Điều kiện | Mức | Ghi chú xử lý nếu chưa đạt |
|---|---|---|---|
| 1 | PBI có mục tiêu rõ ràng | 🔴 BLOCK | Làm rõ mục tiêu cần đạt trước khi estimate/code |
| 2 | PBI có phạm vi rõ ràng (IN/OUT scope) | 🔴 BLOCK | Xác định rõ phần trong scope và ngoài scope |
| 3 | Có tài liệu phân tích / spec.md | 🔴 BLOCK | Thiếu spec thì Dev/EM yêu cầu BA/PO bổ sung trước khi nhận làm |
| 4 | Có link Figma hoặc hình minh họa UI/UX | 🟡 WARN | Nếu có UI mới, phải có Figma hoặc screenshot thực tế (ASCII mockup = chưa đạt) |
| 5 | PO/BA/PD đã review và resolve trên TFS | 🟡 WARN | Không nhận PBI còn comment mở hoặc conflict chưa xử lý |
| 6 | Tài liệu đã được lưu trữ trên TFS | 🟡 WARN | Đảm bảo có nơi lưu chính thức để trace lại khi cần |
| 7 | Khi chưa rõ thì tìm BA, không tự suy diễn | ✅ Luôn áp dụng | Dev hỏi BA khi chưa rõ mục tiêu, phạm vi, AC, business rule, dữ liệu, luồng xử lý |

### Checklist bàn giao Dev → vnr-qckit (tham khảo thủ công)

> Checklist dưới đây **không còn được tự động sinh** — đây là checklist gợi ý để Dev tự đối chiếu thủ công trước khi chuyển ticket sang Ready for Test / báo `vnr-qckit`. Điều kiện #1 (deploy) luôn cần Dev tự xác nhận, pipeline không tự verify được.

Task chỉ nên chuyển sang **Ready for Test** khi đạt mức tối thiểu các điều kiện dưới. Dev tự điền/đối chiếu thủ công (không có tooling tự động check các điều kiện này).

| # | Điều kiện | Bắt buộc | Ghi chú |
|---|---|---|---|
| 1 | Code đã merge/deploy đúng môi trường | Có | Pipeline chỉ verify build cục bộ — Dev phải xác nhận deploy |
| 2 | Dev đã self-test luồng chính | Có | Không để vnr-qckit bắt lỗi quá cơ bản |
| 3 | Có link PBI/task/bug | Có | vnr-qckit trace được yêu cầu |
| 4 | Có mô tả phạm vi đã làm | Có | Rõ phần nào nằm trong scope |
| 5 | Có dữ liệu test | Có | Nếu thiếu, Dev hỗ trợ chuẩn bị |
| 6 | Có ghi chú ảnh hưởng module khác | Nếu có ảnh hưởng | Giúp vnr-qckit chọn regression phù hợp |
| 7 | Có ảnh/video/log self-test | Nên có | Không bắt buộc quá chi tiết với task nhỏ |
| 8 | Có hướng dẫn test ngắn cho vnr-qckit | Nên có | Đủ để vnr-qckit bắt đầu test nhanh |

---

## Thông Tin Plugin

| Trường | Giá trị |
|---|---|
| Tên | `vnr-scc-dev-kit` |
| Phiên bản | `1.12.1` |
| Tác giả | VNR Team |
| Runtime | Claude Code / agent harness (content-driven) |
| Mô tả | Bộ công cụ phát triển cho SuccessionOS |

---

## Cách Workflow Hoạt Động

Mỗi skill là **một file `SKILL.md` độc lập** (không có `workflow.md` hay thư mục `steps/` con) — toàn bộ logic, checkpoint và outline đều nằm trong chính file đó:

```
skills/<skill-name>/SKILL.md    # toàn bộ logic của skill, monolithic
```

- **Dispatch agent qua tag**: khi 1 skill cần uỷ quyền cho agent chuyên biệt, nó nhúng thẳng tag `<agent_to_use>` trong `SKILL.md` của mình. Tất cả agent đều được dispatch theo cách này ở đâu đó trong pipeline: `vnr-scc-plan` → `vnr-scc-planner`, `vnr-scc-auto-pipeline` (trước checkpoint B2) → `vnr-scc-plan-reviewer`, `vnr-scc-tasks` → `vnr-scc-task-breaker`, `vnr-scc-implement` → `vnr-scc-frontend-developer` (task FE — dự án không có agent backend riêng), `vnr-scc-review` → `vnr-scc-code-reviewer` (chiều 1-6) và `vnr-scc-sec-reviewer` (chiều 7, bảo mật) — **dispatch song song**, `vnr-scc-fix-bug` → `vnr-scc-bug-fixer`, `vnr-scc-auto-pipeline` (B7.5) → `vnr-scc-tech-writer`.
- **Checkpoint HITL**: pipeline dừng để human review tại Plan Review (B2), sau khi `vnr-scc-plan-reviewer` đã tự động chạy để cung cấp verdict tham khảo. Các bước Tasks, Implement và các bước còn lại tiếp tục tự động.
- **Wiki hooks**: `before_plan` và `before_implement` tự động load wiki context (`vnr-scc-wiki`); `after_implement` và `after_report` kích hoạt wiki-sync (`vnr-scc-wiki-sync`, draft ở B2 → final ở B8), khai báo trong `extensions.yml`.
- **Templates**: mọi artifact đầu ra đều được render từ các template chuẩn trong `templates/`.
