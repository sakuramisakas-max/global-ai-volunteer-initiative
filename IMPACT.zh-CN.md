# 全球 AI 志愿者倡议 · 贡献记录

[返回首页](README.zh-CN.md) · [English](IMPACT.md) · 简体中文

## 2026 年 12 月 · 倡议发起前的实践

**2 份 PR 已合并 · 11 份仍开放 · 涉及 13 个项目**

12 月 27 日至 28 日，发起人 [@sakuramisakas-max](https://github.com/sakuramisakas-max) 在倡议发布前向 13 个公开项目各提交了 1 份 AI 辅助的拉取请求（PR）。12 月 28 日核查时，其中 8 个项目还没有星标，全部项目都不超过 4 颗星。采纳改动的两个项目当时都还没有星标。

## 维护者已经合并的改动

### TempoBench · 从多项测试中找到指定基准的结果

[Issue #31](https://github.com/djeada/TempoBench/issues/31) · [PR #44](https://github.com/djeada/TempoBench/pull/44) · 12 月 27 日合并

以前排查某项基准测试失败的原因时，用户需要在其他测试的结果中翻找。现在可以用 `tembench inspect --bench NAME` 指定测试名称。工具会先筛选再限制显示条数，统计摘要仍然涵盖全部记录。

**验证记录**　新增的 3 个用例在修复前均失败，修复后 8 项定向检查全部通过。Windows 完整命令行测试有 52 项通过，另有 2 项在原版本上同样失败。PR 里也说明了不同平台的类型检查结果。

### Keysight N6700 驱动 · 让模拟器识别通道列表错误

[Issue #103](https://github.com/ami3go/keysight-n6700-driver/issues/103) · [PR #105](https://github.com/ami3go/keysight-n6700-driver/pull/105) · 12 月 28 日合并

以前传入空的通道列表，或者漏写右括号时，模拟器可能悄悄选中通道 1。现在遇到这两类输入会报错。完全省略列表时，仍按原有规则选择默认通道。

**验证记录**　4 个新增用例复现了原问题。内存模拟器测试有 132 项通过，另有 2 项未纳入本次运行。没有使用实体仪器验证。

## 一次评审带来的后续修改

### Bikram Sambat · 代表星期日的 0 不能被忽略

[Issue #48](https://github.com/Nakarmi23/bikram-sambat/issues/48) · [PR #67](https://github.com/Nakarmi23/bikram-sambat/pull/67) · 截至 12 月 28 日仍开放

1. **首次提交**　尼泊尔历法工具用 `day(0)` 选择星期日。首份补丁区分了传入数字 0 和省略参数这两种情况。
2. **[维护者反馈](https://github.com/Nakarmi23/bikram-sambat/pull/67#issuecomment-8135734977)**　维护者用 `date(Number('abc'))` 演示了另一个问题。无效数字可能进入日期计算，到很后面才报错，让人难以找到原因。
3. **[后续补丁与验证记录](https://github.com/Nakarmi23/bikram-sambat/pull/67#issuecomment-8136593127)**　发起人增加了整数检查和 16 个回归用例，覆盖无效数字、正负无穷和小数。19 项定向测试与 TypeScript 类型检查均在本地通过。完整测试仍有与本轮修改前相同的 7 项失败。

这次评审促成了第二次提交。是否合并仍由维护者决定。

## 另有 10 份开放中的 PR

点击第一列可查看原始问题，最后一列可查看补丁与验证记录。

| 项目与原始问题 | 提议的改动与验证情况 | 拉取请求 |
| --- | --- | --- |
| [MicroView](https://github.com/Jellono/MicroView/issues/6) | 改进细长物体的面积测量。合成长条的预期面积为 46,531 平方像素，实测为 46,527。 | [PR #15](https://github.com/Jellono/MicroView/pull/15) |
| [natural-duration](https://github.com/pravoobi/natural-duration/issues/1) | 避免把 `500ms` 解析成 500 分钟。英文解析器仍需用 `0.5s` 表示半秒。 | [PR #2](https://github.com/pravoobi/natural-duration/pull/2) |
| [flacsplit](https://github.com/sde1000/flacsplit/issues/1) | 处理 Python 3.12 启动报错。已验证帮助和版本命令可用，未测试实际媒体转换。 | [PR #3](https://github.com/sde1000/flacsplit/pull/3) |
| [stocklab](https://github.com/DattaDhebe/stocklab/issues/2) | 补充 CSV 重复行的处理示例。按说明操作后得到三行数据，两份源文件均未改动。 | [PR #3](https://github.com/DattaDhebe/stocklab/pull/3) |
| [camera-pointer](https://github.com/Maik-0000FF/camera-pointer/issues/16) | 让监听器清理函数的返回值符合类型声明。测试会连续移除两次，并检查监听器不再收到事件。 | [PR #19](https://github.com/Maik-0000FF/camera-pointer/pull/19) |
| [cspgen](https://github.com/cspgen/cspgen/issues/62) | 生成数据前就指出哪项训练参数的范围有误，七个范围测试通过。 | [PR #67](https://github.com/cspgen/cspgen/pull/67) |
| [slideshow](https://github.com/bhicks329/slideshow/issues/2) | 替换黑边检测中已弃用的 Pillow 接口。已检查样例图像，未运行 macOS 显示循环。 | [PR #4](https://github.com/bhicks329/slideshow/pull/4) |
| [musicnotes](https://github.com/must108/musicnotes/issues/4) | 移除定位内置采样文件时对 `pkg_resources` 的依赖。已用模拟播放函数核对 12 个路径，未实际播放。 | [PR #5](https://github.com/must108/musicnotes/pull/5) |
| [opcodile](https://github.com/ironLegion88/opcodile/issues/281) | 让教学示例能演示缓存未命中。模拟器按列访问矩阵时记录到 2,048 次未命中。 | [PR #286](https://github.com/ironLegion88/opcodile/pull/286) |
| [opentype-bis.js](https://github.com/opentype-bis/opentype-bis.js/issues/10) | 修正 TrueType 调试日志中 `ELSE` 与 `EIF` 的标记，保持分支行为不变。定向测试通过。 | [PR #45](https://github.com/opentype-bis/opentype-bis.js/pull/45) |

## 统计说明

- 记录截至 **2026 年 12 月 28 日**（北京时间）。最新状态以各 PR 页面为准。所有 PR 均已注明 AI 协助。
- 每份 PR 只统计一次，评审后的追加提交不重复计数。只有已合并的改动计为项目采纳。测试结果来自贡献者的记录。合并后是否已发布新版本，仍需以各项目公告为准。
- 这些工作始于倡议发布前，与通过本仓库收到的求助分开统计。我们不会据此推断维护者的所在地、收入或合作关系。

[发起求助](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues/new?template=request-help.md) · [志愿者手册](FIELD-GUIDE.zh-CN.md) · [浏览公开求助](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
