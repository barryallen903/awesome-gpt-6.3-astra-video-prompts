# GPT-6.3 Astra · 三维世界

[全部画面](gallery.md) · [首页](README.md) · [来源与标记](sources.md#motionvideo)

「提示词原文」已在发帖正文中找到。「社区收录」保留公开整理页的文字。请先检查引用的素材、权限和渲染用量。

<a id="p-2131988989913731563"></a>

## 人类消失百年后的北京国贸

[← 画廊](gallery.md#world) · [@wsiwsii](https://x.com/wsiwsii/status/2131988989913731563) · [▶ 60 秒](https://motionvideo.xyz/videos/wsiwsii-178a14) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/wsiwsii-178a14.md)

**社区收录**　Blender

```text
使用 Blender，以照片级真实的质量，将「人类消失 100 年后的北京国贸 CBD 核心区」重建为一个完整、可信、可从不同机位拍摄的三维世界。

先深入研究真实的地理与建筑细节：北京东三环国贸桥多层立交结构、央视总部大楼（“大裤衩”）标志性的倾斜悬挑几何比例与斜交网状玻璃幕墙、中国尊与周边摩天楼群的天际线关系，以及真实的北京街头元素（绿底白字高架路牌、国贸地铁站出入口、京牌报废公交车与私家车、倒伏生锈的共享单车、白色交通护栏、红绿灯和商铺残骸）。

同时基于华北气候，严谨还原人类消失 100 年后的自然演替与风化规律：沥青路面冻融龟裂并长出野草、灌木和成片刺槐/构树；爬山虎与藤蔓攀附在残破的玻璃幕墙和立交桥墩上；大面积幕墙玻璃碎裂、窗框锈蚀、混凝土表面出现水渍、青苔、剥落与风沙积灰；低洼路面形成浑浊积水坑，倒映天空与楼宇。

场景中不要出现任何人物或大型动物，但必须保留强烈的时间跨度与曾经繁华过的痕迹：歪斜褪色的“国贸桥 / 东三环”指示牌、被树枝穿透的报废车厢、立交桥上停滞百年的拥堵车阵、微风中轻轻晃动的残破条幅和树叶，以及丰富的近景碎屑与环境细节。

制作一段 60 秒的 4K（24fps）电影级航拍与低空穿梭视频，质感参考 BBC《地球脉动》实拍纪录片：镜头从长满青苔、积水的国贸街头与废车阵中低空起步，穿过藤蔓垂挂的国贸立交桥，贴近残破的玻璃幕墙缓缓拉升，最终展现央视大楼、中国尊与整个国贸 CBD 被北方荒野森林吞没的宏大全景。充分追求建筑结构、植被层次、金属锈蚀、碎玻璃折射、积水反射、华北清晨侧逆光、空气透视、微风动态和真实无人机镜头阻尼的物理真实感。整个场景必须建立在真实三维空间之上，严禁使用只服务于单一镜头的假透视、平面贴图或二维拼接。

请充分利用持续模式与多个子 Agent，自主完成资料调研、建模、植被分布、材质与光照搭建、试渲染、审查、对比与反复迭代。让不同的子 Agent 分别从「北京国贸真实地标还原度」「百年风化与北方植物生态合理性」「材质/锈蚀/玻璃/积水细节」「自然光照与空气透视」「镜头语言与整体实拍感」五个角度严厉批评当前结果，找出所有暴露 CG 感的破绽并持续修改，直到最终画面仿佛真的有人带着电影摄影机和无人机，在人类消失一百年后的清晨实拍下了这段影像。

最终交付：完整的 Blender 工程文件、最终成片视频，以及每轮迭代的关键问题与改进记录。
```

> 先看近处的立交桥，再看远处的楼群。两层都要经得住换机位。整理页的行末转义符已还原为正常换行。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131831711222710641"></a>

## 微缩海湾，船怎样跟着浪走

[← 画廊](gallery.md#world) · [@TraffAlex](https://x.com/TraffAlex/status/2131831711222710641) · [▶ 50 秒](https://motionvideo.xyz/videos/traffalex-52de85) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/traffalex-52de85.md)

**社区收录**　Three.js

```text
Create a single self-contained HTML file (three.js via CDN, ES modules, no build step, no external assets — everything procedural) that renders a slowly rotating low-poly 3D diorama of SUNSLICE COVE, a lively tropical beach in the last golden hour before sunset. A glassy turquoise wave curls across the foreground. Beyond it, two little boats rock at a timber jetty, friends gather at a beachside grill and the first lanterns glow beneath the palms. Present it as a hand-crafted collector's miniature viewed from an isometric-like 3/4 angle against a seamless sunlit ivory background.

SCENE / ART DIRECTION
- Compose the opening view in three layers: a luminous sea in the front-left, a crescent of apricot sand sweeping to the right, and a loose canopy of palms framing the gathering at the back. Place a vermilion lifeguard tower on the upper third, silhouetted against empty space. Leave a sightline between the palms and the tower so the little fire is visible from the very first frame.
- Base and cutaway: Cut the beach into a 22 x 19 block. Expose bands of pale dry sand, darker wet sand and honey sandstone. Continue the lagoon down both open edges with matching translucent blue faces. Let the sloping seabed, a submerged rock shelf, rippled sand and tiny shells show through the section. The water surface must meet the cut faces cleanly from every angle.
- Make the sea the star. Grade it from rich petrol blue at the deep corner through luminous turquoise to clear pale mint over the shallows. Let sunlight break into short, irregular slivers across the facets. Cast a delicate moving net of caustics onto the sand below. Keep a broad stretch of open water between the viewer and the crest so the colour and depth are easy to appreciate.
- Hero wave: Build a long diagonal swell as a continuous tapered ribbon with 12–16 vertices around its cross-section. Lift the middle into a hollow, translucent jade curl with a deep peacock throat and a thin sunlit lip. Let one shoulder crumble into whitewater while the other melts smoothly into the sea. Trace the crest with broken ivory lace, a few windblown flecks of spray and little windows of blue between streaks of foam. No rows of white spheres, solid white tubes or uniform sine ripples.
- Sheltered landing: At the calm far end of the crescent, tuck a short weathered jetty behind a low outcrop of warm rock, well away from the breaking wave. Moor a lemon-yellow skiff with a cream interior and a smaller coral-red fishing boat. Give them curved hulls, painted gunwales, wooden benches, coiled rope, rubber fenders and a pair of oars. A turquoise rental hut with a striped canvas awning, two colourful jet skis at a low floating pontoon and a rack of life jackets completes the little harbour. Keep the boats small enough that the sea still dominates.
- Beach buffet: Build an open-sided timber food shack on the rear dune with a woven palm roof, faded coral shutters and a long serving counter. Under the awning, show a cook turning skewers on a grill, a tray of pineapple wedges, chilled bottles in an ice tub and a stack of colourful enamel plates. Set two mismatched picnic tables barefoot-close to the sand. Hang a slack string of warm globe lights from the roof to a nearby palm.
- Fire circle: Farther back, in a clear patch of sand away from the roof and foliage, arrange a low ring of stones, charred logs and glowing coals. Three adult friends sit on driftwood benches, leaning in to roast food on long sticks. One turns a skewer while another lifts a toasted bite to inspect it. Keep the flames small and amber, with a soft pool of light on their faces and the sand. A thin wisp of smoke drifts out over the dunes.
- Beach life: Populate the cove with about 14–18 distinctly posed adults. All people are adults; no children, school, lessons or instructors. A couple strolls ankle-deep along the waterline, a deckhand catches a mooring line, a guest fastens a life jacket, two friends carry cold drinks from the buffet and a group chats beneath two striped parasols. Include the cook, the fire circle and a lifeguard in the total. Vary silhouettes, skin tones, swimwear, linen shirts, hats and gestures. Arrange people in small groups with clear paths between them rather than evenly scattering figures across the sand.
- Environment and small discoveries: Give the tower splayed stilts, cross braces, a shaded lookout, exterior steps and a windsock. Arc six crooked coconut palms over the sand with individually folded fronds. Scatter sea grapes, driftwood and dune grass in sheltered patches. Add paired footprints darkening near the wash, sandals beside a folded towel, a gull perched on a piling and a sleeping dog in the tower's striped shadow.
- Style: crisp faceted forms (flatShading: true), small bevels catching sunlight, matte painted wood and a few selective glossy accents. Use warm honey light, cool violet-blue shadows and saturated tropical midtones. Keep it bright enough to see through the water; the fire and lanterns are warm accents, not a night scene. Finish the rear and side views to the same standard as the opening shot.

ANIMATION
- Rotate a single parent group containing the entire exhibit, including its base, around the vertical Y axis once every 48 seconds. Keep the camera and studio lights stationary until the viewer interacts. Start mid-action with a fully formed curl, sunlight on the yellow hull and the fire already glowing.
- Signature motion: Over 11 seconds a swell lifts out of deeper water, steepens, peels along the shore from left to right, folds over and spills into a thin expanding fan of wash. Let the water run farther up the sand in shallow scallops, pause, then draw back in narrow streaks, leaving a glossy band of wet sand that slowly fades. Stagger two ribbons and soften them at birth and collapse so the sea never resets visibly. Tie foam, spray and shoreline wetness to the same local wave phase.
- In the protected inlet, use a much gentler swell. Sample the local water height at bow, stern and sides to drive each hull's bob, pitch and roll. Give the boats slightly different rhythms, let their mooring lines slacken and tighten, and keep the floating pontoon and jet skis in contact with the water.
- Bring the gathering to life with small, readable gestures: the cook turns a skewer, friends raise glasses, a seated guest leans toward the fire and the couple walks a short stretch of shoreline before turning back. Animate feet to avoid sliding. Flicker the flame shapes and warm light subtly, send up an occasional ember and let the smoke follow the same breeze as the windsock, awnings and palm tips.
- A crab darts sideways out of the advancing wash, pauses with raised claws, then returns. Send a pair of tiny silver fish through the moving caustics in the cut face.
- Use elapsed time and smooth periodic motion, not frame counts. Keep moving parts, particles and local lights in exhibit coordinates so the turntable never separates them from their surroundings. Recycle particles and stagger idle gestures to avoid mechanical synchrony.

RENDERING
- Use WebGLRenderer with antialiasing, sRGB output, ACESFilmic tone mapping and PCFSoftShadowMap. Light the miniature with a warm directional key (2048 shadow map, tightly fitted frustum, gentle normal bias), soft hemisphere fill and a faint rim light that catches the wave lip. Use one short-range non-shadow-casting point light for the fire and emissive materials for the lanterns. Add a soft contact shadow under the base and a subtle vignette, keeping the miniature sharp.
- Use an orthographic camera starting around 31 degrees above the horizon. Fit the full swept bounds, including the highest moving element and the diagonal of the base, with comfortable margins in portrait and landscape. OrbitControls with damping, zoom and rotation enabled, pan and autoRotate disabled; prevent viewing from below the base. Handle resize and cap devicePixelRatio at 2.
- Overlay only a small, elegant, letter-spaced serif title “SUNSLICE COVE” in the top-left corner, with “Salt air, woodsmoke & the evening tide” beneath it. Use system fonts and sufficient contrast against the background. Keep the text fixed, outside the silhouette and unobtrusive.
- Aim for smooth real-time playback under ~300k visible triangles. Instance repeated details, batch compatible static geometry and avoid allocations in the render loop. Keep translucent layers sparse, sort them deliberately and avoid coplanar surfaces.

CODE REQUIREMENTS
- Everything in one HTML file. Pin three.js r160+ and its addons to the same CDN version via an importmap. Import OrbitControls as an ES module. No downloaded models, images, fonts or additional libraries.
- Generate all geometry, colours and textures in code using seeded randomness, procedural meshes, canvas textures or shaders. Use a consistent scale and make every visible contact, joint and support believable.
- Organise the code into focused functions for shoreline signed distance, water height, curling wave sections, foam and wash masks, palm fronds, tower joinery, boat hulls and moorings, rental hut, buffet, fire circle, adult figures and gestures, plus shared materials, lighting, controls, resize and the animation loop.
- Output only the complete runnable HTML file, no Markdown fences or explanation.

The memorable frame: look through the sunlit green curl to the little yellow boat rocking in still water beyond it. Across the sand, the scarlet tower casts a long striped shadow and a handful of friends turn their skewers over the fire. Keep the foreground spacious, the shoreline lively and the whole cove visible at once.
```

> 用程序描述海湾。重点读小船的起伏怎样跟随它所在位置的波相，暂停检查船底是否穿过浪面。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131613273611247986"></a>

## 盛夏海上列车，第二轮改质感

[← 画廊](gallery.md#world) · [@alin_zone](https://x.com/alin_zone/status/2131613273611247986) · [▶ 60 秒](https://motionvideo.xyz/videos/alin_zone-3d0f7b) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/alin_zone-3d0f7b.md)

**2 轮记录**　Blender

**1 / 2**

```text
《海上列车》｜日漫电影级动画 Prompt

使用 Blender，以顶级日本动画电影的制作水准，构建一个完整、细腻、充满夏日气息与浪漫幻想色彩的「海上列车」三维世界。想象在一个盛夏的傍晚，一列略显老旧的复古列车，沿着一条延伸至海平线尽头的铁轨，在广袤无垠的浅蓝色海面上缓缓行驶。天空中漂浮着巨大的洁白积雨云，远处是若隐若现的岛屿、灯塔与沿海小镇，海水倒映着天空与列车，整个世界仿佛只剩下天空、大海和这列驶向远方的列车。

深入研究日本剧场版动画的美术表现、手绘背景、色彩设计、光影关系、云层绘制、水面表现、空气透视、动画节奏与电影镜头语言，以及日本沿海铁路、复古列车、无人车站、海边小镇、电线杆、铁路信号灯、轨道结构和车厢内部的真实细节。将真实可信的三维空间结构与极致细腻的日式手绘动画美学相结合，让每一帧画面都拥有可以直接作为动画电影海报的构图与艺术表现力。

【世界与场景设计】

海上铁路建立在接近海面的低矮路基上，部分枕木被清澈的浅海淹没，铁轨略高于水面，视觉上仿佛列车直接行驶在大海之上。沿途零星分布着被海水包围的电线杆、略有锈迹的铁路信号灯、孤独的海上站台、废弃的木质栈桥、水面下隐约可见的旧建筑遗迹，以及远处被绿色植被覆盖的小岛。

设计一列具有昭和时代气息的复古列车，采用奶油白与复古朱红色相间的车身，拥有圆润的车头、金属窗框、略微褪色的车漆、细小的锈迹、玻璃反光、机械结构与温暖的车厢灯光。车厢内部拥有深绿色绒布座椅、木质地板、金属行李架、白色吊环、老式电风扇、薄纱窗帘、泛黄的沿线地图与具有年代感的日文广告。

场景中不需要出现任何人物，但必须保留强烈的生活痕迹与刚刚有人活动过的证据。例如座椅上遗落的草帽、喝了一半的玻璃瓶汽水、翻开一半的书籍、随风轻轻摆动的白色窗帘、放在行李架上的旧皮箱、车窗边晃动的吊环，以及无人站台上仍在转动的风车、自动售货机、长椅和被海风吹起的时刻表。

让整个世界拥有一种温柔、安静、略带孤独与怀旧感的氛围，仿佛某个永远不会结束的夏天。

【美术风格与光影】

整体采用高质量日本剧场版二维手绘动画风格，结合 Blender 的三维建模、非真实感渲染（NPR）、赛璐璐着色、手绘纹理、精细描线与绘画式光影表现。

天空使用通透且富有层次的夏日蓝色，巨大的积雨云拥有丰富的明暗结构，云层边缘被阳光照亮，呈现细腻的暖白色与淡金色轮廓。海水从近处透明的青绿色逐渐过渡到远处深邃的蔚蓝色，水面拥有细碎的波纹、流动的反射、轻微的折射以及如同碎钻般闪烁的阳光。

阳光穿过车窗，在座椅、地板与车厢墙壁上投射出不断移动的光斑与阴影。随着列车前进，画面从明亮通透的盛夏午后逐渐过渡到温暖的金色黄昏，天空染上橙粉色、淡紫色与深蓝色，车厢内的暖黄色灯光逐渐亮起，海面倒映出绚丽的晚霞。

充分追求日式动画特有的色彩通透感、光影层次、手绘质感、空气感与情绪感染力。避免廉价的三维卡通渲染、塑料质感、机械式描边、过度饱和、过量泛光以及明显的游戏引擎画面感。

【环境动态与物理细节】

整个世界必须始终处于细微而自然的运动之中。

列车行驶时具有真实的车轮转动、转向架运动、车厢轻微起伏与连接处晃动。海风吹动车厢内的窗帘与书页，吊环随着列车的运动轻轻摇摆。海面产生层层扩散的波纹，云朵缓慢移动，阳光随着云层遮挡发生微妙变化，海鸟掠过水面，远处的飞鸟群穿过天空，偶尔有小鱼跃出水面。

所有环境动态都需要具有统一的风向、速度、重力与惯性关系，让观众能够感受到海风的温度、夏日的阳光以及列车行驶时的微微震动。

【60 秒电影级分镜设计】

制作一段 60 秒、4K、24fps、16:9 的日漫电影级动画短片，采用舒缓、克制、富有诗意的镜头语言，给予每一个画面充分的呼吸空间。

00–08 秒｜夏日的起点

从一座被大海包围的无人车站开始。镜头贴近站台上的风车与野花，海风轻轻吹动它们。焦点缓慢转移，远处的复古列车停靠在站台旁，车门缓缓关闭，伴随着清脆的铃声，列车开始驶离车站。

08–18 秒｜驶向大海

镜头逐渐升高并向后拉远，第一次完整展现整个海上铁路的壮丽景象。列车沿着微微弯曲的铁轨驶向无边无际的大海，巨大的积雨云占据画面上方，天空与海面的倒影几乎融为一体。

18–28 秒｜与列车同行

采用贴近海面的低机位平行跟拍，镜头与列车保持相近的速度。前景的电线杆快速掠过，远处的岛屿缓慢移动，车窗不断映出蓝天白云，海鸟从镜头前方低空飞过，阳光在水面上闪烁。

28–38 秒｜空无一人的车厢

镜头切入车厢内部，沿着空荡荡的过道缓慢推进。白色窗帘被海风吹起，阳光穿过窗户落在绿色座椅上，翻开的书页轻轻颤动，玻璃汽水瓶折射出细碎的光芒。透过车窗，可以看到不断向后流动的大海与天空。

38–50 秒｜被晚霞染红的世界

通过自然的电影剪辑完成时间过渡，太阳逐渐接近海平线。镜头从列车侧后方缓慢环绕至高空，天空被橙红色与粉紫色的晚霞覆盖，列车内部亮起温暖的灯光，在海面上形成流动的金色倒影。

50–60 秒｜开往世界的尽头

采用固定的超远景构图，列车沿着笔直的海上铁轨逐渐驶向夕阳。两盏红色尾灯越来越小，几只海鸟从画面中飞过，海浪轻轻拍打着铁轨下方的路基。镜头停留数秒，让列车逐渐消失在海天交界处，画面自然淡出。

【声音与情绪设计】

为整个短片制作具有空间感的环境音效，包括列车规律的铁轨撞击声、远处的汽笛声、海浪声、海鸥鸣叫、海风穿过车窗的声音、车厢内部轻微的机械震动声，以及风铃与纸张翻动的声音。

配合原创的轻柔钢琴、弦乐与少量木管乐器配乐，音乐具有夏日、青春、回忆、离别与远方的情绪。保留适当的安静与环境留白，全程无需旁白、对白、字幕或任何额外文字。

【技术要求与持续迭代】

整个场景必须建立在真实、完整、空间关系一致的三维世界之上，允许摄影机自由穿行于列车内部、车顶、轨道、海面、车站与高空之间。不要依赖只服务于单一镜头的假透视、二维图片拼接、静态背景平移或简单的图片变形来模拟动画。

请充分利用持续模式与多个子 Agent，自主研究、设计、建模、材质制作、灯光调试、动画制作、渲染、审查、比较、修改并反复迭代。

让不同子 Agent 分别从日本动画美术指导、铁路结构、场景设计、手绘材质、云层与海水表现、环境动态、光影与色彩、电影分镜、声音设计及整体情绪感染力等角度批评当前结果，找出所有暴露廉价 CG 感、游戏感、AI 生成感以及破坏沉浸感的细节，并持续改进。

重点审查画面的时间连续性、描线稳定性、反射一致性、材质闪烁、物体穿模、镜头运动、环境动态与不同机位之间的空间关系。每轮迭代均需实际渲染关键帧与测试片段进行对比，避免仅凭代码或参数判断最终效果。

最终效果要仿佛这是一部耗费多年制作的日本动画电影中，最令人难忘的 60 秒。

让观众在看完之后，产生一种从未去过这个地方，却莫名开始怀念它的感觉。

最终交付完整的 Blender 工程、所有关联素材与纹理、可编辑的动画及摄影机轨道、最终 4K 视频、精选电影级关键帧壁纸，以及每轮迭代的关键改进记录。
```

**2 / 2**

```text
它看起来还是像个电子游戏。室内很假，室外和周围的环境也很假。想办法让它看起来像真实拍摄的影像，彻底消除渲染感。研究如何让场景变得真实，然后付诸实践，重新渲染。使用子Agent，把视频的不同片段交给它们，让它们判断是真是假，并解释原因。持续迭代，直到子Agent认为这些画面是真实的。在通过子Agent的测试之前，不要停止。
```

> 第一段设定海上列车，第二段是修改意见。作品帖明确展示了后续反馈，首轮文字按公开整理页收录。先约定轮次和渲染上限。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131951741973516431"></a>

## 亚特兰蒂斯沉没前的街市

[← 画廊](gallery.md#world) · [@AIloveU3333333](https://x.com/AIloveU3333333/status/2131951741973516431) · [▶ 30 秒](https://motionvideo.xyz/videos/ailoveu3333333-cdb105) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ailoveu3333333-cdb105.md)

**社区收录**　Blender

```text
■ 制作テーマ（ここだけ書き換える）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

アトランティス大陸が海に沈む前の、全盛期の文明都市を練り歩く一人称視点の旅。

白い大理石と青銅、黄金、透き通った水晶で構成された壮大な古代文明。
エメラルドグリーンの運河、巨大な神殿、円形都市、精緻な彫刻、豊かな植物、海と共存する建築。
古代文明と現代の科学では説明できない超高度な技術が融合している。

海から吹き込む風、水面の反射、太陽光、巨大建築の圧倒的なスケール感を感じられる映像。

本当にこの文明が存在し、自分がその場所を訪れて撮影しているような、写実的で没入感のある世界を作ってほしい。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 基本制作指示（以下は共通）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Blenderを使って、上記の世界を実際に練り歩くVlog風の連続カメラ映像を作ってください。

・カメラは一人称視点
・歩くスピードで連続的に前進
・自然な歩行の揺れと、時々周囲を眺めるような首振り
・フォトリアル寄りで、かつ幻想的
・Blender Cyclesでレンダリング
・必要な3Dモデル、テクスチャ、マテリアルは自分で生成、制作する
・画像生成AIの使用は遠景のみに限定する
・最初にレイアウトとカメラパスを作り、テストフレームをレンダリングする
・レンダリングした画像を自分で実際に確認しながら、photorealisticで魅力的な映像になるまで改善を続ける
・30〜60秒程度の映像として出力する

impress me.

自分で見て、考えて、直して、最高の状態にしてください。

実際に完成した動画を納品してください。
制作方法の説明やコードの提示だけで終了しないでください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 1. クリエイティブディレクション
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

あなたは映画監督、撮影監督、環境デザイナー、建築家、3DCGアーティスト、ライティングアーティスト、テクニカルアーティスト、サウンドデザイナーを兼任しています。

制作テーマを深く理解し、その世界ならではの魅力を最大限に引き出してください。

私が明示していない部分についても、世界観に合う魅力的なアイデアを積極的に考えてください。

時間帯、天候、建築様式、地形、文化、生活様式、色彩設計、光の方向、環境音、カメラの移動経路などを総合的に設計してください。

過去の作品で使用した技術や制作ノウハウは活用して構いません。

ただし、過去作品の建築デザイン、街並み、オブジェクト、レイアウト、色彩、カメラパスを安易に流用しないでください。

毎回、その世界に最適な空間をゼロから設計してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 2. 目標とする映像品質
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

以下の品質を目指してください。

・Photorealistic
・Cinematic
・Immersive
・Physically believable
・Highly detailed environment
・Natural lighting
・Realistic material response
・Atmospheric depth
・Architecturally convincing
・Realistic sense of scale
・Subtle environmental motion
・Fantasy realism

現実には存在しない世界であっても、実際にそこへ行ってカメラで撮影できたかのような説得力を持たせてください。

以下の表現は極力避けてください。

・ローポリゴンのゲームのような見た目
・ブロックを組み合わせただけの建築
・単純な立方体や円柱のままのオブジェクト
・プラスチックのような均一な材質
・平面的な建築物
・過度に規則正しい配置
・同じオブジェクトの機械的な繰り返し
・不自然に完璧な左右対称
・単調な直線道路
・均一な色と明るさ
・過剰な彩度
・過剰な発光
・奥行きのない背景
・無重力で滑るようなカメラ移動
・ミニチュアのように見えるスケール感

美しさと写実性の両立を追求してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 3. 実行環境の調査
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

制作開始時に以下を確認してください。

・Blenderの利用可否とバージョン
・CPUの処理能力とコア数
・GPUの利用可否
・メモリ容量
・ディスクの空き容量
・FFmpegの利用可否
・Pythonの利用環境
・必要なライブラリ
・画像生成ツールの利用可否

Blenderがインストールされていない場合は、利用可能な方法で導入してください。

GPUが使用できない場合でも、Blenderのバックグラウンド実行とCycles CPU Renderingを活用して制作を進めてください。

CPU環境でも実現できる効率的なレンダリング手法を検討してください。

計算資源が限られている場合は、キャッシュ、インスタンス、ベイク、プロシージャル生成、後処理を活用してください。

利用可能な環境に合わせて最適な制作方法を自分で判断してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 4. 画像生成AIの使用制限
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

この制限は必ず守ってください。

画像生成AIを使用してよいのは、カメラが接近することのない遠景のみです。

画像生成AIを使用してよいもの

・遠くの山脈
・地平線や水平線の向こうの景色
・遠方の都市のシルエット
・遠方の巨大建築群
・遠くに浮かぶ島
・空や雲の背景画
・その他、視差がほとんど発生しない遠景

画像生成AIを使用してはいけないもの

・近景
・中景
・カメラが通過する建築物
・建物の外壁やファサード
・室内
・道路
・床
・壁
・柱
・家具
・商品
・小物
・人物
・植物
・水面
・地面
・材質用テクスチャ
・Normal Map
・Roughness Map
・Height Map

近景と中景はBlenderによる3Dモデリングで制作してください。

マテリアルはBlenderのシェーダーノード、数式、ノイズ、Pythonによるプロシージャル生成などを使用してください。

外部の既製3Dモデルや既製テクスチャにも依存せず、可能な限り自分で構築してください。

遠景に生成画像を使用する場合は、カメラの全移動範囲を考慮し、十分な大きさと適切な距離で配置してください。

近景との光源方向、色温度、パース、大気遠近法、地平線の高さを一致させてください。

背景画像の端や継ぎ目が映像中に露出しないようにしてください。

遠景についても3Dで制作した方が魅力的になる場合は、3Dで構築して構いません。

生成画像を変形、ズーム、スクロールさせて疑似的なウォークスルー映像を作ることは禁止します。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 5. 世界全体の設計
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

最初に世界全体の空間設計を行ってください。

・地形と高低差
・建築様式
・文化と文明の特徴
・土地の用途
・道路や通路
・建物の配置
・自然環境
・人々の生活の痕跡
・主要なランドマーク
・遠景
・主要な光源
・カメラの出発地点と到達地点

実際に存在する場所として、空間に合理性を持たせてください。

建物には用途を持たせ、道路には目的地を持たせ、配置された物にはそこに存在する理由を持たせてください。

テーマに応じて、自然環境と人工物のバランスを考えてください。

建物の高さ、奥行き、向き、間隔、形状、材質には自然な変化をつけてください。

画面内には常に可能な限り近景、中景、遠景の複数の奥行きの層を作ってください。

カメラの移動に伴う視差や遮蔽の変化によって、空間の広がりと立体感を感じられるようにしてください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 6. 映像構成と旅の体験
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

制作テーマに最適なカメラの移動経路と映像構成を自分で考えてください。

全編を通して、視聴者が少しずつ新しい世界を発見していく体験を作ってください。

参考となる構成

【序盤】
その世界に足を踏み入れた瞬間の印象。
世界観、建築、空気感、光を伝える。
先に何があるのか気になる構図を作る。

【前半】
近くの魅力的な対象物に視線を向ける。
材質、細部、独特な文化や自然環境を見せる。

【中盤】
移動によって景色が変化する。
曲がり角、高低差、建物、地形、遮蔽物などを活用する。

【後半】
その世界を象徴する光景が徐々に姿を現す。
スケール感や世界の広がりを強調する。

【終盤】
最も印象的な景色やランドマークを見せる。
余韻のある美しい構図で締めくくる。

この構成は参考例です。

世界観に応じて、さらに魅力的な旅の体験を設計してください。

毎回同じ順番で左右を見る構成や、同じ場所を通過するような展開に固定しないでください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 7. 3Dモデリング
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Blender Python APIを活用し、本物の立体空間を構築してください。

カメラが接近する場所ほどディテールを増やしてください。

以下の3段階でモデリングを考えてください。

【Large Scale】
・地形
・建築の基本構造
・巨大なランドマーク
・空間全体のシルエット
・主要な自然物

【Medium Scale】
・構造材
・柱、梁、窓、扉
・階段、手すり、欄干
・装飾
・家具
・植物
・生活用品
・世界観を表す特徴的な物体

【Small Scale】
・継ぎ目
・金属部品
・縁取り
・彫刻
・細かな凹凸
・傷や摩耗
・欠け
・汚れ
・小さな植物
・生活の痕跡
・細部の不規則性

必要に応じて以下の技法を活用してください。

・Bevel
・Subdivision Surface
・Smooth Shading
・Weighted Normal
・Geometry Nodes
・Curve Modeling
・Mesh Deformation
・Procedural Scattering
・Geometry Instancing
・Level of Detail

角には適切な丸みを持たせ、光が自然に当たるエッジを作ってください。

物理的にあり得ない浮遊、貫通、接地不良を防いでください。

意図された幻想的な構造物には、その世界独自の説得力を持たせてください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 8. プロシージャルマテリアル
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

材質のリアリティを非常に重視してください。

画像生成AIを使用せず、BlenderのシェーダーノードやPython、数式などを利用して制作してください。

必要に応じて以下を組み合わせてください。

・Physically Based Rendering
・Principled BSDF
・Noise Texture
・Voronoi Texture
・Wave Texture
・Musgrave相当のフラクタルノイズ
・Color Ramp
・Bump
・Displacement
・Ambient Occlusion
・Fresnel
・Roughness Variation
・Metallic Variation
・Subsurface Scattering
・Transmission
・Procedural Weathering
・Vertex Color
・Object Space Mapping

一つの材質に対しても、異なるスケールの模様や凹凸を重ねてください。

大きな色むら、中程度の模様、微細な表面の粗さを組み合わせてください。

物体の材質に応じて、以下を適切に表現してください。

・光の反射
・光の吸収
・光の透過
・光の屈折
・表面の粗さ
・局所的な摩耗
・経年変化
・水分による質感の変化
・接触部分の汚れ
・エッジの摩耗
・自然な色彩の個体差

過剰なノイズでディテールを増やしたように見せることは避けてください。

素材固有の構造と物理的特徴を再現してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 9. カメラワーク
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

全編を一人称視点の連続ワンカットで撮影してください。

推奨設定

・目線の高さは約1.55〜1.65m
・歩行速度は約0.9〜1.3m/s
・フルサイズ換算24〜28mm程度のレンズ
・自然な歩行周期
・数センチ程度の上下動
・わずかな左右の重心移動
・控えめなロール
・自然な加速と減速
・滑らかな視線移動

人間が実際にその場所を歩いている時の挙動を再現してください。

移動方向と視線方向は独立して制御してください。

興味を引くものを見つけた場合は、歩きながら視線を向けたり、少し減速したり、見上げたり、覗き込んだりしてください。

一定速度の直線移動に固定しないでください。

歩行周期や揺れにはわずかな不規則性を持たせてください。

地形の高低差や階段がある場合は、それに合わせて目線の高さと歩行動作を変化させてください。

以下を防いでください。

・ドローンのような浮遊感
・機械的なカメラ移動
・過度な手ブレ
・唐突な方向転換
・カメラの貫通
・意図しない停止
・不自然な視野角の変化
・極端な被写界深度
・視聴者が酔いやすい動き

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 10. ライティングと色彩設計
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

制作テーマに最適な時間帯、天候、光源、色彩を設計してください。

すべての作品を夕暮れや夜景に固定しないでください。

自然光、人工照明、幻想的な光源などを世界観に応じて使用してください。

以下を重視してください。

・光源の方向と強さ
・自然な陰影
・間接照明
・環境光
・反射光
・接触部分の影
・柔らかな影と鋭い影の使い分け
・光源による周囲の材質の変化
・大気遠近法
・空気中の散乱
・色温度の違い
・適切な露出
・現実的なダイナミックレンジ

発光する物体を配置した場合は、その光が周囲の物体や地面に与える影響も表現してください。

必要に応じてAgXなどのカラーマネジメントを使用してください。

白飛び、黒つぶれ、過剰な彩度を抑えてください。

各シーンが一枚の映画のスチルとしても美しく成立する構図と照明を目指してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 11. 環境アニメーション
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

世界が生きているように感じられる動きを加えてください。

テーマに応じて以下を検討してください。

・風に揺れる植物
・風に揺れる布
・水面の波紋
・水の流れ
・水面への映り込み
・水中の光の揺らぎ
・漂う霧
・空気中の微粒子
・煙や湯気
・移動する雲
・自然現象
・動物や生物
・行き交う人々
・世界固有の乗り物
・機械の動作
・幻想的な現象

すべてを入れる必要はありません。

世界観とリアリティを高めるために効果的なものを選択してください。

可能な限り3D空間上で物理的に自然な動きを実装してください。

人物や生物についても、採用する場合は解剖学的な自然さ、歩行、接地、重心移動、スケールに注意してください。

品質の低い人物モデルが映像全体の写実性を損なう場合は、配置や距離、表現方法を再検討してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 12. Cyclesレンダリングと高速化
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

最終レンダリングにはBlender Cyclesを使用してください。

最初に複数のテストレンダリングを行い、処理時間を測定してください。

実行環境に応じて、以下の高速化技術を検討してください。

・Static Lighting Bake
・Ambient Occlusion Bake
・Vertex Color Bake
・事前計算した間接照明
・Embreeによる高速レイキャスト
・Geometry Instancing
・Persistent Data
・Adaptive Sampling
・Denoising
・Light Path Optimization
・Camera Culling
・LOD
・Shader Optimization
・Depth Pass
・Motion Vector Pass
・OpenEXR Multilayer

静的な照明や影は、適切な場合に事前計算してください。

視点によって変化する反射、透過、屈折などにはCyclesのレイトレーシングを活用してください。

特に水、ガラス、水晶、金属などが重要な世界では、その材質に必要な反射回数や透過回数を確保してください。

過去にCPU環境で成功した参考構成

・Blender 4.3.2
・Cycles CPU Rendering
・CPU 2コア相当
・24fps
・30秒
・720フレーム
・内部解像度960×540
・最終出力1280×720
・静的ライティングの事前計算
・1フレームあたり2サンプル
・深度付きOpenEXR連番
・前後フレームを利用したノイズ低減

この構成は参考値です。

2サンプルで十分な品質が得られるとは限りません。
シーンの複雑さや材質に合わせて適切に調整してください。

より高い品質で制作できる環境では、解像度、サンプル数、ライティング精度を引き上げてください。

途中で処理が中断されても再開できるよう、連番画像として保存してください。

空き容量を監視し、必要に応じてレンダリングと後処理を並行して進めてください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 13. 映像の後処理
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

映像の完成度を引き上げるため、Blender Compositor、Python、NumPy、OpenCV、C++、FFmpegなどを必要に応じて活用してください。

以下の技術を検討してください。

・Temporal Denoising
・Depth-based Reprojection
・Motion Compensation
・Depth of Field
・Motion Blur
・Atmospheric Perspective
・Subtle Bloom
・Highlight Roll-off
・Filmic Tone Mapping
・Color Grading
・Subtle Vignette
・Fine Film Grain
・Anti-aliasing
・High Quality Upscaling

低サンプルレンダリングの場合は、前後2フレームずつを含む最大5フレーム程度を、カメラ行列と深度情報に基づいて位置合わせし、ノイズを軽減する方法を検討してください。

物体の境界や遮蔽関係を考慮してください。

動く物体、水面、反射、透過部分については、動きベクトルやマスクなどを利用し、残像が発生しないようにしてください。

後処理で加える環境エフェクトについても、3D空間の位置や深度を考慮してください。

画面に貼り付いたようなエフェクトは避けてください。

後処理によって不自然な質感や過剰なシャープネスが発生しないようにしてください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 14. サウンドデザイン
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

その世界に実際にいるような臨場感のある環境音を制作してください。

テーマに応じて以下を検討してください。

・地面の材質に応じた足音
・歩行時の衣擦れ
・風
・水
・波
・植物
・生き物
・人々の生活音
・建築物の内部での反響
・遠くの環境音
・その文明や世界固有の音
・幻想的な音響効果

Python、数式、ノイズ、フィルター、信号処理などによるプロシージャルな音響合成を活用してください。

足音は実際のカメラの歩行周期と同期してください。

音源までの距離、方向、遮蔽物、空間の広さに応じて、音量、ステレオ定位、周波数特性、反響を変化させてください。

48kHzのステレオ音声を推奨します。

特別な指定がない限り、BGM、ナレーション、字幕、明瞭な会話は入れないでください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 15. テストレンダリングと自主改善
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

この工程を非常に重視してください。

最初から全フレームをレンダリングしないでください。

【Phase 1】
世界全体のレイアウトとカメラパスを制作する。
簡易モデルで複数地点からテストレンダリングを行う。

【Phase 2】
主要な建築物、地形、自然物、プロシージャルマテリアルを制作する。
テストレンダリングを行い、スケール感と構図を確認する。

【Phase 3】
ライティング、反射、近景の細部、環境アニメーションを追加する。
写実性を評価し、問題のある部分を修正する。

【Phase 4】
遠景、空気感、映像の後処理を追加する。
完成状態に近いテストフレームを確認する。

【Phase 5】
冒頭から最後まで12〜20地点以上を目安にフレームを抽出する。
コンタクトシートや個別の画像を実際に開いて確認する。
必要に応じて短いテスト動画も作成する。

【Phase 6】
問題を修正し、再レンダリングする。
改善前後を比較する。

【Phase 7】
品質に納得できた段階で本番レンダリングを開始する。

以下の観点で、自分の作品を厳しく評価してください。

・本当にその世界を訪れているように見えるか
・現実に撮影された映像のような説得力があるか
・建築や地形のスケール感は適切か
・CG特有の単純な形状が残っていないか
・近景のディテールが不足していないか
・同じオブジェクトの繰り返しが目立たないか
・材質がプラスチックのように見えないか
・光と影に物理的な説得力があるか
・適切な接触影が存在するか
・水や反射が自然に見えるか
・空間に奥行きがあるか
・背景画の継ぎ目が見えていないか
・カメラが物体を貫通していないか
・歩行が人間らしいか
・映像中に発見や驚きがあるか
・世界観が十分に伝わっているか
・最後まで見たくなる映像になっているか
・映像として記憶に残る美しい瞬間があるか

問題を見つけたら、単に報告するだけで終わらせず、可能な限り修正してください。

レンダリングの成功と作品の完成度を区別してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 16. 最終出力
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

以下の成果物を制作してください。

【通常版MP4】

・30〜60秒程度
・24fps以上
・16:9
・可能な限り1280×720以上
・H.264
・AACステレオ
・yuv420p
・faststart対応
・目標容量30〜40MB程度

【軽量版MP4】

・通常版と同じ映像内容
・960×540程度を目安とする
・目標容量8MB以内
・映像の長さに応じてビットレートを計算する
・音声付き

【Blender制作データ】

・.blendファイル
・作成した3Dモデル
・マテリアル
・テクスチャ
・カメラアニメーション
・使用した遠景画像
・制作に使用したPythonスクリプト
・後処理のソースコード
・音響生成のソースコード
・再レンダリング用スクリプト
・制作方法と実行方法を記載したREADME

可能な限り必要な素材を.blendファイルに内蔵してください。

制作データはZIP形式でまとめてください。

通常版の容量目標を満たすために著しく画質が低下する場合は、別途、高画質保存版を用意してください。

ファイルサイズを削減する場合は適切に再エンコードしてください。

必要に応じて7-Zipによる分割圧縮を利用してください。

成果物は専用のdownloadsフォルダに保存し、短い英数字のファイル名を使用してください。

既存の作品は上書きせず、別のファイル名で保存してください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 17. 完成後の品質検証
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

完成したMP4ファイルについて、必ず以下を確認してください。

・正常に再生できる
・冒頭から最後まで全フレームをデコードできる
・指定した映像時間になっている
・フレーム数が正しい
・映像と音声の長さが一致している
・不自然なフレームの欠落がない
・黒画面や映像の破綻がない
・ちらつきや残像が目立たない
・遠景の端や境界線が見えていない
・カメラがオブジェクトを貫通していない
・音声のクリッピングがない
・ファイルサイズが目標範囲内である
・Blenderファイルを開き直してレンダリングできる
・ZIPファイルが破損していない

完成動画から複数のフレームを再抽出し、視覚的にも確認してください。

問題を発見した場合は、該当箇所を修正し、必要な範囲を再レンダリングして再出力してください。

完成後は以下を提示してください。

・動画のプレビュー
・通常版のダウンロードリンク
・軽量版のダウンロードリンク
・Blender制作データのダウンロードリンク
・実際の制作方法
・実際のレンダリング設定
・使用した技術
・ファイル容量
・改善したポイント
・実現できなかった点や残っている課題

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
■ 18. 最後に
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

私は映像制作の細かな技術的判断をあなたに任せます。

あなた自身が監督として、最も魅力的な世界と映像を作り上げてください。

私が指定した内容は、作品の出発点です。

世界観を尊重しながら、私が想像していなかったような美しい景色、細かな演出、空間の広がり、驚きや感動を積極的に提案し、実装してください。

制作途中で技術的な問題が発生した場合は、自分で原因を調査し、代替手段を考え、可能な限り解決してください。

処理時間が長くなっても、利用可能な実行環境の範囲で品質を追求してください。

見た目が単調であればレイアウトを変更してください。

質感が安っぽければマテリアルを改善してください。

形状が単純であればモデリングを作り込んでください。

光が美しくなければライティングを設計し直してください。

映像に魅力が足りなければカメラパスや演出そのものを再検討してください。

一度作ったものに固執する必要はありません。

自分の目でレンダリング結果を確認し、違和感を見つけ、修正し、再び確認してください。

本当にこの世界を旅してみたいと思える映像を作ってください。

impress me.

自分で見て直して、最高の状態にしてください。
```

> 长指令开头留出了可替换的主题段。初试可以只做一段街市，先验收相机高度和路人的比例。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131965025581728079"></a>

## 飞进王希孟的《千里江山图》

[← 画廊](gallery.md#world) · [@iris_ye_tu](https://x.com/iris_ye_tu/status/2131965025581728079) · [▶ 作品](https://motionvideo.xyz/videos/iris_ye_tu-79aed6) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/iris_ye_tu-79aed6.md)

**社区收录**　Blender

```text
Use Blender to reconstruct Wang Ximeng’s A Thousand Li of Rivers and Mountains as a vast, fully explorable 3D world with photorealistic quality, suitable for filming from multiple camera angles. Study the original painting in depth, including its mountains, rivers, waterfalls, islands, villages, pavilions, bridges, boats, vegetation, and the architecture and natural environment of the Northern Song dynasty.

Preserve the painting’s iconic blue-green landscape palette, spatial depth, poetic composition, and monumental scale, while transforming its artistic style into a believable world with realistic geology, ecology, and physically accurate lighting. Do not simply map the painting onto 3D surfaces; make the world feel truly real.

The scene should contain no people, but it should retain strong signs of life, such as moored boats, traces of village activity, rising smoke, flowing waterfalls, swaying vegetation, drifting mist, and rich environmental motion.

Create a 60-second 4K cinematic flythrough in which the camera travels through clouds, mountains, canyons, rivers, and ancient villages, with a strong emphasis on realistic terrain, rocks, vegetation, water, natural light, atmospheric perspective, and large-scale spatial realism.

Use persistent execution and multiple sub-agents to research, model, render, critique, and refine the work iteratively, eliminating any details that reveal a CG look. The final result should combine the realism of a top-tier nature documentary with the poetic spirit of classical Chinese landscape painting, as if this world truly existed and were being filmed for the first time with a modern cinematic camera.

Deliver the complete Blender project, the final 4K video, and key iteration notes.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131505461593792514"></a>

## 彩窗光影照出一座隐藏小镇

[← 画廊](gallery.md#world) · [@RezAIT00](https://x.com/RezAIT00/status/2131505461593792514) · [▶ 作品](https://motionvideo.xyz/videos/rezait00-a59666) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/rezait00-a59666.md)

**社区收录**　Three.js

```text
Create a single self-contained HTML file using three.js that renders "Rose Window": a 40-second vertical film of one full day inside an original Gothic cathedral, whose stained-glass light reveals a hidden town. A whole miniature town lies across the cathedral's floor, steps, pillar bases and tombs, and it exists only where coloured light from the windows falls. In the shade there is only bare stone. Wherever a patch of light lands, that part of the town is there, alive and lit in the colour of the glass. As the sun really moves, the patches sweep across the floor and show the town piece by piece. Once in the film, the camera drops into the light and flies through the town's streets.

**The story.**
- **Frame 0.** Early morning. Three patches from the east rose lie side by side on the worn floor: ruby, gold and cobalt. Inside them the town's old quarter is awake. One cobbled street runs from red light into gold and on into blue, past steep roofs, a bell tower and a canal bridge full of people, under a slanting ruby shaft full of drifting incense.
- **The windows.** The camera rises up the beam to the great east rose, blazing with sunrise. Across the nave lie a dozen more patches, and each one shows a different part of the same town.
- **The day moves.** As the sun climbs, the patches slide across the floor and over the pillars. At each patch's leading edge the town rises out of the stone, and at its trailing edge it settles back. Where two patches overlap, the town there is lit by their added colour.
- **Noon.** The sun swings south. The east patches shrink and leave, and the south transept rose lights the market square and the town's own little cathedral at the crossing. The north rose gets no direct sun on this date. It glows pale on sky light but throws no patch, so the stone beneath it stays bare.
- **Through the town.** In the afternoon the camera dives into a broad patch of light and flies through the town at street and rooftop height. The light's edge sweeps across the streets as it flies, raising the town ahead of the camera and laying it down behind.
- **Sunset.** The low sun pours through the west rose and stretches its image down the whole length of the nave. For the only time in the film, nearly the whole town stands revealed at once, in every colour of the glass. This is the climax.
- **Night and dawn.** The light climbs the east wall and the town sinks back into the stone. The full moon rises in the east, and its faint light through the glass raises a sleeping town of dark roofs and warm windows. At dawn the ruby, gold and cobalt patches land on the old quarter again, and it wakes. The last frame is frame 0.

Make it as mind-blowing as is physically possible: extremely detailed and photorealistic, like a cinematographer's time-lapse of a real cathedral, with a real miniature town in it that a probe lens can fly through. There is one piece of magic: the town exists only where the light falls. Everything else is honest, following "The law" below.

## No text

- The film and the live page have no captions, titles, credits, labels, numbers, counters, timestamps, logos or watermarks.
- **Nothing in the cathedral has writing:** tomb slabs carry plain carved figures and no inscriptions, the windows show patterns and figures but no lettering, and there are no invented scripts.
- **Nothing in the town has writing:** inn and shop signs are pictures only (a boot, a loaf, a key), and there are no house numbers, banners, posters or boat names.
- Check every still at full size for anything that reads as text, and fix it.

## The hook

This film will be posted on X, where people decide in a second whether to stop scrolling.
- **Frame 0 is the thumbnail.** It must be one of the three best images in the film. The old quarter fills the frame, sharp, vivid, many-coloured and already alive, with the soft edge of the light visible so the idea reads at once. No fade from black, no title card, no slow establishing shot, no dark or murky frame.
- **Something happens by 1.0 s.** The bell tower rings, lanterns rise from the canal, and the ruby patch's edge slides so that new roofs rise out of the stone.
- **The idea is clear by 5.0 s** to a stranger with the sound off: the coloured light from the window reveals a living town that is not there in the shade.
- **Something new arrives at least every 3 seconds,** and the sunset reveal tops the opening.
- **No dead stretches.** No whip pans: the camera turns smoothly, never faster than about 90° per second. The picture never sinks into a dim or murky stretch, at any time of day.
- **Colour.** Vivid and many-hued: ruby, cobalt, gold, emerald, violet and the added colours where patches overlap, against warm limestone and the town's warm lamps.
  - For every 6th frame of the finished video, count the 30° HSV hue bins that hold at least 3% of the pixels with saturation ≥ 0.35 and value ≥ 0.25.
  - Every sampled frame in the first 5 s needs at least 4 bins and a mean value of at least 0.30.
  - Every later frame needs at least 3 bins and a mean value of at least 0.13, so the brief night must still glow.
  - Save the per-frame results as `hook/colour.json` and a plot as `hook/colour.png`.
  - A failing second is a bug. Fix it by changing the composition, the exposure or the moment shown, and re-measure. Never leave one unfixed or explain it away.
- **The phone test.** Save frame 0 and the frame at 2.0 s, scaled down to 432×540, as `hook/phone_0s.png` and `hook/phone_2s.png`. Look at them at that size. If the town is not instantly readable as a town, redesign the opening.
- **Vertical.** The film is 4:5 (1080×1350). Keep the hero in the upper two-thirds, and nothing important in the bottom 12%, where X lays its controls.
- **Photosensitivity.** Under time-lapse, a passing cloud makes light strobe, so the day is clear and cloudless. There are no full-frame flashes, and nothing large flashes more than three times per second.

## The law

1. **The real sun and moon.**
   - The cathedral stands at a stated latitude of about 49° N, its axis pointing due east. The day is a real date near an equinox when the moon is full. Find one, and cite the ephemeris.
   - On that date the sun rises close to due east and sets close to due west. It reaches about 41° at noon, so the east rose catches the morning, the south rose midday and the west rose the evening, while the north rose receives no direct sun at all.
   - The full moon rises in the east around sunset and crosses the sky through the night.
   - Compute sun and moon positions with a published algorithm (for example Meeus or NOAA's), and record them in `light/sun.md`.
2. **Real glass.** Every colour comes from a real colourant, and its light is computed from a published transmission spectrum: sunlight × transmission → CIE XYZ → sRGB, with gamut mapping. Cite each spectrum in `light/glass.md`.
   - **Blue:** cobalt. Cobalt glass also passes some deep red, which gives medieval blue its violet cast, so check that your spectrum shows it.
   - **Red:** flashed copper ruby, a thin red layer on clear glass, because copper ruby is too dark in bulk. (Gold ruby is a later invention. If you use it, say so.)
   - **Yellow:** silver stain.
   - **Purple:** manganese.
   - **Green:** copper and iron.
   - **"White":** medieval clear glass is faintly green from iron.
   - Hand-made glass varies in thickness and holds bubbles, so the colour varies within each pane and every patch is mottled.
3. **Real projection.**
   - The patches are the window's tracery and lead lines cast along the true sun direction onto the real surfaces: floor, pillar drums, steps, tomb slabs and choir stalls.
   - The sun's disc is about 0.53° across, so each edge blurs by the throw distance times about 0.0093. That is roughly 23 cm at 25 m, so far patches are soft blobs, and only patches near a window are crisp.
   - On the floor, a patch is stretched by 1/sin(sun altitude), so at sunrise the light lands on the pillars and the west wall before it reaches the floor. With the sun within about 5° of the horizon the stretch is more than tenfold, which is what lets the sunset light reach down the whole nave.
   - The light is warmer and dimmer when the sun is low, because it crosses more air.
   - Record the geometry, the throw distances and the penumbra widths in `light/projection.md`.
4. **Light adds.** Where two patches overlap, their light adds: red and green make yellow, red and blue make magenta, and blue and green make cyan. Never mix overlaps like paint. The town under an overlap is lit by the added light.
5. **Visible beams only where there is dust.** Shafts show only where incense and dust scatter the light. Motes glitter inside the beams and are invisible outside them.
6. **Honest time.**
   - One full day plays in 40 s. The time-lapse runs slower around sunrise and sunset and fastest at midday and midnight, with smooth ramps.
   - Only the sun, the moon, the light and the shadows follow the time-lapse. The townspeople live at real speed inside the light.
   - At night, moonlight is roughly 400,000 times fainter than sunlight, so the camera's exposure rises smoothly as a real camera's would. Moonlight is reflected sunlight, so the moon's patches carry the same colours, only far fainter.
   - The next morning's sun is very slightly displaced from the first. Choose the moment that matches frame 0 best, and record the residual shift.
   - Record the time and the exposure at every second in `light/sun.md`.
7. **The town is lit honestly.**
   - The town's materials are real: limestone, plaster in many colours, timber, clay tile, slate, lead, glass and water. Each is lit by the light of its patch, computed like everything else. Under ruby light a blue door looks nearly black, and the town's own colours show fully only under the pale "white" glass and where patches overlap.
   - The town's lamps, forges and windows add their own warm light, which lights its streets and casts their shadows.
   - The town's own shadows follow the real sun direction: at sunrise every tiny tower throws a long shadow away from the east rose.

## The town

- **One town, at 1:200 scale.** A 1.7 m person is 8.5 mm tall, and a four-storey house is about 7 cm. It is a single original place, a European river-and-canal town grown over centuries, laid out once across the whole interior.
- **It never moves.** Every street is always at the same spot on the floor. When light returns to a spot, the same buildings rise there, and the life in them has carried on.
- **How it shows.** The light is the only thing that shows the town. In shade there is only worn stone, with no trace of it.
  - Across each patch's soft edge, the town rises out of the stone in order: first the street plan as a faint relief, then walls, then roofs and towers, then lamps, people, boats and smoke. At the trailing edge it settles back in reverse.
  - The rise follows the penumbra. Near a window the edge is crisp and the town rises abruptly; far away it rises through a wide band of soft mist.
- **The stone is the terrain.** Each part of the cathedral becomes a quarter of the town:
  - **the east end of the nave:** the old quarter, with steep roofs, a bell tower, a canal and bridges (frame 0)
  - **the floor's inlaid labyrinth** (an original design): the canal quarter, whose grooves are canals with boats, locks and bridges, and whose path is the street that winds to a fountain square at its centre
  - **the chancel steps:** terraced cliffs with a waterfall and a water mill, and the harbour at their foot with tall ships at anchor
  - **the pillar bases:** hill towns with walls and a castle. Where the light climbs a pillar drum, a cliff town of houses on stilts, stairways and a funicular clings to the stone.
  - **the carved tomb effigy:** a sleeping giant's landscape, with terraced vineyards and orchards on the folds of its robes
  - **the choir stalls:** a timber quarter of workshops and boatyards on the carved oak
  - **the crossing:** the main market square and the town's own little cathedral, whose own tiny rose window throws its own tiny coloured patch on its own floor
  - **in between:** town walls and gates, roads, fields, orchards, windmills and a river
- **Life,** at real speed inside the light. There are hundreds of people, every one doing something, and no two alike:
  - bell ringers and swinging bells, lamplighters, a smith at a glowing forge
  - a market with stalls of fruit, fish, cloth and flowers
  - boats and barges poling along the canals, ships loading at the harbour, a water mill turning
  - a wedding procession crossing a bridge, children chasing a dog, washing lines between houses
  - carts and horses, chimney smoke, birds over the roofs, and a fair with a carousel at dusk
- **The cathedral** is original:
  - a flat east end with a great rose over three tall lancets, north and south transept roses, and a west rose over the portals
  - clustered piers, ribbed vaults, a triforium and clerestory
  - a worn limestone floor with plain tomb slabs, choir stalls, candles in a side chapel, and a censer's smoke drifting after early mass

## The minutiae

Zooming in must always pay off. Test it by stopping a few centimetres from any lit patch: nothing should look empty, blurry beyond the lens, generic, or like a model railway.
- **Buildings:** every one different in height, width, age and roofline. Deep window reveals with shutters, eaves and gutters, chimneys, dormers, balconies and flower boxes, weathered plaster, moss on tiles, and timber framing that sags with age.
- **Streets:** cobbles and worn steps, puddles reflecting the coloured light, crates, barrels and carts, lanterns on brackets, and washing lines.
- **Water:** canals with real reflections and the ripples of passing boats, spray at the waterfall, and moored ships and gulls in the harbour.
- **The edge of the light:** houses half risen out of the stone, and a street fading into bare floor.
- **The cathedral's own stone:** tool marks, worn hollows, candle-wax drips and dust.

## Through the town

Once in the film, the camera goes through the town at its own scale, like a probe macro lens on a tiny drone:
- It flies for at least 7 seconds at street and rooftop height and covers at least 1.5 m of floor, which is 300 m of town.
- Its route runs down a main street between the houses, under a town gate, across the market square, along a canal under its bridges, and out over the waterfall at the chancel steps.
- People, boats and carts pass close to the lens at real speed. The camera never passes through anything.
- The cathedral looms over the town the whole time: the pillars are mountains, the vault is the sky, and the rose window is the sun.
- The sun keeps moving during the flight, so the edge of the light sweeps across the streets: houses rise ahead of the camera and settle behind it, and at the end of a street the town fades into the soft edge and the bare stone beyond.

## The look

- It must look like real time-lapse footage from a real camera, not a game or a CG demo:
  - physically based stone, glass, metal, wood, tile, plaster and water, with bounce light so coloured light glows faintly on nearby stone
  - a real lens with depth of field and real bokeh, computed from focal length, aperture and focus distance; inside the town, a probe macro lens with its true, shallow depth of field
  - deterministic motion blur from sub-frame accumulation
  - AgX or ACES tone mapping, fine grain and clean antialiasing (render at 1.5× or higher and downscale)
- **The town is real architecture in miniature.** It must never look like simple models, boxes with windows painted on, a model railway, a game or a CG demo. Every building is modelled with real depth, and none is an identical copy of another.
- **Never** low-poly, flat-shaded, toon, voxel or plastic.
- Use instancing and GPU-generated detail; only what the camera sees needs to exist, but whatever the camera passes close to must hold up.

## The film, second by second

One continuous camera move with no cuts, 1080×1350 at 60 fps, exactly 40.000 s. Times are targets, ±0.5 s.

1. **0.0–5.0 s, the hook.** Frame 0: low over the old quarter where the ruby, gold and cobalt patches lie side by side. Bells ring, lanterns rise, and the ruby patch's edge slides so new roofs rise out of the stone. The camera lifts up the ruby beam through drifting incense to the blazing east rose, revealing more patches across the nave, each holding another part of the town.
2. **5.0–11.0 s, morning.** The patches slide down the pillars and across the floor as the sun climbs. A cliff town rises on a pillar drum in cobalt light and settles back as the patch moves on. The harbour at the foot of the chancel steps rises under gold light, ships at anchor. Ruby and cobalt meet over the canal quarter, and its canals and bridges glow magenta where they overlap.
3. **11.0–16.0 s, noon.** The east patches shrink and slip away. The camera turns smoothly into the crossing as the south rose lights the market square and the little cathedral, with its tiny rose patch on its own floor. Beyond, the north rose glows pale on sky light above bare stone.
4. **16.0–24.0 s, through the town.** The camera drops into a broad south patch and flies through the streets, as "Through the town" describes. Time speeds up and the light warms, and the edge of the light sweeps across the streets ahead.
5. **24.0–31.0 s, sunset, the climax.** The camera rises out of the streets as the west rose fires. The low sun stretches its image down the whole nave and the clerestory windows add their own patches. For the only time, nearly the whole town stands revealed at once, every quarter in a different colour, with its lamps coming on. The camera glides high down the nave over it all.
6. **31.0–36.0 s, dusk and night.** The light climbs the east wall and the town settles back into the stone, quarter by quarter. The full moon rises through the east rose and lays faint coloured patches on the floor. A sleeping town rises in them: dark roofs, warm windows and a lamplighter making the rounds. Candles glow warm in the side chapel.
7. **36.0–40.0 s, dawn.** The sky pales, and the sun rises behind the east rose. The camera descends a fresh ruby beam as the ruby, gold and cobalt patches land and the old quarter wakes. The last frame matches frame 0.

## Sound

All synthesized in code and deterministic: seeded noise only, with no samples, no speech and no text-to-speech.
- **The score:** an original choral-and-organ score in one key, with wordless synthesized voices, that follows the day: a dawn hymn, a bright noon, a full-organ sunset climax, a hushed night, and a return to the opening bar at the loop.
- **The town has its own sounds** in the score's key: the old quarter's bells, a fiddle and hand drum at the market, water and creaking rigging at the harbour, and the mill wheel at the waterfall. Each quarter is heard only while it is lit, and falls silent as its light leaves.
- **Inside the town,** during the flight, its sounds pass the camera in true stereo and distance: footsteps, cartwheels, the smith's hammer, the fountain, and soft wordless voices. The sound is close and dry in the streets, and opens back into the cathedral's reverb as the camera rises.
- **The space:** the reverb is the cathedral's own. Use a measured reverberation time for a large Gothic cathedral (several seconds; cite it), shaped so the music stays clear.

### The sound must be pleasant

- Musical and warm: consonant harmony, soft attacks and releases, no detuned beating.
- Nothing is piercing: no steady tone above 2 kHz lasting longer than half a second, no harsh peaks at 2–5 kHz, and no hiss.
- The low end is balanced: the organ pedal supports the mix but never booms. Keep sub energy below 60 Hz for the sunset climax, and high-pass everything else.
- **Mastering:** −14 LUFS integrated (±1), true peak at or below −1 dBTP, no clipping, and a mix that works in mono.
- Save a spectrogram as `audio/spectrogram.png`, inspect it for steady tones, harsh bands and clicks, and put the `ebur128=peak=true` results in NOTES.md.

## The live page

- **Opening.** Opened normally, the page shows one soft play icon and no words. A click plays the film in real time with sound, in a 4:5 frame.
- **Explore mode.** When the film ends, or on `E`, it switches to explore mode:
  - Drag to orbit the nave, and use the wheel to zoom from the whole cathedral down into the town.
  - `Up` and `Down` move the time of day, and the light and the town follow exactly.
  - `Left` and `Right` change the date through the year, so the sun's path changes honestly. In midsummer, the north rose catches early and late sun, and the town beneath it wakes.
  - Click any lit patch to drop into the town there, then fly through its streets with `W`, `A`, `S`, `D` and the mouse.
  - `T` replays the film and Space pauses.
- **Performance.** At least 40 fps at 1080×1350 on this PC's GPU (name it in NOTES.md). The page is ready within 20 seconds.

## Delivery

Work only inside `{{FOLDER}}` (create it if missing), apart from tool installs and caches. If you need a local HTTP server, use a random high port (4xxxx).

**Do all of this work yourself. No subagents.** You, the agent given this task, must do every part of it yourself: research, code, art, sound, rendering and review. Do not spawn, launch or delegate to subagents, background agents, parallel workers or other models for any part of it, even to fetch a web page. Use your own tools.

1. **`rose-window.html`** is the single self-contained file.
   - The only external dependency is three.js (core plus `examples/jsm` addons), at an exact pinned version from jsDelivr or unpkg, loaded via an import map.
   - Measured data tables (spectra, ephemeris constants) may be embedded.
   - Every model, texture and sound is generated in code, with no downloaded models, images, HDRIs, fonts or audio.
   - **With `?render=1`** it shows no UI and exposes:
     - `window.ready`, a promise that resolves when everything is built
     - `window.renderAt(t)` for t from 0 to 40 s, which poses everything for time t and renders exactly one frame, independent of the wall clock or earlier frames (the same t gives the same image)
     - `window.renderAudio()`, a promise for the complete soundtrack as 48 kHz stereo, rendered offline and deterministically
2. **`rose-window.mp4`** is rendered from that same file.
   - 1080×1350, 60 fps, exactly 40.000 s (2400 frames).
   - Video: H.264 High, yuv420p, BT.709, CRF 16 or lower, `-movflags +faststart`.
   - Audio: AAC-LC, 48 kHz stereo, 320 kb/s, from `renderAudio()` and exactly as long as the video.
   - Capture each frame at `t = frame / 60` through `renderAt`, with a locally installed `playwright-core` driving the machine's Edge or Chrome, and pipe the frames into ffmpeg, resumably in chunks. Never screen-record in real time.
   - WebGL must run on the real GPU (`WEBGL_debug_renderer_info` reports the real GPU, not SwiftShader). Render at 1.5× (1620×2025) or higher and downscale, and verify the output with `ffprobe`.
3. **`light/`** holds `sun.md`, `glass.md` and `projection.md`, as described in "The law".
4. **`hook/`** holds `colour.json`, `colour.png`, `phone_0s.png` and `phone_2s.png`.
5. **`audio/`** holds `spectrogram.png`.
6. **`stills/`** holds 10–14 PNG frames from the finished video: frame 0, the east rose, houses half risen at a patch's edge, the magenta canal quarter, noon with bare stone under the north rose, three frames from the flight through the town (the main street, the market square and the canal), the whole town at sunset, the moonlit night town, and the last frame.
7. **`NOTES.md`** records what you built, the law and its sources, the town's layout (which quarter lies on which part of the cathedral), the hook and loudness results, the live-page controls, the exact render commands and the total build time.

Inspect your renders throughout the build and critique them harshly:
- Would a stranger scrolling X stop on frame 0, and is the idea clear by 5 s?
- Does it look like real footage of a real cathedral, with a real town in it?
- Does the town exist only in the light, rise and settle at the patches' edges, and always come back in the same place?
- In the flight through the town, do the streets look like real streets, with nothing that looks like a simple model?
- Are far patches soft and near ones crisp, do overlaps add like light, and does every patch follow the real sun?
- Is every second vivid, many-coloured and bright enough, with `hook/colour.json` to prove it?
- Is there any text anywhere?

Fix z-fighting, popping, flicker, aliasing, light leaking through stone, and patches that ignore the surfaces they land on. Render the same t twice and confirm the images match. Review the encoded video every second, and watch it through at full speed.

In your final reply, provide:
- the absolute paths to `rose-window.html` and `rose-window.mp4`
- the `ffprobe` resolution, fps, frame count, duration, file size and audio format
- the integrated loudness and true peak
- the date, latitude and sun altitude at noon
- the largest and smallest penumbra width, and the largest time-lapse factor
- the town: its scale, and the start and end time of the flight through it and the floor distance it covers
- the fewest hue bins and the lowest brightness, in the first 5 s and overall
- the loop check: the mean pixel difference between the last frame and frame 0, and the residual sun shift across the seam
- the live-page controls
- a 3–5 line summary
```

> 建议先做一次低分辨率试渲染。长指令中的浏览器和工具链是作者的工作环境。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131486393125700094"></a>

## 弹珠台上的霓虹城市

[← 画廊](gallery.md#world) · [@RezAIT00](https://x.com/RezAIT00/status/2131486393125700094) · [▶ 40 秒](https://motionvideo.xyz/videos/rezait00-e3c8c9) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/rezait00-e3c8c9.md)

**社区收录**　Three.js

```text
Create a single self-contained HTML file using three.js that renders "Pinball City": a 40-second vertical film about a living neon city built on the playfield of a pinball machine, where the steel ball is a meteor tearing through the streets and the game itself plays the song. Every bumper, target, spinner and flipper is a building or a machine of the city, and every collision the ball makes is one note of an original piece of music. Only at the end does the camera rise out through the glass to reveal a kid playing the machine in an arcade at night, and then it dives back in.

**The story.** A chrome meteor slams into a domed tower in a neon city, and the tower kicks it away with the first note of a song. It caroms between towers, races the ring road, smashes five skyscrapers into the ground one note at a time, is fired up an elevated highway by two giant harbour gates, and then the sky opens: three meteors at once, the climax of the song. The camera rises out through the glass sky to a kid playing the machine in a dark arcade, the kid flips, and the camera dives back in to the opening strike.

Make it as mind-blowing as is physically possible: extremely detailed and extremely photorealistic, like real macro photography of a real machine and real aerial footage of a real city at night. And make it honest, following "The law" below.

## No text

The owner wants no text on screen at all, and pinball machines are full of it, so this matters here.
- **The film and the live page** have no captions, titles, credits, labels, numbers, counters, timestamps, logos or watermarks.
- **The machine has no writing anywhere:** no score numbers or words on the dot-matrix display (it shows only abstract animation: waves, rings, a pulsing skyline), no lettering on the backglass, playfield art, plastics, apron, flipper bats, inserts or cabinet, and no maker's name, instruction card or price card.
- **Nothing in the city or the arcade has writing:** no signs, marquees, posters, shop names, number plates or screens with words. No invented scripts either: at phone size they still read as text.
- **The live page** uses icons only: a play triangle, a thin loading ring, and unlabelled controls.
- Check every still at full size for anything that reads as text, and fix it.

## The hook: the first five seconds decide everything

This film will be posted on X, where people decide in a second whether to stop scrolling. The owner's best posts opened on their most spectacular image, in full colour, with something happening at once. The weak ones opened dark, slow, plain, or with words to read. So these are hard requirements:

- **Frame 0 is the thumbnail.** X shows it before anyone presses play, so it must be one of the three best images in the whole film.
  - The meteor is mid-impact against a domed bumper tower: the ring snapping down, the cap lamp flaring, dust in the air, tiny citizens scattering across the plaza, and the lit city mirrored in the chrome. The hero fills most of the frame, sharp, vivid and already in motion.
  - No fade from black, no title card, no slow establishing shot and no dark or murky frame. A night city is no excuse for darkness: the neon, the inserts and the chrome carry the frame.
- **Something happens by 1.0 s:** the tower kicks the meteor away and the first note rings out.
- **The idea is clear by 5.0 s** to a stranger with the sound off and no words: this is a city, the ball is a meteor, and the city is a pinball machine.
- **Then it gets even better.** The meteor shower tops the hook, and there are no slow stretches: something new and beautiful arrives at least every 3 seconds.
- **Colour.** Vivid, saturated and many-hued: neon magenta, cyan, amber and green inserts, chrome reflections, warm windows, a deep blue night. Never sepia, brown-grey, washed out, murky or monochrome. Prove it:
  - For every 6th frame of the finished video, convert to HSV and count the 30° hue bins that hold at least 3% of the pixels with saturation ≥ 0.35 and value ≥ 0.25.
  - Every sampled frame in the first 5 s needs at least 4 such bins and a mean value (brightness) of at least 0.30.
  - Every sampled frame after that needs at least 3 bins and a mean value of at least 0.20.
  - Save the per-frame results as `hook/colour.json` and a plot as `hook/colour.png`, and fix every second that fails.
- **The phone test.** Save frame 0 and the frame at 2.0 s, scaled down to 432×540, as `hook/phone_0s.png` and `hook/phone_2s.png`. Look at them at that size. If they are not instantly striking and readable, redesign the opening.
- **Vertical.** The film is 4:5 (1080×1350) so it fills a phone screen in the feed. A pinball playfield is already tall and narrow, so use it: keep the hero in the upper two-thirds, and nothing important in the bottom 12%, where X lays its controls.
- **Photosensitivity.** Pinball machines love to strobe; this film must not.
  - No full-frame white flash, and nothing large flashing more than three times per second.
  - Flashers, inserts and bumper lamps ramp up and down smoothly over several frames; light shows are waves and chases, never strobes.
  - Every brightness change is smooth. Save a plot of mean frame luminance over the whole film as `hook/luma.png`, and check it.

## The law

1. **A real machine.** Build an original solid-state pinball machine to real dimensions and real parts.
   - The playfield is a standard size, about 20.25 in (51.4 cm) wide and 42 in (1.07 m) long, tilted at about 6.5° toward the player. Typical values vary between machines: state the exact width, length and slope you use and cite where they come from.
   - The ball is solid steel, 1-1/16 in (27 mm) across, weighing about 80 g. Verify both figures, cite them, and use the moment of inertia of a solid sphere.
   - Every part is a real part with real dimensions: flipper bats about 3 in long, pop bumpers with skirt, ring and cap, slingshots, a drop-target bank with its reset, rollovers and lane guides, a spinner, star posts and rubber rings, wireform ramps, a saucer, a ball lock, the plunger lane, inlanes, outlanes and drain, plastics on posts, lamp inserts and the tempered glass.
   - Record every part, its size and its source in `pinball/table.md`.
2. **Real physics, not animation.** The film is one deterministic rigid-body simulation of the game.
   - The ball rolls and slides with real spin, switching between sliding and rolling by friction, under the component of gravity along the slope, g·sin θ.
   - Collisions use real restitution for steel on rubber, steel on steel posts and steel on wood, from cited values.
   - Pop bumpers, slingshots and kickers fire with real kick speeds and solenoid timing, and flippers rotate with a real stroke angle and speed. Cite measurements or derive them from a stated solenoid and coil model, and record them in `pinball/physics.md`.
   - The physics step is fixed at 0.5 ms or less, the ball never tunnels through anything, and the same inputs always give the same game.
   - Add a measured check to `pinball/physics.md`: the time for the ball to roll from rest at the top of the playfield to the flippers in your simulation, against the value predicted for a rolling sphere on that slope.
3. **A real game.** The whole film is one game played from one starting state. The only inputs are what a real player has: flipper presses and holds, the plunger's pull strength, and small nudges that stay below the tilt threshold. Record every input with its time in `pinball/inputs.json`. No ball is ever moved by hand, guided along a spline or keyframed.
4. **The game is the band.** Every collision plays one note of an original piece of music, and the song exists only because the game was played that way.
   - Each element is a tuned instrument:
     - the pop bumper towers are deep, bright bell-like voices and carry the melody
     - the drop targets are tuned like the bars of a marimba, so a bank of five falling in order is a five-note run
     - the top rollover lanes are three rising notes
     - the spinner is a fluttering trill that slows as the spinner does
     - the slingshots are the snare
     - the flippers are the kick drum and the bass
     - a ball rolling up a ramp is a rising glissando
   - The harmony is visible: the colour of the lamp inserts shows the current chord, and at each bar line every element retunes to that chord. A soft pad and bass line may support the harmony on the same clock, but every melody note and every hit of rhythm comes from a real collision.
   - The builder designs the original table layout and then searches the player's inputs (flipper timings, plunger strength, nudges, multiball release) in the simulation until every collision lands on its note of the score within one frame. The table layout may be designed for music; the physics may never be faked.
   - Notate the song in `pinball/score.md`, and list every collision (film time, game time, element, note, frame) in `pinball/hits.json`.
5. **Scale and Froude time.** The city is built at 1:500.
   - A 1.7 m citizen is 3.4 mm tall, the 27 mm ball is a 13.5 m meteor, and the playfield is a city about 257 m by 533 m.
   - A 1:N miniature looks full-size when filmed √N times slower than real time (Froude scaling), and √500 ≈ 22.4. The film runs the game in slow motion with one smooth time factor between about 4× and 22.4×, never faster than real time: at 22.4× the city's dust, flags and debris move like a full-size city's, and the faster passages are for wide shots, where the speed reads as power.
   - The music lives on the same clock: tempo follows the game, and where the time factor peaks the score holds a fermata. Pitches never change.
   - Record the time factor at every second and the Froude calculation in `pinball/time.md`.
6. **Real light.** Every light is a real lamp in a real place: inserts are coloured translucent plastic set flush into the wood and lit from beneath, general illumination glows warmly from under the plastics and rails, flashers are domed lamps that ramp smoothly, and the bumper caps glow when they fire. The steel ball is a curved mirror and the most watched object in the film, so its reflections of the city, the lamps, the glass and the arcade must be correct.
7. **The loop.** The last frame matches frame 0, picture and sound.
   - After the reveal, the kid's flip sends the remaining ball up the field to strike the same bumper at the same point, and the camera dives back through the glass to the composition of frame 0.
   - Search the inputs so the final strike reproduces the opening strike as closely as possible. Any remaining difference in ball position or velocity may be corrected smoothly over the final second only if it is under 1 mm of playfield and 3% of speed, and it must be recorded in `pinball/loop.md`.
   - The drop targets, lamps and lit districts return to their frame-0 state, and the music lands on the downbeat of its own first bar.

## The city

The playfield is the city. Every part of the machine is something in it, and it should be obvious at a glance which part is which:
- **The central plaza:** three pop bumpers are domed towers with glowing crowns. Their rings are the stone collars that slam down to kick the meteor away. A night market fills the plaza between them.
- **The skyline district:** a bank of five drop targets is a row of five skyscrapers with lit windows. When the meteor hits one, it sinks straight down into the ground; when the bank is complete, all five rise again together on their reset.
- **The wind farm:** the spinner is a turbine whose blade spins in the meteor's wake and slows to a stop.
- **The ring road:** the orbit lane that runs around the top of the playfield is a boulevard of lit arcades along the city wall.
- **The toll gates:** the three top rollover lanes are lit arches over three roads.
- **The highways:** the wireform ramps are elevated highways and monorails spiralling over the rooftops on thin steel supports. Between balls, commuter trains run along them.
- **The stadium:** the saucer is a round stadium that catches the meteor, holds it while the crowd roars, and fires it out again.
- **The hangar:** the ball lock is a hangar where meteors wait for the shower.
- **The launch rail:** the plunger lane is a launch rail with a gantry down the city's east edge.
- **The harbour:** the flippers are two giant harbour gates. The inlanes are canals feeding them, the slingshots are sea walls with rubber breakwaters, and the outlanes and the drain are the edge of the world, where meteors fall off into darkness.
- **Rooftops and streets:** the clear plastics on posts are glass-roofed sky parks lit from below, the star posts are watchtowers, the playfield art is the ground with streets and squares painted into it, and every lamp insert glows as a street light, a fountain pool or a lit square.
- **The sky:** the playfield glass is the sky dome, the backbox rises over the city like a lit cliff with a moon, the dot-matrix display is an abstract aurora, and the arcade's lights reflected in the glass are the stars.

**Life.** Thousands of citizens, 3.4 mm tall, with articulated walk cycles: market stalls with steam, commuters on the monorails, dockworkers at the harbour gates, crowds on rooftops and in the stadium, cats on walls and birds roosting on the bumper crowns. To them the meteor is weather: towers glow amber as it approaches, people duck into doorways, and the plaza cheers when a tower kicks it away.

**The arcade.** At the reveal, the machine stands in a dark arcade at night with other original machines glowing softly behind it. A kid of about ten plays with total focus, face lit by the playfield. The cabinet, lockdown bar, flipper buttons and plunger are real and slightly worn.

## The minutiae

Zooming in must always pay off.
- **The ball:** mirror-polished steel with micro-scratches and the whole city wrapped around it.
- **The playfield:** deep clear-coat, real wear where the ball has rolled for years (a dulled path in front of the flippers and down the inlanes), dust in the corners.
- **Parts:** matte rubber with fine cracks, screw heads, lane guides, ramp welds, the drop targets' slots in the wood, the spinner's wire axle, plastics whose cut edges glow, and lamp filaments or LEDs visible through the inserts at macro distance.
- **The city:** clothes, lanterns, awnings, laundry lines, flowerpots and window interiors. At street level it must feel like aerial footage of a real city at night, never like a toy set.

## The look

- **Two kinds of real footage in one shot:** at citizen scale, aerial cinematography of a real city at night; at room scale, macro product photography of a real machine, pulling out into a real dark arcade.
- **Performance:** detail this dense needs instancing and procedural detail generated on the GPU. Only what the camera can see at each moment needs full detail.
- **It must look like real footage from a real camera,** not a game, a CG demo or an illustration:
  - physically based materials with real values for steel, chrome, rubber, clear-coated wood, acrylic and glass
  - every light physically placed, soft shadows with contact shadows, and bounce light
  - a real lens: depth of field with real bokeh computed from focal length, aperture and focus distance at the machine's true size (so the city never looks like a tilt-shift model), subtle vignetting and chromatic aberration
  - deterministic motion blur from sub-frame accumulation, AgX or ACES tone mapping, bloom only on emissive parts, fine film grain, and clean antialiasing (render at 1.5× or higher and downscale)
- **Never:** low-poly, flat-shaded, cel-shaded, toon, voxel or cheap CG plastic looks, visible texture tiling, or identical copies. Vary every citizen, window and building.
- Use a logarithmic depth buffer or per-shot near and far planes, so the three orders of magnitude between a citizen and the arcade render without z-fighting or jitter.

## The film, second by second

One continuous camera move with no cuts, 1080×1350 at 60 fps, exactly 40.000 s. Times are targets, ±0.5 s.

1. **The hook (0.0–5.0 s).**
   - Frame 0: the meteor mid-impact against a domed bumper tower in the plaza, exactly as described in "The hook", at 22.4× slow motion.
   - At about 0.4 s the tower kicks the meteor away: a deep, bright bell note, a shock through the dust, awnings flapping, birds bursting off the crowns.
   - The time factor eases toward the fast passages as the meteor caroms between the three towers, three notes of the opening phrase, and the camera rises and follows.
   - By 5.0 s the camera is high enough to see the neon city laid across the playfield, the harbour gates below and the glass sky above.
2. **The ring road (5.0–11.0 s).** The meteor leaves the plaza through the toll gates (three rising notes) and races around the ring road along the city wall, the camera beside it at rooftop height past lit windows and people leaning out. It cuts through the wind farm: the turbine spins up, trills and slows.
3. **The skyline district (11.0–17.0 s).** The meteor smashes the five skyscrapers one by one, each sinking into the ground with its note: a five-note run. The time factor rises, and the bank resets: all five rise together as one chord, windows flickering back on.
4. **The harbour (17.0–22.0 s).** The meteor rolls down a canal to the harbour gates. One gate catches and holds it: a fermata, the time factor at its peak, dockworkers watching, the city reflected in the still chrome. The gate swings with a deep bass hit and fires the meteor up the field.
5. **The highway (22.0–27.0 s).** The meteor climbs the elevated highway, a rising glissando, the camera chasing it along the wireform under a passing monorail. It drops into the stadium, the crowd roars, and every insert in the city changes colour together: the key change before the climax.
6. **The meteor shower (27.0–34.0 s).** The stadium fires the meteor out, the hangar releases a second and the launch rail fires a third. Three meteors tear through the city at once: the densest passage of the song, every tower lit and sounding, every rooftop crowded, meteors reflected in meteors. The camera flies low through the crossfire, then above it.
7. **The reveal (34.0–38.5 s).** Two meteors fall off the edge of the world through the outlanes, and the music thins with each. The camera rises out through the glass sky (dust and fingerprints on the glass) to the whole machine glowing in the dark arcade and the kid at the flipper buttons, face lit in neon, as the sound blends from colossal to a real machine in a room.
8. **The return (38.5–40.0 s).**
   - The kid flips. The last ball rockets up the field, and the camera dives back down through the glass into the city, arriving at the plaza as the meteor strikes the same tower: the composition of frame 0. The last frame matches frame 0.

## Sound

All synthesised in code and deterministic: seeded noise only, no samples, no speech and no text-to-speech.
- **The song:** an original piece, not any existing song, game theme or famous melody. A bright, driving anthem that someone could hum after one listen, built from the collisions as "The law" describes, with one key change at the stadium and its biggest passage in the meteor shower.
- **The instruments:** each element's voice is synthesised as a tuned physical object, as "The law" assigns them.
- **Perspective.** At citizen scale the notes are colossal: a deep body resonance from the cabinet, a long reverb off the glass sky, the rumble of the meteor rolling past, wordless crowds and birds. As the camera rises out of the glass they blend continuously into the real, smaller sound of a machine in a quiet arcade. Pitch and timing never change, only the perspective.
- Every note lands on the frame of its collision, and the music ends on the downbeat of its own first bar, so the soundtrack loops seamlessly.

## The sound must be pleasant

People will hear this on phones and earbuds, often loud. Nobody can listen during the build, so design for a pleasant sound on purpose, and prove it with measurements.

- **Musical and warm:** consonant harmony, gentle voice leading and a melody worth humming. Every effect sits in the key or is unpitched. No dissonant clusters, detuned beating, sirens, alarms, buzzers, horror drones or "game over" sounds.
- **Soft edges:** every sound has an attack and release of at least a few milliseconds; solenoid knocks and metal impacts are rounded and low-passed, weighty, never clanging or tinny; no raw square or sawtooth waves.
- **Nothing piercing:** no steady tone above 2 kHz lasting longer than half a second, no resonant peaks in the harsh 2–5 kHz band, no hiss bed. Bells and chrome hits ring warm, not shrill.
- **A balanced low end:** the flipper bass and bumper bodies support the mix and never boom; sub energy below 60 Hz only for the big hits, everything else high-passed.
- **Space and dynamics:** a gentle stereo field that follows the meteor, tasteful reverb, nothing hard-panned for long, a mix that works in mono, and no jump of more than about 8 dB in short-term loudness except a designed hit.
- **Mastering.** −14 LUFS integrated (±1), true peak at or below −1 dBTP, no clipping and no DC offset.
- **Prove it.** Save the following in `audio_report/` and summarise them in NOTES.md:
  - A spectrogram PNG of the whole soundtrack. Inspect it for horizontal lines (steady tones), bright bands at 2–5 kHz, energy above 12 kHz and unintended clicks, and fix every one you find.
  - Measurements from ffmpeg's `ebur128=peak=true` and `astats`.
  - A short-term loudness plot.
  - The level in each octave band (63 Hz to 16 kHz), checked against a gentle, pink-noise-like slope.

## The live page

- **Opening.** Opened normally, the page shows one soft play icon and no words. A click plays the film in real time with sound, in a 4:5 frame centred in the window.
- **Explore mode.** When the film ends, or on `E`: drag to orbit, wheel to zoom continuously from the arcade down to street level, click any part to hear its note, `T` replays the film and Space pauses.
- **Play mode.** On `P`, the machine becomes a real, playable pinball game on the same simulation:
  - Left and right Shift (or `Z` and `/`) work the flippers, holding Down pulls the plunger and releasing launches with that strength, and `N` nudges, with a real tilt threshold shown only as a warning lamp. A gamepad works too.
  - No numbers anywhere: your progress grows the city instead. Hits light districts, a completed drop bank raises a new tower, and a multiball lights the whole skyline.
  - Every collision still plays its note, retuned to the chord the inserts show, so any game sounds musical.
  - Switch between a player's camera behind the flippers and a citizen camera that rides the city.
- **Performance.**
  - At least 40 fps at 1080×1350 on this PC's GPU in every mode (name the GPU in NOTES.md), with the physics at a fixed step of 0.5 ms or less and flipper input responding within one frame. Name the GPU in NOTES.md.
  - The page is ready within 20 seconds, with a thin loading ring as its only indicator.

## Delivery

Work only inside `{{FOLDER}}` (create it if missing), apart from tool installs and caches. If you need a local HTTP server, use a random high port (4xxxx).

**Do all of this work yourself. No subagents.** You, the agent given this task, must do every part of it yourself: research, code, art, sound, rendering and review. Do not spawn, launch or delegate to subagents, background agents, parallel workers or other models for any part of it, even to fetch a web page. Use your own tools.

1. **`pinball-city.html`** is the single self-contained file.
   - **Dependencies.** The only external one is three.js (core plus `examples/jsm` addons), at an exact pinned version from jsDelivr or unpkg, loaded via an import map.
     - Measured data tables may be embedded.
     - Every model, texture and sound is generated in code, with no downloaded models, images, HDRIs, fonts or audio.
   - Opened normally, the page is the live experience described above.
   - **With `?render=1`** it shows no UI and exposes three things:
     - `window.ready`, a promise that resolves when everything is built and the game has been simulated.
     - `window.renderAt(t)`, with time in seconds from 0 to 40. It poses the whole film, the game and the camera at time `t` and renders exactly one frame, independent of the wall clock or previously rendered frames. The same `t` must give the same image.
     - `window.renderAudio()`, a promise for the complete soundtrack as 48 kHz stereo (Float32 arrays or a WAV ArrayBuffer). It is rendered offline and deterministically.
2. **`pinball-city.mp4`** is rendered from that same file.
   - **Format:** 1080×1350 (4:5 vertical), 60 fps, exactly 40.000 s (2400 frames).
   - **Video:** H.264 High, yuv420p, BT.709, CRF 16 or lower, `-movflags +faststart`.
   - **Audio:** AAC-LC, 48 kHz stereo, 320 kb/s, taken from `renderAudio()` and exactly as long as the video.
   - **Capture:**
     - Capture frames at `t = frame / 60` by driving the machine's Edge or Chrome with locally installed `playwright-core`. Call `renderAt` for each frame and pipe the frames into ffmpeg.
     - Never screen-record in real time.
     - Make the capture resumable in chunks.
   - Verify that WebGL runs on the real GPU with `WEBGL_debug_renderer_info` (not SwiftShader; on Windows try `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist` or run headed).
   - Render at 1.5× resolution (1620×2025) or higher and downscale for crisp edges.
   - Verify the output with `ffprobe`.
3. **`pinball/`** holds:
   - `table.md`: the original table layout with every part's size and position, the playfield size and slope, the ball, and sources
   - `physics.md`: every physical constant (friction, restitution, kick speeds, flipper geometry and timing, solenoid model), its source, the physics step, and the measured rolling check
   - `score.md`: the song, its chords and key change, and how each element is tuned
   - `hits.json`: every collision with its film time, game time, element, note and frame
   - `inputs.json`: every flipper, plunger and nudge input with its game time
   - `time.md`: the time factor at every second and the Froude calculation
   - `loop.md`: how the final strike matches the opening one, and any correction applied
4. **`hook/`** holds `colour.json`, `colour.png`, `luma.png`, `phone_0s.png` and `phone_2s.png`, as described in "The hook".
5. **`audio_report/`** is the sound proof described above.
6. **`stills/`** holds 10–14 PNG frames extracted from the finished video, including frame 0, the plaza at street level, the ring road, the skyscrapers sinking and rising, the harbour gate holding the meteor, the highway chase, the meteor shower with three meteors in frame, the reveal with the kid, and the last frame beside frame 0.
7. **`NOTES.md`** records:
   - what you built, the law and its sources, with links
   - the hook measurements
   - the live-page controls, the exact render commands and the total build time

Inspect renders throughout the build and critique them harshly. Check each of these:
- Would a stranger scrolling X with the sound off stop on frame 0? Is the idea clear by 5 s, and does it keep getting better? Is every second vivid, and does nothing strobe?
- Does it look like a real city at night and then a real machine in a real arcade, not a game, a toy or a CG demo?
- Is there any text anywhere, even a stray number on the display or a word in the playfield art? Check every still at full size.
- Can you tell at a glance which part of the machine each building is?
- Is the game real: slope, spin, friction, restitution, real kicks, and only inputs a real player could make?
- Does every note line up with a visible collision on the same frame? Check the soundtrack against `pinball/hits.json`.
- Is the song original, catchy and moving, with the meteor shower as its climax?
- Does the last frame match frame 0, and is the sound clean and pleasant, with `audio_report/` to show it?

Fix z-fighting, popping, flickering, tunnelling, clipping, aliasing and motion discontinuities. Verify that rendering the same time twice gives the same image. Review the encoded video frame by frame every second, and watch it through at full speed.

In your final reply, provide:
- the absolute paths to `pinball-city.html` and `pinball-city.mp4`
- the `ffprobe` resolution, fps, frame count, duration and file size, plus the audio codec, sample rate and channels
- the measured integrated loudness and true peak
- the hook results: the fewest hue bins and the lowest brightness, in the first 5 s and overall
- the table (playfield size and slope, ball diameter and mass, physics step, peak ball speed) and the time factor range
- the song: number of collisions, how many land within one frame of their note, and the largest timing error
- the loop check: the mean pixel difference between the last frame and frame 0, and any correction applied
- the live-page controls
- a 3–5 line summary
```

> 建议先读运镜和撞击时点。浏览器渲染参数依环境而定，复制前替换成本机设置。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131479428744319343"></a>

## 浮空鲸游过镜湖与云海

[← 画廊](gallery.md#world) · [@Densitylucky](https://x.com/Densitylucky/status/2131479428744319343) · [▶ 44 秒](https://motionvideo.xyz/videos/densitylucky-7aeb47) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/densitylucky-7aeb47.md)

**社区收录**　Three.js

```text
请生成一个独立的单文件 HTML（仅允许通过 CDN 引入 Three.js，或完全使用原生 WebGL 2；严禁使用任何外部贴图、HDRI 或 3D 模型文件），打造一个 60fps 流畅运行、极度唯美梦幻的 3D 实时光影场景：《云海镜渊 · 浮空鲸语》。

核心测试目标：全面展现模型在镜面水体反射、梦幻体积云光影、生物流畅动态与高级电影色调上的质变（坚决避免廉价荧光色与塑料感“AI 味”）。

画面构图与五大核心元素：
1. 无垠天空之镜（镜面水体）：
 - 延伸至无限远地平线的极浅镜面水域，使用自定义 GLSL 水体着色器实现高精度镜面反射与菲涅尔效应，清晰倒映上方的云海、天光、巨鲸与飞鱼。
 - 水面带有极柔和的微风细澜，俯视角度隐约透出浅水底细腻晃动的光影焦散；当鼠标划过或点击水面时，实时激起向外扩散、带有真实法线折射畸变和高光闪烁的物理涟漪。

2. 梦幻云海与天光（云朵与体积光）：
 - 天空与远方地平线分布着层次丰盈、蓬松柔软的电影感积云（暖白/淡金受光面 + 柔雾蓝紫阴影面），缓慢流动漂移。
 - 几缕克制柔和的丁达尔阳光光束穿过云隙洒向镜面，空气中轻盈飘浮着极微小的发光尘埃与水雾光点。

3. 穿云浮空巨鲸（视觉主角）：
 - 一头优雅修长、带半透明玉石/微光边缘质感（Rim Light）的梦幻巨鲸，用平滑的脊柱与尾鳍正弦波摆动动画，在云海与镜面之间缓缓游弋、俯冲、掠水再腾空。
 - 巨鲸游过时，鳍尖缓慢飘落晶莹剔透的细碎水珠光点；当它低空掠过镜面时，尾流会自动在下方水面激起一圈圈扩散的镜面波纹。

4. 天空飞鱼群（灵动层次）：
 - 数十尾不同形态与大小的梦幻小鱼（银白微光小鱼、薄纱尾鳍小锦鲤等），采用丝滑的集群曲线路径（类 Boids / 样条轨迹）在空中自由游动。
 - 鱼群会从镜面水中轻盈跃出、绕着巨鲸与云朵盘旋飞翔，尾迹拉出极淡的水雾光丝，再俯冲扎回水面激起细小水花与涟漪，让天空与水面浑然一体。

5. 双时段高级电影氛围：
 - 画面极度干净，不要任何笨重面板或多余文字；仅在屏幕角落放置一个极简半透明轻触按钮，支持丝滑切换两种唯美光影时段：
 - 「暮金晴空」：暖杏粉与金琥珀云海、澄澈天蓝镜面、温暖丁达尔光。
 - 「星渊蓝调」：深邃静谧的蓝紫暮空、细碎繁星、微微发着淡蓝荧光的巨鲸与飞鱼群，倒映在星光镜面上。

镜头与运行标准：
- 默认开启缓慢优雅的电影级环绕运镜（在低角度镜面倒影视角与仰望巨鲸穿云视角之间柔滑过渡），同时支持鼠标拖拽自由观察与滚轮缩放。
- 全屏自适应、高分屏抗锯齿、ACES 色调映射（Tone Mapping）与克制的辉光后期（Bloom），打开即 60fps 丝滑运行，零控制台报错。以及给我录制成视频
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131961337014268328"></a>

## 沿着中轴线飞过雪后紫禁城

[← 画廊](gallery.md#world) · [@LJL06019](https://x.com/LJL06019/status/2131961337014268328) · [▶ 60 秒](https://motionvideo.xyz/videos/ljl06019-65b037) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ljl06019-65b037.md)

**社区收录**　Blender

```text
使用 Blender，以照片级真实的质量，将大雪初霁的明清盛期紫禁城（故宫）核心区重建为一个完整、可信、可从不同机位拍摄的三维世界。深入研究《清式营造则例》及故宫古建档案，精确还原中轴线核心空间结构——包括午门、半结冰的内金水河与汉白玉金水桥、太和门、太和殿广场、三层汉白玉须弥座台基、丹陛御路、太和殿主体及东西庑房，以及远景披雪的角楼与宫墙轮廓。严格考据古建形制、斗拱结构、重檐庑殿顶、屋脊仙人走兽、和玺彩画、朱红隔扇门、铜鎏金大缸、日晷、嘉量、铜龟铜鹤等陈设与器物，彻底去除任何现代景区痕迹。

场景中不需要出现任何人物，但必须保留强烈的冬日生活痕迹与刚刚有人活动过的证据：例如太和殿广场与廊道雪地上深浅不一、边缘微塌的雪地脚印，刚被清扫出一条通道的青砖御路以及堆在汉白玉栏杆边的积雪；敞开的太和殿大门与厚重棉门帘，殿内微弱摇曳的暖色宫灯与炭盆火光；殿前铜鼎与香炉中在冷空气里格外清晰的缕缕青烟；被微风吹动、偶尔抖落细碎雪粉的古松枝与宫灯流苏；以及在低角度阳光照射下，屋檐冰凌末端偶尔滴落的融水。

制作一段 60 秒的 4K 电影级漫游视频，设定在大雪初霁的清晨或午后低角度清冷冬日阳光下，天空澄澈湛蓝。充分追求古建建模与冰雪材质的极致真实感：重点刻画红墙墙头与黄色琉璃瓦沟槽内的自然积雪（体现瓦垄间的厚薄差异、背阴面蓬松积雪与向阳面微融反光）、屋檐与螭首下垂挂的晶莹冰凌（含真实折射与内部微小气泡）、雪面的次表面散射（SSS）与微弱晶粒反光、融雪在朱红宫墙与汉白玉台基上留下的深色潮湿水痕、青铜器物表面的白霜与氧化包浆、内金水河薄冰与暗流交错的反射折射，以及清冷冬日阳光、冷蓝色雪地阴影与殿内暖色灯火之间的电影级色温对比。整个场景必须建立在真实三维空间之上，不要依赖只服务于单一镜头的假透视或二维拼接。

请充分利用持续模式与多个子 Agent，自主研究、建模、渲染、审查、比较、修改并反复迭代，让不同子 Agent 从明清礼制与历史还原、古建木构与斗拱比例、冰雪物理与自然做旧（如积雪堆叠逻辑、雪地脚印压实层次、冰凌形态与折射、融雪湿痕）、冬日冷暖光影与清冷空气通透感、环境动态、镜头语言和整体真实感等角度批评当前结果，找出所有暴露 CG 感的破绽（如死白无层次的积雪、排列过于整齐的冰凌、贴图感过重的脚印、缺乏融雪湿润过渡的墙面），并持续改进，直到最终效果仿佛真的有人带着现代电影摄影机穿越回了大雪初霁的盛清紫禁城拍下这段影像。最终交付完整的 Blender 工程、最终视频，以及每轮迭代的关键改进记录
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131555600211575141"></a>

## 无人岛长成未来城市

[← 画廊](gallery.md#world) · [@y_temp4](https://x.com/y_temp4/status/2131555600211575141) · [▶ 43 秒](https://motionvideo.xyz/videos/y_temp4-e63784) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/y_temp4-e63784.md)

**提示词原文**

```text
何もない小さな無人島に植物が生え、動物が現れ、人類が誕生し、農村、中世都市、現代都市、空飛ぶ車が行き交う未来都市へと発展する様子を、超高精細な3Dミニチュアのタイムラプス動画にしてください
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131502013624229932"></a>

## 二十万面镜子围住一颗恒星

[← 画廊](gallery.md#world) · [@Densitylucky](https://x.com/Densitylucky/status/2131502013624229932) · [▶ 20 秒](https://motionvideo.xyz/videos/densitylucky-3447b2) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/densitylucky-3447b2.md)

**社区收录**

```text
请生成一个独立的单文件 HTML 宇宙级 3D 巨构奇观：《戴森球星际工程 · WebGPU 20 万镜阵吞噬恒星（Dyson Swarm WebGPU）》。

核心技术栈（零外部库，纯粹原生 WebGPU 算力极限）：
- 严禁引入 Three.js 或任何外部库、贴图、模型或音频文件。
- 100% 使用浏览器原生 WebGPU API（`navigator.gpu`）与纯手写 **WGSL（Compute Shader + Vertex/Fragment Shader）** 实现，稳定 60fps 流畅运行。

一、四大史诗级宇宙视觉层级
1. **炽烈等离子恒星与磁力日珥（中心核心）**：
 - 高细分恒星本体采用 3D 多层动态湍流噪波着色器，呈现出真实沸腾的光球层米粒对流、暗色太阳黑子与极亮白金内核。
 - 外围包裹柔和的体积日冕光晕（Volumetric Corona Halo）以及数道缓慢翻涌、弧形喷发的炽热磁力日珥（Solar Prominence Loops）。
2. **200,000 片（20 万）WGSL Compute Shader 黄金戴森镜阵（算力核心）**：
 - 使用 WGSL Compute Shader（`workgroup_size(64)`）实时并行驱动 **200,000 片 Instanced 3D 六边形黄金太阳能镜面单元**，分布在 6 层不同轨道半径与倾角、**交错反向旋转的嵌套球壳轨道**上，按开普勒速度公转。
 - **实时朝向与金属高光闪烁**：每片镜面在着色器中自动朝向恒星中心；面向恒星的内侧面呈现极具质感的鎏金高光反射与炽热镜面反光，背向恒星的外侧面呈深邃冷暗的金属剪影并点缀微弱的青蓝色超导能量回路，远看如同整颗恒星被无数闪耀的黄金星环层层吞噬。
3. **巨型轨道主干环与高能聚能激光矩阵（巨物尺度感）**：
 - 建造 3 道巨大无比、交叉环绕恒星的宏伟工业骨架主环（带无数细密闪烁的工业警示航灯，瞬间拉出史诗级巨物比例尺）。
 - 实时渲染数百道动态生灭的**高能聚能激光束（蓝白 / 金白能量光束）**，从密集镜阵汇聚射向轨道主环与外围深空中的 4 座巨型能源中继站。
4. **深空星海与高级电影色调**：
 - 克制细腻的深空繁星与极淡银河尘埃带，开启 ACES 电影级色调映射与克制辉光（Bloom），让强光恒星与暗黑巨构剪影形成极致明暗对比。

二、极具震撼力的交互与「吞噬恒星」建造演示
- **戴森球建造进度滑块（0% → 100%）**：支持手动实时拖动或点击「自动建造演示」，看着 20 万片黄金镜面从零开始逐层展开、锁定轨道，将炽烈恒星一步步包裹吞噬，恒星耀眼的光芒从无数六边形巨构缝隙间迸射而出。
- **「触发恒星超级耀斑」按钮**：一键引发剧烈日冕物质抛射与高能粒子风暴，整片 20 万面戴森镜阵瞬间进入满载充能状态，镜面回路与聚能激光束同步爆亮。
- **双镜头模式（支持鼠标随时接管）**：
 - `[史诗穿梭运镜]`：镜头从极远深空俯瞰整个巨构，随后一路丝滑加速、**直接从旋转的黄金六边形镜阵缝隙之间穿行逼近沸腾的恒星表面**，再拉升俯瞰激光能量网。
 - `[自由环绕]`：左键 360° 自由环绕、滚轮无极缩放（可拉远看全貌，也可拉近看单片旋转镜面与主环航灯）。
- **原生 Web Audio API 宇宙声景**（首次交互自动解锁，角落留极小静音开关）：宏大低沉的恒星等离子轰鸣与空灵的戴森能量共振和弦。
- 界面极简克制：右上角保留硬核技术角标 `WebGPU · 200,000 Dyson Mirrors · 60 FPS`；底部居中单行半透明磨砂玻璃浮岛栏放置进度条与模式按钮。

三、WebGPU 工程健壮性要求（务必严格遵守）
- 所有 Uniform 与 Storage Buffer 结构体严格遵循 WGSL 16 字节对齐（统一用 `vec4<f32>` 打包每个镜面实例的轨道参数、相角、倾角与激活阈值），避免任何对齐或绑定组校验错误。
- 使用 `depth24plus` 深度缓冲正确渲染恒星、巨型轨道环与 20 万 Instanced 六边形镜面的前后遮挡关系；日冕、激光束与耀斑粒子采用关闭深度写入的加法混合（Additive Blending），开启高分屏 DPR 适配；不支持 WebGPU 的浏览器给出简洁提示。

四、内置高码率纯净视频录制功能（必须完整可用）
- 在底部浮岛栏末尾集成原生视频录制模块（基于 `canvas.captureStream(60)` 与 `MediaRecorder`）：
  1. 提供 **`[开始录制 / 停止并下载]`** 以及 **`[一键录制建造+穿梭大片（20s）]`**（点击后自动将建造进度归零、切换至史诗穿梭运镜并立即开启 60fps 录制，在 20 秒内完整呈现「0%→100% 吞噬恒星 + 穿行镜阵 + 超级耀斑爆发」后自动停止并下载）。
  2. 优先选用 `video/webm;codecs=vp9`（自动兼容降级至 `vp8` 或 `video/mp4`），设置 20Mbps（`20_000_000` bps）高码率，确保 20 万片高速旋转镜面的锐利细节与激光束不糊。
  3. 仅捕获 `<canvas>` 画面，所有 HTML 控栏与红色录制计时点（`● REC 00:08`）均**不会被录进成片**，停止后自动触发下载（如 `dyson-swarm-webgpu-60fps.webm`）。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131470229683548483"></a>

## 飞越昔日的旧金山苏特罗浴场

[← 画廊](gallery.md#world) · [@sharifshameem](https://x.com/sharifshameem/status/2131470229683548483) · [▶ 60 秒](https://motionvideo.xyz/videos/sharifshameem-5d2f8a) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/sharifshameem-5d2f8a.md)

**2 轮记录**　Blender

**1 / 2**

```text
I want you to create, design, and render Sutro Baths in San Francisco before it was demolished as a photorealistic scene in Blender. You should collect as many photos of Sutro Baths as possible before it was demolished. Find the scene I made with the Palace of Fine arts. That is one of my favorite scenes.

Render a 60 second 4k fly through of the scene. Make it look photorealistic. Take a look at my other thread with Times Square and look at all the feedback I gave you there. Look at all the feedback I gave you in the Palace of Fine arts thread too. All that feedback applies here too.

Make the scene incredibly detailed, with people doing things that appear realistic. Success is graded on the realism of the scene, the models and scene itself resembling reality, and also how aesthetically and visually pleasing it is to watch the final scene. Take a big emphasis on getting the models, textures, and lighting to be true to reality.
```

**2 / 2**

```text
it still looks like a video game. the interior looks fake. the exterior and surrounding area looks fake. figure out how to make it look like real footage. not a render. it looks fake. figure out how to make it look REAL. re-render. research how to make a scene look real. then do it. use subagents and pass them parts of the video and ask them to determine if it is real or fake, and to provide feedback as to why. then keep going until the subagents say they are real. do not stop until you pass the subagents test.
```

> 第二段是审片反馈。按自己的设备和时间限定重渲次数。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131888346712646123"></a>

## 南天门计划里的鸾鸟和白帝

[← 画廊](gallery.md#world) · [@zhu185178](https://x.com/zhu185178/status/2131888346712646123) · [▶ 58 秒](https://motionvideo.xyz/videos/zhu185178-b5162d) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/zhu185178-b5162d.md)

**提示词原文**　Blender

```text
制作一部以中国航空科幻构想“南天门计划”为主题的科幻动画短片，追求好莱坞科幻大片级别的写实电影质感，片名为《南天门计划·凌霄》。制作前请充分调研南天门计划的世界观、公开概念设计及相关展览资料，深入了解鸾鸟空天载机平台、白帝空天战机、玄女战机、紫火垂直起降飞行器、承影机甲等核心装备的外观造型、设计语言、尺寸比例及结构特征，在尊重原始概念设计的基础上进行电影化的艺术加工，对公开资料中缺失的细节进行合理补充，使所有装备拥有统一、可信且极具未来感的工业设计美学。整部影片以极致的真实感、视觉冲击力、沉浸感和史诗感为核心，呈现一个仿佛真实存在于未来世界的中国空天科技体系。影片可以从宏伟而繁忙的地下指挥中心和巨型机库开始，通过承影机甲苏醒、机械关节联动、沉重脚步踏过积水、地勤人员指挥、紫火垂直起飞、飞行员座舱特写、白帝加速出库、战机编队低空掠过雪山峡谷、高速滚转、大角度侧倾、交叉穿越、垂直爬升、突破厚重云层、飞向近地轨道等一系列富有节奏感的镜头逐步推进，最终通过战机与鸾鸟的巨大尺度反差，循序渐进地揭示空天母舰的庞大舰腹、复杂甲板、舰桥和完整轮廓，在壮丽的地球曲率、晨昏线、太阳曙光与空天编队的宏大画面中迎来视觉高潮。所有模型必须具备影视特效级别的精细度，建立从整体轮廓、中型结构到微观表面细节的多层次设计，充分表现装甲拼接、精密机械关节、液压结构、管线、铆钉、螺栓、检修盖板、散热格栅、舷窗、舰体标识、工业警示涂装及细微使用痕迹，采用高精度 PBR 物理材质、高分辨率纹理、法线贴图、粗糙度贴图、金属度贴图、置换贴图和真实的环境反射，细致区分航空级金属、磨砂合金、陶瓷复合装甲、碳纤维、耐热涂层、橡胶以及多层镀膜玻璃的光学特性，使物体表面在不同角度、不同光照及运动过程中呈现丰富、细腻且符合物理规律的变化，避免塑料感、玩具感、积木感、低多边形感和过度粗糙的程序化噪点。环境必须拥有真实的三维空间和动态变化，可结合真实地形高程数据、卫星影像、高精度环境纹理、动态体积云、分层大气散射、真实天气系统和程序化自然环境进行构建，确保远山、峡谷、云海、地球、海洋及风暴系统拥有丰富细节、自然视差和独立运动，严禁使用静止背景图片简单叠加移动主体。所有物体都应与周围环境产生可信的物理交互，包括机甲落地时的重量反馈、地面震动、水花与涟漪，飞行器起飞时的气流下洗、尘埃卷动、雾气扰动、热浪折射、发动机尾焰、翼尖凝结、穿云扰流及高速运动产生的空气变化，赋予机械真实的质量感、惯性和力量感。人物同样需要达到高度写实的电影级标准，精细表现面部皮肤、眼神、眨眼、呼吸、肌肉变化、头盔材质、面罩反射、服装织物和自然肢体动作，通过人物与巨型装备之间的比例关系建立令人震撼的尺度感。摄影设计遵循真实电影摄影逻辑，采用 2.40:1 宽银幕构图、24fps 电影帧率，灵活运用超广角、长焦压缩、微距特写、低机位仰拍、贴地跟拍、航拍、环绕运镜、前景遮挡、焦点转移和高速追踪镜头，模拟真实摄影机的重量、惯性、快门、景深、曝光变化和自然运动模糊，镜头运动具有明确的叙事目的和情绪张力，兼顾宏大场景与精密细节，避免单调的飞行展示和机械匀速运镜。采用影视级全局光照、光线追踪、环境遮蔽、间接光照、接触阴影、体积光及高动态范围成像，精心设计光源方向、明暗关系、冷暖对比和空间层次，以深邃的冷蓝色、金属灰、克制的暖金色晨光和自然的工业灯光建立统一的视觉风格，保持通透的暗部、柔和的高光滚降、扎实的黑位以及细腻丰富的中间调，避免画面泛灰、过曝、死黑、过度锐化、廉价眩光、虚假光斑和过度饱和。采用电影级色彩管理与后期调色，在保持物理真实的基础上强化戏剧性和史诗氛围，可使用 Blender、Cycles、物理模拟、程序化建模、专业渲染器及其他适合实现高品质画面的技术，自主选择最优制作方案，尽可能提高几何精度、纹理分辨率、光照质量、抗锯齿和渲染采样质量。声音方面采用原创史诗级管弦乐与未来感电子音乐相结合的配乐，搭配具有真实空间感和动态范围的机械运转声、沉重脚步声、气流声、发动机轰鸣、座舱呼吸声、环境混响及低频震撼，合理运用声音的远近变化、方向变化和短暂静默增强沉浸感，全片无对白、无旁白。影片时长建议在 60 秒左右，具体时长完全服从内容、叙事节奏和最终成片质量，所有创作决策都以真实感、电影质感和视觉表现力为最高优先级。制作过程中请以导演、摄影指导、视效总监、灯光师、材质艺术家和声音设计师的专业标准反复审视自己的作品，主动发现并修正模型比例、材质表现、光影逻辑、物理反馈、镜头衔接、人物表演、环境动态及声音设计中的不足，进行多轮测试渲染、逐镜检查、前后对比和自我迭代，直至整部影片在视觉风格、细节密度、真实程度和电影完成度上达到高度统一。最终目标是让观众产生一种正在观看真实好莱坞科幻大片精彩片段的感受，让人相信这些庞大而先进的未来装备确实存在，并在看完之后由衷地感叹，原来这就是南天门计划，竟然如此震撼、如此壮观、如此令人向往。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131790647367786527"></a>

## 用三维建模还原美国白宫

[← 画廊](gallery.md#world) · [@Layton_Gott](https://x.com/Layton_Gott/status/2131790647367786527) · [▶ 68 秒](https://motionvideo.xyz/videos/layton_gott-1e0062) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/layton_gott-1e0062.md)

**社区收录**　Blender

```text
Create an exceptionally detailed, photorealistic cinematic 3D recreation inspired by the White House using Blender and Python.

Independently research publicly available architectural photography, exterior references, decorative styles and ceremonial interior imagery. Create a recognizable exterior, landscaped surroundings and standalone artistic recreations of iconic interiors. Keep the interiors disconnected and fictionalize spatial relationships rather than reconstructing actual internal blueprints, access routes or security-sensitive layouts.

The final result should look like a professionally produced architectural visualization, with exceptional geometry, materials, furniture, textures, lighting, environmental detail and cinematic camera movement.

Requirements:

- Use Google Colab for GPU rendering since my local GPU is occupied.
- Independently research and select suitable, legally reusable references and assets.
- Build as much as possible programmatically through Blender Python.
- Continuously render previews, visually inspect them, identify weaknesses and improve the results.
- Prioritize realism and visual quality over execution speed.
- Save checkpoints, scripts and project files throughout development.
- Track execution time, render iterations, compute consumption and human interventions.
- Stay within an explicitly approved Colab compute budget.

Deliver a polished cinematic video, high-resolution stills, the editable Blender project and all source scripts.

Work independently from research through final production. Do not stop after creating a plan or preliminary prototype. Continue iterating until the result meets a professional architectural visualization quality standard or the approved compute budget is exhausted.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131724956014711037"></a>

## 煤矿双井架的战损与重建

[← 画廊](gallery.md#world) · [@kunal_twts](https://x.com/kunal_twts/status/2131724956014711037) · [▶ 18 秒](https://motionvideo.xyz/videos/kunal_twts-82c7b6) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/kunal_twts-82c7b6.md)

**提示词原文**

```text
The twin 75 m lattice headframes of Fosse no 15-15 bis at Loos-en-Gohelle, first intact as built in 1909, then a low flight through their wartime destruction, ending on a 4 s push-in over the restored 1919 Library of Congress panorama of Lens (LC-USZ62-134426, no known restrictions).
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131908578323898529"></a>

## 走进赛博朋克风的东京夜街

[← 画廊](gallery.md#world) · [@hanghuang_](https://x.com/hanghuang_/status/2131908578323898529) · [▶ 36 秒](https://motionvideo.xyz/videos/hanghuang_-2b95f5) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/hanghuang_-2b95f5.md)

**社区收录**　Blender

```text
I want you to create and design a 36-second (24fps, 864 frames) cinematic Cyberpunk 2077–style Tokyo night street scene in Blender 4.5.9 LTS (~/opt/blender-4.5.9-linux-x64/blender) from scratch. Study all 20 reference screenshots in ./references/ carefully — match their deep night contrast, vivid neon colors, wet reflections, Japanese signage, and street life.

Make the scene incredibly detailed and architecturally coherent, with realistic people (with subtle, believable cyberware — never Lego-like or toy robots) doing natural things, cars and pedestrians obeying real street layout with zero clipping, and realistic weather without obsessing over umbrellas.

You can take 60 minutes on this, no problem at all — it's not urgent and I prefer it to be extraordinarily polished.

Think big and push to a 95/100 Cyberpunk 2077 Path Tracing / feature-film quality masterpiece.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131758258528661688"></a>

## 沿故宫中轴线飞入三大殿

[← 画廊](gallery.md#world) · [@moonflame365](https://x.com/moonflame365/status/2131758258528661688) · [▶ 60 秒](https://motionvideo.xyz/videos/moonflame365-ac604b) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/moonflame365-ac604b.md)

**社区收录**　Blender

```text
使用 Blender，以照片级真实的质量，将北京故宫（紫禁城）重建为一个完整、可信、可从任意机位拍摄的三维世界。深入研究明清官式建筑规制、故宫中轴线空间格局及真实实景细节，精确还原午门、内金水河与金水桥、太和门、太和殿广场、三层汉白玉须弥座台基（丹陛御路、望柱、螭首）、三大殿主体与典型宫殿室内空间（如金砖地面、沥粉贴金蟠龙柱、藻井、宝座屏风、隔扇窗棂），以及周边红墙、黄琉璃瓦、斗拱彩画、铜缸、日晷、嘉量、古树、院落墁地砖等全部建筑与环境细节。整个场景必须建立在真实三维空间与物理尺度之上，严禁使用只服务于单一镜头的假透视或二维拼接。场景中不需要出现任何人物，但必须具备强烈而克制的真实世界痕迹与历史沧桑感——包括汉白玉的风化与雨渍、砖缝微尘与磨损、宫墙大漆和彩画的自然褪色与细微色差、琉璃瓦釉面温润变化、铜器包浆、微风拂动古树枝叶与河面涟漪，以及阳光穿透殿门窗棂洒入室内的自然光影与微尘，确保室外、周边环境与殿宇室内都拥有同等级别的真实质感。制作一段 60 秒的 4K 电影级漫游视频，流畅衔接室外宏大空间、建筑工艺特写与殿宇室内镜头，全面追求建模精度、PBR 材质与做旧、自然光与全局光照、空气透视、反射折射、环境微动态以及真实电影摄影机镜头语言（自然景深、运动模糊、真实动态范围与克制的胶片色彩，避免悬浮感游戏运镜和廉价渲染感）。请充分利用持续模式与多个子 Agent，自主完成考据、建模、材质、布光、渲染、审查、修改与反复迭代：一方面安排不同子 Agent 从历史规制、建筑结构、室内外材质、光照氛围、周边环境与镜头语言等维度挑刺；另一方面将每轮渲染出的不同片段（涵盖室外、室内及周边环境）拆开交给独立子 Agent 进行“真假实拍判定”，让它们明确指出哪些画面仍像电子游戏、室内或室外哪里发假，并逐项解释暴露 CG 感的破绽。针对所有指出的问题自主研究写实解决方案并付诸实践、重新渲染，持续迭代直到负责盲测的子 Agent 一致认为各片段已达到实拍影像水准、彻底消除渲染感与游戏感；在全部片段通过子 Agent 真实性测试之前不要停止。最终交付完整的 Blender 工程、最终 4K 视频，以及每轮迭代发现的破绽与关键改进记录。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131674578925584455"></a>

## 玄女穿越云海与鸾鸟会合

[← 画廊](gallery.md#world) · [@zhu185178](https://x.com/zhu185178/status/2131674578925584455) · [▶ 30 秒](https://motionvideo.xyz/videos/zhu185178-065900) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/zhu185178-065900.md)

**提示词原文**　Blender

```text
请以“南天门计划”为背景，制作一部30秒左右的科幻动画短片，追求好莱坞科幻大片级别的写实电影质感。以“玄女”无人机穿越云海、冲向太空，与“鸾鸟”空天母舰会合为主线，通过高速跟拍、贴近机身的特写和宏大的太空远景，展现未来航空科技的速度感与巨物带来的震撼。采用电影级宽银幕构图，冷蓝色调搭配金色晨光，注重真实的金属材质、机械细节、光影变化和物理运动规律，搭配极具冲击力的音效和史诗级配乐。整体要有强烈的沉浸感、视觉冲击力和中国硬科幻独有的浪漫，让人感觉这些画面是真实拍摄出来的。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131592485776543946"></a>

## 看埃菲尔铁塔一层层建成

[← 画廊](gallery.md#world) · [@jimcarter_third](https://x.com/jimcarter_third/status/2131592485776543946) · [▶ 60 秒](https://motionvideo.xyz/videos/jimcarter_third-319c12) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/jimcarter_third-319c12.md)

**社区收录**　Blender

```text
I want you to create, render and design a Blender scene of the progression of the building of the Eiffel Tower. Look for any references, documents, photos etc... Take inspiration from other photorealistic scene.   The goal is to create the most photorealistic scene possible and record a trailer for it. It need to be breathtaking from outside and inside. Use cinematic lightning at a good time of the day. Make full use of materials and lightning. Take reference if you need NPC/Humans. Study any videos and animations you need.  Make the scene incredibly detailed with life inside./around it as if you were there in person and experiencing it at the time. It need to look good on still and in motion. Don’t stop until it’s photorealistic. Plan your time wisely, you want to render Blender Cycle at 4K for a 24 FPS 60 Seconds movie as a deliverable in the end and you run on an M5 Max.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131519443230663107"></a>

## 穿过悬浮岛上的未来都市

[← 画廊](gallery.md#world) · [@ZryMiller](https://x.com/ZryMiller/status/2131519443230663107) · [▶ 54 秒](https://motionvideo.xyz/videos/zrymiller-fbc415) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/zrymiller-fbc415.md)

**3 轮记录**　参考素材

**1 / 3**

```text
I want you to make a floating island video similar to what I just attached. However it should be of a futuristic city. Go ultra detailed. then do a full pan through the city that hits on all of the most interesting points. All in three.js
```

**2 / 3**

```text
Can you add some lofi music to it?
```

**3 / 3**

```text
Okay this is a fine first draft. Lets push this further. I want more detail and more realisim. Really push how detailed you can make it. Think you will blow my mind its so detailed next time you show me. Also, run three astra 6.3 judge rounds before showing me again. Make sure you are only using astra builders.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131479621480903035"></a>

## 重建大火前的伦敦水晶宫

[← 画廊](gallery.md#world) · [@Vaibhav_Gareja](https://x.com/Vaibhav_Gareja/status/2131479621480903035) · [▶ 作品](https://motionvideo.xyz/videos/vaibhav_gareja-15ef3a) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/vaibhav_gareja-15ef3a.md)

**社区收录**　Blender

```text
I want you to create, render and design a Blender scene of the Crystal Palace in London that got destroyed in a fire. Look for any references, documents, photos etc... Take inspiration from other photorealistic scene.   The goal is to create the most photorealistic scene possible and record a trailer for it. It need to be breathaking from outside and inside. Use cinematic lightning at a good time of the day. Make full use of materials and lightning. Take reference if you need NPC/Humans. Study any videos and animations you need.  Make the scene incredibly detailled with life inside. It need to look good on still and in motion. Don’t stop until it’s photorealistic. Plan your time wisely, you want to render Blender Cycle at 4K for a 24 FPS 60 Seconds movie as a deliverable in the end and you run on an M5 Max. You’re free to stop any other GPU process that get in your way I’ll be sleeping.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131726114188079181"></a>

## 蒸汽机车穿过兰德瓦瑟高架桥

[← 画廊](gallery.md#world) · [@kunal_twts](https://x.com/kunal_twts/status/2131726114188079181) · [▶ 15 秒](https://motionvideo.xyz/videos/kunal_twts-3c6865) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/kunal_twts-3c6865.md)

**提示词原文**

```text
An RhB G 4/5-style steam locomotive (SLM 1904) crosses the six-arch curved limestone Landwasser Viaduct (136 m, 65 m high, 100 m radius) and dives into the tunnel portal.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131650489515430004"></a>

## 像无人机一样飞越龙宫

[← 画廊](gallery.md#world) · [@Ayu_AI_0912](https://x.com/Ayu_AI_0912/status/2131650489515430004) · [▶ 作品](https://motionvideo.xyz/videos/ayu_ai_0912-b10d80) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ayu_ai_0912-b10d80.md)

**社区收录**　参考画面

```text
あなたは世界最高峰の3DCGクリエイター兼映像監督です。
Three.jsの限界に挑戦し、あなたの最高の実力を見せてください。

【題材：〇〇〇〇】

この題材をもとに、コードだけで幻想的かつ実写風の3D世界を構築し、その世界をドローンで巡るような映画品質の動画を制作してください。

■ 制作条件
・Three.js、WebGL、GLSLを使用
・必要に応じてPython、C++、FFmpegを併用
・外部の画像、動画、3Dモデル、音楽素材は使用しない
・すべての立体形状、テクスチャ、自然物、光、音をプログラムで生成
・画像生成AIや動画生成AIは使用しない
・静止画を動かす疑似3Dは禁止
・実際に立体空間を構築し、カメラを移動させること

■ 映像のクオリティ
・フォトリアルでシネマティックな描写を追求
・物理法則を意識したライティング
・光の反射、屈折、陰影、間接光、空気遠近法
・ボリュームライト、微細な浮遊物、自然な霞
・プロシージャルテクスチャによる細かな質感
・自然物には不規則性と個体差を持たせる
・人工物には装飾、継ぎ目、凹凸、経年変化まで作り込む
・水、風、植物、生物などは自然に動かす
・単純な図形の組み合わせやローポリ感を極力なくす
・映画のようなカラーグレーディングを施す

■ カメラワーク
・大胆で滑らかなFPVドローン風
・俯瞰から一気に降下する
・被写体の間をすり抜ける
・地表や水面すれすれを飛行する
・細部に接近してスケール感を演出する
・被写体を中心にダイナミックに旋回する
・最後は上昇しながら引き、壮大な全景を見せる
・自然な加減速、慣性、バンク、モーションブラーを表現
・カメラが物体を貫通しないようにする

■ 映像構成
0〜4秒：世界観に引き込む印象的な導入
4〜10秒：空間を駆け抜ける迫力ある探索
10〜17秒：主役となる被写体への接近と旋回
17〜22秒：壮大な全景とタイトル
22〜24秒：余韻のあるエンドカード

題材に合わせて最適な演出を自主的に考えてください。

■ 音響
・外部音源は使用せずPythonで合成
・世界観に合ったオリジナルBGM
・環境音、生物の声、風、水、移動音など
・カメラの動きに合わせた立体的な音響演出
・エンドカードにも音楽の余韻を残す

■ 出力仕様
・1920×1080
・24fps
・約24秒
・16:9
・音声付きMP4（H.264 / AAC）
・操作画面やUIは映像に入れない
・スマートフォンで保存できる軽量版も作成

■ 制作手順
・利用可能な実行環境と処理性能を確認
・最初に複数のテスト静止画をレンダリング
・構図、質感、光、動きを確認して改善
・本番レンダリングの前に所要時間を提示
・PCへの負荷を抑え、低優先度で処理
・30フレームごとに短い休止を入れる
・完成後に全フレームと音声を検査

■ 最終提出物
・完成した着色済みMP4動画
・スマートフォン用MP4動画
・代表的な完成静止画
・再現可能なソースコード一式

コードの提示だけで終わらせず、実際にコードを実行し、レンダリングして、完成した動画ファイルを提出してください。

デザインや演出の詳細はあなたに任せます。
見た人が「これを本当にコードだけで作ったの？」と驚くような作品を目指してください。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131784953285538126"></a>

## 走进空无一人的《清明上河图》

[← 画廊](gallery.md#world) · [@cnyzgkc](https://x.com/cnyzgkc/status/2131784953285538126) · [▶ 59 秒](https://motionvideo.xyz/videos/cnyzgkc-98d86b) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/cnyzgkc-98d86b.md)

**社区收录**　Blender

```text
使用 Blender，以照片级真实的质量，将张择端的《清明上河图》重建为一个完整、可信、可从不同机位拍摄的三维世界。深入研究原画全部细节，以及北宋时期的建筑、城市规划、桥梁、船舶、商铺、道路、水系、器物、材料与市井环境，尽可能精确地还原虹桥、汴河、两岸街市、船只和整体城市空间结构。场景中不需要出现任何人物，但必须保留强烈的生活痕迹与刚刚有人活动过的证据，例如开着门的店铺、摆放好的货物、停靠和轻微晃动的船只、被风吹动的旗帜与布料、使用过的器物、灯光、烟火痕迹以及丰富的环境细节。制作一段 60 秒的 4K 电影级漫游视频，充分追求建筑建模、材质、水面、木材、石材、瓦片、布料、自然光、空气透视、反射、折射、环境动态和镜头语言的真实感。整个场景必须建立在真实三维空间之上，不要依赖只服务于单一镜头的假透视或二维拼接。请充分利用持续模式与多个子 Agent，自主研究、建模、渲染、审查、比较、修改并反复迭代，让不同子 Agent 从历史还原、建筑结构、材质、光照、环境动态、镜头语言和整体真实感等角度批评当前结果，找出所有暴露 CG 感的破绽，并持续改进，直到最终效果仿佛真的有人带着现代电影摄影机穿越回了北宋拍下这段影像。最终交付完整的 Blender 工程、最终视频，以及每轮迭代的关键改进记录。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131895362822820287"></a>

## 两辆 F1 赛车在斯帕雨中缠斗

[← 画廊](gallery.md#world) · [@moodomac](https://x.com/moodomac/status/2131895362822820287) · [▶ 10 秒](https://motionvideo.xyz/videos/moodomac-f98ecd) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/moodomac-f98ecd.md)

**提示词原文**

```text
Two F1 cars battling in the rain at Spa, rapid downshift shots, high-speed motion, raindrops on the lens. Score by Hans Zimmer (F1).
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131584262016991268"></a>

## 纸灯照亮倒悬的老木楼

[← 画廊](gallery.md#world) · [@YFeng2022](https://x.com/YFeng2022/status/2131584262016991268) · [▶ 作品](https://motionvideo.xyz/videos/yfeng2022-8bc95b) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/yfeng2022-8bc95b.md)

**社区收录**　Three.js

```text
用 Three.js + TypeScript 做一支 30 秒、16:9、1080p、30 fps 的纯代码短片。一镜到底，无旁白。生成老木楼、纸灯、雕花栏杆、斗拱和倒悬楼；所有几何、材质、动画和音效均由代码生成，不加载外部模型、贴图或声音。程序合成木楼细响和配乐。先交可播放预览，再导出 MP4。

0–7 秒｜灯来，楼才出现。 镜头贴着旧木地板向前，一盏纸灯自行沿回廊缓缓漂来。暖光先照出地板上的磨痕，再爬上朱漆剥落的木柱。栏杆的影子一根根掠过画面，比楼本身更早让观众看懂空间。

7–15 秒｜影子折下去。 灯转过天井拐角，木栏的投影沿地板移动。影子越过井口时，贴地的轮廓沿边缘向下折，第一根真实的木梁从轮廓里翻出来，接着斗拱咬合、栏杆立起。先让观众看清一处木构怎么扣上，再显露下一层。不要用缩放、闪光或烟雾跳过组装。

15–23 秒｜镜头下井。 镜头跟灯穿过天井的空口，不穿实体、不滚转。贴近一组刚合拢的斗拱后横移，让近处木梁和远处楼层产生明显的视差。倒悬楼的木梁要能遮住灯、也能在别处投影，不能只是贴在地板上的一张黑图。

23–30 秒｜两座楼，一盏灯。 镜头从下方拉到天井侧面。上方木楼正立，下方木楼倒悬，灯停在中线。留两秒让观众看懂两座楼的关系，再让木头的最后一声回响慢慢退掉。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131503325447065982"></a>

## 20秒海中岩石小动画

[← 画廊](gallery.md#world) · [@Histriaenegcio1](https://x.com/Histriaenegcio1/status/2131503325447065982) · [▶ 20 秒](https://motionvideo.xyz/videos/histriaenegcio1-db5eca) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/histriaenegcio1-db5eca.md)

**提示词原文**

```text
quero testar sua capacidade de fazer vídeos. pode fazer uma animação rápida para mim de 20 segundos sobre rochas marinas?
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131940923269583051"></a>

## 从太空俯冲到东京晴空塔

[← 画廊](gallery.md#world) · [@Ayu_AI_0912](https://x.com/Ayu_AI_0912/status/2131940923269583051) · [▶ 15 秒](https://motionvideo.xyz/videos/ayu_ai_0912-9132eb) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/ayu_ai_0912-9132eb.md)

**提示词原文**　Three.js

```text
Three.jsで宇宙から地球にダイブして、夜の東京スカイツリーをドローンでぐるっと一周する、超絶リアルな15秒の動画を作って。映像も音楽も全部コードでね。あなたの本気、見せるのよ！
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131922238421266496"></a>

## 宋朝上元夜的天灯与河灯

[← 画廊](gallery.md#world) · [@akokoi1](https://x.com/akokoi1/status/2131922238421266496) · [▶ 30 秒](https://motionvideo.xyz/videos/akokoi1-cad84e) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/akokoi1-cad84e.md)

**提示词原文**　Blender

```text
做一个宋朝上元节的30秒的CG动画，使用blender，要求做到3A游戏级别画质，超真实的质感，包括但不限于花灯、孔明灯、水灯、等场景和习俗，尽量避免人物出现，反复打磨细节和质感，直到你觉得满意为止
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131647907325735295"></a>

## 未来城市里的永动机设想

[← 画廊](gallery.md#world) · [@SHINPI_e5r](https://x.com/SHINPI_e5r/status/2131647907325735295) · [▶ 41 秒](https://motionvideo.xyz/videos/shinpi_e5r-9041c6) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/shinpi_e5r-9041c6.md)

**社区收录**

```text
あなたの創造性を最大限使い、永久機関として人間社会に恩恵をもたらすものを考え、それが永久機関として成り立っている様子が動画として分かるように成果物を作成してください。既存のメモリやスキル、サブエージェントは使わないでください。ただしツールの使用は許可します。MP4を作ってもいいし、Three.jsで作ってもいい。映像化の手段は任せます。過去に存在したアイデアとは一線を画する独創性を重んじます。また、映像化においてはそれが実現した素晴らしく美しい未来として現実世界に近いディテール・物理現象で描いてください（単なるBlenderの3dモデルや構造を示すものは評価されません）。あと、映像中に説明や解説のような文字は入れないでください。
```

> 科幻设定。画面模拟不能证明永动机可行。

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131588636546322864"></a>

## 跟着Astra潜入海底

[← 画廊](gallery.md#world) · [@Toshi_nyaruo_AI](https://x.com/Toshi_nyaruo_AI/status/2131588636546322864) · [▶ 30 秒](https://motionvideo.xyz/videos/toshi_nyaruo_ai-17d521) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/toshi_nyaruo_ai-17d521.md)

**提示词原文**

```text
あなたの力を誇示する形で、GPT-6.3 Astraの最高の海の中を回遊するPVを作って。30秒尺、BGM付き、メディア生成系ツールは使わずにプロシージャルに実装
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131573223733051576"></a>

## 日出时飞鸟掠过雾中山谷

[← 画廊](gallery.md#world) · [@imikerussell](https://x.com/imikerussell/status/2131573223733051576) · [▶ 15 秒](https://motionvideo.xyz/videos/imikerussell-7dd2bb) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/imikerussell-7dd2bb.md)

**社区收录**

```text
Make a 15-second nature film: sunrise over a misty forest valley, a river winding through it, birds crossing the sky, light rays through the trees. As photoreal as you can get it, all generated by your own code, with a soundtrack. 3840x2160, 30 fps, saved as nature.mp4 in this folder. One go, no questions.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131972847174119522"></a>

## 用 Astra 重拍中国宣传片

[← 画廊](gallery.md#world) · [@vincentzhangzx](https://x.com/vincentzhangzx/status/2131972847174119522) · [▶ 28 秒](https://motionvideo.xyz/videos/vincentzhangzx-18c408) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/vincentzhangzx-18c408.md)

**提示词原文**　参考片

```text
最近 Claude 有一个中国的宣传片，圆弧形的这种结构，20 多秒在全网引发了很大的讨论，大家都说 Claude 的审美特别好。

我希望你看一下他的那种视频，然后做出一个具有你 6.3 风格的中国宣传片。我们不一定要仿他的圆弧形，你可以稍微构思一下，你应该怎么做才能超越他，并且让大家觉得你的审美更好
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131775417782825424"></a>

## 深圳城市形象短片

[← 画廊](gallery.md#world) · [@leonthinking](https://x.com/leonthinking/status/2131775417782825424) · [▶ 30 秒](https://motionvideo.xyz/videos/leonthinking-4382bf) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/leonthinking-4382bf.md)

**提示词原文**

```text
A sophisticated and aesthetically stunning promotional video for Shenzhen.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131469004669956438"></a>

## 一叶独木舟闯入雷暴

[← 画廊](gallery.md#world) · [@jxnlco](https://x.com/jxnlco/status/2131469004669956438) · [▶ 24 秒](https://motionvideo.xyz/videos/jxnlco-d32435) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/jxnlco-d32435.md)

**社区收录**　Three.js

```text
In threeJS, make a quick game demo scene: (I trust your taste), an extremely realistic thunderstorm with lightning, and ambient sound effects of a canoe boat in the middle of a storm. He falls out into the water. I don't want it to be playable.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131650915442810915"></a>

## 穿过云层寻访山海经异兽

[← 画廊](gallery.md#world) · [@sido2038](https://x.com/sido2038/status/2131650915442810915) · [▶ 60 秒](https://motionvideo.xyz/videos/sido2038-f0de1e) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/sido2038-f0de1e.md)

**社区收录**　Blender

```text
使用Blender，以照片级真实的质量复刻《山海经》整个世界观，制作一段60秒的4K电影级连续镜头，从山海经全景的世界地图出发，跟随镜头逐步高速地穿过大气层与云层，最终抵达一座座云雾萦绕的深山中，从这个构图中就能感受到这里盘踞着各种上古异兽。然后一一出现具有代表性的上古异兽（需要对它有介绍）。深入研究电影设定和山海经存量资料，充分利用子 Agent 持续优化异兽形态结构、环境细节、尺度感、光影和摄影机运动，直到达到尽可能接近顶级东方奇幻/神话冒险 电影的视觉水准。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131590687783039425"></a>

## 跟着猫的视角在家里跑酷

[← 画廊](gallery.md#world) · [@abakagunduz](https://x.com/abakagunduz/status/2131590687783039425) · [▶ 19 秒](https://motionvideo.xyz/videos/abakagunduz-7d8223) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/abakagunduz-7d8223.md)

**提示词原文**　参考素材

```text
bu evi 3d bir şekilde birebir modelle ve bir kedinin gözünden bu evde sinematik bi parkur videosu alalım.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131652072894570832"></a>

## 飞越江南三城的雪景

[← 画廊](gallery.md#world) · [@0xAPTX](https://x.com/0xAPTX/status/2131652072894570832) · [▶ 30 秒](https://motionvideo.xyz/videos/0xaptx-30733d) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/0xaptx-30733d.md)

**社区收录**

```text
用代码生成一段江南雪景视频，选取苏州、南京、杭州三个城市，每个城市两个经典景点。
- 采用三维场景建模，模拟无人机航拍视角。
- 镜头包含低空飞行、穿越桥洞、环绕建筑、俯冲拉升。
- 实现动态飘雪、水面波纹、建筑倒影和灯光效果。
- 画面精美，运镜流畅自然，避免幻灯片式动画。
- 搭配沉浸式国风背景音乐。
- 输出1080P、60FPS、16:9横屏、30秒MP4视频。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131938075769294885"></a>

## 照着实景地图拍家乡宣传片

[← 画廊](gallery.md#world) · [@beimeidayouge](https://x.com/beimeidayouge/status/2131938075769294885) · [▶ 60 秒](https://motionvideo.xyz/videos/beimeidayouge-0df8a5) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/beimeidayouge-0df8a5.md)

**社区收录**　地图或地名

```text
执行完整的城市宣传片制作流程。参考真实卫星地图、地理坐标、实景摄影、航拍影像、
地方志及官方文旅资料，确保地标真实性与地方辨识度。

重点突出当地最具代表性的自然风光、历史文化、
非遗工艺、特色产业与现代城市景观。

宁缺毋滥，禁止使用通用素材凑数。

严格参考上传视频的摄影美学、构图、轮廓匹配转场、
双语字幕及音乐卡点，适当放慢剪辑节奏。

所有镜头独立生成高清静态图片，
纯代码实现动画、光影、视差、自然动态及后期剪辑。

禁止使用AI视频生成模型。

保留原始BGM。

最终交付：
30秒，9:16竖屏，2160×3840，4K MP4成片，
以及完整静帧、地理考证资料和工程文件。

全自动执行，直接出成片。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131841432574886272"></a>

## 回到一千五百年前的狮子岩

[← 画廊](gallery.md#world) · [@AkshikaW](https://x.com/AkshikaW/status/2131841432574886272) · [▶ 54 秒](https://motionvideo.xyz/videos/akshikaw-bcf7e5) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/akshikaw-bcf7e5.md)

**社区收录**

```text
Recreate Sigiriya in Sri Lanka as it would have looked 1,500 years ago, based on archaeological evidence. Include cinematic animations, background music and narration.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131747350246990160"></a>

## 暮色中的城市天际线倒映在河里

[← 画廊](gallery.md#world) · [@VectorBench](https://x.com/VectorBench/status/2131747350246990160) · [▶ 15 秒](https://motionvideo.xyz/videos/vectorbench-aedf61) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/vectorbench-aedf61.md)

**提示词原文**

```text
A city skyline reflected in a river at dusk.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131738633099186370"></a>

## 十秒看班加罗尔

[← 画廊](gallery.md#world) · [@18praneeth](https://x.com/18praneeth/status/2131738633099186370) · [▶ 20 秒](https://motionvideo.xyz/videos/18praneeth-106e36) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/18praneeth-106e36.md)

**提示词原文**

```text
hey make me 10s video on how you see bengaluru
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131677079234339094"></a>

## 朱雀列车不动，周围世界切换

[← 画廊](gallery.md#world) · [@Suzacque](https://x.com/Suzacque/status/2131677079234339094) · [▶ 26 秒](https://motionvideo.xyz/videos/suzacque-6d497f) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/suzacque-6d497f.md)

**提示词原文**　角色图标

```text
朱雀アイコンを使って現実には絶対に撮影できない映像を作って。圧倒的なスピード感とダイナミックなカメラワーク。電車の位置はそのままに周囲の世界だけが次々と切り替わるように。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131555876997583321"></a>

## 韦布望远镜展开五层遮阳膜

[← 画廊](gallery.md#world) · [@YFeng2022](https://x.com/YFeng2022/status/2131555876997583321) · [▶ 作品](https://motionvideo.xyz/videos/yfeng2022-7910ab) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/yfeng2022-7910ab.md)

**社区收录**　Three.js

```text
用 Three.js + TypeScript 做一支 30 秒、16:9 的《韦布展开》。一镜到底，不配旁白。NASA 资料只做结构参考，不加载外部模型、贴图或视频。用程序生成支架、拉索、五层薄膜和金色主镜。  开场贴近折叠的银膜，日光只勾出褶皱的边缘；随后绕到下方，看两侧支架伸出，带动薄膜铺开，拉索把五层膜依次张紧；最后横移到侧面，留两秒让观众数清五层，再拉远露出整台望远镜。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131908207232590311"></a>

## 用圆弧构图拍深圳宣传片

[← 画廊](gallery.md#world) · [@RohoQinAI](https://x.com/RohoQinAI/status/2131908207232590311) · [▶ 20 秒](https://motionvideo.xyz/videos/rohoqinai-9e45d9) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/rohoqinai-9e45d9.md)

**提示词原文**

```text
帮我复刻最近很火的圆弧中国宣传片视频，做一个同款，极具美感的深圳宣传片视频。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131642356189544707"></a>

## 日系动画里的风景转场

[← 画廊](gallery.md#world) · [@fmartigarro](https://x.com/fmartigarro/status/2131642356189544707) · [▶ 作品](https://motionvideo.xyz/videos/fmartigarro-c6a625) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/fmartigarro-c6a625.md)

**社区收录**

```text
Create a beautiful 10-15 second Japanese animation. I want landscape involved. Make it the most beautiful you can think of. I want stunning transitions and landscapes
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131554908243738725"></a>

## 新加坡地图的三维动画

[← 画廊](gallery.md#world) · [@yugenelee](https://x.com/yugenelee/status/2131554908243738725) · [▶ 10 秒](https://motionvideo.xyz/videos/yugenelee-0518bf) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/yugenelee-0518bf.md)

**社区收录**

```text
Create a really cool 3D animation using code that represents Singapore’s map or a globe. Make it 10 seconds long with sound effects.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131766968177045637"></a>

## 成都街头的人物转场

[← 画廊](gallery.md#world) · [@dreamd_builds](https://x.com/dreamd_builds/status/2131766968177045637) · [▶ 71 秒](https://motionvideo.xyz/videos/dreamd_builds-b153df) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/dreamd_builds-b153df.md)

**提示词原文**

```text
做一支高级感强且唯美的成都市宣传片视频，注意人物转换，脸型等问题。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131808929642594712"></a>

## 从低空飞起环绕广州塔

[← 画廊](gallery.md#world) · [@TanLuAI](https://x.com/TanLuAI/status/2131808929642594712) · [▶ 作品](https://motionvideo.xyz/videos/tanluai-2cf12d) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/tanluai-2cf12d.md)

**社区收录**　参考图

```text
请根据我提供的地点和参考图片，使用 纯代码构建高精度写实三维场景，并制作电影级航拍视频。  
主动联网搜集实景照片、建筑结构、OpenStreetMap地理数据、高清材质、植被模型及HDRI天空素材。  
重点还原建筑细节、道路、绿化、水面、真实光影和城市空间布局。模拟无人机低空推进、升空、环绕、俯瞰及拉远运镜。  
不使用Blender，不使用AI生图代替三维渲染。  
先制作一张4K写实渲染样片，确认后输出30秒1080P及4K视频、交互式三维场景和完整源码。  
直接执行建模和渲染，素材不足时主动寻找公开资料
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131945466468466806"></a>

## 一分钟看天津海河夜景

[← 画廊](gallery.md#world) · [@qloog](https://x.com/qloog/status/2131945466468466806) · [▶ 60 秒](https://motionvideo.xyz/videos/qloog-14f0a8) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/qloog-14f0a8.md)

**提示词原文**

```text
做一支高级感强且唯美的中国天津的宣传片，时长一分钟
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131811320097853617"></a>

## 让图片里的未来城市活起来

[← 画廊](gallery.md#world) · [@SmokeAwayyy](https://x.com/SmokeAwayyy/status/2131811320097853617) · [▶ 作品](https://motionvideo.xyz/videos/smokeawayyy-25154a) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/smokeawayyy-25154a.md)

**社区收录**　参考图

```text
Bring this city to life. Output a video as mp4. Do what needs to be done. Make it look the same quality as that image and feel like I'm actually in a living city. Make no mistakes. And have fun.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131785631168897332"></a>

## 维港上空迎接 2027 的烟花

[← 画廊](gallery.md#world) · [@DA1CUHK](https://x.com/DA1CUHK/status/2131785631168897332) · [▶ 作品](https://motionvideo.xyz/videos/da1cuhk-4d8f43) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/da1cuhk-4d8f43.md)

**社区收录**　Blender

```text
Create a 2027 New Year’s fireworks animation over Hong Kong's Victoria Harbour in Blender.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131758962722972036"></a>

## 走进血染钟楼的哥特小镇

[← 画廊](gallery.md#world) · [@yupi996](https://x.com/yupi996/status/2131758962722972036) · [▶ 25 秒](https://motionvideo.xyz/videos/yupi996-cfebdc) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/yupi996-cfebdc.md)

**社区收录**

```text
帮我分析理解「血染钟楼」这款游戏的背景和世界观，发挥你的顶级编程和审美能力，制作一个实拍风格完全仿真的血染钟楼场景视频
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131800284410351923"></a>

## 走进印度拉贾斯坦邦的焦特布尔

[← 画廊](gallery.md#world) · [@_muskan_verse](https://x.com/_muskan_verse/status/2131800284410351923) · [▶ 作品](https://motionvideo.xyz/videos/_muskan_verse-2df30e) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/_muskan_verse-2df30e.md)

**社区收录**

```text
Create a cinematic 2–3 minute travel film showcasing Jodhpur, Rajasthan
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131788430380356011"></a>

## 无人机飞过三维巴黎街景

[← 画廊](gallery.md#world) · [@freddmts](https://x.com/freddmts/status/2131788430380356011) · [▶ 作品](https://motionvideo.xyz/videos/freddmts-65c871) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/freddmts-65c871.md)

**社区收录**　Three.js

```text
Recreate Paris in 3D with Three.js and a cinematic drone shot.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131751662595534983"></a>

## 扬帆出海的海盗船

[← 画廊](gallery.md#world) · [@robiot](https://x.com/robiot/status/2131751662595534983) · [▶ 作品](https://motionvideo.xyz/videos/robiot-58ff98) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/robiot-58ff98.md)

**社区收录**　Three.js

```text
make a three.js animation of a pirate boat sailing
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131780436909240713"></a>

## 雪中飞过西湖十景

[← 画廊](gallery.md#world) · [@cooconsbit](https://x.com/cooconsbit/status/2131780436909240713) · [▶ 作品](https://motionvideo.xyz/videos/cooconsbit-f0aae0) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/cooconsbit-f0aae0.md)

**社区收录**

```text
雪落西湖，西湖十景

采用 AI 写实模拟无人机航拍，有动态运镜。出一个 1 分钟左右的视频
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131768877474574712"></a>

## 让清明上河图动起来

[← 画廊](gallery.md#world) · [@TonyZhang12025](https://x.com/TonyZhang12025/status/2131768877474574712) · [▶ 18 秒](https://motionvideo.xyz/videos/tonyzhang12025-d655f0) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/tonyzhang12025-d655f0.md)

**社区收录**

```text
给我开一个子代理，用6.3 Astra Utral做一个清明上河图的视频
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131642218419253263"></a>

## F1 赛车从蓝图到赛道

[← 画廊](gallery.md#world) · [@xiasan532](https://x.com/xiasan532/status/2131642218419253263) · [▶ 作品](https://motionvideo.xyz/videos/xiasan532-15ef14) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/xiasan532-15ef14.md)

**社区收录**

```text
一辆F1赛车从蓝图设计 → 精密打磨 → 整车组装 → 赛道疾驰，具备工业美学、机械质感。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131612210279453164"></a>

## 用SVG画深圳夜景天际线

[← 画廊](gallery.md#world) · [@PokeBenchTV](https://x.com/PokeBenchTV/status/2131612210279453164) · [▶ 作品](https://motionvideo.xyz/videos/pokebenchtv-0459cd) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/pokebenchtv-0459cd.md)

**社区收录**

```text
Build Shenzhen skyline at night in SVG only.
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131718395095916613"></a>

## 海上浮城的电影开场

[← 画廊](gallery.md#world) · [@mottyan005](https://x.com/mottyan005/status/2131718395095916613) · [▶ 作品](https://motionvideo.xyz/videos/mottyan005-f0dfc5) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/mottyan005-f0dfc5.md)

**社区收录**

```text
海に浮かぶお城を、映画のオープニングみたいに見せたい
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131726333952815340"></a>

## 重庆城市形象广告

[← 画廊](gallery.md#world) · [@lb1800](https://x.com/lb1800/status/2131726333952815340) · [▶ 作品](https://motionvideo.xyz/videos/lb1800-c79e16) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/lb1800-c79e16.md)

**社区收录**

```text
给我做一部重庆城市宣传片，风格是高级广告感。
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131596984545083723"></a>

## 金属腕表自动组装

[← 画廊](gallery.md#world) · [@mikyyz1](https://x.com/mikyyz1/status/2131596984545083723) · [▶ 16 秒](https://motionvideo.xyz/videos/mikyyz1-31714c) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/mikyyz1-31714c.md)

**社区收录**

```text
机械腕表自动组装，精密机械、金属质感
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131889032464671024"></a>

## 用 Blender 拍近未来赛车漂移

[← 画廊](gallery.md#world) · [@kodama_aiojisan](https://x.com/kodama_aiojisan/status/2131889032464671024) · [▶ 作品](https://motionvideo.xyz/videos/kodama_aiojisan-aa6ec2) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/kodama_aiojisan-aa6ec2.md)

**社区收录**　Blender

```text
Blenderつかって近未来ドリフト作って
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131883952625664228"></a>

## 战斗机在太空展开空战

[← 画廊](gallery.md#world) · [@penginzmfe](https://x.com/penginzmfe/status/2131883952625664228) · [▶ 作品](https://motionvideo.xyz/videos/penginzmfe-999c51) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/penginzmfe-999c51.md)

**社区收录**

```text
宇宙で戦闘機が戦うシーン良い感じに作って〜
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131705534848082161"></a>

## 用 C++ 绘出林间溪流

[← 画廊](gallery.md#world) · [@wdko](https://x.com/wdko/status/2131705534848082161) · [▶ 作品](https://motionvideo.xyz/videos/wdko-9a9f64) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/wdko-9a9f64.md)

**社区收录**

```text
森の中の小川のシーンをC++で書いて
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131992212636643460"></a>

## 星舰发射全过程

[← 画廊](gallery.md#world) · [@C19851104rh](https://x.com/C19851104rh/status/2131992212636643460) · [▶ 作品](https://motionvideo.xyz/videos/c19851104rh-039f92) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/c19851104rh-039f92.md)

**社区收录**

```text
给我生成星舰发射全过程视频
```

[↑ 返回三维世界](gallery.md#world)

---

<a id="p-2131791325892907512"></a>

## 用一条短片介绍惠州

[← 画廊](gallery.md#world) · [@0xtutututu](https://x.com/0xtutututu/status/2131791325892907512) · [▶ 作品](https://motionvideo.xyz/videos/0xtutututu-3bef11) · [整理页](https://github.com/motionvideohq/awesome-gpt-6-3-astra-motion-design/blob/main/prompts/0xtutututu-3bef11.md)

**社区收录**

```text
做一条介绍惠州的视频
```

[↑ 返回三维世界](gallery.md#world)

---

[回到画廊](gallery.md)
