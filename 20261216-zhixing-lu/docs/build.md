# 打包 / Build notes

遊戲源碼用 Vite 打包，`base` 是 `./`。產物裡的腳本、樣式、字型與 `art/` 都是相對路徑，沒有指向網站根目錄的 `/`，也沒有向其他伺服器取資料。

The game is built with Vite and `base: './'`. Scripts, styles, fonts, and `art/` in the output are relative. Nothing points at the site root with `/`, and nothing is fetched from another server.

```bash
npm run build
```

把 `dist/` 的內容放進這個資料夾，再加上 `README.md`、`shots/`、`docs/`、`trailer.mp4` 與 `poster.jpg`。整個資料夾放在任何子路徑都能開，例如：

Copy the contents of `dist/` into this folder, then add `README.md`, `shots/`, `docs/`, `trailer.mp4`, and `poster.jpg`. The folder opens from any sub-path, for example:

```bash
mkdir -p /x/y
# place this folder's files in /x/y
python3 -m http.server 8765 --bind 127.0.0.1 --directory /x
# open http://127.0.0.1:8765/y/
```

`file://` 打不開 ES module。要用 HTTP。存檔在瀏覽器的 localStorage，鍵名 `zhixinglu.v2.slot.*`。

`file://` cannot load the ES module. Serve it over HTTP. Saves live in the browser’s localStorage under `zhixinglu.v2.slot.*`.

## 驗證 / Check

在巢狀路徑 `/x/y/` 用無頭 Chrome 走完：標題（新開）→ 豐城（第一座城）→ 贛江夜航上的一場戰鬥，用空白鍵攻擊直到勝利。這一輪的請求沒有 404，主控台沒有 error。

From the nested path `/x/y/`, headless Chrome played: the title (New Game) → Fengcheng, the first town → one battle on the night river, attacking with Space until the win. That run had no 404s and no console errors.
