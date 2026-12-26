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

Y 和 Z 提供了大量公开作品的初始线索。阅读原目录可分别查看 [yihui-dev 的项目说明与许可](https://github.com/yihui-dev/awesome-gpt-astra-6-3/blob/main/LICENSE) 和 [Jason Zhu 的筛选方式](https://github.com/zhuyansen/awesome-astra6-3-videos)。画廊只链接预览，不上传图片和视频。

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
- [多平台补充](guide.md#screen)中的小红书条目仅核到第三方拆解，未当作作者原词。

## 原始页面和历史版本

[文档表](github-sources.csv)记录了原始文件和核对版本，分别指向作者维护的分支与当时的 Git 提交。提示词、反馈、说明和使用条件分开计数。同一案例有多份文件时不要相加推算作品数量。作者删库或限制访问后，两个链接都可能无法使用。

“作者直链”表示发布者直接在作品帖贴了文档地址。“项目选编”根据公开体验地址与仓库说明匹配。时间、费用和模型等表述来自原帖或项目说明。本目录没有逐条复测，也未把所有署名相似的账号视为同一人。

平台可能要求登录，链接可能失效。作品、提示词和素材的使用条件请查看原作者说明。标题和分类为编辑整理，代码块保留公开的提示词或其中标出的片段。

## 首页与原词

[运镜、剪辑与风格](collection.md)选了 123 组公开操作指令或片段，另有 12 个可替换主题的模板。相同的日落林道指令并列两条作品。作品、作者与回复从原帖和前述各目录交叉整理。保留原语言和原拼写，移除推文中的介绍、引号与推广。标注为作者整理、节选或建议的内容可能和成片输入有差别。

[Sandbase 的预览](https://github.com/sandbase-lab/awesome-gpt-6-3-astra)与[指令索引](https://github.com/sandbase-lab/awesome-gpt-6-3-astra/blob/main/docs/prompts.md)、[VibeClip 的数据](https://github.com/VibeClip/awesome-gpt-6-3-astra/blob/main/data/cases.json)、[JackChen 的作品集](https://github.com/JackChen-me/awesome-gpt-6.3-astra-blender)、[熠辉的案例页](https://github.com/yihui-dev/awesome-gpt-astra-6-3)与原帖封面帮助定位作品。预览是外链，部分是动图，加载情况取决于来源。界面布局参考熠辉的 [Gemini](https://github.com/yihui-dev/awesome-gemini4-argon-videos) 与 [Opus](https://github.com/yihui-dev/awesome-opus5-5-videos) 画廊。

文字、视频和预览的权利归各自作者。原作者如需调整署名、移除条目或更新链接，请[在此留言](https://github.com/barryallen903/awesome-gpt-6-3-astra-video-prompts/issues)。复制前请检查提示词中涉及的文件、工具和耗时，按自己的环境替换。

<a id="motionvideo"></a>

## 电影、三维与动效的文字从哪来

[画廊](gallery.md)收录 231 个作品帖。以 [MotionVideo 的公开目录](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design)为线索，保留每条作品的发帖账号、原帖、预览、公开文字和整理页。按帖子编号去重，另排除和首批案例文字完全一致的指令。一条作品的多轮输入分别放进代码框，整组只计一次。

- **提示词原文** 表示收录的文字能在发帖正文中逐字找到。这个分区有 87 条。它不能证明作者没有使用其他输入。
- **项目原词** 表示原帖指向项目文档，按其中的指令核对，忽略 Markdown 排版。
- **社区收录** 和 **多轮记录** 保留公开整理稿中的语言、拼写和段落，未全部追到作者的回复。序号移至代码框外。反推练习另标。
- 标出来的秒数来自公开视频记录，取近似值。创作要求中写的秒数、分辨率、工具不等同于成片检测值。带素材的任务需要另备图片、音频或项目。创作者使用的插件、渲染和模型可能产生费用。
- 不同页面可能引用同一作品，目录、项目资料和案例请勿相加。封面为外链，不打包他人视频。发布账号未必是每个环节的创作者。

### MotionVideo 项目许可

[上游许可](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/LICENSE)适用于该项目分发的材料。第三方作品、音乐、品牌和原始素材的使用条件请向各自权利人确认。

MIT License

Copyright (c) 2026 MotionVideo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

This license covers the list (README structure, data and scripts). The
videos, prompts and post text it links to belong to their creators.

<a id="anstap"></a>

## 风格模板授权

[anstapnever 的 12 个模板](https://github.com/anstapnever/astra-animation-styles/tree/815b85d62d90cc4f3bf617523820155df844d5fe)采用 MIT 许可，模板文字按原样保留。以下许可适用于该组模板。

MIT License

Copyright (c) 2026 anstap

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
