# spckit2jirafmt-imptak-skill

A [Claude Code](https://claude.ai/claude-code) skill that reads [spec-kit](https://github.com/github/spec-kit) generated Markdown artifacts after a complete specify-to-implement cycle, classifies the spec as a **BUG fix** or **Requirement**, formats the content into a structured Jira-ready document using the appropriate template, and converts it to Jira-compatible HTML via `md2jira-html-skill`.

---

## Table of Contents / 目錄

- [English](#english)
- [繁體中文](#繁體中文)

---

## English

### What It Does

After finishing a spec-kit implementation cycle, this skill:

1. **Locates** the spec-kit files in `specs/<###-branch>/`
2. **Reads** `spec.md`, `plan.md`, `research.md`, `data-model.md`, `tasks.md`, `quickstart.md`
3. **Classifies** the spec as a BUG/problem fix or a feature/enhancement requirement
4. **Fills in** the appropriate Jira template — concise, bullet points, tables, with large files referenced by path
5. **Calls** `md2jira-html-skill` to convert the result into Jira HTML source code ready for direct pasting

### Trigger Phrases

This skill activates when you say things like:

- `upload task to Jira`
- `update Jira ticket`
- `create Jira task from spec`
- `sync spec to Jira`
- `prepare Jira content`
- `format for Jira`
- `post to Jira`

### Templates

#### Template A — BUG / Problem Fix

Used when `spec.md` describes a bug, error, crash, regression, or incorrect behavior.

| Section | Content |
|---------|---------|
| 1. Background | Context, reporter, environment, scenario |
| 2. Problem Analysis | Symptoms, root cause, relevant logs/artifacts |
| 3. Solution | Options considered, chosen approach, rationale |
| 4. Implementation | Tech stack, key changes, data model changes |
| 5. Verification | Unit tests, integration tests, manual validation, success criteria |

#### Template B — Requirement (Feature / Enhancement / Spec Change)

Used when `spec.md` describes new functionality, optimization, or a specification update.

| Section | Content |
|---------|---------|
| 1. Requirements | Requester, business reason, priority user stories |
| 2. Specification / Description | Approach, functional requirements, success criteria |
| 3. Features / Optimization | Architecture, design decisions, data model, interface contracts |
| 4. Implementation | Tech stack, project structure, completed task list |
| 5. Verification | Unit/integration/contract tests, manual validation, success criteria |

Additional sections (e.g., Migration Plan, Known Limitations, Dependencies) are added automatically if the spec-kit files contain relevant information not covered by the template.

### Prerequisite

- [spec-kit](https://github.com/github/spec-kit) must be installed and the full cycle (`/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`) must be complete
- [`md2jira-html-skill`](https://github.com/Kinolian1107/md2jira-html-skill) must be installed (called automatically at the end)

### File Structure

```
spckit2jirafmt-imptak-skill/
├── SKILL.md                    # Skill definition and instructions
├── evals/
│   └── evals.json              # Test cases
└── references/
    └── speckit-files.md        # Spec-kit file format reference
```

### Installation

Copy or symlink `spckit2jirafmt-imptak-skill/` into your Claude Code skills directory:

```bash
# Example: link into a project's .claude/skills/
ln -s /path/to/spckit2jirafmt-imptak-skill \
      /your/project/.claude/skills/spckit2jirafmt-imptak-skill
```

---

## 繁體中文

### 功能說明

在完成 spec-kit 的實作週期後，這個 skill 會：

1. **定位** `specs/<###-branch>/` 下的 spec-kit 文件
2. **讀取** `spec.md`、`plan.md`、`research.md`、`data-model.md`、`tasks.md`、`quickstart.md`
3. **判斷** 此次 Specify 是 BUG/問題修復，還是需求（新功能、優化、規格變更）
4. **套用對應模板**，內容簡潔明瞭、條列或表格呈現，大型檔案以路徑參考取代內文複製
5. **呼叫** `md2jira-html-skill`，將整理好的 Markdown 轉換成符合 Jira 原始碼的 HTML 格式

### 觸發時機

當你說出以下類似的話時，此 skill 會自動啟動：

- `上傳 task 到 Jira`
- `更新 Jira ticket`
- `把 spec 建立成 Jira 任務`
- `同步 spec 到 Jira`
- `準備 Jira 內容`
- `整理成 Jira 格式`
- `task jira 上傳 / 更新`

### 模板說明

#### 模板一：BUG / 問題

當 `spec.md` 描述的是 bug、錯誤、崩潰、迴歸問題或非預期行為時使用。

| 章節 | 內容 |
|------|------|
| 1. 背景 | 問題出現的案例或背景、回報者、環境 |
| 2. 問題分析 | 觀察到的狀況、Log、根本原因 |
| 3. 解決方案 | 思考過的方案、最終選擇的方法與原因 |
| 4. 實作 | 技術堆疊、主要變更項目、資料模型異動 |
| 5. 驗證 | 單元測試、整合測試、手動驗證、成功標準 |

#### 模板二：需求（新功能 / 優化 / 規格變更）

當 `spec.md` 描述的是新功能開發、系統優化或規格調整時使用。

| 章節 | 內容 |
|------|------|
| 1. 需求 | 需求者、需求原因、優先級 User Story |
| 2. 規格 或說明 | 解決方向、功能需求、成功標準 |
| 3. 功能 或優化 | 架構設計、關鍵設計決策、資料模型、介面合約 |
| 4. 實作 | 技術堆疊、專案結構、已完成的任務清單 |
| 5. 驗證 | 單元/整合/合約測試、手動驗證步驟、成功標準 |

若 spec-kit 文件中有重要內容不在上述模板項目內（如：上線計畫、已知限制、相依套件），skill 會自動新增額外章節。

### 前提條件

- 需先安裝 [spec-kit](https://github.com/github/spec-kit)，並完成完整週期（`/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`）
- 需安裝 [`md2jira-html-skill`](https://github.com/Kinolian1107/md2jira-html-skill)（skill 結尾時自動呼叫）

### 檔案結構

```
spckit2jirafmt-imptak-skill/
├── SKILL.md                    # Skill 定義與指令說明
├── evals/
│   └── evals.json              # 測試案例
└── references/
    └── speckit-files.md        # spec-kit 文件格式參考
```

### 安裝方式

將 `spckit2jirafmt-imptak-skill/` 複製或建立符號連結至 Claude Code skills 目錄：

```bash
# 範例：連結到專案的 .claude/skills/ 目錄
ln -s /path/to/spckit2jirafmt-imptak-skill \
      /your/project/.claude/skills/spckit2jirafmt-imptak-skill
```

---

## License

MIT
