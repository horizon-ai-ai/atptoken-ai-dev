# 建立團隊並設定預算上限

> Source: https://atptoken.ai/zh-tw/docs/cb-budget-caps/

把點數從組織撥到工作區，再撥到專案（project），每個團隊就有自己的花費上限。專案從分配到的額度扣點，用完後會拒絕新的請求，直到你再撥點數給它。

## 1. 建立團隊組織

首次登入時（或從組織切換器）建立一個**團隊組織**。它和個人組織不同，可以邀請成員並指派角色。步驟請參考[設定組織](https://atptoken.ai/zh-tw/docs/console-setup.md)。

## 2. 建立工作區與專案

在「資源」建一個工作區，把相關工作分在一起，再在裡面建專案。接著選專案**允許的模型**，它的金鑰只能呼叫這些模型。詳見[工作區與專案](https://atptoken.ai/zh-tw/docs/resources.md)。

## 3. 撥預算（上限）

點數一層一層往下撥：組織 → 工作區 → 專案。撥一筆固定額度給專案，專案就從這筆額度扣點。扣款在每筆請求完成後才結算，所以最後幾筆請求可能讓它超出分配額；這時專案會標示為**已超支**，並拒絕新的請求，直到你再撥點數給它。詳見[點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)。

## 4. 邀請成員並指派角色

邀請同事，在工作區或專案層級指派擁有者、管理員或成員。成員只能使用自己有權限的部分；點數怎麼分配，由擁有者和管理員決定。詳見[團隊與角色](https://atptoken.ai/zh-tw/docs/team.md)。

## 5. 隨時看用了多少

用量頁的「點數分配」表列出每個工作區和專案的可用、已收到與已用點數，專案快用完時就看得出來。詳見[追蹤點數花在哪裡](https://atptoken.ai/zh-tw/docs/spend.md)。

> **團隊額度來自分配，不是錢包**
>
> 在團隊組織裡，金鑰花的是組織分配到的點數，不是個人錢包裡的點數。儲值會先進你的個人帳戶，你再到「資源」撥給組織，做法請參考[儲值與錢包](https://atptoken.ai/zh-tw/docs/topup.md)。

為什麼用分配額當預算，請參考 [AI API 花費上限比較](https://atptoken.ai/zh-tw/blog/ai-spending-caps-that-work/)。

## 下一步

- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md) — 可用、已收到、已分配與已用各代表什麼。
- [團隊與角色](https://atptoken.ai/zh-tw/docs/team.md) — 擁有者、管理員與成員各能做什麼。
- [追蹤點數花在哪裡](https://atptoken.ai/zh-tw/docs/spend.md) — 每個工作區和專案收到多少、用了多少。
