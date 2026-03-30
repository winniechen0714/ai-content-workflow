---
name: ai-content-workflow
description: AI 內容製作工作流：分析 markdown 文章、規劃圖片需求、用 notebooklm-py 生成總覽型 infographic、用 Gemini CLI + nanobanana 生成精確控制的插圖，最後把圖片引用嵌回文章。當使用者想為部落格文章、技術文件、行銷內容生成配圖，或提到 notebooklm、gemini 圖片生成、infographic、文章配圖時，觸發此 skill。即使使用者只說「幫這篇文章配圖」或「生成插圖」也應觸發。
---

# AI 內容製作工作流

Claude Code 作為指揮中心，串接 notebooklm-py 和 Gemini CLI（含 nanobanana 擴充），從文章分析到圖表生成的一條龍流程。

## 工具鏈

```
Claude Code（指揮中心：分析文章、規劃圖片需求、整合產出）
├── notebooklm-py  ── Google NotebookLM（自動摘要、infographic、mind map、audio）
└── gemini CLI     ── Gemini + nanobanana（自訂圖片：流程圖、對比圖、成效卡片）
```

## 環境確認（開始前先做）

```bash
# 確認 notebooklm-py 已安裝
notebooklm --version

# 確認 Gemini CLI 可用
gemini --version
```

若未安裝，告知使用者：
- notebooklm-py：`pip install "notebooklm-py[browser]"` + `playwright install chromium` + `notebooklm login`
- Gemini CLI + nanobanana：需要 Gemini API key，向 Scott 取得

## 核心判斷：NotebookLM vs Gemini

| 狀況 | 使用工具 |
|------|----------|
| 需要 AI 自己決定怎麼呈現（整篇文章摘要圖、心智圖） | NotebookLM |
| 需要精確指定文字、數字、版面（流程圖、對比表、成效卡片、封面） | Gemini + nanobanana |

## 執行流程

### Step 1：讀取並分析文章

讀取目標 markdown 文章，分析：
- 文章的核心主張和段落結構
- 哪些段落有數據、流程、對比、時程等適合視覺化的內容
- 文章的目標讀者和使用情境

### Step 2：規劃圖片清單

根據分析，列出圖片需求，每張圖說明：
- 圖片用途（封面、段落插圖、總覽圖）
- 使用哪個工具及理由
- 預期放在文章哪個位置

範例規劃：
```
1. 封面圖 → gemini（需要精確左右分割構圖和品牌文字）
2. 成效數據卡片 → gemini（需要精確數字和標籤）
3. 決策流程圖 → gemini（需要精確的流程分支文字）
4. 整篇文章總覽 infographic → notebooklm（讓 AI 自己抓重點）
```

確認圖片清單後再繼續。

### Step 3：NotebookLM 生成總覽圖

```bash
# 上傳文章到新 notebook
notebooklm create --title "文章標題"
notebooklm upload --notebook-id <id> <文章路徑>

# 生成 infographic（繁中）
notebooklm generate --notebook-id <id> --type infographic --language zh_Hant --output <輸出路徑>

# 可選：mind map
notebooklm generate --notebook-id <id> --type mind_map --language zh_Hant --output <輸出路徑>
```

注意：
- 語言代碼是 `zh_Hant`，不是 `zh-TW`
- 若登入過期：`notebooklm login`（需要瀏覽器互動）
- 生成結果不可控，若不滿意只能重新生成

### Step 4：Gemini + nanobanana 生成精確圖片

**一次只生成一張**，避免 rate limit（429 錯誤）。

```bash
gemini --extension nanobanana "
CRITICAL: All text MUST be in Traditional Chinese.

[圖片類型和用途]

版面：[寬度 x 高度，例如 1200x630]
風格：[顏色、字體風格]

文字元素（逐字列出所有文字）：
- 標題：「完整標題文字」
- 標籤：「標籤 A」、「標籤 B」
- 數值：「87%」、「3.2x」
[繼續列出所有文字]

佈局：[描述版面配置]
" --output <輸出路徑>
```

**中文渲染注意事項**：
- prompt 開頭必須加 `CRITICAL: All text MUST be in Traditional Chinese`
- 逐字列出所有文字元素，不要讓 AI 自己猜
- 已知問題：「迭代」可能被渲染成「送代」，生成後需人工檢查
- 若中文錯誤，調整 prompt 後重新生成

### Step 5：品質檢查

每張圖生成後：
1. 確認圖片檔案存在且可正常開啟
2. 檢查所有中文文字是否正確（特別注意罕見字）
3. 確認版面和數據與文章內容一致
4. 若有問題，修改 prompt 重新生成

### Step 6：嵌入文章

把圖片引用加入 markdown：

```markdown
![圖片說明](./infographics/圖片檔名.png)
```

建議圖片集中放在 `infographics/` 子目錄。

## 踩坑紀錄

| 問題 | 解法 |
|------|------|
| notebooklm 登入過期 | `notebooklm login`，需要瀏覽器互動 |
| NotebookLM 語言代碼 | 繁中是 `zh_Hant` 不是 `zh-TW` |
| Gemini 429 rate limit | 不要平行跑多個 gemini 指令，一次一張依序執行 |
| 中文文字渲染錯誤 | prompt 開頭加 `CRITICAL: All text MUST be in Traditional Chinese`，並逐字列出所有文字 |
| nanobanana「迭代」→「送代」 | 目前 AI 已知問題，需後製修正 |
| NotebookLM infographic 檔案大 | 約 5-6MB 正常，gemini 生成約 300-600KB |

## 輸出確認

完成後回報：
- 生成了哪些圖片、用哪個工具
- 圖片路徑
- 是否有中文渲染問題需要人工處理
- 已更新哪些文章引用
