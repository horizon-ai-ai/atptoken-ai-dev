# 提示詞生成模型

> Source: https://atptoken.ai/zh-tw/docs/prompt-models/

`POST /omni/media/v1/prompts/generations/tasks`

提示詞模型把一段簡短的場景或動作描述，轉成可以餵給圖像或影片模型的 prompt。它們是非同步的：建立任務（`prm_…`）、輪詢到狀態終止，再讀 `generated_prompt`。

## 模型

| 模型 ID | 輸入 | 備註 |
| --- | --- | --- |
| `zimage-1.0-pro-prompt` | `input.payload.text` | 只有文字。 |
| `berry-0.2-pro-prompt` | `input.payload.text` + `input.payload.image` | `image` 必填：公開的 HTTPS 首幀網址。 |

## 計費

每個**成功交付**的任務計一次呼叫；失敗的任務不計費。費率見[價格頁](https://atptoken.ai/zh-tw/pricing/)。

## 請求

```
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" -H "Content-Type: application/json" \
  -d '{ "model": "zimage-1.0-pro-prompt", "input": { "payload": { "text": "a cat leaps onto a windowsill at dusk" } } }'
```

狀態、輪詢、錯誤與完整請求格式見[提示詞生成](https://atptoken.ai/zh-tw/docs/prompt/)。

## 下一步

- [提示詞生成](https://atptoken.ai/zh-tw/docs/prompt/) — 建立、輪詢與錯誤。
- [媒體模型](https://atptoken.ai/zh-tw/docs/media/) — 各媒體介面的比較。
