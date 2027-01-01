# 末日兩人份

兩人連線的文字生存遊戲。

## 檔案

- `index.html`：規則、畫面、文字。改版時主要改這個。
- `pics0.js`、`pics.js`：圖片（base64）。**不要把圖片放回 index.html**，不然每次改版手機都要重抓 3 MB。
- 改了 `pics0.js`、`pics.js` 或 `fig.js`，要同時換掉 `index.html` 裡它後面的 `?代號`（pics 用檔案內容 md5 前 8 碼，載入和重試兩處都要換），手機才會抓新的。
