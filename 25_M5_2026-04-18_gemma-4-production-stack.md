---
id: "25"
module: "M5"
module_name: "雲端正式部署與治理"
cycle: "第 5 輪"
source_type: "YouTube"
published_date: "2026-04-18"
title: "Gemma 4 正式上線：Model Armor、ADK 與觀測"
original_title: "Gemma 4 production stack: Model Armor, ADK Agents, Tracing"
source_url: "https://www.youtube.com/watch?v=7wENq-LMHgQ"
---

[📚 返回課程總索引](./README.md)

# [#25] Gemma 4 正式上線：Model Armor、ADK 與觀測

> **模組**：M5 雲端正式部署與治理 ｜ **輪次**：第 5 輪 ｜ **來源**：YouTube（2026-04-18）

- **完整標題**：`Gemma 4 production stack: Model Armor, ADK Agents, Tracing`
- **來源類型與日期**：YouTube（Google Cloud Tech《Hands on AI》，講者 Ayo Adedeji 與 Annie Wang，2026-04-18，片長約 75 分鐘，公開免費）
- **原始連結**：[https://www.youtube.com/watch?v=7wENq-LMHgQ](https://www.youtube.com/watch?v=7wENq-LMHgQ)

## 先講結論

- 自架模型要正式上線，得補上三件事：**防護、自動部署、觀測**。
- 把 Model Armor 掛在負載平衡器上，一份範本就能同時保護 vLLM 和 Ollama 兩個後端。
- 這個做法有個前提：**所有流量都只能走負載平衡器**。教學環境沒有鎖住這一點，正式環境一定要補。
- Metrics 告訴你發生了什麼事，Tracing 告訴你為什麼。

## 背景與定位

**核心痛點與定位**：企業把 Gemma 4 這類開源模型自架在 Cloud Run、再接上 ADK 代理後，常遇到三個缺口：多個後端各自為政、沒有統一的資安防護，以及看不到 GPU 和 Token 的用量。本片用一堂 75 分鐘的實作課，把這三塊一次接起來。這是同系列的第二集，前一集講的是如何部署 Gemma 4。

## 重點整理

- **一個入口，兩個後端**：負載平衡器依路徑分流，`/v1` 到 vLLM（適合正式環境），`/api` 到 Ollama（適合開發）。
- **Model Armor 掛在網路層**：透過 Service Extension 接上負載平衡器，惡意提示詞在抵達模型之前就被擋下。
- **ADK 不綁定模型**：用 LiteLLM 轉接，就能把自架的 Gemma 4 當作代理的模型。
- **Cloud Build 自動部署**：建置映像檔、推送到 Artifact Registry、部署到 Cloud Run，三步寫在 `cloudbuild.yaml`。
- **兩種觀測並用**：Prometheus sidecar 收集 vLLM 的內部指標，Cloud Trace 追蹤單次請求。

## 深入解析

### 整體架構

```mermaid
flowchart LR
    U["使用者或代理"] --> LB["負載平衡器<br/>單一 HTTPS 入口"]
    LB --> MA{"Model Armor<br/>檢查提示詞"}
    MA -->|"擋下"| X["回傳固定訊息"]
    MA -->|"放行 /v1"| V["vLLM<br/>正式環境"]
    MA -->|"放行 /api"| O["Ollama<br/>開發環境"]
    V -.-> P["Prometheus<br/>sidecar"]
    P -.-> M["Cloud Monitoring"]
```

### 負載平衡器的五個零件

| 零件 | 白話解釋 |
|:---|:---|
| Serverless NEG | 讓負載平衡器認得 Cloud Run 服務的「門牌」 |
| Backend Service | 後端的定義，這裡有 vLLM 和 Ollama 兩個 |
| URL Map | 看路徑決定送去哪個後端 |
| Proxy-only Subnet | 保留給負載平衡器使用的內部 IP 範圍 |
| Service Extension | 外掛插槽，Model Armor 就接在這裡 |

### Model Armor 的門檻怎麼設

| 類別 | 門檻 | 為什麼 |
|:---|:---|:---|
| 仇恨、騷擾、色情 | 中等以上 | 避免誤擋一般對話 |
| 提示注入與越獄 | 低以上 | 有一點像就擋 |
| 敏感資料（PII） | 啟用基本偵測 | 防止個資進出模型 |
| 惡意網址 | 啟用 | 比對已知的危險網站 |

Gemma 4 本身也有安全過濾，但每次拒絕的說法都不同，也無法依公司需求調整。Model Armor 提供的是可設定、可稽核的一層。

### 防護要放在哪一層

| 比較 | 網路層（負載平衡器） | 應用層（ADK callback） |
|:---|:---|:---|
| 誰受保護 | 所有經過入口的呼叫，包括沒有代理的模型 | 只有寫了 callback 的代理 |
| 誰可能漏掉 | 繞過入口、直接呼叫後端的人 | 忘記寫 callback 的工程師 |
| 建置成本 | 較高 | 較低 |
| 能看到的內容 | 單次請求 | 代理的狀態與流程 |

兩者不是二選一。多團隊共用模型時，先做網路層，再針對高風險代理補上 callback。

### 教學環境的兩個缺口

對照官方 codelab 的設定後，正式環境要改掉這兩點：

| 設定 | 教學用的值 | 風險 | 正式環境 |
|:---|:---|:---|:---|
| 後端存取 | `--allow-unauthenticated`，而且沒有限制 ingress | 知道 Cloud Run 網址的人可以**直接繞過 Model Armor** | 只接受來自負載平衡器的流量 |
| 擴充服務失效時 | `failOpen: true` | Model Armor 逾時或故障時，請求**照樣放行** | 高風險服務改成 `false`，並監控可用性 |

第一點可以這樣收緊：

```bash
gcloud run services update gemma-vllm-fuse-service \
  --ingress=internal-and-cloud-load-balancing \
  --region=REGION
```

### ADK 接上自架模型

```python
from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm

root_agent = LlmAgent(
    name="guardian_agent",
    model=LiteLlm(
        model="openai//mnt/models/gemma-4-E2B-it",
        api_base="https://LOAD_BALANCER/v1",  # 指向負載平衡器，不是 Cloud Run 網址
        api_key="not-needed",
    ),
    instruction="...",
)
```

`api_base` 指向負載平衡器，代理的每次呼叫才會經過 Model Armor。

### 為什麼需要 Prometheus sidecar

| 想知道什麼 | 看哪裡 |
|:---|:---|
| 請求數、延遲、GPU 使用率概況 | Cloud Run 內建指標 |
| 每秒產生多少 Token | Prometheus sidecar 收集的 vLLM 指標 |
| 這一次為什麼慢 | Cloud Trace |

vLLM 自己有詳細指標，但不會自動送進 Cloud Monitoring。做法是在 **vLLM 服務**裡加上第二個容器，每 15 秒讀一次 `/metrics` 再轉送。影片口頭說是加在代理服務，但 codelab 的指令改的是 vLLM 服務，以 codelab 為準。

## 動手做

### 練習：替自架模型做一次上線審查（45 分鐘）

這個練習不必建立雲端資源。

1. 打開[官方 codelab](https://codelabs.developers.google.com/agentverse-devopssre/instructions)，瀏覽第 6 到第 8 節。
2. 畫出一個請求從使用者到模型的路徑，標出每個檢查點。
3. 找出**至少兩條**可以不經過 Model Armor 就碰到模型的路徑。
4. 填寫下表：

| 問題 | 目前設定 | 正式環境要怎麼改 | 誰負責 |
|:---|:---|:---|:---|
| 後端能被直接呼叫嗎？ | | | |
| Model Armor 故障時會怎樣？ | | | |
| 誰會收到攔截紀錄？ | | | |
| 沒有流量時還要付多少錢？ | | | |

5. 決定三個一定要設警示的指標，並寫下門檻。

**完成標準**：能說出兩條繞過路徑，以及各自的修正方式。

> 若要實際部署，請先估算費用。codelab 的模型服務設定 `min-instances=1` 並使用 L4 GPU，閒置時也會持續計費，完成後務必執行第 10 節的清理步驟。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 剛設定完就出現 `internal_server_error` | 擴充服務還沒生效 | 等一分鐘再試 |
| 第一次呼叫逾時 | 冷啟動 | 先送一次暖機請求，再正式測試 |
| Metrics Explorer 看不到 vLLM 指標 | 加上 sidecar 之後還沒有新流量 | 先呼叫幾次，再搜尋 `Prometheus Target` |
| 代理回覆的不是設定好的攔截訊息 | 代理把固定訊息又改寫了一次 | 在指令中要求原文轉述，或由程式判斷後直接回覆 |
| 明明有 Model Armor，惡意提示詞還是通過 | 直接呼叫了 Cloud Run 網址，或 `failOpen` 放行 | 限制 ingress，並檢查擴充服務的紀錄 |

## 限制與注意事項

- 影片發布於 2026 年 4 月，比多數教材早。產品名稱和指令以 codelab 目前的版本為準。
- 示範使用自簽憑證，正式環境要換成受信任的憑證。
- 本課程沒有實際部署這套架構，「兩個缺口」是閱讀 codelab 設定後的判斷。
- Model Armor 檢查的是文字內容，不會判斷「這個動作該不該做」。那是 [#30](./30_M5_2026-11-20_semantic-governance-policies.md) 的範圍。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合當作自架模型的總結課。用「防護放網路層還是應用層」和「看 Metrics 還是 Tracing」兩組取捨，帶資安、基礎設施和資料團隊一起討論。先請學員找出繞過路徑，再公布答案，效果很好。

## 和其他教材的關係

**去重評估**：保留（互補）。[#05](./05_M5_2026-11-30_deploy-adk-to-cloud-run.md) 講 Cloud Run 部署的記憶問題，[#10](./10_M5_2026-12-03_agent-anomaly-detection.md) 講事後偵測濫用，[#20](./20_M5_2026-11-20_internal-cloud-run-mcp-gemini-enterprise.md) 講私有網路連線。本篇是唯一完整示範**自架開源模型**的防護、部署與觀測。

## 討論題

**Podcast / 影片討論題**：
1. 多個團隊各自開發代理時，安全防護放在網路層和應用層，各會遇到什麼治理難題？
2. 自架模型的帳單突然變高，而且變慢，你會先打開哪一個畫面？
3. Model Armor 故障時，你的服務應該停止還是放行？誰有權決定？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼模型已經有安全過濾，還要加 Model Armor？</summary>

模型內建的過濾無法依公司需求設定，每次回應也不一致。Model Armor 可以設定門檻、固定回應並留下紀錄。

</details>

<details>
<summary>2. 掛上 Model Armor 之後，後端就安全了嗎？</summary>

不一定。如果後端仍能被直接呼叫，攻擊者可以繞過負載平衡器。必須限制 ingress。

</details>

<details>
<summary>3. Metrics 和 Tracing 差在哪裡？</summary>

Metrics 像儀表板，顯示整體狀況；Tracing 追蹤單次請求，找出哪一步慢或出錯。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=7wENq-LMHgQ)；設定值取自[官方 codelab](https://codelabs.developers.google.com/agentverse-devopssre/instructions)。
- **查證日期**：2026-12-28。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：「教學環境的兩個缺口」、練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #24 Google 資料中心供應鏈 AI 平台：ADK 與 Remote MCP 治理實戰](./24_M4_2026-12-22_data-center-supply-chain-adk-mcp.md) ｜ [#26 Antigravity SDK 本機模型與雲地混合編排 →](./26_M1_2026-09-23_antigravity-sdk-local-models.md)

[📚 返回課程總索引](./README.md)
