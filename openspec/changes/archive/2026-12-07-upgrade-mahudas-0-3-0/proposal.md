# Proposal

## Why

mahudas 0.3.0 修補了相依套件的安全性漏洞，並把 koa、router、helmet 等核心套件升到新的 major 版本。目前專案宣告 `"mahudas": "^0.2.0"`，因為 0.x 的 caret 範圍不會跨 minor 版本，使用者端無法自動拿到 0.3.0，所以要由本外掛主動升級，讓 localcache 能和新版 mahudas 一起使用。

## What Changes

- 將 `dependencies.mahudas` 由 `^0.2.0` 改為 `^0.3.0`，並重新產生 `package-lock.json`。
- **BREAKING**：在 `package.json` 加入 `"engines": { "node": ">=20" }`，和 mahudas 0.3.0 的最低 Node.js 版本一致。Node.js 20 以下的環境不再支援。
- 將 `@mahudas/localcache` 的版本由 `0.2.1` 升為 `0.3.0`，讓版號反映相依的 mahudas 版本與最低 Node.js 版本的變更。
- 在 README 註明最低 Node.js 版本與相容的 mahudas 版本。
- 程式碼不需修改：本外掛只用到 `app.utils.to` 與 `app.utils.is`，這兩個 API 在 0.3.0 沒有變更；koa 3、@koa/router 15、helmet 8 的 breaking change 都不在本外掛的使用範圍內。已在暫存環境以 mahudas 0.3.0 跑過既有的 4 個 mocha 測試，全數通過。

## Capabilities

### New Capabilities
- `runtime-compatibility`: 本外掛對執行環境（Node.js 版本）與宿主框架（mahudas 版本）的相容性要求。

### Modified Capabilities
（無。CachePool 的行為與對外 API 都沒有變更。）

## Impact

- 檔案：`package.json`、`package-lock.json`、`README.md`。
- 相依套件：mahudas 0.2.x → 0.3.x（間接帶入 koa 3、@koa/router 15、helmet 8、extend2 4、cron 4 等）。
- 使用者：必須使用 Node.js 20 以上，且宿主應用程式要同步使用 mahudas 0.3.x。
- `app/` 底下的原始碼與 CachePool 的 API 不受影響。
