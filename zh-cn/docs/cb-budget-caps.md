# 创建带预算上限的团队

> Source: https://atptoken.ai/zh-cn/docs/cb-budget-caps/

把点数从组织分配到工作区，再分配到项目（project），每个团队就有自己的消费上限。每次请求都从项目分到的额度里扣点，用完后新的请求会被拒绝，直到你再给它分配点数。

## 1. 创建团队组织

首次登录时（或从组织切换器）创建一个**团队组织**。它和个人组织不同，可以邀请成员并分配角色。见[设置组织](https://atptoken.ai/zh-cn/docs/console-setup.md)。

## 2. 创建工作区与项目

在“资源”创建一个工作区，把相关的工作放在一起，再在里面创建项目。接着设置项目的**可用模型**，项目密钥只能调用这些模型。见[工作区与项目](https://atptoken.ai/zh-cn/docs/resources.md)。

## 3. 分配预算（上限）

点数逐层分配：组织 → 工作区 → 项目。给项目分配一笔固定额度，之后每次请求都从这笔额度里扣点。扣款在请求完成后才结算，所以最后几次请求可能超出分配额；这时项目会标为**已超支**，新的请求会被拒绝，直到你再给它分配点数。见[点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)。

## 4. 添加成员并分配角色

邀请同事，在工作区或项目层级分配所有者（Owner）、管理员（Admin）或成员（Member）角色。成员只能使用自己有权限的资源；点数怎么分配，由所有者和管理员管理。见[团队与角色](https://atptoken.ai/zh-cn/docs/team.md)。

## 5. 查看消耗

用量页的“点数分配”表列出每个工作区和项目的可用、已收到和已用点数，项目快用完时可以提前发现。见[追踪消耗](https://atptoken.ai/zh-cn/docs/spend.md)。

> **团队额度来自分配，不是钱包**
>
> 在团队组织里，密钥花的是组织分配到的点数，不是个人钱包里的点数。充值会先进你的个人账户，你再到“资源”分配给组织。见[充值与钱包](https://atptoken.ai/zh-cn/docs/topup.md)。

为什么用分配额度当预算，见[大模型 API 消费上限对比](https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work/)。

## 下一步

- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 可用、已收到、已分配与已用各代表什么。
- [团队与角色](https://atptoken.ai/zh-cn/docs/team.md) — 所有者、管理员与成员各能做什么。
- [追踪消耗](https://atptoken.ai/zh-cn/docs/spend.md) — 查看每个工作区和项目收到多少、用了多少。
