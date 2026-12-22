# CORA Android SDK

CORA Android SDK 提供訪客識別（`cora_id`）、自動與手動事件追蹤、App 內行銷活動、實驗旗標。最低支援 Android 6.0（API 23）。

**適用對象**：要把 CORA SDK 接進自家 Android App 的工程師。

### 最小範例

```kotlin
import com.cora.identity.sdk.CORA
import com.cora.identity.sdk.CORAConfig

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        CORA.configure(
            this,
            CORAConfig(apiEndpoint = "{api_endpoint}", writeKey = "{write_key}")
        )
        CORA.onReady { visitor -> Log.d("CORA", "cora_id=${visitor.coraId}") }
    }
}
```

App 的 package name 必須先在後台「品牌設定 → App」註冊，否則後端回 403。

---

## 目錄

1. [安裝](#1-安裝)
2. [configure 初始化](#2-configure-初始化)
3. [身分 API](#3-身分-api)
4. [畫面追蹤](#4-畫面追蹤)
5. [裝置識別碼](#5-裝置識別碼)
6. [行銷活動](#6-行銷活動)
7. [WebView](#7-webview)
8. [實驗旗標](#8-實驗旗標)
9. [與 mParticle 並行](#9-與-mparticle-並行)
10. [已知限制](#10-已知限制)
11. [版本與更新](#11-版本與更新)

---

## 1. 安裝

| 項目 | 需求 |
|---|---|
| 最低系統 | Android 6.0（`minSdk 23`） |
| 編譯 | App 的 `compileSdk` 35 以上 |
| 本 repo 建置環境 | AGP 8.7.3、Kotlin 1.9.25、Java 11 |

Android 6.0–7.1 上可正常識別與追蹤；唯一差異是行銷活動 Email 表單不提供自動填入提示（Autofill 從 Android 8.0 起才有）。

SDK 以編譯後的 AAR 發佈為 `cora:android-sdk`，Maven 目錄就在本 repo 的 `maven/`，不需要 GitHub 帳號或 token：

```groovy
// 您的 settings.gradle
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        // Resolve the cora group only from this repository, never from another one.
        exclusiveContent {
            forRepository {
                maven { url = uri('https://raw.githubusercontent.com/tvbstw/sdk-cora-android/main/maven') }
            }
            filter { includeGroup('cora') }
        }
    }
}

// 您的 app/build.gradle
dependencies {
    implementation 'cora:android-sdk:1.3.0'
}
```

行銷活動（`com.cora.campaigns`）也包含在同一個 AAR 內。

SDK 另依賴 `kotlinx-coroutines-android`、`kotlinx-serialization-json`，由 Gradle 自動帶入。

### 排除自動備份

SDK 以 Android Keystore 加密儲存 `cora_id` 等狀態，金鑰不會隨 Android 自動備份或換機轉移，還原到其他裝置的加密檔一定無法解密。請把 `CORA.BACKUP_EXCLUDED_FILES` 列出的 SharedPreferences 檔案排除在備份之外。未排除時 SDK 仍可運作：還原後讀不到的資料會自動清除並重新取得 `cora_id`，該裝置會被視為新的訪客。

SDK 其餘未加密的檔案（例如使用者的停止蒐集設定）不在清單內，請讓它們隨備份還原，使用者換機後設定才會延續。

`AndroidManifest.xml` 的 `<application>` 加上 `android:fullBackupContent="@xml/backup_rules"`（Android 11 以前）與 `android:dataExtractionRules="@xml/data_extraction_rules"`（Android 12 以後），兩個檔案都列出下列檔名（每個檔名加上 `.xml`）：

```xml
<!-- res/xml/data_extraction_rules.xml -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="com.cora.sdk.identity.ks.xml" />
        <!-- 其餘 CORA.BACKUP_EXCLUDED_FILES 的檔名同樣列出 -->
    </cloud-backup>
    <device-transfer>
        <exclude domain="sharedpref" path="com.cora.sdk.identity.ks.xml" />
        <!-- 同上 -->
    </device-transfer>
</data-extraction-rules>

<!-- res/xml/backup_rules.xml -->
<full-backup-content>
    <exclude domain="sharedpref" path="com.cora.sdk.identity.ks.xml" />
    <!-- 同上 -->
</full-backup-content>
```

目前的檔名：`com.cora.sdk.identity.ks`、`com.cora.sdk.session.ks`、`com.cora.sdk.track_queue.ks`、`com.cora.sdk.offline_queue.ks`、`com.cora.sdk.flags.ks`。升級 SDK 時請以 `CORA.BACKUP_EXCLUDED_FILES` 為準。

Expo / React Native 等每次建置都重新產生原生專案的 App，請用 config plugin 寫入上述設定。

---

## 2. configure 初始化

在 `Application.onCreate` 呼叫一次。

```kotlin
CORA.configure(
    context = this,
    config = CORAConfig(
        apiEndpoint = "{api_endpoint}",
        writeKey = "{write_key}",
        brand = "{brand}"            // 選填
    )
)
```

### CORAConfig

| 參數 | 必填 | 型別 | 預設值 | 說明 |
|---|---|---|---|---|
| `apiEndpoint` | 必填 | `String` | — | CORA 後端 API base URL；不可為空白 |
| `writeKey` | 必填 | `String` | — | 品牌寫入金鑰；不可為空白 |
| `brand` | 選填 | `String?` | `null` | 品牌代碼；`null` 時由 write key 自動判定 |
| `appId` | 選填 | `String?` | `null`（使用 package name） | App 識別；後台註冊的就是這個值 |
| `webViewAllowlist` | 選填 | `List<String>?` | `null` | 覆寫 WebView 身分延續適用的網域（見 [§7](#7-webview)）；`null` 時使用 CORA 伺服器提供的網域清單（取得失敗時沿用上次快取；沒有清單時不帶入身分，SDK 不內建任何網域）；傳入空清單即不對任何網域帶入身分 |

### App 必須先註冊

App 的 package name（或您覆寫的 `appId`）必須先在後台「**品牌設定 → App**」註冊。**未註冊的 App，後端會回 403**，裝置資料不會進 CORA。

### 關閉自動 page_view

`configure` 第三個參數：

```kotlin
CORA.configure(this, config, DefaultTracking(pageViews = false))
```

### 送出自訂事件（track）

`configure` 之後，任何時候都能呼叫：

```kotlin
CORA.track(
    eventType = "video_play",
    properties = mapOf("video_id" to "vid-001", "duration_sec" to 180),
)

CORA.track("button_click")  // properties 可省略
```

| 參數 | 必填 | 說明 |
|---|---|---|
| `eventType` | 是 | 事件名稱，snake_case，不可為空字串 |
| `properties` | 否 | `Map<String, Any?>`，key 用 snake_case，值須可轉成 JSON（字串、數字、布林、List、巢狀 Map） |

- 沒有回傳值、不會 throw（fire-and-forget）；事件先進本機佇列再批次送出，離線時會保留，連線後補送。
- `cora_id`、`event_id`、`session_id`、`platform`、`brand`、`timestamp` 由 SDK 自動填入，您帶的同名欄位會被忽略。
- `configure` 完成前呼叫會先暫存，完成後補送；`setOptOut(true)`、品牌停用、SDK 版本被封鎖時為 no-op。
- 想立刻送出可呼叫 `CORA.flush()`。
- 事件名稱 SDK 不檢查，由後端軟驗證；請與後台事件字典一致。

### 其他

- `CORA.flush()`：立刻送出尚未送出的事件（離線時累積的佇列）。
- `CORA.reset()`：清空本機狀態，主要給測試使用。
- `CORA.init(...)` 是 `configure(...)` 的別名。

---

## 3. 身分 API

SDK 在裝置上加密儲存每台裝置的 `cora_id`。

### 3.1 取得 cora_id

```kotlin
val unsubscribe = CORA.onReady { visitor ->
    Log.d("CORA", "${visitor.coraId} new=${visitor.isNew}")
}
// 不需要時呼叫 unsubscribe()

val id: String? = CORA.getCoraId()   // 同步；尚未初始化時為 null
```

`onReady` 在取得永久 `cora_id` 後觸發。尚未取得前（例如首次啟動且離線），不會觸發 callback；此時 `getCoraId()` 可能回傳 `cora_temp_` 開頭的暫時 ID，請勿把它當成正式識別存起來。

### 3.2 collect（送出識別資料）

```kotlin
CORA.collect(email = "user@example.com", memberId = "{member_id}") { result ->
    when (result) {
        is CORAOperationResult.Success -> {}   // result.coraId, result.profileSwitched
        CORAOperationResult.Queued -> {}       // 離線或尚未初始化，稍後自動送出
        is CORAOperationResult.Failure -> {}
    }
}
```

可傳 `email`、`phone`、`memberId`、`lineId`。`profileSwitched == true` 表示該身分已屬於另一個 profile，`cora_id` 已切換為該 profile 的 ID。

### 3.3 anonymize（登出）

```kotlin
CORA.anonymize { result -> /* 同 collect 的 CORAOperationResult */ }
CORA.anonymize(forgetDevice = true) { result -> /* 同上 */ }
```

登出後 `cora_id` 會更換。已開著的 WebView 頁面請重新載入，才會套用新身分（見 [§7](#7-webview)）。

為了維持跨工作階段的辨識率，登出後仍可能依裝置層級的特徵，把之後的活動（例如重新開啟 App，或在同一台裝置登入其他帳號）連回登出前的 profile。

需要讓登出後的使用者成為完全獨立的新 profile 時，傳入 `forgetDevice` 為 `true`。適用於多人共用的裝置，或 App 支援在同一台裝置切換帳號的情境：

- 這台裝置之後不會再依裝置特徵連回先前的 profile。
- 原使用者再次登入時，仍會依帳號回到原本的 profile。

### 3.4 使用者屬性

```kotlin
CORA.setUserAttributes(mapOf("plan" to "pro", "old_key" to null))   // null 代表移除
CORA.setUserAttribute("plan", "pro")
CORA.appendUserAttribute("interests", "sports")                     // 附加到陣列型屬性
```

> **注意**：尚未取得永久 `cora_id`、離線、或使用者已 opt-out 時，屬性寫入會被靜默丟棄，請在 `onReady` 之後呼叫。屬性 key 需已在後台屬性字典定義，未知 key 或型別錯誤會被後端拒絕。

### 3.5 optIn（管道同意）

```kotlin
CORA.optIn(channel = "sms", optIn = true) { result ->
    // CORAOptInResult.Success(channel, optIn) / CORAOptInResult.Failure(error)
}
```

| 參數 | 說明 |
|---|---|
| `channel` | `line` / `email` / `sms`。`push` 會直接回 `Failure`（`IDENTITY_INVALID_CHANNEL`）：App Push 只看系統通知權限，沒有推播同意 |
| `optIn` | 預設 `true` |
| `source` | 預設 `sdk`；明確訂閱用 `inline:<brand>:<campaign_id>` 或 `survey:<brand>:<campaign_id>` |
| `consentText` | 當時顯示給訪客的同意文字；`inline:*` / `survey:*` 必填 |

> **Email 的語意**：`channel` 為 `email` 且 `optIn: false` 時，等同「退訂這個品牌的所有 Email」（品牌由 write key／App 註冊對應，對不到品牌則退訂所有品牌）；不再寫入 Email 同意紀錄，`optIn: true` 也不會讓人進入寄送名單，訂閱電子報請走名單訂閱。`line` / `sms` 維持原本的同意語意。

callback 在 Main thread 執行。

### 3.6 setOptOut（全面停止蒐集）

```kotlin
CORA.setOptOut(true)    // 持久化；停止所有網路請求並丟棄佇列
CORA.setOptOut(false)   // 恢復
```

這是本機總開關，與 `optIn`（管道同意，會送到後端）是兩件事。

---

## 4. 畫面追蹤

### 4.1 自動 page_view

預設 SDK 會在每個 Activity 出現時送一筆 `page_view`：

- 畫面名稱由 Activity 類別名推導：去掉字尾 `Activity` / `Fragment` 後轉 snake_case（`ArticleDetailActivity` → `article_detail`）。
- 在 Activity 出現後立即呼叫 `setScreen`，會取代自動那筆，只送您報的畫面。

### 4.2 setScreen（手動 / 覆寫）

```kotlin
CORA.setScreen("ArticleDetail", path = "12345", params = mapOf("from" to "push"), category = "news")
```

| 參數 | 說明 |
|---|---|
| `name` | 畫面名稱，會正規化為 snake_case |
| `path` | 選填子路徑（例如文章 ID） |
| `params` | 選填 query 參數 |
| `category` | 選填內容分類；與 `properties` 內的 `category` 同時存在時以此參數為準 |
| `properties` | 選填自訂屬性（`Map<String, Any?>`），併入該次 `page_view`，值的型別規則同 `track()` |

```kotlin
CORA.setScreen(
    "ArticleDetail",
    properties = mapOf("content_title" to "標題", "content_id" to "12345", "content_tags" to listOf("a", "b")),
)
```

`url`、`path`、`screen`、`page_location`、`page_path`、`page_referrer` 由 SDK 填入，`properties` 內的同名 key 會被丟棄；`page_title` 帶非空字串時取代預設標題（預設為畫面名稱）；空字串 key 會被略過。2 秒內相同偽網址的重複呼叫仍只送第一次。

**Jetpack Compose（單 Activity、多畫面）與 Fragment 切換必須手動呼叫 `setScreen`**：自動 page_view 以 Activity 為單位，不會偵測 Compose 內的畫面切換（例如在各畫面的 `LaunchedEffect(Unit)` 呼叫）。

### 4.3 後台活動的頁面網址條件

後台建立行銷活動時，「頁面網址」條件以 `https://android.app/{screen}[/{path}]` 比對 App 畫面。例：`setScreen("ArticleDetail", path = "12345")` 對應 `https://android.app/article_detail/12345`。

後台條件沿用既有「比對方式 + 值」：

| 想比對 | 比對方式 | 值 |
|---|---|---|
| 單一畫面 | 等於 | `https://android.app/article_detail` |
| 畫面底下所有文章 | 開頭是 | `https://android.app/article_detail/` |
| 所有 Android 畫面 | 開頭是 | `https://android.app/` |

同一個活動要涵蓋 iOS，需另加 `https://ios.app/` 的條件。

---

## 5. 裝置識別碼

取得永久 `cora_id` 後，SDK 會把裝置識別碼綁到訪客，並回報 App 版本、OS 版本與機型。前提是 App 已註冊（[§2](#app-必須先註冊)）。

### 5.1 gaid（Google 廣告 ID）

SDK **不會自己宣告** `AD_ID` 權限，也不強制相依 play-services；是否送出 GAID 由您的 App 決定。要送出 GAID，App 需：

1. 在 `AndroidManifest.xml` 宣告權限：

```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />
```

2. 加入相依：

```groovy
implementation 'com.google.android.gms:play-services-ads-identifier:{version}'
```

行為：

- 沒有加相依時，SDK 不送 GAID（不會 crash）。
- 使用者在系統設定**限制廣告追蹤**時，**不送** GAID。
- 使用者重設廣告 ID 或切換個人化廣告後，呼叫 `CORA.refreshDeviceIdentity()` 讓 SDK 重新回報。

### 5.1.1 Play Integrity 平台證明（選用）

SDK 不強制相依 Play Integrity。要讓這台裝置的請求升到 `attested`（SPEC-027 §5.5），App 需加入相依：

```groovy
implementation 'com.google.android.play:integrity:1.4.0'
```

行為：

- 沒有加相依、沒有 Play 服務、後台沒設定 Cloud 專案號碼（`GET /api/v1/sdk/config` 的 `attestation.play_integrity_cloud_project_number`）或任何一步失敗時，SDK 靜默略過，等級停在 `bound`，不影響其他功能。
- 失敗以指數退避重試（1 分鐘起，上限 24 小時）；裝置憑證 24 小時，到期前 1 小時背景換新。
- 不需要任何程式碼或 Manifest 設定。

### 5.2 跨 App 共用 cora_id

Android 沒有跨 App 共用 `cora_id` 的機制：不同 App 各自持有獨立的 `cora_id`，之後靠登入（`collect`）收斂。

### 5.3 App Push：token、通知權限與點擊

App 已整合 Firebase（含 OneSignal 5.11 以上、Braze、`expo-notifications`）時，**不用寫任何程式**：SDK 在啟動與回到前景時（最多每小時一次）自動向**預設** Firebase 專案取 FCM token；Firebase 開啟 FID 模式時改取 FID（Firebase Installation ID），並請伺服器清除先前自動取得的 FCM token（回報成功前每次都會再送；手動傳入的保留；切回一般 token 時反之）。SDK 不會把 Firebase 帶進 App，沒有 Firebase 的 App 照常運作，只是不會自動取得 token。

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        CORA.handleNotificationIntent(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        CORA.handleNotificationIntent(intent)
    }
}
```

- 每種 token 分開保存、分開回報（`fcm`、`fcm_fid`、`expo`），並標明是自動取得（`auto`）或 App 傳入（`manual`）。
- token 與系統通知權限（`granted` / `denied` / `not_determined`）隨裝置識別碼一起回報；任一變更即再回報一次。App 回到前景時 SDK 會重讀權限。
- Android 13 以上，通知被關閉且此安裝從未看過開啟狀態時回報 `not_determined`（SDK 無法分辨「還沒問」與「拒絕」）；曾開啟後關閉回報 `denied`。
- 系統通知權限就是推播開關：權限為 granted 且有有效 token 的裝置就收得到 CORA 推播，SDK 不另外寫推播同意。App 內有「接收行銷推播」開關時，見下方「App Store / 同意與退訂」。
- `handleNotificationIntent` 只處理帶有 `cora.message_id` 的通知，同一個 intent 只處理一次；會送出 `notification_click`，再呼叫點擊回呼（主執行緒）。沒有註冊回呼時只送事件。

#### 點擊處理

SDK 不開頁（SPEC-011-app-push-gaps G18），點擊目標交給 App 的回呼。回呼要在 `Application.onCreate`（或啟動 Activity 的 `onCreate`、早於 `handleNotificationIntent`）註冊，不要放到登入後或某個畫面；註冊前發生的點擊不會補送給回呼。

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        val appLinkHosts = setOf("www.example.com", "m.example.com")
        CORA.setNotificationClickHandler { _, clickTarget ->
            val uri = Uri.parse(clickTarget)
            when {
                uri.scheme == "https" && uri.host in appLinkHosts ->
                    AppRouter.open(this, uri)   // 自家網域：與處理 App Link intent 同一段路由
                uri.scheme == "myapp" ->
                    AppRouter.open(this, uri)   // 自訂 scheme
                else -> runCatching {           // 其他網域：外部瀏覽器，或改用 Custom Tabs
                    startActivity(Intent(Intent.ACTION_VIEW, uri).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK))
                }
            }
        }
    }
}
```

`AppRouter` 代表 App 自己的頁面路由，網域與 scheme 換成 App 實際使用的值。從 `Application` 開 Activity 要加 `FLAG_ACTIVITY_NEW_TASK`。

- 依 `clickTarget` 的 scheme 與網域分流，不要只看 `clickType`：選「Deep link」的任務也可以填 https 網址。

#### App Push 點擊連結上線檢查

行銷人員在任務選「網址」時，後台會提示「品牌 App 有支援 App Link 時會直接開啟 App 內頁」。這要以下四項都做到才成立：

1. **網站驗證檔**：`https://<網域>/.well-known/assetlinks.json` 直接回 JSON（不經轉址），列出 App 的 package name 與簽章憑證 SHA-256 指紋（用 Play 應用程式簽署時，取 Play Console 上的那一組）。
2. **intent-filter**：`AndroidManifest.xml` 中，接收連結的 Activity 加上 `android:autoVerify="true"`，含 `VIEW`、`DEFAULT`、`BROWSABLE` 與 `https` + 每個推播會用到的網域。安裝後用 `adb shell pm get-app-links <package>` 確認網域狀態是 `verified`。
3. **回呼**：照上方範例分三種情況，並在 App 啟動時註冊。
4. **實機測試**：請行銷人員用後台「送出測試」發到測試裝置，在 App **已關閉**、**在背景**、**在前景**三種狀態各點一次，確認都開到 App 內頁，且後台收到 `notification_click`。前景時 App 要自己顯示通知（見下方「前景顯示」）。

#### 手動傳入 token

自動收集取不到時（例如 App 用手動初始化的第二個 Firebase 專案、或要傳 Expo push token），自己傳給 SDK：

```kotlin
CORA.setPushToken(token)                                   // 等同 provider = CORAPushProvider.FCM
CORA.setPushToken(fid, CORAPushProvider.FCM_FID)
CORA.setPushToken(expoToken, CORAPushProvider.EXPO)
CORA.setPushToken("")                                      // 這台裝置不要收 CORA 推播時清除該種 token
```

- 手動傳入與自動取得的同種 token 以**最後寫入**為準；SDK 自己去重，沒變不會重報。
- 傳 `""` 會清除伺服器上該種 token，且自動收集不會把同一個 token 填回去，直到 token 改變或 App 再傳新值。這個狀態綁在裝置上，`anonymize` / `reset` 後仍保留，所以**登出時不要傳 `""`**，否則下一位使用者也收不到。App 內的「接收行銷推播」開關是這台裝置的設定，關閉時正好用 `""` 清除。
- SDK 不註冊 `FirebaseMessagingService`（一個 App 只有一個收得到事件，不能搶 App 的）；token 換新時最晚在下次啟動或回到前景時補報。想立即回報，可在 App 自己的 `onNewToken` 呼叫 `CORA.setPushToken(token)`。
- App 關閉 FCM 自動初始化（`FirebaseMessaging.isAutoInitEnabled = false`，常見於等使用者同意）時，SDK 不會自動取 FCM token / FID，避免替 App 向 Firebase 註冊；取得同意後由 App 自己呼叫 `CORA.setPushToken`（或重新開啟 auto-init，下次啟動或回到前景時 SDK 就會自動取）。
- Android 6.0 裝置可能取不到 FCM token（FCM 需要 Android 7.0 以上且有 Play 商店），屬預期。

#### 行銷通知類別（NotificationChannel）

若 App 把行銷推播放在獨立的通知類別，建立後把同一個 channel id 交給 SDK（也要登記在 CORA 後台的 App 設定）：

```kotlin
CORA.setMarketingNotificationChannelId("marketing")   // 每次啟動都呼叫，不會持久化
```

SDK 回報通知權限時會一併檢查該類別：使用者把它關掉（`IMPORTANCE_NONE`）回報 `denied`，即使 App 整體通知仍開著。類別尚未建立不視為拒絕；沒設定時只看 App 整體開關。

#### 前景顯示

App 在前景時 FCM **不會**自動顯示通知，而是呼叫 `onMessageReceived`。App 要自己顯示通知，並把 `cora.*` 四個 data key 放進點擊的 `PendingIntent`，否則看不到通知、也沒有點擊歸因：

```kotlin
override fun onMessageReceived(message: RemoteMessage) {
    val intent = Intent(this, MainActivity::class.java)
        .putExtras(CORA.notificationIntentExtras(message.data))
    val pending = PendingIntent.getActivity(
        this, 0, intent, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
    )
    // 用 pending 建立並顯示通知
}
```

`notificationIntentExtras` 只取 `cora.message_id`、`cora.task_id`、`cora.click_type`、`cora.click_target` 四個 key；`MainActivity` 照上面 `handleNotificationIntent` 處理。

#### App Store / 同意與退訂

行銷推播必須在 App 畫面上以同意文字明確取得同意，且 App 內要能退訂（App Store Review Guideline 4.5.4；Android 上架同樣建議照做）。CORA 只看系統通知權限與 token，不會檢查 App 是否顯示過同意文字——這是上線前提，由品牌 App 負責，並提供 App 內「接收行銷推播」開關。使用者關掉時把 App 用到的每一種 token 都清掉；再打開時，對關掉時清掉的每一種 token 用 `setPushToken` 手動傳回目前的值（自動收集不會解除 `""` 的清除）：

```kotlin
// 關閉
CORA.setPushToken("")
CORA.setPushToken("", CORAPushProvider.FCM_FID)
CORA.setPushToken("", CORAPushProvider.EXPO)   // 有用 Expo token 時
// 重新開啟（關閉時清掉的每一種）
CORA.setPushToken(fcmToken)
CORA.setPushToken(fid, CORAPushProvider.FCM_FID)
CORA.setPushToken(expoToken, CORAPushProvider.EXPO)   // 有用 Expo token 時
```

`CORA.optIn("push", …)` 已不再接受。1.3.0 與更早的版本會在權限 granted 時寫入推播同意；後端改為只看通知權限後不再讀取它，所以這版 SDK 要在後端更新之後才發佈。

---

## 6. 行銷活動

行銷活動在同一個 module 的 `com.cora.campaigns` package，需在 `configure` 之後啟動：

```kotlin
import com.cora.campaigns.CORACampaignCenter

CORACampaignCenter.start(this)   // 傳入 Context
```

啟動後，SDK 會依目前畫面查詢符合的活動並顯示；曝光、點擊、關閉與頻率上限皆由 SDK 處理。

### 6.1 支援的樣板

| 樣板 | 說明 |
|---|---|
| `popup-default` | 文字彈窗 |
| `popup-image` | 圖片彈窗 |
| `floating-lightbox` | 浮動單圖 |
| `floating-carousel` | 浮動輪播 |
| `email_capture` | 收集 Email；送出後會先記錄 Email 再登記訂閱，兩步都成功才算成功。活動有串接興趣訂閱主題時，第二步改為加入讀者勾選的主題名單（2 份以上才顯示勾選框、至少勾一個），不會打開品牌 Email 同意 |

嵌入式（inline）樣板尚未提供，見 [§10](#10-已知限制)。

### 6.2 API

```kotlin
// 捲動深度觸發的活動：由 App 回報目前畫面捲動比例 0.0..1.0
CORACampaignCenter.reportScroll(0.45)

// 阻擋 suppress key 相符的活動；"*" 阻擋全部
CORACampaignCenter.suppressCampaigns(listOf("checkout"))

// 活動預覽連結：回傳 true 代表已被取用
val handled = CORACampaignCenter.handlePreviewUrl(url)
CORACampaignCenter.exitPreview()
```

SDK 不會自己監聽捲動，**沒有呼叫 `reportScroll`，以「捲動深度」為顯示時機的活動不會顯示**。

### 6.3 連結開啟方式

| `link_target` | 行為 |
|---|---|
| `_blank`（預設） | 以 Custom Tabs 開啟（瀏覽器不支援時退回一般瀏覽器）；若為 CORA 管理的品牌網域，會自動帶入訪客身分 |
| `_self` | 交給 App：設定 `CORACampaignCenter.onCampaignLink = { url -> ... }`，由您的路由處理 |

### 6.4 Android TV 遙控器與返回鍵

SDK 以系統的 UI 模式（`UiModeManager.currentModeType == UI_MODE_TYPE_TELEVISION`）判斷是否在 Android TV 上；電視上的活動完全用 D-pad 遙控器操作：

| 遙控器 | 行為 |
|---|---|
| 出現時 | 活動立即取得焦點，依序落在 CTA 按鈕 → 整張可點的卡片 → Email 輸入框 → 關閉鈕；焦點不會移出活動回到 App |
| 方向鍵 | 在活動內移動焦點；輪播圖片上按左右鍵切換上一張 / 下一張（到頭循環），按下移到圓點、按上移到關閉鈕 |
| `DPAD_CENTER`、`ENTER`、`NUMPAD_ENTER`、`BUTTON_A` | 等同點擊目前的焦點；點擊事件與手機相同 |
| `BACK`、`BUTTON_B`、`ESCAPE` | 等同按關閉鈕（發 `campaign_dismissed`、套用頻率上限）；系統鍵盤開著時先收鍵盤，不關閉活動 |

- 取得焦點的元件會加上 2dp 外框（顏色取 CTA 底色，沒有 CTA 時為白色）並放大 1.05 倍。
- 焦點停在輪播上時暫停自動輪播，移到關閉鈕後恢復。
- 活動關閉後，焦點回到活動出現前 App 的焦點元件；該元件已不在畫面上時交給系統決定。
- 電視沒有內建瀏覽器：`_self` 連結仍先交給 `onCampaignLink`；沒有設定或其他開啟方式時以 `ACTION_VIEW` 交給系統，沒有 App 能開啟就略過，不顯示錯誤，點擊事件照常送出。
- 電視上沒有捲動頁面，以捲動深度為顯示時機的活動不會出現。

**手機與平板**只有返回鍵有變化：活動顯示中按返回鍵（含預測性返回手勢）會先關閉活動，不會讓 Activity 先退出；再按一次才交給 App。觸控與焦點行為不變。

---

## 7. WebView

App 開啟內嵌 WebView 時，SDK 可讓頁面內的 Web SDK 延續 App 的訪客身分，網址本身不會改變。

```kotlin
webView.loadWithCORA("https://{brand_domain}/article/1")
```

自己呼叫 `loadUrl` 的情境（例如 react-native-webview）改用 `CORA.syncWebViewCookie(url) { /* 在此載入 url */ }`：判斷規則同 `loadWithCORA`，完成後在 main thread 呼叫 callback。

- 只對 https 且屬於 CORA 品牌網域的網址生效；其他網址、尚未取得永久 `cora_id`、或訪客已 opt-out 時，會原樣載入。
- WebView 已有不同的身分時不會覆寫，兩邊各自保留，之後靠登入（`collect`）收斂。
- App 的 `cora_id` 改變（`anonymize`、登入後 `profileSwitched`）後，**已開著的 WebView 頁面請重新載入**。
- **外部瀏覽器 / Custom Tabs** 不共用 App 的身分，需用 `CORA.externalBrowserUrl(url)` 取得帶有身分的網址再開啟；活動的 `_blank` 連結已自動處理。
- 網域清單如需自訂，傳入 `CORAConfig.webViewAllowlist`。

```kotlin
startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(CORA.externalBrowserUrl("https://{brand_domain}/article/1"))))
```

- `CORA.createWebViewClient(wrapped)` 與 `CORA.registerActiveWebView(webView)` 已停用（no-op），請勿使用，改用 `loadWithCORA`。

---

## 8. 實驗旗標

```kotlin
val variant: String? = CORA.getVariant("{experiment_key}")

// suspend：在 coroutine 內呼叫
val variant2: String? = CORA.getVariantAsync("{experiment_key}", timeoutMs = 1_500L)
```

- `getVariant`：同步。實驗設定尚未載入、或該實驗未對此品牌啟用時回傳 `null`。
- `getVariantAsync`：最多等待 `timeoutMs` 毫秒（預設 1500），逾時回傳 control。首次啟動就要分流的畫面請用這個。

---

## 9. 與 mParticle 並行

CORA 與 mParticle 會並行一段時間，App 要**同時保留官方 mParticle SDK 與 CORA SDK**，在呼叫點各送一次（建議自行包一層，一次呼叫同時轉發兩邊）。

CORA **不提供**與 mParticle 同名的相容層：同名的類別或 module 會與官方 SDK 衝突，無法並存。並行結束後，移除 mParticle 那一邊的呼叫與相依即可。

下列對照表說明 mParticle 的每個 API 在 CORA 中對應哪個呼叫，以及兩邊行為的差異。

### 9.1 API 對照

| mParticle | CORA | 備註 |
|---|---|---|
| `MParticle.start(options)` | `CORA.configure(...)` | |
| `logEvent(MPEvent)` | `CORA.track(eventType, properties)` | 事件名稱與自訂屬性自行帶入；計時事件的時長要自行放進 `properties` |
| `logEvent(CommerceEvent)` | `CORA.track(eventType, properties)` | CORA 沒有電商事件型別，自行定義事件名稱（例如 `purchase`）與商品欄位，並先在事件字典登記 |
| `logScreen` | `CORA.setScreen(name)` | |
| `Identity().identify` / `login` / `modify` | `CORA.collect(...)` | 身分對照見下表 |
| `Identity().logout` | `CORA.anonymize` | |
| `user.setUserAttribute` / `setUserAttributeList` | `CORA.setUserAttributes` | key 需先在後台屬性字典定義 |
| `user.setUserTag` | `CORA.setUserAttributes(tag to true)` | CORA 沒有 tag 概念，以布林屬性表示 |
| `user.removeUserAttribute` | `CORA.setUserAttributes(key to null)` | |
| `user.incrementUserAttribute` | 自行計算後 `CORA.setUserAttribute` | CORA 沒有原子遞增 |
| `setOptOut` | `CORA.setOptOut` | |
| `upload()` | `CORA.flush()` | |

**身分類型對照**

| `IdentityType` | CORA `collect` 欄位 |
|---|---|
| `CustomerId` | `memberId` |
| `Email` | `email` |
| `MobileNumber` | `phone` |
| `Other2`（若放的是 LINE UID） | `lineId` |
| 其他類型 | CORA 沒有對應欄位 |

### 9.2 行為差異

- **屬性的設定方式**：mParticle Android 的 `user.setUserAttributes(Map)` 是累加，CORA 的 `setUserAttributes` 也是只更新傳入的 key；要移除請傳 `null`。
- **`setUserAttribute(key, null)` 語意不同**：mParticle 視為 tag；CORA 的 `null` 代表移除該屬性。
- **使用者識別碼不同**：mParticle 用 `mpid`，CORA 用 `cora_id`，兩者互相獨立，沒有對應關係。請勿用其中一個推算另一個。
- **取得永久 `cora_id` 之前設定的屬性會被丟棄**（見 [§3.4](#34-使用者屬性)），請在 `onReady` 之後呼叫。
- **屬性 key 必須已在後台字典定義**，未知 key 或型別錯誤會被後端拒絕。
- **管道同意**：mParticle 的 `ConsentState` 在 CORA 沒有對應，請用 `CORA.optIn`（見 [§3.5](#35-optin管道同意)）。

### 9.3 CORA 沒有對應的 mParticle 功能

| 類別 | 說明 |
|---|---|
| Kit | CORA 沒有 Kit 機制；Firebase、Braze 等第三方整合仍由各自的 SDK 處理 |
| Push / Messaging | 推播通知由 App 自行負責 |
| Session | CORA 自行管理 session，不能設定逾時或自訂 session 屬性 |
| 診斷 | `leaveBreadcrumb`、`logError`、`logException`、`logLtvIncrease`、`logNetworkPerformance` 沒有對應 |
| 其他 | `switchWorkspace`、`aliasUsers`、`getUserAudiences`、位置相關 API、attribution、`Media()`、custom flags；WebView 身分延續請見 [§7](#7-webview) |

---

## 10. 已知限制

- **離開意圖（`exit_intent`）觸發不支援**：以此為顯示時機的活動不會在 App 內顯示。
- **捲動深度（`scroll_depth`）觸發**：需由 App 呼叫 `CORACampaignCenter.reportScroll(...)`，否則不顯示。
- **嵌入式（inline）樣板尚未提供**。
- **自動 page_view 以 Activity 為單位**：Compose 單 Activity 多畫面與 Fragment 切換需手動 `setScreen`。
- **活動的頁面網址條件**：App 畫面使用 `https://android.app/...`，與網站網址不同，後台需另設 App 版條件。
- **`setOptOut` 為 App 專屬 API**。
- **GAID 需 App 宣告 `AD_ID` 且使用者未限制廣告追蹤**，否則 Android 沒有可送出的廣告識別碼。

---

## 11. 版本與更新

- **掌握新版本**：每次發版的內容都記在本 SDK 目錄的 `CHANGELOG.md`。在 GitHub repo 頁面選 Watch → Custom → Releases，即可收到新版通知。
- **釘住版本**：版本以 Git tag 標示（`MAJOR.MINOR.PATCH`）。請釘在特定 tag，不要追 `main`，升版時再自行評估與測試。
- **有新版時的提醒**：App 使用的 SDK 低於最新版時，只會在 debug 建置的 log 提醒，並附上更新說明連結（若有）；release 建置不會有任何提醒或行為改變。
- **低於最低支援版**：若 SDK 低於 CORA 設定的最低支援版，SDK 會自動停止所有蒐集與網路請求，直到您升級 SDK 後才恢復；停止前已存入本機佇列的事件會保留，升級後恢復補送。請在收到新版通知後及早安排升版。
- **程式端的處理**：停止期間呼叫會以 `CORAError.SdkVersionUnsupported` 失敗（新增的錯誤類型，若您對 `CORAError` 做窮盡式 `when`，請補上這個分支）；不需要自行重試，升級 SDK 後即恢復。
