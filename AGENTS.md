# html-visual-editor — agent 規則

> 全域規則是準則；本檔只寫階段與專屬事項，只能更嚴。`CLAUDE.md` 只放 `@AGENTS.md`。

**階段：開發期**（2026-11-11，SM-64）。階段只能由人改。沒有 CI：合併前自己跑 `npm run build` 並做 self-review。
⚠️ 公開 repo：不得寫入客戶名稱、內部路徑、憑證或內部文件連結。發行 vsix 先經 1ason 同意。

## 技術
- VS Code／Kiro 擴充套件，不是 Docker 專案：TypeScript + esbuild + Quill + iframe 預覽。
- Extension Host（`src/extension/`）與 Webview（`src/webview/`）只透過 `postMessage` 通訊。
- 不手動編輯編譯產物（`dist/`、`media/rich-editor-bundle.js`）。
- Spec 放 `.kiro/spec/{feature}/`（單數）。

## Webview 三大鐵則
1. CSP 必須含 `${webview.cspSource}`。
2. `acquireVsCodeApi()` 只能呼叫一次。
3. HTML 要提供 bundle 需要的元素 ID：`sourceArea`、`editor`、`preview`。

## 指令
`npm run build`｜`npm run watch`｜F5 開除錯視窗

## 先讀（`.kiro/steering/`）
| 情境 | 檔案 |
|---|---|
| 寫程式、打包、安裝 | `tech.md`、`structure.md` |
| 嚴格模式的新功能 | `basic.md` 第 5 節 |
