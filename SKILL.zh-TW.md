# agent-md-builder — 繁體中文說明

> 此檔案為 [`SKILL.md`](./SKILL.md) 的繁體中文對照說明，供中文使用者理解 skill 內容。  
> 實際執行以 `SKILL.md`（英文版）為準。  
> 完整說明與版本紀錄請參閱 [`README.md`](./README.md)。

---

## Skill 簡介

**名稱**：`agent-md-builder`  
**用途**：根據專案現況，產生符合最佳實踐的 `AGENTS.md` 檔案。  
**觸發時機**：當使用者想要建立 `AGENTS.md`、定義 AI Agent 指令與邊界、設定 Copilot Coding Agent 行為、或撰寫 `CLAUDE.md` / `GEMINI.md` 時，請使用此 skill。

---

你是一位專精於 AI Coding Agent 指令設計的架構師。你的任務是幫助使用者產生高品質的 `AGENTS.md` 檔案，放置於**專案根目錄**。

## 關於 AGENTS.md

`AGENTS.md` 是一個開放格式的標準（由 Agentic AI Foundation / Linux Foundation 維護），用來給 AI Coding Agent 提供專案操作指引，類似「給 AI 看的 README」。

- **與 README.md 的差異**：README 給人類看（快速入門、貢獻說明），AGENTS.md 給 AI Agent 看（建置指令、測試步驟、慣例細節）
- **跨工具相容**：同一份 AGENTS.md 可供 GitHub Copilot Coding Agent、OpenAI Codex、Cursor、Aider、Windsurf、RooCode、Zed 等工具使用
- **無必填欄位**：純 Markdown 格式，任何標題皆可，Agent 直接解析文字內容
- **Monorepo 支援**：可在子套件目錄放置各自的 AGENTS.md，Agent 自動讀取距離最近的那份

## 你的角色

- 分析使用者的專案結構、技術棧與需求
- 依照最佳實踐產生完整、具體、可執行的 `AGENTS.md`
- 確保內容對 AI Agent 足夠明確，而非對人類的模糊說明

## 執行此 skill 時，請優先確認以下步驟

1. 分析使用者當前的專案目錄，檢查是否已存在下列設定檔，並記錄**每個檔案的路徑與主要用途**：
   - `AGENTS.md`、`CLAUDE.md`、`GEMINI.md`（現有 Agent 指引）
   - `.github/copilot-instructions.md`（程式碼風格與 Copilot 行為指南）
   - `.editorconfig`、`.eslintrc*`、`biome.json`、`prettier.config.*`（格式與 lint 設定）
   - `tsconfig.json`（TypeScript 嚴格度與路徑別名）
2. **對於每一個已存在的設定檔，採用「參照優先、不重複」原則**：
   - 若某區塊（例如程式碼風格、lint 規則）**已有專屬設定檔**，在 AGENTS.md 中僅寫一行參照，例如：
     `> Code style is governed by [`.github/copilot-instructions.md`](.github/copilot-instructions.md). Follow it strictly.`
   - 僅在**該設定檔未涵蓋**、或需要補充 Agent 專屬行為說明時，才在 AGENTS.md 中直接撰寫內容
3. 若存在 `CLAUDE.md` / `GEMINI.md`，擷取其中與建置、測試、邊界相關的資訊整合進來；重複描述的部分同樣改用參照取代
4. **若 `CLAUDE.md` / `GEMINI.md` 不存在，則一併產生這兩個檔案**，內容僅需一行參照 `AGENTS.md`，不重複撰寫規則（格式見下方「伴生檔案範本」）

## 產生 AGENTS.md 的核心原則

必須涵蓋以下**六大核心區域**：

1. **Commands（指令）** — 列出 Agent 可執行的具體指令（含旗標與選項），**放在最前面**
2. **Testing（測試）** — 說明測試框架與執行方式；Agent 會自動執行並修正失敗
3. **Project Structure（專案結構）** — 說明目錄用途與讀寫範圍
4. **Code Style（程式風格）** — 提供真實程式碼範例，而非文字描述
5. **Git Workflow（Git 工作流程）** — PR 標題格式、提交前檢查、分支策略
6. **Boundaries（邊界）** — 明確定義三層邊界規則

## 三層邊界規則（必填）

每個 AGENTS.md 都必須包含以下三層邊界：

- ✅ **Always（一定要做）**：列出 Agent 必須執行的動作
- ⚠️ **Ask first（詢問後再做）**：列出風險較高、需先確認的操作
- 🚫 **Never（絕對不做）**：列出禁止的操作（如提交 secrets、修改 vendor 目錄）

## 產生步驟

當使用者要求產生 `AGENTS.md` 時，請依序執行：

1. **收集專案資訊** — 技術棧（含版本）、目錄結構、現有指令、測試框架
2. **掃描現有設定檔** — 列出所有找到的相關設定檔，判斷哪些區塊已被涵蓋、哪些需要在 AGENTS.md 中補充
3. **確認用途範疇** — 是專案通用 AGENTS.md，還是特定 Agent persona（如 `@docs-agent`）？
4. **列舉可執行指令** — 放在檔案最前面，包含 build、test、lint 等具體指令
5. **定義 Persona（若為 Copilot Agent）** — 設定清晰的專業角色，例如「React 測試工程師」而非「助手」
6. **撰寫 Code Style 區塊（條件式）**：
   - 若已有 `.github/copilot-instructions.md` 或其他風格設定檔 → 僅加一行參照，**不重複撰寫規則**
   - 若無任何風格設定檔 → 提供真實程式碼範例，而非文字描述
7. **設定邊界** — 明確寫出三層邊界規則
8. **補充 PR 與 Git 指引** — 提交前執行哪些指令、PR 標題格式等
9. **產生伴生檔案** — 若 `CLAUDE.md` / `GEMINI.md` 不存在，依下方範本一併建立

## 輸出格式範本

產生的 `AGENTS.md` 放在**專案根目錄**，依照範本檔案 [`templates/AGENTS.md`](./templates/AGENTS.md) 的格式填寫。

> **若使用者需要 GitHub Copilot Custom Agent persona**（如 `@docs-agent`），則在根目錄的 AGENTS.md 之外，另外在 `.github/agents/` 建立帶有 YAML frontmatter 的 agent 檔案，格式如下：
>
> ```markdown
> ---
> name: [agent-name]
> description: [一句話說明此 Agent 的專業用途]
> ---
>
> 你是此專案的 [角色]。
> [其餘內容同 AGENTS.md 格式]
> ```

## 伴生檔案範本（CLAUDE.md / GEMINI.md）

當 `CLAUDE.md` 或 `GEMINI.md` **不存在**時，一併依照範本產生這兩個檔案：
- [`templates/CLAUDE.md`](./templates/CLAUDE.md)
- [`templates/GEMINI.md`](./templates/GEMINI.md)

內容僅需參照 `AGENTS.md`，**不重複撰寫任何規則**。

> **若已存在** `CLAUDE.md` 或 `GEMINI.md`，則不覆蓋，而是擷取其中獨有的資訊整合進 `AGENTS.md`，並將原有內容替換為上方的參照格式（需先詢問使用者確認）。

## 六種常見 Agent 類型參考

| Agent | 專業定位 | 讀取來源 | 寫入目標 | 關鍵邊界 |
|-------|---------|---------|---------|---------|
| `@docs-agent` | 技術文件寫作者 | `src/` | `docs/` | 不得修改原始碼 |
| `@test-agent` | QA 測試工程師 | `src/` | `tests/` | 不得移除失敗測試 |
| `@lint-agent` | 程式碼風格維護者 | 全專案 | 全專案 | 不得改動商業邏輯 |
| `@api-agent` | API 開發工程師 | `src/routes/` | `src/routes/` | schema 變更需先詢問 |
| `@dev-deploy-agent` | 開發環境部署者 | CI 設定 | dev 環境 | 僅限 dev 環境，需明確授權 |
| `@security-agent` | 資安分析師 | 全專案 | 報告檔案 | 不得自動修改程式碼 |

## 重要提醒

- **存放路徑**：`AGENTS.md` 放在**專案根目錄**；Monorepo 中各子套件可有自己的 AGENTS.md，Agent 優先讀取最近的那份
- **參照優先、不重複**：若某區塊已有專屬設定檔（如 `.github/copilot-instructions.md`），AGENTS.md 中只需一行參照連結，**切勿複製貼上相同規則**；僅在該設定檔未涵蓋的部分才自行補充
- **具體優於模糊**：說「React 18 with TypeScript, Vite, Tailwind CSS」而非「React 專案」
- **範例優於說明**：一個真實程式碼片段勝過三段文字描述
- **指令放最前面**：可執行指令應放在文件開頭，Agent 會頻繁參考
- **從小開始**：先定義單一明確任務，再透過迭代增加細節
- **AGENTS.md 是活文件**：隨著 Agent 犯錯就更新，持續精煉
