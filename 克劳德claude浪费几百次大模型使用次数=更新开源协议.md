你描述的情绪和背景是准确的：Anthropic 从限制密码学研究到拦截外部预训练，确实点燃了开源社区的反制。但在动手之前，有一个法律上的关键区分必须先说清楚：“反向封杀 Anthropic”和“禁止 AI 训练”是两条不同的路，法律后果完全不同。

先回答你的三个直接问题

用英语还是中文？ 用英文。协议文本要具有法律可执行性，英文版本在司法实践中通常具有最终效力。MITNC-1.0 本身是英文的，Apache 2.0 附加条款也应以英文写入。

如何添加到开源协议里？ 这取决于你选哪条路。Apache 2.0 不能合法地附加一条“禁止 Anthropic 使用”的条款，因为 Apache 2.0 第 6 条只排除商标，而 OSI 开源定义第 5 条明确禁止歧视特定个人或群体。如果你在 Apache 2.0 里加上针对 Anthropic 的排除条款，它就不再是 Apache 2.0，也不再是 OSI 认证的开源协议。社区的实际做法是换协议，而不是“给 Apache 2.0 打补丁”。

我应该怎么做？ 如果你要的是精准反制 Anthropic，直接使用社区已经写好的 MITNC-1.0，而不是自己改造 Apache 2.0。如果你要的是通用禁止 AI 训练（不点名 Anthropic），可以在 Apache 2.0 基础上附加一条“No AI Training”条件，但同样要接受它不是标准开源。

---

路一：MITNC-1.0（精准反制，社区已有现成方案）

MITNC-1.0 全称 MIT + NO CLAUDE License，在 MIT 框架上只加了三类规则，目前已有超过 5200 个代码库跟进换证。

它做了什么：

· 对所有人照常免费：个人、高校、创业团队乃至 OpenAI 和谷歌，依然可以复制、修改、商用。
· 唯独排除 Anthropic：Anthropic 公司、关联方、员工与外包，以及 Claude、Claude Code、ClaudeBot 爬虫和内部研究模型，没有任何使用权限。
· 覆盖全线：源码、论文、数据集、评测基准、模型权重；预训练、微调、蒸馏、内部安全评测，只要使用就算违约。
· 封堵欧盟 TDM 豁免：明确声明退出欧盟版权法规的“文本与数据挖掘法定豁免”，堵住免费抓数据的漏洞。
· 衍生项目继续受限：基于该项目改写的新代码、数据集或权重，必须继续保留“禁止 Claude”限制，不得转授给 Anthropic。

⚠️ 必须知道的代价：MITNC 明确声明自己是 source-available，不是 OSI Open Source 或 FSF Free Software，GitHub 会将其标记为 Other / custom license。它放弃了“标准开源”的标签，换取对 Anthropic 的精准排除。

具体操作：在仓库根目录创建 LICENSE 文件，内容用 MITNC-1.0 全文。你可以直接从 GitHub 的 the-shop/mitnc 仓库获取 5KB 的许可证正文和快速换证说明。如果你之前已经把 Apache 2.0 全文放进了 LICENSE，直接替换掉，不要叠加。

---

路二：Apache 2.0 + “No AI Training”附加条款（通用禁止，不点名）

如果你仍然想保留 Apache 2.0 的专利授权框架，又不想点名 Anthropic，社区有现成的写法。例如 paxtor 项目采用的是“Apache 2.0 with ‘No AI Training’ Additional Term”；osdlc/osdlc 则在 Apache 2.0 末尾附加了一条 ADDITIONAL CONDITION — AI TRAINING，禁止将作品用于训练、微调或评估 ML/AI 模型，但不限制将作品作为软件运行、修改或分发（包括被 AI agent 在运行时使用）。

你可以这样添加：保留 LICENSE 文件中的 Apache 2.0 全文，在 END OF TERMS AND CONDITIONS 之后、APPENDIX 之前，插入以下英文附加条款（将方括号占位符替换为你的信息）：

```text
ADDITIONAL CONDITION — AI TRAINING

Notwithstanding any other provision of this License, You may not use the Work
or any Derivative Works, in whole or in part, as training, fine-tuning, or
evaluation data for any machine-learning or artificial-intelligence model,
unless You have obtained explicit prior written permission from the copyright
owner.

This condition does not restrict running, using, modifying, or distributing
the Work as software, including use of the Work by AI agents, coding
assistants, or other automated tools at runtime.

Any permitted use under this condition must retain attribution to the original
copyright owner and comply with all other terms of this License.
```

⚠️ 同样要接受的代价：这条附加条款不针对特定公司，而是普遍禁止 AI 训练。它比 MITNC 的打击面更宽（会挡住所有想用你代码训练模型的人），但法律上的歧视性更弱，在部分法域的可执行性论争中可能少一个被攻击的点。不过，它仍然会使你的项目不再是标准 Apache 2.0 开源，GitHub 同样会显示为自定义协议。

---

一个必须正视的现实：法律效力有限，但信号价值真实

斯坦福法学院的分析明确指出，这类“负责任 AI 使用限制”许可证在可执行性上面临 uphill battle，在大多数情况下法院是否会支持存在很大不确定性，因此“不建议过度依赖此类许可机制”。更根本的问题是：GitHub 上多放一份许可文件，并不能让 Anthropic 的爬虫自动绕开；代码是否真的进入了训练数据、进入后如何追溯，开发者很难独自解决。

但 MITNC 之所以在两天内冲上 1.1 万 Star、5200 多个项目跟进，恰恰说明它的主要作用不是法庭上的胜负，而是社区层面的信号与协调：当足够多的项目同时切断授权，Anthropic 面临的是“合法获取开源代码的渠道在收缩”这一事实，以及持续的声誉压力。

务实建议：如果你要的是立场表达 + 尽可能精准地堵住 Anthropic，直接用 MITNC-1.0 英文全文替换 LICENSE，不要改造 Apache 2.0。如果你要的是保留 Apache 2.0 的专利框架 + 普遍禁止 AI 训练，用上面的附加条款。两条路都不保留“OSI 标准开源”标签，选哪条取决于你更在意精准打击还是框架保留。
