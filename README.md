# GKD Custom Rules

本專案保存兩類 GKD 規則檔案：

1. **完整訂閱檔（唯一一份）**：[gkd.json5](./gkd.json5)
   - 包含所有自訂規則的完整 GKD 訂閱格式（含 `id`、`name`、`version`、`apps`）。
   - 每次新增或修改規則時，同步更新此檔並遞增 `version`。
   - 託管到 GitHub / Gist 後，可將其 Raw 直鏈加入 GKD 的「訂閱」頁面（`+`）作為遠端訂閱使用。

2. **單條規則檔（方便手動複製）**：`rules/` 目錄
   - 每條規則一個檔案，採用「單一應用規則（App Rule）」格式，**可直接整份複製貼進 GKD**：
     `訂閱` → `本地訂閱` → `應用規則` → `+`
   - 若 `本地訂閱` 中已有相同 App，只需要複製該檔案內 `groups` 陣列中的 `{ ... }` 物件，貼到該 App 的「添加規則組」。

## 目前收錄規則

- [rules/wechat-http-shortcuts.json5](./rules/wechat-http-shortcuts.json5)：微信分享文章到「HTTP 捷徑」時，自動點擊「允許」。
