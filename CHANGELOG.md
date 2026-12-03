# Changelog

All notable changes to CORA Android SDK are recorded here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-11-29

### Added
- App Push：新增 `CORA.setMarketingNotificationChannelId`，該通知類別被關閉（`IMPORTANCE_NONE`）時權限回報 `denied`
- App Push：新增 `CORA.notificationIntentExtras`，把 `RemoteMessage.data` 轉成點擊 intent extras
- App Push：App 有 Firebase 時，SDK 在啟動與回到前景（最多每小時一次）自動取預設 Firebase 專案的 FCM token；Firebase 開啟 FID 模式時改取 FID，並請伺服器清除先前自動取得的 FCM token（回報成功前每次都會再送；手動設定的保留；切回時反之）。App 不需要改任何程式；App 關閉 FCM auto-init（`isAutoInitEnabled = false`）時不自動取，由 App 取得同意後自行 `setPushToken`
- App Push：新增 `CORAPushProvider`（`FCM` / `FCM_FID` / `EXPO`）與 `CORA.setPushToken(token, provider)`；install 回報新增 `push_tokens`，每種 token 分開回報並標明自動或手動，同時保留舊欄位 `push_token`

### Changed
- `firebase-messaging` 以 `compileOnly` 參考，SDK 不會把 Firebase 帶進 App；沒有 Firebase 的 App 照常運作
- 手動 `setPushToken("")` 清除後，自動收集不會把同一個 token 填回去，直到 token 改變或 App 再手動設定

## [1.1.0] - 2026-11-25

### Added
- App Push：`CORA.setPushToken` 上報 FCM token 與通知權限（權限 granted 時自動 `optIn("push")`）；`CORA.handleNotificationIntent` / `CORA.setNotificationClickHandler` 送出 `notification_click` 並把點擊目標交給 App
- 行銷活動：Email 收集支援興趣訂閱主題，串接 2 份以上名單時顯示主題勾選框（至少勾一個），送出後加入勾選的名單、不打開品牌 Email 同意；預覽不寫入名單

### Changed
- 最低支援版本從 Android 7.0（API 24）降到 Android 6.0（API 23）
- **行為變更**：WebView `cora_id` cookie 與外部瀏覽器 `_cora_link` 不再退回內建網域 `[".tvbs.com.tw"]`。未設定 `webViewAllowlist` 時只用 `GET /api/v1/sdk/config` 的 `cookie_domains`（請求失敗時沿用上次的快取）；沒有快取、或伺服器回空清單時，不寫 cookie、不加 `_cora_link`，避免把 `cora_id` 寫進其他集團的網站（SPEC-001 v0.7.6 §4.2）。內部常數 `CORAConfig.DEFAULT_WEBVIEW_ALLOWLIST` 一併移除
- `CampaignViewActions.onEmailSubmit` 多帶 `listIds`（所選名單 id）參數；此型別只由 SDK 內部建立，一般 App 不受影響

## [1.0.1] - 2026-11-14

### Fixed
- 站內活動：首次安裝（或 anonymize 後）取得永久 `cora_id` 之前回報的畫面，取得後會用原本的畫面參數補查活動；先前要換到別的畫面才會出現

## [1.0.0] - 2026-11-12

### Added
- `CORA.BACKUP_EXCLUDED_FILES`：列出 SDK 以 Keystore 加密的 SharedPreferences 檔名，供 App 排除在自動備份與換機轉移之外
- 以 Gradle 依賴安裝，`CORAConfig` 一次完成初始化
- 身分 API：取得 `cora_id`、送出識別資料（collect）、登出（anonymize）、設定使用者屬性
- 管道同意（optIn）與全面停止蒐集（setOptOut）
- 自動 `page_view` 畫面追蹤，也可用 `setScreen` 手動指定或覆寫
- 裝置識別碼：支援 GAID（Google 廣告 ID）
- 行銷活動：支援多種樣板，連結開啟方式可在後台設定
- 行銷活動：連結開啟方式新增「以外部瀏覽器開啟」，點擊後離開 App、以手機預設瀏覽器開啟（不經 `onCampaignLink`，網址同樣帶 `_cora_link` 以延續 `cora_id`）
- WebView 內網頁與 App 共用同一個 `cora_id`
- 實驗旗標（A/B 分流）
- SDK 版本控管：低於後台設定的最新版時在 debug log 提醒升級；低於最低支援版（或伺服器回 HTTP 426 `SDK_VERSION_UNSUPPORTED`）時自動停止所有網路請求，回呼收到 `CORAError.SdkVersionUnsupported`，已在佇列的事件保留到升版或最低版調降後再送

### Changed
- 最低支援版本從 Android 8.0（API 26）降到 Android 7.0（API 24）
- 改用 Android Keystore 加密本機資料，不再依賴已停止維護的 `androidx.security:security-crypto`；從舊版升級後，SDK 會重新取得 `cora_id`

### Fixed
- 部分機型 Keystore 異常，或自動備份還原後資料無法解密時，App 不再閃退；SDK 會清除無法讀取的資料並重新取得 `cora_id`
- SDK 的 debug log 提醒（含有新版時的升級提醒）改以 App 是否為 debug 建置判斷，以 Maven 套件引用時也會正常顯示；release 建置仍不輸出
