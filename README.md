# 四套视频提示词工作流

我把四种差异很大的画面目标拆开设计：产品广告讲清卖点，宋式田园处理气息与留白，中式巨物强调尺度，动作场面处理节奏与空间。每一套都使用自己的组织方法。

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 任务识别与提示词生成规则 |
| [references/module-a-product-tvc.md](references/module-a-product-tvc.md) | 电商 TVC |
| [references/module-b-song-pastoral.md](references/module-b-song-pastoral.md) | 宋式田园 |
| [references/module-c-giant-poetic.md](references/module-c-giant-poetic.md) | 中式巨物 |
| [references/module-d-fight-choreography.md](references/module-d-fight-choreography.md) | 动作打斗 |

## 使用方法

先让支持技能文档的工具读取 SKILL.md，给出主题、片长、画幅、参考素材与目标模型。选择一个专项后再细化镜头，生成前核对主体动作、镜头运动、场景连续性和声音要求。

## 当前状态

输出是给视频模型使用的视觉指令。不同模型的时长、参考图和镜头理解能力不同，我会根据实际结果再调整提示词。
