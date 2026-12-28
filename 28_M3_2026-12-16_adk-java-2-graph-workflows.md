---
id: "28"
module: "M3"
module_name: "代理開發框架"
cycle: "第 6 輪"
source_type: "Blog"
published_date: "2026-12-16"
title: "ADK for Java 2.0：強型別圖形工作流與 Spring 整合"
original_title: "Announcing ADK for Java 2.0: Graph-Based Workflows for Production JVM Agents"
source_url: "https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/"
---

[📚 返回課程總索引](./README.md)

# [#28] ADK for Java 2.0：強型別圖形工作流與 Spring 整合

> **模組**：M3 代理開發框架 ｜ **輪次**：第 6 輪 ｜ **來源**：Blog（2026-12-16）

- **完整標題**：`Announcing ADK for Java 2.0: Graph-Based Workflows for Production JVM Agents`
- **來源類型與日期**：Google Developers Blog（作者 Guillaume Laforge，2026-12-16）
- **原始連結**：[https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/](https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/)

## 先講結論

- Java 團隊不必改用 Python，也能把代理流程寫成可驗證的圖。
- 建立流程時就會檢查節點和型別，接錯線不必等到執行才發現。
- `ClassifierNode` 用機率門檻做分流，取代「請模型回一個字再解析字串」。
- **會重試的節點不能重複扣款。** 重試和人工核准都要先想清楚副作用。

## 背景與定位

**核心痛點與定位**：企業 Java 後端導入代理時，需要政策檢查不被跳過、多個檢查同步完成、有限次數的重試，以及可以暫停等人核准。只靠代理之間自由委派，很難保證這些事。ADK for Java 2.0 把 Python 和 Kotlin 版的圖形工作流帶進 Java 17 以上的環境。

## 重點整理

- **萬物皆節點**：`LlmAgent`、Java 方法、ADK 工具，甚至另一個工作流，都能放進同一張圖。
- **強型別**：節點的輸入和輸出可以用一般類別、Java `record` 或 Jackson `TypeReference` 宣告。
- **內建韌性**：每個節點可以設定重試和逾時，也能中途暫停等待人工輸入。
- **雙向整合 Spring**：ADK 可以使用 Spring AI 的模型和工具，Spring Boot 也能直接執行 ADK 代理。
- **開發介面**：Dev UI 會畫出工作流圖，並提供 `/health` 和 `/version` 端點。

## 深入解析

### 和 Python 版對照

已經看過 [#03](./03_M3_2026-12-19_google-adk-2-graph-workflows.md) 的話，可以這樣對應：

| 概念 | Java 2.0 的寫法 |
|:---|:---|
| 一般函式節點 | `FunctionNodes.of(名稱, 輸入型別, 輸出型別, 方法)` |
| 工具節點 | `ToolNodes.asNode(FunctionTool.create(...))` |
| 條件分流 | `.route(r -> r.on("billing").then(...))` |
| 多個條件走同一條路 | `r.on(r.anyOf("manual_review", "high_value"))` |
| 其他情況 | `r.otherwise(...)` |
| 等待全部完成 | `.joinTo(JoinNode.create("risk_join"))` |
| 人工核准 | `FunctionNodes.requestInput(...)` |

### 訂單流程長什麼樣子

```mermaid
flowchart LR
    P["解析訂單"] --> F["詐欺檢查"]
    P --> I["庫存保留"]
    P --> C["信用查詢"]
    F --> J["risk_join<br/>等三個都完成"]
    I --> J
    C --> J
    J --> A["風險評估"]
    A -->|"自動核准"| Y["扣款並出貨"]
    A -->|"高金額"| R["財務與法遵複核<br/>最多 2 輪"]
    A -->|"詐欺"| X["凍結並通知資安"]
    R -->|"核准"| Y
    R -->|"重新評估"| A
```

重點是 `risk_join`。三個檢查同時進行，但**沒有全部完成就不能往下走**，模型無法決定跳過。

### 用 ClassifierNode 分流

以下節錄自官方範例：

```java
ClassifierNode triage = ClassifierNode.builder()
    .name("triage")
    .classifier(classifier)
    .question(Question.Choice.builder()
        .instructions("Which team should handle this support ticket?")
        .criterion("billing", "Invoices, refunds, or subscription charges")
        .criterion("technical", "Bugs, errors, outages, or API problems")
        .criterion("general", "Product questions and anything else")
        .build())
    .answerKey("triage_answer")
    .build();

ClassifierNode isUrgent = ClassifierNode.builder()
    .name("is_urgent")
    .classifier(classifier)
    .question(Question.Binary.builder()
        .instructions("Is this an outage, or does it block the customer's production use?")
        .build())
    .threshold(0.7)
    .answerKey("urgency_answer")
    .build();
```

| 題型 | 用途 | 範例 |
|:---|:---|:---|
| `Question.Choice` | 多選一 | 帳務、技術、一般 |
| `Question.Binary` | 是或否，加上機率門檻 | 是否需要立刻叫醒值班人員 |

`0.7` 只是範例值。門檻太低會半夜誤叫人，太高會漏掉真正的事故，要用自己的歷史工單校準。

### 重試之前，先想副作用

```java
.config(NodeConfig.builder()
    .retryConfig(RetryConfig.builder()
        .maxAttempts(5)
        .initialDelay(Duration.ofSeconds(1))
        .build())
    .build())
```

| 節點 | 可以直接重試嗎 | 做法 |
|:---|:---|:---|
| 查天氣、查信用 | 可以 | 只讀資料，重複無妨 |
| 保留庫存 | 要小心 | 用訂單編號當作唯一鍵 |
| 扣款、寄信 | **不可以直接重試** | 使用冪等鍵，讓重複呼叫只生效一次 |

逾時不代表對方沒收到。扣款成功但回應遺失時，直接重試就會扣兩次。

### 人工核准要能撐過重啟

ADK 從會話事件重建進度。如果會話只放在記憶體，主管還沒核准，服務重啟就全部消失。正式環境要使用持久化的會話服務，原因和 [#05](./05_M5_2026-11-30_deploy-adk-to-cloud-run.md) 相同。

## 動手做

### 練習：替客服工單設計分流圖（60 分鐘）

1. 確認環境：Java 17 以上、Maven 3.9 以上。
2. 下載官方範例。先執行**不會呼叫模型、不需要雲端帳號**的兩個，觀察並行合流與重試：

```bash
git clone https://github.com/google/adk-java
cd adk-java/examples/workflows
mvn clean compile exec:java   # 預設執行 FanOutFanInWorkflow
mvn compile exec:java -Dexec.mainClass=com.example.workflows.RetryWorkflow
```

3. 準備 12 張工單：帳務、技術、一般各 4 張，其中技術類有 2 張是真正的服務中斷。先寫下每張的正確分類。
4. 執行 `ClassifierNodeWorkflow` 並比對結果。這個範例會呼叫 Gemini，需要啟用 Vertex AI 的 Google Cloud 專案，把專案 ID 填入範例的 `PROJECT`，並先執行 `gcloud auth application-default login`。
5. 把門檻分別設成 `0.5`、`0.7`、`0.9`，記錄誤報和漏報。
6. 故意把一個輸出 `String` 的節點接到需要 `record` 的節點，觀察錯誤在什麼時候出現。

**沒有 Java 環境時**：在紙上分類第 3 步的工單，並畫出流程圖，標出哪些節點可以重試、哪些需要冪等鍵。

**完成標準**：能用數據說明選擇哪個門檻，而且每個有副作用的節點都有防止重複執行的做法。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 建立工作流時就丟出例外 | 節點型別或連線不相容 | 這是設計好的檢查，依訊息修正連線 |
| 流程停在 `JoinNode` | 有一個分支沒有完成 | 替每個分支設定逾時，並處理失敗路徑 |
| 分類結果正確，門檻卻沒通過 | 機率低於門檻 | 檢查題目敘述是否明確，再調整門檻 |
| 重啟後核准流程消失 | 使用記憶體會話 | 改用持久化會話服務 |
| 依賴版本衝突 | 各模組版本不一致 | 所有 `google-adk*` 套件使用同一版 |

## 限制與注意事項

- 部落格寫的是 2.0.0。Maven Central 在 2026-12-18 已有 **2.0.1**，新專案直接用新版。
- 本課程的環境沒有 Java，**沒有實際執行**這些範例。程式碼節錄自官方文章。
- 分類結果仍由模型產生。型別安全只保證格式正確，不保證判斷正確。
- 執行方式依[範例庫的 README](https://github.com/google/adk-java/tree/main/examples/workflows) 整理。範例預設使用 `gemini-4-hydrogen`。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：很適合金融、電信、製造等以 Spring Boot 為主力的團隊。重點不是「Java 也能做 AI」，而是**用原本熟悉的 `record`、Spring Bean 和型別檢查，就能把代理放進正式環境**。可以用「扣款節點重試五次會怎樣」開場，立刻抓住後端工程師的注意力。

## 和其他教材的關係

**去重評估**：保留（互補）。[#03](./03_M3_2026-12-19_google-adk-2-graph-workflows.md) 用 Python 講圖形工作流的基本概念，[#12](./12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) 用分類器省錢。本篇補上 Java 生態、強型別檢查和 Spring 整合。

## 討論題

**Podcast / 影片討論題**：
1. 公司後端全是 Java 時，導入代理該不該另外建立 Python 技術棧？ADK for Java 2.0 改變了哪些考量？
2. 內建的 `ClassifierNode` 比起自己寫提示詞加上字串解析，長期維護省下哪些工作？
3. 你的系統有哪些步驟絕對不能重複執行？現在怎麼防止？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. JoinNode 的作用是什麼？</summary>

等待所有並行分支完成，才讓流程繼續。

</details>

<details>
<summary>2. 為什麼扣款節點不能直接設定重試？</summary>

逾時不代表失敗。對方可能已經扣款，重試會重複扣款，必須搭配冪等鍵。

</details>

<details>
<summary>3. 接錯節點型別，什麼時候會發現？</summary>

建立工作流的時候，不必等到實際執行。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/)；另參考 [google/adk-java](https://github.com/google/adk-java) 與 Maven Central 的版本資訊。
- **查證日期**：2026-12-28。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：重試與副作用的說明、練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #27 把提示詞變成團隊工具：從 Google Opal 到 Gemini Skills](./27_M2_2026-08-16_google-opal-mini-apps.md) ｜ [#29 A2A 與 Agent Registry：告別寫死的代理網址 →](./29_M4_2026-06-27_a2a-agent-registry.md)

[📚 返回課程總索引](./README.md)
