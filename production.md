# 一支片子的制作记录

[首页](README.md) · [按素材](inputs.md) · [项目文档](read.md) · [X 作品](browse.md) · [作者回复](replies.md) · [抖音](douyin.md) · [B 站](bilibili.md) · [发现更多](discover.md) · [来源](sources.md)

[飞行赛车](#飞行赛车最后一圈) · [救援机器人](#救援机器人的胸口长出森林) · [太空追逐](#穿过行星环的追逐) · [暴雨交锋](#暴雨里的一次交锋) · [九个对照任务](#同一任务不同实现)

以下四组和后面的九个对照任务来自 [RezAIT00 的公开项目](https://github.com/RezAIT00/agent-demos)。点作品名看作者的展示页，点岗位名读那一段文字。不同环节可能由不同模型完成，项目中也有多个模型基于同一任务的结果。

## 从分工读到审片

### [飞行赛车最后一圈](https://github.com/RezAIT00/agent-demos/blob/main/prompts/afterburn/README.md)

40 秒、15 个镜头。先对照车号和行进方向，再看镜头切到驾驶舱后，观众能不能认出领先的是谁。 Opus 与 Astra 合作。

[分镜总表](https://github.com/RezAIT00/agent-demos/blob/main/prompts/afterburn/prompt.md) → [车辆任务](https://github.com/RezAIT00/agent-demos/blob/main/prompts/afterburn/briefs/01-racer.md) → [摄影任务](https://github.com/RezAIT00/agent-demos/blob/main/prompts/afterburn/briefs/10-camera.md) → [共同约定](https://github.com/RezAIT00/agent-demos/blob/main/prompts/afterburn/shared/PRODUCTION.md) → [审片意见](https://github.com/RezAIT00/agent-demos/blob/main/prompts/afterburn/review-notes.md)

### [救援机器人的胸口长出森林](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/README.md)

30 秒一镜到底。把开场那滴水当作线索，比较两次审片记录。 Opus 与 Astra 合作。

[总调度指令](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/prompt.md) → [影片要求](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/BRIEF.md) → [摄影与灰模](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/briefs/01-camera-master.md) → [第一轮审片](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/DIRECTOR_NOTES_1.md) → [第二轮审片](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/DIRECTOR_NOTES_2.md) → [追加要求](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/ROUND-2.md) → [修改记录](https://github.com/RezAIT00/agent-demos/blob/main/prompts/refuge/CHANGES.md)

### [穿过行星环的追逐](https://github.com/RezAIT00/agent-demos/blob/main/prompts/lanternfall/README.md)

48 秒太空短片。看不同人各做一段时，怎么让前一镜的出口接上后一镜的入口。 Astra 团队，项目另有交代任务文本的来源。

[分工指令](https://github.com/RezAIT00/agent-demos/blob/main/prompts/lanternfall/prompt.md) → [共用规范](https://github.com/RezAIT00/agent-demos/blob/main/prompts/lanternfall/CONTRACT.md) → [执行日志](https://github.com/RezAIT00/agent-demos/blob/main/prompts/lanternfall/generations/gpt-6.3-astra-codex-team/TEAM.md) → [成片说明](https://github.com/RezAIT00/agent-demos/blob/main/prompts/lanternfall/generations/gpt-6.3-astra-codex-team/NOTES.md)

### [暴雨里的一次交锋](https://github.com/RezAIT00/agent-demos/blob/main/prompts/one-strike/README.md)

从最初两条消息读到摄影任务。项目页、初版规范与成片的时长标注有差异。 Opus 与 Astra 合作。

[两条起始消息](https://github.com/RezAIT00/agent-demos/blob/main/prompts/one-strike/prompt.md) → [镜头与协作约定](https://github.com/RezAIT00/agent-demos/blob/main/prompts/one-strike/CONTRACT.md) → [机位与时间](https://github.com/RezAIT00/agent-demos/blob/main/prompts/one-strike/briefs/02-cam.md)

## 同一任务，不同实现

| 项目与成片 | 指令 | 建议怎么读 |
| --- | --- | --- |
| [三角钢琴里的城市](https://github.com/RezAIT00/agent-demos/blob/main/prompts/grand/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/grand/prompt.md) | 50 秒竖屏。看舞台内部的城市如何跟琴键产生联系。注意项目说明中的版本差异。 |
| [大提琴里面的小镇](https://github.com/RezAIT00/agent-demos/blob/main/prompts/anima/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/anima/prompt.md) | 40 秒竖屏。和钢琴案例对读，比较同类想法怎样换掉空间与视角。 |
| [钻进第一帧的一颗像素](https://github.com/RezAIT00/agent-demos/blob/main/prompts/every-pixel/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/every-pixel/prompt.md) | 40 秒竖屏，留意首尾画面如何连接。项目标明还有 Opus 收尾。 |
| [一扇彩窗里的一天](https://github.com/RezAIT00/agent-demos/blob/main/prompts/rose-window/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/rose-window/prompt.md) | 40 秒竖屏。把时间变化写成光线变化。 |
| [熔岩灯里的微观世界](https://github.com/RezAIT00/agent-demos/blob/main/prompts/lava-lamp-world/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/lava-lamp-world/prompt.md) | 40 秒竖屏。看物体形变怎样引出内部空间。 |
| [列车从日本开到威尼斯](https://github.com/RezAIT00/agent-demos/blob/main/prompts/world-slices-xxl/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/world-slices-xxl/prompt.md) | 跨度很大的地理转场，留意贯穿镜头的列车。 |
| [里约狂欢节浮岛](https://github.com/RezAIT00/agent-demos/blob/main/prompts/rio-carnival/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/rio-carnival/prompt.md) | 拆开看地标、节庆活动和镜头运动。 |
| [夜色中的中国地标](https://github.com/RezAIT00/agent-demos/blob/main/prompts/china-night/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/china-night/prompt.md) | 与里约放在一起读，关注同样的浮岛结构如何换主题。 |
| [方块世界的光照](https://github.com/RezAIT00/agent-demos/blob/main/prompts/blockworld-hdr/README.md) | [任务原文](https://github.com/RezAIT00/agent-demos/blob/main/prompts/blockworld-hdr/prompt.md) | 14 秒镜头。文档还规定了如何让同一时刻重复渲染。 |

## 再看一个容易混淆的例子

[Open Water 的海面与座头鲸](https://github.com/ivanfioravanti/open-water-webgpu)有一份[公开挑战书](https://github.com/ivanfioravanti/open-water-webgpu/blob/main/PROMPT.md)。作者邀请读者用其他模型试同一任务，无法从这份文件确认第一版的原始输入。[相关 X 帖](https://x.com/ivanfioravanti/status/2132211056885788833)来自公开案例目录。

[项目文档](read.md) · [所有资料与固定版本](github-sources.csv)
