# LINE Bot + Gemini File Search 智慧文件助理

結合 **LINE Messaging API** 與 **Google Gemini File Search API** 的全託管式 RAG 文件問答機器人，支援直接於 LINE 聊天室或群組上傳多種文件與圖片進行問答、來源引用展開與多輪對話記憶，並支援部署至 **Vercel Serverless** 或 **Docker / Google Cloud Run**。

---

## ⚙️ 環境變數設定

啟動或部署前請設定以下環境變數：

| 變數名稱 | 必填 | 預設值 | 說明 |
| :--- | :---: | :--- | :--- |
| `ChannelSecret` | ✅ | — | LINE Messaging API Channel Secret |
| `ChannelAccessToken` | ✅ | — | LINE Messaging API Channel Access Token |
| `GOOGLE_API_KEY` | ✅ | — | Google AI Studio Gemini API Key（File Search 僅支援 Gemini Developer API） |
| `GEMINI_MODEL` | ❌ | `gemini-3.5-flash-lite` | 主要使用的語言與圖片分析模型 |
| `GEMINI_FALLBACK_MODELS` | ❌ | `gemini-3.6-flash,gemini-4-hydrogen,gemini-4-argon` | 主模型遇到 `503` 忙碌時依序自動切換的備援模型（逗號分隔） |

---

## 🤖 Gemini 模型與備援設定

可透過環境變數 `GEMINI_MODEL` 與 `GEMINI_FALLBACK_MODELS` 調整文件問答及圖片分析使用的模型：

```bash
export GEMINI_MODEL=gemini-3.5-flash-lite
export GEMINI_FALLBACK_MODELS=gemini-3.6-flash,gemini-4-hydrogen,gemini-4-argon
```

* 未設定 `GEMINI_MODEL` 時預設使用 **`gemini-3.5-flash-lite`**；若設定為空白字串會在啟動時報錯。
* 當主模型因尖峰高負載回傳 **`503 UNAVAILABLE`** 時，系統會依 `GEMINI_FALLBACK_MODELS` 清單順序自動切換至可用模型（有記憶對話亦會保留上下文歷史）；若所有候選模型皆忙碌，將回傳友善提示請使用者稍後重試。
* 更換模型前請確認帳號具備存取權限，且支援 Gemini API File Search 與圖片輸入。變更環境變數後需重新啟動或重新部署（Redeploy）。

文件清單會讀取所有 API 分頁，每頁顯示 10 份；查詢失敗會顯示錯誤，不會誤認為沒有文件。匯入仍在處理中時請稍後檢查清單，避免重複上傳。

---

## 🚀 本地啟動測試

```bash
pip install -r requirements.txt
export ChannelSecret="<YOUR_LINE_SECRET>"
export ChannelAccessToken="<YOUR_LINE_TOKEN>"
export GOOGLE_API_KEY="<YOUR_GEMINI_API_KEY>"
uvicorn main:app --reload --port 8000
```

---

### 📁 Vercel 環境檔案格式支援

由於 Vercel Serverless 環境的限制（無法安裝 LibreOffice），檔案格式支援與 Docker/Cloud Run 部署有所不同：

#### ✅ 完整支援的格式

| 格式 | 副檔名 | 說明 |
|------|--------|------|
| PDF | `.pdf` | ✅ 完整支援 |
| Word (新版) | `.docx` | ✅ 完整支援 |
| PowerPoint (新版) | `.pptx` | ✅ 完整支援 |
| 純文字 | `.txt` | ✅ 完整支援 |
| Markdown | `.md` | ✅ 完整支援 |
| HTML | `.html`, `.htm` | ✅ 完整支援 |
| CSV | `.csv` | ✅ 完整支援 |
| XML | `.xml` | ✅ 完整支援 |
| RTF | `.rtf` | ✅ 完整支援 |

#### ⚠️ 需要手動轉換的格式

| 格式 | 副檔名 | Vercel 環境 | 解決方案 |
|------|--------|-------------|----------|
| Word (舊版) | `.doc` | ❌ 無法自動轉換 | 請先用 Microsoft Word 另存為 `.docx` |
| PowerPoint (舊版) | `.ppt` | ❌ 無法自動轉換 | 請先用 PowerPoint 另存為 `.pptx` |

#### 💡 為什麼有這個限制？

- **Docker / Cloud Run 部署**：可以安裝 LibreOffice，支援 `.doc` → `.docx` 和 `.ppt` → `.pptx` 自動轉換
- **Vercel Serverless 部署**：無法安裝系統套件（如 LibreOffice），因此舊版格式需要手動轉換

> 📝 **建議**：如果經常需要處理 `.doc` 或 `.ppt` 檔案，建議使用 Docker 部署到 Google Cloud Run 或其他支援 Docker 的平台。

---

## 🤔 常見問題

### Vercel 部署

**Q: 為什麼在 Vercel 上無法上傳 .doc 或 .ppt 檔案？**
A: Vercel Serverless 環境無法安裝 LibreOffice，因此無法自動轉換舊版 Office 格式。請先使用 Microsoft Office 將檔案另存為新版格式（.docx 或 .pptx）後再上傳。

**Q: Vercel 和 Docker 部署有什麼差異？**
A: 
- **Vercel**：部署簡單、自動擴展、免費額度，但不支援 .doc/.ppt 自動轉換；且 Serverless 實例回收後記憶體中的對話上下文會重置（已上傳的雲端文件不受影響）。
- **Docker (Cloud Run)**：完整功能支援，包括 .doc/.ppt 自動轉換，但需要設定較多。

**Q: 如何選擇部署方式？**
A: 
- 如果主要使用 PDF、DOCX、PPTX 等新版格式 → 選擇 **Vercel**（簡單快速）
- 如果需要支援 .doc/.ppt 舊版格式 → 選擇 **Docker + Cloud Run**（完整功能）

### Gemini API 與錯誤排解

**Q: 遇到 `503 UNAVAILABLE` 怎麼辦？**
A: 代表當下呼叫的模型端點正處於高負載。程式已內建 `GEMINI_FALLBACK_MODELS` 自動切換備援；若仍頻繁發生，可將 `GEMINI_MODEL` 改為較穩定的輕量模型（如 `gemini-3.5-flash-lite`）後於 Vercel 重新部署。

**Q: 遇到 `429 RESOURCE_EXHAUSTED`（prepayment credits are depleted）怎麼辦？**
A: 代表該專案在 Google AI Studio 的 Prepay 預付額度已用盡，請前往 [Google AI Studio](https://aistudio.google.com/) 的 Billing 頁面補充額度或確認專案計費狀態。
