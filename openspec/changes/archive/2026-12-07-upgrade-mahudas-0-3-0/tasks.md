# Tasks

## 1. 升級相依套件

- [x] 1.1 執行 `npm install mahudas@^0.3.0`，確認 `package.json` 的 `dependencies.mahudas` 為 `^0.3.0`，且 `npm ls mahudas` 顯示 0.3.x
- [x] 1.2 在 `package.json` 加入 `"engines": { "node": ">=20" }`，並以 `node -p "require('./package.json').engines"` 確認內容
- [x] 1.3 將 `package.json` 的 `version` 由 `0.2.1` 改為 `0.3.0`，並確認 `package-lock.json` 根節點的版號同步更新
- [x] 1.4 執行 `npm test`，確認 4 個既有測試（儲存 cache、cache 過期、strategy=drop、strategy=replace）全數通過

## 2. 文件

- [x] 2.1 在 `README.md` 的「安裝」段落註明需要 Node.js 20 以上、搭配 mahudas 0.3.x，並確認 README 內容與 `package.json` 一致

## 3. 整合確認

- [x] 3.1 執行 `npm audit --omit=dev`，確認沒有因升級新增的 high/critical 漏洞（若有，記錄在變更說明中）

## Workflow follow-up

- 審查通過後 archive 此變更，並確認 `openspec/specs/runtime-compatibility/spec.md` 已建立。
