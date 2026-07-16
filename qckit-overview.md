# vnr-qckit

Claude Code plugin cho VNR Playwright QC automation.

---

## Mục lục

- [Cài đặt](#cài-đặt)
- [Cấu trúc plugin](#cấu-trúc-plugin)
- [Tổng quan kiến trúc](#tổng-quan-kiến-trúc)
- [Các skill và lệnh](#các-skill-và-lệnh)
- [Luồng thực thi theo giai đoạn](#luồng-thực-thi-theo-giai-đoạn)
- [Chi tiết từng skill](#chi-tiết-từng-skill)
  - [Giai đoạn 1 — Cài đặt & Khởi tạo](#giai-đoạn-1--cài-đặt--khởi-tạo)
    - [qc_pre](#skill-qc_pre--orchestrator)
    - [qc_setup](#skill-qc_setup--internal)
    - [qc_basepage](#skill-qc_basepage--internal)
    - [qc_login_discover](#skill-qc_login_discover)
  - [Giai đoạn 2 — Khám phá Ứng dụng](#giai-đoạn-2--khám-phá-ứng-dụng)
    - [qc_detect_component](#skill-qc_detect_component)
    - [qc_component_rule](#skill-qc_component_rule)
    - [qc_user_flow](#skill-qc_user_flow)
  - [Giai đoạn 3 — Mapping Page Object](#giai-đoạn-3--mapping-page-object)
    - [qc_map_flow](#skill-qc_map_flow)
    - [qc_url_page_map](#skill-qc_url_page_map)
    - [qc_sub-system-map](#skill-qc_sub-system-map)
  - [Giai đoạn 4 — Sinh Test Case](#giai-đoạn-4--sinh-test-case)
    - [qc_generate](#skill-qc_generate)
  - [Giai đoạn 5 — Chạy Test (Automation + Manual + UI)](#giai-đoạn-5--chạy-test-automation--manual--ui)
    - [qc_auto_test](#skill-qc_auto_test)
    - [qc_manual_test](#skill-qc_manual_test)
    - [qc_ui_check](#skill-qc_ui_check)
  - [Giai đoạn 6 — Phân loại Kết quả](#giai-đoạn-6--phân-loại-kết-quả)
    - [qc_triage](#skill-qc_triage)
  - [Giai đoạn 7 — Raise Bug, Report & Follow-up](#giai-đoạn-7--raise-bug-report--follow-up)
    - [qc_raise_task](#skill-qc_raise_task)
    - [qc_report](#skill-qc_report)
    - [qc_follow_up](#skill-qc_follow_up)
  - [Giai đoạn 8 — Đẩy kết quả lên Git](#giai-đoạn-8--đẩy-kết-quả-lên-git)
    - [qc_push_result](#skill-qc_push_result)
- [Bảng Input/Output nhanh](#bảng-inputoutput-nhanh)
- [Cấu trúc thư mục output](#cấu-trúc-thư-mục-output)
- [Yêu cầu](#yêu-cầu)
- [Quy ước](#quy-ước)

---

## Cài đặt

### Bước 1 — Thêm marketplace

```bash
claude plugin marketplace add <đường-dẫn-hoặc-repo>
```

**Ví dụ từ local path:**
```bash
claude plugin marketplace add D:/SourceCode/AutomationProcess/vnr-qckit
```

**Ví dụ từ GitHub:**
```bash
claude plugin marketplace add your-org/vnr-qckit
```

### Bước 2 — Install plugin

```bash
claude plugin install vnr-qckit@vnr-qckit --scope project
```

`--scope project` → ghi vào `.claude/settings.json` của project, shared với cả team.

### Bước 3 — Reload trong Claude Code

```
/reload-plugins
```

---

## Cấu trúc plugin

```
vnr-qckit/
│
├── .claude-plugin/
│   ├── plugin.json                  ← Manifest: tên, version, mô tả plugin
│   └── marketplace.json             ← Catalog để self-host marketplace
│
├── .claude/
│   └── settings.local.json          ← Permissions, hooks cục bộ
│
├── .mcp.json                        ← Khai báo MCP server (playwright)
│
├── bin/
│   └── vnr-qckit.js                 ← CLI entry point (npm bin)
│
├── hooks/
│   └── qckit-permissions.js         ← Hook tự động cấp quyền tool
│
├── skills/                          ← Mỗi thư mục con = 1 slash command
│   │
│   ├── playwright_cli/              ← /vnr-qckit:playwright_cli
│   │   ├── SKILL.md                 ← Driver browser qua MCP (internal)
│   │   └── references/              ← Tài liệu tham chiếu Playwright
│   │       ├── request-mocking.md
│   │       ├── running-code.md
│   │       ├── session-management.md
│   │       ├── store-state.md
│   │       ├── test-generation.md
│   │       └── tracing.md
│   │
│   ├── qc_pre/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_pre  (orchestrator)
│   ├── qc_setup/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_setup  (internal)
│   ├── qc_basepage/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_basepage  (internal)
│   │
│   ├── qc_detect_component/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_detect_component
│   ├── qc_component_rule/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_component_rule
│   ├── qc_user_flow/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_user_flow
│   │
│   ├── qc_map_flow/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_map_flow
│   ├── qc_url_page_map/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_url_page_map
│   ├── qc_sub-system-map/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_sub-system-map
│   │
│   ├── qc_generate/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_generate
│   │
│   ├── qc_auto_test/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_auto_test
│   ├── qc_manual_test/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_manual_test
│   ├── qc_ui_check/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_ui_check
│   │
│   ├── qc_triage/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_triage
│   │
│   ├── qc_raise_task/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_raise_task
│   ├── qc_report/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_report
│   ├── qc_follow_up/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_follow_up
│   │
│   ├── qc_login_discover/
│   │   └── SKILL.md                 ← /vnr-qckit:qc_login_discover
│   │
│   └── qc_push_result/
│       └── SKILL.md                 ← /vnr-qckit:qc_push_result
│
├── templates/
│   ├── basepage_template.md         ← Template BasePage.ts (hardcode)
│   └── template-component-rule.md   ← Template format component-rule.md
│
├── prompts/
│   ├── components.md                ← Danh sách Angular component + selector hints
│   ├── components_core.md           ← DOM HTML reference cho Kendo/legacy
│   └── create_catalog.md            ← Prompt sinh data catalog
│
├── helper/
│   └── playwright_cli.md            ← Hướng dẫn dùng playwright-cli MCP
│
├── package.json                     ← npm metadata (bin, files, engines)
├── INSTALL.md                       ← Hướng dẫn cài đặt chi tiết
├── README.md                        ← Tài liệu này
└── VNR-QCKIT-FLOW.md                ← Tài liệu luồng đầy đủ (format, ví dụ)
```

---

## Tổng quan kiến trúc

```
GĐ 1 — CÀI ĐẶT          GĐ 2 — KHÁM PHÁ             GĐ 3 — MAPPING
────────────────         ─────────────────────        ─────────────────────
qc_pre                   qc_detect_component          qc_map_flow
  └─ qc_setup              └─ crawl DOM/component       └─ {AliasPage}.ts
  └─ qc_basepage            └─ component_{alias}.md      └─ {AliasLocator}.ts
  └─ url-aliases.md                                       └─ locator-map.md
qc_login_discover
  └─ auth flow discovery  qc_component_rule
  └─ fingerprints.json      └─ component-rule.md       qc_url_page_map
  └─ user.json                                           └─ url-page-map.md
                           qc_user_flow
                             └─ userflow-{group}.md     qc_sub-system-map
                                                          └─ sub-system-map.json

GĐ 4 — SINH TEST CASE    GĐ 5 — CHẠY TEST (3 nhánh)             GĐ 6 — PHÂN LOẠI
────────────────────     ─────────────────────────────────       ─────────────────────
qc_generate              qc_auto_test (Automation + API)          qc_triage
  └─ testcase.md           └─ lọc TC Auto chưa PASSED               └─ PASS / APP_BUG / INFRA
  └─ datafake.json          └─ data chaining (context)               └─ Severity + Lớp + PIC
  └─ knowledge/*.md          └─ sinh spec.ts + .api.spec.ts          └─ triage-*.md
  └─ _IMPACT_INDEX.json      └─ playwright-cli/-mcp
                             └─ HISTORY.md
                             └─ TỰ GỌI qc_ui_check (trừ --no-ui) ↓
                           qc_manual_test (Manual, gọi riêng)
                             └─ hỏi tester PASS/FAIL/... + TC bổ sung
                           qc_ui_check (UI — Figma, tự động hoặc gọi riêng)
                             └─ figma-mcp + playwright-mcp → ui-check-*.md

GĐ 7 — RAISE BUG / REPORT / FOLLOW-UP        GĐ 8 — PUSH KẾT QUẢ
──────────────────────────────────────       ─────────────────────
qc_raise_task → Bug TFS (Dev/BA)             qc_push_result
qc_report     → report-*.md (RAG, %pass)       └─ git add (scope) → commit → push main
qc_follow_up  → follow-up-*.md (đọc TFS, tuỳ chọn)
```

---

## Các skill và lệnh

| Lệnh | Loại | Mô tả ngắn |
|---|---|---|
| `/vnr-qckit:qc_pre` | Orchestrator | Setup toàn bộ project: Playwright, BasePage, url-aliases.md |
| `/vnr-qckit:qc_setup` | Internal | Cài Playwright + Chromium, tạo playwright.config.ts, global-setup.ts |
| `/vnr-qckit:qc_basepage` | Internal | Tạo/cập nhật BasePage.ts từ template chuẩn |
| `/vnr-qckit:qc_login_discover` | Cài đặt | Phát hiện/cấu hình flow đăng nhập tự động, lưu fingerprint + user.json |
| `/vnr-qckit:qc_detect_component` | Khám phá | Crawl DOM từng màn hình → sinh component_{alias}.md |
| `/vnr-qckit:qc_component_rule` | Khám phá | Tổng hợp selector rule → sinh/cập nhật component-rule.md |
| `/vnr-qckit:qc_user_flow` | Khám phá | Crawl action từng màn hình → sinh userflow-{group}.md |
| `/vnr-qckit:qc_map_flow` | Mapping | Sinh {AliasPage}.ts + {AliasLocator}.ts + locator-map.md |
| `/vnr-qckit:qc_url_page_map` | Mapping | Khớp alias → Page Object đã có → sinh url-page-map.md |
| `/vnr-qckit:qc_sub-system-map` | Mapping | Trích xuất màn hình → group → sinh sub-system-map.json |
| `/vnr-qckit:qc_generate` | Sinh test | Sinh testcase.md, datafake.json, knowledge/*.md từ spec PBI |
| `/vnr-qckit:qc_auto_test` | Chạy test | Chạy TC Auto chưa PASSED, sinh spec.ts có cấu trúc, data chaining, cập nhật kết quả |
| `/vnr-qckit:qc_manual_test` | Chạy test | Ghi nhận kết quả TC Manual (hỏi tester), cho phép bổ sung TC ngoài testcase.md |
| `/vnr-qckit:qc_ui_check` | Chạy test | Đối chiếu UI live vs Figma (structural + visual) → ui-check-*.md |
| `/vnr-qckit:qc_triage` | Phân tích | Gộp kết quả Automation+Manual+UI, phân loại PASS/APP_BUG/INFRA, gán Lớp + PIC, sinh bảng Severity |
| `/vnr-qckit:qc_raise_task` | Raise Bug | Đọc triage mới nhất → tạo Bug TFS, phân tuyến Dev/BA, chống trùng |
| `/vnr-qckit:qc_report` | Report | Tổng hợp report phân tầng (RAG, %pass, đối chiếu TFS) cho EM/Dev/BA |
| `/vnr-qckit:qc_follow_up` | Follow-up | Đọc TFS (sprint/PBI), truy vết Epic, tóm tắt tiến độ Discussion |
| `/vnr-qckit:qc_push_result` | Push | Đẩy kết quả QC (testcase/triage/report) lên nhánh main |
| `/vnr-qckit:playwright_cli` | Driver | Điều khiển browser qua MCP (dùng bởi các skill khác) |

---

## Luồng thực thi theo giai đoạn

```
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 1 — CÀI ĐẶT & KHỞI TẠO  (chạy 1 lần khi init project)      │
│                                                                         │
│  /vnr-qckit:qc_pre                                                      │
│    │                                                                    │
│    ├─ Bước 1 ──► /vnr-qckit:qc_setup                                   │
│    │               ├── Tạo .specify/tests/ + thư mục con               │
│    │               ├── npm install @playwright/test                     │
│    │               ├── Copy Chromium → %LOCALAPPDATA%\pw-chromium\      │
│    │               ├── Tạo tsconfig.json                                │
│    │               ├── Kiểm tra/tạo playwright.config.ts                │
│    │               │     (readEnvFile, headless từ env, REPORT_DIR)     │
│    │               └── Kiểm tra/tạo global-setup.ts                    │
│    │                                                                    │
│    ├─ CHECK 2 ─► Kiểm tra BasePage.ts                                  │
│    │               └── Thiếu → /vnr-qckit:qc_basepage                  │
│    │                     ├── Ghi BasePage.ts từ template               │
│    │                     └── Verify methods bằng Playwright            │
│    │                                                                    │
│    └─ CHECK 3 ─► Crawl navigation từ APP_URL                           │
│                    └── Sinh/cập nhật url-aliases.md                    │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  (Tuỳ chọn) /vnr-qckit:qc_login_discover [url] [--mode] [--env] [--force]│
│    ├── Scan trang đích, nhận dạng loại auth flow (emp-select,          │
│    │    basic-form, email-first, google/microsoft-oauth, otp, ...)    │
│    ├── Thử login + verifyLoginSuccess                                  │
│    ├── Lưu fingerprint → login/fingerprints.json                      │
│    ├── Lưu storageState → user.json                                    │
│    └── Cập nhật .env.{ENV} / global-setup.ts nếu flow đổi              │
│  Dùng khi qc_pre chưa tự login được, hoặc app đổi flow đăng nhập.       │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 2 — KHÁM PHÁ ỨNG DỤNG                                       │
│                                                                         │
│  /vnr-qckit:qc_detect_component [group|alias|--all]                     │
│    ├── Đọc url-aliases.md + component-rule.md + session                 │
│    ├── Mở từng URL, crawl DOM (tối đa 30s/màn hình)                    │
│    └── Sinh .specify/memory/components/component_{alias}.md             │
│                                                                         │
│  /vnr-qckit:qc_component_rule  (chạy sau detect_component)             │
│    ├── Đọc tất cả component_{alias}.md                                  │
│    ├── Tổng hợp component types mới chưa có rule                       │
│    └── Append vào .specify/rules/component-rule.md                      │
│                                                                         │
│  /vnr-qckit:qc_user_flow [alias|group|--all]                            │
│    ├── Crawl action + form fields trên từng màn hình (60s/màn hình)    │
│    ├── Sinh ASCII flow diagram: Group→Alias→Feature→Screen→Action      │
│    └── Ghi .specify/memory/userflow-{group}.md                          │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 3 — MAPPING PAGE OBJECT                                      │
│                                                                         │
│  /vnr-qckit:qc_map_flow [alias|--all|--pbi PBI_ID]                      │
│    ├── Đọc component_temp_{alias}.md + component-rule.md + userflow     │
│    ├── Sinh .specify/tests/pages/{group}/{AliasName}Locator.ts          │
│    ├── Sinh .specify/tests/pages/{group}/{alias}/{AliasName}Page.ts     │
│    └── Sinh .specify/tests/knowledge/{group}/{alias}/locator-map.md     │
│                                                                         │
│  /vnr-qckit:qc_url_page_map                                             │
│    ├── Glob *Page.ts + *Locator.ts trong pages/                         │
│    ├── Khớp alias → Page class theo score >= 0.6                        │
│    └── Sinh .specify/tests/pages/url-page-map.md                        │
│                                                                         │
│  /vnr-qckit:qc_sub-system-map                                           │
│    ├── Parse bảng "Đã có Page Object" trong url-page-map.md             │
│    └── Sinh .specify/memory/sub-system-map.json                          │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 4 — SINH TEST CASE  (per PBI)                                │
│                                                                         │
│  /vnr-qckit:qc_generate <PBI_ID>                                        │
│    ├── Đọc song song: spec.md, plan.md, userflow, domain-knowledge,     │
│    │   mockup ảnh, testcase_template.md (nếu có)                        │
│    ├── Phân tích: màn hình, fields, business rules, nhóm TC, --uutien   │
│    ├── Sinh .specify/specs/{PBI_ID}/testcase.md                          │
│    │    (TC ID: template → {PBI_ID}_{GROUP}_NNN, fallback → TC-NNN)     │
│    ├── Sinh .specify/tests/playwright/{PBI_ID}/datafake.json             │
│    └── Sinh .specify/tests/knowledge/{PBI_ID}/screen-summary.md         │
│               + field-catalog.md                                        │
│               + _IMPACT_INDEX.json (tạo/cập nhật luôn)                 │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 5 — CHẠY TEST TỰ ĐỘNG  (per PBI, lặp lại)                   │
│                                                                         │
│  /vnr-qckit:qc_auto_test <PBI_ID> [--no-ui]                             │
│    ├── Đọc .env → testcase.md → sub-system-map.json                     │
│    ├── Bóc tách Locator.ts + Page.ts per-màn hình                       │
│    ├── Phân tích chuỗi phụ thuộc data giữa TC                           │
│    ├── Cập nhật cột ⭐ trong Mục 4                                      │
│    ├── Load session + login check + save session                        │
│    ├── Sinh playwright/{PBI_ID}/{PBI_ID}.spec.ts (structured)           │
│    │    (import Locator/Page via baseUrl, runtimeContext, describe/test) │
│    ├── Sinh playwright/{PBI_ID}/{TC_ID}.spec.ts (per-TC)                │
│    ├── Sinh playwright/{PBI_ID}/{PBI_ID}.api.spec.ts (bước marker (api))│
│    ├── Discovery [MISSING_SELECTOR] qua mcp browser_snapshot            │
│    │    → cập nhật component_{alias}.md                                 │
│    │    → cập nhật Locator.ts + Page.ts                                 │
│    ├── Thực thi --uutien → p0 → p1 → p2...                              │
│    │    playwright-cli (execution), mcp (discovery + Kendo combobox)    │
│    ├── Data chaining: capture ID/name/URL từ TC sinh data               │
│    ├── Exploratory assertions tự sinh theo loại TC                      │
│    ├── trace per-TC → auto_test_results/traces/TC-{NNN}.zip             │
│    ├── Cập nhật Mục 4 ngay sau mỗi TC                                   │
│    ├── Ghi HISTORY.md (Engine: cli+mcp) + run-summary.md               │
│    └── TỰ ĐỘNG gọi /qc_ui_check {PBI_ID} cho TC (ui) (trừ --no-ui) ──┐ │
└──────────────────────────────────────────────────────────────────────┼─┘
                                   │                                    │
                                   ▼ (song song, nhánh Manual — gọi riêng)│
┌─────────────────────────────────────────────────────────────────────┐ │
│  /vnr-qckit:qc_manual_test <PBI_ID> [--tester][--dev][--ba][--no-raise]│
│    ├── Lọc TC Auto/Manual = Manual chưa kết luận                       │
│    ├── AskUserQuestion: PASSED/FAILED/BLOCKED/SKIPPED/NEEDS REVIEW      │
│    ├── Cho phép khai báo case test tay NGOÀI testcase.md → sinh TC mới │
│    ├── Cập nhật Mục 4 + block từng TC + header đếm                     │
│    ├── Ghi run-manual-*.md + append HISTORY.md (Engine: manual)        │
│    └── FAILED/NEEDS REVIEW → tự gọi /qc_triage rồi /qc_raise_task       │
└─────────────────────────────────────────────────────────────────────┘  │
                                   │                                      │
                                   ▼ (chiều UI — tự động từ qc_auto_test hoặc gọi riêng)
┌─────────────────────────────────────────────────────────────────────────┐
│  /vnr-qckit:qc_ui_check <PBI_ID> [alias] [--figma <url|node-id>]  ◄────┘│
│    ├── Đọc link Figma đầy đủ đã nhúng sẵn trong bước (ui) của testcase.md│
│    ├── figma-mcp: get_figma_data + download_figma_images               │
│    ├── playwright-mcp: chụp UI live + crawl DOM                        │
│    ├── Đối chiếu HYBRID: structural (label/field/nút/cột) + visual     │
│    ├── Phân loại Severity 🔴🟠🟡🟢 / NEEDS REVIEW (spec khác design)   │
│    ├── Sinh ui-check-{PBI_ID}-{DATE}.md (feed cho qc_triage)           │
│    └── Cập nhật cột Trạng thái các TC (ui) trong Mục 4                 │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 6 — PHÂN LOẠI KẾT QUẢ                                       │
│                                                                         │
│  /vnr-qckit:qc_triage <PBI_ID>                                          │
│    ├── Đọc HISTORY.md (Automation + Manual) + ui-check-*.md (UI)       │
│    ├── Trạng thái hợp nhất lấy từ Mục 4 testcase.md (đáng tin nhất)    │
│    ├── Phân loại từng TC: ✅ PASS / 🐛 APP_BUG / 🔧 INFRA / 🔶 Chưa KL │
│    ├── Ưu tiên phân loại INFRA trước (có thể che giấu APP_BUG)         │
│    ├── Gán Lớp (🧩 chức năng/🔌 API/🎨 UI) + PIC (Dev/BA/QC)           │
│    ├── Xác định Severity: 🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low  │
│    ├── Sinh bảng "Phân tuyến xử lý" + mục "Chưa kết luận"              │
│    └── Sinh auto_test_results/triage-{PBI_ID}-{YYYYMMDD}.md            │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 7 — RAISE BUG / REPORT / FOLLOW-UP                          │
│                                                                         │
│  /vnr-qckit:qc_raise_task <PBI_ID> [--dev][--ba][--dry-run]            │
│    ├── Đọc triage-*.md mới nhất (nguồn duy nhất, có cột PIC)           │
│    ├── PIC=Dev → Bug giao Dev; PIC=BA → Bug giao BA (NEEDS REVIEW/UI)  │
│    ├── Tự tìm WI cha (testcase.md) + project/iteration                │
│    ├── Chống trùng (query WI hiện có) trước khi tạo                   │
│    └── Tạo Bug TFS + nhúng chi tiết TC vào Discussion comment          │
│                                                                         │
│  /vnr-qckit:qc_report <PBI_ID | prefix | --all> [--split]              │
│    ├── Đọc triage-*.md + testcase.md + đối chiếu TOÀN BỘ Bug trên TFS  │
│    ├── (tuỳ chọn) đọc follow-up-*.md bổ sung tiến độ Discussion        │
│    ├── Tầng 1: Tóm tắt điều hành (RAG, %pass, go/no-go) cho EM/Product │
│    ├── Tầng 2: Chi tiết bug + trạng thái TFS + repro cho Dev/BA        │
│    └── Sinh report-{PBI}-*.md (SINGLE) hoặc report-{SCOPE}-*.md (tổng) │
│                                                                         │
│  /vnr-qckit:qc_follow_up [--sprint][--pbi][--parent][--all-items]      │
│    ├── Đọc work item trong sprint/PBI trên TFS, truy vết lên Epic      │
│    ├── Dựng cây US → Task/Bug đúng cấu trúc TFS                       │
│    ├── Đọc Discussion ở US/PBI + Bug, tóm tắt tiến độ Dev/BA           │
│    ├── Chỉ ĐỌC TFS + GHI follow-up-*.md — không tạo/sửa work item      │
│    └── (mặc định) đồng bộ dòng "Tiến độ TFS" vào report-*.md đã có     │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 8 — ĐẨY KẾT QUẢ LÊN GIT                                     │
│                                                                         │
│  /vnr-qckit:qc_push_result [PBI_ID|prefix] [--branch][--yes][--dry-run]│
│    ├── Kiểm tra git status/branch → đồng bộ với origin/main            │
│    ├── Xác định phạm vi kết quả QC (testcase/triage/report/...)        │
│    ├── Stage ĐÚNG PHẠM VI (không git add -A)                           │
│    ├── Commit `[QC] [{PBI_ID(s)}]`                                     │
│    └── Xác nhận → push lên main (không bao giờ force-push)             │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                      Fix lỗi → lặp lại GĐ 5 & 6 (rồi GĐ 7 nếu cần)
```

---

## Chi tiết từng skill

---

### Giai đoạn 1 — Cài đặt & Khởi tạo

---

#### Skill: `qc_pre` *(Orchestrator)*

> Lệnh duy nhất cần gọi khi khởi tạo project mới. Tự động gọi `qc_setup` và `qc_basepage`.

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_pre` |
| **Arguments** | *(không có)* |
| **Mục đích** | Orchestrate 3 bước: setup config → tạo BasePage → crawl URL |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/.env` | ✅ | Chứa `ENV=local` (hoặc tên env khác) |
| `.specify/tests/.env.{ENV}` | ✅ | Chứa `APP_URL=http://...` |
| `.specify/tests/url-aliases.md` | — | Đọc nếu đã tồn tại để giữ alias cũ |

**Output:**

| File | Trạng thái | Sinh bởi bước |
|---|---|---|
| `.specify/tests/playwright.config.ts` | Tạo/sửa | Bước 1 (qc_setup) |
| `.specify/tests/global-setup.ts` | Tạo nếu thiếu | Bước 1 (qc_setup) |
| `.specify/tests/tsconfig.json` | Tạo nếu thiếu | Bước 1 (qc_setup) |
| `%LOCALAPPDATA%\pw-chromium\chrome-win\` | Copy | Bước 1 (qc_setup) |
| `.specify/tests/pages/BasePage.ts` | Tạo nếu thiếu | CHECK 2 (qc_basepage) |
| `.specify/tests/url-aliases.md` | Tạo / cập nhật | CHECK 3 (crawl navigation) |

**Luồng xử lý:**
```
Bước 1  → Gọi /vnr-qckit:qc_setup (chờ hoàn thành)
CHECK 2 → Kiểm tra BasePage.ts; thiếu → gọi /vnr-qckit:qc_basepage
CHECK 3 → Đọc APP_URL từ .env → crawl navigation → ghi url-aliases.md
```

**Báo cáo kết quả:**
```
[v] qc_pre hoàn thành
Playwright + Chromium : [v] đã cài
playwright.config.ts  : OK | [edit] đã sửa | [new] đã tạo
global-setup.ts       : OK | [new] đã tạo
BasePage.ts           : EXISTS | CREATED | UPDATED | FAILED
url-aliases.md        : added={n}, updated={n}, unchanged={n}, warning={n}
```

---

#### Skill: `qc_setup` *(Internal)*

> Được gọi tự động bởi `qc_pre`. Có thể chạy độc lập để reset cấu hình.

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_setup` hoặc tự động từ `qc_pre` |
| **Arguments** | *(không có)* |
| **Mục đích** | Cài Playwright + Chromium, kiểm tra/tạo playwright.config.ts và global-setup.ts |

**Input:**

| File/Thư mục | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/.env` | ✅ | Phải tồn tại trước khi chạy |
| `{PLUGIN_DIR}\tools\pw-chromium\chrome-win\` | ✅ | Chromium bundled sẵn trong plugin |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/tests/` (thư mục + node_modules) | Tạo + cài | `@playwright/test` được npm install |
| `.specify/tests/tsconfig.json` | Tạo nếu thiếu | `ES2020`, `commonjs`, `strict: true` |
| `.specify/tests/playwright.config.ts` | Tạo/sửa | headless từ env, readEnvFile, REPORT_DIR, executablePath |
| `.specify/tests/global-setup.ts` | Tạo nếu thiếu | Session login (tự reuse/refresh user.json) |
| `%LOCALAPPDATA%\pw-chromium\chrome-win\` | Copy | Chromium cố định, dùng làm executablePath |

**Luồng xử lý (6 CHECK tuần tự):**
```
CHECK 0 → Tạo .specify/tests/ + runs/ + pages/
           npm install @playwright/test --prefix .specify/tests
           Copy Chromium → %LOCALAPPDATA%\pw-chromium\chrome-win\
           Tạo tsconfig.json nếu thiếu

CHECK 1 → playwright.config.ts tồn tại?
            MISSING → tạo mới với chuẩn (readEnvFile, headless, executablePath, REPORT_DIR)
            OK      → tiếp CHECK 2

CHECK 2 → readEnvFile có trong config?
            MISSING → chèn hàm readEnvFile + đọc baseURL từ .env
            OK      → tiếp CHECK 3

CHECK 3 → headless đọc từ env (PW_HEADLESS)?
            MISSING → sửa thành: (process.env.PW_HEADLESS ?? envVars.PW_HEADLESS ?? 'true') !== 'false'
            OK      → tiếp CHECK 4

CHECK 4 → REPORT_DIR có trong config?
            MISSING → thêm biến reportDir = process.env.REPORT_DIR || timestamp
            OK      → tiếp CHECK 5

CHECK 5 → global-setup.ts tồn tại?
            MISSING → ghi từ template chuẩn
            OK      → báo cáo kết quả

CHECK 6 → BasePage.navigate() dùng _resolveAppUrl()?
            MISSING/OUTDATED → edit BasePage.ts: thêm _resolveAppUrl(), sửa navigate()
            OK      → báo cáo kết quả
```

---

#### Skill: `qc_basepage` *(Internal)*

> Được gọi tự động bởi `qc_pre`. Có thể chạy độc lập khi cần cập nhật BasePage.

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_basepage` hoặc tự động từ `qc_pre` |
| **Arguments** | *(không có)* |
| **Mục đích** | Tạo/cập nhật BasePage.ts — lớp cha chứa common methods cho toàn bộ Page Object |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/pages/BasePage.ts` | — | Đọc nếu tồn tại để kiểm tra trước khi ghi đè |
| `.specify/tests/.env` + `.env.{ENV}` | ✅ | Lấy APP_URL để verify methods |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/tests/pages/BasePage.ts` | Tạo mới / giữ nguyên | Template chuẩn với _resolveAppUrl() |
| `.specify/tests/tmp/_basepage_verify.spec.ts` | Tạm (tự xóa sau) | Test tạm để verify từng method |

**Methods trong BasePage.ts:**
```
navigate(url)              — resolve _APP_URL + hash routing, goto + domcontentloaded
handleConfirmDialog(btn)   — click confirm dialog nếu xuất hiện, no-op nếu không có
waitForToast(text)         — chờ toast/notification chứa text
verifyUrl(pattern)         — assert URL khớp string/RegExp
inputTextbox(loc, val)     — click + fill textbox
verifyTextbox(loc, exp)    — expect(locator).toHaveValue(expected)
inputCombobox(loc, val)    — fill + chờ dropdown jQuery autocomplete + click item
inputCheckbox(loc, checked)— tích/bỏ tích nếu trạng thái hiện tại khác yêu cầu
verifyCheckbox(loc, exp)   — expect checked/not.toBeChecked()
inputTable(tbody, addRow, rows, columnMap) — nhập dữ liệu theo danh sách TableRow[]
```

**Luồng xử lý (5 Bước):**
```
Bước 1 → Kiểm tra BasePage.ts đã tồn tại?
           False → tạo từ template chuẩn
           True  → đọc, không ghi đè nếu không có yêu cầu sửa

Bước 2 → Ghi BasePage.ts từ template (khi thiếu)

Bước 3 → Tạo test tạm .specify/tests/tmp/_basepage_verify.spec.ts
           → chạy: npx playwright test tmp/_basepage_verify.spec.ts --workers=1

Bước 4 → Method fail? Chỉ được sửa: selector, timeout, logic nội bộ
           KHÔNG được sửa: tên method, số tham số, kiểu trả về, signature

Bước 5 → Xóa file test tạm → báo cáo: Pass / Skip / FailFix / Failed
```

---

#### Skill: `qc_login_discover`

> Tuỳ chọn — chạy khi `qc_pre`/`global-setup.ts` chưa tự đăng nhập được, hoặc app đổi flow đăng nhập (SSO mới, đổi UI login...).

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_login_discover [url] [--mode=discover\|learned\|auto] [--env=local\|staging\|prod] [--force]` |
| **Mục đích** | Nhận dạng loại auth flow, thử login tự động, xác minh kết quả, lưu fingerprint tái dùng |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/.env` + `.env.{ENV}` | ✅ | `APP_URL`/`APP_URL_LOGIN`, credentials theo domain/flow |
| `.specify/tests/login/fingerprints.json` | — | Đọc nếu domain đã có fingerprint (bỏ qua nếu `--force`) |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/tests/login/fingerprints.json` | Tạo / cập nhật | Cache: domain → fingerprint flow đã phát hiện |
| `.specify/tests/user.json` | Cập nhật | `storageState` sau khi login thành công |
| `.specify/tests/.env.{ENV}` | Cập nhật nếu cần | Thêm placeholder credentials còn thiếu (có comment hướng dẫn) |
| `.specify/tests/global-setup.ts` | Cập nhật nếu lỗi thời | Wire import module `./login` nếu chưa dùng |

**Flow types hỗ trợ:** `already-authenticated`, `emp-select`, `basic-form`, `email-first`, `google-oauth`, `microsoft-oauth`, `otp` (semi-auto), `magic-link` (semi-auto), `okta` (custom), `unknown` (fallback thu thập debug info).

**Cấu trúc module:** `.specify/tests/login/{index,types,detector,verifier,credentials,fingerprints}.ts` + `handlers/{empSelectHandler,basicFormHandler,emailFirstHandler,googleOAuthHandler,microsoftOAuthHandler,fallbackHandler}.ts`.

**Luồng xử lý (7 Bước):**
```
Bước 1 → Đọc .env/.env.{ENV} + fingerprints.json hiện có
Bước 2 → Parse arguments (url/mode/env/--force → clearFingerprint nếu có)
Bước 3 → Mở URL, kiểm tra isAlreadyLoggedIn; chưa login → detectLoginFlow (signal scoring)
Bước 4 → Đọc credentials từ .env.{ENV} (ưu tiên) hoặc hỏi user → chạy handler tương ứng
Bước 5 → verifyLoginSuccess → thành công: saveFingerprint() + lưu storageState vào user.json
                              thất bại: chụp debug info vào runs/login-debug/
Bước 6 → Hỏi cập nhật .env.{ENV} nếu flow đổi / thiếu credentials
Bước 7 → Cập nhật global-setup.ts nếu chưa import module login discovery
```

**Lưu ý:** Google/Microsoft OAuth có anti-bot detection (thử `PW_HEADLESS=false`); OTP/magic-link cần nhập tay (`human_required`); fingerprint nên commit vào git để chia sẻ team.

---

### Giai đoạn 2 — Khám phá Ứng dụng

---

#### Skill: `qc_detect_component`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_detect_component [group-code \| alias1 alias2 \| --all]` |
| **Mục đích** | Crawl DOM từng màn hình, phát hiện component theo rule và element chưa có rule |
| **Tools** | `mcp__playwright__*` (ưu tiên) → `playwright-cli` → `npx playwright` (fallback) |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/url-aliases.md` | ✅ | Danh sách alias + path cần crawl |
| `.specify/rules/component-rule.md` | ✅ | Selector rule cho từng component type |
| `.specify/tests/user.json` | ✅ | Session login; tự refresh nếu hết hạn |
| `.specify/tests/.env` + `.env.{ENV}` | ✅ | APP_URL, AUTH_USERNAME, AUTH_PASSWORD |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/memory/components/component_{alias}.md` | Tạo mới / ghi đè | Một file per màn hình |

**Format output `component_{alias}.md`:**
```markdown
# Component List — {alias}
> URL: {path} | Sinh: {ISO_DATE}

## {ComponentType} — {mô tả} ({n} fields)
| # | Label | formControlName | Placeholder | Required | Context |
|---|---|---|---|---|---|
| 1 | Tên phiếu | tenPhieu | Nhập tên... | ✓ | dialog |
```

**Luồng xử lý:**
```
BƯỚC 0 → Đọc .env → APP_URL; kiểm tra url-aliases.md + component-rule.md
          Nạp session user.json vào playwright-mcp
          Parse argument → danh sách alias cần xử lý

BƯỚC 1 → Với từng alias (tối đa 30s/màn hình):
          - Mở URL → wait networkidle
          - Detect component tags theo rule trong component-rule.md
          - Thu thập: label, formControlName, placeholder, required, context
          - Ghi component_{alias}.md

BƯỚC 2 → Báo cáo: tổng màn hình xử lý, component tìm thấy, component mới
```

---

#### Skill: `qc_component_rule`

> Chạy sau `qc_detect_component` khi phát hiện component type mới.

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_component_rule` |
| **Arguments** | *(không có)* |
| **Mục đích** | Tổng hợp component types mới chưa có rule, cập nhật component-rule.md |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/memory/components/component_*.md` | ✅ | Ít nhất 1 file; thiếu → DỪNG |
| `.specify/rules/component-rule.md` | — | Đọc nếu tồn tại để biết type nào đã có rule |
| `{PLUGIN_DIR}/templates/template-component-rule.md` | — | Template format output |
| `{PLUGIN_DIR}/prompts/components.md` | — | DOM HTML reference Angular components |
| `{PLUGIN_DIR}/prompts/components_core.md` | — | DOM HTML reference Kendo/legacy |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/rules/component-rule.md` | Tạo mới / append | Định nghĩa container, label, input selector cho mỗi type |

**Luồng xử lý:**
```
BƯỚC 0 → Quét .specify/memory/components/component_*.md
          Không tìm thấy file nào → DỪNG

BƯỚC 1 → Đọc đồng thời: component-rule.md (file đích) + reference DOM files + template

BƯỚC 2 → Tổng hợp unique component types từ tất cả component_*.md
          → Lọc ra các type chưa có trong component-rule.md
          → Ánh xạ mỗi type → DOM HTML từ components.md / components_core.md

BƯỚC 3 → Với type đã có rule: hỏi user ghi đè hay giữ nguyên

BƯỚC 4 → Append entry mới vào component-rule.md theo format chuẩn

BƯỚC 5 → Báo cáo: CREATED / UPDATED / SKIPPED / TODO
```

---

#### Skill: `qc_user_flow`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_user_flow [alias1 alias2 \| group-code \| --all]` |
| **Mục đích** | Crawl user flow thực tế, sinh ASCII diagram, ghi userflow-{group}.md |
| **Tools** | `mcp__playwright__*` (ưu tiên) → `playwright-cli` → `npx playwright` (fallback) |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/url-aliases.md` | ✅ | Danh sách alias + path cần crawl |
| `.specify/tests/user.json` | ✅ | Session login hợp lệ |
| `.specify/tests/.env` + `.env.{ENV}` | ✅ | APP_URL |
| `.specify/memory/flow-index.md` | — | Cập nhật entry nếu tồn tại |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/memory/userflow-{group}.md` | Tạo / cập nhật | ASCII flow diagram + mô tả màn hình |
| `.specify/memory/flow-index.md` | Cập nhật | Index thời gian + trạng thái URL |
| `.specify/tests/url-aliases.md` | Cập nhật nếu phát hiện URL mới | Thêm alias `[new]` |

**Format output `userflow-{group}.md`:**
```
Group → Alias → Feature → Screen → Action
  ATT
    att_leave_day — DS Ngày nghỉ
      Toolbar: [Thêm mới: open-dialog] [Xuất Excel: export] [Xóa: delete]
      Happy path — Tạo mới:
        1. Navigate att_leave_day
        2. Click Thêm mới → dialog mở
        3. inputCombobox(loaiNgayNghi, "...")
        4. Click Lưu → toast "Thêm mới thành công"
```

**Luồng xử lý:**
```
BƯỚC 0 → Kiểm tra env, url-aliases.md, session
          Parse argument → danh sách alias

BƯỚC 1 → Crawl từng màn hình (tối đa 60s/màn hình):
          - Mở URL, chụp snapshot (mcp__playwright__browser_snapshot)
          - Phân loại: List / Form / Detail / Tab / Dashboard
          - Crawl toolbar actions (label, type, state, disabled?)
          - Crawl form fields (label, type, required, validation, options)
          - Crawl sub-tabs nếu có
          - Crawl pagination, filter, search

BƯỚC 2 → Chuẩn hoá:
          - Suy luận happy path, luồng phụ
          - Map field_type → BasePage method
          - Sinh ASCII flow diagram

BƯỚC 3 → Ghi userflow-{group}.md
BƯỚC 4 → Cập nhật url-aliases.md (nếu phát hiện URL mới)
BƯỚC 5 → Cập nhật flow-index.md
```

---

### Giai đoạn 3 — Mapping Page Object

---

#### Skill: `qc_map_flow`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_map_flow [alias1 alias2 \| --all \| --pbi <PBI_ID>]` |
| **Mục đích** | Sinh {AliasName}Locator.ts + {AliasName}Page.ts từ component_temp + userflow |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `vnr-qckit/detected_components/component_temp_{alias}.md` | ✅ | Thiếu → DỪNG, nhắc chạy qc_detect_component |
| `.specify/tests/url-aliases.md` | ✅ | Alias → path + group detection |
| `.specify/rules/component-rule.md` | Ưu tiên | Selector rules; fallback sang template |
| `.specify/memory/userflow-{group}.md` | Ưu tiên | Tìm trước |
| `.specify/memory/userflow.md` | Fallback | Dùng khi không có file theo group |
| `.specify/specs/{PBI_ID}/testcase.md` | Tùy chọn | Suy luận method cần ưu tiên (`--pbi`) |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/tests/pages/{group}/{AliasName}Locator.ts` | Tạo / ghi đè | Khai báo tất cả locator |
| `.specify/tests/pages/{group}/{alias}/{AliasName}Page.ts` | Tạo / ghi đè | Action methods, import Locator |
| `.specify/tests/knowledge/{group}/{alias}/locator-map.md` | Tạo / ghi đè | Tài liệu tham chiếu locator |

**Quy tắc đặt tên:**
```
alias: att_leave_day  (group: att) → AttLeaveDayLocator.ts  +  AttLeaveDayPage.ts
alias: cat_leave_day_type (group: cat) → CatLeaveDayTypeLocator.ts  +  CatLeaveDayTypePage.ts
```

**Ưu tiên locator strategy:**
```
1. getByRole('{role}', { name: '{label}' })           — ARIA role (nút, link)
2. getByLabel('{label}')                              — label rõ ràng
3. locator(container).filter(hasText).locator(input)  — custom component
4. locator('[formcontrolname="..."]')                 — formControlName
5. locator(':nth-child(n) input')                     — fallback index
```

**Luồng xử lý:**
```
BƯỚC 0 → Xác định alias list + group theo argument
          Kiểm tra file nguồn; thiếu → DỪNG

BƯỚC 1 → Đọc song song: url-aliases.md, component-rule.md, userflow file
          Xây: ComponentRoleMap + FieldInventory + ActionMap

BƯỚC 2 → Tính locator strategy tối ưu cho từng field/button

BƯỚC 3 → Sinh {AliasName}Locator.ts (khai báo locators)
          Sinh {AliasName}Page.ts (action methods, import Locator)

BƯỚC 4 → Sinh locator-map.md tài liệu tham chiếu

BƯỚC 5 → Cập nhật _IMPACT_INDEX.json + flow-index.md nếu có
```

---

#### Skill: `qc_url_page_map`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_url_page_map` |
| **Arguments** | *(không có)* |
| **Mục đích** | Quét Page Object đã có, khớp alias → Page class, sinh url-page-map.md |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/url-aliases.md` | ✅ | Danh sách alias + path |
| `.specify/tests/pages/**/*Page.ts` | — | Các Page Object đã sinh |
| `.specify/tests/pages/**/*Locator.ts` | — | Các Locator đã sinh |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/tests/pages/url-page-map.md` | Tạo / ghi đè | Bảng: đã khớp + chưa khớp + thống kê |

**Thuật toán khớp (score ≥ 0.6):**
```
alias: att_leave_day → segments normalize → "attleaveday"
Page class: AttLeaveDayPage → normalize → "attleaveday"
Score = ký tự khớp liên tiếp / độ dài chuỗi ngắn hơn
```

**Luồng xử lý:**
```
BƯỚC 0 → Kiểm tra url-aliases.md + thư mục pages/
BƯỚC 1 → Glob *Page.ts + *Locator.ts → extract ClassName + path
          Ghép cặp Page ↔ Locator theo prefix
BƯỚC 2 → Parse url-aliases.md → alias + path + section
BƯỚC 3 → Tính score khớp mỗi alias × Page class; chọn score cao nhất ≥ 0.6
BƯỚC 4 → Sinh url-page-map.md (đã khớp / chưa khớp / thống kê theo section)
BƯỚC 5 → Báo cáo: tổng alias, đã khớp, chưa có PO
```

---

#### Skill: `qc_sub-system-map`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_sub-system-map` |
| **Arguments** | *(không có)* |
| **Mục đích** | Trích xuất mapping màn hình → group, sinh sub-system-map.json dùng cho qc_generate |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/pages/url-page-map.md` | ✅ | Chỉ đọc section "Đã có Page Object" |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/memory/sub-system-map.json` | Tạo / ghi đè | JSON: `[{ ma_man_hinh, ten_man_hinh, group }]` |

**Quy tắc trích xuất `group` và `ma_man_hinh`:**
```
Page File: att/att_leave_day/AttLeaveDayPage.ts
  → group       = "att"          (segment[0])
  → ma_man_hinh = "att_leave_day" (segment[1])

Page File: hre/HreProfilePage.ts
  → group       = "hre"
  → ma_man_hinh = "HreProfile"   (fallback: tên file bỏ suffix Page)
```

**Luồng xử lý:**
```
BƯỚC 0 → Kiểm tra url-page-map.md; thiếu → DỪNG
BƯỚC 1 → Parse bảng "Đã có Page Object"
BƯỚC 2 → Trích xuất group + ma_man_hinh từ cột Page File
BƯỚC 3 → Deduplicate theo page_file (giữ dòng đầu)
BƯỚC 4 → Ghi sub-system-map.json (sort: group ASC, ma_man_hinh ASC)
BƯỚC 5 → Báo cáo số lượng
```

---

### Giai đoạn 4 — Sinh Test Case

---

#### Skill: `qc_generate`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_generate <PBI_ID>` |
| **Arguments** | `PBI_ID` — bắt buộc |
| **Mục đích** | Sinh testcase.md, datafake.json, knowledge/*.md từ spec + plan + flow |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/specs/{PBI_ID}/spec.md` | ✅ | **Thiếu → DỪNG ngay** |
| `.specify/specs/{PBI_ID}/plan.md` | ✅ | **Thiếu → DỪNG ngay** |
| `.specify/memory/userflow-{group}.md` | ✅ | **Thiếu → DỪNG, hỏi group màn hình** |
| `.specify/specs/{PBI_ID}/contracts/api-commitments.md` | Kiểm tra bắt buộc | Nguồn DUY NHẤT cho marker `(api)` — thiếu → **hỏi user** (không tự bỏ qua) |
| `.specify/templates/testcase_template.md` | — | Template chuẩn — **ưu tiên dùng khi có** |
| `.specify/memory/constitution.md` | — | Quy tắc dự án |
| `.specify/memory/domain-knowledge.md` | — | Business domain |
| `.specify/specs/{PBI_ID}/assets/*.png,*.jpg` | — | UI mockup (đọc qua vision) |
| `.specify/tests/data-catalog/categories/` | — | Dữ liệu thực (vendors, customers, ...) |
| Link Figma trong `spec.md`, rồi work item TFS (`mcp__tfs__get_work_item`) | — | Nguồn cho marker `(ui)`, theo thứ tự — thiếu cả 2 → **hỏi user** |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/specs/{PBI_ID}/testcase.md` | Tạo mới | Danh sách TC đầy đủ; ID format phụ thuộc template |
| `.specify/tests/playwright/{PBI_ID}/datafake.json` | Tạo mới | Data giả có nghĩa nghiệp vụ |
| `.specify/tests/knowledge/{PBI_ID}/screen-summary.md` | Tạo mới | Mô tả màn hình, luồng, business rules |
| `.specify/tests/knowledge/{PBI_ID}/field-catalog.md` | Tạo mới | Danh mục field và validation |
| `.specify/tests/knowledge/_IMPACT_INDEX.json` | Tạo mới / cập nhật | **Luôn tạo/cập nhật** — không cần tạo thủ công |

**TC ID format:**
```
Khi có template : {PBI_ID}_{GROUP}_{FEATURE_CODE}_{NNN}  (ví dụ: 15552_CAT_CHUYENKHO_001)
Khi không có    : TC-NNN  (fallback)
```

**Nhóm test case sinh ra:**
```
P1 — Luồng chính (happy path): CRUD cơ bản
P1 — Validation: required fields, format, boundary
P1 — Business rule: logic nghiệp vụ đặc thù
P2 — Edge case: empty state, error response
P2 — Permission: phân quyền theo role
P2 — Đối chiếu UI: TC gắn marker (ui) — LUÔN cố gắng sinh (xem dưới)
P2 — Kiểm tra API: TC gắn marker (api) không map được vào TC chức năng nào
```

**Marker `(api)`/`(ui)` — LUÔN cố gắng sinh, không tự lặng lẽ bỏ qua:**

| Marker | Nguồn xác định (theo thứ tự) | Ai xử lý |
|---|---|---|
| `(api)` | `.specify/specs/{PBI_ID}/contracts/api-commitments.md` (nguồn DUY NHẤT — Dev đã confirm) | `qc_auto_test` → `{PBI_ID}.api.spec.ts` |
| `(ui)` | 1) `spec.md` (link `[🎨 Figma](...)`) → 2) work item TFS (`System.Description`) → 3) hỏi user | `qc_ui_check` |

> **Không tìm được nguồn → hỏi user** (`AskUserQuestion`) thay vì tự bỏ qua: `(api)` hỏi "PBI này frontend-only hay chưa có contracts/api-commitments.md?"; `(ui)` hỏi trực tiếp link Figma hoặc xác nhận màn hình không có thiết kế riêng. Mỗi TC `(ui)` sinh ra được **nhúng thẳng link Figma đầy đủ** vào bước (không chỉ node-id) để `qc_ui_check` dùng ngay, không cần dò lại `spec.md`.

**Phân loại Loại TC:**
```
✅ Auto   — Toàn bộ steps qua Web browser, verify qua DOM, message lỗi đã xác định
🖐 Manual — Thiết bị vật lý, visual check, message [TODO], data setup phức tạp trong DB
```

> **Mặc định là Auto** — chỉ chuyển Manual khi có lý do cụ thể. Mỗi TC phải có `Lý do loại`.

**Khái niệm `--uutien`:**
```
TC thiết yếu nhất — nếu fail thì PBI không thể chấp nhận
Mỗi PBI: 3–7 TC ưu tiên, không quá 40% tổng TC
qc_auto_test chạy --uutien trước; nếu fail → dừng toàn bộ batch
```

**Luồng xử lý (6 Bước):**
```
Bước 1 → Đọc song song tất cả tài liệu
Bước 2 → Phân tích spec: màn hình, fields, business rules, nhóm TC; đánh dấu --uutien
           Xác định bước cần gắn marker (api)/(ui) theo endpoint/link Figma trong spec
Bước 3 → Sinh testcase.md (dùng template nếu có; fallback TC-NNN)
Bước 4 → Sinh datafake.json → .specify/tests/playwright/{PBI_ID}/
           Quy tắc: KHÔNG dùng foo/bar/test123; ưu tiên data-catalog → domain → format VN
Bước 5 → Sinh knowledge/*.md (screen-summary, field-catalog)
Bước 6 → Tạo/cập nhật _IMPACT_INDEX.json (luôn thực hiện)
```

---

### Giai đoạn 5 — Chạy Test Tự động

---

#### Skill: `qc_auto_test`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_auto_test <PBI_ID>` |
| **Arguments** | `<PBI_ID>` (bắt buộc) / `--reset TC-001,TC-002` / `--reset-all` / `--uutien TC-001` / `--no-ui` |
| **Mục đích** | Chạy TC Auto chưa PASSED, sinh spec.ts có cấu trúc (import Locator/Page), thực thi, data chaining giữa TC, cập nhật kết quả vào testcase.md — **tự động gọi `qc_ui_check`** khi xong để hoàn tất cả Automation+API+UI trong 1 lần |
| **Tools** | `playwright-cli` (execution) + `playwright-mcp` (discovery DOM khi cần) + `Skill` (tự gọi `qc_ui_check`) |

> **Marker `(api)`/`(ui)`**: TC toàn bộ bước gắn `(ui)` bị loại khỏi batch spec.ts của chính skill này. Bước gắn `(api)` được tách sinh riêng vào `{PBI_ID}.api.spec.ts` (dùng `request` fixture, không qua browser). Sau khi chạy xong Automation+API, skill **tự động gọi `/qc_ui_check {PBI_ID}`** (BƯỚC 8) cho các TC `(ui)` đó — **1 lần gọi `/qc_auto_test` là đủ cho cả 3 phần**, trừ khi truyền `--no-ui`. Xem BƯỚC 2.6/8 trong `VNR-QCKIT-FLOW.md`.

**Phân công tool:**
```
playwright-cli  → MỌI thao tác thực thi:
                  navigate, fill, click, check, assert_visible/text/url/value/count/hidden
                  evaluate (auth guard, capture ID/URL/text từ DOM)
                  screenshot, load/save_storage_state, tracing_start/stop

playwright-mcp  → CHỈ dùng cho 2 trường hợp:
                  browser_snapshot  (discovery selector component mới chưa có trong Locator.ts)
                  Kendo combobox sequence: browser_click + browser_type + browser_snapshot + browser_click
```

**Input (đọc theo thứ tự, không gom song song):**

| File | Bắt buộc | Thứ tự đọc |
|---|---|---|
| `.specify/tests/.env` + `.env.{ENV}` | ✅ | 1 — lấy APP_URL |
| `.specify/specs/{PBI_ID}/testcase.md` | ✅ | 2 — lọc TC, cập nhật cột ⭐ |
| `.specify/memory/sub-system-map.json` | ✅ | 3 — lấy URL + Locator/Page path |
| `{AliasName}Locator.ts` + `{AliasName}Page.ts` | ✅ | 4 — per-màn hình |
| `.specify/tests/user.json` | ✅ | 5 — trước login check |
| `.specify/tests/playwright/{PBI_ID}/datafake.json` | ✅ | 6 — trước khi sinh spec.ts |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/specs/{PBI_ID}/testcase.md` | Cập nhật | Cột Trạng thái + cột ⭐ trong Mục 4 |
| `.specify/tests/playwright/{PBI_ID}/{PBI_ID}.spec.ts` | Tạo mới | Tất cả TC (bước UI thường) trong 1 file (chạy batch) |
| `.specify/tests/playwright/{PBI_ID}/{TC_ID}.spec.ts` | Tạo mới | 1 file / 1 TC (rerun đơn lẻ) |
| `.specify/tests/playwright/{PBI_ID}/{PBI_ID}.api.spec.ts` | Tạo mới | Bước gắn marker `(api)` — `request` fixture, không qua browser |
| `.specify/specs/{PBI_ID}/auto_test_results/traces/TC-{NNN}.zip` | Tạo mới | Trace per-TC |
| `.specify/specs/{PBI_ID}/auto_test_results/screenshots/TC-{NNN}-fail-*.png` | Khi FAILED | Ảnh chụp khi thất bại / auth expired |
| `.specify/specs/{PBI_ID}/auto_test_results/run-{DATETIME}-summary.md` | Tạo mới | Tóm tắt lần chạy + data chaining + component mới |
| `.specify/specs/{PBI_ID}/auto_test_results/HISTORY.md` | Append | Lịch sử chạy (Engine: cli+mcp; cột New components) |
| `.specify/memory/components/component_{alias}.md` | Cập nhật nếu có component mới | Tag `[NEW - /qc_auto_test {PBI_ID}]` |
| `{AliasName}Locator.ts` / `{AliasName}Page.ts` | Cập nhật nếu cần | Thêm selector/method mới |

**Cấu trúc spec.ts sinh ra:**
```typescript
// {PBI_ID}.spec.ts — sinh bởi /qc_auto_test
import { CatLeaveDayTypePage } from 'pages/cat/cat_leave_day_type/CatLeaveDayTypePage'
import datafake from './datafake.json'

// Runtime context — data sinh từ TC trước dùng cho TC sau
const runtimeContext = { createdId: undefined, createdName: undefined, selectedValues: {} }

test.describe('⭐ --uutien', () => {
  test.beforeEach(async ({ page }) => { await checkAuthGuard(page) })
  test('[TC-001] @auto @uutien — Tên TC', async ({ page }) => { ... })
})
test.describe('p0', () => { ... })
test.describe('p1', () => { ... })
```

**Data chaining giữa TC:**
```
TC sinh data (tạo/sửa/xóa)  → capture ID/name/URL vào runtimeContext ngay sau PASSED
TC dùng data từ TC trước      → đọc runtimeContext trước, fallback về datafake nếu chưa có
```

**Quy tắc quan trọng:**
```
TC ✅ PASSED / ❌ FAILED  → KHÔNG chạy lại (trừ --reset)
TC ⏭ SKIPPED / ⬜ Chưa test → chạy lại lần tiếp
Chỉ chạy TC Loại = ✅ Auto; bỏ qua Manual
Thứ tự ưu tiên: --uutien → p0 → p1 → p2 → ...
TC --uutien FAILED → dừng toàn bộ batch
Login check bắt buộc → PASSED phải save_storage_state ngay; FAILED → dừng
playwright.config.ts phải có testDir: './playwright'
```

**Luồng xử lý (9 Bước):**
```
Bước 0 → Đọc .env → testcase.md (lọc, sort, cập nhật ⭐) → sub-system-map.json
           Đọc Locator.ts + Page.ts per-màn hình → bóc tách selector + method
           Phân tích chuỗi phụ thuộc data giữa TC (runtime_context analysis)
           Loại TC toàn bộ bước (ui) khỏi batch (ghi nhận để Bước 8 xử lý)
Bước 1 → Load user.json → playwright-cli load_storage_state → login check
           PASSED → save_storage_state ngay
Bước 2 → Đọc datafake.json → sinh spec.ts có cấu trúc
           Discovery [MISSING_SELECTOR] qua browser_snapshot (mcp)
           Cập nhật component_{alias}.md + Locator.ts + Page.ts nếu có component mới
Bước 3 → Thực thi từng TC tuần tự (playwright-cli chính):
           A. tracing_start per-TC
           B. Auth guard check: evaluate "window.location.href"
           C. Inject runtime context → thực thi bước
           D. Assertion chính + Exploratory assertions (tự sinh theo loại TC)
           E. Capture runtime context nếu TC sinh data (sau PASSED)
           F. tracing_stop → traces/TC-{NNN}.zip
           G. Cập nhật Mục 4 ngay → kiểm tra điều kiện dừng
Bước 4 → Xác định trạng thái cuối từng TC
Bước 5 → Ghi run-{DATETIME}-summary.md (Data Chaining log + Exploratory Warnings + Component mới)
Bước 6 → Append HISTORY.md (Engine: cli+mcp; cột New components)
Bước 7 → Cập nhật bảng Tóm tắt trong testcase.md
Bước 8 → Có ≥1 TC (ui) cần chạy và không có --no-ui
           → tự động gọi Skill /vnr-qckit:qc_ui_check {PBI_ID}
           → gộp tóm tắt UI check vào báo cáo cuối (không làm FAILED batch nếu qc_ui_check DỪNG)
```

---

#### Skill: `qc_manual_test`

> Nhánh **Manual** chạy song song với `qc_auto_test` (nhánh Automation) — cùng ghi vào Mục 4 nhưng khác cột `Auto/Manual`.

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_manual_test <PBI_ID> [--tester=<name>] [--dev=<se>] [--ba=<ba>] [--no-raise] [--dry-run]` |
| **Mục đích** | Ghi nhận kết quả kiểm thử thủ công cho TC `Auto/Manual = Manual`, route lỗi qua triage + raise Bug |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/specs/{PBI_ID}/testcase.md` | ✅ | Thiếu → DỪNG, nhắc chạy `qc_generate` |
| Bug work item trên TFS (`mcp__tfs__query_work_items`) | Đọc trước (BƯỚC 0.4) | Dedup + phát hiện Bug QC đã tự raise thủ công. Mất kết nối → không DỪNG, chỉ cảnh báo |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/specs/{PBI_ID}/testcase.md` | Cập nhật | Mục 4 (chỉ hàng Manual) + block chi tiết TC (kèm dòng `Bug TFS (raise thủ công)` nếu có) + header đếm |
| `auto_test_results/run-manual-{DATE}-{TIME}-summary.md` | Tạo mới | Tóm tắt lần chạy manual |
| `auto_test_results/HISTORY.md` | Append | Dòng `#N (manual)`, Engine = `manual (/qc_manual_test)` |
| `auto_test_results/triage-{PBI_ID}-{YYYYMMDD}.md` | Qua `/qc_triage` | Nếu có ≥1 TC FAILED/NEEDS REVIEW |

**Trạng thái tester chọn:** `✅ PASSED` / `❌ FAILED` / `⚠️ NEEDS REVIEW` / `⏸ BLOCKED` / `⏭ SKIPPED`.

**3 kênh nhập "Kết Quả Thực Tế" cho FAILED/NEEDS REVIEW** (tester chọn kênh phù hợp, không bắt lặp lại):
| Kênh | Mô tả |
|---|---|
| (a) Trả lời trực tiếp | Gõ mô tả khi được `AskUserQuestion` hỏi (mặc định) |
| (b) Cung cấp file bug | Đưa đường dẫn file report/log/ảnh → skill `Read` và nhúng nội dung (file ảnh chỉ ghi đường dẫn làm bằng chứng) |
| (c) Đã cung cấp sẵn trong chat | Tester đã mô tả đầy đủ bug trong tin nhắn trước đó → dùng thẳng, không hỏi lại |

**QC tự raise Bug thẳng trên TFS:** nếu tester xác nhận đã tự tạo Bug (không qua `qc_raise_task`), skill ghi `manual_tfs_id` + dòng `**Bug TFS (raise thủ công):** #{id} — {url}` vào block TC — `qc_raise_task` sẽ tự bỏ qua TC đó (không tạo trùng), kể cả khi Bug đặt tên khác quy ước.

**Đặc điểm:** cho phép tester khai báo **case test tay ngoài testcase.md** (do `qc_generate` viết sót) → sinh 1 TC Manual mới (block + hàng Mục 4, TC ID = số lớn nhất + 1), không gắn nhãn phân biệt với TC thường.

**Luồng xử lý (8 Bước):**
```
Bước 0 → Resolve PBI, đọc testcase.md, lấy ngày giờ hiện tại (date, không hardcode)
           Đọc trước Bug hiện có trên TFS liên quan PBI (dedup + nhận biết bug QC tự raise)
Bước 1 → Lọc TC Manual từ Mục 4 (parse theo header, không theo vị trí cột)
           In danh sách kèm cảnh báo TC nào đã có Bug trên TFS từ trước
Bước 2 → AskUserQuestion trạng thái; TC FAILED/NEEDS REVIEW → hỏi thêm "đã tự raise Bug chưa?"
           → ghi chú thực tế qua 1 trong 3 kênh (trực tiếp/file/đã có trong chat)
           → hỏi thêm case test tay ngoài testcase.md (nếu có) → sinh TC Manual mới
Bước 3 → Cập nhật testcase.md: block chi tiết (+ dòng Bug TFS nếu có) + bảng Mục 4 + header đếm
Bước 4 → Ghi run-manual-*.md + append HISTORY.md
Bước 5 → Có FAILED/NEEDS REVIEW → gọi /qc_triage {PBI_ID}
Bước 6 → Trừ --no-raise → gọi /qc_raise_task {PBI_ID} (tự bỏ qua TC đã có Bug thủ công)
Bước 7 → Báo cáo console
```

**Quy tắc quan trọng:** chỉ đụng/thêm TC `Manual` (không sửa TC `Automation`); token trạng thái ghi literal để `/qc_triage` map đúng; tái dùng `/qc_triage` + `/qc_raise_task` thay vì tự phân loại/tạo Bug; luôn đọc trước Bug trên TFS để dedup và nhận biết Bug QC tự raise.

---

#### Skill: `qc_ui_check`

> Chiều kiểm thử **UI** — song song với `qc_auto_test` (chức năng DOM). Thực thi các TC gắn marker `(ui)` trong testcase.md. **Được `qc_auto_test` tự động gọi** ngay sau khi chạy xong Automation+API (trừ `--no-ui`) — cũng có thể gọi độc lập như bình thường.

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_ui_check <PBI_ID> [alias] [--figma <url\|node-id>] [--reset]` |
| **Mục đích** | Đối chiếu UI live với thiết kế Figma theo phương pháp HYBRID (structural + visual) |
| **Tools** | `mcp__figma__get_figma_data` + `mcp__figma__download_figma_images` (bắt buộc, MCP cấp session) + `playwright-mcp`/`playwright-cli` |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/tests/.env` + `.env.{ENV}` | ✅ | `APP_URL` + `FIGMA_FILE_KEY` |
| `.specify/specs/{PBI_ID}/testcase.md` | ✅ | Lọc TC có bước gắn marker `(ui)` — **link Figma đầy đủ đã nhúng sẵn** trong bước (do `qc_generate` §2.5.2) → dùng trực tiếp |
| `.specify/specs/{PBI_ID}/spec.md` | Fallback | Chỉ tra khi TC `(ui)` chưa có link nhúng sẵn (testcase.md cũ) — trích `Figma — ...?node-id=...` theo khối chức năng |
| `.specify/memory/sub-system-map.json` + `url-aliases.md` | ✅ | Resolve alias → URL live |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `auto_test_results/ui-figma/{node}.png` | Tạo mới | Ảnh render từ Figma |
| `auto_test_results/ui-live/{state}.png` | Tạo mới | Screenshot UI live |
| `auto_test_results/ui-check-{PBI_ID}-{YYYYMMDD}.md` | Tạo / ghi đè | Report đối chiếu (feed cho `qc_triage`) |
| `.specify/specs/{PBI_ID}/testcase.md` | Cập nhật | Chỉ cột Trạng thái của TC `(ui)` |

**Đối chiếu HYBRID:**
- **Structural** — so `title`/`fields[]`/`options[]`/`tableColumns[]`/`buttons[]`/`toggles[]` giữa DesignSpec (Figma) và LiveSpec (DOM), có selector chính xác.
- **Visual** — so ảnh render Figma vs screenshot live bằng vision (layout/màu/spacing/trạng thái mặc định).

**Severity:** 🔴 Critical (thiếu field/section/nút) · 🟠 High (thiếu cột, sai label/nút) · 🟡 Medium (sai placeholder/message/trạng thái mặc định) · 🟢 Low (cosmetic).

**Luồng xử lý (6 Bước):**
```
Bước 0 → Kiểm tra figma-mcp, đọc .env/spec.md (trích node-id), resolve alias→URL, lọc TC (ui), session
Bước 1 → Lấy thiết kế Figma per node: get_figma_data → chọn frame mặc định → download_figma_images
Bước 2 → Chụp UI live per state: navigate → đưa về đúng trạng thái → screenshot + crawl DOM (LiveSpec)
Bước 3 → Đối chiếu HYBRID: structural diff + visual diff → gộp & khử trùng
Bước 4 → Phân loại Severity cho từng khác biệt (hoặc NEEDS REVIEW nếu nghi spec khác design)
Bước 5 → Sinh ui-check-{PBI_ID}-{YYYYMMDD}.md
Bước 6 → Cập nhật cột Trạng thái TC (ui) trong Mục 4 + append HISTORY.md (Engine: figma+cli)
```

**Quan hệ với pipeline:** `qc_triage` gộp UI vào bảng APP_BUG (`Lớp = 🎨 UI`) và tự phân tuyến Dev/BA; `qc_raise_task`/`qc_report` đọc từ triage, **không đọc lại** `ui-check-*.md`.

---

### Giai đoạn 6 — Phân loại Kết quả

---

#### Skill: `qc_triage`

> Skill **duy nhất** gộp cả 3 nhánh test (Automation + Manual + UI) lại thành 1 bức tranh. `qc_raise_task`/`qc_report` (Giai đoạn 7) đọc **thẳng** từ `triage-*.md` — không tự đọc `HISTORY.md`/`run-manual-*.md`/`ui-check-*.md`, không tự phân loại/định tuyến lại.

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_triage <PBI_ID>` |
| **Arguments** | `PBI_ID` — bắt buộc |
| **Mục đích** | Gộp kết quả Automation + Manual + UI → phân loại PASS/APP_BUG/INFRA/Chưa kết luận, gán Severity + Lớp + PIC |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `.specify/specs/{PBI_ID}/auto_test_results/HISTORY.md` | ✅ (1 trong 2) | Automation (`Engine=cli+mcp`) + Manual (`Engine=manual`) — lấy run mới nhất **của mỗi nhánh** |
| `.specify/specs/{PBI_ID}/auto_test_results/ui-check-{PBI_ID}-*.md` | ✅ (1 trong 2) | Bảng "Khác biệt" — bản `{YYYYMMDD}` mới nhất |
| `.specify/specs/{PBI_ID}/testcase.md` | ✅ | Nguồn trạng thái hợp nhất đáng tin nhất (Mục 4 đã được cả 3 skill cập nhật trực tiếp) + block chi tiết TC (`### Kết Quả Thực Tế`) |
| `run-{DATETIME}-summary.md` / `run-manual-{DATE}-{TIME}-summary.md` | Ưu tiên | Chi tiết lỗi/Data Chaining/Exploratory Warnings mỗi nhánh |

Thiếu cả `HISTORY.md` lẫn `ui-check-*.md` → DỪNG. Chỉ thiếu 1 trong 2 → vẫn chạy, dùng nguồn còn lại + ghi chú rõ.

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/specs/{PBI_ID}/auto_test_results/triage-{PBI_ID}-{YYYYMMDD}.md` | Tạo / ghi đè | Bảng "Phân tuyến xử lý" + Tổng quan (kèm breakdown Lớp) + APP_BUG (Severity+Lớp+PIC) + INFRA + "Chưa kết luận" + Kết luận |

**4 nhóm phân loại:**

| Nhóm | Ký hiệu | Định nghĩa |
|---|---|---|
| PASS | ✅ | Automation exit 0 mọi assertion green, hoặc Manual tester xác nhận PASSED |
| APP_BUG | 🐛 | App sai nghiệp vụ (Automation FAILED do bug, Manual FAILED — luôn APP_BUG, hoặc finding UI Severity 🔴🟠🟡🟢) |
| INFRA | 🔧 | Lỗi môi trường: session expired, host mismatch, selector stale, network timeout, script bug (**chỉ áp dụng nhánh Automation/UI-config**, Manual FAILED không bao giờ là INFRA) |
| Chưa kết luận | 🔶 | NEEDS REVIEW / BLOCKED / SKIPPED / Manual chưa test / Chưa test |

**Gán `Lớp`:** `ui-check-*.md` → luôn `🎨 UI`; bước có marker `(api)`/rõ ràng gọi API → `🔌 API_CONTRACT`; còn lại (mặc định) → `🧩 chức năng`.

**Gán `PIC`:** APP_BUG → **Dev**; NEEDS REVIEW (chức năng) + UI "spec khác design" + finding tài liệu → **BA**; INFRA → **QC/DevOps**; BLOCKED/SKIPPED/Manual chưa test/Chưa test → **QC** (theo dõi, không raise).

**Bảng quyết định phân loại (Automation FAILED):**
```
TC FAILED (Automation) →
  ├── TimeoutError + redirect/login/cookie mismatch    → INFRA (session)
  ├── TimeoutError + selector không match + FE chưa deploy → APP_BUG (feature missing)
  ├── TimeoutError + selector stale sau FE refactor    → INFRA (stale selector)
  ├── Assertion fail + app không block khi phải block  → APP_BUG (validation missing)
  ├── Assertion fail + message sai                     → APP_BUG (wrong message)
  ├── TypeError / undefined trong script               → INFRA (script bug)
  ├── networkidle timeout + server không phản hồi      → INFRA (network/env)
  └── Không rõ nguyên nhân                             → APP_BUG (cần dev xác nhận)

TC FAILED (Manual)        → luôn APP_BUG
TC UI Severity 🔴🟠🟡🟢  → luôn APP_BUG, Lớp = 🎨 UI
TC PASSED (mọi nhánh)     → ✅ PASS
```

**Severity cho APP_BUG (Lớp 🧩/🔌):**

| Severity | Điều kiện |
|---|---|
| 🔴 Critical | Feature core P1 không hoạt động, hoặc security/permission bị vi phạm |
| 🟠 High | Business rule P1 sai, validation bắt buộc bị thiếu, filter hiển thị data sai |
| 🟡 Medium | Message/toast sai nội dung, field không persist, conditional show/hide sai |
| 🟢 Low | UI cosmetic, label sai, format ngày sai, default value sai (không ảnh hưởng save) |

> Severity cho `Lớp = 🎨 UI` **không tính lại** — dùng nguyên giá trị `qc_ui_check` đã gán trong bảng "Khác biệt".

**Luồng xử lý (5 Bước):**
```
Bước 1 → Đọc testcase.md (Mục 4 theo header — nguồn trạng thái hợp nhất) + HISTORY.md
          (run mới nhất của MỖI nhánh Automation/Manual) + ui-check-*.md mới nhất
          + summary file mỗi nhánh + block chi tiết TC (Kết Quả Thực Tế)

Bước 2 → Phân loại từng TC: PASS / APP_BUG / INFRA / Chưa kết luận
          Ưu tiên loại trừ INFRA trước khi kết luận APP_BUG (Manual không bao giờ INFRA)
          Gán Lớp (🧩/🔌/🎨) + PIC (Dev/BA/QC) cho từng APP_BUG/NEEDS REVIEW/INFRA

Bước 3 → Xác định Severity cho mỗi APP_BUG (🎨 UI dùng Severity có sẵn)
          Gom bug ảnh hưởng nhiều TC/nhiều nhánh cùng root cause vào 1 entry

Bước 4 → Sinh triage-{PBI_ID}-{YYYYMMDD}.md:
          - Bảng "Phân tuyến xử lý" (Dev/BA/QC-DevOps)
          - Bảng tổng quan (PASS/APP_BUG theo Lớp/INFRA/Chưa kết luận + %)
          - Bảng APP_BUG (Severity+Lớp+PIC) + chi tiết từng bug
          - Bảng INFRA + mục "Chưa kết luận" + action fix
          - Kết luận then chốt + Hành động tiếp theo ưu tiên (INFRA fix trước)

Bước 5 → Báo cáo console: tổng quan + phân tuyến + bug nổi bật + bước tiếp theo
```

---

### Giai đoạn 7 — Raise Bug, Report & Follow-up

---

#### Skill: `qc_raise_task`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_raise_task <PBI_ID> [--dev=<se>] [--ba=<ba>] [--parent=<wi_id>] [--type=Bug] [--dry-run]` |
| **Mục đích** | Đọc triage mới nhất → tạo work item Bug trên TFS/Azure DevOps, phân tuyến Dev/BA theo cột `PIC` |

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `auto_test_results/triage-{PBI_ID}-*.md` | ✅ | Nguồn **duy nhất** (đã gộp chức năng + API + UI + cột `PIC`/`Lớp`); thiếu → DỪNG |
| `.specify/specs/{PBI_ID}/testcase.md` | ✅ | Trích WI cha (`WI #NNNN`), chi tiết TC (Tiền điều kiện/Test Data/Các bước/Kết quả thực tế) nhúng vào comment |

**Output:** Work item **Bug** trên TFS — `PIC = Dev` (mọi APP_BUG chức năng/API/UI) → giao Dev; `PIC = BA` (NEEDS REVIEW + UI "spec khác design" + finding tài liệu) → giao BA. Link **child** của WI cha, cùng project/iteration. Nội dung repro đầy đủ luôn ghi vào **Discussion comment** (không chỉ `description` — form Bug hiển thị `Repro Steps`, không hiển thị `System.Description`).

**Luồng xử lý (5 Bước):**
```
Bước 0 → Test kết nối TFS, resolve thư mục PBI (theo prefix nếu cần)
Bước 1 → Đọc triage mới nhất + testcase.md → parent WI, project/iteration
Bước 2 → Dựng danh sách Bug: nhóm DEV (PIC=Dev) + nhóm BA (PIC=BA), gộp theo root-cause
Bước 3 → Chống trùng 2 lớp: (a) annotation "Bug TFS (raise thủ công)" trong testcase.md (do qc_manual_test ghi khi QC tự raise) → SKIP ngay, không query TFS
           (b) query WI hiện có theo PBI_ID + TC cho TC còn lại (SKIP nếu đã có WI mở)
Bước 4 → Preview → xác nhận (trừ --dry-run) → create_work_item(s) → update_work_item(comment=template)
Bước 5 → Báo cáo console (Bug đã tạo / bỏ qua / lỗi)
```

**Quy tắc quan trọng:** không tự phân loại/định tuyến lại (tin theo `PIC`/`Lớp` của triage); luôn dedup trước khi tạo (ưu tiên annotation thủ công trước khi query TFS theo title); luôn preview trước khi ghi; map Severity → Priority (Critical=1…Low=4); không đóng/đổi state WI người khác.

---

#### Skill: `qc_report`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_report <PBI_ID \| prefix \| PBI_ID...> [--all] [--split] [--out <path>] [--date <YYYYMMDD>]` |
| **Mục đích** | Tổng hợp kết quả QC thành 1 report phân tầng cho nhiều đối tượng (EM/Product/Chủ tịch + Dev/BA) |

**2 chế độ:** **SINGLE** (đúng 1 PBI) và **AGGREGATE** (prefix/nhiều PBI/`--all`, có thể `--split` sinh thêm report SINGLE từng PBI).

**Input:**

| File | Bắt buộc | Ghi chú |
|---|---|---|
| `auto_test_results/triage-{PBI}-*.md` | ✅ | Nguồn duy nhất cho phân loại/Severity/Lớp/PIC (đã gộm UI — không đọc lại `ui-check-*.md`) |
| `.specify/specs/{PBI}/testcase.md` | ✅ | Metadata, WI cha, Kết Quả Thực Tế |
| Bug work item trên TFS | ✅ (đọc hết) | Đối chiếu trạng thái thật (Resolved/Active/chưa raise) |
| `auto_test_results/follow-up-*.md` | Tuỳ chọn | Bổ sung "Tiến độ TFS" (Discussion) nếu có sẵn |

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `auto_test_results/report-{PBI_SHORT}-{YYYYMMDD}.md` | SINGLE | Tầng 1: RAG/%pass/go-no-go; Tầng 2: chi tiết bug + repro |
| `.specify/reports/report-{SCOPE}-{YYYYMMDD}.md` | AGGREGATE | Bảng portfolio 1 dòng/PBI + rủi ro xuyên PBI |

**RAG:** 🔴 Đỏ (Critical mở / pass < 70% / core flow FAILED) · 🟡 Vàng (High mở / NEEDS REVIEW chặn / 70–95% pass) · 🟢 Xanh (không Critical/High mở, pass ≥ 95%).

**Luồng xử lý (6 Bước):**
```
Bước 0 → Resolve phạm vi PBI (SINGLE/AGGREGATE) + test kết nối TFS (không DỪNG nếu mất kết nối, chỉ cảnh báo)
Bước 1 → Với mỗi PBI: đọc triage mới nhất + testcase.md + đối chiếu TOÀN BỘ Bug TFS (đọc hết) + follow-up (tuỳ chọn)
Bước 2 → Sắp xếp hạng mục: Bug giao Dev / Cần BA chốt / không đưa vào bug (INFRA)
Bước 3 → Tính RAG + mức sẵn sàng (go/no-go) + rủi ro chính
Bước 4 → (AGGREGATE) Tổng hợp portfolio: RAG tổng, bảng 1 dòng/PBI, rủi ro xuyên PBI
Bước 5 → Sinh file report (SINGLE hoặc AGGREGATE, kèm --split nếu có)
Bước 6 → Báo cáo console
```

**Quy tắc quan trọng:** phải đọc HẾT Bug TFS liên quan (không lấy mẫu); không tự đổi RAG chỉ vì TFS Resolved khi chưa retest; không tạo/sửa work item (chỉ ĐỌC TFS); phân tầng đúng đối tượng — không trộn thuật ngữ kỹ thuật vào tầng điều hành.

---

#### Skill: `qc_follow_up`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_follow_up [--sprint <path>] [--pbi <PBI_ID>] [--parent <wi_id>] [--all-items] [--task-comments] [--fresh] [--no-report-sync]` |
| **Mục đích** | Theo dõi tiến độ work item sau khi đã raise lên TFS — dựng cây US/PBI → Task/Bug, đọc Discussion tóm tắt tiến độ |

**2 chế độ:** **SPRINT** (toàn bộ work item 1 iteration, mặc định lọc chỉ giữ nhánh truy vết lên được 1 Epic) và **PBI/PARENT** (`--pbi`/`--parent`, chỉ cây của 1 US).

**Input:** Chỉ đọc TFS (`test_connection`, `list_iterations`, `query_work_items`, `get_work_item`, `get_work_item_comments`) + `testcase.md` (map US → PBI local qua header `**Nguồn PBI/User Story:**`).

**Output:**

| File | Trạng thái | Ghi chú |
|---|---|---|
| `.specify/reports/follow-up-{SPRINT}-{YYYYMMDD}.md` hoặc `auto_test_results/follow-up-{PBI}-*.md` | Tạo mới | Cây phân cấp + Discussion tóm tắt |
| `auto_test_results/report-*.md` (SINGLE, đã tồn tại) | Cập nhật (mặc định, tắt bằng `--no-report-sync`) | Chỉ dòng `**Tiến độ TFS:**` mỗi bug |

**Luồng xử lý (6 Bước):**
```
Bước 0 → Test kết nối TFS, resolve phạm vi (SPRINT hiện tại hoặc PBI/PARENT), tái dùng cache báo cáo cũ (mặc định BẬT)
Bước 1 → Thu thập work item (WIQL cho SPRINT / Hierarchy-Forward cho PARENT)
Bước 2 → Dựng cây parent-child (chỉ SPRINT) — bỏ qua ID đã có trong cache
Bước 2.5 → Truy vết Epic (Hierarchy-Reverse nhiều cấp) → lọc chỉ giữ US có Epic (mặc định, tắt bằng --all-items)
Bước 3 → Đọc Discussion US/PBI + Bug (Task tuỳ chọn qua --task-comments), tái dùng cache nếu State không đổi
Bước 4 → Map US → PBI local (Grep testcase.md)
Bước 5 → Ghi file follow-up-*.md + (mặc định) đồng bộ dòng "Tiến độ TFS" vào report-*.md đã có
Bước 6 → Báo cáo console
```

**Quy tắc quan trọng:** chỉ ĐỌC TFS + GHI 1 file `follow-up-*.md` (ngoại lệ duy nhất: đồng bộ dòng Tiến độ TFS vào report SINGLE đã tồn tại) — KHÔNG tạo/sửa work item, KHÔNG chạy test; đọc HẾT không lấy mẫu; cảnh báo hiệu năng rõ ràng trước batch API > 30 lệnh.

---

### Giai đoạn 8 — Đẩy kết quả lên Git

---

#### Skill: `qc_push_result`

| | |
|---|---|
| **Gọi bằng** | `/vnr-qckit:qc_push_result [PBI_ID \| prefix \| đường-dẫn...] [--branch <tên>] [--message "..."] [--include-scripts] [--yes] [--dry-run]` |
| **Mục đích** | Đẩy **kết quả QC** (không phải toàn bộ working tree) lên nhánh `main` — git add có phạm vi → commit → push |

**Input:** `git status`/branch hiện tại + `origin/main` (đồng bộ trước khi commit).

**Phạm vi mặc định (không truyền gì → auto-detect):** `testcase.md`, `auto_test_results/**` (HISTORY.md, triage-*.md, run-summary*.md, follow-up-*.md, traces/**), `ui-check-*.md`, `.specify/reports/**`. `--include-scripts` mới gộp thêm code test (`playwright/**`, `pages/**`, `knowledge/**`).

**Output:** 1 commit `[QC] [{PBI_ID(s)}]` trên `main`, đã push lên `origin/main` (sau khi xác nhận, trừ `--yes`).

**Luồng xử lý (6 Bước):**
```
Bước 0 → Preflight: git status/branch/remote; không ở main → hỏi chuyển sang main hay dùng --branch
Bước 0.3 → Đồng bộ main với origin (fetch + pull nếu behind; DỪNG nếu conflict)
Bước 1 → Xác định phạm vi (KHÔNG BAO GIỜ git add -A) — luôn xét đủ 3 nhóm/PBI: testcase.md, triage mới nhất, report
Bước 2 → git add đúng phạm vi → rà soát staged (loại file lạ/nhạy cảm)
Bước 3 → Commit `[QC] [{PBI_ID(s)}]`
Bước 4 → In preview → xác nhận (trừ --yes) → git push origin main (không bao giờ --force)
Bước 5 → Báo cáo console (file đã đẩy / còn pending ngoài phạm vi)
```

**Quy tắc quan trọng:** không bao giờ `git add -A`/`--force`/`--no-verify`/`--amend` commit đã push; không tự resolve conflict; không tạo work item TFS (đó là việc của `qc_raise_task`).

---

## Bảng Input/Output nhanh

| Skill | Input chính | Output chính | Ghi đè? |
|---|---|---|---|
| `qc_setup` | `.env`, plugin Chromium | `playwright.config.ts`, `global-setup.ts`, `tsconfig.json` | Tạo/sửa |
| `qc_basepage` | template hardcode | `BasePage.ts` | Tạo nếu thiếu |
| `qc_pre` | `.env`, app đang chạy | `url-aliases.md` + gọi qc_setup + qc_basepage | Cập nhật |
| `qc_detect_component` | `url-aliases.md`, `component-rule.md`, session | `components/component_{alias}.md` | Ghi đè |
| `qc_component_rule` | `component_*.md`, DOM reference | `component-rule.md` | Append |
| `qc_user_flow` | `url-aliases.md`, session | `userflow-{group}.md`, `flow-index.md` | Cập nhật |
| `qc_map_flow` | `component_temp_{alias}.md`, `component-rule.md`, `userflow-{group}.md` | `{AliasLocator}.ts`, `{AliasPage}.ts`, `locator-map.md` | Ghi đè |
| `qc_url_page_map` | `url-aliases.md`, `*Page.ts`, `*Locator.ts` | `url-page-map.md` | Ghi đè |
| `qc_sub-system-map` | `url-page-map.md` | `sub-system-map.json` | Ghi đè |
| `qc_generate` | `spec.md`, `plan.md` (cả hai bắt buộc), `userflow-{group}.md` | `testcase.md`, `playwright/{PBI_ID}/datafake.json`, `knowledge/*.md`, `_IMPACT_INDEX.json` | Tạo mới |
| `qc_auto_test` | `testcase.md`, `playwright/{PBI_ID}/datafake.json`, `sub-system-map.json`, `Locator.ts`/`Page.ts` | `playwright/{PBI_ID}/{PBI_ID}.spec.ts` + per-TC spec, `traces/`, `screenshots/`, `HISTORY.md`; cập nhật Mục 4 + Locator.ts/Page.ts nếu có component mới | Cập nhật/Append |
| `qc_manual_test` | `testcase.md` (TC Manual) | `testcase.md` (Mục 4 + block), `run-manual-*.md`, `HISTORY.md`; gọi `qc_triage`/`qc_raise_task` | Cập nhật/Append |
| `qc_ui_check` | `spec.md` (link Figma), `testcase.md` (TC `(ui)`), Figma (mcp) | `ui-figma/*.png`, `ui-live/*.png`, `ui-check-{PBI_ID}-{YYYYMMDD}.md`; cập nhật cột Trạng thái TC (ui) | Ghi đè |
| `qc_triage` | `HISTORY.md` (Auto+Manual), `ui-check-*.md`, `testcase.md` | `triage-{PBI_ID}-{YYYYMMDD}.md` (PASS/APP_BUG/INFRA/Chưa kết luận + Severity + Lớp + PIC) | Ghi đè (cùng ngày) |
| `qc_raise_task` | `triage-*.md` (duy nhất), `testcase.md` | Bug work item trên TFS (Dev/BA), Discussion comment | Tạo mới (chống trùng) |
| `qc_report` | `triage-*.md`, `testcase.md`, Bug TFS (đọc hết), `follow-up-*.md` (tuỳ chọn) | `report-{PBI}-*.md` (SINGLE) hoặc `report-{SCOPE}-*.md` (AGGREGATE) | Ghi đè (cùng ngày) |
| `qc_follow_up` | Work item TFS (sprint/PBI), `testcase.md` (map US→PBI) | `follow-up-*.md`; đồng bộ dòng "Tiến độ TFS" vào `report-*.md` (mặc định) | Tạo mới / cập nhật dòng |
| `qc_push_result` | `git status`, phạm vi kết quả QC | 1 commit `[QC] […]` trên `origin/main` | Commit + push |
| `qc_login_discover` | `.env`, `.env.{ENV}`, `fingerprints.json` | `fingerprints.json`, `user.json`, `.env.{ENV}` (nếu cần), `global-setup.ts` (nếu cần) | Tạo/cập nhật |

---

## Cấu trúc thư mục output

```
.specify/
├── tests/
│   ├── .env                              ← INPUT: ENV=local
│   ├── .env.local                        ← INPUT: APP_URL=..., PW_HEADLESS=false
│   ├── user.json                         ← Session state (sinh bởi global-setup.ts)
│   ├── playwright.config.ts              ← [qc_setup] testDir: './playwright'
│   ├── global-setup.ts                   ← [qc_setup] login + lưu user.json
│   ├── tsconfig.json                     ← [qc_setup] baseUrl: "."
│   ├── url-aliases.md                    ← [qc_pre] alias → path từ crawl navigation
│   ├── login/                            ← [qc_login_discover] module phát hiện auth flow
│   │   └── fingerprints.json             ← cache: domain → fingerprint (nên commit)
│   ├── playwright/                       ← testDir — Playwright chạy từ đây
│   │   └── {PBI_ID}/
│   │       ├── {PBI_ID}.spec.ts         ← [qc_auto_test] tất cả TC (batch, bước UI thường)
│   │       ├── {TC_ID}.spec.ts          ← [qc_auto_test] per-TC (rerun đơn)
│   │       ├── {PBI_ID}.api.spec.ts     ← [qc_auto_test] bước marker (api) — request fixture
│   │       └── datafake.json            ← [qc_generate] dữ liệu test
│   ├── pages/
│   │   ├── BasePage.ts                   ← [qc_basepage] lớp cha common methods
│   │   ├── url-page-map.md               ← [qc_url_page_map] alias → Page Object
│   │   └── {group}/
│   │       ├── {AliasName}Locator.ts     ← [qc_map_flow] khai báo locators
│   │       └── {alias}/
│   │           └── {AliasName}Page.ts    ← [qc_map_flow] action methods
│   ├── data-catalog/                     ← INPUT cho qc_generate
│   │   └── categories/
│   └── knowledge/
│       ├── _IMPACT_INDEX.json            ← [qc_generate] tạo/cập nhật per PBI
│       ├── {PBI_ID}/
│       │   ├── screen-summary.md         ← [qc_generate]
│       │   └── field-catalog.md          ← [qc_generate]
│       └── {group}/{alias}/
│           └── locator-map.md            ← [qc_map_flow]
│
├── specs/
│   └── {PBI_ID}/
│       ├── spec.md                       ← INPUT bắt buộc cho qc_generate
│       ├── plan.md                       ← INPUT bắt buộc cho qc_generate
│       ├── assets/*.png                  ← INPUT optional (UI mockup)
│       ├── testcase.md                   ← [qc_generate] sinh; [qc_auto_test]/[qc_manual_test]/[qc_ui_check] cập nhật
│       └── auto_test_results/
│           ├── traces/
│           │   └── TC-{NNN}.zip          ← [qc_auto_test] trace per-TC
│           ├── screenshots/
│           │   └── TC-{NNN}-fail-*.png   ← [qc_auto_test] ảnh khi FAILED / auth expired
│           ├── ui-figma/{node}.png        ← [qc_ui_check] ảnh render Figma
│           ├── ui-live/{state}.png        ← [qc_ui_check] screenshot UI live
│           ├── run-{DATETIME}-summary.md ← [qc_auto_test] Data Chaining log + Component mới
│           ├── run-manual-{DATE}-{TIME}-summary.md ← [qc_manual_test]
│           ├── HISTORY.md                ← [qc_auto_test]/[qc_manual_test] lịch sử chạy (Engine: cli+mcp / manual)
│           ├── ui-check-{PBI_ID}-{YYYYMMDD}.md ← [qc_ui_check]
│           ├── triage-{PBI_ID}-{YYYYMMDD}.md ← [qc_triage]
│           ├── report-{PBI_SHORT}-{YYYYMMDD}.md ← [qc_report] (SINGLE)
│           └── follow-up-{PBI_SHORT}-{YYYYMMDD}.md ← [qc_follow_up] (tuỳ chọn, chế độ --pbi)
│
├── memory/
│   ├── constitution.md                   ← INPUT (quy tắc dự án)
│   ├── domain-knowledge.md               ← INPUT (business domain)
│   ├── flow-index.md                     ← [qc_user_flow] index thời gian + trạng thái
│   ├── userflow-{group}.md               ← [qc_user_flow] ASCII diagram + mô tả
│   ├── sub-system-map.json               ← [qc_sub-system-map]
│   └── components/
│       └── component_{alias}.md          ← [qc_detect_component] per màn hình
│
├── rules/
│   └── component-rule.md                 ← [qc_component_rule] selector rules
│
├── reports/                              ← [qc_report]/[qc_follow_up] báo cáo phạm vi nhiều PBI/sprint
│   ├── report-{SCOPE}-{YYYYMMDD}.md       ← [qc_report] AGGREGATE (prefix/nhiều PBI/--all)
│   └── follow-up-{SPRINT}-{YYYYMMDD}.md   ← [qc_follow_up] chế độ SPRINT
│
└── templates/
    └── testcase_template.md              ← INPUT template cho qc_generate (optional)
```

---

## Yêu cầu

- Claude Code CLI (phiên bản hỗ trợ `claude plugin`)
- Node.js >= 16
- Project có Playwright (`@playwright/test`)
- File `.specify/tests/.env` với `ENV=<tên_env>`
- File `.specify/tests/.env.{ENV}` với `APP_URL=http://...`
- File `.specify/tests/user.json` (sinh tự động khi chạy `global-setup.ts` lần đầu)

---

## Quy ước

- Skill **không tự xóa** dữ liệu cũ.
- Skill **không thay đổi** `.env` nếu file đã tồn tại.
- `qc_pre` tự gọi `qc_setup` và `qc_basepage` — không cần gọi riêng khi init project.
- `qc_basepage` và `qc_setup` là internal — không chạy tự động trong pipeline ngoài `qc_pre`.
- `qc_auto_test` tự gọi `qc_ui_check` sau khi chạy xong Automation+API (trừ `--no-ui`) — 1 lệnh `qc_auto_test` là đủ cho cả 3 phần Automation/API/UI; `qc_ui_check` vẫn có thể gọi độc lập để rerun riêng phần UI.
- TC đã `✅ PASSED` / `❌ FAILED` sẽ **không chạy lại** ở lần sau (trừ khi dùng `--reset`).
- TC `⏭ SKIPPED` / `⬜ Chưa test` **sẽ chạy lại** lần tiếp theo.
- `playwright-cli` = mọi thao tác execution; `playwright-mcp` = chỉ discovery DOM (selector mới + Kendo combobox).
- `datafake.json` lưu tại `.specify/tests/playwright/{PBI_ID}/` (cùng thư mục spec.ts).
- `playwright.config.ts` phải có `testDir: './playwright'` và `tsconfig.json` có `baseUrl: "."`.
- Ưu tiên loại trừ INFRA **trước** khi kết luận APP_BUG trong qc_triage.
- `qc_ui_check` bắt buộc có `figma-mcp` (MCP cấp session, không nằm trong `.mcp.json` của plugin) — thiếu thì DỪNG.
- `qc_triage` là **nguồn duy nhất** cho `qc_raise_task`/`qc_report` (cả hai không đọc lại `ui-check-*.md`, không tự phân loại/định tuyến lại — tin theo cột `Lớp`/`PIC` mà `qc_triage` đã gán).
- `qc_raise_task` **ghi** Bug mới lên TFS; `qc_report`/`qc_follow_up` chỉ **đọc** TFS để đối chiếu — không tạo/sửa work item.
- `qc_manual_test` chỉ đụng/thêm TC `Auto/Manual = Manual`; không sửa trạng thái TC `Automation` (địa phận `qc_auto_test`).
- `qc_push_result` không bao giờ `git add -A`/`--force`; chỉ đẩy phạm vi kết quả QC (testcase/triage/report), không đẩy code test trừ `--include-scripts`.

**Thứ tự chạy đề xuất (project mới):**
```
qc_pre → (qc_login_discover nếu cần) → qc_detect_component → qc_component_rule → qc_user_flow
       → qc_map_flow → qc_url_page_map → qc_sub-system-map
       → qc_generate <PBI_ID>
       → qc_auto_test <PBI_ID>          (tự động gọi qc_ui_check <PBI_ID> — trừ --no-ui)
       → qc_manual_test <PBI_ID>        (gọi riêng — phần Manual, không tự động)
       → qc_triage <PBI_ID>
       → qc_raise_task <PBI_ID> → qc_report <PBI_ID> → (qc_follow_up định kỳ)
       → qc_push_result <PBI_ID>
```

> `qc_auto_test <PBI_ID>` = 1 lệnh chạy đủ **Automation + API + UI** (UI qua `qc_ui_check` tự động). Chỉ cần gọi `qc_ui_check` riêng khi muốn rerun mỗi phần UI, hoặc khi lần `qc_auto_test` trước dùng `--no-ui`.

---

> Tài liệu chi tiết (format file, ví dụ đầy đủ, locator strategy): xem [VNR-QCKIT-FLOW.md](./VNR-QCKIT-FLOW.md)
>
> Cập nhật: 2026-07-16
