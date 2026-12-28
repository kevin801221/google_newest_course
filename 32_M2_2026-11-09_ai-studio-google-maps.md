---
id: "32"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 7 輪"
source_type: "Blog"
published_date: "2026-11-09"
title: "AI Studio 整合 Google Maps：一句話做出地圖 App"
original_title: "From prompt to app: Build with Google Maps in AI Studio"
source_url: "https://developers.googleblog.com/from-prompt-to-app-build-with-google-maps-in-ai-studio/"
---

[📚 返回課程總索引](./README.md)

# [#32] AI Studio 整合 Google Maps：一句話做出地圖 App

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 7 輪 ｜ **來源**：Blog（2026-11-09）

- **完整標題**：`From prompt to app: Build with Google Maps in AI Studio`
- **來源類型與日期**：Google Developers Blog（作者 Abinaya Selvam 與 Mike Taylor-Cai，2026-11-09）
- **原始連結**：[https://developers.googleblog.com/from-prompt-to-app-build-with-google-maps-in-ai-studio/](https://developers.googleblog.com/from-prompt-to-app-build-with-google-maps-in-ai-studio/)

## 先講結論

- 在 AI Studio 用一句話就能做出有地圖的 App，不用綁信用卡，也不用自己申請金鑰。
- 免費額度是**每個 API 每天 100 次**，每 24 小時重置，只夠做原型。
- 額度突然用完，通常是程式重複送出相同請求，不是使用者太多。
- **升級付費前先修好重複請求。** 免費時只是出錯，付費後就會變成帳單。

## 背景與定位

**核心痛點與定位**：過去想在原型中加入地圖，要先建立 Google Cloud 專案、綁信用卡、申請金鑰，再處理環境變數。現在 AI Studio 直接內建 Google Maps Platform，偵測到需要地圖就會自動設定好。

## 重點整理

- **三步完成**：描述想法、啟用地圖、在預覽區直接操作。
- **自動取得示範金鑰**：AI Studio 會建立免費專案和 Maps Demo Key，存放在 App 的密鑰設定中。
- **四大能力**：地圖、地點、路線、環境資料。
- **三個可以直接改造的範例**：城市 3D 導覽、寵物美容車路線、門市查詢。
- **升級不必改程式**：綁定帳單後，原本的金鑰可以繼續使用。

## 深入解析

### 從一句話到地圖

```mermaid
flowchart LR
    A["描述想法"] --> B["AI Studio<br/>偵測到地圖需求"]
    B --> C{"已有付費專案？"}
    C -->|"沒有"| D["自動建立<br/>示範金鑰"]
    C -->|"有"| E["連接專案<br/>完整額度"]
    D --> F["即時預覽"]
    E --> F
```

### 四種能力可以做什麼

| 能力 | 做得到的事 | 適合的行業 |
|:---|:---|:---|
| Maps | 自訂地圖樣式、擬真 3D 城市、疊加資料 | 旅遊、房地產 |
| Places | 搜尋地點、店家資訊、照片 | 零售、餐飲 |
| Routes | 多站點行程、通勤時間、大眾運輸 | 物流、外勤 |
| Environment | 空氣品質、花粉、環境監測 | 健康、戶外活動 |

### 示範金鑰和正式金鑰

| 比較 | 示範金鑰 | 正式金鑰 |
|:---|:---|:---|
| 信用卡 | 不需要 | 需要 |
| 額度 | 每個 API 每天 100 次 | 依專案設定 |
| 可用的 API | 部分 | 全部 |
| 重複請求的後果 | 出現錯誤 | **產生費用** |

「路線」相關功能有個容易混淆的地方：

- **Routes API**：計算路線和時間，示範金鑰可以使用。官方的寵物美容車範例用的就是它。
- **Route Optimization API**：替多輛車分配大量訂單，**不包含**在示範金鑰中。

所以範例名稱雖然叫 Route Optimizer，不代表能直接處理大型車隊的最佳化。

### 100 次有多快用完

| 寫法 | 使用 20 分鐘後的請求數 |
|:---|---:|
| 每次輸入都搜尋，平均打 8 個字，查 10 次 | 80 |
| 輸入停頓後才搜尋，查 10 次 | 10 |
| 畫面每次重繪都重新算路線 | 可能幾秒就超過 100 |

前兩列是依使用情境估算；第三種是官方文件特別提醒的常見錯誤。

## 動手做

### 練習：做一個不會浪費額度的門市查詢器（45 分鐘）

1. 打開 AI Studio 的 [Store Locator 範例](https://aistudio.google.com/apps/bundled/store-locator)，或從空白專案開始。
2. 貼上：

```text
做一個門市查詢 App，使用 Google Maps。

資料：使用我提供的 5 間虛構門市，包含名稱、地址、營業時間。
功能：
- 地圖顯示全部門市，點選標記可以看詳細資料。
- 輸入地址後，依距離排序。
- 沒有符合結果時，顯示「附近沒有門市」。

節省額度：
- 使用者停止輸入 500 毫秒後才搜尋。
- 相同查詢使用快取，不重複送出。
- 出現錯誤就停止，不要自動重試。
- 畫面角落顯示目前送出的請求次數。
```

3. 打開瀏覽器開發者工具的 Network 分頁，搜尋 3 個地址，記錄實際請求數。
4. 重複搜尋同一個地址，確認請求數沒有增加。
5. 關掉網路再搜尋一次，確認畫面有清楚的錯誤訊息。
6. 推估每天 50 位使用者需要多少次請求，免費額度夠不夠？

**完成標準**：同一個查詢只送出一次請求，而且能用實際數字說明何時需要升級。

> 請使用虛構門市和公開地點，不要輸入客戶地址或員工行蹤。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 出現 `RESOURCE_EXHAUSTED` | 當天額度用完 | 等待重置，並檢查有沒有重複請求 |
| 才打開幾分鐘就用完額度 | 每次重繪都送出請求 | 要求 AI Studio 只在輸入改變時才送出 |
| 出現 `ApiTargetBlockedMapError` | 該 API 不在示範金鑰範圍 | 連接付費專案 |
| 車隊分配功能無法使用 | 需要 Route Optimization API | 改用正式金鑰，或先縮小成單車路線 |
| 升級後費用暴增 | 重複請求沒有修好 | 設定配額上限，並加上預算警示 |

## 限制與注意事項

- 示範金鑰不適合正式營運，也有自己的服務條款。
- 網頁地圖的金鑰會出現在瀏覽器中。正式金鑰要限制可使用的網站和 API。
- 範例只處理單次計算。真正的車隊營運還要面對臨時取消、塞車和司機請假。
- 本課程沒有實際建立這個 App，額度與錯誤訊息依官方文件整理。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合零售、物流和旅遊業。現場 5 分鐘做出門市查詢器，再打開 Network 分頁展示請求次數。後半段才是重點：讓學員看到**原型能動和能上線之間的差距**。

## 和其他教材的關係

**去重評估**：保留（互補）。[#02](./02_M2_2026-12-15_google-ai-studio-publish-and-analytics.md) 講發布和流量，[#17](./17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md) 講登入和資料庫，[#22](./22_M2_2026-11-17_google-ai-studio-android-fullstack.md) 講 Android。本篇補上地圖和地理資料。

## 討論題

**Podcast / 影片討論題**：
1. 不需要信用卡就能做地圖原型，產品經理可以多快驗證一個新點子？什麼時候該找工程師？
2. 從寵物美容車範例走到正式營運，還缺哪些資料同步和異常處理？
3. 你的產品如果每天只能呼叫 100 次地圖，會怎麼設計？這些設計上線後還有用嗎？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 免費額度怎麼計算？</summary>

每個 API 每天 100 次，24 小時重置一次。

</details>

<details>
<summary>2. 額度很快用完，第一步要做什麼？</summary>

打開 Network 分頁，檢查是否重複送出相同請求。不要急著升級。

</details>

<details>
<summary>3. Routes API 和 Route Optimization API 一樣嗎？</summary>

不一樣。前者計算路線，後者分配多車多單，而且不包含在示範金鑰中。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/from-prompt-to-app-build-with-google-maps-in-ai-studio/)；金鑰、額度與錯誤處理參考 [Google Maps Platform 文件](https://developers.google.com/maps/ai/ai-studio)。
- **查證日期**：2026-12-28。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：請求數估算、練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #31 Gemini 桌面版五大更新：本機資料夾、手機派工與語音](./31_M1_2026-10-18_gemini-desktop-super-app.md) ｜ [#33 Antigravity × Gemini 4 Neon：從規劃到發布技能 →](./33_M3_2026-11-24_antigravity-gemini-4-neon.md)

[📚 返回課程總索引](./README.md)
