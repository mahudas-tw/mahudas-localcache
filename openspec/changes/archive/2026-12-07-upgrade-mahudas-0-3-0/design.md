# Design

## Context

本外掛透過 `app/extend/application.js` 掛上 `app.localCache`，執行時只用到宿主提供的 `this.app.utils.to` 與 `this.app.utils.is`，不註冊 router、middleware，也不碰 `ctx`。測試（`test/test.js`）會直接 `new Mahudas({ root })` 啟動一個 server，所以 mahudas 的啟動流程（config 載入、logger、router 掛載）也會被測試覆蓋到。

mahudas 0.3.0 與 0.2.1 的差異（已比對 npm 上兩版的套件內容）：
- koa 2 → 3、koa-router → @koa/router 15、koa-helmet 7 → 9、extend2 1 → 4、cron 3 → 4、winston-daily-rotate-file 4 → 5
- `app.utils.is` 只改了 extend2 的匯入寫法，對外行為不變；`app.utils.to` 沒有變動
- 新增 `engines.node: ">=20"`

## Goals / Non-Goals

**Goals:**
- 讓本外掛可以在 mahudas 0.3.x 下安裝與執行，並維持既有行為。
- 讓版號與 metadata 清楚反映新的執行環境要求。

**Non-Goals:**
- 不修改 `app/` 底下的任何原始碼，也不調整 CachePool 的 API。
- 不升級 devDependencies（eslint、mocha 等），留待另外的變更處理。
- 不提供 mahudas 0.2.x 的向下相容。

## Decisions

- **相依範圍用 `^0.3.0`，不用 `>=0.2.0 <0.4.0`**：0.3.0 是安全性修補，同時接受 0.2.x 會讓使用者仍可能裝到有漏洞的版本；而且 0.3.0 已要求 Node.js 20，同時支援兩個 minor 的意義不大。
- **外掛版號升為 0.3.0，不用 0.2.2**：最低 Node.js 版本提高屬於 breaking change，在 0.x 依慣例要升 minor。版號跟 mahudas 對齊，也方便使用者判斷搭配關係。
- **`engines.node` 設為 `>=20`**：和 mahudas 0.3.0 一致；設得更寬沒有意義，因為宿主框架本身就裝不起來。
- **以既有 mocha 測試作為驗收依據**：測試會啟動完整的 mahudas app 並涵蓋 CachePool 的主要行為，足以證明升級沒有破壞相容性，不需要新增測試。

## Risks / Trade-offs

- [使用者仍在 Node.js 18 以下] → 升版號為 0.3.0 並在 README 載明，0.2.x 的使用者鎖在 `^0.2.x` 時不會被自動升級。
- [宿主應用程式仍使用 mahudas 0.2.x，與外掛的 0.3.x 並存] → 外掛在 runtime 是使用宿主的 `app` 實例，只依賴 `app.utils`，兩版行為相同；README 仍建議宿主同步升級到 0.3.x。
- [package-lock 帶入大量間接相依的 major 升級] → 以 `npm test` 驗證啟動與行為；必要時執行 `npm audit` 確認沒有新增漏洞。
