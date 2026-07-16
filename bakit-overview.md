# vnr-bakit — VNR BA Toolkit Plugin

Plugin Claude Code bộ công cụ hỗ trợ Business Analyst: tiếp nhận yêu cầu từ nhiều nguồn, chuẩn hoá thành raw, phát hiện trùng lặp, phân tích ra wiki + spec, kiểm tra tính nhất quán, kiểm tra chất lượng.

---

## Luồng làm việc

```
┌──────────────────────────────────────────────────────────────┐
│  NGUỒN ĐẦU VÀO                                               │
│                                                              │
│  TFS URL / ID  │  TFS content  │  Mô tả tự do  │  src/Buss. │
│  (tự fetch)    │  (paste)      │  (hỏi thêm)   │  (đọc file)│
└────────────────────────────┬─────────────────────────────────┘
                             │
                             ▼  /vnr-bakit:ba_raw
              ┌──────────────────────────────────────┐
              │  Wiki Similarity Scan (tự động)      │
              │  • Quét wiki/_index.md (378 entries) │
              │  • DUPLICATE → BLOCK + 3 options     │
              │  • SIMILAR → WARN + reference link   │
              │  • RELATED → reference link silent   │
              └───────────────┬──────────────────────┘
                             │
              ┌──────────────▼───────────────┐
              │  vnr-wiki/ba/raw/            │  ← bản gốc chuẩn hoá
              │  • 11 sections đầy đủ        │    (nhiều nguồn hội tụ)
              │  • ## Questions tự sinh      │
              │  • ## Related Evidence       │
              │    tự động điền wiki tương tự│
              │  • BA điền cột Answer        │
              └──────────────┬───────────────┘
                             │  (tự động) ba_decision AUTO mode
                             │   → chốt Answer BLOCKING/IMPORTANT
                             │     vào memory/decisions.md (append-only)
                             │     — ba_raw/ba_analyst tự gọi, không cần BA gõ lệnh
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼
    /vnr-bakit:ba_analyst        /vnr-bakit:ba_wiki
    (1 PBI — đọc Answers)        (batch / toàn bộ)
    → append memory/judgement-log.md
      (findings + bypass sau consistency check)
              │                             │
              ▼                             ▼
    ┌─────────────────────┐    ┌────────────────────────┐
    │  vnr-wiki/ba/wiki/  │    │  vnr-wiki/ba/wiki/     │
    │  • Wiki PBI mới     │    │  • Toàn bộ wiki        │
    │  • Wiki liên quan   │    │  • CREATE hoặc MERGE   │
    │    được cập nhật    │    │  • wiki_id chuẩn hoá   │
    │  • ⚠️ Annotations   │    └────────────┬───────────┘
    │    mâu thuẫn BR/AC  │               │
    │    (tự động)        │               │
    └──────────┬──────────┘               │
               │                          │
               ▼                          │
  .specify/specs/{PBI_ID}/spec.md         │
  (sẵn sàng cho dev)                      │
               │                          │
               ▼                          │
    ba_review (tự động, ko cần hỏi)       │
               │                          │
               ▼                          │
  ┌─────────────────────────────┐         │
  │  vnr-wiki/ba/reports/       │         │
  │  vnr-wiki/ba/reviews/       │         │
  │                             │         │
  │  4 chiều kiểm tra spec:     │         │
  │  📐 Cấu trúc & Template     │         │
  │  🔤 Naming & DB Convention  │         │
  │  📋 Nội dung & Truy vết     │         │
  │  🚫 Rò rỉ nội bộ & Toàn vẹn │         │
  │                             │         │
  │  Gate: ✅ PASS / ⚠️ / ❌ FAIL │         │
  └──────────────┬──────────────┘         │
                 │                        │
       ❌ FAIL → dừng, không hỏi TFS      │
       ✅/⚠️ → hỏi BA đẩy TFS?             │
                 │                        │
                 ▼                        │
      /vnr-bakit:ba_delivery push         │
                                          │
                          ▼───────────────┘
                 /vnr-bakit:ba_review_wiki
                          │
                          ▼
            ┌──────────────────────────────┐
            │  vnr-wiki/ba/reports/        │  ← báo cáo chuẩn
            │  vnr-wiki/ba/reviews/        │  ← chi tiết từng file
            │                              │
            │  3 chiều kiểm tra wiki:      │
            │  🔍 Điểm mờ                  │
            │  📋 Tuân thủ template         │
            │  📚 Chuẩn nguồn tri thức     │
            └──────────────────────────────┘
```

### Khi nào dùng skill nào

| Tình huống | Skill |
|---|---|
| Có TFS link / ID / content của PBI mới | `/ba_raw` |
| PO hoặc BA mô tả yêu cầu trực tiếp | `/ba_raw` |
| Sync hàng loạt tài liệu từ `src/Bussiness/` | `/ba_raw sync all` |
| BA muốn chốt quyết định tự do (không phải từ Answer trong raw) | `/ba_decision` |
| Phân tích PBI đã có raw, cần wiki + spec ngay | `/ba_analyst` |
| Chỉ muốn kiểm tra / tách PBI, không cần wiki + spec | `/ba_analyst split` |
| Sync batch raw → wiki (sau khi có nhiều raw mới) | `/ba_wiki` |
| Kiểm tra chất lượng wiki trước sprint / handoff | `/ba_review_wiki` |
| Kiểm tra chất lượng spec trước khi giao dev / push TFS | `/ba_review` |
| Push spec lên TFS, lấy TFS ID điền vào spec | `/ba_delivery push` |
| Cập nhật TFS từ spec đã sửa | `/ba_delivery push` |
| Lấy trạng thái TFS mới nhất về spec | `/ba_delivery pull` |
| Xem trạng thái TFS mà không ghi file | `/ba_delivery status` |
| Đồng bộ 2 chiều spec ↔ TFS | `/ba_delivery sync` |
| Xem toàn bộ PBI đang ở giai đoạn nào, kẹt vì gì | `/ba_pipeline status` |
| Chạy tiếp bước kế của 1 PBI (không cần nhớ luồng) | `/ba_pipeline <PBI_ID>` |
| Batch chạy tiếp mọi PBI đang sẵn sàng | `/ba_pipeline run all` |
| Cần sơ đồ business user flow của 1 Feature sau khi PBI đã delivery | `/ba_userflow <Feature_ID>` |
| Wiki có lỗi cấu trúc thuần (thiếu section/sai thứ tự/sai heading level) cần fix hàng loạt | `/ba_wiki restructure <file\|folder>` (sau khi có fix plan từ `/ba_review_wiki`) |

> **Lưu ý:** Answer 🔴 BLOCKING / 🟠 IMPORTANT trong raw `## Questions` được `ba_raw`/`ba_analyst` **tự động** ghi vào `memory/decisions.md` (AUTO mode) ngay khi tích hợp — BA không cần gọi `/ba_decision` cho trường hợp này. Chỉ gọi tay khi muốn chốt một quyết định tự do, không bám theo Answer nào trong raw.

---

## Skills

| Skill | Lệnh | Input | Output |
|---|---|---|---|
| **ba_raw** | `/vnr-bakit:ba_raw` | TFS link · TFS ID · paste content · mô tả tự do · `src/Bussiness/` | `vnr-wiki/ba/raw/` + `vnr-wiki/ba/reports/` |
| **ba_decision** | `/vnr-bakit:ba_decision` (RAW/FREE mode) — hoặc **AUTO mode**, `ba_raw`/`ba_analyst` tự gọi nội bộ | PBI ID / raw path (đọc `## Questions` đã Answered) · hoặc quyết định tự do · (AUTO: PBI_ID + raw đã đọc sẵn) | `memory/decisions.md` (append-only) |
| **ba_analyst** | `/vnr-bakit:ba_analyst` | PBI ID (đã có raw) — hỏi BA ngay trong phiên khi gặp điểm chưa rõ | `vnr-wiki/ba/wiki/` + `.specify/specs/` + `vnr-wiki/ba/reports/` + `memory/judgement-log.md` |
| **ba_analyst split** | `/vnr-bakit:ba_analyst split` | PBI ID (đã có raw) | Báo cáo đánh giá size + hướng dẫn tách (không tạo wiki/spec) |
| **ba_wiki** | `/vnr-bakit:ba_wiki` (sync/report) hoặc `/vnr-bakit:ba_wiki restructure <file\|folder>` | `vnr-wiki/ba/raw/` — hoặc fix plan từ `ba_review_wiki` (mode `restructure`) | `vnr-wiki/ba/wiki/` + `vnr-wiki/ba/reports/` |
| **ba_review_wiki** | `/vnr-bakit:ba_review_wiki` | `vnr-wiki/ba/wiki/` | `vnr-wiki/ba/reports/` (kèm fix plan tái cấu trúc nếu có lỗi cấu trúc thuần) + `vnr-wiki/ba/reviews/` |
| **ba_userflow** | `/vnr-bakit:ba_userflow <Feature_ID>` | `vnr-wiki/ba/wiki/04-Epics/` (PBI đã delivery, tra qua `pbi-folder-map.md`) | `vnr-wiki/ba/userflows/{Epic}/{Feature_ID}-userflow.md` + `vnr-wiki/ba/reports/` |
| **ba_review** | `/vnr-bakit:ba_review` | `.specify/specs/{PBI_ID}/spec.md` | Gate verdict PASS/FAIL + `vnr-wiki/ba/reports/` + `vnr-wiki/ba/reviews/` |
| **ba_delivery** | `/vnr-bakit:ba_delivery` | PBI ID (đã có spec) + cấu hình TFS trong `.env` | TFS Work Item tạo/cập nhật (toàn bộ spec.md → Description) + mapping PBI_ID↔TFS ID ghi vào `pbi-folder-map.md` + `vnr-wiki/ba/reports/` |
| **ba_pipeline** | `/vnr-bakit:ba_pipeline` | PBI ID · `status [scope]` · `run <scope>` | Bảng trạng thái vòng đời PBI + gọi skill kế tiếp phù hợp + `vnr-wiki/ba/reports/pipeline-*.md` + `review-guide-*.md` (mode `run`) |

---

## Thư mục

```
vnr-wiki/ba/
├── raw/                     ← bản gốc chuẩn hoá (ba_raw)
│   ├── _index.md            ← index toàn bộ raw
│   └── 04-Epics/{Epic}/{Feature}/
│       ├── {PBI_ID} — Tên.md   ← raw file
│       └── mockups/            ← ba_raw tự tạo sẵn (kèm .gitkeep), BA chỉ cần thả ảnh vào
│           ├── {alias}-list.png
│           ├── {alias}-create.png
│           ├── {alias}-edit.png
│           ├── {alias}-detail.png
│           └── {alias}-dialog.png
├── wiki/                    ← kho tri thức đã chắt lọc — source of truth (Obsidian vault)
│   ├── _index.md            ← MOC-of-MOCs: wikilink theo Epic, không liệt kê phẳng PBI
│   └── 04-Epics/{Epic}/{Feature}/
│       └── _index.md        ← MOC cấp Feature: bảng Backlog Items, cột ID là wikilink
├── userflows/               ← business user flow theo Feature (ba_userflow) — living doc, ghi đè mỗi lần chạy
│   └── {Epic}/
│       └── {Feature_ID}-userflow.md
├── reports/                 ← báo cáo chuẩn sau mỗi lần chạy skill
│   ├── raw-[scope]-[date].md
│   ├── wiki-[scope]-[date].md
│   ├── analyst-[PBI_ID]-[date].md
│   ├── review-[scope]-[date].md          ← ba_review_wiki (kèm fix plan tái cấu trúc nếu có)
│   ├── review-spec-[scope]-[date].md     ← ba_review
│   ├── pipeline-[scope]-[date].md        ← ba_pipeline (mode run/single)
│   ├── review-guide-[scope]-[date].md    ← ba_pipeline (mode run — 4-bước review nhanh, ngoài Obsidian vault)
│   ├── userflow-[Feature_ID]-[date].md   ← ba_userflow
│   └── wiki-restructure-[scope]-[date].md ← ba_wiki (mode restructure)
└── reviews/                 ← báo cáo chi tiết từ ba_review_wiki + ba_review
    ├── review-summary-[date].md
    ├── review-detail-[scope]-[date].md         ← ba_review_wiki
    └── review-spec-detail-[scope]-[date].md    ← ba_review

.specify/specs/{PBI_ID}/
└── spec.md                  ← spec sẵn sàng cho dev (ba_analyst)
```

### Cấu trúc nội bộ plugin

```
vnr-bakit/
├── memory/                  ← tri thức nạp vào context / sổ cái
│   ├── language-rules.md    ← chính sách ngôn ngữ (VI-first, giữ term EN)
│   ├── rules.md             ← luật nghiệp vụ MUST/MUST NOT (R1–R11, S1–S9) — TĨNH, nạp memory[]
│   ├── glossary.md          ← từ điển thuật ngữ domain — TĨNH, nạp memory[]
│   ├── decisions.md         ← sổ cái quyết định (ba_decision ghi — RAW/FREE tay hoặc AUTO tự động) — APPEND-ONLY, KHÔNG nạp
│   └── judgement-log.md     ← sổ cái phán xét (ba_analyst append) — APPEND-ONLY, KHÔNG nạp
├── templates/               ← mọi mẫu deliverable của plugin — tự chứa, xem templates/README.md
│   ├── README.md                     ← catalog: skill nào bàn giao artifact gì, mẫu ở đâu
│   ├── raw-file-template.md          ← mẫu raw file (11 sections), dùng bởi ba_raw
│   ├── spec-template.md              ← mẫu spec.md (5 section I–V), dùng bởi ba_analyst / ba_review
│   ├── decision-record.md            ← format 1 entry của decisions.md
│   ├── judgement-entry.md            ← format 1 entry của judgement-log.md
│   ├── review-spec-detail-entry.md   ← format 1 block PBI trong review-spec-detail-*.md
│   ├── review-wiki-detail-entry.md   ← format 1 block file trong review-detail-*.md
│   ├── review-guide-template.md      ← mẫu Review Guide 4-bước, dùng bởi ba_pipeline (mode run)
│   ├── .env.example                  ← mẫu cấu hình `.env` (WIKI_ROOT/SPECS_ROOT/TFS...)
│   ├── wiki/                         ← 6 mẫu wiki entry theo loại, dùng bởi ba_wiki / ba_analyst / ba_review_wiki
│   │   ├── overview.md
│   │   ├── user-stories.md
│   │   ├── business-rules.md
│   │   ├── acceptance-criteria.md
│   │   ├── workflow.md
│   │   └── glossary.md
│   └── erd/                          ← 2 mẫu ERD, dùng bởi ba_analyst (xem references/erd-convention.md)
│       ├── feature-erd.md
│       └── overall-erd.md
├── agents/                  ← subagent độc lập (kiểm chứng / review song song)
│   ├── ba-consistency-verifier.md
│   ├── ba-spec-reviewer.md
│   └── ba-duplicate-scanner.md
├── references/              ← reference dùng chung (pbi-size-rules, report-template)
├── scripts/                 ← script bảo trì/audit plugin (không chạy runtime)
│   └── lint-plugin.ps1      ← audit citation chết / version lệch / path cũ (xem R11 bên dưới)
└── skills/                  ← 9 skill (ba_raw, ba_decision, ba_analyst, ba_wiki,
                                 ba_review, ba_review_wiki, ba_delivery, ba_pipeline, ba_userflow)
```

> **Nguyên tắc memory (quan trọng):** `rules.md` / `language-rules.md` / `glossary.md` là tri thức **tĩnh** → nạp vào context qua `plugin.json → memory[]`. `decisions.md` / `judgement-log.md` là **sổ cái append-only lớn dần** → skill *ghi vào* và chỉ *đọc lát cắt liên quan*, **không** nạp toàn bộ (tránh phình context/đốt token).
>
> **Bảo trì bắt buộc:** khi sửa bất kỳ file nào trong `vnr-bakit/` (skills, templates, README, CHANGELOG, agents, references) làm thay đổi luật/quy ước/thuật ngữ, phải cập nhật file `memory/` liên quan trong cùng lần sửa + bump version theo `CHANGELOG.md` — chi tiết xem `memory/rules.md` §R11. Gợi ý: chạy `scripts/lint-plugin.ps1` sau khi sửa để tự phát hiện citation chết / version lệch / path cũ còn sót, trước khi tự rà tay.

### Quy ước Obsidian cho `vnr-wiki/ba/wiki/`

`vnr-wiki/ba/wiki/` là 1 Obsidian vault. Wiki do `ba_wiki`/`ba_analyst` sinh ra (từ bản này trở đi) tuân theo:

- **Wikilink `[[...]]`** cho mọi liên kết nội bộ giữa các note — không dùng markdown link `[text](path)`.
- **`tags` frontmatter** — mọi note có `wiki/<type>`, note thuộc Epic/Feature có thêm `epic/<EPIC_ID>` / `feature/<FEATURE_ID>`.
- **Breadcrumb** — note trong `04-Epics/{Epic}/{Feature}/` mở đầu bằng 1 dòng wikilink trỏ ngược lên Feature → Epic → Wiki Index.
- **`_index.md` là MOC (Map of Content)** 2 cấp: top-level nhóm theo Epic (không liệt kê phẳng PBI), Feature-level liệt kê Backlog Items với wikilink.

Chi tiết đầy đủ: `memory/language-rules.md` §Quy ước liên kết & chỉ mục (Obsidian). **Không retrofit** 400+ file wiki cũ — chúng tự chuyển dần khi `ba_wiki`/`ba_analyst` chạy lại và MERGE.

---

## Sử dụng

### ba_raw — Tiếp nhận tài liệu vào raw

**Không cần nhớ lệnh phụ** — gõ `/ba_raw` rồi cung cấp nội dung theo bất kỳ cách nào:

```
/ba_raw  →  paste TFS URL      : http://hcm-srv-tfscore:8080/.../edit/2935
/ba_raw  →  gõ TFS ID          : 2935  hoặc  #2935
/ba_raw  →  paste TFS content  : (copy từ TFS web)
/ba_raw  →  mô tả tự do        : "cần tính năng CRUD danh mục X..."
/ba_raw  →  (không gõ gì)      : skill hỏi BA từng bước
```

Skill tự nhận dạng loại input và xử lý phù hợp:

| Input | Xử lý |
|---|---|
| TFS URL hoặc ID số | Tự fetch qua REST API (NTLM auth), lấy đủ fields + parent Feature |
| TFS content (paste) | Parse mapping field → section |
| Mô tả tự do | Hỏi thêm 2 lần để điền đủ template |

Ngoài ra, sync từ `src/Bussiness/`:

```bash
/vnr-bakit:ba_raw sync all              # Toàn bộ src/Bussiness/ → raw
/vnr-bakit:ba_raw sync-src 04-Epics     # Giới hạn thư mục con
/vnr-bakit:ba_raw from-src E01-F02/     # Path cụ thể
```

#### Wiki Similarity Scan (tự động)

Khi tạo raw mới, skill **tự động quét `vnr-wiki/ba/wiki/_index.md`** để phát hiện:

| Kết quả | Hành vi |
|---|---|
| **DUPLICATE** — cùng PBI ID đã tồn tại | ⛔ BLOCK — hiện 3 options: dừng / REVIEW mode / ghi đè |
| **SIMILAR** — cùng Feature + domain keyword overlap (score ≥ 55) | ⚠️ WARN trong checkpoint, tiếp tục tự động |
| **RELATED** — cùng Epic hoặc keyword liên quan (score 20–54) | 💡 Im lặng, thêm vào Related Evidence |

Kết quả được điền tự động vào section `## Related Evidence` của raw file:
```markdown
### 🔍 Wiki liên quan
| Loại | Wiki | Feature | Ghi chú |
|------|------|---------|---------|
| 🟡 SIMILAR | [E03-F01-PBI10 — Phê duyệt nhiều cấp.md](...) | E03-F01 | Cùng domain "phê duyệt" — kiểm tra AC trùng |
| 🟢 RELATED | [E03-F01 SPEC.md](...) | E03-F01 | BR-09: kết quả không thể sửa |
```

#### Questions theo 5W1H + Priority (tự động)

Raw file được sinh với `## Questions` chứa câu hỏi mở tự động theo framework **5W1H** (WHY → WHO → WHAT → WHEN → WHERE → HOW → HOW MUCH), áp dụng 7 quy tắc đặt câu hỏi và nhận dạng **Domain Pattern Triggers** từ từ khoá trong PBI.

Mỗi câu hỏi được phân loại Priority để BA biết câu nào cần trả lời trước:

| Priority | Ý nghĩa |
|---|---|
| 🔴 BLOCKING | Chưa có answer = không viết được spec. Hỏi ngay. |
| 🟠 IMPORTANT | Cần trước sprint planning nhưng không block viết spec |
| 🟢 NICE-TO-HAVE | Có thể defer sang refinement sau |

```markdown
| # | Question | Owner | Priority | Status | Answer |
|---|---|---|---|---|---|
| Q1 | GAP tính theo công thức nào? | BA | 🔴 BLOCKING | Open | |
| Q2 | Quản lý xem team mình hay toàn công ty? | BA | 🔴 BLOCKING | Open | |
| Q3 | Nếu nhân viên chưa đánh giá → có xuất hiện trong danh sách không? | BA | 🟠 IMPORTANT | Open | |
| Q4 | Có hiển thị lịch sử GAP các kỳ trước không? | BA | 🟢 NICE-TO-HAVE | Open | |
```

BA điền cột `Answer` trực tiếp vào raw file. Khi chạy `ba_analyst`, câu trả lời được đọc và tích hợp tự động — không cần hỏi lại.

#### Mockup (tuỳ chọn) — đặt ảnh để ba_analyst sinh UI trung thực

Sau khi ghi raw file, skill **tự tạo sẵn thư mục `mockups/`** (kèm `.gitkeep`) cạnh raw file và hiển thị hướng dẫn đặt mockup — BA không cần tự tạo folder, không cần hỏi thêm, chỉ cần kéo-thả ảnh vào:

```
vnr-wiki/ba/raw/04-Epics/{Epic}/{Feature}/
├── {PBI_ID} — Tên PBI.md   ← raw file
└── mockups/                ← đã tạo sẵn (kèm .gitkeep)
    ├── {alias}-list.png     ← màn hình danh sách
    ├── {alias}-detail.png   ← màn hình chi tiết
    ├── {alias}-create.png   ← form tạo mới
    ├── {alias}-edit.png     ← form chỉnh sửa
    └── {alias}-dialog.png   ← popup/dialog
```

Định dạng hỗ trợ: `.png` `.jpg` `.jpeg` `.webp`. Không có mockup vẫn chạy được bình thường — `ba_analyst` tự sinh ASCII UI từ nghiệp vụ khi thiếu ảnh. Có thể bổ sung mockup bất kỳ lúc nào trước khi chạy `ba_analyst`.

---

### ba_analyst — Phân tích PBI, sinh wiki + spec + kiểm tra nhất quán

```bash
/vnr-bakit:ba_analyst E01-F02-PBI01          # Phân tích theo PBI ID
/vnr-bakit:ba_analyst split E01-F02-PBI01   # Chỉ đánh giá độ lớn + đề xuất tách
```

1. Đọc raw file (kể cả `## Questions` với Answers BA đã điền) — câu hỏi 🔴 BLOCKING còn Open → hỏi BA ngay trong phiên, không dừng cứng
2. Tìm và đọc wiki liên quan (Feature _index, SPEC, PBI cùng Feature, analysis docs)
3. Phân tích sâu: User Story, AC (theo protocol 4 bước — xem bên dưới), Business Rules, màn hình, phạm vi — mọi kết luận đều gắn nguồn (`raw:` / `wiki:` / `answer:` / `ba:`)
4. **In-Session Clarification (§2.10b)** — gom mọi điểm chưa rõ/đề xuất từ pattern thành 1 bảng, hỏi BA ngay trong phiên (tối đa 2 lượt); câu trả lời ghi ngược vào raw `## Questions`
5. **PBI Size Assessment** — đánh giá độ lớn bằng rubric điểm; nếu L/XL → đề xuất tách và hỏi BA trước khi tiếp tục
6. Tạo/cập nhật wiki PBI + cập nhật wiki liên quan (Feature _index, SPEC nếu cần)
7. Sinh `spec.md` theo template — tên kỹ thuật dùng **PascalCase**; thông tin còn thiếu phát sinh lúc này cũng hỏi BA ngay, không để nhãn chờ
8. **Traceability + Spec Cleanliness Check (§4.3c)** — quét lại toàn bộ spec draft trước khi ghi file: 100% nội dung phải có nguồn, 0 marker chờ xác nhận (`[Cần BA xác nhận]`, câu hỏi mở...)
9. **Post-Spec Size Check** — đọc lại spec vừa sinh, tính lại rubric từ nội dung thực tế; thông báo cho BA nếu PBI vẫn còn lớn
10. **Consistency Check** — quét sibling wikis trong cùng Feature
11. **Auto Quality Gate** — tự động gọi `ba_review [PBI_ID]`, thu về gate verdict PASS/FAIL. Nếu `❌ FAIL` → dừng lại, **không hỏi đẩy TFS**, hướng dẫn BA fix trước
12. Nếu gate không FAIL → hỏi BA: **"Có đồng ý đẩy spec này lên TFS không?"** — nếu đồng ý, tự động gọi `ba_delivery push` mà không cần BA gõ thêm lệnh
13. Ghi báo cáo (kèm `AC Traceability Matrix` và số câu đã hỏi BA trong phiên)

> Chạy từ đầu đến cuối, hỏi BA ngay khi gặp điểm chưa rõ — không cần thoát ra sửa raw rồi chạy lại như trước, trừ khi BA chủ động chọn "dừng" để hỏi stakeholder.
> Dùng `split` mode khi chỉ cần đánh giá độ lớn mà không muốn sinh wiki/spec.

#### Split mode

```bash
/vnr-bakit:ba_analyst split E01-F02-PBI01
```

Đọc raw → phân tích nhanh (màn hình, AC, luồng, actor) → tính điểm rubric → đề xuất tách nếu L/XL → hỏi BA 3 lựa chọn. **Không tạo wiki, không tạo spec.** Kết quả hướng dẫn tạo raw cho từng PBI con rồi chạy `ba_analyst` riêng.

#### Spec Overview đầy đủ — đọc là hiểu ngay

Section I (Thông tin chung) của spec được thiết kế để dev/QC/PM biết ngay từ đầu file **cần làm gì, làm ở đâu, làm sau ai**:

| Bảng trong Section I | Nội dung |
|---|---|
| **Thông tin chung** | Tên PBI, loại, mục tiêu, PBI Size (🟢/🟡/🔴), ngày cập nhật |
| **Nguồn tham khảo** | Link đến raw, wiki, SPEC, spec PBI liên quan — 2 cột: **Đường dẫn (TFS)** (link chính, mở trên TFS Web) + **Link repo** (backup relative path) |
| **Màn hình & Navigation** | Alias, path, loại màn hình và click-path để vào từng màn hình (vd: `Menu → Danh mục → Ngân hàng`) |
| **Phụ thuộc PBI** | PBI nào phải done trước (🔴), cùng màn hình cần coordinate (🟡), PBI nào bị unlock (🟢) |

```
Section I — Thông tin chung (Overview)
├── Bảng thông tin + PBI Size
├── Nguồn tham khảo (link TFS + backup link repo)
├── Màn hình & Navigation         ← dev biết vào màn hình bằng cách nào
└── Phụ thuộc PBI (Dependencies)  ← dev biết thứ tự làm việc
```

#### Mỗi thay đổi nghiệp vụ — 1 block đầy đủ, không viết tắt

Section III (Giải pháp đề xuất) mục 4 "Mô tả thay đổi chi tiết" gộp toàn bộ thông tin của 1 thay đổi vào cùng 1 chỗ — đọc 1 block là hiểu trọn vẹn, không phải tra chéo qua section khác:

```
### Thay đổi 1: [Tên thay đổi đầy đủ — không viết tắt kiểu [BS-XX]]
├── #### Màn hình
├── #### Yêu cầu thay đổi   (Thêm mới / Sửa đổi / Loại bỏ)
├── #### Data Dictionary                   ← field bị tác động: bảng/cột, kiểu, [NEW]/[MOD]/[DEL] (hoặc N/A)
├── #### Validate
├── #### Giao diện (Mock UI)              ← Mock UI riêng cho thay đổi này (hoặc N/A)
└── #### Tiêu chí nghiệm thu (AC)          ← Given/When/Then, đánh số liên tục toàn spec
```

Spec **không còn Section "Giao diện (UI/Mockup)" riêng** — chỉ còn 5 section (I → V): I. Thông tin chung, II. Hiện trạng, III. Giải pháp đề xuất, IV. Vùng ảnh hưởng, V. Checklist.

#### Đảm bảo chất lượng đầu ra

| Nguyên tắc | Mô tả |
|---|---|
| **Zero Fabrication — bám sát nguồn** | Mọi nội dung wiki/spec phải gắn `source` về 1 trong 4 nguồn hợp lệ: raw / wiki đã đọc / Answer trong Questions / BA xác nhận trong phiên. Không tự suy diễn, không bịa — kể cả số liệu, giới hạn, thông báo lỗi, field "cho đủ bộ", hành vi UI |
| **Hỏi BA trong phiên, không để nhãn chờ** | Mọi điểm chưa rõ được hỏi BA ngay (gộp thành 1–2 lượt, kèm đề xuất mặc định), câu trả lời ghi ngược vào raw `## Questions`. **Spec sinh ra sạch 100%** — không câu hỏi mở, không `[Cần BA xác nhận]`, không nhãn đề xuất chưa duyệt |
| **AC theo protocol 4 bước** | Trích từ raw giữ nguyên ý nghĩa → dẫn xuất có kiểm soát từ BR/User Flow/Answers (mỗi AC chỉ về đúng 1 câu nguồn) → gap scan chỉ phát hiện thiếu (không tự lấp, đưa AC draft cho BA duyệt) → chốt `AC Traceability Matrix` (100% AC có nguồn) |
| **Traceability + Cleanliness Self-Check** | Trước khi ghi `spec.md`, tự quét lại toàn bộ nội dung: 100% truy được nguồn, 0 marker chờ xác nhận. Không đạt thì xử lý ngay trong phiên (hỏi BA / xoá nội dung dở dang) trước khi ghi file |
| **Tuân thủ template** | Wiki theo template `#pbi`; spec theo `spec-template.md`. Không thêm section tự ý, không bỏ section nào |
| **Đường dẫn đầy đủ** | Section I spec có bảng **Nguồn tham khảo** ghi link cho raw, wiki _index, SPEC, PBI liên quan, analysis docs, mockup — và cả **spec của PBI liên quan** nếu tồn tại. Link chính là URL TFS (spec được đưa lên TFS), kèm cột backup relative path trong repo |
| **PascalCase** | Tất cả tên kỹ thuật trong spec (class, property, method, enum, DTO, event, API param) phải dùng PascalCase. Không áp dụng cho nhãn UI tiếng Việt |

#### Consistency Check (tự động sau khi ghi wiki)

| Loại kiểm tra | Nguồn so sánh | Hành động khi phát hiện |
|---|---|---|
| **BR Conflict** | PBI vs SPEC.md (Feature) | Annotate `🔴` vào `## ⚠️ Phát hiện mâu thuẫn` |
| **AC Contradiction** | PBI vs sibling PBIs | Annotate `🟡` + cross-ref note vào sibling |
| **Scope Overlap** | PBI vs sibling PBIs | Log vào báo cáo — không ghi vào wiki (bình thường) |
| **Stale References** | PBI text vs wiki/_index.md | Annotation inline `[⚠️ Ref: không tìm thấy]` |
| **Screen Conflict (B5)** | PBI hiện tại vs spec đã tồn tại trong `.specify/{SPECS_ROOT}/` (fallback: wiki PBI nếu spec chưa tồn tại) | ⚠️ HIGH — annotate + chờ BA xác nhận [1]/[2]/[3] mới tiếp tục |

**Safety rules:** Không bao giờ xoá nội dung, không rewrite AC/BR, không sửa SPEC.md, không cascade kiểm tra quá 1 level. Tool chỉ annotate — BA là người quyết định và xử lý.

---

### ba_wiki — Chắt lọc hàng loạt raw → wiki

```bash
/vnr-bakit:ba_wiki sync all                  # Toàn bộ raw/ → wiki
/vnr-bakit:ba_wiki sync 04-Epics             # Thư mục con
/vnr-bakit:ba_wiki sync E01-F01-PBI03.md     # 1 file cụ thể
/vnr-bakit:ba_wiki report                    # Chỉ liệt kê, không ghi
/vnr-bakit:ba_wiki restructure E04_IDP       # Áp dụng fix plan tái cấu trúc từ ba_review_wiki
```

> CREATE mới hoặc MERGE thông minh: giữ phần BA đã bổ sung tay trong wiki,
> chỉ cập nhật phần delta từ raw. Đánh dấu conflict nếu cùng section bị thay đổi cả 2 phía.

> `restructure <file|folder>` là luồng riêng — đọc fix plan (`restructure_action`) mới nhất từ báo cáo `ba_review_wiki`, hiển thị **checkpoint xác nhận từng file** trước khi ghi, chỉ sửa vị trí/cấp heading/chèn placeholder cho section thiếu — **không đụng nội dung prose**, không dùng lại pipeline sync CREATE/MERGE. Xem `skills/ba_wiki/references/restructure-rules.md`.

---

### ba_review_wiki — Kiểm tra 3 chiều chất lượng wiki

```bash
/vnr-bakit:ba_review_wiki all               # Toàn bộ wiki
/vnr-bakit:ba_review_wiki pbi               # Chỉ PBI/User Story
/vnr-bakit:ba_review_wiki spec              # Chỉ SPEC.md / OUTPUT.md
/vnr-bakit:ba_review_wiki E04_IDP           # Epic/thư mục cụ thể
/vnr-bakit:ba_review_wiki E01-F01-PBI01.md  # 1 file cụ thể
```

3 chiều kiểm tra:

| Chiều | Câu hỏi cốt lõi |
|---|---|
| 🔍 Điểm mờ | Có chỗ nào mơ hồ, nhiều cách hiểu, thiếu điều kiện không? |
| 📋 Template | Có đúng cấu trúc template chuẩn, đủ sections, frontmatter hợp lệ không? |
| 📚 Nguồn tri thức | Dev/QC đọc xong tự làm được không, có mâu thuẫn với wiki liên quan không? |

Kết quả mỗi file: **✅ Đạt** / **⚠️ Cần xem lại** / **❌ Không đạt** + gợi ý fix cụ thể.

> Với lỗi **cấu trúc thuần** (thiếu section / sai thứ tự / sai heading level), báo cáo kèm thêm "Đề xuất tái cấu trúc" — fix plan máy đọc được (`restructure_action`) để `/vnr-bakit:ba_wiki restructure <file|folder>` thực thi. `ba_review_wiki` vẫn chỉ đọc và báo cáo, không tự ghi vào `wiki/`.

---

### ba_review — Quality gate cho spec.md trước khi giao dev / push TFS

```bash
/vnr-bakit:ba_review E01-F02-PBI01   # Kiểm tra 1 spec
/vnr-bakit:ba_review all             # Toàn bộ .specify/specs/**/spec.md
/vnr-bakit:ba_review E01-F02         # Theo Epic/Feature (prefix PBI_ID)
```

Thư mục spec thật dạng `.specify/specs/[PBI_ID] — {Tên}/spec.md` (không bao giờ đổi tên theo TFS ID). Nếu glob theo prefix `[PBI_ID]*` không khớp, `ba_review` tự tra `ba_delivery/references/pbi-folder-map.md` để tìm đúng thư mục trước khi báo lỗi thiếu spec.

4 chiều kiểm tra:

| Chiều | Câu hỏi cốt lõi |
|---|---|
| 📐 Cấu trúc & Template | Đúng cấu trúc `spec-template.md` (5 section, không có Section "Giao diện" tách riêng), mỗi thay đổi nghiệp vụ 1 block đầy đủ 6 sub-heading (Mô tả + Data Dictionary + Validate + Mock UI + AC), đặt tên không viết tắt? |
| 🔤 Naming & DB Convention | Tên kỹ thuật PascalCase? Tên bảng/cột DB snake_case + đúng PostgreSQL type theo `db-convention.md`? |
| 📋 Nội dung & Truy vết | AC đủ, đánh số liên tục theo Given/When/Then? Data Dictionary có ở từng thay đổi tác động dữ liệu (nhất quán layer Database)? Mock UI có ở từng thay đổi liên quan UI? Phạm vi thi công rõ layer? Nguồn tham khảo/Dependencies đủ 2 cột link (TFS + repo), file có thật? |
| 🚫 Rò rỉ nội bộ & Toàn vẹn | Còn sót ký hiệu Q/D? DoD tick có trung thực? Còn dùng ký hiệu viết tắt `[BS-XX]` để đặt tên thay đổi? |

Kết quả mỗi spec: **✅ PASS** / **⚠️ PASS WITH WARNING** / **❌ FAIL** + gợi ý fix cụ thể. Gate FAIL nghĩa là spec không nên chuyển dev hoặc push TFS cho đến khi hết Blocker.

> Chỉ đọc và báo cáo — không tự sửa `spec.md`. Sửa spec là việc của BA (trực tiếp) hoặc chạy lại `ba_analyst` sau khi cập nhật raw/wiki.

---

### ba_delivery — Đồng bộ spec ↔ TFS Work Items

```bash
/vnr-bakit:ba_delivery push E01-F02-PBI01   # Tạo hoặc cập nhật TFS Work Item từ spec
/vnr-bakit:ba_delivery pull E01-F02-PBI01   # Lấy trạng thái TFS về spec
/vnr-bakit:ba_delivery status E01-F02-PBI01 # Xem TFS state, không ghi file
/vnr-bakit:ba_delivery sync E01-F02-PBI01   # Push rồi pull (đồng bộ 2 chiều)
```

**Yêu cầu:** `spec.md` đã tồn tại tại `.specify/specs/[PBI_ID] — {Tên}/spec.md` (chạy `ba_analyst` trước). Thư mục này không bao giờ đổi tên theo TFS ID; nếu cần, `ba_delivery` tự tra `references/pbi-folder-map.md` để tìm đúng vị trí — không cần BA tự nhớ path mới.

#### Cấu hình (.env tại gốc project)

```env
TFS_URL=http://hcm-srv-tfscore:8080/tfs/DefaultCollection/VNR.Successor
TFS_PAT=<personal_access_token>        # Bỏ dòng này để dùng Windows NTLM
TFS_API_VERSION=2.0                    # Optional — default 2.0
TFS_WORK_ITEM_TYPE=Product Backlog Item # Optional
TFS_AREA_PATH=VNR.Successor            # Optional
TFS_ITERATION_PATH=VNR.Successor       # Optional
```

> **Alternative** — nếu TFS instance khác không gộp sẵn collection/project vào URL, tách riêng:
> ```env
> TFS_URL=http://hcm-srv-tfscore:8080
> TFS_COLLECTION=tfs/DefaultCollection
> TFS_PROJECT=VNR.Successor
> ```

#### Luồng push

1. Đọc `.env` → validate config → test kết nối
2. Đọc **toàn bộ nội dung `spec.md`** — không chỉ Section I/III. Toàn văn spec (Markdown → HTML) là **nguồn duy nhất** đưa lên TFS `System.Description` (bao gồm Mục tiêu, Giải pháp, Mock UI, AC...) — không còn PATCH riêng `Microsoft.VSTS.Common.AcceptanceCriteria` hay `Customize.VNR.ReqDescription`
3. **Xây dựng TFS tree** (EPIC → FEATURE → PBI) — tra theo 3 tầng:
   - Tầng 1: `tfs-tree-rules.md` (rule đã lưu → dùng ngay)
   - Tầng 2: wiki local + TFS WIQL query
   - Tầng 3: hỏi BA, đề xuất rule, **lưu rule vào `tfs-tree-rules.md`** cho lần sau
4. Kiểm tra TFS ID đã có chưa → CREATE (POST) hoặc UPDATE (PATCH), gắn parent link đúng tree
5. **Ghi mapping PBI_ID ↔ TFS ID** — sau CREATE/UPDATE/PULL/SYNC thành công, thư mục `.specify/specs/{PBI_ID} — {Tên}/` giữ nguyên (không bao giờ đổi tên theo TFS ID); mapping `PBI_ID ↔ TFS_ID` ghi vào `references/pbi-folder-map.md` để tra cứu nhanh
6. Ghi TFS ID, URL, State ngược vào `spec.md` Section I và `raw` file `## Source`
7. Ghi báo cáo

> **Không tự sửa link chéo** ở các spec khác đang trỏ tới thư mục PBI này (vd bảng "Phụ thuộc PBI") — các link đó chỉ được cập nhật khi chính file chứa link được `ba_analyst`/`ba_delivery` ghi lại ở lần sau.

#### TFS Tree tự học

`ba_delivery` duy trì file `skills/ba_delivery/references/tfs-tree-rules.md` — mapping `code → TFS ID`:

```
Lần đầu gặp Epic/Feature mới → tra 3 tầng → hỏi BA nếu cần
BA nhập TFS ID → skill lưu rule → lần sau dùng ngay không hỏi
```

```
📁 Epic    : [E01] Thiết lập nền tảng  (TFS #1001) ← từ rule
  📁 Feature : [E01-F02] Đánh giá      (TFS #1067) ← từ rule
    📄 PBI   : [E01-F02-PBI03] ...     (TFS #?)    ← sẽ CREATE
```

BA cũng có thể tự thêm rule thủ công vào file bất kỳ lúc nào.

#### Luồng pull

1. Đọc TFS ID từ spec/raw → gọi GET API
2. Hiển thị diff metadata (State, Assigned, Changed Date) — xác nhận trước khi ghi
3. Cập nhật **chỉ metadata TFS** trong spec — không động đến nội dung nghiệp vụ

#### An toàn

- **Không ghi đè nội dung nghiệp vụ** khi pull — chỉ cập nhật metadata TFS trong Section I
- **Không lưu credentials** vào file bất kỳ
- **Luôn checkpoint** trước khi ghi, hiển thị diff rõ ràng
- **Không xóa Work Item** — skill chỉ tạo và cập nhật

---

### ba_pipeline — Điều phối vòng đời PBI qua các skill

```bash
/vnr-bakit:ba_pipeline E01-F02-PBI01   # Phát hiện stage của PBI → chạy tiếp bước kế
/vnr-bakit:ba_pipeline status          # Bảng trạng thái toàn bộ PBI (chỉ đọc)
/vnr-bakit:ba_pipeline status E01-F02  # Giới hạn Epic/Feature
/vnr-bakit:ba_pipeline run all         # Batch: chạy bước kế cho mọi PBI đang sẵn sàng
```

**Stateless** — không có file trạng thái riêng; stage của mỗi PBI được suy hoàn toàn từ artifacts trên đĩa (raw, bảng Questions, spec.md, báo cáo review, TFS metadata). BA sửa tay file nào, pipeline vẫn nhìn thấy đúng thực tế. Thư mục spec luôn giữ dạng `{PBI_ID} — {Tên}` (không bao giờ đổi tên theo TFS ID); pipeline lấy PBI_ID bằng glob prefix, dùng `ba_delivery/references/pbi-folder-map.md` làm fallback khi glob không khớp.

Vòng đời 7 stage:

| Stage | Điều kiện phát hiện | Hành động của pipeline |
|---|---|---|
| `S0 NEW` | Chưa có raw file và không có `spec.md` | Hỏi nguồn → `ba_raw` |
| `S1 WAITING_BA` ⏸ | Còn câu hỏi 🔴 BLOCKING `Open` trong raw | Dừng — liệt kê câu hỏi + path file |
| `S2 READY_FOR_ANALYSIS` ▶ | Raw đủ Answers, chưa có spec | `ba_analyst` (tự kéo quality gate + hỏi delivery) |
| `S3 REVIEW_STALE` ▶ | Spec có nhưng chưa review / spec sửa sau lần review cuối | `ba_review` |
| `S4 FIX_NEEDED` ⏸ | Quality gate `❌ FAIL` | Dừng — trích Blocker + 2 đường sửa |
| `S5 READY_FOR_DELIVERY` 🟢 | Gate PASS/⚠️, spec chưa có TFS ID | Hỏi BA → `ba_delivery push` |
| `S6 DELIVERED` ✅ | Spec Section I có TFS Work Item | Chỉ báo cáo; gợi ý `pull`/`sync` nếu cần |

3 điểm dừng chờ con người (`⏸`/`🟢`) là **kết quả hợp lệ**, không phải lỗi — pipeline luôn nói rõ đang chờ gì, ở file nào, làm gì tiếp.

Batch (`run`): chỉ tự chạy stage an toàn (S2/S3), PBI đang chờ người được liệt kê riêng, câu hỏi đẩy TFS gom về hỏi 1 lần cuối batch. Trên 3 PBI → mỗi PBI chạy qua subagent riêng để giữ ngữ cảnh gọn.

**Song song hoá (chỉ bước đọc):** phát hiện stage trên scope lớn (> 8 PBI) chia nhóm ~5-6 PBI/nhóm, mỗi nhóm chạy qua 1 subagent song song (read-only, không cần hook). Bước thực thi `ba_analyst`/`ba_review` vẫn **tuần tự** — không đổi, vì các skill con ghi đè `_index.md`/report version counter dùng chung.

**Review Guide (mode `run`, artifact mới):** khi có ≥ 1 PBI thực sự chạy skill con thành công trong batch, `ba_pipeline` tự sinh thêm `vnr-wiki/ba/reports/review-guide-[scope]-[date]-v[N].md` — giúp BA review nhanh nhiều spec cùng lúc theo 4 góc nhìn cố định thay vì mở từng file:

1. **Overview** — luồng đi, PBI nào ứng với scope gì, stage sau batch
2. **Theo Role** — nhóm PBI theo actor/role trong User Story
3. **ERD** — tham chiếu ERD Feature đã có sẵn (raw + wiki nếu đã sync), không derive lại
4. **Edge case quan trọng** — AC đáng chú ý theo annotation Consistency Check + heuristic từ khoá

Dữ liệu trích xuất **song song** (1 subagent/PBI, read-only), tổng hợp và ghi file **tuần tự** (1 lần duy nhất). Review Guide nằm ở `vnr-wiki/ba/reports/` — **ngoài** Obsidian vault `wiki/` — nên chỉ dùng markdown link thường, không dùng wikilink, và không sửa bất kỳ file nào trong `wiki/` (xem `templates/review-guide-template.md`).

---

### ba_userflow — Business user flow theo Feature (sau delivery)

```bash
/vnr-bakit:ba_userflow E01-F02   # Tổng hợp flow cho toàn bộ PBI đã delivery trong Feature E01-F02
```

> Skill **độc lập, BA tự gọi** — không tự động chạy sau `ba_delivery`. Dễ nhầm với `ba_pipeline` (mode `run`): `ba_pipeline` vẽ **dependency graph** giữa PBI trong 1 batch; `ba_userflow` vẽ **business user journey** (Actors, màn hình, luồng thao tác) tổng hợp từ PBI đã delivery.

**"Đã delivery"** = PBI có mặt trong `skills/ba_delivery/references/pbi-folder-map.md` với TFS ID (ghi bởi `ba_delivery` sau khi push thành công) — không dựa vào `State` trong wiki PBI (phản ánh tiến độ dev, không phải mốc delivery). Không có PBI nào đã delivery trong Feature → dừng sớm, không lỗi.

Với mỗi PBI đã delivery, đọc bảng "## Màn hình liên quan" (Path + Navigation đã resolve) và `Business Rules`/`User Story` trong wiki, cộng thêm "Phụ thuộc PBI" trong spec để xác định thứ tự flow. Sinh:

- **Living document** (luôn ghi đè, không versioning): `vnr-wiki/ba/userflows/{Epic}/{Feature_ID}-userflow.md` — Actors, sơ đồ mermaid, bảng Main Flow, Exception Flow (chỉ khi có căn cứ rõ), Related PBIs
- Báo cáo versioned tại `vnr-wiki/ba/reports/`

> Không tự vẽ quan hệ màn hình không có căn cứ trong dữ liệu nguồn (Navigation đã resolve hoặc thứ tự phụ thuộc PBI) — thiếu Path/Navigation thì liệt kê vào "Ghi chú thiếu dữ liệu", không suy đoán. Không ghi vào `vnr-wiki/ba/wiki/` — giữ đúng ranh giới, `ba_wiki` là chủ sở hữu duy nhất của thư mục đó.

---

## Cài đặt

Plugin đã được đăng ký trong `.claude/settings.json` của project.
