# LLM-Wiki-Assets

LLM Wiki 專用的公開圖片 Repository。僅存放經擁有者確認可公開的圖片，不存放 Private Wiki 筆記或原始文件。

## 分類

沿用 Wiki 的分類：`C/`、`Cpp/`、`Linux/`、`BMC/`、`Networking/`、`Algorithm/`。空分類以 `.gitkeep` 保留。

## 使用方式

Wiki 圖片使用以下 Raw HTTPS URL，含空白的路徑需以 `%20` 編碼：

```text
https://raw.githubusercontent.com/Willie-Ho/LLM-Wiki-Assets/main/BMC/IPMI%20Block%20Diagram.jpg
```

新增圖片前先確認公開許可及敏感資訊，再以 SHA-256 檢查是否已有相同內容。同路徑若存在不同內容，使用雜湊後綴建立新檔，禁止覆蓋既有圖片。不得擅自刪除或重新命名已被引用的檔案。

上傳後以未登入的請求驗證 Raw URL、圖片格式與內容雜湊，再將 URL 用於 Wiki。不得將 Token 或其他憑證放入 URL。

## 圖片來源

- `BMC/IPMI Block Diagram.jpg`：IPMI 架構方塊圖。
- `BMC/IPMI and the Management Software Stack.jpg`：IPMI 與管理軟體分層圖。

兩張圖由 Repository 擁有者提供，對應 IPMI v2.0 Section 1.7；擁有者已於 2026-12-19 確認可公開。檔案內容雜湊記錄於 `manifest.json`。

原規格入口：[Intel IPMI v2.0 Revision 1.1](https://www.intel.com/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf)。此處未授予原圖新的授權條款，權利仍屬原權利人。
