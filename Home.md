# 此為 2.7 版說明文件

本SDK的主要功能為：

啟動一個背景執行服務取得使用者提供的 APP Key 所屬的所有 Beacon 資料列表，並自動掃描周遭是否有包含在此列表中的 Beacon，最後透過 `BroadcastReceiver` 取得這些 Beacon 資料，之後更可使用這些資料查詢特定 Beacon 之推播資料。

將本 SDK 嵌入您的應用程式之前請先取得`管理後台`網址，後續 SDK 在交換資料時都是與此伺服器溝通，目前分為測試與正式伺服器

登入後台之後選擇資訊推播選單，依照步驟新增完應用程式之後即可取得 SDK 需要使用到的 `App Key` 應用程式金鑰

---

1. SDK 檔案加入
  1. Android Studio 加入 AAR 檔過程
  2. Eclipse 加入相關檔案過程
2. 專案設定
  1. Android Studio
  2. Eclipse
3. 程式說明
4. 設定說明
5. 功能與物件說明
