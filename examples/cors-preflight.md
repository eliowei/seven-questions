# 範例：用七問解釋 CORS 預檢請求（preflight）

> 查閱日期：2026-12-22。主要依據兩份 MDN 文件：
> - [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
> - [Access-Control-Max-Age](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Max-Age)（MDN 標示最後修改 2025-11-21）
>
> 能對應到 MDN 的地方有標註；MDN 沒寫、或我沒有逐字對上的，標「未查證」。這份範例沒有實測任何伺服器。

## What：它是什麼？

**CORS（跨來源資源共用）** 是以 HTTP 標頭為基礎的機制：伺服器用標頭聲明，允許哪些其他來源（網域、協定或埠不同）的網頁，讓瀏覽器放行對它的資源讀取。（MDN）

**預檢請求（preflight）** 是瀏覽器在送出某些跨來源請求之前，先自動對伺服器發的一個 `OPTIONS` 請求，確認伺服器接受之後要用的方法與標頭，再送出真正的請求。（MDN）

## Why：為什麼需要它？

- 瀏覽器預設遵循同源政策：網頁用 `fetch()` 或 `XMLHttpRequest` 只能請求自己的來源，除非對方回應帶有正確的 CORS 標頭。（MDN）
- 前後端分離很常見（前端 `app.example.com`、API `api.example.com`），所以需要讓伺服器**主動開放**的方式。
- 為什麼有些請求要預檢、有些不用：MDN 的說明是，HTML 表單（早於跨站 `fetch()`）本來就能向任何來源送出某些請求，所以伺服器作者本來就必須防範 CSRF；這類「長得像表單送出」的請求不需預檢。會對伺服器資料造成副作用的其他請求（`GET` 以外的方法，或帶特定 MIME 類型的 `POST`），規格要求瀏覽器先預檢，等伺服器「同意」才送出。（MDN）

## How：它如何運作？

MDN 的流程，用 `POST` 加自訂標頭 `X-PINGOTHER` 為例：

1. 網頁送出的請求不符合「簡單請求」條件，所以被預檢。
2. 瀏覽器先送 `OPTIONS`，並帶：
   - `Origin`
   - `Access-Control-Request-Method`：實際請求會用的方法
   - `Access-Control-Request-Headers`：實際請求會帶的自訂標頭
3. 伺服器回應 `Access-Control-Allow-Origin`、`Access-Control-Allow-Methods`、`Access-Control-Allow-Headers`，以及可選的 `Access-Control-Max-Age`（這個答覆可快取多久）。
4. 預檢通過後，才送出真正的請求。
5. **預檢請求絕不帶憑證**（cookie、HTTP 認證）；若實際請求要帶憑證，預檢的**回應**必須有 `Access-Control-Allow-Credentials: true`。（MDN）

「簡單請求」要同時滿足：方法是 `GET`、`HEAD`、`POST` 其中之一；手動設定的標頭只限安全清單（`Accept`、`Accept-Language`、`Content-Language`、`Content-Type`、單一範圍的 `Range`）；`Content-Type` 只能是 `application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain`；以及其他條件（例如沒有對 `XMLHttpRequest.upload` 註冊監聽、沒有用 `ReadableStream`）。（MDN）

預檢不通過時，真正的請求就不會送出，這一句 MDN 沒有逐字這樣寫；它的描述是預檢用來「判斷實際請求是否安全可送」。（未查證，屬推論）

## Without：沒有它會怎樣？

- 沒有預檢機制：會有副作用的跨來源請求（例如 `DELETE`、帶 `Authorization` 的請求）會直接送到伺服器，伺服器沒有機會在請求送出前表態拒絕。預檢就是把「是否接受」的決定放在實際請求之前。（依 MDN 對預檢目的的說明推論）
- 完全沒有 CORS：因為同源政策，前後端分離的網站只能靠同源部署或代理。（推論）

要注意：**簡單請求不會預檢**，會直接送出，伺服器仍然要自己防 CSRF；CORS 的 `Access-Control-Allow-Origin` 控制的是網頁能不能讀到回應，不是請求有沒有送到。（MDN）

## When：什麼情境該用？

- 需要處理 CORS：前端與 API 來源不同，例如 `localhost:3000` 呼叫 `localhost:8080`，或不同子網域。
- 不需要：前端與 API 同源；或用同源的代理轉發，瀏覽器看到的是同源請求。（推論，MDN 此頁沒有討論代理）
- 伺服器端：只列出實際需要的來源、方法與標頭。若動態依請求來源回傳單一來源，MDN 建議同時加上 `Vary: Origin`。（MDN）

## Trade-off：有什麼代價與限制？

- **多一次往返。** 可用 `Access-Control-Max-Age` 讓瀏覽器快取預檢結果，預設只有 5 秒；瀏覽器各有上限：Firefox 24 小時、Chromium v76 起 2 小時（v76 之前 10 分鐘）。（MDN）
- **預檢不能自動跟隨跨來源重新導向。** 部分瀏覽器遇到預檢後的重新導向會報錯；如果預檢是因為 `Authorization` 標頭而觸發，MDN 說沒有辦法繞過，只能改伺服器。（MDN）
- **帶憑證時不能用萬用字元。** `Access-Control-Allow-Origin`、`Allow-Headers`、`Allow-Methods`、`Expose-Headers` 都必須列出明確的值，不能是 `*`。（MDN）
- **CORS 只約束瀏覽器**，`curl` 或後端程式不受影響，所以它不是 API 的存取控制，驗證與授權仍要在伺服器做。（未查證，MDN 此頁沒有逐字這樣寫）
- 替代方案：同源部署或反向代理，完全不經過 CORS，但要維護代理這一層。

## What if：改變條件會怎樣？

| 如果…… | 結果 |
|---|---|
| `Access-Control-Allow-Origin: *`，而請求帶了 cookie | 瀏覽器會封鎖對回應的存取，並在 devtools 報 CORS 錯誤；另外，這種回應的 `Set-Cookie` 也不會設定 cookie。（MDN） |
| 要帶憑證，但 `Access-Control-Allow-Headers` 寫 `*` | 不允許，必須列出明確的標頭名稱。（MDN） |
| 前端多加了自訂標頭，伺服器的 `Allow-Headers` 沒列 | 預檢的比對不通過，預期實際請求不會送出。（推論，見 How 最後一段） |
| 把 `Content-Type` 從 `application/json` 改成 `text/plain`，且沒有其他自訂標頭，方法是 `POST` | 符合簡單請求的條件，不再預檢。若仍帶 `Authorization` 之類的自訂標頭，還是會預檢。（MDN） |
| 預檢結果要快取更久，`Max-Age` 設 `86400` | 瀏覽器仍以自己的上限為準：Chromium 2 小時、Firefox 24 小時。（MDN） |
| 預檢的回應被重新導向 | 部分瀏覽器會報錯。（MDN） |
| 伺服器把請求的 `Origin` 原樣回傳並允許帶憑證 | 等於對所有來源開放帶憑證的讀取，是常見的設定錯誤。（未查證，MDN 此頁沒有逐字這樣寫） |

## 推論與待確認

- **已對照 MDN**：CORS 的定義、簡單請求條件、預檢流程與標頭、預檢不帶憑證、萬用字元限制、`Access-Control-Max-Age` 的預設值與各瀏覽器上限。
- **推論，MDN 沒有逐字寫**：預檢失敗就不送出實際請求、同源代理可避開 CORS、CORS 不約束 `curl`、「原樣回傳 Origin」的風險。
- **沒有實測**：沒有對任何實際伺服器重現上述情境。
- **會變動**：瀏覽器的快取上限與實作細節，以你使用的瀏覽器與當下的 MDN 為準。
