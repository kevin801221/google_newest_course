---
id: "34"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 7 輪"
source_type: "Blog"
published_date: "2026-12-21"
title: "A2UI 結合決策模型：更快、更省的代理介面"
original_title: "Using decision models with A2UI"
source_url: "https://developers.googleblog.com/using-decision-models-with-a2ui/"
---

[📚 返回課程總索引](./README.md)

# [#34] A2UI 結合決策模型：更快、更省的代理介面

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 7 輪 ｜ **來源**：Blog（2026-12-21）

- **完整標題**：`Using decision models with A2UI`
- **來源類型與日期**：Google Developers Blog（作者 Greg Spencer 與 Vishal Motwani，2026-12-21）
- **原始連結**：[https://developers.googleblog.com/using-decision-models-with-a2ui/](https://developers.googleblog.com/using-decision-models-with-a2ui/)

## 先講結論

- A2UI 讓代理直接顯示表單和卡片，不再只回一大段文字。
- 決策模型負責**選**版型，LLM 負責**寫**內容，輸入 Token 減少 12 倍。
- 沒把握時會自動退回原本的做法，由 LLM 產生畫面，或維持純文字。
- 套件目前是**實驗性質**，官方說明不適合正式環境。

## 背景與定位

**核心痛點與定位**：LLM 每次產生畫面，都要先讀完整份元件目錄，官方測試平均約 5,500 個輸入 Token，接著再逐字寫出版面，既慢又貴。但其中很多工作只是「從現有選項挑一個」。新的 `a2ui-agent-experimental` 套件把這些選擇交給決策模型。

## 重點整理

- **A2UI 是開放協定**：代理描述畫面，App 用自己的原生元件繪製。
- **決策模型只能從選項中挑**：不會產生目錄裡不存在的元件，並附上每個答案的機率。
- **同類要求，版面相同**：使用者可以養成操作習慣。
- **可以邊打字邊長出卡片**：速度快到每次停頓都能更新。
- **可以檢查模糊的規則**：例如「議程是否和產品發布有關」。

## 深入解析

### 產生畫面時的五個決定

| 決定 | 問題 | 可以交給決策模型嗎 |
|:---|:---|:---:|
| 1. 需不需要畫面 | 這個問題用文字回答就好嗎？ | ✅ |
| 2. 用哪些元件 | 需要按鈕、日期選擇器嗎？ | ✅ |
| 3. 怎麼排版 | 套用哪個版型？ | ✅ |
| 4. 選配元件 | 要不要顯示視訊連結？ | ✅ |
| 5. 欄位填什麼 | 「星期二下午 3 點」放哪一格？ | ✅ |
| 內容本身 | 標題、說明、資料 | ❌ 仍由 LLM 負責 |

### 整體流程

```mermaid
flowchart LR
    U["使用者輸入"] --> D{"決策模型<br/>需要畫面嗎？"}
    D -->|"不需要"| T["純文字回答"]
    D -->|"需要"| M{"有合適的版型？"}
    M -->|"有，信心足夠"| C["套用版型<br/>填入內容"]
    M -->|"沒有"| L["退回 LLM<br/>自行產生畫面"]
```

### 四種做法怎麼選

| 你的情況 | 使用 | 執行時間 |
|:---|:---|:---|
| 想略過不需要畫面的對話 | `DecisionCascadeRouter` | 呼叫 LLM 之前 |
| 已有固定版型，想重複使用 | `DecisionFormat` | LLM 回覆之後 |
| 代理只會回文字，又不想改提示詞 | `ProseSurfaceUpgrader` | 文字回覆之後 |
| 表單需要判斷語意 | 決策判斷式（decision predicate） | 使用者填寫欄位時 |

既有的文字代理最適合從 `ProseSurfaceUpgrader` 開始，完全不必改動原本的提示詞。

### 看懂官方數據

| 項目 | 數據 | 要注意什麼 |
|:---|:---|:---|
| 輸入 Token | 減少 12 倍 | 測試範圍是 16 個結構化畫面 |
| 通過率 | 93.8%，和原做法相同 | 代表仍有約 6% 沒通過，要保留退路 |
| Jev 延遲（TypeSafe） | 中位數 113 毫秒 | 上限 64k Token |
| `gemini-decision-2` 延遲 | 中位數 317 毫秒 | 上限 262k Token，支援圖片、音訊、影片和 PDF |

延遲來自 30 批測試，每批約 5 題。這是官方範例的結果，不同網路和題目會有差異。

### 語意表單驗證

| 輸入的議程 | 傳統格式檢查 | 決策判斷式 |
|:---|:---:|:---:|
| （空白） | ❌ | ❌ |
| Q3 budget review | ✅ | ❌ 和產品發布無關 |
| Launch review: timeline, owners, go or no-go | ✅ | ✅ |

規則只存在伺服器，不會送到瀏覽器，使用者看不到也改不了。但判斷結果是機率，**不適合單獨決定付款、錄取或核准**。

## 動手做

### 練習：觀察信心不足時怎麼退回（45 分鐘）

這支程式**不需要 API Key**。它用簡單的規則假裝成決策模型，讓你看清楚分流和退回的邏輯：

```python
"""不需要 API Key：用規則假裝決策模型，觀察信心不足時怎麼退回。"""
import asyncio

from a2ui.experimental.decision import (
    DecisionBatch, DecisionDistribution, answer_from_distribution, ask, choice, yes_no,
)

THRESHOLD = 0.7
CARDS = {"order_details": ["order", "ship"], "meeting": ["meeting", "schedule"]}


async def rule_model(batch: DecisionBatch):
    """每題都要回傳各選項的機率。正式環境換成真正的決策模型。"""
    text = (batch.state or "").lower()
    hit = next((c for c, words in CARDS.items() if any(w in text for w in words)), None)
    answers = []
    for q in batch.questions:
        options = list(q.candidates())
        if "yes" in options:
            probs = {"yes": 0.95, "no": 0.05} if hit or "split" in text else {"yes": 0.05, "no": 0.95}
        else:
            target = hit or "none"
            rest = 0.1 / (len(options) - 1)
            probs = {o: 0.9 if o == target else rest for o in options}
        answers.append(answer_from_distribution(q, DecisionDistribution(probs)))
    return answers


async def route(text: str) -> str:
    a = await ask(rule_model, text,
                  needs_ui=yes_no("Does this request need a screen?"),
                  card=choice("Which card fits?", list(CARDS)))
    if a["needs_ui"].yes < THRESHOLD:
        return "text"
    name, prob = a["card"].top()
    return name if name in CARDS and prob >= THRESHOLD else "llm_fallback"


async def main() -> None:
    cases = {
        "Where is my order A-1042?": "order_details",
        "Schedule a meeting with Priya": "meeting",
        "What is the baggage fee?": "text",
        "Split the dinner bill with Sam": "llm_fallback",
    }
    for text, expected in cases.items():
        got = await route(text)
        print(f"{got:14} {text}")
        assert got == expected
    print("OK")


asyncio.run(main())
```

1. 存成 `ui_router.py`，執行 `uv run --with a2ui-agent-experimental python ui_router.py`，確認印出 `OK`。畫面上的 `EXPERIMENTAL` 警告是正常的。
2. 把 `THRESHOLD` 改成 `0.92`，觀察哪些要求退回 LLM。
3. 新增一種 `refund` 卡片，並補上兩個測試。
4. 找出一句會被規則誤判的話，例如 "In order to win, what should I do?"。
5. 想看真正的畫面，可以執行官方的 [Card Dealer 範例](https://a2ui.org/quickstart/decision-models/)，同樣不需要 API Key。

**完成標準**：能說明三種結果（套用版型、純文字、退回 LLM）各在什麼條件下發生，並找到至少一個誤判。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 幾乎每次都退回 LLM | 版型太少，或說明寫得不清楚 | 查看退回紀錄，把最常見的要求做成版型 |
| 換了決策模型，結果就變差 | 門檻是針對前一個模型調整的 | 用自己的標記資料重新校準 |
| 卡片沒有出現 | 回覆缺少必要欄位 | 這是預期行為，會維持純文字 |
| 套用版型時出現版本錯誤 | 多數功能只支援 v1.0 元件目錄 | 先升級目錄 |
| TypeScript 專案無法使用 | 目前只有 Python 套件 | 把決策放在 Python 後端 |

## 限制與注意事項

- 本篇程式已在 `a2ui-agent-experimental` 0.2.1 執行通過。它只示範分流，**沒有呼叫真正的決策模型，也沒有產生畫面**。
- 官方說明套件內容可能在任何版本改變或移除，請固定版本。
- 決策模型只能挑選事先定義好的版型。全新的需求仍要靠 LLM。
- 12 倍是輸入 Token 的差距，不等於總成本降低 12 倍。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：先問學員「你想看 300 字的訂單說明，還是一張卡片？」再播放邊打字邊出現會議卡片的示範。對主管可以強調成本和一致性；對工程師則聚焦在**信心門檻與退回機制**，這是任何分類器上線都需要的設計。

## 和其他教材的關係

**去重評估**：保留（互補）。[#06](./06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md) 在裝置上做決策，[#12](./12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) 用分類器挑選模型。本篇把相同概念用在**畫面**上。其他 M4 教材處理代理和代理、代理和工具之間的溝通，本篇處理代理和**使用者**。

## 討論題

**Podcast / 影片討論題**：
1. 「決策模型管結構，LLM 管內容」還能用在哪些地方？
2. 哪些審核表單適合加入語意檢查？哪些情況一定要由人決定？
3. 固定版型帶來一致性，也限制了彈性。你的產品比較需要哪一個？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 決策模型會產生目錄裡沒有的元件嗎？</summary>

不會。它只能從列出的選項中挑選。

</details>

<details>
<summary>2. 機率低於門檻時會怎樣？</summary>

退回原本的做法：由 LLM 產生畫面，或維持純文字。

</details>

<details>
<summary>3. 已經上線的文字代理，不想改提示詞，該用哪一個？</summary>

`ProseSurfaceUpgrader`。它在回覆完成後才判斷要不要加上卡片。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/using-decision-models-with-a2ui/)；版本限制與程式介面參考 [A2UI 決策模型指南](https://a2ui.org/guides/decision-models/)與[快速入門](https://a2ui.org/quickstart/decision-models/)。
- **查證日期**：2026-12-28。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：分流程式、練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #33 Antigravity × Gemini 4 Neon：從規劃到發布技能](./33_M3_2026-11-24_antigravity-gemini-4-neon.md)

[📚 返回課程總索引](./README.md)
