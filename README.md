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

### 伺服器與 JBOD 實物標註圖

- `BMC/ipmi-server-and-jbod-annotated.png`：AI 輔助標註的教學對照圖；使用者於 2026-12-19 明確要求加入 Wiki 並發布至此 Repository。
- 左圖：Supermicro 6027R-N3RF4+，主機板為 X9DRW-3LN4F+。來源為 [Tom’s Hardware／Patrick Kennedy](https://www.tomshardware.com/reviews/supermicro-6027r-n3rf4-tyan-gn70-k7053-intel-r2208gz4gc,3150-3.html)，[照片原檔](https://cdn.mos.cms.futurecdn.net/AaYirzDmZLLnaMzFm3rpCh.jpg)。
- 右圖：另一台 JBOD 機箱中的 CSE-PTJBOD-CB3。來源為 [TrueNAS Community／Psynapsx 的安裝討論](https://www.truenas.com/community/threads/supermicro-847e26-rjbod1-cse-ptjbod-cb3-jbod-power-board-ipmi-compatibility.88781/)，[照片原檔](https://www.truenas.com/community/attachments/3-jpeg.43906/)。
- BMC 位置核對：[X9DRW-3LN4F+ 主機板手冊第 11 頁（Motherboard Layout）](https://www.thomas-krenn.com/redx/tools/mb_download.php/mid.y563c6ed095478073/Manual_X9DRW_v1.0a_20120506.pdf#page=11)。
- 兩張照片為不同設備。左圖未見可確認的獨立 Chassis 管理板，右圖僅作獨立管理板實例；不代表左側伺服器安裝 CB3，也不證明兩者經 IPMB 連接。標註不取代原始照片或正式硬體手冊。
