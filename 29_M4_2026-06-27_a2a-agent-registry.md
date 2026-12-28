---
id: "29"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 6 輪"
source_type: "YouTube"
published_date: "2026-06-27"
title: "A2A 與 Agent Registry：告別寫死的代理網址"
original_title: "Build a multi-agent system: A2A & Agent Registry"
source_url: "https://www.youtube.com/watch?v=-MME36Ft9Gc"
---

[📚 返回課程總索引](./README.md)

# [#29] A2A 與 Agent Registry：告別寫死的代理網址

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 6 輪 ｜ **來源**：YouTube（2026-06-27）

- **完整標題**：`Build a multi-agent system: A2A & Agent Registry`
- **來源類型與日期**：YouTube（Google Cloud Tech，講者 Annie Wang 與 Sita Lakshmi，2026-06-27，片長約 44 分鐘，公開免費）
- **原始連結**：[https://www.youtube.com/watch?v=-MME36Ft9Gc](https://www.youtube.com/watch?v=-MME36Ft9Gc)

## 先講結論

- 兩個代理可以把網址寫死，五十個就不行。Agent Registry 是全公司的代理通訊錄。
- 協調者先依**需求**搜尋，拿到網址後再呼叫，不必事先知道對方在哪裡。
- 代理名片上的 `skills` 是給搜尋用的說明，和編程助理的 `SKILL.md` 不同。
- **登錄不等於授權。** Registry 只負責找到代理，呼叫時仍要通過對方的驗證。

## 背景與定位

**核心痛點與定位**：代理、MCP Server 和端點越來越多，又分散在雲端和地端時，沒有人知道公司有哪些代理、誰在維護，網址一改就全部壞掉。這種現象叫代理擴散（Agent Sprawl）。本片用遛狗和旅遊兩個代理，示範從寫死網址改成動態查詢。

## 重點整理

- **A2A 像代理的 HTTP**：不論用 ADK、LangGraph 或 CrewAI 開發，只要支援 A2A 就能互相委派工作。
- **代理名片（Agent Card）**：說明名稱、能力、網址和連線方式，就像代理的 LinkedIn 個人檔案。
- **一行包裝**：`to_a2a()` 把 ADK 代理變成 A2A 服務，並自動產生名片。
- **兩種登錄方式**：用 `gcloud` 指令，或在主控台貼上名片的 JSON。
- **不只登錄代理**：MCP Server 和一般端點也能登錄，Google Cloud 的 MCP Server 多半已預先列入。

## 深入解析

### 三種等待結果的方式

影片用等珍珠奶茶做比喻：

| 方式 | 比喻 | 適合 |
|:---|:---|:---|
| 輪詢 | 一直問店員「好了嗎」 | 偶爾查詢、對方不支援其他方式 |
| SSE 串流 | 站在櫃台看製作進度 | 需要即時看到進度 |
| 推播通知 | 拿震動呼叫器去逛街 | 需要很久的任務 |

### 寫死網址和動態查詢的差別

```mermaid
flowchart LR
    U["規劃旅遊<br/>順便安排遛狗"] --> O["協調者"]
    O -->|"① 搜尋能力"| R["Agent Registry"]
    R -->|"② 回傳網址"| O
    O -->|"③ 直接呼叫"| D["遛狗代理"]
    O -->|"③ 直接呼叫"| T["旅遊代理"]
```

| 比較 | 寫死網址 | 透過 Registry |
|:---|:---|:---|
| 換網址 | 每個呼叫者都要改程式 | 只改登錄資料 |
| 新增代理 | 修改協調者並重新部署 | 登錄後就能被搜尋到 |
| 盤點 | 靠口耳相傳 | 有一份清單 |
| 新的風險 | 很少 | 可能找到錯的代理，要管控誰能登錄 |

第 ③ 步是**直接呼叫**，流量不會經過 Registry。想在中間檢查權限或過濾內容，要另外加上 Agent Gateway（[#15](./15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md)）。

### 現在有更短的寫法

影片用 Registry 的 MCP Server 搜尋，再自己寫 `call_remote_a2a_agent`。官方文件目前提供 ADK 內建的用戶端：

```python
from google.adk.integrations.agent_registry import AgentRegistry

registry = AgentRegistry(project_id="PROJECT_ID", location="global")
dog_walker = registry.get_remote_a2a_agent(agent_name="agents/AGENT_ID")
maps_tools = registry.get_mcp_toolset(mcp_server_name="mcpServers/SERVER_ID")
```

知道要用哪個代理時，用這個寫法。要依使用者的問題即時挑選，才需要搜尋。

```bash
gcloud agent-registry agents search \
  --project=PROJECT_ID --location=global \
  --search-string='skills.tags:pet OR skills.examples:"walk my dog"'
```

### 驗證最容易弄錯的地方

影片說用 Google 預設憑證（ADC）就可以。實際上，**搜尋和呼叫需要不同的憑證**：

| 動作 | 需要 | 對應權限 |
|:---|:---|:---|
| 搜尋 Registry | OAuth 存取權杖 | `roles/agentregistry.viewer` |
| 呼叫 Google API 上的代理 | OAuth 存取權杖 | 依服務而定 |
| 呼叫 Cloud Run 上的代理 | **ID 權杖**，`aud` 要符合服務網址 | `roles/run.invoker` |
| 代表使用者存取資料 | 使用者的 OAuth 授權 | 由使用者同意 |

本機開發要執行 `gcloud auth application-default login`。只執行 `gcloud auth login` 是讓指令列工具登入，程式不一定拿得到憑證。

## 動手做

### 練習：做一個迷你 Registry（45 分鐘）

這支程式**不需要 API Key，也不需要雲端帳號**。它把兩個 ADK 代理包成 A2A 服務，讀取名片，再依能力搜尋：

```python
"""不需要 API Key：把兩個 ADK 代理包成 A2A 服務，再依技能找到正確的代理。"""
import asyncio

import httpx
from google.adk.a2a.utils.agent_to_a2a import to_a2a
from google.adk.agents import LlmAgent


def find_park(city: str) -> str:
    """Find a dog park near the given city."""
    return f"{city} Dog Park"


def find_sights(city: str) -> str:
    """Find tourist attractions in the given city."""
    return f"{city} old town"


AGENTS = {
    8001: LlmAgent(name="dog_walker", model="gemini-3.8-flash",
                   description="Plans dog walking routes.", tools=[find_park]),
    8002: LlmAgent(name="trip_planner", model="gemini-3.8-flash",
                   description="Plans weekend trips.", tools=[find_sights]),
}


async def fetch_card(port: int, agent: LlmAgent) -> dict:
    app = to_a2a(agent, port=port)
    async with app.router.lifespan_context(app):
        transport = httpx.ASGITransport(app=app)
        async with httpx.AsyncClient(transport=transport, base_url="http://test") as client:
            res = await client.get("/.well-known/agent-card.json")
            res.raise_for_status()
            return res.json()


def search(registry: list[dict], keyword: str) -> list[str]:
    """只比對名片上的文字，等同 Registry 的關鍵字搜尋。"""
    hits = []
    for card in registry:
        text = " ".join([card["description"], *(s["description"] for s in card["skills"])])
        if keyword.lower() in text.lower():
            hits.append(card["name"])
    return hits


async def main() -> None:
    registry = [await fetch_card(port, agent) for port, agent in AGENTS.items()]
    for card in registry:
        print(card["name"], [s["name"] for s in card["skills"]])
    assert search(registry, "dog") == ["dog_walker"]
    assert search(registry, "attractions") == ["trip_planner"]
    assert search(registry, "refund") == []
    print("OK")


asyncio.run(main())
```

1. 存成 `registry_demo.py`，執行 `uv run --with "google-adk[a2a]" python registry_demo.py`，確認印出 `OK`。
2. 搜尋 `pet`。結果是空的，因為名片上沒有這個字。
3. 修改 `description` 或工具的說明文字，讓 `pet` 也找得到。
4. 新增第三個代理，說明故意寫得和 `dog_walker` 很像，觀察搜尋結果。
5. 寫下規則：找到兩個以上時，協調者該怎麼選？

**完成標準**：能說明「搜尋得到」取決於名片怎麼寫，並有一套處理多筆結果的規則。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 找得到代理，呼叫卻回 401 或 403 | 用存取權杖呼叫 Cloud Run | 改用 ID 權杖，並給予 `run.invoker` |
| 名片上的網址連不到 | `to_a2a()` 的 `port` 只寫進名片，不會真的開啟連接埠 | 讓 `uvicorn --port` 和名片一致 |
| 常常找到錯的代理 | 說明太籠統 | 補上具體的標籤和範例問句 |
| 搜尋不到一般端點 | 搜尋只涵蓋代理、MCP Server 和技能 | 用列表加上篩選條件尋找端點 |
| 名片裡的技能名稱看起來很技術 | 自動產生時直接使用函式名稱 | 自己提供 `agent_card`，寫成使用者看得懂的說明 |

## 限制與注意事項

- 影片使用 ADK 1.x。本篇程式已在 `google-adk` 2.17.1、`a2a-sdk` 1.4.1 執行通過。
- 迷你 Registry 只比對文字。真正的 Agent Registry 還有語意搜尋、權限和稽核。
- 本課程沒有實際操作雲端的 Agent Registry，`gcloud` 指令取自官方文件。
- 影片提到的 Agent Policies 當時是非公開預覽，使用前請確認目前狀態。
- 標準的名片路徑是 `/.well-known/agent-card.json`，影片口頭唸的是簡稱。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：用「重構前後對照」最有說服力。先示範寫死網址的兩個代理，再當場改掉其中一個的網址，讓它壞掉，最後改成動態查詢。講解時記得釐清兩種「skill」：名片上的是**搜尋用的說明**，`SKILL.md` 是**給編程助理照做的指令**。

## 和其他教材的關係

**去重評估**：保留（互補）。[#04](./04_M4_2026-12-17_gemini-enterprise-a2a-proxy.md) 講如何呼叫 Gemini Enterprise 的代理，[#19](./19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md) 講 A2A 和 MCP 的分工，[#14](./14_M4_2026-12-14_ard-and-ai-catalog-discovery.md) 講**跨公司**的公開探索。本篇處理**公司內部**的登錄與查詢。

## 討論題

**Podcast / 影片討論題**：
1. 你的公司有多少代理時，就該從寫死網址改成 Registry？除了數量，還有哪些訊號？
2. 讓協調者自動挑選代理，會帶來哪些安全和除錯的新問題？
3. 誰有權登錄代理？要不要審核？離職員工做的代理由誰接手？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. Agent Registry 會幫忙轉送請求嗎？</summary>

不會。它只回傳資訊，協調者會直接呼叫目標代理。要在中間把關，得加上 Agent Gateway。

</details>

<details>
<summary>2. 名片上的 skills 和 SKILL.md 有什麼不同？</summary>

名片上的 skills 是搜尋用的說明；`SKILL.md` 是編程助理執行時要遵守的指令。

</details>

<details>
<summary>3. 為什麼能搜尋到 Cloud Run 上的代理，卻無法呼叫？</summary>

兩個動作需要不同的憑證。Cloud Run 要求 ID 權杖，還要有 `run.invoker` 權限。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=-MME36Ft9Gc)；憑證、搜尋與 ADK 用戶端參考 Agent Registry 的[協調者文件](https://docs.cloud.google.com/agent-registry/resolve-endpoints-and-build-orchestrators)與[搜尋文件](https://docs.cloud.google.com/agent-registry/search-agents-and-tools)；`to_a2a()` 參考 [ADK 文件](https://adk.dev/a2a/quickstart-exposing/)。
- **查證日期**：2026-12-28。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：迷你 Registry、練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #28 ADK for Java 2.0：強型別圖形工作流與 Spring 整合](./28_M3_2026-12-16_adk-java-2-graph-workflows.md) ｜ [#30 語意治理政策：工具執行前的即時檢查 →](./30_M5_2026-11-20_semantic-governance-policies.md)

[📚 返回課程總索引](./README.md)
