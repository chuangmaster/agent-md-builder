# AGENTS.md

## Project Overview
[一句話說明此專案是什麼，以及 Agent 的主要任務]

## Setup Commands
- Install deps: `[安裝指令，例如：pnpm install]`
- Start dev server: `[啟動指令]`
- Build: `[建置指令]`

## Testing Instructions
- Run all tests: `[測試指令，例如：pnpm test]`
- Run single test: `[針對單一測試的指令]`
- **所有提交前必須通過測試**
- 若異動了程式碼，必須新增或更新對應測試

## Code Style
<!-- 條件式：若專案已有風格設定檔，使用參照格式；否則直接撰寫規則 -->

<!-- ✅ 情境 A：已存在 .github/copilot-instructions.md 或其他風格設定檔時 -->
> Code style is governed by [`.github/copilot-instructions.md`](.github/copilot-instructions.md). Follow it strictly.
> Additional linting rules are defined in [`.eslintrc.json`](.eslintrc.json).

<!-- ✅ 情境 B：無任何風格設定檔時，直接在此撰寫 -->
- [語言與風格設定，例如：TypeScript strict mode]
- [命名慣例，例如：函式 camelCase、類別 PascalCase]
- [格式設定，例如：單引號、不使用分號]

### Code Style Example
```typescript
// ✅ Good - 描述性命名、適當的錯誤處理
async function fetchUserById(id: string): Promise<User> {
  if (!id) throw new Error('User ID required');
  const response = await api.get(`/users/${id}`);
  return response.data;
}

// ❌ Bad - 模糊命名、無錯誤處理
async function get(x) {
  return await api.get('/users/' + x).data;
}
```

## Project Structure
- `src/` – [說明用途]
- `tests/` – [說明用途]
- `docs/` – [說明用途]

## PR Instructions
- Title format: `[格式，例如：[project-name] <Title>]`
- 提交前必須執行：`[lint 指令]` 與 `[test 指令]`

## Security Considerations
- 禁止提交任何 secrets 或 API keys
- [其他安全注意事項]

## Boundaries
- ✅ **Always:** [必做事項]
- ⚠️ **Ask first:** [需確認事項，例如：資料庫 schema 變更、新增依賴套件]
- 🚫 **Never:** [禁止事項，例如：提交 secrets、修改 `node_modules/`、移除失敗的測試]
