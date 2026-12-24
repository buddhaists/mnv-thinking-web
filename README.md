# MNV 密涅瓦思考夥伴（互動網頁版）

把 [mnv-thinking-skill](https://github.com/charlesjr0719dev/mnv-thinking-skill) 轉成單頁式互動網頁：諮詢、78 個思考角度圖鑑、思考體檢表、猜角度遊戲，並可下載 Word、Markdown、網頁檔與圖卡。

## 檔案

- `index.html`：版面與樣式
- `app.js`：互動、音效、給 Claude 的規則、檔案輸出
- `kb.json`：78 個思考角度，由原 Skill 的知識庫轉換而來

## 兩種諮詢模式

- 引導模式：獨立運作，不需登入、API Key 或任何 AI。依關鍵字挑角度，用 `kb.json` 裡的題庫（`qs`）提問，診斷由使用者自己完成。GitHub Pages 和本機都使用這個模式。
- Claude 模式：在 claude.ai Artifact 裡開啟時自動使用，由使用者自己的 Claude 帳號診斷與對話，不需要 API Key。

引導模式另有「登入 Claude 使用」和「登入 Gemini 使用」按鈕：複製提問內容後打開官方網站，由使用者在那裡登入並貼上。這個網頁不處理任何帳號或密碼。

題庫是這個網頁新增的內容，不屬於原 Skill 的知識庫。

`kb.json` 以 fetch 載入，所以本機預覽要透過伺服器：

    python3 -m http.server

修改 `app.js` 或 `kb.json` 後，請把網址後面的 `?v=3`（`kb.json` 是 `?v=2`） 往上加，避免瀏覽器使用舊檔。

## 來源與授權

原作者 Charles Yang（charlesjr0719dev），MIT 授權，見 `LICENSE`。內容為個人學習筆記，不代表 Minerva 官方教材，原始 Habits of Cognition 框架版權歸 Minerva 大學所有。原作者註明僅供個人學習，請勿商用。
