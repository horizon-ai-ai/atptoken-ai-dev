# 供應商路由與備援

> Source: https://atptoken.ai/zh-tw/docs/provider-routing/

平台上每個模型背後都有一家或多家供應商。你只要呼叫模型 ID，Gateway 會替這筆請求選一家供應商；某一家不穩時，可以改用另一家，模型就能繼續用。

## 一個模型 ID，背後有多家供應商

每個模型有哪些供應商、先後順序怎麼排，都在平台端設定，不是在每筆請求裡指定。程式只要寫模型 ID（從專案的完整清單 `GET /v1/project/models` 查，詳見[列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md)），由哪一家供應商處理交給 Gateway 決定。每次請求用的供應商可能不同，你的程式不用改。

清單上的模型也可能暫時沒有供應商可用，這時請求會回下表的錯誤。

## 自動備援（fallback）行為

當某家供應商失敗或逾時，Gateway 會換到這個模型下一家可用的供應商。過程中你可能會看到這些狀態碼：

| 狀態碼 | 意義 |
|---|---|
| `502` | 供應商連線失敗或逾時。可安全重試。 |
| `503` | 這個模型的供應商此刻都無法處理請求。請照 `Retry-After` 等 60 秒再試。訊息是 `no providers configured for this model` 就不用重試：檢查端點有沒有用對，或換一個模型。 |
| `429` | 供應商的速率限制或配額到了，或某家供應商被暫時停用。有帶 `Retry-After` 就照它的秒數等。 |

完整清單見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)。每個 API 回應都帶 `x-request-id` header，路由出問題時，把它一起附給支援團隊，追查只能靠這個 ID。你自己在請求裡帶的不會被採用。

> **不對外公開的設定**
>
> 供應商的挑選順序、多久檢查一次、什麼情況會暫停使用，都不公開。可以依據的是：每個模型有一家或多家供應商、會自動備援，以及上表的狀態碼。

## 下一步

- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 完整的狀態碼清單，包含 `502`、`503` 與 `429`。
- [列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md) — 列出請求裡可以填的模型 ID。
- [運作方式](https://atptoken.ai/zh-tw/docs/how-it-works.md) — 一個請求會經過哪些步驟：驗證、模型授權、路由與計費。
