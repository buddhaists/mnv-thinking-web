# MNV 密涅瓦思考夥伴（互動網頁版）

把 [mnv-thinking-skill](https://github.com/charlesjr0719dev/mnv-thinking-skill) 轉成單頁式互動網頁：諮詢、78 個思考角度圖鑑、思考體檢表、猜角度遊戲，並可下載 Word、Markdown、網頁檔與圖卡。

## 檔案

- `index.html`：版面與樣式
- `app.js`：互動、音效、給 Claude 的規則、檔案輸出
- `kb.json`：78 個思考角度，由原 Skill 的知識庫轉換而來

## 執行

諮詢功能使用 claude.ai Artifact 提供的 `window.claude`，必須在 claude.ai 裡開啟，使用者用自己的 Claude 帳號，不需要 API Key。

在其他地方（例如 GitHub Pages 或本機伺服器）開啟時，諮詢、朗讀與語音輸入無法使用，圖鑑、體檢、遊戲與下載仍可使用。`kb.json` 以 fetch 載入，所以本機預覽要透過伺服器：

    python3 -m http.server

## 來源與授權

原作者 Charles Yang（charlesjr0719dev），MIT 授權，見 `LICENSE`。內容為個人學習筆記，不代表 Minerva 官方教材，原始 Habits of Cognition 框架版權歸 Minerva 大學所有。原作者註明僅供個人學習，請勿商用。
