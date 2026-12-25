# 巨量云图人群圈选与推送

**Yuntu Audience Selection** 是一个面向社媒数据运营的 Codex Skill。它把人群需求拆成可检查的关键词、行为条件和集合运算，支持在巨量云图中建包、核验画像，并按明确指令推送到指定账户。

这是独立的社区技能。仓库只包含工作指引和示例，不提供云图账号、授权凭据或人群数据。安装不会自动操作后台。

## 安装

复制下面这条指令发给 Codex，安装 [yuntu-audience-selection](./skills/yuntu-audience-selection)。

```text
请用 $skill-installer 从 https://github.com/Lyy-tty/yuntu-audience-selection/tree/main/skills/yuntu-audience-selection 安装技能，安装后只核对文件，不操作云图。
```

也可以下载仓库 ZIP，解压后把 `skills/yuntu-audience-selection` 整个目录复制到 `$CODEX_HOME/skills/`。未设置 `CODEX_HOME` 时，复制到用户主目录下的 `.codex/skills/`。已有同名技能时先核对版本，保留自己的修改。

## 第一次使用

从仅做方案开始，不需要登录云图。

```text
请用 $yuntu-audience-selection 给我一份近 30 天洗碗机兴趣人群方案。
搜索至少 2 次或观看相关内容至少 2 次，全国范围排除港澳台和近 30 天已购买洗碗机的人，规模不限。
给出拟用包名、搜索和内容各自的纳入词与排除词，以及含独立排除池的运算式。确认后再执行，暂不推送。
```

实际建包需要能操作网页的环境和有相应权限的[巨量云图](https://yuntu.oceanengine.com/)账号。本人在平台完成登录和验证，明确品牌与源账户后，再授权执行。提供目标账户 ID 本身不构成推送指令。

## 核验规则

| 环节 | 怎么核验 |
| --- | --- |
| 关键词 | 分别查看搜索词、内容标题和商品标题，复查排除词是否误伤有效样本。 |
| 人群运算 | 同类选项优先多选，不同必要条件取交集，少量排除项放入独立排除池。限定真实购买时，不用购买意向或相似人群替代。 |
| 规模 | 默认不限。指定上下限时以正式计算结果验收，单列原包与拓展包。 |
| 画像和推送 | 确认画像可查看。推送前核对账户 ID、实际账户名称、渠道和人群应用类型，提交后逐项查状态。技能不启用广告或付费投放。 |

安装前可查看[完整工作流程](./skills/yuntu-audience-selection/SKILL.md)、[关键词评估方法](./skills/yuntu-audience-selection/references/keywords.md)和[规模优化规则](./skills/yuntu-audience-selection/references/scale.md)。使用真实账户时，请勿在公开的 GitHub Issue 或提交记录中粘贴账户信息、登录凭据或业务数据。
