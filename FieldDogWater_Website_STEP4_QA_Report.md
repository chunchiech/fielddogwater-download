# FieldDogWater_Website_STEP4_QA_Report.md

> 本報告為 **STEP 4 Visual QA & Release Readiness** 正式發布前驗收報告。所有驗收均於本機環境完成，未修改 `FieldDogWater` iOS/Android、`EnglishCoach`、`FieldDogWater-Support` 或 `privacy.html`，未執行 `git commit` / `push`，未建立 GitHub 遠端 Repo，也未部署 GitHub Pages。

---

## 1. 各解析度視覺驗收結果（WebKit 實機引擎量測）

| 解析度 | 裝置類型 | 水平捲動 (`scrollW > clientW`) | Header 高度 | 大黃圖片比例 (`ratioDiff`) | 商店按鈕尺寸 | 結果 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1920 × 1080** | 桌面版 | `false` (`1903 / 1903`) | `67px` | `0` (`245×245`) | `166×63`, `179×63` | **PASS** |
| **1366 × 768** | 筆電版 | `false` (`1349 / 1349`) | `67px` | `0` (`245×245`) | `166×63`, `179×63` | **PASS** |
| **768 × 1024** | 平板版 | `false` (`751 / 751`) | `67px` | `0` (`245×245`) | `166×63`, `179×63` | **PASS** |
| **390 × 844** | 手機版 | `false` (`373 / 373`) | `67px` | `0` (`225×225`) | `320×63`, `320×63` | **PASS** |
| **375 × 667** | 小螢幕手機 | `false` (`358 / 358`) | `67px` | `0` (`225×225`) | `318×63`, `318×63` | **PASS** |

- **版面與觸控檢查**：所有解析度皆無水平捲動、無文字溢出、無圖片變形；Hero 與 CTA 按鈕高度皆為 `63px`（高於 44px 無障礙觸控標準）。
- **手機 RWD 結果**：`390×844` 與 `375×667` 在繁體中文與切換英文（`en`）後皆維持單欄堆疊、`scrollW === clientW`（`358 / 358`），無破版或溢出。

---

## 2. 功能與 Console 驗收結果

| 驗收項目 | 結果 | 實測證據 |
| :--- | :--- | :--- |
| **中英文切換 (`zh-Hant` / `en`)** | **PASS** | 點擊 `#lang-toggle` 後 `document.documentElement.lang` 由 `zh-Hant` 切換為 `en`，Hero 標題與全頁 `49` 個 `data-i18n` 項目同步更新。 |
| **`localStorage` 語言記憶** | **PASS** | 切換後 `localStorage.getItem("fielddogwater_lang")` 正確寫入 `"en"`。 |
| **URL 參數 `?lang=en` / `?lang=zh-Hant`** | **PASS** | 載入 `?lang=en` 直接渲染英文標題；載入 `?lang=zh-Hant` 直接渲染繁中標題。 |
| **FAQ 展開與閱讀** | **PASS** | 第 1 題預設展開，第 2 題點擊 `<summary>` 後 `details.open` 由 `false` 變為 `true`。 |
| **圖片路徑與載入** | **PASS** | `app-icon.png`、`mascot-dahuang.png`、`screen-home.png`、`screen-dogs.png`、`screen-stats.png` 皆回傳 HTTP `200` 且比例無失真。 |
| **Console JS 錯誤** | **PASS** | WebKit 全程監聽 `error`、`unhandledrejection`、`console.error`：**0 筆錯誤**。 |

---

## 3. 下載及外部連結驗收結果

| 連結用途 | 目標網址 | HTTP 狀態 | 結果 |
| :--- | :--- | :--- | :--- |
| **iOS App Store** | `https://apps.apple.com/tw/app/fielddogwater-water-tracker/id6804364875` | `200` | **PASS** |
| **Android Google Play** | `https://play.google.com/store/apps/details?id=com.andy.fielddogwater` | `200` | **PASS** |
| **隱私權政策** | `https://chunchiech.github.io/FieldDogWater-Support/privacy.html` | `200` | **PASS** |
| **技術支援中心** | `https://chunchiech.github.io/FieldDogWater-Support/` | `200` | **PASS** |
| **支援與回饋 Email** | `mailto:chunchiech@gmail.com` | N/A（`mailto:` 協議格式正確） | **PASS** |

---

## 4. 產品內容準確性檢查

- **已嚴格對齊 STEP 2 原始碼核實結果**：
  - 57 隻狗狗收藏（56 隻台灣原生田園犬 + 1 隻 3D 柯基小福）。
  - 21 個四季田園場景。
  - 120 款飲品資料庫（免費 6 款 + PRO 114 款 + 自訂飲品）。
  - 明確揭露免費版與 PRO 差異、無需註冊帳號、本機資料儲存、以及 Google AdMob 激勵式廣告與 Google UMP 隱私同意機制。
- **違禁詞檢查（0 筆誤植）**：未宣稱 Apple Health / HealthKit / Health Connect、雲端同步/備份、`150+` 飲品、`21 隻`狗狗或 `106 隻`狗狗。

---

## 5. 隱私權政策風險評估（未修改 Support Site）

- **風險項目（中/高風險 — 合規一致性）**：
  - 既有 `FieldDogWater-Support` 網站的 [privacy.html](file:///Users/andy/FieldDogWater/Support/privacy.html#L181-L191) 目前仍記載：「**無廣告 SDK：App 內絕不包含任何第三方廣告聯播網或廣告識別碼 (IDFA) 追蹤**（Zero Advertising SDKs）」。
  - 然而依據 STEP 2 原始碼核實，iOS（`RewardedAdManager.swift`）與 Android（`RewardedAdManager.kt` + `AndroidManifest.xml` + `build.gradle.kts`）皆已正式整合 **Google Mobile Ads (AdMob) SDK** 與 **Google User Messaging Platform (UMP)** 隱私同意機制，以及 **StoreKit 2 / Google Play Billing**。
- **建議具體修正內容（待您核准後另行於 `FieldDogWater-Support` 處理）**：
  1. 移除或修正 `privacy.html` 第 4 節中「無廣告 SDK / Zero Advertising SDKs」的過時敘述。
  2. 新增 **Google AdMob 激勵式廣告與 UMP 同意機制** 揭露段落，說明僅於使用者選擇觀看激勵式廣告時依 UMP 同意狀態載入廣告，並提供 Google 隱私權政策連結與 App 內「隱私選項」管理說明。
  3. 補充說明 Android 版本使用 **Room** 本機資料庫與 Google Play Billing（現行 `privacy.html` 僅提及 iOS SwiftData）。

---

## 6. 修正過的檔案清單與尚未解決問題

- **本階段修正的檔案**：無（首次視覺與功能驗收全數通過，未需修改 `index.html` / `style.css` / `main.js`）；新增本報告檔案 `FieldDogWater_Website_STEP4_QA_Report.md`。
- **尚未解決問題**：
  1. `fielddogwater-download` 尚未建立 GitHub 遠端 Repo、尚未執行 `git commit` / `push`，且 GitHub Pages 尚未部署（`https://chunchiech.github.io/fielddogwater-download/` 目前尚未上線）。
  2. 上述 `FieldDogWater-Support/privacy.html` 廣告 SDK 聲明與雙平台實際 AdMob + UMP 整合不一致之合規落差。

---

STEP 4 驗收已完成，等待您的確認後再進行正式發布或部署。
