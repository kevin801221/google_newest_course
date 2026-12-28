---
id: "26"
module: "M1"
module_name: "個人終端與遠端操作"
cycle: "第 6 輪"
source_type: "Blog"
published_date: "2026-09-23"
title: "Antigravity SDK 本機模型與雲地混合編排"
original_title: "Introducing Support for Local AI Models in the Antigravity SDK"
source_url: "https://developers.googleblog.com/introducing-support-for-local-ai-models-in-the-antigravity-sdk/"
---

[📚 返回課程總索引](./README.md)

# [#26] Antigravity SDK 本機模型與雲地混合編排

> **模組**：M1 個人終端與遠端操作 ｜ **輪次**：第 6 輪 ｜ **來源**：Blog（2026-09-23）

- **完整標題**：`Introducing Support for Local AI Models in the Antigravity SDK`
- **來源類型與日期**：Google Developers Blog（作者 Sachin Kotwani 與 Taylor Mullen，2026-09-23）
- **原始連結**：[https://developers.googleblog.com/introducing-support-for-local-ai-models-in-the-antigravity-sdk/](https://developers.googleblog.com/introducing-support-for-local-ai-models-in-the-antigravity-sdk/)

## 先講結論

- Antigravity SDK 可以改用自己電腦上的 Gemma 4 26B，整個代理流程不必連網。
- 混合模式讓雲端模型只負責規劃，讀寫程式碼的工作留在本機。
- 官方示範中，雲端只用了 95 個 Token，97.2% 的 Token 在本機處理。
- **離線不等於安全。** 官方範例用了 `allow_all()`，代理可以在你的電腦上執行任何指令。

## 背景與定位

**核心痛點與定位**：很多公司想用編程代理，卻卡在三件事：原始碼不能上傳、API 費用難預估、部分環境沒有網路。這次更新讓同一套 Antigravity SDK 改用本機模型，也可以把雲端和本機混合使用。

## 重點整理

- **兩種設定類別**：`LiteRTAgentConfig` 直接載入本機模型檔；`LocalOpenAIAgentConfig` 連到 Ollama、LM Studio、vLLM 等相容伺服器。
- **換後端不改流程**：代理的工具、編排和政策都維持原樣。
- **硬體門檻**：官方建議至少 24GB 顯示記憶體或統一記憶體，上下文設為 64K。
- **架構師與施工者**：雲端的 Gemini 3.8 Flash 拆解任務，本機的 Gemma 4 26B 重現漏洞、寫修補、互相審查並執行測試。

## 深入解析

### 三種使用方式怎麼選

| 方式 | 程式碼會離開電腦嗎 | 適合 | 主要代價 |
|:---|:---|:---|:---|
| 全雲端 | 會 | 複雜任務、沒有合規限制 | API 費用 |
| 混合 | 不會，但**檔名和任務描述會** | 有合規限制，又需要好的規劃 | 要設計分工 |
| 全本機 | 不會 | 離線、最高機密 | 需要好硬體，速度較慢 |

混合模式常被說成「零外洩」，這不夠精確。檔名和任務描述仍會送到雲端，例如 `acquisition_target_pricing.py` 這種檔名本身就是機密。

### 混合模式的流程

```mermaid
flowchart LR
    T["任務描述<br/>和檔名"] --> C["雲端架構師<br/>Gemini 3.8 Flash"]
    C -->|"計畫，95 Token"| L["本機施工<br/>Gemma 4 26B"]
    L --> R["重現漏洞"]
    R --> F["撰寫修補"]
    F --> K["審查修補"]
    K --> S{"回歸測試"}
    S -->|"失敗"| F
    S -->|"通過"| D["完成"]
```

### 看懂 97.2% 這個數字

| 項目 | 數值 |
|:---|---:|
| 雲端 Token | 95 |
| 本機 Token | 3,322 |
| 本機占比 | 3,322 ÷ 3,417 ＝ 97.2% |

這是**單次錄影、三個小檔案**的結果，總量只有三千多個 Token。真實專案大得多，不能直接用這個比例估算省下多少錢。

### 安裝和第一次執行

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install google-antigravity litert-lm

litert-lm import \
  --from-huggingface-repo=litert-community/gemma-4-26B-A4B-it-litert-lm \
  gemma-4-26B-A4B-it-gpu.litertlm \
  gemma4-26b
```

```python
import asyncio
import os

from google.antigravity import Agent, LiteRTAgentConfig

MODEL_PATH = os.path.expanduser("~/.litert-lm/models/gemma4-26b/model.litertlm")


async def main():
    config = LiteRTAgentConfig(model_path=MODEL_PATH).lightweight()
    async with Agent(config) as agent:
        response = await agent.chat("目前資料夾有哪些檔案？")
        async for token in response:
            print(token, end="", flush=True)


asyncio.run(main())
```

### 不要直接照抄 `allow_all()`

官方的 `monitor.py` 範例使用 `policies=[policy.allow_all()]`，方便展示，但等於允許代理執行任何指令、連上任何網站。

另外要知道：SDK 預設只擋 `run_command`，**其他工具（包括搜尋網頁和讀取網址）預設是放行的**。如果你選本機模型是為了不讓資料外流，就要自己把連網工具關掉。

## 動手做

### 練習：先測權限，再讓代理動手（45 分鐘）

這支程式**不需要下載模型，也不需要 API Key**。它只檢查權限設定會放行或擋下哪些工具：

```python
"""不需要下載模型：測試權限設定會放行或擋下哪些工具。"""
import asyncio

from google.antigravity.hooks import policy
from google.antigravity.types import ToolCall


async def confirm(call: ToolCall) -> bool:
    """示範用：一律拒絕。正式使用時改成詢問使用者。"""
    print(f"  需要核准：{call.args}")
    return False


SAFE_TOOLS = ["list_directory", "view_file", "create_file", "edit_file", "finish"]
POLICIES = [
    policy.deny("*"),
    *[policy.allow(tool) for tool in SAFE_TOOLS],
    policy.ask_user("run_command", handler=confirm),
]


async def main() -> None:
    hook = policy.enforce(POLICIES)
    cases = [
        ("create_file", {"path": "monitor.py"}, True),
        ("run_command", {"command": "pytest"}, False),
        ("search_web", {"query": "internal code"}, False),
    ]
    for name, args, expected in cases:
        result = await hook.run(None, ToolCall(name=name, args=args))
        print(f"{name:12} allow={result.allow}")
        assert result.allow is expected
    print("OK")


asyncio.run(main())
```

1. 存成 `safe_policy.py`，執行 `uv run --with google-antigravity python safe_policy.py`，確認最後印出 `OK`。
2. 把 `confirm` 改成用 `input()` 詢問，輸入 `y` 才放行。
3. 加一個測試：`read_url_content` 必須被擋下。
4. 硬體足夠時，再把 `POLICIES` 放進 `LiteRTAgentConfig(..., workspaces=[資料夾], policies=[...])`，請代理做一個小工具。
5. 關掉網路再跑一次，確認流程真的不需要連線。

**完成標準**：能說明每個被放行的工具為什麼必要，而且連網工具全部被擋下。

> 想把檔案存取限制在工作資料夾，可以再加上 `*policy.workspace_only([資料夾])`。這項限制由執行環境把關，上面的離線測試驗證不到，要用真的代理測試。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 執行後很久沒有反應 | 本機推論本來就慢，官方提醒可能要幾分鐘 | 先用很短的任務測試 |
| 記憶體不足 | 模型需要約 24GB 以上 | 改用混合模式，或連到公司內部的 vLLM |
| 換了其他 `.litertlm` 模型就不正常 | 官方說明目前以 Gemma 4 26B 效果最好 | 先用官方指定的模型檔 |
| 從 GitHub 複製原始碼後不能執行 | 執行檔只包在 PyPI 套件裡 | 用 `pip install google-antigravity` 安裝 |
| 已經用本機模型，資料還是外流 | 代理使用了搜尋或讀取網址的工具 | 用 `deny("*")` 起手，再逐一放行 |

## 限制與注意事項

- 本課程實測了上面的權限程式（`google-antigravity` 0.1.24），**沒有**下載 26B 模型實際推論。
- SDK 還在 0.x 版，類別和參數可能改變。
- 97.2% 與 95 Token 是官方單次錄影的數字，沒有提供多次平均。
- 本機模型的規劃能力通常不如雲端大模型。需要理解整個系統的重構，不適合全部交給本機。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合說明「有合規限制的公司怎麼導入編程代理」。先展示 95 對 3,322 的 Token 分布，再請學員找出**還有什麼資訊會離開電腦**，最後用權限程式示範怎麼補上。

## 和其他教材的關係

**去重評估**：保留（互補）。[#16](./16_M1_2026-12-17_gemma-4-desktop-litert-accelerators.md) 比較同一個執行環境 LiteRT 的硬體速度，[#06](./06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md) 處理裝置上的單次判斷。本篇是唯一介紹**本機代理程式介面**和雲地分工的教材。

## 討論題

**Podcast / 影片討論題**：
1. 雲端只看檔名和任務描述時，哪些開發工作適合交給它規劃？哪些一定要看到程式碼才做得好？
2. 在公司筆電上執行本機代理，除了權限設定，還需要哪些容器或沙盒限制？
3. 檔名、分支名稱、錯誤訊息，哪些在你的公司算是機密？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 混合模式下，什麼資訊會送到雲端？</summary>

檔名和任務描述。原始碼留在本機。

</details>

<details>
<summary>2. 使用本機模型，代理就不會連網嗎？</summary>

不一定。SDK 的搜尋和讀取網址工具預設會放行，必須用政策擋下。

</details>

<details>
<summary>3. 已經有 Ollama 伺服器，要改用哪個設定類別？</summary>

`LocalOpenAIAgentConfig`。代理的工具和流程不必修改。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/introducing-support-for-local-ai-models-in-the-antigravity-sdk/)；另參考 [Antigravity Python SDK](https://github.com/google-antigravity/antigravity-sdk-python) 的 README 與套件原始碼。
- **查證日期**：2026-12-28。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：權限程式、練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #25 Gemma 4 正式上線：Model Armor、ADK 與觀測](./25_M5_2026-04-18_gemma-4-production-stack.md) ｜ [#27 把提示詞變成團隊工具：從 Google Opal 到 Gemini Skills →](./27_M2_2026-08-16_google-opal-mini-apps.md)

[📚 返回課程總索引](./README.md)
