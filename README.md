# seven-questions

**繁體中文** | [English](README.en.md)

![一個神秘的黑盒子，七個小孔分別通往 What、Why、How、Without、When、Trade-off、What if 七個角度](assets/intro.png)

一個給 Claude Code 與 Codex 用的 skill：用「七問」格式解釋技術概念、漏洞、設定或架構決策。

目的是練習「能判斷、能推導」的理解，而不只是記住定義。每一問對應一種能力：

| 問題 | 訓練的能力 |
|---|---|
| What：它是什麼？ | 定義與概念 |
| Why：為什麼需要它？ | 理解問題背景 |
| How：它如何運作？ | 底層原理 |
| Without：沒有它會怎樣？ | 理解存在價值 |
| When：什麼情境該使用？ | 技術判斷 |
| Trade-off：有什麼代價與限制？ | 架構思維 |
| What if：改變某個條件會怎樣？ | 邏輯推導 |

## 它會怎麼回答

- 七個小標都有，順序固定。
- 有證據才下結論；沒讀過、沒實測的標「待確認」或「這是推論」，不為了湊滿格式而猜。
- 版本行為、設定預設值、安全公告這類會變動或容易記錯的事實，環境有搜尋或讀文件的工具時會先對照官方來源，並寫出來源與查閱日期；沒有工具或查不到時標「未查證」。穩定的基礎概念不必每次查。
- 每一項講具體後果，不用「更安全」「更有效率」這類空話。
- 盡量連到你實際的專案或環境，而不是只給通用說明。
- 結尾說明哪些是推論、哪些需要你自己確認。

## 安裝

把 `seven-questions/` 資料夾（內含 `SKILL.md`）複製到你使用的工具的 skills 目錄：

| 工具 | macOS / Linux | Windows |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `C:\Users\<你的使用者名稱>\.claude\skills\` |
| Codex | `~/.agents/skills/` | `C:\Users\<你的使用者名稱>\.agents\skills\` |

複製後應該是 `<skills 目錄>/seven-questions/SKILL.md`。Codex 偵測得到新增的 skill，沒出現的話重開 Codex；Claude Code 則重開一個對話。

`SKILL.md` 只用到 `name` 與 `description` 兩個欄位，兩個工具的格式相同。

Codex 的 skills 位置依官方文件（[Build skills](https://developers.openai.com/codex/skills)）是 `$HOME/.agents/skills`。我在自己的機器（Codex CLI 0.179.0）上實測，`~/.codex/skills/` 也會被載入，但文件沒有列出這個位置。

## 使用

- Claude Code：輸入 `/seven-questions`，再接你想了解的主題。
- Codex：輸入 `$seven-questions` 加上主題；也可以執行 `/skills` 從清單選。Codex CLI 0.176.0 起，初始的 skill 清單預設只含名稱與位置、不含描述，所以建議明確用 `$seven-questions` 呼叫，不要期待它只靠描述自動觸發。
- 或直接說：「用七問解釋 CORS 預檢請求」「幫我用七問講 CSP」。

不適合用在：純操作結果的回報（建置成功、commit 訊息）、只要單一指令的快速問答、你明確要求簡短回答時。

## 範例

見 [examples/cors-preflight.md](examples/cors-preflight.md)。這份範例對照過 MDN（查閱日期 2026-12-22），能對應到的地方標「MDN」，沒對上的標「未查證」或「推論」，也沒有實測任何伺服器。

## 參考

這組七個問題（What / Why / How / Without / When / Trade-off / What if）設計時參考了下列方法：

- 5W2H（七何分析法）：Why、What、Where、When、Who、How、How much，用在問題分析與任務規劃。
- 蘇格拉底式提問與 Bloom 認知分類：用提問推進理解層次。
- 反事實思考（「如果……會怎樣」）：對應 What if 這一問。

七個問題的組合與用法是本專案自行整理的，不是上述任何一種方法的原樣套用。

介紹圖使用 [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 的風格（MIT）。

## 授權

[MIT](LICENSE)
