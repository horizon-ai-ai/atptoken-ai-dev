# Shadow AI（影子 AI）是什麼：五個例子、風險和處理方法

> 來源: https://atptoken.ai/zh-tw/blog/shadow-ai-governed-control-plane/
> 發表於: 2026-09-02 · 作者: Hung Chien (技術商務經理)

員工沒經過 IT 核准就使用的 AI 工具、帳號或 API 金鑰，就是 Shadow AI（影子 AI）。IBM 2025 年的研究裡，每五家企業就有一家表示曾因此外洩資料。查報帳、SSO、DNS 紀錄和機密掃描，就能把它找出來。

## 重點摘要

- Shadow AI 是員工沒經過 IT 核准、也沒有 IT 監督就使用的 AI 工具、帳號或 API 金鑰。IBM 2025 年的資料外洩研究裡，每五家企業就有一家表示，資料曾因 Shadow AI 外洩。
- 常見的有個人聊天機器人帳號、刷公司卡的個人 API 金鑰、沒審查就開啟的 SaaS AI 功能、瀏覽器擴充功能，以及未核准的程式 Agent。查報帳資料、SSO 紀錄、DNS 紀錄，再做機密掃描，大部分都找得出來。
- 全面禁止只會讓大家轉到你看不到的地方用。比較有效的是讓公司核准的工具更快拿到手：幾分鐘內就發出專案金鑰，附模型允許清單、小額沙盒預算與逐筆請求紀錄。

依照 [IBM 的定義](https://www.ibm.com/think/topics/shadow-ai)，Shadow AI（影子 AI）是指員工使用 AI 工具或應用程式，卻沒有經過 IT 部門正式核准，也不在 IT 監督之下。例如有人把客戶合約貼進個人的 ChatGPT 帳號，或用個人 API 金鑰每晚跑一支腳本，費用刷公司卡。光靠禁止，通常只會讓大家轉到你看不到的地方用。先把它找出來，再提供一樣快就能拿到的公司工具，效果比較好。

## Shadow AI 有哪幾種

| 類型 | 哪些資料會傳出公司 | 誰付錢 | 最先從哪裡發現 |
|---|---|---|---|
| 個人聊天機器人帳號 | 貼上的文字與上傳的檔案 | 員工自付或報帳 | DNS 紀錄、瀏覽器遙測 |
| 腳本裡的個人 API 金鑰 | 腳本送出的任何內容 | 公司卡，事後報帳 | 報帳資料 |
| 未經審查就開啟的 SaaS AI 功能 | 原本就在該 SaaS 裡的資料 | 包在 SaaS 帳單裡 | 供應商管理後台、續約時 |
| AI 瀏覽器擴充功能 | 它能讀到的頁面內容 | 通常免費 | 端點清冊、OAuth 授權 |
| 未核准的程式 Agent | 原始碼與上下文裡的機密 | 個人金鑰或訂閱 | 機密掃描、對外連線紀錄 |

Shadow AI 也是一種 Shadow IT。差別在於每送出一次提示詞，就是把資料傳出去一次，而 API 用量又按 token 計費。一支沒人審過的腳本，可能同一週就冒出兩個問題：傳出去了哪些資料，又花了多少錢。

## Shadow AI 有多普遍：IBM 與 Verizon 數據

[IBM 2025 年資料外洩成本報告](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)（2025 年 7 月發布）指出：

- 每五家企業就有一家表示，資料曾因 Shadow AI 外洩。
- Shadow AI 用得多的企業，外洩成本比用得少或沒有的企業平均高出 67 萬美元。
- 13% 的企業表示 AI 模型或應用程式曾遭入侵，其中 97% 沒有做好 AI 的存取控管。
- 只有 37% 的企業有管理 AI 或偵測 Shadow AI 的政策。

[Verizon 2026 年資料外洩調查報告（DBIR）執行摘要](https://www.verizon.com/business/resources/executivebriefs/2026-dbir-executive-summary.pdf)補充了員工怎麼用、用什麼帳號：45% 的員工經常在公司裝置上使用 AI，前一年是 15%；67% 的使用者在公司裝置上用非公司帳號存取 AI 服務。

67% 這個數字和離職流程直接相關。公司的 SSO 管不到個人帳號，停用員工的 SSO 登入，那個帳號照樣能用。

## Shadow AI 的五個例子

### 1. 用個人 ChatGPT 或 Claude 帳號處理公司資料

財務分析師把董事會備忘錄草稿貼進個人聊天機器人帳號，請它幫忙潤稿。這份資料之後怎麼處理，都照他自己註冊的方案條款走，資安團隊完全不知道。

### 2. 腳本裡的個人 API 金鑰，刷公司卡

業務營運分析師寫了一支腳本，每晚用 GPT-5.5 摘要 2,000 份通話逐字稿。每份 6,000 個輸入 token、800 個輸出 token，合計 1,200 萬輸入 token（60 美元）與 160 萬輸出 token（48 美元）。這是照 ATP Token 公開價格表上 [gpt-5.5](https://atptoken.ai/zh-tw/models/gpt-5.5/) 的價格算的：每 100 萬 token 輸入 5 美元、輸出 30 美元。一晚約 108 美元，30 天約 3,240 美元，用「軟體」名目報帳，沒有任何上限。

### 3. 已核准的 SaaS 多開了 AI 功能

CRM 或客服系統推出 AI 助理，某位工作區管理員就把它開了。公司幾年前審查這家供應商時只看過資料儲存，新功能卻把同樣的資料送到模型供應商，適用的條款沒有人重新讀過。

### 4. 瀏覽器擴充功能

一個「AI 幫你摘要這一頁」的擴充功能，需要讀取員工開啟的每一個頁面，包括內部管理後台與人資系統。因為免費，它從來不會出現在採購流程裡。

### 5. 未核准的程式 Agent

外包工程師用個人金鑰跑程式 Agent，處理公司的 monorepo。Agent 把 `.env` 檔讀進上下文，而且金鑰是外包工程師自己的，合約結束後照樣能用。

## Shadow AI 的風險

### 資料

員工貼進去的內容和上傳的檔案，沒有先分級就傳到公司外面。資料留多久、會不會拿去訓練，看的是員工個人方案的條款，法務沒有審過。

### 費用

Token 費用刷在個人卡上，沒有上限，也沒有負責人。財務只看到一筆筆小額報帳，要等有人把一季的單據加起來，才知道總數。

### 離職

金鑰與帳號綁在個人身上，人走了還是能用。外包工程師離職後，能撤銷那把個人金鑰的只有他自己。

### 稽核

客戶的資安問卷問到「哪些 AI 供應商處理我們的資料」時，你需要一份供應商清單與請求紀錄。員工私下用掉的部分，你拿不出任何紀錄。

## 怎麼偵測 Shadow AI

下面四種資料，用哪一家的服務都查得到，多數公司手上就有。

1. 報帳與信用卡帳單。搜尋過去 12 個月 AI 供應商與 AI SaaS 工具的商家名稱。同一位員工每月固定的小額扣款，通常代表有個人 API 金鑰在正式環境裡跑。
2. SSO 與 OAuth 授權紀錄。列出使用者透過「以某帳號登入」授權過的第三方應用程式，篩出不在核准清單上的 AI 工具與擴充功能。
3. 對外連線與 DNS 紀錄。看看有沒有伺服器或 CI runner 連到它們不該呼叫的 AI 供應商 API 網域，以及筆電上像是腳本在跑的流量。
4. 機密掃描。用你的機密掃描工具掃程式碼庫、CI 變數與 notebook，找 AI 供應商金鑰的格式。每找到一把，就要輪替那把金鑰，並讓那支程式改用公司發的金鑰。

掃到的結果，當成遷移清單來用就好。一旦有人因此受罰，下次掃到的會變少，實際用量卻不會。

## 怎麼把 Shadow AI 納入管控

員工自己註冊、綁卡、複製金鑰，大約五分鐘。公司的申請流程要接近這個速度，否則大家還是會自己來。公司這邊要準備四樣東西：

- 幾分鐘內就能拿到專案金鑰，每加一個新模型不必開一張採購單。
- 每個專案一份模型允許清單，權限設定一次，之後每次呼叫都會檢查。
- 一筆小額沙盒預算，就算腳本失控，也不會變成嚇人的帳單。
- 逐筆請求紀錄，看得出每次呼叫來自哪個專案、哪把金鑰，用的是哪個模型。

## 六個步驟，把個人金鑰換成專案金鑰

ATP Token 讓每個團隊用一把專案金鑰，透過 OpenAI、Anthropic 與 Gemini SDK 使用 100+ 個模型，上述控管都在閘道層執行。

### 步驟 1：建立團隊組織與沙盒工作區

建立團隊組織，才能邀請成員與指派角色；接著在正式工作區旁邊新增一個實驗用工作區。步驟請參考[設定組織](https://atptoken.ai/zh-tw/docs/console-setup)。

### 步驟 2：每個團隊建一個專案並選擇允許的模型

在「資源」頁建立專案，選擇允許的模型（至少一個）。呼叫清單以外的模型，會在送到任何供應商之前就回傳 `403`，流程見[運作方式](https://atptoken.ai/zh-tw/docs/how-it-works)。想先比較模型的人，可以在寫程式之前先到主控台的 Studio 試用。

### 步驟 3：分配一筆小額預算

例如分配 2,000 點（20 美元，1 點 = 0.01 美元）給沙盒專案。專案用多少，就從這筆額度扣多少，餘額用完時請求會回傳 `402`。扣款要等請求完成才結算，最後幾筆可能會讓專案超出額度。操作步驟請參考[建立團隊並設定預算上限](https://atptoken.ai/zh-tw/docs/cb-budget-caps)，額度怎麼抓可參考 [AI API 花費上限比較](https://atptoken.ai/zh-tw/blog/ai-spending-caps-that-work)。

### 步驟 4：發一把專案金鑰，換掉腳本裡的個人金鑰

金鑰以 `atp-` 開頭，只顯示一次。以例子 2 的逐字稿腳本來說，要改的只有 base URL 與金鑰：

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.atptoken.ai/v1",
    api_key=os.environ["ATP_API_KEY"],  # 專案金鑰
)
```

例子 5 的程式 Agent，用環境變數把 Claude Code 指向閘道就好，詳見[在 ATP 上跑 Claude Code](https://atptoken.ai/zh-tw/docs/cb-claude-code)：

```bash
export ANTHROPIC_BASE_URL="https://api.atptoken.ai"
export ANTHROPIC_AUTH_TOKEN="atp-..."
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="claude-sonnet-4-6"
```

模型 ID 必須在專案的允許清單上，例如 [Claude Sonnet 4.6](https://atptoken.ai/zh-tw/models/claude-sonnet-4-6/)。

### 步驟 5：用正確的角色加入成員

在工作區或專案層級以成員身分邀請同事，他們可以用預算，但不能調動；管理員負責管理金鑰與撥點數（[團隊與角色](https://atptoken.ai/zh-tw/docs/team)）。

### 步驟 6：檢視用量，離職時撤銷金鑰

用量頁依模型與金鑰拆分點數與 token。請求紀錄逐筆列出時間、範圍、模型、狀態、請求 ID 與 token 數，保留 7 天，供除錯用。活動紀錄則記下登入、邀請與額度變更（[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring)）。有人離職時，在 API 金鑰頁撤銷他的專案金鑰：撤銷後立即失效，並留在清冊中供稽核（[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys)）。

ATP 只看得到經過它的流量。聊天機器人帳號、擴充功能與 SaaS 功能仍要靠上面的方法找；找到的腳本與 Agent，則可以照[快速開始](https://atptoken.ai/zh-tw/docs/quickstart)改用專案金鑰。

## 延伸閱讀

- [一個專案一把金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)
- [模型目錄裡有的模型，為什麼呼叫還是回 403](https://atptoken.ai/zh-tw/blog/model-catalog-vs-access-control)
- [AI 治理清單](https://atptoken.ai/zh-tw/blog/ai-governance-checklist)

## 常見問題

### 什麼是 Shadow AI？

Shadow AI（影子 AI）是員工沒經過 IT 部門核准、也沒有 IT 監督就使用的 AI 工具、應用程式、帳號或 API 金鑰。典型的例子是用個人 ChatGPT 或 Claude 帳號處理公司資料，或在公司腳本裡放個人 API 金鑰。

### Shadow AI 有哪些例子？

常見的是用個人聊天機器人帳號摘要客戶文件，或在腳本裡放個人 API 金鑰、費用刷公司卡。已核准的 SaaS 工具沒審查就開啟 AI 功能、安裝 AI 瀏覽器擴充功能、使用不在核准清單上的程式 Agent，也都算。

### Shadow AI 有什麼風險？

主要風險是公司資料送進一個服務，條款卻沒有人審過；費用刷在沒有上限的個人卡上；人離職了還能繼續存取；稽核時也拿不出任何紀錄。IBM 2025 年資料外洩成本報告指出，Shadow AI 用得多的企業，外洩成本平均多出 67 萬美元。

### 怎麼偵測 Shadow AI？

先查手上就有的四種資料：報帳與信用卡帳單、SSO 與 OAuth 授權紀錄、連到 AI 供應商網域的對外連線與 DNS 紀錄，還有程式碼庫與 CI 變數的機密掃描結果。

### 禁止 AI 工具能阻止 Shadow AI 嗎？

通常不能。大家會把工作移到個人裝置與帳號上，你的紀錄裡反而看不到。要減少 Shadow AI，公司給的工具得和員工自己申請的一樣快拿到，而且內建預算與紀錄。

---

Tags: Shadow AI, AI 治理, ATP
