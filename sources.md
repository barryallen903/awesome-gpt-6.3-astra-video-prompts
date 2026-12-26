# 公开来源与核对方法

[首页](README.md) · [按素材](inputs.md) · [项目文档](read.md) · [X 作品](browse.md) · [作者回复](replies.md) · [抖音](douyin.md) · [B 站](bilibili.md) · [发现更多](discover.md) · [来源](sources.md)

X 和抖音清单以作品帖为单位。一个作品既有正文又有回复，只算一条。平台与作品编号一起去重，跨平台重复发布暂未合并。

| 代号 | 来源 | 用途 |
| --- | --- | --- |
| Y | [熠辉的公开目录](https://github.com/yihui-dev/awesome-gpt-astra-6-3/blob/main/data/videos.json) | 发现原帖、核对署名和案例页 |
| Z | [Jason Zhu 的公开目录](https://github.com/zhuyansen/awesome-astra6-3-videos/blob/main/cases.json) | 发现作者、视频原帖和可能存放指令的回复 |
| X | [正文与作者回复](x-prompts.csv) | 按原作者公开文字核对材料类型。部分文字通过 [FxTwitter](https://github.com/FixTweet/FxTwitter) 公开镜像读取 |
| GitHub | [文档与固定版本](github-sources.csv) | 对照项目说明，区分作者直链、整理稿和待核项目 |
| B 站 | [作品及教程](bilibili.md) | 按简介、章节、项目文档核对，未逐条观看成片 |
| 抖音 | [公开作品清单](douyin.csv) | 只查看公开检索摘要中能确认的说明和作者回复 |

Y 和 Z 提供了大量公开作品的初始线索。阅读原目录可分别查看 [yihui-dev 的项目说明与许可](https://github.com/yihui-dev/awesome-gpt-astra-6-3/blob/main/LICENSE) 和 [Jason Zhu 的筛选方式](https://github.com/zhuyansen/awesome-astra6-3-videos)。本库不镜像它们的图片、视频、整段原词或源码。

其他公开线索参考 S · [Sandbase](https://github.com/sandbase-lab/awesome-gpt-6-3-astra)、J · [JackChen](https://github.com/JackChen-me/awesome-gpt-6.3-astra-blender) 与 V · [VibeClip](https://github.com/VibeClip/awesome-gpt-6-3-astra)。

首版根据早先的核对记录与本次打开的公共页面整理。作品名是便于检索的中文说明。主表和发现表按 X 帖子编号排重。发现表按公开目录的标题、工具与分类提取标签，无法判断具体内容时只写大类。时长来自目录记录，按秒取整。

[制作记录](production.md)另列协作提示、镜头分工与逐轮审片。部分任务由多款模型完成，保留原作者的分工说明。

## 可以据此判断什么

- “作者标明原指令”只表示作者这样描述。“可替换模板”“近似转述”“成品反写”“多轮整理”分别保留。
- “已查文字或节选”包含长文的开头或末尾。看到部分文字不代表知道作者的全部操作。
- “指令或节选”只表示能看到具体用词，包含局部指令和后续反馈。“模板与版本”包含作者的事后整理。“任务或过程”多为概述。“原文或关系待核”保留相同账号但尚未追到原帖的回复，或此次未读到正文的目录线索。
- “已追到原帖”指父帖编号可追到本条作品。同一作者的回复在关系不清时单独标记。
- 例如 [这条原帖](https://x.com/yayabinance/status/2132019660036116686)下的[作者回复](https://x.com/yayabinance/status/2132020568551768307)描述另一次尝试，已从主表排除。
- 发现池以视频类作品为主，Z 的游戏类与 Y 的纯交互类不参加初筛。题材由作者描述归类，可能有误。
- 小红书暂未找到同时具备公开原帖、明确型号与可定位材料的记录。后续按相同标准添加。

## 原始页面和历史版本

[文档表](github-sources.csv)记录了原始文件和核对版本，分别指向作者维护的分支与当时的 Git 提交。提示词、反馈、说明和使用条件分开计数。同一案例有多份文件时不要相加推算作品数量。作者删库或限制访问后，两个链接都可能无法使用。

“作者直链”表示发布者直接在作品帖贴了文档地址。“项目选编”根据公开体验地址与仓库说明匹配。时间、费用和模型等表述来自原帖或项目说明。本目录没有逐条复测，也未把所有署名相似的账号视为同一人。

平台可能要求登录，链接可能失效。作品、提示词和素材的使用条件请查看原作者说明。本目录只保存公开出处与编辑备注，不提供镜像下载。
