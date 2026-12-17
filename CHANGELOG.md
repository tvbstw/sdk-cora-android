# Changelog

All notable changes to CORA Android SDK are recorded here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-17

### Added
- `anonymize(forgetDevice = true)`：登出後產生完全獨立的新 profile，不會再依裝置特徵連回登出前的 profile；預設 `false`，行為與先前一致

## [1.4.1] - 2026-12-14

### Removed
- install 回報不再送舊欄位 `push_token`，只送 `push_tokens`（後端自 SPEC-003 v0.19.20 起以 `push_tokens` 為準，同帶時忽略 `push_token`）；升級後第一次啟動會重報一次 install（fingerprint 改變）

### Fixed
- 裝置同時連著 Wi-Fi 與行動網路時，其中一條斷開不再讓 SDK 誤判為離線；只有最後一條網路斷開才視為離線。先前會卡在離線直到 App 重啟，期間事件、推播點擊、會員資料與推播 token 都停在佇列

## [1.4.0] - 2026-12-12

### Added
- `CORA.setScreen` 新增 `properties` 參數，可把自訂屬性（例如 `content_title`、`content_id`）帶進該次 `page_view`。SDK 自有欄位（`url`、`path`、`screen`、`page_location`、`page_path`、`page_referrer`）不會被覆寫，`page_title` 帶非空字串時取代預設標題，`category` 參數優先於 `properties` 內的 `category`。保留舊的四參數簽章，Java 與已編譯的呼叫端不受影響

### Removed
- 不再於通知權限 granted 時自動寫入推播同意；`optIn` 不再接受 `push`（回 `Failure`，`IDENTITY_INVALID_CHANNEL`）。App Push 只看系統通知權限與 token，App 內的「接收行銷推播」開關被使用者關掉時，改為對每一種 token 呼叫 `setPushToken("")`，再打開時傳回 token（SPEC-011-app-push-gaps §4.4）

## [1.3.0] - 2026-12-03

### Added
- 裝置類型新增電視：Android TV（電視模式）上 `CampaignDevice` 回 `TV`、事件帶 `device_form: "tv"`（App 事件 context 1-1-0）。`CampaignDevice` 新增值，App 端若對它做完整列舉的 `when` 需補上 `TV`
- 裝置綁定（SPEC-027 B2）：保存後端 `GET /api/v1/identity` 核發的 install secret（與 `cora_id` 同一個加密儲存），之後每個帶 `X-Cora-Client-Id` 的請求加上 `X-Cora-Install-Secret`。本機有 `cora_id` 但還沒有 secret 時（從 1.2.0 或更早版本升級），`GET /api/v1/identity` 另帶 `X-Cora-Device-Key` 認領原本的 `cora_id`。App 不需要任何設定，也沒有讀取 secret 的公開 API
- collect / opt-in / anonymize 收到 403 `IDENTITY_DEVICE_NOT_BOUND` 時，自動呼叫一次 `GET /api/v1/identity` 取得或更新 secret 後重送一次；後端改發新 `cora_id` 時一併採用

- 行銷活動支援 Android TV 遙控器（SPEC-010 §4.4.6）：電視上活動出現即取得焦點且焦點不會移出活動，初始焦點依序為 CTA → 整張可點卡片 → Email 輸入框 → 關閉鈕；`DPAD_CENTER` / `ENTER` / `NUMPAD_ENTER` / `BUTTON_A` 等同點擊，`BACK` / `BUTTON_B` / `ESCAPE` 等同關閉鈕（系統鍵盤開著時先收鍵盤）；輪播左右鍵切換、圓點可取得焦點、焦點在輪播時暫停自動輪播；焦點元件加 2dp 外框並放大 1.05 倍；關閉後焦點還給出現前的元件

- 平台證明（SPEC-027 B4）：App 有加入 `com.google.android.play:integrity` 時，SDK 以 Play Integrity Standard API 向後端換取 24 小時的裝置憑證（`X-Cora-Device-Token`，只送往設定的 API origin，加密存放，到期前背景換新，`reset()` 清除）。沒有套件、沒有 Cloud 專案號碼（`GET /api/v1/sdk/config` 的 `attestation.play_integrity_cloud_project_number`）或失敗時靜默略過

### Changed
- 改以編譯後的 AAR 發佈在公開 repo 的 `maven/` 目錄，Gradle 改用 `https://raw.githubusercontent.com/tvbstw/sdk-cora-android/main/maven`，不再需要 GitHub Packages 的 token；座標 `cora:android-sdk` 不變
- `GET /api/v1/identity` 一次只送一個，後一個等前一個的回應寫入本機後才送出（輪替期間並行會讓先存到的 secret 被撤銷）
- `reset()` 會連同 install secret 一起清除

### Fixed
- 手機上活動顯示中按返回鍵（含預測性返回）改為先關閉活動，不再讓 Activity 直接退出
- anonymize 收到非 2xx 回應時改回傳 `CORAError.ApiError`（含伺服器錯誤碼），不再丟出讀取回應的 IOException

## [1.2.0] - 2026-11-29

### Added
- App Push：新增 `CORA.setMarketingNotificationChannelId`，該通知類別被關閉（`IMPORTANCE_NONE`）時權限回報 `denied`
- App Push：新增 `CORA.notificationIntentExtras`，把 `RemoteMessage.data` 轉成點擊 intent extras
- App Push：App 有 Firebase 時，SDK 在啟動與回到前景（最多每小時一次）自動取預設 Firebase 專案的 FCM token；Firebase 開啟 FID 模式時改取 FID，並請伺服器清除先前自動取得的 FCM token（回報成功前每次都會再送；手動設定的保留；切回時反之）。App 不需要改任何程式；App 關閉 FCM auto-init（`isAutoInitEnabled = false`）時不自動取，由 App 取得同意後自行 `setPushToken`
- App Push：新增 `CORAPushProvider`（`FCM` / `FCM_FID` / `EXPO`）與 `CORA.setPushToken(token, provider)`；install 回報新增 `push_tokens`，每種 token 分開回報並標明自動或手動，同時保留舊欄位 `push_token`

### Changed
- `firebase-messaging` 以 `compileOnly` 參考，SDK 不會把 Firebase 帶進 App；沒有 Firebase 的 App 照常運作
- 手動 `setPushToken("")` 清除後，自動收集不會把清除當下已知的 token（已存的與最後一次自動取得的）填回去；清除前從沒取得過 token 時，清除後自動取得的第一個也不寫入。直到出現與這些都不同的 token，或 App 再手動設定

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
