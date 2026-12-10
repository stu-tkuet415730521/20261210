# 🏝️ 島嶼小鎮漫遊：GitHub Pages 多人版

這是保留完整單機玩法的 p5.js + three.js 島嶼小鎮遊戲。前端部署到 GitHub Pages 後，會預設連線到老師提供的全班共用多人伺服器；不要求學生自行架設伺服器。若多人伺服器無法連線，遊戲會顯示「多人伺服器連線失敗，已切換單機模式」，並繼續提供單機遊戲。

## 固定多人伺服器

前端 `public/main.js` 明確設定：

```js
const SERVER_URL = 'https://cfchen58.synology.me:3443';
```

Socket.IO 使用 `io(SERVER_URL, ...)` 連線，不使用同源 `io()`。`public/index.html` 也直接載入：

```html
<script src="https://cfchen58.synology.me:3443/socket.io/socket.io.js"></script>
```

因此 GitHub Pages 不會依賴自己的 `/socket.io/socket.io.js`。three.js 由 jsDelivr import map 載入，p5.js 由 cdnjs 載入；`main.js` 使用相對路徑，適用於 GitHub Pages 專案網站（例如 `/帳號/專案名/`）。

## 專案結構

```text
island-town-roaming-multiplayer/
├─ server.js
├─ package.json
└─ public/
   ├─ index.html
   ├─ main.js
   ├─ ui.js
   └─ README.md
```

## GitHub Pages 部署方式（學生）

1. 將本專案完整內容上傳到 GitHub repository，確認 `public/` 內的四個檔案也一併上傳。
2. 在 GitHub repository 開啟 **Settings → Pages**。
3. 在 **Build and deployment** 選擇 **Deploy from a branch**，選擇要發布的 branch 與資料夾。
4. 若 repository 使用 GitHub Pages 專案網站，請依 GitHub Pages 的設定發布包含 `public/index.html` 內容的靜態檔案；若要直接以 repository 根目錄發布，可將 `public/` 內的前端檔案放在發布來源根目錄。
5. 開啟 GitHub Pages 產生的 **HTTPS** 網址即可遊玩。

學生只需要上傳靜態前端並使用老師的共用伺服器，不需要執行 `npm install`、`npm start`，也不要自行架設多人伺服器。

> 注意：GitHub Pages 常見的專案網址是 `https://帳號.github.io/專案名稱/`；GitHub Pages 的網址和 repository 名稱不同時，請以 Pages 設定頁顯示的實際網址為準。

## 老師伺服器的 CORS 設定（老師設定）

GitHub Pages 是不同網域，老師的伺服器端 `server.js` 必須保留 `ALLOW_ORIGIN`，並設定為**實際 GitHub Pages origin**。origin 只包含通訊協定與網域，不包含專案路徑，也不要加最後 `/`。GitHub Pages 專案網站即使網址是 `https://老師帳號.github.io/專案名稱/`，瀏覽器送出的 Origin 仍是 `https://老師帳號.github.io`，例如：

```bash
ALLOW_ORIGIN='https://老師帳號.github.io' npm start
```

若有多個班級或測試網址，可用逗號分隔：

```bash
ALLOW_ORIGIN='https://老師帳號.github.io,http://localhost:5500' npm start
```

`server.js` 會將 `ALLOW_ORIGIN` 拆成允許清單，Express 和 Socket.IO 共用同一份 CORS 規則；設定後只有清單中的來源可以跨網域連線。老師必須依實際發布網址調整，不要只填 `https://github.io`，也不要使用不必要的 `*`。

## HTTPS、WSS 與憑證注意事項

- GitHub Pages 使用 HTTPS，因此多人伺服器必須提供有效的 HTTPS 憑證；Socket.IO 會在安全頁面上使用安全的 WSS/WebSocket 連線，必要時再回退到 HTTPS polling。
- `https://cfchen58.synology.me:3443` 的憑證、反向代理、3443 埠與 WebSocket upgrade 必須由老師的伺服器環境正確設定。
- 自簽憑證、過期憑證、網域不符合憑證，或只提供 HTTP 的伺服器，可能被瀏覽器阻擋；此時前端會清楚顯示連線失敗並切換單機模式。
- 請不要把伺服器密碼、私密金鑰或其他憑證檔案放入 GitHub repository。

## 伺服器執行方式（老師或伺服器管理者）

伺服器只使用 Express 與 Socket.IO，不使用資料庫；玩家、進度和排行榜只存在記憶體。伺服器端執行：

```bash
npm install
PORT=3000 TEACHER_KEY='請在伺服器環境設定' ALLOW_ORIGIN='https://老師帳號.github.io' npm start
```

`PORT` 預設為 `3000`。對外使用 `https://cfchen58.synology.me:3443` 時，請由伺服器或反向代理將 HTTPS/WSS 流量正確轉發到 Node.js 的 PORT。學生不需要執行以上指令。

## 安全與 reset

- `TEACHER_KEY` 只可以設定在老師伺服器的環境變數，絕對不放入 `public/main.js`、`public/ui.js`、`public/index.html`、GitHub Pages 或任何前端檔案。
- reset 只能由老師使用受保護的管理工具或直接建立伺服器端 Socket.IO 連線，送出伺服器端的 `TEACHER_KEY`；一般學生前端沒有 reset 密碼，也不能透過 GitHub Pages 重置遊戲。
- 伺服器會驗證 `join`、`move`、`progress` 和 `reset` 的資料範圍；暱稱最多 12 個 Unicode 字元，座標、面向和四點進度也有範圍限制。

## 遊戲功能與多人規則

- 四個打卡點：橘子公園、彩虹市集、海島學校、海風碼頭。
- 每站保留 4 題，共 16 題；完成一站的 4 題後取得該站印章。
- 多人完成條件是四個打卡點全部完成（`completedPoints === 4`），不是六題，也不是只完成四題。
- `progress` 送出 `completedPoints` 和 `firstCorrectPoints`；排行榜由伺服器時間記錄完成順序、完成時間和用時。
- 伺服器每 0.1 秒廣播所有玩家的位置；排行榜有變化時廣播 `rank`。
- 老師 reset 後會清空本局排行榜與四站進度，並開始新的 `roundId`。
- 四站完成後保留原有太陽移到正上方並爆炸的效果。
- 保留名字輸入、衣服與帽子選擇、玩家頭頂名字、六位散步 NPC、右鍵視角、碰撞、三十秒太陽週期與單機遊戲功能。

## 原有遊戲操作

- `WASD`／方向鍵移動，滑鼠左鍵點地自動前往。
- 滑鼠右鍵拖曳改變視角，滾輪縮放。
- 走入四個打卡點開啟題目，可用滑鼠或鍵盤 `1`～`4` 作答。

## 前端載入檔案

`public/index.html` 保持極簡，只載入：

- three.js import map（jsDelivr）
- 老師伺服器的 Socket.IO client
- p5.js（cdnjs）
- `./main.js`（模組）

前端檔案中沒有 `TEACHER_KEY` 或任何 reset 密碼。
