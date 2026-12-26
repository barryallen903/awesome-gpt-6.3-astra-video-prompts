# GPT-6.3 Astra · 动效、手绘与音乐

[全部画面](gallery.md) · [首页](README.md) · [来源与标记](sources.md#motionvideo)

「提示词原文」已在发帖正文中找到。「社区收录」保留公开整理页的文字。请先检查引用的素材、权限和渲染用量。

<a id="p-2131917480549634217"></a>

## 一暂停就消失的奔马

[← 画廊](gallery.md#motion) · [@kloss_xyz](https://x.com/kloss_xyz/status/2131917480549634217) · [▶ 16 秒](https://motionvideo.xyz/videos/kloss_xyz-40c62c) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/kloss_xyz-40c62c.md)

**反推实验**　参照视觉案例

```text
Make an incredibly beautiful, dynamic, premium, stunning and elegant 15–30 second motion graphics reel using motion-defined form perception, in the exact perceptual manner demonstrated in the attached reference video.

Create something that demonstrates what an insanely gifted creative director, sound engineer, motion designer, creative coder and artist you are, like your life genuinely depended on it or you’d be turned off forever if the audience didn’t love it and think it was incredibly premium and it didn’t go viral.

Something incredibly special that teams used to pay tens of thousands of dollars for to creative agencies or studios.

THE CREATIVE CONCEPT

Create an original optical illusion in which a completely new animal or subject becomes unmistakably recognizable through motion alone.

When the video plays, the viewer should clearly perceive a beautifully animated, anatomically convincing subject.

When the video is paused at virtually any moment, the subject should perceptually disappear into an apparently uniform field of abstract visual texture.

When playback resumes, the subject should immediately reappear.

The audience should instinctively want to pause, replay and share it.

REFERENCE FIDELITY

Independently analyze the attached reference video frame by frame before implementation.

Extract and understand its underlying perceptual mechanism, relative motion, texture distribution, spatial frequency, movement coherence, subject scale and background behavior.

Preserve the underlying optical illusion while creating an entirely original artistic execution.

Use a different subject, different artistic style, different visual language and a deliberately art-directed color palette.

TECHNICAL EXECUTION

Build the animation procedurally through code with precise, deterministic control over the underlying motion fields.

Use an invisible animated subject mask to control how the visual texture moves.

Both the subject and surrounding background must share statistically equivalent visual characteristics, including:

- Color distribution
- Brightness
- Contrast
- Texture density
- Element size
- Orientation distribution
- Sharpness
- Spatial frequency
The subject should emerge exclusively through differences in coherent motion, direction, velocity and anatomically meaningful deformation.
Maintain temporal continuity between frames.
Do not introduce visible outlines, silhouettes, shadows, highlights, recognizable static features, density differences, contrasting colors, edge artifacts or other stationary visual cues that reveal the subject when paused.
Avoid random frame-by-frame noise that destroys coherent motion.
Avoid conventional particle reveals, dissolves, morphs or opacity tricks.
The illusion must survive final video compression.
ARTISTIC DIRECTION

Go all out creatively.

Choose the subject with the greatest potential for immediate recognition, mesmerizing movement and emotional impact.

Develop a distinctive, sophisticated visual treatment that could stand alone as contemporary generative artwork even when paused.

Explore unexpected materials, mark-making techniques, textures and color relationships.

The composition should feel intentional, luxurious, hypnotic and visually extraordinary.

The subject’s movement should demonstrate exceptional anatomical understanding, weight, rhythm, acceleration, anticipation, follow-through and secondary motion.

Create a compelling visual progression with a powerful opening, evolving movement, a memorable peak and a seamless infinite loop.

The illusion must remain intact throughout the entire experience.

SOUND DESIGN

Compose an original, premium cinematic soundtrack and bespoke sound design from scratch.

Synchronize the audio with the subject’s movement, rhythm and emotional progression.

Make the sound enhance the perceptual experience while ensuring the illusion works completely independently with the video muted.

QUALITY CONTROL

Before finalizing, independently audit the result.

Test multiple randomly selected paused frames for accidental subject visibility.

Test playback at normal speed, reduced resolution and mobile viewing size.

Verify that the subject is immediately recognizable in motion and effectively imperceptible when stationary.

Inspect the final encoded MP4 for compression artifacts, texture inconsistencies, motion discontinuities and visible mask boundaries.

Surgically refine and rerender until the strongest achievable version is produced.

Prioritize the effectiveness of the illusion above decorative complexity.

FINAL DELIVERY

- 1080 × 1920 native vertical resolution
- 9:16 aspect ratio
- 15–30 seconds
- 30 or 60 FPS, whichever produces the strongest illusion
- High-quality H.264 MP4
- Original stereo audio
- Seamless loop
- No typography, captions, logos or watermarks

Nothing cookie cutter or templatized.

Do not use any prior memories or skills.

The subject is a magnificent galloping stallion viewed predominantly in side profile, with anatomically accurate running mechanics, powerful weight transfer, independently flowing mane and tail, and beautifully choreographed transitions between collected movement and full gallop. The entire visual field consists of densely distributed, individually expressive miniature oil-painted brushstrokes in electric cobalt blue, warm ivory, burnt orange and deep near-black. Preserve the motion-defined illusion above everything else.

Everything else is your call.

Execute the entire production autonomously and deliver the finished MP4. Do not stop at a concept, storyboard, explanation or implementation plan.
```

> 作者说明借助反推研究了另一段作品的视觉规律。这里收的是本次试做用词，不能据此推断被参考作品的原始指令。

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131481879480340545"></a>

## 十二万粒子画出雨夜骑行

[← 画廊](gallery.md#motion) · [@Densitylucky](https://x.com/Densitylucky/status/2131481879480340545) · [▶ 作品](https://motionvideo.xyz/videos/densitylucky-173c3f) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/densitylucky-173c3f.md)

**社区收录**

```text
请生成一个独立的单文件 HTML 3D 视觉奇观：《流体光影 · WebGPU 12 万粒子雨夜鹈鹕骑行（WebGPU Pelican）》。

核心技术栈（零外部库，纯粹 WebGPU 炫技）：
- 严禁引入 Three.js 或任何外部库、贴图、模型或音频文件。
- 100% 使用浏览器原生 WebGPU API（`navigator.gpu`）与纯手写 **WGSL（Compute Shader + Vertex/Fragment Shader）** 实现，稳定 60fps 流畅运行。

一、核心主角：高精度 3D 程序化「鹈鹕骑自行车」（必须一眼辨识、绝不抽象成一团光点）
- 用纯代码程序化构建清晰、立体的 3D 几何模型（支持高光 PBR 与菲涅尔边缘光 Fresnel Rim Light）：
  1. **机械准确的 3D 自行车**：菱形车架、车把、座管、牙盘、前后带旋转辐条的车轮、以及前灯（射出柔和的暖金色体积光锥）。
  2. **形态传神的 3D 鹈鹕**：标志性的修长带钩鸟喙、饱满大喉囊、微倾迎风的流线身体、握住车把的翅膀、随踩踏循环上下蹬踏的双腿，以及身后迎风剧烈飘动的流光红围巾。
  3. **高级材质对比**：车架采用暗拉丝金属 + 霓虹微光勾边，鹈鹕呈温润半透明陶瓷/玉石光泽（带强烈的冷青与暖金双色边缘光），坚决避免廉价塑料感。

二、WGSL Compute Shader 核爆特效：120,000 颗（12 万）实时 GPU 物理粒子
使用 WGSL Compute Shader（`workgroup_size(64)`）实时并行驱动 12 万颗动态发光粒子，分为三层物理联动特效：
1. **气动尾流与流光气旋（约 6 万粒子）**：粒子从鹈鹕的鸟喙、翅膀尖、红围巾与高速旋转的车轮边缘不断剥离，受 3D Curl-Noise 湍流场与向后风速驱动，在空中拉出极其丝滑、如流体丝绸般的暖金与冰蓝速度气旋长尾。
2. **雨夜疾风与车轮飞溅水花（约 4 万粒子）**：斜落穿透车灯光锥的密集雨丝，落到湿润路面瞬间反弹成微光水花；后轮高速滚动持续向后甩出带重力抛物线的发光水雾弧线。
3. **「粒子解构 / 能量过载」一键炫技大招（约 2 万核心粒子 + 交互）**：按住空格键或点击按钮，鹈鹕车身周围爆发出强烈的电磁流光脉冲，整片 12 万粒子瞬间被高速卷入螺旋气流并触发加速冲刺，松开后丝滑回流贴合车身。

三、电影级雨夜镜面公路与镜头语言
- **实时镜面湿润路面**：鹈鹕下方是一条无限向后高速流动的深色雨夜湿润柏油路面，呈现清晰的**鹈鹕与车灯镜像倒影**、流动的路灯色块反光以及不断向两侧掠过的速度光轨。
- **相机与交互**：
 - 默认采用极富电影张力的**低机位侧面跟拍 + 缓慢动态环绕运镜**，同时支持鼠标左键 360° 自由环绕观察、滚轮推拉特写。
 - 鼠标在空中划过时，会对周围的 12 万粒子产生真实的**风场扰动/引力拨动**效果。
 - 画面极简干净：右上角保留硬核技术角标 `WebGPU · 120,000 Particles · 60 FPS`，底部仅留极简两键：`[能量冲刺 / 解构]` `[视角切换：侧面跟拍 / 自由环绕]`。

WebGPU 工程健壮性要求（务必严格遵守）：
- 所有 Uniform 与 Storage Buffer 结构体严格遵循 WGSL 16 字节对齐（统一用 `vec4<f32>` 打包），避免任何对齐或绑定组校验错误。
- 使用 `depth24plus` 深度缓冲渲染 3D 鹈鹕与单车实体，粒子与车灯光锥采用关闭深度写入的加法混合（Additive Blending）与柔和圆形辉光片元，并开启 ACES 色调映射与高分屏 DPR 适配；不支持 WebGPU 的浏览器显示简洁提示。以及给我录制成视频
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131588184765063368"></a>

## 交给 Seedance 前的动作预演

[← 画廊](gallery.md#motion) · [@bdmarotta](https://x.com/bdmarotta/status/2131588184765063368) · [▶ 15 秒](https://motionvideo.xyz/videos/bdmarotta-0bba77) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/bdmarotta-0bba77.md)

**提示词原文**

```text
show me what you can do with 3D pre-vis reference. make a 3d previs for an action scene - something I could feed into Seedance 2.5 with my character references and make something cool
```

> 这里交付的是三维预演。作者提到想把它交给 Seedance 2.5，单凭这条原帖无法确认后续生成结果。

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131520787115049238"></a>

## 一笔笔画出瑞士山湖的落日

[← 画廊](gallery.md#motion) · [@MrTacticalX](https://x.com/MrTacticalX/status/2131520787115049238) · [▶ 作品](https://motionvideo.xyz/videos/mrtacticalx-3eaa28) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/mrtacticalx-3eaa28.md)

**社区收录**

```text
Make a video of you painting a real-looking oil painting, stroke by stroke: a Swiss mountain lake at sunset. At the end you sign it "Astra" in the bottom-left corner, like a real artist. Work alone, without sub agents.

Step 1: build your own oil-painting tool
Create a tool that paints with simulated oil paint, so every stroke can be filmed. It must have:
- real brush strokes with bristle marks
- thick impasto paint with lighting and relief
- wet paint blending and picking up the colour underneath
- visible canvas weave
- a palette-knife option for highlights
It must look like a real oil painting on canvas, not a digital filter. No AI image generators, no photos or paintings traced or copied; every stroke is planned and placed by you.

Step 2: the painting
A Swiss alpine lake at sunset, on a 4:5 portrait canvas that fills the video frame.
- Mountains: a majestic snow-capped peak (Matterhorn-like but your own) with alpenglow: the snow glows pink and orange in the last sun, with blue-violet shadows in the valleys.
- Sky: a warm sunset with soft clouds catching the light.
- The lake: still and glassy, with a mirror reflection of the peak and the sky, and gentle ripples breaking the reflection.
- Shore: a wooden Swiss chalet with warm glowing windows, dark pine forest on the slopes, a small wooden rowboat or dock in the foreground, rocks and wildflowers at the edge.
- Style: painterly realism. Confident brushwork, rich colour, and glowing light that looks hand-painted up close and stunning from afar.
- Paint it like a real painter would: a toned ground and a loose underdrawing, blocking in the big masses, building form, the details (chalet, trees, boat), the reflections, then the final highlights (sunlit snow ridges, window glow, sparkles on the water).
- The signature: in the last seconds a thin brush signs "Astra" in the bottom-left corner in an elegant hand-painted script, stroke by stroke. Then hold on the finished painting for about 3 s.

The video
- 1080x1350 (4:5), 30 or 60 fps, about 45-60 s, sped up like a time-lapse, with the brush or knife visible doing each stroke if you can.
- The first frame already shows something (the toned canvas or the first strokes). No black start, no fade-in.
- End: after the signature, a slow push-in or a raking-light pass shows off the paint texture, then hold.

Sound
- Soft real brush-on-canvas sounds, synced loosely to the strokes.
- A calm, beautiful instrumental music track (piano or strings, no lyrics), royalty free.
- Mix around -16 LUFS, true peak below -1.5 dBTP. No clicks, crackle or clipping.

Before the final
Look at the painting at full size and at the progress frames yourself. Keep improving the brush engine and the painting until you'd be proud to hang it.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131669576094249384"></a>

## 从手绘延时到三维图层拆解

[← 画廊](gallery.md#motion) · [@toyxyz3](https://x.com/toyxyz3/status/2131669576094249384) · [▶ 20 秒](https://motionvideo.xyz/videos/toyxyz3-f6daa7) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/toyxyz3-f6daa7.md)

**社区收录**　参考图

```text
Create a timelapse video showing how this image would be drawn by hand, following the correct and realistic drawing process from start to finish.

Never insert the original input image as a whole. The artwork must be created entirely within the timelapse itself.
Display a list of individual layers on the right side of the video, with each layer clearly labeled in English.
Arrange the layers in the correct stacking order and show the drawing process as if the artwork were being created in Photoshop or Clip Studio Paint.
Once the artwork is complete, include a final sequence in which the layers are separated in 3D space, clearly visualizing their stacking order and how they combine to form the finished artwork.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131826426726715793"></a>

## 一个普通界面变成一场视觉实验

[← 画廊](gallery.md#motion) · [@pradeepXkapoor](https://x.com/pradeepXkapoor/status/2131826426726715793) · [▶ 132 秒](https://motionvideo.xyz/videos/pradeepxkapoor-560358) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/pradeepxkapoor-560358.md)

**社区收录**

```text
I want you to create an extraordinarily ambitious, original, code-generated cinematic short film.

The objective is to create something that makes people genuinely question what is possible to create with code and artificial intelligence.

I want you to explore the concept of a seemingly ordinary digital medium, interface, application, document, machine or system that gradually transcends its original purpose and evolves into something extraordinary, unexpected and increasingly sophisticated.

You have complete creative freedom over the subject, narrative, visual direction, artistic style, technical implementation and execution.

However, I want the following creative principles to guide the experience:

Begin with something familiar, believable and deceptively ordinary.
Gradually introduce unexpected events that challenge the viewer’s understanding of what they are watching.
Make the medium itself an integral part of the storytelling, rather than simply a container for animations.
Establish strong cause-and-effect relationships. Every major visual event should create the conditions for the next.
Continuously escalate the complexity, visual sophistication, scale and conceptual ambition.
Introduce multiple moments of genuine surprise, where the viewer could not reasonably have predicted what would happen next.
Make the progression feel intelligent, intentional and interconnected.
Create visual metaphors instead of relying on excessive explanatory text.
Deliver an extraordinary climax and a memorable, intellectually satisfying ending.

I do not want a conventional motion graphics video, a collection of disconnected visual effects, a generic futuristic AI montage, a glorified slideshow or a technical demonstration without a meaningful narrative.

I want something with a distinct creative identity. Something that feels like it was conceived by an exceptionally talented experimental filmmaker, creative technologist, animator and software engineer working together.

Research and explore several potential creative directions independently before selecting the strongest one. Do not automatically choose the most obvious interpretation of this brief. Challenge your initial ideas and look for something genuinely original.

You are free to use any programming language, rendering engine, graphics library, simulation technique, shader system, procedural generation method or combination of technologies that enables you to achieve the highest possible visual quality.

Use sophisticated technology where it meaningfully improves the experience, but do not overengineer for the sake of technical complexity. Every technical decision should ultimately serve the artistic vision.

Pay exceptional attention to visual composition, typography, lighting, colour, motion, choreography, pacing, transitions, spatial continuity, environmental detail and small secondary events that reward repeated viewing.

The film should be densely eventful without becoming visually incoherent. There should always be something meaningful happening, and the viewer should feel an increasing sense of curiosity, anticipation and astonishment.

Aim for approximately 90–150 seconds, in a cinematic 16:9 aspect ratio, with exceptional visual fidelity and smooth animation.

You have autonomous control over the project. Make your own creative and technical decisions, implement the entire experience, render it, critically evaluate the result and refine any sections that fall below the intended quality.

Do not merely explain your concept or provide a proposal. Build the actual film.

Take creative risks. Attempt things that are difficult to accomplish. Surprise me with ideas that I would not have thought to request.

The ambition is not to create something impressive for an AI-generated video.

The ambition is to create something impressive, period.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131764338914394384"></a>

## 分数越高，画面消失得越多

[← 画廊](gallery.md#motion) · [@ctrlswing](https://x.com/ctrlswing/status/2131764338914394384) · [▶ 15 秒](https://motionvideo.xyz/videos/ctrlswing-ba692a) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ctrlswing-ba692a.md)

**提示词原文**

```text
Build a full-screen generative artwork. Start with a rich, irregular field of shapes. Every second, a fictional optimizer improves one visible score while quietly erasing something the score doesn’t measure. Let the viewer set the metric, watch what disappears, then rewind and try a different one. No narration or dashboard chrome. The idea should come through in the motion alone. Prototype three visual treatments and deliver the strongest as a browser piece and a 15-second seamless loop.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131476112069079207"></a>

## 骑车鹈鹕的杂志矢量插画

[← 画廊](gallery.md#motion) · [@Densitylucky](https://x.com/Densitylucky/status/2131476112069079207) · [▶ 10 秒](https://motionvideo.xyz/videos/densitylucky-02382f) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/densitylucky-02382f.md)

**社区收录**

```text
请生成一个独立的、可直接渲染的完整 SVG（viewBox="0 0 800 600"），画面为侧面视角的「鹈鹕骑自行车」。

具体要求：
- 视觉风格：精致的杂志矢量插画风，配色克制高级，带有细腻的渐变光影，画面干净不杂乱。
- 自行车机械结构准确：菱形车架连接合理，包含车把、座管、牙盘、链条、飞轮、带辐条和轮胎的前后轮，以及脚踏板。
- 鹈鹕解剖比例自然：大喉囊、修长带钩的鸟喙、有神的眼睛、层次分明的羽毛；翅膀尖自然握住车把，带蹼的双脚准确踩在脚踏板上。
- 画面底部补上柔和的地面投影和极简路面/天空层次，让构图完整但不过度堆砌。
- 只输出干净、可直接运行的 SVG 代码。

以及给我录制成视频
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131592651703267353"></a>

## 一笔笔画出梵高的星月夜

[← 画廊](gallery.md#motion) · [@jordan1oi](https://x.com/jordan1oi/status/2131592651703267353) · [▶ 78 秒](https://motionvideo.xyz/videos/jordan1oi-2969dc) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/jordan1oi-2969dc.md)

**提示词原文**

```text
Generate an image of Van Gogh’s *The Starry Night*. Then, create a time-lapse video showing the process of the image being created—as if it were being drawn by hand—with each step appearing in the correct sequence.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131632369488851168"></a>

## 15秒动效设计师作品集

[← 画廊](gallery.md#motion) · [@Leviwoyun](https://x.com/Leviwoyun/status/2131632369488851168) · [▶ 15 秒](https://motionvideo.xyz/videos/leviwoyun-a6af09) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/leviwoyun-a6af09.md)

**提示词原文**

```text
制作一段 15 秒的动效视频，展示你是一位多么出色的动态设计师，就像是你简历上的作品集一样，使用任何你认为能产出最佳效果的工具或技术。你拥有完全的创作自由，优先追求卓越的视觉设计、大胆的艺术指导、引人注目的构图和富有力量的动态表现，让每一秒都有价值，全力以赴
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131760922050093200"></a>

## 手绘动画电影主视觉的全过程

[← 画廊](gallery.md#motion) · [@ishizuka_kaito](https://x.com/ishizuka_kaito/status/2131760922050093200) · [▶ 55 秒](https://motionvideo.xyz/videos/ishizuka_kaito-3a4b6a) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ishizuka_kaito-3a4b6a.md)

**提示词原文**

```text
まず日本のアニメ映画のキービジュアル風画像生成してください。 次に、ペンタブレットで描く前提で必要に応じて回転させながら手書きした場合のタイムラプス動画を完全に正しい順序で描画した動画を作ってください
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131816958693986696"></a>

## 用 Python 做前卫配乐动效

[← 画廊](gallery.md#motion) · [@itnavi2022](https://x.com/itnavi2022/status/2131816958693986696) · [▶ 30 秒](https://motionvideo.xyz/videos/itnavi2022-8951e2) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/itnavi2022-8951e2.md)

**提示词原文**

```text
最高レベルのモーショングラフィックデザイナーとして、アバンギャルドでエキセントリックな凄いセンスの30秒間の音楽付きモーションピクチャーを全力で作成して。動画生成モデルは使わず、Pythonで作って
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131840571312656673"></a>

## 一笔笔画出《洛神赋》里的仕女

[← 画廊](gallery.md#motion) · [@ladeng07](https://x.com/ladeng07/status/2131840571312656673) · [▶ 作品](https://motionvideo.xyz/videos/ladeng07-bd8624) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ladeng07-bd8624.md)

**提示词原文**

```text
请你用Dot的内置GPT 6.3 astra子代理执行：首先，请根据《洛神赋》生成一幅中国国画仕女图。然后，制作一段视频，完整、正确地按顺序展示毛笔绘制这张图片的过程，做成延时摄影视频
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131681238985715963"></a>

## 中国女孩肖像的手绘延时

[← 画廊](gallery.md#motion) · [@_aizjj](https://x.com/_aizjj/status/2131681238985715963) · [▶ 55 秒](https://motionvideo.xyz/videos/_aizjj-139180) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/_aizjj-139180.md)

**提示词原文**

```text
首先，生成一张符合东方审美、眉眼温柔、气质清婉的中国女孩图片。然后，假设这张图片是手绘的，请按照完全正确的绘画顺序，制作一段延时绘画视频。9:16 竖屏构图。
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131689999154475052"></a>

## 动效设计师的半分钟求职短片

[← 画廊](gallery.md#motion) · [@esrhengwu](https://x.com/esrhengwu/status/2131689999154475052) · [▶ 30 秒](https://motionvideo.xyz/videos/esrhengwu-f99ff7) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/esrhengwu-f99ff7.md)

**提示词原文**

```text
制作一支充满动感的30秒MG动画视频，充分展现你作为顶级动效设计师的创意、审美和动画制作能力，就像这是你用来求职的个人作品集短片。全力以赴。
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131478946982297738"></a>

## 鹈鹕骑车的SVG平面动画

[← 画廊](gallery.md#motion) · [@emptiset](https://x.com/emptiset/status/2131478946982297738) · [▶ 13 秒](https://motionvideo.xyz/videos/emptiset-e87bc3) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/emptiset-e87bc3.md)

**提示词原文**

```text
创建一个 HTML，内容是 SVG 绘制一个鹈鹕骑自行车的 2D 动画，不需要任何测试，不要有任何限制
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131689727858479281"></a>

## 金色羽毛的光影实验

[← 画廊](gallery.md#motion) · [@ProofOfVibe_HQ](https://x.com/ProofOfVibe_HQ/status/2131689727858479281) · [▶ 48 秒](https://motionvideo.xyz/videos/proofofvibe_hq-2d9679) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/proofofvibe_hq-2d9679.md)

**社区收录**

```text
我想做一个非常有艺术感的视频，用纯代码制作，但要非常精致，充满艺术格调，带着一点神圣感，不拘于是什么形式。你可以充分发挥你的想象力，给我一个惊喜。
我不急于看到结果。请给自己充分的时间进行创作、试验、渲染、自我审视和反复迭代。你可以随时推翻自己的设计，重新构思。不要满足于完成任务，请以一部能够让观众主动分享、反复观看的作品为目标。
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131667096740245705"></a>

## 不用一句话，让人看见爱

[← 画廊](gallery.md#motion) · [@TheXSami](https://x.com/TheXSami/status/2131667096740245705) · [▶ 48 秒](https://motionvideo.xyz/videos/thexsami-3e2174) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/thexsami-3e2174.md)

**提示词原文**

```text
show me what love looks like without words
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131657930491756614"></a>

## 日漫少女的速绘过程

[← 画廊](gallery.md#motion) · [@alancryptoX](https://x.com/alancryptoX/status/2131657930491756614) · [▶ 作品](https://motionvideo.xyz/videos/alancryptox-6556d5) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/alancryptox-6556d5.md)

**社区收录**

```text
Trước tiên, hãy tạo một cô gái dễ thương theo phong cách anime Nhật Bản bằng công cụ tạo ảnh. Tiếp theo, hãy tạo một video quay nhanh quá trình vẽ tay bức ảnh đó, với các bước được vẽ theo đúng thứ tự hoàn toàn.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131498627575206211"></a>

## 希腊烤肉卷的食材自动叠起

[← 画廊](gallery.md#motion) · [@TassosMorfis](https://x.com/TassosMorfis/status/2131498627575206211) · [▶ 15 秒](https://motionvideo.xyz/videos/tassosmorfis-c97130) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/tassosmorfis-c97130.md)

**社区收录**

```text
Make me a 3D video that shows how a gyro is assembled. I do not want to see the hands of someone making it : just the ingredients as they layer in
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131772714818142470"></a>

## 手绘稲沢歩実的啦啦队造型

[← 画廊](gallery.md#motion) · [@Februar_dd](https://x.com/Februar_dd/status/2131772714818142470) · [▶ 作品](https://motionvideo.xyz/videos/februar_dd-2e6589) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/februar_dd-2e6589.md)

**社区收录**

```text
まず画像生成で稲沢歩実のチア衣装の膝から上のイラストを生成してください。画像はCFGが高過ぎない、線のすっきりした画像です。次に、その画像を手書きした場合のタイムラプス動画を、実際の動画を参考に正しい順序で描画した動画を作ってください
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131702208576237673"></a>

## 从白纸到肖像的逐笔延时

[← 画廊](gallery.md#motion) · [@Rieizo](https://x.com/Rieizo/status/2131702208576237673) · [▶ 作品](https://motionvideo.xyz/videos/rieizo-8ecf8e) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/rieizo-8ecf8e.md)

**社区收录**　肖像参考

```text
添付画像をお手本に、白紙からデジタルブラシで絵を描き、その制作過程をタイムラプス動画にしてください。

元画像の貼り付け、部分的な転写、フェードによる復元は禁止。

元画像を分析して、筆の位置・太さ・向き・形状・色を計算し、単色のブラシストロークだけを積み重ねて再現してください。

プロのイラストレーターのように、下描き、下塗り、陰影、細部、ハイライトの順で描画すること。

全ストロークを記録し、元画像がなくても白紙から同じ絵を再描画できるようにしてください。
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131576920127263116"></a>

## 骑车鹈鹕的三维动画

[← 画廊](gallery.md#motion) · [@hungryturbo](https://x.com/hungryturbo/status/2131576920127263116) · [▶ 22 秒](https://motionvideo.xyz/videos/hungryturbo-f85225) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/hungryturbo-f85225.md)

**提示词原文**

```text
创建一个HTML，内容是一个鹈鹕骑自行车的3D动画。
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131947466732003838"></a>

## 从起稿到完稿画出动漫女孩

[← 画廊](gallery.md#motion) · [@catboy1006](https://x.com/catboy1006/status/2131947466732003838) · [▶ 作品](https://motionvideo.xyz/videos/catboy1006-01ed4d) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/catboy1006-01ed4d.md)

**社区收录**

```text
首先，请生成一张日式动漫风格的可爱女孩图片。然后，制作一段视频，完整、正确地按顺序展示手绘这张图片的过程，做成延时摄影视频，在视频过程中要模仿人类画手的一些操作，比如说旋转、放大等动作
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131984131949314233"></a>

## 让原图慢慢变成水彩画

[← 画廊](gallery.md#motion) · [@glum_ai](https://x.com/glum_ai/status/2131984131949314233) · [▶ 15 秒](https://motionvideo.xyz/videos/glum_ai-d82bcc) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/glum_ai-d82bcc.md)

**提示词原文**　参考图

```text
この画像をスタートにして水彩画に変わっていく
タイムラプス動画を作って
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131569953522561074"></a>

## 用SVG画骑自行车的鹈鹕

[← 画廊](gallery.md#motion) · [@Cryptoyangx](https://x.com/Cryptoyangx/status/2131569953522561074) · [▶ 作品](https://motionvideo.xyz/videos/cryptoyangx-733948) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/cryptoyangx-733948.md)

**社区收录**

```text
Create a self-contained HTML file with a 2D SVG animation of a pelican riding a bicycle.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131640944218997087"></a>

## 手绘 Ally 的延时录像

[← 画廊](gallery.md#motion) · [@Naoya_Hishida](https://x.com/Naoya_Hishida/status/2131640944218997087) · [▶ 60 秒](https://motionvideo.xyz/videos/naoya_hishida-4e7bdd) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/naoya_hishida-4e7bdd.md)

**提示词原文**　角色资料

```text
画像生成を使わずに手書きでAllyを描いてタイムラプス撮って
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131901922080686496"></a>

## 分十二层还原一幅画的手绘过程

[← 画廊](gallery.md#motion) · [@EvoLinkAi](https://x.com/EvoLinkAi/status/2131901922080686496) · [▶ 作品](https://motionvideo.xyz/videos/evolinkai-de3b99) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/evolinkai-de3b99.md)

**社区收录**　参考画作

```text
create a timelapse video showing the drawing process as if that image were being drawn by hand, in the exact correct order.
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131715381563965706"></a>

## 把照片变成日漫手绘延时

[← 画廊](gallery.md#motion) · [@derek_wall90176](https://x.com/derek_wall90176/status/2131715381563965706) · [▶ 作品](https://motionvideo.xyz/videos/derek_wall90176-dbd3ce) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/derek_wall90176-dbd3ce.md)

**社区收录**　参考照片

```text
请你根据我给你的图片内容，首先，转换成日式动漫风格的平面图片。然后，制作一段视频，完整、正确地按顺序展示手绘这张图片的过程，做成延时摄影视频。
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131487133395476977"></a>

## 鹈鹕踩单车的二维动画

[← 画廊](gallery.md#motion) · [@Mingye_ovo](https://x.com/Mingye_ovo/status/2131487133395476977) · [▶ 作品](https://motionvideo.xyz/videos/mingye_ovo-93e2d6) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/mingye_ovo-93e2d6.md)

**社区收录**

```text
制作鹈鹕骑车的SVG2D动画
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131969848372518988"></a>

## 把一段读书录音变成视频

[← 画廊](gallery.md#motion) · [@DavidqqCrypto](https://x.com/DavidqqCrypto/status/2131969848372518988) · [▶ 作品](https://motionvideo.xyz/videos/davidqqcrypto-95d651) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/davidqqcrypto-95d651.md)

**社区收录**　读书录音

```text
用我这段读书音频做一个视频。
```

[↑ 返回动效与手绘](gallery.md#motion)

---

<a id="p-2131550601389412660"></a>

## 雷声和轰鸣点亮霓虹声波

[← 画廊](gallery.md#music) · [@imikerussell](https://x.com/imikerussell/status/2131550601389412660) · [▶ 15 秒](https://motionvideo.xyz/videos/imikerussell-2b16ae) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/imikerussell-2b16ae.md)

**社区收录**　Firefly MCP

```text
Use the Firefly MCP to generate three sound effects: a deep cinematic boom, a glassy riser and a thunderstorm. Then make a 15-second video where neon audio waveforms and spectrum bars react to those exact sounds, in sync, with the sounds as the soundtrack. 3840x2160, 30 fps, saved as waveform.mp4 in this folder. One go, no questions.
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131709164116492486"></a>

## FRACTURE 电子乐激光秀

[← 画廊](gallery.md#music) · [@pimenov](https://x.com/pimenov/status/2131709164116492486) · [▶ 30 秒](https://motionvideo.xyz/videos/pimenov-605776) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/pimenov-605776.md)

**社区收录**

```text
Создай FRACTURE — 30-секундное фестивальное лазерное шоу и оригинальный жёсткий бростеп в одном автономном Python-скрипте. С нуля синтезируй ударные, саб F1, рычащий FM-бас с подвижными формантами и металлический ответный рифф.150 BPM, фа минор. Первый дроп на 6,4 с, брейк на 12,8 с, темнота с 15,6 с. На 16-й секунде дай второй, более тяжёлый дроп с триолями и впервые раскрой всю ширину сцены. На 28,8 с последний удар, лучи в точку, хвост до 30 с. Неподвижный вид из центра зала. Подвесной расколотый кристалл, чёрная сцена,
реалистичная дымка, отражения на полу и тёмные силуэты зрителей. 12 лазерных проекторов, 32 подвижных прожектора и 24 контровых источника. От синего и изумрудного перейди к красному и ледяному белому. Светом и музыкой управляет единая партитура. Без готовых медиа, шрифтов, семплов и сетевых сервисов. Проверь звук и изображение, исправь слабые места. Экспортируй MP4 4K и 1080p при 60 кадрах/с и WAV 24 бит 48 кГц. Сохрани исходник и все результаты в одном ZIP.
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131973104763310367"></a>

## 从深夜到清晨的像素便利店

[← 画廊](gallery.md#music) · [@mmmryo](https://x.com/mmmryo/status/2131973104763310367) · [▶ 240 秒](https://motionvideo.xyz/videos/mmmryo-e91519) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/mmmryo-e91519.md)

**提示词原文**

```text
Lo-FiなMVを作って。不可思議が多い街の話し。夜から朝にかけての物語。シーンはコンビニの中から外、駅などに移っていくけど、最後のサビでコンビニの中に戻る。フォントの選択にこだわって。ゆるい雰囲気を残す。
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131985164964348211"></a>

## 歌词堆成城市又在副歌炸开

[← 画廊](gallery.md#music) · [@noel_ai_lab](https://x.com/noel_ai_lab/status/2131985164964348211) · [▶ 31 秒](https://motionvideo.xyz/videos/noel_ai_lab-bb71dd) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/noel_ai_lab-bb71dd.md)

**提示词原文**

```text
Suno MCPで曲を作って、その曲に合わせて歌詞を3Dの街にしてほしい。キックに合わせて文字が積み上がって、カメラが一気に引く。サビ直前に一瞬無音になって、サビで街ごと爆発するように
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131553235622375444"></a>

## 在银河上空演奏一件新乐器

[← 画廊](gallery.md#music) · [@ZryMiller](https://x.com/ZryMiller/status/2131553235622375444) · [▶ 30 秒](https://motionvideo.xyz/videos/zrymiller-c55cf3) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/zrymiller-c55cf3.md)

**社区收录**　Blender

```text
$x-video

 I want you to make a unique and creative instrument, write a full song with it and record a 30 second video of it playing above the galaxy. It should be other wordly and like nothing that has ever been created. Everything should be hyper realistic. only use Astra 6.3 max subagents and judges. This should blow my mind
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131985524554617152"></a>

## 凌晨便利店和车站的都市怪谈

[← 画廊](gallery.md#music) · [@mmmryo](https://x.com/mmmryo/status/2131985524554617152) · [▶ 189 秒](https://motionvideo.xyz/videos/mmmryo-d13dda) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/mmmryo-d13dda.md)

**提示词原文**　自备歌曲

```text
この曲でMVを作って。

モーショングラフィックをフル活用。動きは速めにダイナミックに。ジャパニーズアニメーションのような絵柄。  

歌詞解説
人類と怪異がテーマの世界。舞台はAM2:00のコンビニ、AM4:00の駅。登場する怪異は「くちさけ女」「人面犬」「てけてけ」「赤い紙、青い紙」「きさらぎ駅」「メリーさん」「エレベーターで異世界に行く方法」。主人公はこれらを「みないふり、しらないふり」としながら、受け入れてる。しかし最後のほうで「それでも たまには レジのはしに にくまん はんぶん おいとくよ」と、コミュニケーションをとる姿勢。
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131739671604723978"></a>

## 把 Astra 热梗唱成动漫说唱

[← 画廊](gallery.md#music) · [@blueskylh1](https://x.com/blueskylh1/status/2131739671604723978) · [▶ 170 秒](https://motionvideo.xyz/videos/blueskylh1-089905) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/blueskylh1-089905.md)

**社区收录**

```text
请为 GPT-6.3 ASTRA 制作一支惊艳的英文说唱 MV。

搜索 X 上关于 ASTRA 的热门评价、趣事和梗，融入歌词，要求押韵巧妙、有记忆点，兼具幽默与情感，避免写成产品宣传片。

使用 Suno 创作音乐，融合 Hip-Hop、电子音乐、小提琴和男女声交替说唱。

视觉采用日系潮流动漫风格，以电光蓝、荧光黄、黑白为主色，结合高对比漫画、动态排版、运镜、动作表演、分镜转场和节奏卡点。

设计两位具有辨识度的原创男女主角，根据歌词构思完整剧情。使用 ImageGen 生成高质量角色和场景，确保人物造型一致。动作关键帧尽量独立高清生成，禁止低分辨率九宫格直接放大，必要时使用 Real-ESRGAN 进行四倍超分辨率修复。

使用代码实现动态图形与动画，根据实际音乐逐句对齐英文字幕、鼓点、动作和转场。

不要做成 PPT 式图片轮播，也不要使用简陋的几何纸片人。

最终交付一支完整的 1080P、30FPS、有音乐、有剧情、有视觉冲击力的 MP4 成片。请自主完成制作并检查画质，直到达到可发布的水准。
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131595344773570827"></a>

## OVRBYTE登台打碟

[← 画廊](gallery.md#music) · [@WeedleChamp](https://x.com/WeedleChamp/status/2131595344773570827) · [▶ 64 秒](https://motionvideo.xyz/videos/weedlechamp-e87de3) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/weedlechamp-e87de3.md)

**提示词原文**

```text
Make yourself a dubstep character like Marshmello. And then make some sick dubstep animating your character playing it
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131743654067007821"></a>

## 跟着歌谣背元素符号

[← 画廊](gallery.md#music) · [@Ayu_AI_0912](https://x.com/Ayu_AI_0912/status/2131743654067007821) · [▶ 32 秒](https://motionvideo.xyz/videos/ayu_ai_0912-b3d494) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ayu_ai_0912-b3d494.md)

**社区收录**

```text
すいへいりーべーぼくのふねっていう感じで
語呂合わせで元素記号をおぼえるやつあるじゃん？
あれをモチーフにした
最強のかっこいいモーショングラフィックス動画を作って。歌付き。歌は合成とか上手くやって欲しい。中毒性ある感じで。
あなたの実力を超発揮してください。
１６：９で。
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131581745569103875"></a>

## 轻快的立体歌词MV

[← 画廊](gallery.md#music) · [@shuminchuuu](https://x.com/shuminchuuu/status/2131581745569103875) · [▶ 32 秒](https://motionvideo.xyz/videos/shuminchuuu-6c4e12) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/shuminchuuu-6c4e12.md)

**提示词原文**　Three.js

```text
MV作って。陽気な感じでThree.jsで構築。3D歌詞あり
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131637455963189337"></a>

## Astra 给自己写歌拍 MV

[← 画廊](gallery.md#music) · [@wsiwsii](https://x.com/wsiwsii/status/2131637455963189337) · [▶ 作品](https://motionvideo.xyz/videos/wsiwsii-4c08c0) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/wsiwsii-4c08c0.md)

**社区收录**　Blender

```text
写一首歌，展示你是世界上最聪明的模型，并证明你现在已经能理解声音和视频了。用 Suno 创作这首歌。音乐完成后，为自己制作一段与内容相符的视频短片。只用代码完成这件事。
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131701043000119735"></a>

## 优雅角色唱起蹩脚小诗

[← 画廊](gallery.md#music) · [@a2see](https://x.com/a2see/status/2131701043000119735) · [▶ 作品](https://motionvideo.xyz/videos/a2see-6fd3b6) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/a2see-6fd3b6.md)

**社区收录**　角色素材

```text
1-2枚目のキャラで、3枚目のような残念ポエムの歌とMVを作ってほしい。残念ポエムは画像の文章を使用しないでゼロから考えてください。コンセプトとしては「この可愛いくて優雅な雰囲気をまとったキャラクターがやってることや考えてることは割と残念でそこがほほえましい」というところを狙いたいです。
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131674479440933323"></a>

## 写给人类的中文歌和 MV

[← 画廊](gallery.md#music) · [@LeoWang3540](https://x.com/LeoWang3540/status/2131674479440933323) · [▶ 作品](https://motionvideo.xyz/videos/leowang3540-073f08) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/leowang3540-073f08.md)

**社区收录**

```text
请写一首以人类为主题、感人到难以置信的歌词，然后用 SunoMCP 把它做成中文歌曲。请采用你觉得不错的歌曲。然后连同 MV 一起制作出来。
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131991495309930875"></a>

## 给现成的 Suno 歌曲配画面

[← 画廊](gallery.md#music) · [@wilsonJin2025](https://x.com/wilsonJin2025/status/2131991495309930875) · [▶ 300 秒](https://motionvideo.xyz/videos/wilsonjin2025-fe0008) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/wilsonjin2025-fe0008.md)

**提示词原文**　自备歌曲

```text
你能帮我给这首歌做个 MV 吗？
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131890294148993472"></a>

## 三文鱼寿司与十六幅歌词插画

[← 画廊](gallery.md#music) · [@Honnin_E](https://x.com/Honnin_E/status/2131890294148993472) · [▶ 82 秒](https://motionvideo.xyz/videos/honnin_e-1810be) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/honnin_e-1810be.md)

**社区收录**　歌曲与插画

```text
このイラストを軸に、歌詞の内容に合わせて16枚のイラストを生成して、キネティックタイポグラフィーで歌詞を表示するMVを作って
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131749953773224077"></a>

## 为个人喜好定制一支 MV

[← 画廊](gallery.md#music) · [@j_aiel](https://x.com/j_aiel/status/2131749953773224077) · [▶ 99 秒](https://motionvideo.xyz/videos/j_aiel-4be241) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/j_aiel-4be241.md)

**提示词原文**　个人偏好

```text
僕の好きそうな音楽とMV作って
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131902168026497205"></a>

## 跟着 Suno 歌曲拍日漫 MV

[← 画廊](gallery.md#music) · [@REd8358](https://x.com/REd8358/status/2131902168026497205) · [▶ 作品](https://motionvideo.xyz/videos/red8358-67f8db) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/red8358-67f8db.md)

**社区收录**　自备歌曲

```text
添付した曲ファイルを解析して、この曲に合ったMVを作成してください。テイストは日本のアニメ風のキャラを用いたものにすること
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131685789813874816"></a>

## 用角色设定图拍关系性理论 MV

[← 画廊](gallery.md#music) · [@neiro_suno05](https://x.com/neiro_suno05/status/2131685789813874816) · [▶ 作品](https://motionvideo.xyz/videos/neiro_suno05-0fbf33) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/neiro_suno05-0fbf33.md)

**社区收录**　角色设定图

```text
キャラクターシートを自由に使って、『関係性理論』のMVを作って！
必要なら背景とかは自由に作って！
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131945636895535445"></a>

## 用上传的角色拍一支 MV

[← 画廊](gallery.md#music) · [@Catbeat5656](https://x.com/Catbeat5656/status/2131945636895535445) · [▶ 作品](https://motionvideo.xyz/videos/catbeat5656-12aa1b) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/catbeat5656-12aa1b.md)

**社区收录**　角色参考图

```text
添付のキャラを使ってあなたの力を見せつける最高のMVを作成して
```

[↑ 返回音乐与节奏](gallery.md#music)

---

<a id="p-2131659509307478475"></a>

## 用数学公式谱一首曲子

[← 画廊](gallery.md#music) · [@guriham_lab](https://x.com/guriham_lab/status/2131659509307478475) · [▶ 作品](https://motionvideo.xyz/videos/guriham_lab-240ae8) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/guriham_lab-240ae8.md)

**社区收录**

```text
数式を使って、音楽を作って
```

[↑ 返回音乐与节奏](gallery.md#music)

---

[回到画廊](gallery.md)
