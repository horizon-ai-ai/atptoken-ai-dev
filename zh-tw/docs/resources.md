# 工作區與專案

> Source: https://atptoken.ai/zh-tw/docs/resources/

建立工作區、專案（project），還有在它們之間撥點數，都在主控台的「資源」頁操作。

## 1. 建立工作區

工作區用來把相關的專案放在一起，也有自己的點數，可以再撥給底下的專案。可以一個產品或一個環境開一個工作區。

## 2. 建立專案並挑選允許的模型

在工作區裡建立專案，並選擇**允許的模型**（至少選一個）。專案底下的每一把金鑰都只能呼叫這些模型。模型權限設在專案，不是設在單一金鑰。

## 3. 分配點數

點數一層一層往下撥：組織 → 工作區 → 專案。撥一筆預算給專案，它底下的金鑰才有額度可花。名詞說明請看[點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)。

## 試試看點數怎麼分配

拖動滑桿，看專案分到的點數變多變少時，底下的金鑰還能不能用。

**誰能花多少** — _示意_

- 組織 Northwind — 10,000 點數
  - 工作區 Product — 收到 4,000 點數
    - 專案 support-bot — 已撥 1,200 點數；模型：claude-sonnet-5, gpt-5.5
      - 金鑰 support-bot-prod
      - 金鑰 support-bot-staging
    - 專案 web-app — 已撥 1,500 點數；模型：gpt-5.5, deepseek-v4-flash
      - 金鑰 web-app-prod
  - 工作區 Media lab — 收到 2,500 點數
    - 專案 video-lab — 已撥 2,500 點數；模型：seedance-2-0
      - 金鑰 video-lab-render

- **組織**：持有你儲值的點數，往下撥給工作區。
- **工作區**：把專案分成一組，持有可以再撥給專案的點數，總數不會超過它收到的。
- **專案**：有自己的點數預算與允許模型；專案裡每一把金鑰只能呼叫這些模型。
- **金鑰**：只屬於一個專案，從該專案的餘額扣點。

## 下一步

- [管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md) — 從剛撥好點數的專案建立金鑰。
- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md) — 可用、已收到、已分配與已用各代表什麼。
- [團隊與角色](https://atptoken.ai/zh-tw/docs/team.md) — 在工作區或專案層級給成員權限。
