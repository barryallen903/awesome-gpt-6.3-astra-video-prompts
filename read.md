# 直接读作者文档

[首页](README.md) · [按素材](inputs.md) · [项目文档](read.md) · [X 作品](browse.md) · [作者回复](replies.md) · [抖音](douyin.md) · [B 站](bilibili.md) · [发现更多](discover.md) · [来源](sources.md)

本页先列 11 个项目的 47 份文本。另有 2 个项目的 29 份文本在[制作记录](production.md)，共计 76 份，包括提示词、修改记录、模板、素材说明和使用条件。同一作品可能有多份文件。

[先看四组](#先读这四组) · [风格模板](#按风格选模板) · [逐项目读](#逐项目读) · [原文和核对版本](github-sources.csv)

**[再看 14 组制作记录和任务](production.md)**　从飞行赛车的跟拍机位，到救援机器人短片的两轮审片。

## 先读这四组

**1　两行提示词用在了成片里吗？**

[两行版](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/star-river/short.txt) · [成片用分镜](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/star-river/prompt.txt) · [作者说明](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/star-river/README.md)

《满船清梦压星河》的短版只说了诗句、时长和气质。作者明确说，成片用的是完整分镜。读到镜头转过半圈时，可以对照一下，短版交代了船和倒影怎样离开画面吗？

**2　一句“线断了”要改多少地方？**

[最初的三条要求](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/start.md) · [21 条审片反馈](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/feedback.md) · [梭眼复查](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/docs/shuttle.md) · [使用范围](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/LICENSE.md)

在《织山》里，近景中刚修好的红线，镜头拉远又悬在空中。作者保留了怎么提意见、怎么回看。项目明确将这组资料限于个人非商业学习。

**3　一段任务书，还是三轮对话？**

[项目经过](https://github.com/zaizhi-1112/GPT-6.3Astra-Test) · [最终输入](https://github.com/zaizhi-1112/GPT-6.3Astra-Test/blob/main/prompts/beyond-infinity.txt)

《无限之门》的作者先聊了三轮，再把定稿交给 Codex。制作工具收到一条指令，构思阶段已经发生了多次讨论。

**4　从成片回到具体修改**

[B 站作品](https://www.bilibili.com/video/BV1HsmXzXESD/) · [两轮提示和追加意见](https://github.com/w1379/Ian-McKellen/blob/main/docs/prompt.md) · [拍摄说明](https://github.com/w1379/Ian-McKellen/blob/main/docs/film.md)

作者在表头列出两轮的时间。第一轮 4 小时 29 分，第二轮 10 小时 18 分。合计 14 小时 47 分，为这个项目的自报用时。

## 按风格选模板

[anstapnever 的 12 套动画模板](https://github.com/anstapnever/astra-animation-styles)　作者在 [License](https://github.com/anstapnever/astra-animation-styles#license) 中说明这组提示词可以用于付费工作。请另外核对自己选择的照片、人物和素材。

[像素画](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/01-pixel-art.md)　·　[剪纸](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/02-paper-cut.md)　·　[霓虹线稿](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/03-neon-lines.md)

[美漫分格](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/04-comic-book.md)　·　[木刻版画](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/05-woodblock-print.md)　·　[复古卡通](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/06-1930s-cartoon.md)

[动画风格](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/07-anime.md)　·　[厚涂笔触](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/08-van-gogh.md)　·　[机械蓝图](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/09-blueprint.md)

[黑板粉笔](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/10-chalkboard.md)　·　[掌机像素](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/11-game-boy.md)　·　[字符画](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/12-ascii.md)

## 逐项目读

### 古诗分镜和素材怎么拆

[Snailclimb/xg-ai-showcase](https://github.com/Snailclimb/xg-ai-showcase)  ·  古诗镜头、图像输入和成片说明分别列出。

- [满船清梦压星河 · 两行版](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/star-river/short.txt)　同题简写。作者提供的短版，适合先看目标。
- [满船清梦压星河 · 完整分镜](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/star-river/prompt.txt)　成片使用的分镜。作者明确标注成片使用此版。重点看转动 180° 前后，船、倒影和星空如何交接。
- [满船清梦压星河 · 版本说明](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/star-river/README.md)　作者说明。确认实际使用了哪一版。
- [星河 · 三组画面输入](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/star-river/runs/gpt-6.3-astra/image-prompts.json)　素材说明。这些文字用于图像环节，与影片分镜分开读。
- [鲲化为鹏 · 分镜](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/kunpeng/prompt.txt)　镜头要求。15 秒的创作任务。
- [鲲化为鹏 · 图像环节](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/kunpeng/runs/gpt-6.3-astra/image-prompts.txt)　素材说明。项目单列 10 条生图要求，未将它们计为 10 个作品。
- [鲲化为鹏 · 作品说明](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/kunpeng/README.md)　作者说明。对照制作方法和素材分工。
- [天姥山石门 · 分镜](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/tianmu/prompt.txt)　镜头要求。15 秒的创作任务。
- [天姥山石门 · 图像环节](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/tianmu/runs/gpt-6.3-astra/image-prompts.json)　素材说明。项目单列 7 条生图要求，未将它们计为 7 个作品。
- [天姥山石门 · 作品说明](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/video/tianmu/README.md)　作者说明。对照制作方法和素材分工。
- [空间站的交互演示](https://github.com/Snailclimb/xg-ai-showcase/blob/main/cases/interactive/navigator-station/prompt.txt)　对照测试。同一个任务在两个模型上运行，项目主页有并排对照。

### 苏州缂丝的镜头与审片

[wjj1533177434-star/zhishan-webgl](https://github.com/wjj1533177434-star/zhishan-webgl)  ·  按阶段阅读。整组资料的使用限制见最后一项。

- [织山 · 创作记录目录](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/README.md)　作者索引。按启动、交接、精修和复用顺序查找。
- [织山 · 最早的任务书](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/brief.md)　作者标明原话。文中提到的参考演示未随项目发布。
- [织山 · 开始时的三条要求](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/start.md)　会话节选。看作者如何描述第一步。
- [织山 · 九幕分镜](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/storyboard.md)　镜头笔记。把一根丝线如何运动拆进镜头。
- [织山 · 中断后交接](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/handoff.md)　阶段记录。交接时还是早期版本，不能以此推断最终片长。
- [织山 · 21 条审片反馈](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/feedback.md)　会话节选。引用块保留作者当时的用语，段后另附事后解释。
- [织山 · 梭眼怎么检查](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/docs/shuttle.md)　验收记录。检查红丝两端在拉远镜头中是否一直连通。
- [织山 · 四份练习](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/templates.md)　练习模板。仅供个人非商业学习，详见作者说明。
- [织山 · 从意见到验收](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/docs/process.md)　事后复盘。制作方法由作者事后重新整理。
- [织山 · 使用范围](https://github.com/wjj1533177434-star/zhishan-webgl/blob/main/prompts/LICENSE.md)　作者条款。作者允许分享链接，提示词、教程和模板仅供个人非商业学习，变现视频等需另行许可。

### 一镜到底的城市穿行

[makerjackie/tianxing](https://github.com/makerjackie/tianxing)  ·  [B 站成片](https://www.bilibili.com/video/BV1DByTzvEiG/)

- [天星城 · 溯流](https://github.com/makerjackie/tianxing/blob/main/docs/prompt.txt)　三版整理。作者在开头说明，三版制作过程合并为一段。
- [天星城 · 素材署名](https://github.com/makerjackie/tianxing/blob/main/SOURCES.md)　素材说明。项目将代码许可与影片、第三方素材的条件分开。

### 穿越场景的最终任务

[zaizhi-1112/GPT-6.3Astra-Test](https://github.com/zaizhi-1112/GPT-6.3Astra-Test)  ·  只链接作者公开的最终文字。

- [无限之门 · 推门穿越](https://github.com/zaizhi-1112/GPT-6.3Astra-Test/blob/main/prompts/beyond-infinity.txt)　最终输入。作者说明正式提交前先聊了三轮，文字是最终交给 Codex 的版本。

### 同一座街区拍出不同视角

[w1379/Edinburgh-Through-the-Lens](https://github.com/w1379/Edinburgh-Through-the-Lens)  ·  [X 作品](https://x.com/w1379_/status/2133134972399784318)

- [爱丁堡老城的街区重建](https://github.com/w1379/Edinburgh-Through-the-Lens/blob/main/docs/prompt.md)　任务书。以一座桥上的视角为起点，重点看如何要求镜头以外的空间也成立。

### 从头部建模到短片

[w1379/Ian-McKellen](https://github.com/w1379/Ian-McKellen)  ·  [B 站成片](https://www.bilibili.com/video/BV1HsmXzXESD/) · [X 作品](https://x.com/w1379_/status/2133388597793558759) · [素材署名](https://github.com/w1379/Ian-McKellen/blob/main/THIRD_PARTY.md)

- [角色建模到短片 · 两轮记录](https://github.com/w1379/Ian-McKellen/blob/main/docs/prompt.md)　作者整理。作者保留看过样片后的追加意见，自述两轮合计 14 小时 47 分钟。
- [角色建模到短片 · 英文版](https://github.com/w1379/Ian-McKellen/blob/main/docs/prompt.en.md)　译文。同一项目，不另计作品。
- [人物短片 · 拍摄说明](https://github.com/w1379/Ian-McKellen/blob/main/docs/film.md)　制作说明。用于区分建模、表演、镜头与后期。

### 同样的漫游任务，换三处地形

[bhavani2-c/staubbach-falls](https://github.com/bhavani2-c/staubbach-falls)  ·  [X 作品](https://x.com/Bhavani_00007/status/2133257759093383516)。[作者在回复里](https://x.com/Bhavani_00007/status/2133257761245045104)给了三处场景的提示词入口。项目把原始输入、短版和通用模板分开了。

- [瑞士瀑布谷](https://github.com/bhavani2-c/staubbach-falls/blob/main/PROMPT.txt)　场景输入。Three.js 实时漫游，需要参考资料。
- [京都哲学之道](https://github.com/bhavani2-c/staubbach-falls/blob/main/philosophers-path/PROMPT.txt)　场景输入。同一项目的第二处地点。
- [伊亚小镇的台阶](https://github.com/bhavani2-c/staubbach-falls/blob/main/oia/PROMPT.txt)　场景输入。第三个地点，可与前两种地形对照。

### 一座庭院的多轮输入

[n201n/bustan-al-naseem](https://github.com/n201n/bustan-al-naseem)  ·  [X 作品](https://x.com/NawafAi_/status/2131899404621922799)中的体验链接与项目页展示的地址一致。

- [庭院漫游 · 15 段交互记录](https://github.com/n201n/bustan-al-naseem/blob/main/prompts/history.md)　模型选编。从更长的对话中由 Codex 选出，首轮另有截图。
- [庭院漫游 · 材料说明](https://github.com/n201n/bustan-al-naseem/blob/main/prompts/README.md)　项目索引。区分会话摘选、纹理输入和重新整理的设计要求。

### 古诗互动课

[leeloveloli/poetry-in-motion](https://github.com/leeloveloli/poetry-in-motion)  ·  用于理解如何组织教学任务。

- [让古诗变成交互课堂](https://github.com/leeloveloli/poetry-in-motion/blob/main/%E5%88%9B%E4%BD%9C%E6%8F%90%E7%A4%BA%E8%AF%8D.md)　教学模板。作者推荐的教学创作任务书，属于课堂交互。

### 从小球开始看逐帧检查

[zhanglunet/gpt-6-3-playground](https://github.com/zhanglunet/gpt-6-3-playground)  ·  通用方法参考，未将其计入特定模型的作品数量。

- [小球弹跳与逐帧回放](https://github.com/zhanglunet/gpt-6-3-playground/blob/main/video/README.md)　基础练习。定位到页面中的视频测试 01，看提示和检查方法。具体型号请按原页标记判断。

[回到顶部](#直接读作者文档)
