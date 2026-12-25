# 血壓記錄 PWA

個人血壓記錄 App（離線優先，可安裝到手機主畫面）。
資料存在使用者自己的 Google 試算表，本專案不含任何個人資料。

## 檔案
- `index.html`：App 本體（單一檔案）
- `manifest.json`、`sw.js`：PWA 設定與離線快取（每次更新請升 `sw.js` 的 `VERSION`）
- `install.html`、`qr-install.png`：安裝頁與 QR Code（QR 指向 `install.html`）
- `icon-*.png`、`apple-touch-icon.png`：圖示（含 maskable）

## 雲端同步（選用）
`Code.gs` 不在這個 repo，要自己貼到 Google Apps Script：
1. 把 `API_TOKEN` 改成自己的長密碼
2. 部署為「網頁應用程式」，誰可以存取選「任何人」
3. 若 `Code.gs` 有改動，記得「管理部署作業 → 新版本」重新部署
4. 把 `/exec` 網址與密碼貼到 App 的「設定 → 雲端同步」
