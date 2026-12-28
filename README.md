# GKD Custom Rules

本專案保存兩類 GKD 規則檔案：

1. **完整訂閱檔（唯一一份）**：[gkd.json5](./gkd.json5)
   - 包含所有自訂規則的完整 GKD 訂閱格式（含 `id`、`name`、`version`、`updateUrl`、`checkUpdateUrl`、`apps`）。
   - 每次新增或修改規則時，同步更新此檔並遞增 `version`，推送後在 GKD 下拉即可更新。
   - **GKD 訂閱網址（jsDelivr，推薦／大陸可用）**：`https://fastly.jsdelivr.net/gh/huang5307/GKD_CustomRules@main/gkd.json5`
   - **清除 jsDelivr 快取網址**：`https://purge.jsdelivr.net/gh/huang5307/GKD_CustomRules@main/gkd.json5`
   - **備用網址（GitHub Raw）**：`https://raw.githubusercontent.com/huang5307/GKD_CustomRules/main/gkd.json5`

2. **單條規則檔（方便手動複製）**：`rules/` 目錄
   - 每條規則一個檔案，採用「單一應用規則（App Rule）」格式，**可直接整份複製貼進 GKD**：
     `訂閱` → `本地訂閱` → `應用規則` → `+`
   - 若 `本地訂閱` 中已有相同 App，只需要複製該檔案內 `groups` 陣列中的 `{ ... }` 物件，貼到該 App 的「添加規則組」。

## 目前收錄規則

- [rules/wechat-http-shortcuts.json5](./rules/wechat-http-shortcuts.json5)：微信分享文章到「HTTP 捷徑」時，自動點擊「允許」。
