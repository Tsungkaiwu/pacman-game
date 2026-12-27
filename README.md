# PAC-MAN 網頁版

## 快速測試
直接開啟 `index.html` 即可在桌面瀏覽器遊玩。手機可開啟同一個 HTML 檔案（視瀏覽器及檔案管理器而定）；觸控方向鍵已內建。

## 發佈成大家都能玩的網址（免費方案：GitHub Pages）
1. 登入 GitHub，建立一個新的 Public repository，例如 `pacman-game`。
2. 將本資料夾內的 `index.html`、`manifest.webmanifest`、`sw.js` 上傳到 repository 根目錄。
3. 到 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
5. 等待 GitHub Pages 部署完成，會提供一個公開網址，任何人都可用手機或電腦開啟遊玩。

## 手機安裝
部署完成後，用手機 Chrome / Safari 開啟公開網址：
- Android Chrome：選單 →「安裝應用程式」或「加到主畫面」。
- iPhone Safari：分享 →「加入主畫面」。
此專案含 PWA manifest 與 Service Worker；需透過 HTTPS 網站（例如 GitHub Pages）才能啟用完整安裝及離線快取。

## 操作
- 手機：按住方向鍵。
- 電腦：方向鍵或 WASD。
- 空白鍵：暫停/繼續。
- 按「開始遊戲」後才開始遊玩。
