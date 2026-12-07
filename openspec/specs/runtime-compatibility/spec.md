# runtime-compatibility Specification

## Purpose

定義 @mahudas/localcache 對 Node.js 執行環境與宿主框架 mahudas 版本的相容性要求，讓使用者在安裝前就能確認環境是否支援。

## Requirements

### Requirement: 最低 Node.js 版本
套件 SHALL 在 package metadata 中宣告支援的 Node.js 版本為 20 以上，並在 README 中載明此要求。

#### Scenario: 宣告 engines
- **WHEN** 讀取套件的 `package.json`
- **THEN** `engines.node` 的值為 `>=20`

#### Scenario: README 載明最低版本
- **WHEN** 使用者閱讀 README 的安裝說明
- **THEN** 可以看到需要 Node.js 20 以上

### Requirement: 相容的 mahudas 版本
套件 SHALL 依賴 mahudas 0.3.x，並在該版本下維持既有的 CachePool 行為（建立、取得、刪除 pool，TTL 過期，`drop` 與 `replace` 策略）。

#### Scenario: 宣告 mahudas 相依版本
- **WHEN** 讀取套件的 `package.json`
- **THEN** `dependencies.mahudas` 的範圍為 `^0.3.0`

#### Scenario: 在 mahudas 0.3.x 下維持既有行為
- **WHEN** 安裝 mahudas 0.3.x 並執行專案測試
- **THEN** 既有的 CachePool 測試（儲存、TTL 過期、`drop` 策略、`replace` 策略）全數通過
