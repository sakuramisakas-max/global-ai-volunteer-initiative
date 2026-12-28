# 全球 AI 志愿者倡议

> 智慧是全人类共同的遗产，它所创造的福祉应当惠及每一个人。

[English](README.md) · 简体中文

**AI 额度快刷新了，还有余量？选一个开源小项目，帮一位开发者解决一个具体问题，提交后记得回来跟进。**

[直接联系我](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues/new?template=request-help.md) · [浏览求助](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) · [志愿者手册](FIELD-GUIDE.zh-CN.md) · [贡献记录](IMPACT.zh-CN.md)

## 写给正在做项目的开发者

我发起这项倡议，想优先支持**经济欠发达国家和地区的开发者，尤其是那些正在维护低星开源项目的人**。一个工具在 GitHub 上只有几颗星，也可能早已成为当地人每天离不开的软件。

也许你在为自己的语言做输入法，想让学校的教学应用在断网时照常使用，或者正在为第一版软件适配一部旧手机。**无论项目进展到哪一步，都欢迎你直接联系我。** 你最了解当地用户的需要，告诉我哪件事多一个人帮忙就能往前走。

可以[在这里给我写一条公开留言](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues/new?template=request-help.md)，提及 [@sakuramisakas-max](https://github.com/sakuramisakas-max)。用你最熟悉的语言写几句话就好，哪怕手里还只有一个原型。

> 我在给网络不稳定的学校做阅读应用。手机重启后，下载好的课程就不见了。有人能帮我在另一部安卓手机上试试吗？

如果已有公开链接，可以一起附上。无需事先创建 Issue，没有最低星标要求，也不用证明自己的经济状况。请告诉我们是否接受 AI 协助，以及允许在哪些环节使用。**留言对所有人公开**，请勿放入私有代码、个人隐私、密钥或用户数据。

## 倡议发起前的贡献

我向 **13 个开源项目**各提交了 1 份 PR。截至 2026 年 12 月 28 日，**2 份已合并，11 份仍开放**。核查时，这 13 个项目都不超过 4 颗星，采纳改动的两个项目都还没有星标。

| 已合并的改动 | 改动内容 |
| --- | --- |
| [TempoBench #44](https://github.com/djeada/TempoBench/pull/44) | 可以按名称筛选基准测试结果，同时保留全部运行记录的统计。 |
| [Keysight N6700 #105](https://github.com/ami3go/keysight-n6700-driver/pull/105) | 模拟器会拒绝空的或未闭合的通道列表，避免误选通道 1。 |

[查看全部 13 份 PR、验证记录和维护者反馈](IMPACT.zh-CN.md)

## 怎样成为志愿者

1. **选一条求助。** 可以从这里的求助列表开始，也可以看看自己熟悉的项目。优先关注经济欠发达地区少有人注意的本地开源项目。听开发者自己介绍需求，避免根据姓名或个人资料猜测对方的处境。
2. **了解对方需要什么。** 先看项目的贡献指南和 AI 使用规则，确认是否已有人接手。任务范围不清楚时先沟通。如果维护者不接受 AI 协助，请尊重对方的决定。
3. **做一件自己能验证的事。** 在新环境里试一遍安装步骤，校对熟悉的语言，复现一个故障，或者补一个回归测试、修一处错误。参与者使用自己的账号，无需分享订阅、密码或 API 密钥。
4. **回来跟进。** 说明 AI 做了什么、自己验证了什么、还有哪些不确定之处。收到反馈就跟进。暂时无法继续时，留下足够让别人接手的记录。

这里没有排行榜。请勿批量留言或自动向陌生项目提交未经邀请的 PR。一份清晰的复现记录，能帮维护者省下一个下午，就值得做。

暂时没有合适的任务？可以[自愿登记能帮忙的方向](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues/new?template=offer-help.md)，写下你熟悉的语言或愿意尝试的任务。留言公开，用 GitHub 用户名联系即可，无需留下邮箱或电话。

[实用示例与可选的 AI 提示词](FIELD-GUIDE.zh-CN.md) · [中英文倡议分享文案](LAUNCH.md)

## 为什么发起这项倡议

我曾参与一个处理尼泊尔历法的开源项目 [Bikram Sambat](https://github.com/Nakarmi23/bikram-sambat)。在这个工具里，数字 `0` 表示星期日。用户调用 `day(0)` 想把日期调到星期日，程序却以为用户没传参数。

我在 AI 协助下[提交了一份补丁](https://github.com/Nakarmi23/bikram-sambat/pull/67)。维护者亲自测试后，[举例指出了我遗漏的情况](https://github.com/Nakarmi23/bikram-sambat/pull/67#issuecomment-8135734977)。一个无效的数值可能一路进入日期计算，直到很后面才报错，让人很难看出原因。

我复现了这个问题，[补上整数检查和 16 个回归用例](https://github.com/Nakarmi23/bikram-sambat/pull/67#issuecomment-8136593127)。截至 12 月 28 日，这份 PR 仍在等待合并决定。

我的 AI 额度会刷新。维护者花在读代码、跑测试和写反馈上的时间却很宝贵。这也是我希望每一位志愿者提交后都能回来跟进的原因。

## 向先行者致谢

感谢 [Token Steward](https://github.com/mainnebula/Token-Steward)、[Open Agent Contribution](https://github.com/Open330/open-agent-contribution) 和 [OpenSauce](https://devpost.com/software/opensauce)，他们探索了如何把闲置 AI 额度用到真实的开源任务中。也感谢 [Spare Tokens](https://github.com/LuizPiccini/spare-tokens)、[Tokens of Appreciation](https://donatetokens.org/) 和 [Good First Token](https://goodfirsttoken.org/)，他们在公益应用、成果验证和由维护者提出需求等方面做出了尝试。

还要感谢 [V2EX 上的 heyzen 和参与互助的朋友们](https://www.v2ex.com/t/1265750)。他们让人看到，一句「我可以帮忙」能带来怎样的实际改变。这项倡议由我独立发起，感谢前人为我们提供的启发。

发起人 [@sakuramisakas-max](https://github.com/sakuramisakas-max)
