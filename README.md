# seven-questions

[English](README.en.md)

一個給 Claude Code 用的 skill：用「七問」格式解釋技術概念、漏洞、設定或架構決策。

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
- 每一項講具體後果，不用「更安全」「更有效率」這類空話。
- 盡量連到你實際的專案或環境，而不是只給通用說明。
- 結尾說明哪些是推論、哪些需要你自己確認。

## 安裝

把 `seven-questions/` 資料夾（內含 `SKILL.md`）複製到 Claude Code 的 skills 目錄：

- macOS / Linux：`~/.claude/skills/`
- Windows：`C:\Users\<你的使用者名稱>\.claude\skills\`

複製後應該是 `~/.claude/skills/seven-questions/SKILL.md`。

## 使用

- 輸入 `/seven-questions`，再接你想了解的主題。
- 或直接說：「用七問解釋 CORS 預檢請求」「幫我用七問講 CSP」。

不適合用在：純操作結果的回報（建置成功、commit 訊息）、只要單一指令的快速問答、你明確要求簡短回答時。

## 範例

見 [examples/cors-preflight.md](examples/cors-preflight.md)。這份範例是為了展示格式而寫，**內容沒有逐項對照官方文件查證**，實際使用前請自行確認。

## 關於「七問」的來源

目前沒有找到這組七個問題（What / Why / How / Without / When / Trade-off / What if）的原始出處。它和下列方法有相似處，但**不是同一套，也不是它們的衍生**：

- 5W2H（七何分析法）：Why、What、Where、When、Who、How、How much，用在問題分析與任務規劃。
- 蘇格拉底式提問與 Bloom 認知分類：用提問推進理解層次。
- 反事實思考（「如果……會怎樣」）：對應 What if 這一問。

如果你知道確切來源，歡迎開 issue 補上。

## 授權

[MIT](LICENSE)
