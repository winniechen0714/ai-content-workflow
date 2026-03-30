# AI 內容製作工作流

用 Claude Code 作為指揮中心，串接 notebooklm-py CLI 和 Gemini CLI（含 nanobanana 擴充），實現從文章分析到圖表生成的一條龍內容製作流程。

## 工具鏈

```
Claude Code（指揮中心：分析文章、規劃圖片需求、整合產出）
├── notebooklm-py  ── Google NotebookLM（自動摘要、infographic、mind map、audio）
└── gemini CLI     ── Gemini + nanobanana（自訂圖片：流程圖、對比圖、成效卡片）
```

## 安裝

### 1. notebooklm-py

```bash
pip install "notebooklm-py[browser]"
playwright install chromium
notebooklm login
```

### 2. Gemini CLI + nanobanana

```bash
npm install -g @google/gemini-cli
gemini extensions install https://github.com/gemini-cli-extensions/nanobanana
```

需要 Gemini API key，設定環境變數：

```bash
export GEMINI_API_KEY="your-api-key"
export NANOBANANA_API_KEY="your-api-key"
```

## 使用方式

在 Claude Code 中把 `ai-content-workflow.md` 加入 skills，對任何 markdown 文章說「幫這篇文章配圖」即可觸發完整流程：

1. Claude 讀取並分析文章結構
2. 規劃圖片清單（哪些用 NotebookLM、哪些用 Gemini）
3. 呼叫 notebooklm-py 生成總覽型 infographic
4. 呼叫 Gemini + nanobanana 生成精確控制的插圖
5. 把圖片引用嵌回 markdown

## 核心判斷：NotebookLM vs Gemini

| 情境 | 工具 |
|------|------|
| 讓 AI 自己決定怎麼呈現（整篇摘要圖、心智圖） | NotebookLM |
| 需要精確指定文字、數字、版面（流程圖、對比表、封面） | Gemini + nanobanana |

## 踩坑紀錄

| 問題 | 解法 |
|------|------|
| notebooklm 登入過期 | `notebooklm login`，需要瀏覽器互動 |
| NotebookLM 語言代碼 | 繁中是 `zh_Hant` 不是 `zh-TW` |
| Gemini 429 rate limit | 一次只跑一張，不要平行執行 |
| 中文文字渲染錯誤 | prompt 開頭加 `CRITICAL: All text MUST be in Traditional Chinese` 並逐字列出所有文字 |
| nanobanana「迭代」→「送代」 | 已知問題，需後製修正 |
