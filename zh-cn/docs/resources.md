# 工作区与项目

> Source: https://atptoken.ai/zh-cn/docs/resources/

在控制台的“资源”页创建工作区和项目（project），设置每个项目能用的模型，并把点数从组织分配到工作区和项目。

## 1. 创建工作区

工作区用来归类多个项目，它的点数可以再分配给下面的项目。可以按产品或环境划分，各用一个工作区。

## 2. 创建项目并选择可用模型

在工作区里创建项目，并选择**可用模型**（至少选一个）。项目下的每把密钥都只能调用这些模型。模型权限在项目上设置，不在密钥上设置。

## 3. 分配点数

点数按层级分配：组织 → 工作区 → 项目。给项目分配点数后，项目的密钥才有额度可用。相关名词的说明见[点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)。

## 看分配如何运作

拖动滑块，看分配给项目的点数怎么决定密钥能不能继续调用。

**谁能花多少** — _示意_

- 组织 Northwind — 10,000 点
  - 工作区 Product — 收到 4,000 点
    - 项目 support-bot — 已分配 1,200 点；模型：claude-sonnet-5, gpt-5.5
      - 密钥 support-bot-prod
      - 密钥 support-bot-staging
    - 项目 web-app — 已分配 1,500 点；模型：gpt-5.5, deepseek-v4-flash
      - 密钥 web-app-prod
  - 工作区 Media lab — 收到 2,500 点
    - 项目 video-lab — 已分配 2,500 点；模型：seedance-2-0
      - 密钥 video-lab-render

- **组织**：持有你充值的点数，再分配给工作区。
- **工作区**：把项目归为一组，持有可以再分配给项目的点数，总数不会超过它收到的。
- **项目**：有自己的点数预算与可用模型；项目里每一把密钥只能调用这些模型。
- **密钥**：只属于一个项目，从该项目的余额扣点。

## 下一步

- [管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md) — 在刚分配好点数的项目里创建密钥。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 可用、已收到、已分配与已用各代表什么。
- [团队与角色](https://atptoken.ai/zh-cn/docs/team.md) — 按工作区或项目给成员分配权限。
