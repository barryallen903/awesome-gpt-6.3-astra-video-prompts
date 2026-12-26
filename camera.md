# GPT-6.3 Astra · 镜头与场景

[全部画面](README.md) · [署名与来源](sources.md)

<a id="p-2131526622432096632"></a>

## 法拉利 458 环车镜头

[← 画廊](collection.md#picks) · [@GuntherWrite](https://x.com/GuntherWrite/status/2131526622432096632) · [▶ 作品](https://x.com/GuntherWrite/status/2131526622432096632)

**提示词原文**　本地 Blender

```text
Show me what your new video generation capabilities can do. Create a video of a modern car driving down a highway with the camera orbiting around it. Make it as realistic as possible
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131690517624971515"></a>

## 浓缩咖啡 · Astra 与 Gemini 4 Neon

[← 画廊](collection.md#picks) · [@manxlab](https://x.com/manxlab/status/2131690517624971515) · [▶ 33 秒](https://x.com/manxlab/status/2131690517624971515) · [原词出处](https://x.com/manxlab/status/2131903157236089145)

**提示词原文**

```text
# Object study: an espresso pour

Build a photorealistic three.js film of a single moment: a double shot of espresso pouring from a bottomless portafilter into a small white porcelain cup, in a dark café before opening. It should be impossible to tell from footage taken with a real camera and macro lens. This is a test of liquid, foam, steam and light passing through things, so every surface has to hold up close.

The scene:
- The underside of an espresso machine's group head: polished stainless steel, with a brushed steel drip tray below it whose grate has a few dried coffee spots. The machine is an original design: no real brand names or logos.
- A bottomless portafilter locked into the group head: a polished steel ring and basket with fine holes across its underside, and a turned walnut handle with visible grain, reaching out towards the camera at an angle.
- On the drip tray, a thick-walled white porcelain espresso cup (about 80 ml) on a matching saucer, with a small steel spoon on the saucer. The glaze is glossy, and the rim is thin enough that light glows through it.
- Behind, out of focus: the dark café, with a window to the left and a warm lamp further back, both soft blurred shapes.

The pour, in real time, as a real double shot runs:
- At first nothing comes out. Then dark drops bead up across the underside of the basket, grow, merge, and the first drops fall into the cup.
- The drops join into a single stream that narrows to a cone under the basket: thick and dark at first, then a steady thin stream like warm honey, twisting slightly as it falls, with highlights running down it and its thin edges glowing amber where light passes through.
- Where the stream meets the cup, the liquid swirls and folds the foam over, and the level rises steadily.
- The crema builds on top: a thick hazelnut-brown foam of very fine bubbles, mottled with darker tiger stripes, a few larger bubbles at the edge that pop, and a dark spot where the stream lands.
- Towards the end the stream turns paler (blonding), thins, and breaks into drops; the last drops fall into the crema and leave small dimples that close up again.
- Steam rises from the cup the whole time: faint, swirling wisps that are only visible where light catches them, and that fade out within a few centimetres.

The light:
- Cool morning daylight from the window on the left, falling across the cup and drawing a long soft highlight down the group head and the portafilter.
- The warm lamp behind and to the right, backlighting the stream, the steam and the thin rim of the cup, so the coffee glows amber where it is thin.
- A faint fill from the front so the shadow side of the cup is dark but not black.
- Everything else falls into deep, warm shadow.

What gives CG away, so avoid every one of these:
- A stream that looks like a solid glossy tube or a rope: a real stream varies in thickness, twists, beads and catches highlights that move along it, and is translucent amber at its edges and almost black at its core.
- Crema that is a flat brown disc: it needs fine foam texture, tiger stripes, a few larger bubbles, and it must move as the stream folds into it.
- A level that doesn't rise, or a stream that disappears into the surface with no swirl or disturbance where it lands.
- Porcelain that looks like white plastic: real glaze has a sharp clear reflection over a soft white body, and the thin rim glows when it is backlit.
- Steam made of a few opaque white puffs: real steam is faint, thin, constantly curling, and visible only where the light hits it.
- Metal that looks like grey plastic or a single chrome mirror: polished steel next to brushed steel, each reflecting the room, not an outdoor sky.
- The wrong scale. The cup is about 6 cm across, filmed with a macro lens: depth of field is very shallow in the close shots, and there is no atmospheric haze at this scale.
- Anything perfectly clean: a few dried drips on the drip tray, a couple of coffee grounds on the basket rim, faint water marks on the steel.

The film (about 30 seconds, one continuous shot, no cuts):
1. The wait (about 0 to 6 s): a slow push in at cup height towards the portafilter in the dim café, as the first drops bead on the basket and fall.
2. The stream (about 6 to 15 s): the camera eases down and round, close to the falling stream, backlit by the lamp, following it from the basket down into the cup.
3. The crema (about 15 to 23 s): the camera rises to look down into the cup as the crema builds and stripes, then the stream blonds and breaks into drops.
4. The finished cup (about 23 to 30 s): the last drops fall, and the camera eases back to a calm three-quarter view of the cup on its saucer, steam curling up into the backlight, and holds there.

Camera:
- A real macro lens: a focal length between 85 and 100 mm, depth of field from a real aperture, and a slight vignette. Move it smoothly, with eased starts and stops, as on a motion-control rig.
- Keep camera.up at (0, 1, 0) and smooth where the camera looks so it never snaps.

Rules (the same for every contestant, so the results are comparable):
- One self-contained file, index.html, in the current folder. Load three.js and any addons from a CDN with an import map. You may load CC0 textures and HDRIs from stable public sources (for example Poly Haven via its CDN), such as wood, brushed metal and an interior environment for reflections. Do not load ready-made 3D models: build the group head, the portafilter, the cup and saucer, the spoon, the drip tray and the coffee yourself, in code.
- Use a current three.js release (r187 or newer).
- It must start on its own the moment the page loads, with no click or key press, and run full screen, filling the window.
- The film lasts about 30 seconds from load, then holds on the final view or loops smoothly so it can be filmed for up to 35 seconds.
- Animate from elapsed time (a clock), not frame counts, so it plays at the same speed at any frame rate.
- It must look good at any window shape, from tall 9:16 portrait to 16:9 landscape: resize the renderer and camera from the window size, and keep the whole cup in frame at every shape, except in the close shots.
- Use renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)) so it renders crisply.
- No on-screen text or UI.
- Use subagents when useful.

When done, reply with one line describing the scene.
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131630724000399759"></a>

## 一镜到底的自我介绍

[← 画廊](collection.md#picks) · [@swhan0329](https://x.com/swhan0329/status/2131630724000399759) · [▶ 作品](https://x.com/swhan0329/status/2131630724000399759)

**提示词原文**

```text
- Introduce yourself like a movie
- One continuous shot, zero cuts
- No text anywhere, except your name at the very end
- The rest is completely up to your imagination
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131500967778553909"></a>

## 软糖熊 · Astra 与 Fable 5.2

[← 画廊](collection.md#picks) · [@0xRhinoX](https://x.com/0xRhinoX/status/2131500967778553909) · [▶ 21 秒](https://x.com/0xRhinoX/status/2131500967778553909)

**提示词原文**

```text
melt 200 gummy bears into one giant bear and bring it to life
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131537806073684464"></a>

## 沿日落林道驾驶

[← 画廊](collection.md#picks) · [@dkundel](https://x.com/dkundel/status/2131537806073684464) · [▶ 40 秒](https://x.com/dkundel/status/2131537806073684464) · [同词作品 @VORTEX_Promos](https://x.com/VORTEX_Promos/status/2131755623943377378)

**提示词原文**

```text
Can you render a 40 second clip of driving through a sparse forest it was shot from the inside of a car from the POV of the driver. The sun is low at sunset from the left side. The scene should be photorealistic and cinematic with proper reflects and light artifacts created by the anamorphic lens. Make the scenery as awe inspiring as possible. Create your own custom renderer in C++ or Rust to render on GPUs. Work on this for 6h to get the best possible result you can achieve.
```

> 原文涉及耗时或预算，运行前请按自己的额度设限。

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131588853458755916"></a>
<a id="p-2131511504440619425"></a>

## 多张参考图变成无人机航拍

[← 画廊](collection.md#picks) · [@JustinGorya](https://x.com/JustinGorya/status/2131511504440619425) · [▶ 30 秒](https://x.com/JustinGorya/status/2131511504440619425) · [作者回复](https://x.com/JustinGorya/status/2131514043106288083)

**提示词原文**　多张参考图和无界面模式的 Blender

```text
view the reference images. Study it and create a  3D drone FOV flight edit use them as reference. For 3d use blender headless make stunning graphics and aprox 30 seconds long video.
```

> [中文转述](https://x.com/cfenghub/status/2131588853458755916)引用了同一条视频。这里按原作者的回答保留英文和拼写。

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131724048728236310"></a>

## 城市推广片 · 深圳

[← 画廊](collection.md#picks) · [@AIPracticalNote](https://x.com/AIPracticalNote/status/2131724048728236310) · [▶ 作品](https://x.com/AIPracticalNote/status/2131724048728236310)

**提示词原文**

```text
Create a premium, visually stunning promotional video for Shenzhen.
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131636809595850906"></a>

## 城市推广片 · 杭州

[← 画廊](collection.md#picks) · [@leonyann777](https://x.com/leonyann777/status/2131636809595850906) · [▶ 作品](https://x.com/leonyann777/status/2131636809595850906)

**提示词原文**

```text
做一支高级感强且唯美的杭州市宣传片视频
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131618129122136156"></a>

## 竖屏陨石特效

[← 画廊](collection.md#picks) · [@agi_aibusi](https://x.com/agi_aibusi/status/2131618129122136156) · [▶ 15 秒](https://x.com/agi_aibusi/status/2131618129122136156) · [原词出处](https://x.com/agi_aibusi/status/2131618131265376660)

**提示词原文**　C++、CUDA

```text
C++ × CUDAで、映画級のスーパーヒーロー映像を制作して。

・15秒、縦9:16、1080×1920、30fps、音楽・効果音付き
・宇宙から巨大隕石が地球に落下
・隕石が空中にある状態で衝撃波が広がり、高層ビルの窓ガラスが一斉に砕ける
・一人の戦士が飛翔し、拳で隕石を粉砕する

レイトレーシング、立体的な炎と煙、破壊物理、モーションブラー、ダイナミックなカメラワークを駆使して、
Blenderや動画生成AIは使わず、コードのみで描画し、完成したMP4まで出力して。
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131605814012154240"></a>

## 用房间照片和户型图拍竖屏看房片

[← 画廊](collection.md#picks) · [@venturetwins](https://x.com/venturetwins/status/2131605814012154240) · [▶ 80 秒](https://x.com/venturetwins/status/2131605814012154240) · [原词出处](https://x.com/venturetwins/status/2131638049901822442)

**3 轮原文**　房间照片与平面图

**1 / 3**

```text
use this Zillow listing - including the photos and the floor plan to make a photorealistic 3D walkthrough of this house.
```

**2 / 3**

```text
this still looks too fake and 3D render, try again on all the textures and stuff
```

**3 / 3**

```text
okay better, but can you film it as a 9:16 video and do a voiceover from the perspective of a realtor showing the house?
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131618478054662339"></a>

## 雨夜开合桥 · 上 6.2 下 6.3

[← 画廊](collection.md#picks) · [@teddyaisi](https://x.com/teddyaisi/status/2131618478054662339) · [▶ 作品](https://x.com/teddyaisi/status/2131618478054662339)

**对照测试**

```text
Build a procedural Three.js WebGPU drawbridge in the rain at dusk, with exposed gears and a counterweight lifting the steel span as a steam tugboat passes underneath.
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131642574918328474"></a>

## 15 秒动态设计 · 三款模型对照

[← 画廊](collection.md#picks) · [@Zh_Crypto517](https://x.com/Zh_Crypto517/status/2131642574918328474) · [▶ 作品](https://x.com/Zh_Crypto517/status/2131642574918328474)

**对照测试**

```text
制作一段动感十足的 15 秒动态图形（Motion Graphics）视频，展示你作为一名动态设计师有多么出色，就像它是你简历里的作品集样片一样
```

[↑ 返回先看这组](collection.md#picks)

---

<a id="p-2131670599596650608"></a>

## 跑车 V8 建模

[← 画廊](collection.md#cars) · [@Melothemyth777](https://x.com/Melothemyth777/status/2131670599596650608) · [▶ 90 秒](https://x.com/Melothemyth777/status/2131670599596650608)

**起始句**

```text
Ferrari 458 Italia’nın V8 motorunu inşa ederek başla.
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2131567462026183012"></a>

## 海面上的金色机械环

[← 画廊](collection.md#cars) · [@themianoo](https://x.com/themianoo/status/2131567462026183012) · [▶ 16 秒](https://media.skillry.dev/gpt-astra-6-3/themianoo-183012/video.3dd7229d841f.mp4)

**提示词原文**

```text
用 3D 和动画震撼我，不用图像生成功能
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2134635931940401166"></a>

## 湾区飞行模拟器

[← 画廊](collection.md#cars) · [@diegocabezas01](https://x.com/diegocabezas01/status/2134635931940401166) · [▶ 90 秒](https://x.com/diegocabezas01/status/2134635931940401166) · [原词出处](https://x.com/diegocabezas01/status/2134635935568429338)

**提示词原文**　公开项目

```text
Build THE LAST FLIGHT, the most photorealistic, cinematic, interactive 3D flight experience you can get running in a browser.

I want to see how far GPT-6.3 Astra can push real-time graphics, physics, environmental simulation, sound design and interactive storytelling.

You have complete creative and technical freedom over the implementation. Make ambitious engineering decisions, experiment with different approaches and solve difficult rendering problems from first principles when necessary.

THE EXPERIENCE

Imagine you're sitting in a window seat on a commercial airliner approaching San Francisco International Airport during golden hour.

You're looking out over the wing. The sun is low on the horizon. Light scatters through layers of clouds. The aluminum surface of the wing catches the sunlight. You can see individual rivets, maintenance markings, subtle scratches and imperfections in the window.

Far below, sunlight reflects off San Francisco Bay. Boats leave wakes behind them. Cars move along highways. Clouds cast enormous soft shadows over the landscape.

The engine hums. The wing flexes gently with turbulence. You hear a passenger turn the page of a book behind you.

Everything feels peaceful.

The user thinks they're exploring an extraordinarily realistic airplane simulation.

Then, exactly 18 seconds later...

BOOM.

The engine outside the window suffers a catastrophic mechanical failure.

And suddenly, you're responsible for landing the airplane.

That contrast between extraordinary tranquility and absolute chaos is the creative foundation of this entire experience. Protect it throughout development.

ART DIRECTION AND VISUAL REFERENCES

Before implementing the detailed environments, research real photographic and video references.

Study commercial aircraft interiors, passenger window views, aircraft engines, cockpit instruments, emergency landings, atmospheric scattering, clouds, aerial photography and the geography surrounding SFO.

Use Google Maps, satellite imagery and real airport layouts to understand the approach.

Use image generation to establish ambitious cinematic visual targets for these five moments:

1. The peaceful passenger window view.
2. Looking back into the occupied passenger cabin.
3. The moment of engine failure.
4. The cockpit overlooking the approach.
5. The exterior touchdown at sunset.

Save these references and use them throughout development to evaluate the actual rendered game. Begin implementation without waiting for my approval.

The final experience must consist of genuine, interactive 3D environments and simulations.

Study the references for composition, scale, lighting, materials and believable physical detail. Avoid using flat generated images as substitutes for explorable geometry or physically animated objects.

THE FIRST 18 SECONDS

This is the most important visual part of the entire experience. Make it spectacular enough to go viral independently of the game.

Let me drag the mouse to look around freely in 360 degrees and scroll to zoom.

I want to be able to inspect the engine, look down through the window, turn toward the aisle, examine neighboring passengers and look behind me.

Every direction should be as convincing as the opening composition.

Build a detailed, occupied airplane cabin. Passengers should breathe, blink, move naturally, adjust their posture, use their phones and interact with their surroundings.

Think about the small imperfections that communicate reality.

The fabric weave of the seats. Scratches on plastic surfaces. Fingerprints catching sunlight on the window. Reflections of the cabin on the glass. A drink responding to turbulence. The changing shadow of a passenger's head.

The aircraft must genuinely be traveling through a three-dimensional world.

Make the experience feel like footage recorded from a real passenger's perspective, with subtle natural head movement and believable camera exposure.

No menus, start screens, instructions, background music or gameplay indicators.

Only a small, understated 18-second countdown in the top-right corner.

The countdown begins once the scene is fully loaded and visible. Disable flight controls during this period.

THE INCIDENT

At exactly 18 seconds, trigger a sudden, convincing engine failure.

Research the physical behavior of a commercial turbofan failure and use that understanding to design the sequence.

I want to experience the initial mechanical impact, a violent compressor surge, a brief burst of flame, fragments separating from the engine housing, smoke being carried backward by the airflow and the aircraft reacting to asymmetric thrust.

The illumination from the fire should affect the wing, window and surrounding cabin.

Debris should have mass, momentum, angular velocity and aerodynamic drag.

Passengers should react individually, with different reaction times. Some freeze, others scream, others grab their seats or turn toward the window. Loose objects respond to the aircraft's acceleration.

Make the event understandable even if the user happens to be looking away from the engine when it occurs.

Design the sound and camera movement carefully. I want the user to feel the sudden change in the aircraft's physical state.

Avoid exaggerated Hollywood behavior that would make the aircraft impossible to land.

THE REVEAL

Create a seamless cinematic transition from the passenger's perspective into the cockpit.

Maintain the aircraft's position, orientation, velocity, damage, weather and lighting throughout the transition.

The cockpit comes alive with warning sounds, functioning instruments and the runway somewhere in the distance.

A minimal message appears:

YOU HAVE CONTROL.

The user realizes this is a game.

THE GAME

The objective is to perform an emergency landing at San Francisco International Airport with one engine disabled.

Design a challenging but accessible 90–150 second emergency approach.

Build a believable flight simulation accounting for lift, drag, gravity, momentum, engine thrust, asymmetric forces, atmospheric conditions, turbulence, stall behavior, control surfaces, ground effect, landing gear suspension, braking and runway friction.

The aircraft should feel enormous, heavy and responsive according to its physical characteristics.

Use flight assistance and forgiving controls so someone who has never played a flight simulator can succeed after a few attempts.

The player must still genuinely control the aircraft and determine the outcome.

Controls:

- Up and Down — Pitch
- Left and Right — Bank
- W and S — Thrust
- G — Landing gear
- F — Flaps
- Space — Brakes
- C — Cockpit and exterior chase camera
- Mouse drag — Look around
- Scroll — Zoom
- R — Retry the landing
- P — Pause
- H — Hide interface
- M — Mute

Include intuitive touch controls.

Introduce the controls naturally after the emergency begins. Keep the interface elegant, restrained and easy to understand.

THE COCKPIT

Create an exceptionally detailed modern commercial airliner cockpit.

The instruments, warning indicators, control columns, throttle levers and flight displays should be connected to the actual simulation.

I want to see the artificial horizon respond to banking, the altimeter respond to descent and the engine instruments reflect the damaged engine.

Every important visual system should agree with the underlying physics.

THE WORLD

Recreate the San Francisco Bay approach as accurately as practical.

Study real terrain elevations, shorelines, runway orientation, airport buildings and surrounding infrastructure.

Build a world that remains convincing from thousands of feet above the ground all the way down to individual runway markings.

Include moving highway traffic, ships, realistic water, airport terminals, parked aircraft, ground crews, service vehicles, runway lighting, taxiways and detailed surrounding terrain.

Use recognizable landmarks only where geographically appropriate.

Make the descent continuous, with no obvious geometry transitions, disappearing terrain, repetitive textures or abrupt changes in detail.

THE LANDING

This should be the most physically satisfying moment in the game.

Model individual landing gear contact with the actual runway surface.

The tires spin up on contact. Suspension compresses under the weight of the airplane. Tire smoke briefly appears. The aircraft responds to uneven touchdown. Spoilers deploy. Braking transfers weight forward.

A successful landing should depend on genuine physical conditions including descent rate, speed, alignment, bank angle, landing gear state and remaining runway.

Make sure the visible geometry and collision geometry agree.

Test one-wheel touchdowns, slightly off-center landings, bounced landings, hard landings and runway overruns.

Never declare a crash when the aircraft has visibly landed safely.

Upon success, transition into a beautiful cinematic exterior shot of the damaged aircraft stopped on the runway, emergency vehicles approaching and passengers applauding.

Display:

EVERYONE MADE IT.

Show the landing statistics and final score.

For failures, create believable, non-graphic crash sequences and allow immediate retries without repeating the introduction.

RENDERING AND SOUND

Choose the architecture and technologies that best achieve this vision.

Explore advanced real-time rendering, physically based materials, global illumination, HDR, atmospheric scattering, volumetric clouds, realistic reflections, dynamic shadows and cinematic exposure.

Determine which lighting can be calculated ahead of time and which effects must respond dynamically to the aircraft, camera and environment.

I particularly care about how materials respond differently to light.

Sunlight bouncing off the wing should illuminate nearby surfaces. Window reflections should respond to viewing angle. Clouds should have physical depth. Fire should illuminate moving objects. The cockpit should respond naturally to changing exterior brightness.

Use high-quality, appropriately licensed 3D models, textures and sound assets where they improve the result.

Use Blender, image generation, procedural modeling, custom shaders and other available tools as appropriate.

Use ElevenLabs SFX V3 when available for high-quality environmental and emergency sounds.

Design spatial audio that changes with the listener's position, aircraft state, engine condition and camera perspective.

Listen to the resulting audio and refine the mix.

HOW I WANT YOU TO WORK

Use Persistent mode to pursue the complete result.

You are authorized to use subagents. Delegate independent areas of work where doing so improves quality, including aircraft modeling, cabin interiors, terrain, rendering, physics, sound and testing.

Start by getting a playable version running locally and give me the localhost link as early as possible. Continue developing and improving it while I explore.

Build developer tools early that allow you to inspect the simulation and reproduce specific situations.

Create repeatable test scenes for:

- Passenger window view.
- Cabin interior.
- Engine failure.
- Cockpit transition.
- Final approach.
- Touchdown.
- Emergency stop.
- Crash and retry.

Expose useful simulation state, aircraft position, velocities, forces, collision contacts and rendering performance to automated tests.

Use Playwright to inspect the running game in Chrome.

Capture screenshots and video sequences. Examine the actual rendered results from multiple angles, including extreme zoom levels and views behind the camera.

Compare the results against the photographic and generated references.

Inspect motion between frames. Check for sliding objects, unnatural passenger movements, clipping, floating geometry, incorrect shadows, disconnected animations and physically inconsistent interactions.

When something looks wrong, identify its underlying cause, fix it and repeat the same test.

Play complete journeys using actual player controls. Demonstrate that the emergency landing is achievable.

Measure real performance, frame times, loading times and rendering costs. Target smooth 60 FPS on my Apple Silicon Mac while preserving visual quality.

DELIVERABLES

- A complete, fully playable browser game.
- A running local server with a clickable link.
- Organized source code and local assets.
- An offline build if technically practical.
- No ZIP files.
- A cinematic 16:9 thumbnail.
- A gameplay walkthrough under three minutes with synchronized sound.
- A concise summary of verified results and remaining limitations.

Do not stop at a prototype or the first functional implementation.

Use the time available to continue improving the weakest parts of the experience. Make independent creative and engineering decisions. Challenge your own assumptions and change your approach when the results demand it.

The standard is simple.

I want someone watching the first 18 seconds to wonder whether they're looking at real footage from an airplane window.

Then I want them to experience the sudden realization that the fate of everyone on board is in their hands.

Make every decision serve that moment.
```

> 原文涉及耗时或预算，运行前请按自己的额度设限。

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2134801075806830611"></a>

## 列车车厢的灯光和质感

[← 画廊](collection.md#cars) · [@semichenkko](https://x.com/semichenkko/status/2134801075806830611) · [▶ 18 秒](https://x.com/semichenkko/status/2134801075806830611) · [原词出处](https://x.com/semichenkko/status/2134801503160345040)

**提示词原文**

```text
Act as a senior environment artist, cinematographer and Blender technical director specializing in photorealistic real-time environments.

Build a fully 3D, physically believable cinematic first-person experience inside a moving late-1980s underground metro carriage.

Use Blender Python (bpy) to construct the environment, materials, lighting and camera animation.

The goal is to make the viewer question whether this was filmed in real life.

01. ENVIRONMENT

Create an authentic aging underground train carriage.

• Approximately 19 meters long and 2.7 meters wide.
• Warm ivory enamel wall panels.
• Dark brown upholstered vinyl seats.
• Polished stainless steel handrails.
• Rounded rectangular windows with thick rubber seals.
• Sliding mechanical doors.
• Aged fluorescent ceiling fixtures.
• Subtle English advertisements and safety instructions.
• Ventilation grilles, screws, hinges and electrical panels.

Every object must have realistic dimensions, thickness and construction.

Avoid perfectly repeated assets.

02. MATERIALS

Use physically based materials with 4K scanned textures wherever available.

Build materials using Principled BSDF with appropriate roughness, normal, displacement and metallic maps.

Suggested starting values:

• Chrome — metallic 1.0, roughness 0.14–0.26.
• Vinyl — roughness 0.38–0.55.
• Painted enamel — roughness 0.28–0.42.
• Linoleum — roughness 0.35–0.58.
• Glass — IOR 1.52, roughness 0.02–0.06.

Add imperfections at three different scales:

Macro: subtle deformation and uneven surfaces.
Medium: localized wear, discoloration and contact marks.
Micro: fingerprints, fine scratches and material grain.

Keep imperfections physically motivated and restrained.

03. SEAT GEOMETRY

Model each seat individually.

Use subdivision surfaces, rounded edges, subtle cushion compression, raised seams and realistic stitching.

Introduce small differences in cushion shape, roughness and color.

Simulate years of ordinary passenger use.

Avoid excessive damage, exaggerated wrinkles and uniform procedural noise.

04. LIGHTING

Use Blender Cycles with physically based global illumination and multiple light bounces.

Recreate late-night fluorescent lighting.

• Warm yellow-green interior lighting.
• Slightly inconsistent fixture temperatures.
• Soft indirect illumination.
• Deep contact shadows.
• Realistic light falloff.
• Occasional subtle fluorescent instability.

Use large area lights aligned with the actual ceiling fixtures.

Allow light to naturally bounce between the floor, walls and seats.

Preserve detail in both shadows and highlights.

05. EXTERIOR

Build a real three-dimensional underground tunnel outside the carriage.

Include concrete walls, cables, maintenance lights, pipes and structural supports.

Create a complete underground station with tiled walls, columns, benches, staircases and illuminated signage.

Animate the exterior moving past the train at approximately 45–60 km/h.

Maintain accurate parallax between nearby tunnel structures and distant station architecture.

As the train passes through the station, moving light should travel sequentially across the carriage interior.

06. GLASS AND REFLECTIONS

Create physically accurate window glass with real thickness.

Include:

• Fresnel reflections.
• Subtle secondary reflections.
• Fingerprints visible at grazing angles.
• Fine surface scratches.
• Reflections of seats and ceiling lights.

Inside the dark tunnel, the windows should behave almost like mirrors.

When passing a bright station, the exterior should become more visible.

07. CAMERA PHYSICS

Create a continuous 18-second first-person walking sequence.

Camera height: 1.65 meters.
Lens: 24–28mm full-frame equivalent.
Walking speed: approximately 0.75 m/s.

Simulate natural handheld smartphone footage.

Combine several independent motion layers:

• Vertical walking displacement.
• Subtle lateral body sway.
• Delayed head rotation.
• Low-amplitude rail vibrations.
• Occasional mechanical jolts.
• Natural acceleration and deceleration.

Use smooth continuous motion curves.

Avoid floating camera movement, excessive head bobbing and random frame-by-frame jitter.

08. CINEMATIC SEQUENCE

0–4 seconds:
Walk slowly through the empty carriage while the train moves through a dark tunnel.

4–8 seconds:
Gradually turn toward the windows and seats as a brightly illuminated station approaches.

8–13 seconds:
Pass through the station. Columns, lights and architectural details rapidly move outside.

13–18 seconds:
Return to darkness. Interior reflections become stronger as the camera slowly turns back toward the aisle.

No cuts. No transitions. One uninterrupted take.

09. RENDERING

• Cycles path tracing.
• Adaptive sampling.
• 128–512 samples depending on noise.
• OpenImageDenoise.
• 8–12 total light bounces.
• Physically accurate motion blur.
• 180-degree shutter angle.
• AgX color management.
• Subtle highlight bloom.
• Restrained film grain.
• Smooth exposure adaptation.
• 60 FPS.

Render at a higher resolution and downsample for improved anti-aliasing.

Avoid excessive sharpening, artificial bloom, crushed blacks and oversaturated colors.

10. ITERATIVE QUALITY CONTROL

Do not attempt to finish everything in a single generation.

Build the scene in stages:

1. Architecture and accurate proportions.
2. Detailed geometry.
3. Materials and surface imperfections.
4. Physical lighting.
5. Exterior environment.
6. Camera animation.
7. Reflections and atmosphere.
8. Final rendering.

After each stage, render preview frames from multiple camera positions.

Inspect them for clipping, floating geometry, incorrect scale, repeated textures, lighting inconsistencies and unrealistic reflections.

Identify the five biggest remaining sources of artificial-looking imagery and improve them before proceeding.

Never replace detailed geometry with flat images when the camera can observe its depth.

The final result should feel like an ordinary person recording an empty underground train late at night.

Quiet. Nostalgic. Slightly unsettling. Photographically believable.
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2132678193048154287"></a>

## 赛车外观与引擎

[← 画廊](collection.md#cars) · [@rednaxelafx_alt](https://x.com/rednaxelafx_alt/status/2132678193048154287) · [▶ 30 秒](https://x.com/rednaxelafx_alt/status/2132678193048154287) · [原词出处](https://x.com/rednaxelafx_alt/status/2132861905220047163)

**节选**

```text
Take exterior design inspirations from the Audi R18 LMP1 cars that competed in WEC from 2013 to 2016, and the unraced 2017 version of the Audi LMP1, and the concept drawings of the Audi LMDh car, and the 2026 Audi F1 car. Make sure the design still conforms to the LMDh technical regulations. Come up with a few design directions and concrete designs and pick your favorite to do the model.
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2132379695299571739"></a>

## 电脑机箱内部交互导览

[← 画廊](collection.md#cars) · [@Mmdrezafl](https://x.com/Mmdrezafl/status/2132379695299571739) · [▶ 30 秒](https://x.com/Mmdrezafl/status/2132379695299571739) · [原词出处](https://x.com/Mmdrezafl/status/2132844777443926229)

**提示词原文**

```text
Create a realistic, interactive 3D HTML simulation showing how a desktop computer works. Let me open the case, rotate, zoom, remove components, explore their internal structures, and visualize power, data and cooling flows. Make it visually stunning and educational.
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2135755252200825019"></a>

## 雪景蒸汽机车

[← 画廊](collection.md#cars) · [@charliejhills](https://x.com/charliejhills/status/2135755252200825019) · [▶ 12 秒](https://x.com/charliejhills/status/2135755252200825019)

**对照测试**　Blender

```text
Use Blender to make a 12 second film of a steam train crossing the Glenfinnan Viaduct in the snow. Take it as far as it can possibly go.
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2134325367271829713"></a>

## 陀飞轮机械

[← 画廊](collection.md#cars) · [@athensxbt](https://x.com/athensxbt/status/2134325367271829713) · [▶ 21 秒](https://x.com/athensxbt/status/2134325367271829713)

**公开短句**　Three.js

```text
build a richard mille tourbillon in three.js. every gear, every screw
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2131729096291889653"></a>

## 冰路夜间拉力

[← 画廊](collection.md#cars) · [@0chob](https://x.com/0chob/status/2131729096291889653) · [▶ 16 秒](https://x.com/0chob/status/2131729096291889653)

**对照测试**　Three.js

```text
night rally on a frozen mountain road, roof lights on, then out onto a frozen lake. three.js. 16 seconds
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2131707615122169903"></a>

## 宝马 M4 建模和棚拍广告

[← 画廊](collection.md#cars) · [@xueyu1125](https://x.com/xueyu1125/status/2131707615122169903) · [▶ 作品](https://x.com/xueyu1125/status/2131707615122169903)

**提示词原文**　GLB、Three.js

```text
制作一辆逼真的3D宝马M4级轿跑车模型，包括外观和内饰，并以一个独立的three.js HTML文件的形式呈现，同时还要制作一段宣传片。模型必须看起来像是在摄影棚里拍摄的真车，而不是用纸盒搭建的玩具
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2131474505310577138"></a>

## 雪中高架列车

[← 画廊](collection.md#cars) · [@athensxbt](https://x.com/athensxbt/status/2131474505310577138) · [▶ 20 秒](https://x.com/athensxbt/status/2131474505310577138)

**公开短句**　Three.js

```text
a christmas train at night. over the viaduct, through the snow, into the village. three.js, 20 seconds
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2135465712537997500"></a>

## 软糖汽车碰撞

[← 画廊](collection.md#cars) · [@0xRhinoX](https://x.com/0xRhinoX/status/2135465712537997500) · [▶ 21 秒](https://x.com/0xRhinoX/status/2135465712537997500)

**对照测试**

```text
crash a jelly supercar into a concrete wall with a gummy bear inside
```

[↑ 返回机械交通](collection.md#cars)

---

<a id="p-2132235484935954437"></a>

## 日式古寺 · 两版同参照

[← 画廊](collection.md#cities) · [@0xCodder](https://x.com/0xCodder/status/2132235484935954437) · [▶ 17 秒](https://x.com/0xCodder/status/2132235484935954437) · [原词出处](https://x.com/0xCodder/status/2132235574736048236)

**作者回复 · 输入存疑**　已有三维模型与 Blender MCP

> 原帖上方是最终版，下方是首版。回复要求导入现有模型、检查网格和绑定。没有核到作者使用的原始资产。

```text
Use Blender MCP to recreate the 3D model I provide. Import it into Blender as a reference and build an editable reconstruction in a separate collection. Inspect the reference through MCP to identify its proportions, silhouette, mesh parts, materials, and rig. Use the actual model as the source of truth, including details that are only visible from the side or back.

Create new geometry for the reconstruction. Use the reference mesh to measure proportions and check the shape from matching front, side, and three-quarter views. Compare viewport captures as you work and correct visible differences in the silhouette, facial features, and surface details. Match the material assignments, colors, and texture placement. If the source is animated, bind the reconstruction to the same rig, transfer and refine the skin weights, and check both models at the same frames to verify that their poses match.

Show the reference on the left and the reconstruction on the right. Make the sculpting visible through continuous mesh deformation, with synchronized close-ups of whichever feature is being shaped. Apply color locally once the gray sculpt is complete. Use MCP to perform the work in Blender and save the editable .blend project
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2132084621676630219"></a>

## 苏州地标航拍

[← 画廊](collection.md#cities) · [@Mulight](https://x.com/Mulight/status/2132084621676630219) · [▶ 91 秒](https://x.com/Mulight/status/2132084621676630219) · [原词出处](https://x.com/Mulight/status/2132084625812095359)

**提示词原文**　航拍视频

```text
请拆解我给你的实拍穿越机视频，严禁套用视频生成模型或二维滤镜糊弄，全部在本地Blender里做真三维还原。先识别镜头切点并逐帧追踪角点，解算出全片每一帧的三维相机位置、焦距与翻滚俯仰角度，保证轨迹平滑对齐原片。再按真实比例构建地标主体、幕墙灯光、周边楼群与环境水面，把完整相机关键帧和打包贴图保存成可直接打开修改的.blend工程文件。最后自动合成环境配乐，导出高清成片、原片与重制上下对比视频，以及白模线框扫光过渡到夜景成片的分层验证视频。每轮渲染自己抽帧对比原片校对，机位或比例对不上就自动改脚本返工。
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131968506891505923"></a>

## 城堡动画的参考图

[← 画廊](collection.md#cities) · [@HaileyAILabs](https://x.com/HaileyAILabs/status/2131968506891505923) · [▶ 32 秒](https://x.com/HaileyAILabs/status/2131968506891505923) · [原词出处](https://x.com/HaileyAILabs/status/2132063083959042348)

**提示词原文**　场景参考图

```text
HOWL'S MOVING CASTLE — ABOVE THE CLOUDS

《哈尔的移动城堡：穿越云海》

01｜项目使命

从零开始，独立创作一部具有顶级手绘动画电影美术品质的实时3D艺术短片。

以《哈尔的移动城堡》为核心艺术参考，以附件图片作为建筑造型、色彩、环境和构图的视觉基准。

全片约30秒，横屏16:9。

本项目只专注一个视觉主体、一个连续场景、一个电影级名场面。

让一座充满浪漫幻想与生活气息的巨大城堡，在高山花海之间缓缓行走，最终越过山脊，完整呈现在辽阔云海与蓝天之下。

不要将项目做成普通的3D游戏场景、蒸汽朋克机械展示或程序化技术Demo。

我要看到的是一个真正拥有动画电影审美的幻想世界。

02｜最高美术原则

整体采用宫崎骏动画电影的浪漫幻想美学，结合精致的三维建模与二维手绘动画表现。

核心视觉关键词：

浪漫、奇幻、自由、温暖、诗意。
明亮通透的自然光。
富有手工绘画感的色彩与材质。
夸张但协调的幻想建筑轮廓。
充满生命力的自然生态。
宏大的空间尺度与克制的电影构图。

视觉冲击力必须来自建筑设计、色彩关系、空间层次和巨物尺度，而非爆炸、雷电、火焰或复杂粒子特效。

优先采用清透的午后自然光，而非过度饱和的金色夕阳。

主色调为晴空蓝、奶油白、翠草绿、山林青、砖瓦红与柔和暖黄色。

03｜核心资产：一座活着的城堡

城堡是全片唯一的绝对主角，投入至少一半的开发精力进行设计与打磨。

整体造型

保留《哈尔的移动城堡》最具辨识度的幻想生物特征：

庞大、不规则、富有有机形态的主体身躯。
略带笨拙感却极具魅力的拟生轮廓。
错落生长的房屋、塔楼与烟囱。
具有鲜明个性的圆形观景窗和拟生面部结构。
巨大身躯与相对纤细的四条关节式支撑腿。

不能将其简化为普通欧洲小镇加四条腿，也不能设计成重型工业机器人。

它应该像一只温柔、古老、背负着整座家园的幻想生物。

建筑细节

在保留整体辨识度的基础上，大幅强化童话建筑与生活美学：

不规则的红瓦屋顶与青绿色圆顶。
米白色手绘墙面、复古木梁、局部石砌建筑。
精致的弧形窗户、彩色玻璃与温暖室内灯光。
错落的木质阳台、悬空楼梯与花园露台。
自然垂落的藤蔓、花盆与盛开的鲜花。
小型风车、布艺遮阳棚、飘动的彩旗与衣物。
富有手工质感的烟囱、少量管道与古旧金属外壳。

减少裸露齿轮、液压杆、工业管道、密集铆钉与武器式机械构件。

机械结构必须自然融入建筑，而不是抢占视觉中心。

建模标准

优先使用Blender精细建模、高质量程序化网格或其他适合的三维资产制作方式。

先完成整体剪影、主体比例与建筑布局，再逐层完善中型结构和微观细节。

所有建筑构件必须具有真实空间结构、合理连接关系和自然的不规则变化。

禁止：

简单方块与圆柱随机拼接。
大量重复完全相同的建筑。
粗糙的几何结构与悬空零件。
用纹理贴图掩盖低质量建模。
为了增加复杂度而无意义地堆砌细节。

先确保城堡远看具有极强的辨识度，再确保近看拥有值得欣赏的细节。

04｜手绘动画渲染系统

这是本项目区别于普通实时3D作品的关键。

优先采用NPR非真实感渲染技术，实现具有经典手绘动画质感的三维世界。

具体要求：

使用手绘色块、局部笔触与精致的绘画纹理。
使用柔和的赛璐璐明暗分层，而非生硬的明暗切割。
采用选择性轮廓线，突出重要建筑结构。
降低金属镜面反射和过度真实的物理高光。
建筑阴影具有自然的冷暖色彩变化。
使用具有水粉绘画质感的天空、云层、山体与植被。
通过空气透视建立自然的远近空间层次。
保留三维体积感，但消除普通CG渲染的塑料感。

禁止全局粗黑描边、过度颗粒化、低幼卡通、强烈锐化、廉价PBR材质与过度写实的电影CG效果。

最终画面应当让观众产生一种错觉：

仿佛一部传统手绘动画电影突然拥有了真实的三维空间。

05｜城堡的生命动画

城堡不需要快速奔跑、跳跃或复杂机械变形。

只需完成一种极具生命力、自然且可信的行走动作。

四条腿具有合理的关节结构与交替支撑关系。
通过足部IK或等效技术实现稳定的地形接触。
抬腿、摆动、落地、承重自然衔接。
身体随步伐产生缓慢的重心转移和轻微摇晃。
上层建筑及悬挂物具有细腻的惯性联动。
风车、彩旗、衣物、藤蔓与花朵随风自然运动。
烟囱不时吐出轻盈、柔软的手绘白色蒸汽。

步伐应当沉稳而略带笨拙，既有巨物的重量感，也有幻想生物的可爱与温柔。

禁止滑步、穿模、机械式匀速摆腿、剧烈摇晃及夸张地面震动。

06｜唯一场景：云海之上的高山花原

只制作一个完整的自然环境，不增加其他场景。

采用明确的前景、中景、远景构图体系。

前景：

自然簇生的雏菊、白色野花、少量粉紫色花朵、纤细草叶与不规则岩石。

中景：

连绵起伏的翠绿山坡、穿行其间的移动城堡，以及具有自然高低变化的草地。

远景：

青蓝色群山、层层延伸的山谷、少量雪山、缓慢流动的云海与宏大的手绘积云。

植被应当具有丰富的形态变化、自然的簇生关系和统一的风场响应。

禁止荧光绿色草地、重复排列的花朵、光秃秃的山体和明显程序化地形。

整个世界必须具有清新、自由、辽阔的自然美感，同时确保城堡始终是视觉焦点。

07｜电影长镜头

全片采用一个连续镜头，约30秒。

0–4秒｜惊艳开场

不使用黑屏、字幕或漫长的环境铺垫。

镜头从贴近花海的低机位开始，前景野花随风摆动。

巨大的城堡已经出现在山坡上方，一条腿正在缓缓迈出。

利用近处花草与远处巨型城堡之间的尺度反差，在前三秒建立强烈的视觉吸引力。

4–13秒｜与城堡同行

镜头沿城堡侧前方平稳跟拍，完整展现其不规则身躯、红瓦屋顶、花园露台与行走姿态。

烟囱吐出柔软白烟，风车缓慢转动，窗户透出温暖光线。

通过自然视差与前景掠过，表现真实的三维空间和电影级纵深。

13–23秒｜穿越山脊

城堡缓缓迈上山脊。

镜头与城堡同步升高，原本被山坡遮挡的辽阔云海逐渐显现。

薄雾从城堡身躯下方自然流过，阳光照亮建筑屋顶与墙面。

画面由相对紧凑的主体构图，逐渐展开为宏大的幻想世界。

这是全片唯一的核心视觉高潮。

23–32秒｜动画电影海报

镜头优雅拉远，完整呈现城堡行走于高山花原之上的画面。

前景是随风摇曳的花草，中景是巨大而精致的移动城堡，远景是浩瀚云海、蓝色群山与明亮天空。

保留城堡足够大的画面占比，不要让主体缩成一个小点。

最后形成一幅具有动画电影正式海报品质的构图，自然结束。

08｜音乐与声音

配乐采用原创的浪漫幻想交响风格。

以柔和弦乐、钢琴、长笛、木管与少量手风琴构建轻盈、温暖、富有旅行感的旋律。

开场即建立音乐氛围，随着城堡越过山脊逐渐达到情绪高潮。

加入自然风声、轻微木质结构声、柔和蒸汽声与低沉脚步声。

禁止刺耳机械噪音、廉价MIDI音色、电子蜂鸣与灾难电影式配乐。

音乐与画面共同传递自由、浪漫和对远方的向往。

09｜自主开发与美术验收

必须按照以下顺序开发，不允许一开始就同时堆砌所有功能。

阶段A：城堡核心美术资产

完成城堡整体轮廓、建筑比例、造型设计及主要细节。

输出正面、侧面、背面、四分之三视角的实际渲染图。

检查城堡是否具有独特辨识度，是否存在简单几何体堆砌、机械感过重或建筑比例失衡等问题。

阶段B：动画电影渲染

完成手绘材质、NPR光照、色彩体系与环境美术。

输出实际渲染关键帧，与附件参考图逐项比较。

如果画面仍然像普通3D游戏、写实蒸汽朋克插画或塑料模型，必须优先重制渲染和材质，不得直接进入下一阶段。

阶段C：生命动画

完成城堡行走、重心转移、地形适配与次级动画。

通过实际录屏检查脚底滑动、关节穿模、身体僵硬与运动节奏问题。

阶段D：电影成片

完成长镜头、云海揭示、最终构图与声音设计。

实际运行完整作品，检查关键帧、动画连贯性、画面闪烁、加载问题和渲染性能。

至少执行两轮有针对性的美术与动画迭代。

所有验收必须基于实际运行结果、渲染截图与录屏，不得仅依据代码或功能列表判断品质。

10｜资源优先级

城堡造型与建筑美术：50%
手绘动画材质与渲染：25%
行走及生命动画：15%
自然环境：5%
镜头与声音：5%

若开发资源有限，优先减少非核心环境装饰与次要功能，不允许降低城堡本身的美术品质。

11｜最终交付

仅交付：

可以直接在浏览器运行的完整实时3D HTML作品，包含全部必要资产。
实际渲染导出的1080P或更高分辨率MP4视频，前提是运行环境支持视频导出。

支持自动播放、暂停、重新播放与全屏观看。

不需要人物、复杂剧情、交互玩法、多个场景、技术展示面板或额外说明性字幕。

12｜最终艺术标准

这不是一次机械建模实验，也不是普通的Three.js技术展示。

而是一部只有30秒，却拥有完整动画电影美术语言的数字艺术作品。

静止时，每一帧都应该值得作为壁纸收藏。

运动时，城堡、草原、花朵、白云与风仿佛共同拥有了生命。

让观众第一眼感到惊艳，第二眼开始欣赏细节，最后产生一种想要进入这个世界生活的冲动。
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2135181975854199081"></a>

## 酒店交互式看房

[← 画廊](collection.md#cities) · [@HamidoAI1](https://x.com/HamidoAI1/status/2135181975854199081) · [▶ 39 秒](https://x.com/HamidoAI1/status/2135181975854199081) · [原词出处](https://x.com/HamidoAI1/status/2135182422354362645)

**提示词原文**

```text
BUILD SKIES — INTERACTIVE 3D LUXURY HOTEL WEBSITE

Act as a senior full-stack developer, Three.js engineer, architectural visualization specialist, UI/UX designer, and technical project manager.

Build a complete, production-quality, browser-playable interactive 3D virtual-tour website for an ultra-luxury hotel and restaurant called:

SKIES
CALIFORNIA

IMPORTANT: This is a real website development project, NOT a video-generation task, animation mockup, static landing page, or rendered presentation.

You must build the actual website, implement its functionality, run it in a browser, test it, and continuously improve it.

Project objectives

Create a premium interactive architectural experience inspired by the visual presentation, guided storytelling, camera behavior, and interface of the Lucrezia de’ Medici interactive experience.

The visitor must be able to enter the website and physically explore a virtual luxury hotel.

Technical architecture

Use:

React and TypeScript.
Three.js.
React Three Fiber where appropriate.
Drei for useful 3D helpers.
WebGL rendering with graceful fallback.
CSS or Tailwind for the interface.
A modular component architecture.

Create a clean project structure with separate components for:

3D environments.
Hotel architecture.
Lighting.
Camera controls.
Navigation.
Weather.
Day/night system.
UI.
Interactive objects.
Scene transitions.

Use optimized 3D assets and procedural geometry where appropriate.

Do not rely on a collection of static images to simulate a 3D environment.

Branding

The hotel brand must always be:

SKIES

Location:

CALIFORNIA

Never display Banana Island, Lagos, or previous branding.

Development rules

Inspect the development environment before making changes.
Create one unified project.
Do not create duplicate builds or unnecessary project versions.
Install only the dependencies required.
Build actual functional features, not decorative buttons.
Test every major component.
Keep the website responsive.
Optimize performance for modern desktop and mobile devices.

Initial deliverables

Create:

Complete project foundation.
Working application entry point.
Main 3D canvas.
Initial hotel exterior.
Responsive UI framework.
Scene management system.
Camera and navigation architecture.

Start the development immediately.

Do not stop after explaining what you intend to build. Write the actual code and run the application.

When this phase is complete, inspect the result and proceed to the next development phase in the same project.
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2134374777490141628"></a>

## 会重建自己的机械生物

[← 画廊](collection.md#cities) · [@pradeepXkapoor](https://x.com/pradeepXkapoor/status/2134374777490141628) · [▶ 60 秒](https://x.com/pradeepXkapoor/status/2134374777490141628) · [原词出处](https://x.com/pradeepXkapoor/status/2134374782204547406)

**提示词原文**

```text
MECHANICAL EVOLUTION — THE MACHINE THAT REFUSES TO DIE

Create a 60-second, entirely code-generated cinematic short about a tiny mechanical organism that physically rebuilds itself to survive increasingly hostile environments. Blend wildlife-documentary intimacy with photoreal sci-fi and surreal imagery. Start fragile, curious and adorable; end colossal, majestic and frightening. Show a lifeform redesigning itself in response to what nearly killed it.

No Blender, generative video services or stock footage. Choose the best practical stack for procedural modelling, animation and rendering. You have full creative and technical control. Don’t overengineer; spend effort where it shows on screen.

60-second script

0–8s | Birth: Open in extreme macro. Show the creature’s mechanisms waking as it explores a vast world. Make us care about it before the first threat.
8–18s | First adaptation: Its body can’t handle an obstacle. Show mechanisms reorganising, limbs unfolding and old parts finding new uses. Then show the new anatomy getting it past the obstacle.
18–30s | Evolution: Escalate through distinct terrain and extreme natural phenomena. Change how it moves, senses and protects itself. Each form builds on what the last learned. Keep it fast and surprising.
30–42s | Beyond survival: A threat of unprecedented scale defeats its existing adaptations. Show its biggest reconstruction yet: expanding frames, intricate assemblies and new capabilities. Make the jump in scale from the tiny original felt.
42–54s | Apex: Reveal a huge, elegant form with an unmistakable silhouette. The forces it once struggled against now visibly respond to it. Show its power through action, with iconic low angles, mechanical close-ups and effortless displays of control.
54–60s | Evolution never ends: Reveal a gesture or feature from its original form. A vastly greater challenge appears on the horizon. The creature turns, its mechanisms stir and a new transformation begins. Cut to black.

Transformation and direction

Show the reconstruction, not a morph or a model swap. Parts rotate, unfold, extend, split, reconnect and take on new functions. Show gears meshing, joints rebuilding, armour shifting, actuators extending and movement transferring through assemblies. Each adaptation must solve a visible problem. Keep recognisable structures or behaviours across forms. Vary the rhythm: some changes are fast and forceful, others intricate and hypnotic. Use procedural detail where it reads; don’t simulate every microscopic part.

Give every form original anatomy, expressive movement and a clear silhouette. Even at its most commanding, retain a trace of the vulnerable original. Use photoreal materials, cinematic lighting, rich geometry and fluid, weighty animation. Give each environment its own atmosphere and believable interactions with terrain, water, wind, debris or vegetation. Make it one journey, not a montage of demos.

Use macro shots for mechanics, tracking shots through danger, sweeping wides and precisely timed slow motion. Build aura through posture, scale, lighting and environmental reaction, not bloom or particle spam. Compose several frames that stand alone as sci-fi concept art.

Sound, refinement and delivery

Create an original score that grows from delicate textures to deep rhythms and a powerful apex. Sync detailed mechanical sounds, movement and environmental impacts to the action. Use silence before major reveals.

Watch rendered previews with sound where possible. Flag weaknesses by timestamp and make multiple focused passes on transformation continuity, animation, materials, cinematography, pacing, emotion and reveals. Fix what the audience can see or hear, not invisible infrastructure.

Deliver the 60-second film in native 4K at 60 FPS, with original synchronised audio, complete source code and reproducible rendering instructions.
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2133080447458628048"></a>

## 半山芭历史建筑漫游

[← 画廊](collection.md#cities) · [@bytebot](https://x.com/bytebot/status/2133080447458628048) · [▶ 60 秒](https://x.com/bytebot/status/2133080447458628048) · [原词出处](https://x.com/bytebot/status/2133096290217259217)

**提示词原文**

```text
I want you to create, design, and render Pudu Jail in Kuala Lumpur, before it was demolished as a phororealistic scene in Blender. You should collect as many photos of Pudu Jail as possible before it was demolished.

 Render a 60 second 4k fly through of the scene. Make it look photorealistic. Smartly it should probably also show what Jalan Pudu itself used to look like.

Make the scene incredibly detailed, with people doing things that appear realistic. Success is graded on the realism of the scene, the models and scene itself resembling reality, and also how aesthetically and visually pleasing it is to watch the final scene. Take a big emphasis on getting the models, textures, and lighting to be true to reality
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2132953562137416146"></a>

## 古罗马镜头

[← 画廊](collection.md#cities) · [@ausaf_rashid](https://x.com/ausaf_rashid/status/2132953562137416146) · [▶ 74 秒](https://x.com/ausaf_rashid/status/2132953562137416146) · [原词出处](https://x.com/ausaf_rashid/status/2132953910013050942)

**提示词原文**

```text
Research, build, and render the Roman Forum as it stood around AD 320 as a photorealistic scene in Blender. Collect as many historical plans, scholarly reconstructions, and photos of the surviving ruins as you can first, and use real measured dimensions.

Render a 70 to 100 second 4K fly-through: start high above the Capitoline Hill, descend through the Forum along the Via Sacra, and end on the reveal of the Colosseum.

Make the scene incredibly detailed and lived-in, with people doing things that appear realistic. It must look like real footage, not a render and not a video game. Research what makes CG look fake, then fix it. Use subagents to judge frames as real or fake, and keep going until they say real.

Success is graded on realism, historical accuracy, and how beautiful the final shot is to watch.
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131798038519967754"></a>

## 魔法学院的多镜航拍

[← 画廊](collection.md#cities) · [@haydenbleasel](https://x.com/haydenbleasel/status/2131798038519967754) · [▶ 40 秒](https://x.com/haydenbleasel/status/2131798038519967754) · [原词出处](https://x.com/haydenbleasel/status/2131798147118866682)

**提示词原文**

```text
Can you render a 40-second cinematic sequence consisting of multiple aerial flyover shots of Aretuza, the magical academy on Thanedd Island from The Witcher? The scene should capture the immense scale, beauty, mystery, and ancient grandeur of the academy, perched atop dramatic coastal cliffs overlooking an endless ocean.

The sequence should consist of five distinct, carefully choreographed shots that feel like the opening establishing sequence of a high-budget fantasy film.

0–8s — The Approach. Fly low over the ocean, with realistic rolling waves and sea spray, gradually revealing the towering silhouette of Thanedd Island through the coastal mist.
8–16s — The Ascent. Sweep upward alongside the enormous cliff faces, revealing intricate stone architecture, cascading waterfalls, elevated gardens, and bridges connecting different sections of the academy.
16–24s — The Academy. Glide between the magnificent towers of Aretuza, passing close to ornate Gothic architecture, weathered stone arches, stained-glass windows, and sprawling courtyards.
24–32s — The Summit. Orbit the highest tower of the island, Tor Lara, with the setting sun emerging from behind its silhouette, illuminating the surrounding architecture and ocean below.
32–40s — The Grand Reveal. Slowly pull back into an enormous panoramic aerial shot, revealing the entirety of Thanedd Island, its connection to the mainland, and the distant coastline disappearing into atmospheric haze.

The sun is low on the horizon at golden hour, casting long dramatic shadows and bathing the architecture in warm amber light, contrasting with the deep blue ocean and cool shadows. Include volumetric clouds, drifting coastal fog, god rays, physically accurate water reflections, distant birds, wind-swept vegetation, and subtle traces of ancient magic.

The scene should be exceptionally photorealistic and cinematic, with physically based materials, realistic global illumination, atmospheric scattering, natural motion blur, subtle film grain, and authentic anamorphic lens artifacts, including horizontal lens flares, blooming highlights, and subtle optical imperfections. Render in a 2.39:1 cinematic aspect ratio at 24fps, targeting 4K resolution.

Pay extraordinary attention to architectural detail, environmental storytelling, composition, depth, and scale. Maintain consistent geography, architecture, lighting, and weather across all five shots. Camera movement should feel deliberate, smooth, and majestic, with realistic acceleration and inertia. Every frame should feel worthy of a theatrical fantasy film.

Make the scenery as breathtaking and awe-inspiring as possible. Capture the feeling of discovering one of the most beautiful, powerful, and mysterious places in the world of The Witcher.

Create your own custom GPU-accelerated renderer in C++ or Rust. Develop the procedural geometry, materials, environmental simulations, lighting systems, and camera choreography necessary to achieve this vision. Work on this for 9 hours, continuously rendering previews, critically evaluating the visual results, and iterating on every aspect of the scene to achieve the highest possible quality. Deliver the final edited cinematic sequence as a single video file, alongside the complete renderer source code.
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131624880613577041"></a>

## 清明上河图的城市群像

[← 画廊](collection.md#cities) · [@CuiMao](https://x.com/CuiMao/status/2131624880613577041) · [▶ 120 秒](https://x.com/CuiMao/status/2131624880613577041) · [原词出处](https://x.com/CuiMao/status/2131649324849537478)

**初稿**

```text
使用 Blender Cycles 创作一部两分钟的电影级《清明上河图》动画《汴京春潮》，4K分辨率，24FPS，追求极致照片级真实感。参考张艺谋电影的色彩美学、宏大构图与群像调度，以金色晨光、薄雾和逆光展现北宋汴京的繁华盛世。构建规模宏大的古代都城，万千屋宇、商贾云集、驼队穿过“东角子门”，汴河百舸争流，虹桥人潮涌动。以红衣男孩阿满带着伙伴穿街寻父为故事主线，穿插茶坊、酒楼、集市、码头卸货、漕船落桅过桥等经典场面，最终父子通过三声船帮与两声桥栏的敲击相认。采用高空航拍、低机位跟拍、长镜头、远景与多视角交叉剪辑，兼顾城市的宏伟与人物的细腻情感。加入真实自然的宋代人物群像、生活化中文对白、中英双语字幕、市井环境音及Suno生成的史诗国风交响配乐，打造震撼而富有人间烟火气的历史电影。
```

> 作者说明中途还调整了两次。

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131504954884112869"></a>

## 节日市集漫游

[← 画廊](collection.md#cities) · [@FlorianGallwitz](https://x.com/FlorianGallwitz/status/2131504954884112869) · [▶ 87 秒](https://x.com/FlorianGallwitz/status/2131504954884112869) · [原词出处](https://x.com/FlorianGallwitz/status/2131506759256654309)

**提示词原文**

```text
Erzeuge in three.js eine begehbare 3D-Rekonstruktion des Nürnberger Hauptmarktes zur Christkindlmarkt-Zeit. Das Christkind steht gerade auf dem Balkon der Frauenkirche.
Stelle alle den Platz umgebenden Gebäude möglichst realistisch dar. Gestalte alles geographisch und von den Texturen und Proportionen her so realistisch und detailliert wie möglich. Auch das Innere der Frauenkirche soll so genau wie möglich rekonstruiert sein.
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2135490562535170344"></a>

## 夏日小镇引擎对照

[← 画廊](collection.md#cities) · [@AstroDuckAiEng](https://x.com/AstroDuckAiEng/status/2135490562535170344) · [▶ 12 秒](https://x.com/AstroDuckAiEng/status/2135490562535170344)

**场景设定**　三种渲染环境

```text
写実的だけど、どこか現実には存在しない、夏休みが永遠に続いているような街
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2132485780388073814"></a>

## 镰仓铁路道口

[← 画廊](collection.md#cities) · [@norio](https://x.com/norio/status/2132485780388073814) · [▶ 20 秒](https://x.com/norio/status/2132485780388073814)

**提示词原文**　参考照片

```text
最新の Three.js を使用し、HDR対応のグローバルイルミネーション（間接光・バウンスライト）を用いて、ブラウザ上でリアルタイムに動作する可能な限りフォトリアリスティックで印象的な3Dシーンを完全なコードで実装してください。添付写真も参照してください。

【舞台・モチーフ】
舞台は神奈川県鎌倉市の鎌倉高校前駅近くにある踏切（鎌倉高校前1号踏切）周辺にしてください。海に向かって下る坂道の先に江ノ島電鉄（江ノ電）の単線線路と踏切があり、そのすぐ奥を国道134号線が走り、さらに向こう側には七里ヶ浜の海岸と相模湾、遠くに江の島を望む象徴的なロケーションを再現してください。
黄色と黒の遮断機、赤く点滅する踏切警報機と方向指示器、バラスト（砕石）の敷かれた線路と架線柱・架線、坂道沿いのコンクリート擁壁やガードレール、カーブミラー、道路標識、電柱と電線、路面の「止まれ」や横断歩道の白線、そして踏切を通過するレトロな緑とクリーム色の江ノ電車両など、現地特有のディテールを徹底的に作り込んでください。
空間は均一にせず、海沿いならではの潮風による金属部の錆や塩害の白化、アスファルトの摩耗やひび割れ、白線の塗装剥がれ、コンクリートの雨だれや苔など、日常的な使用感と経年変化をリアルに表現してください。乾いたアスファルトや砕石・コンクリートといったマットな素材と、西日を強く反射する相模湾の波打つ水面、江ノ電の塗装ボディやガラス窓、金属レールやガードレールといった光沢のある素材のラフネス差によるコントラストを強調し、実写的な説得力を持たせてください。

【ライティングと大気表現】
外は晴れたゴールデンアワー（夕暮れ時）とし、相模湾と江の島方面から低い角度で差し込む強い西日（逆光〜半逆光）によって、海面の眩いスペキュラー反射（きらめき）と、踏切や電柱・江ノ電のシルエット、路面に長く伸びる影による劇的な明暗のコントラストを作り出してください。海沿い特有のわずかな潮霧（ボリューメトリックな空気感・大気散乱）と、赤く光る踏切警報機や江ノ電のヘッドライト・室内灯との色温度の対比も取り入れてください。

【カメラと体験設計】
リアルな一人称視点の歩行体験としてプレイできるようにしてください。ボディカメラを装着して坂道の上から踏切周辺・海沿いを歩き回っているような感覚を目指し、適切なアイレベル（目線の高さ）、歩行時の微細な揺れ（ヘッドボブ）、広角レンズ特有のパース感、露出の自動調整（Auto Exposure）、わずかなレンズ歪みやフィルムグレインなど、生々しく（グリッティで）実写映像に近いカメラワークとポストプロセスを実装してください。

【開発ワークフローと品質基準】
- 必要な参考画像を積極的に取得し、視覚理解ツールを活用してください。
- コードを書くだけで終わらせず、実際にブラウザ上でシーンを起動・歩行し、複数の視点（坂道の上からの定番アングル、踏切の至近距離、海側など）からスクリーンショットを撮影して視覚的に評価してください。スケール感の破綻、ライティングの白飛び・黒つぶれ、オブジェクトの浮き、CG特有の不自然さを検知し、リファレンスに近づくまで反復的に改善（ルックデブ）を行ってください。
- サブエージェントは好きなだけ活用し、「レンダリング基盤・HDR/GI・海面と大気シェーダー」「坂道・線路・国道134号線・海岸線の空間構造」「踏切設備・江ノ電車両・架線・ガードレール・標識などの細部プロップ」「潮風で風化した金属・摩耗したアスファルト・バラストのオリジナルテクスチャ生成」などを適切に分業・並列化して、圧倒的な情報密度を実現してください。
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2132316768463184161"></a>

## 重庆城市宣传片

[← 画廊](collection.md#cities) · [@Yj0029](https://x.com/Yj0029/status/2132316768463184161) · [▶ 20 秒](https://x.com/Yj0029/status/2132316768463184161)

**提示词原文**　宣传片参考

```text
参考 Claude 的宣传片，做一条重庆的宣传片。
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2132224649237078322"></a>

## 室内挂画预览

[← 画廊](collection.md#cities) · [@enginozoren](https://x.com/enginozoren/status/2132224649237078322) · [▶ 36 秒](https://x.com/enginozoren/status/2132224649237078322)

**提示词原文**　横屏室内原片

```text
Bana kat planlarını çıkar ve asmak istediğim tabloları yerleştir.
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131683559375081789"></a>

## 印度神庙场景

[← 画廊](collection.md#cities) · [@deedydas](https://x.com/deedydas/status/2131683559375081789) · [▶ 180 秒](https://x.com/deedydas/status/2131683559375081789)

**提示词原文**　考古资料

```text
reconstruct the Konark Sun Temple in India according to the official archaeological documentation
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131678339857625329"></a>

## 走进旧时的圆明园

[← 画廊](collection.md#cities) · [@Delroy715](https://x.com/Delroy715/status/2131678339857625329) · [▶ 420 秒](https://x.com/Delroy715/status/2131678339857625329)

**提示词原文**　历史资料

```text
我是一名历史系的学生，对圆明园被毁之前的样子很热衷，你能使用astra 6.3的能力生成一段视频，让我看到圆明园完整样貌的样子吗？拜托了
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131606595498893821"></a>

## 风暴中的尖塔

[← 画廊](collection.md#cities) · [@emollick](https://x.com/emollick/status/2131606595498893821) · [▶ 60 秒](https://x.com/emollick/status/2131606595498893821)

**2 轮原文**　着色器环境

**1 / 2**

```text
create a visually interesting shader that can run in twigl-dot-app make it like an infinite city of neo-gothic towers partially drowned in a stormy ocean with large waves
```

**2 / 2**

```text
make it better
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2132311514300436766"></a>

## 枫桥夜泊课堂演示

[← 画廊](collection.md#cities) · [@laoxiongAI](https://x.com/laoxiongAI/status/2132311514300436766) · [▶ 210 秒](https://x.com/laoxiongAI/status/2132311514300436766)

**提示词原文**

```text
帮我做一个小学古诗《枫桥夜泊》的课件视频。
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131950039425745268"></a>

## 历史战场推演

[← 画廊](collection.md#cities) · [@tomiyasu16](https://x.com/tomiyasu16/status/2131950039425745268) · [▶ 126 秒](https://x.com/tomiyasu16/status/2131950039425745268)

**提示词原文**

```text
関ヶ原の合戦をリアルに3Dで再現して
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2132081178564071631"></a>

## 广州城市动效

[← 画廊](collection.md#cities) · [@berryxia](https://x.com/berryxia/status/2132081178564071631) · [▶ 60 秒](https://x.com/berryxia/status/2132081178564071631)

**模板**　品牌信息、配音工具

```text
做一支富有故事和质感的广州市市宣传片视频，优先使用Three.js，其次可以使用Blender。在核实的位置可以植入XXX品牌展示，并且最后使用SeedAduio 1.5 进行配音效和旁边~
```

[↑ 返回城市建筑](collection.md#cities)

---

<a id="p-2131566944507576620"></a>

## 沿战壕前进的第一视角

[← 画廊](collection.md#camera) · [@remoteugur](https://x.com/remoteugur/status/2131566944507576620) · [▶ 60 秒](https://media.skillry.dev/gpt-astra-6-3/remoteugur-576620/video.e4568380a921.mp4)

**提示词原文**

```text
1. Dünya Savaşı siperinde birinci şahıs, kendi kendine oynayan bir sahne yap.
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131963506815537478"></a>

## 参考片与黑洞镜头

[← 画廊](collection.md#camera) · [@Mulight](https://x.com/Mulight/status/2131963506815537478) · [▶ 36 秒](https://x.com/Mulight/status/2131963506815537478) · [原词出处](https://x.com/Mulight/status/2131963510628507881)

**附加指令**　参考短片、本地Blender

```text
全程必须调用本地Blender的Cycles光线追踪渲染，开启GPU去噪与AgX色彩管理，严禁绕过Blender自己写OpenGL或Three.js简易渲染器糊弄。先从参考视频提取关键帧，反推相机焦距与三维运动轨迹。每个镜头先渲3张720P测试静帧与原片对比构图、材质和光影，有塑料感或机位偏差就自己改脚本重跑，对齐后再渲全片序列帧。所有硬表面必须加Bevel倒角、接缝细节与旧化材质，并在合成器开启景深与辉光。
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131500383638012031"></a>

## 蜜蜂飞行模拟

[← 画廊](collection.md#camera) · [@vi4m](https://x.com/vi4m/status/2131500383638012031) · [▶ 31 秒](https://x.com/vi4m/status/2131500383638012031) · [原词出处](https://x.com/vi4m/status/2131501043011694961)

**提示词原文**　Three.js

```text
In threeJS, create an 
extremely realistic 
bee simulator from the perspective of a flying bee, 
featuring highly realistic and ambient nature sound effects, 
a camera lens, and high-shader sunny-day visuals while searching for flowers. 

The auto-fly mode and observer mode should be the default modes.
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131894163415421082"></a>

## 湖边日落光照

[← 画廊](collection.md#camera) · [@onofumi_AI](https://x.com/onofumi_AI/status/2131894163415421082) · [▶ 12 秒](https://x.com/onofumi_AI/status/2131894163415421082)

**提示词原文**　C++、Metal

```text
あなたはC++、Metal、シェーダープログラミング、フォトリアルな3DCG制作に精通したグラフィックスエンジニアです。

現在開いている空のフォルダに、C++ × Metalを使用した独自の3Dレンダリングシステムをゼロから構築し、実写と見分けがつかないレベルの映像を制作してください。

【使用技術】
・C++20
・Objective-C++
・Apple Metal
・Metal Shading Language
・Metal Performance Shaders
・Python（環境音生成）
・FFmpeg（動画書き出し）

Blender、Three.js、Unreal Engine、Unityは使用せず、GPUを直接活用するネイティブなレンダリングシステムを構築してください。

【制作内容】
夕暮れの湖畔を舞台にした、映画のワンシーンのような映像。

遠くに連なる山々、沈みかけた太陽、夕日を反射する湖面、浮かぶ船、対岸の街並み、木製の桟橋、街灯、自転車を配置してください。

桟橋の上を2人の人物が自然に歩いている様子を遠景で描写してください。

【映像品質】
以下の技術を活用し、徹底的に実写に近づけてください。

・物理ベースレンダリング
・大気散乱と空気遠近法
・ボリュームクラウド
・物理法則を取り入れた水面シミュレーション
・フレネル反射
・リアルタイムの反射と屈折
・自然な影と環境遮蔽
・HDRライティング
・被写界深度
・モーションブラー
・自然なブルーム
・フィルムグレイン
・映画的なカラーグレーディング
・高品質なアンチエイリアシング

人物には自然な歩行アニメーションを適用し、足の接地、重心移動、腕の振り、歩行周期の違いまで表現してください。

必要に応じて利用許諾の確認できる外部3D素材やモーションデータを活用してください。

【出力設定】
・映像時間12秒
・3840×1920
・30fps
・内部描画解像度7680×3840
・1フレームにつき4回の時間方向サンプリング
・MP4形式
・H.264
・AACステレオ音声

波の音、風の音、鳥の鳴き声、歩行に同期した足音も生成してください。

【処理の高速化】
最初にPCのスペックと開発環境を確認してください。

GPUの並列処理、キャッシュ、LOD、メモリ管理、オフスクリーンレンダリング、FFmpegへのパイプ出力などを活用し、画質を維持しながらレンダリング速度を最大限高速化してください。

PCの性能に応じて内部描画設定を最適化してください。

【制作手順】
1. 開発環境と依存関係を確認する
2. 必要なファイルとプログラムを作成する
3. コンパイルして実行する
4. テストレンダリングする
5. 生成した画像を自分で視覚確認する
6. CGらしく見える原因を分析する
7. 修正とレンダリングを繰り返す
8. 高解像度で最終レンダリングする
9. 動画全体を確認して不自然な箇所を修正する
10. 完成したMP4動画をデスクトップにも保存する

【重要事項】
一度プログラムが動いただけで完成と判断しないでください。

映像のクオリティを最優先し、実写映像と比較しながら改善できる部分を徹底的に追求してください。

ソースコードを提示するだけで終了せず、実際にファイルを作成し、コンパイル、実行、レンダリング、品質確認、修正、動画の書き出しまで行ってください。

完成後は制作時間、レンダリング時間、使用した技術、出力ファイルの保存場所を報告してください。

また、次回以降も自然言語の指示で自由にシーンを変更できるように、ソースコード、素材、ビルドスクリプト、レンダリングスクリプト、READMEを保存してください。

技術的な判断はあなたに任せます。必要な確認を除き、自律的に制作を進めてください。
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131825651758125216"></a>

## 穿云漫游

[← 画廊](collection.md#camera) · [@OdinLovis](https://x.com/OdinLovis/status/2131825651758125216) · [▶ 28 秒](https://x.com/OdinLovis/status/2131825651758125216)

**提示词原文**　研究论文、WebGL

```text
GPT-6.3-Astra, turn research papers on how clouds scatter light into a WebGL library you can fly through.
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131777346210591154"></a>

## 水上漂浮视角

[← 画廊](collection.md#camera) · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2131777346210591154) · [▶ 35 秒](https://x.com/ivanfioravanti/status/2131777346210591154)

**提示词原文**　WebGPU

```text
make the most realistic water scene it could, in WebGPU, with a floating camera.
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2132064425373016086"></a>

## 三维雨巷的材质与分工

[← 画廊](collection.md#camera) · [@norio](https://x.com/norio/status/2132064425373016086) · [▶ 20 秒](https://x.com/norio/status/2132064425373016086)

**提示词原文**

```text
Three.js を使用し、HDR対応のグローバルイルミネーション（間接光・バウンスライト）を用いて、ブラウザ上でリアルタイムに動作する可能な限りフォトリアリスティックで印象的な3Dシーンを完全なコードで実装してください。

【舞台・モチーフ】
舞台は雨上がりの日本の住宅街の細い路地（生活道路）にしてください。両側には瓦屋根やモルタル壁・板張りの古い2階建て日本家屋が密集して並び、ブロック塀や木製の塀、門柱と番地プレート、玄関先の植木鉢や植え込み、エアコンの室外機、雨樋、側溝（U字溝）など、日常の生活感が漂うディテールを徹底的に作り込んでください。
頭上にはコンクリートの電柱と複雑に交差する電線・引き込み線を張り巡らせ、家々の間からは大きな庭木（松や広葉樹）が路地へ張り出すように配置してください。緩やかにカーブする路地の奥には、ヘッドライトを点灯させた車が1台見える構成にしてください。
空間は均一にせず、アスファルトのひび割れや摩耗、外壁の雨だれ・汚れ、塀の苔や風化といったリアルな使用感を表現してください。特に、雨上がりの濡れたアスファルト路面と随所にできた水たまりによる強い鏡面反射と、乾きかけた舗装面・モルタル・木材などのマットな質感とのラフネス差によるコントラストを強調し、実写的な説得力を持たせてください。

【ライティングと大気表現】
時間帯は雨上がりの夕暮れ時（ゴールデンアワーからブルーアワーへ移り変わるマジックアワー）としてください。空には夕日に照らされてオレンジ・ピンク・紫から深い青へとグラデーションする立体的な積雲（入道雲）を配置し、大きな庭木や電線・屋根のシルエットを際立たせてください。
冷たく澄んだ夕暮れの空の環境光（アンビエント・スカイライト）と、路地沿いのレトロな街灯、民家の窓や玄関から漏れる暖色の室内光、奥の車のヘッドライトといった人工照明との鮮やかな色温度コントラストを作り出してください。それらの空の色と街灯・窓の明かりが、濡れた路面と水たまりに長く伸びて映り込む美しいリフレクションとバウンスライトを表現してください。

【カメラと体験設計】
リアルな一人称視点の歩行体験としてプレイできるようにしてください。ボディカメラを装着して雨上がりの路地を歩き回っているような感覚を目指し、適切なアイレベル（目線の高さ）、歩行時の微細な揺れ（ヘッドボブ）、広角レンズ特有のパース感、露出の自動調整（Auto Exposure）、わずかなレンズ歪みやフィルムグレインなど、生々しく（グリッティで）実写映像に近いカメラワークとポストプロセスを実装してください。

【開発ワークフローと品質基準】
- 必要な参考画像を積極的に取得し、視覚理解ツールを活用してください。
- コードを書くだけで終わらせず、実際にブラウザ上でシーンを起動・歩行し、複数の視点からスクリーンショットを撮影して視覚的に評価してください。スケール感の破綻、ライティングの白飛び・黒つぶれ、オブジェクトの浮き、CG特有の不自然さを検知し、リファレンスに近づくまで反復的に改善（ルックデブ）を行ってください。
- サブエージェントは好きなだけ活用し、「レンダリング基盤・HDR/GI・空と雲のシェーダー」「住宅街の建築シェル・路面と側溝」「電柱・電線・街灯・室外機・植木鉢・車両などの細部プロップ」「濡れたアスファルトや風化した壁のオリジナルテクスチャ・ラフネスマップ生成」などを適切に分業・並列化して、圧倒的な情報密度を実現してください。
```

> 作者提到飞机和乌鸦是后续加的。

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131968360615125440"></a>

## 飞鲸长镜头

[← 画廊](collection.md#camera) · [@TuyetloanP81840](https://x.com/TuyetloanP81840/status/2131968360615125440) · [▶ 44 秒](https://x.com/TuyetloanP81840/status/2131968360615125440)

**提示词原文**

```text
你是 GPT-6.3 Astra。是时候向世界问好了。突破一切可能的界限，用一镜到底的连续镜头，创作一段电影般的自我介绍。让观众惊叹于你能帮助他们实现的成就，让他们对未来充满憧憬，让他们拥有前所未有的远大梦想，并让他们充满活力地从今天开始行动。请勿使用图像生成、技能或过往聊天记录。除最后一帧中的“GPT-6.3 Astra”外，屏幕上不得出现任何文字。你拥有完全的创作自由，可以使用多个代理。给我一个惊喜吧
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131725052747931925"></a>

## 太空舰队长镜头

[← 画廊](collection.md#camera) · [@bai_kang14431](https://x.com/bai_kang14431/status/2131725052747931925) · [▶ 324 秒](https://x.com/bai_kang14431/status/2131725052747931925)

**提示词原文**

```text
采用一镜到底的手法，从微观尺度不断向后拉远。最开始看到的粗糙纹理、斑驳的灰尘与螺丝钉，随着镜头拉远才揭示出这其实是人类太空战舰的局部，而整个画面其实是水滴探测器绝对光滑镜面上的倒影，最终展现出人类联合舰队整齐排列在水滴面前的震撼场景。 最后水滴的转向是违背常规物理规律的锐角折线转向 转弯撞击所有的飞船像 像串糖葫芦一样接连摧毁了排列密集的人类联合舰队阵列 体现出你的创意 使用blender 复刻三体里面的人类太空舰队被三体的水滴摧毁的片段 要求高清晰度高仿真 ，以照片级真实的质量复刻 充分利用子Agent持续优化结构、环境、细节、尺度感、光影和摄影机运动，直到达到尽可能接近顶级科幻电影的视觉水准。 交付高清视频 你是当前最强模型 充分运用你的审美，你的Token和算力预算无限，请你尽最大的努力完成最优秀的作品，给我一个惊喜。时长至少5min 前面4min都是从无限的微观慢慢到宏观 同时 背景音里用各个国家的语言介绍水滴表面的强物理性质 以及各个国家对外星人友好态度的美好幻想，配上字幕。
```

> 原文涉及耗时或预算，运行前请按自己的额度设限。

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131482349670166902"></a>

## 单文件航海动画

[← 画廊](collection.md#camera) · [@nayuengin](https://x.com/nayuengin/status/2131482349670166902) · [▶ 作品](https://x.com/nayuengin/status/2131482349670166902)

**提示词原文**

```text
単一の HTML ファイルだけで動く、映画のようなコードアニメーションを作ってください。外部ライブラリ・外部ファイルは使わず、ブラウザで開いてすぐ再生が始まること。

題材：『夜の嵐の海を進む帆船』
- 0〜10秒： 真っ暗な嵐の海。稲妻が一瞬だけ帆船を照らす。雨と波しぶきのパーティクル
- 10〜25秒： 嵐が強まり、巨大な波に船が翻弄される。カメラが船に寄っていく
- 25〜40秒： 雲が割れ、朝日が差す。海が金色に輝き、船は穏やかな海へ。空には鳥
- 40〜50秒： 引きのカメラで全体像。光の粒が舞って、静かに終わる

Canvas か WebGL で、反射・グロー・奥行きのあるパーティクル・カメラワークまで作り込むこと。60fps を目標にすること。長さは約50秒、ループさせずに終わること。
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131481616233193778"></a>

## 雨城到云海日出

[← 画廊](collection.md#camera) · [@nayuengin](https://x.com/nayuengin/status/2131481616233193778) · [▶ 36 秒](https://x.com/nayuengin/status/2131481616233193778)

**提示词原文**

```text
動画ファイルそのものを作ってください。成果物は mp4 ファイル1つです。

題材：『雨の未来都市、夜』
- ネオンの看板が濡れた路面に反射する路地から始まる
- カメラがゆっくり上昇し、雨の中を進む
- ビルの谷間を抜けると、雲の上で朝日が昇り始める
- 最後は都市全体の夜景と朝焼けで終わる

長さは30〜45秒、1280×720 以上、24fps 以上。作り方は任せます（レンダリングするコードを書いて実行し、エンコードまで済ませること）。完成した mp4 のパスを最後に示してください。
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2134798034211160151"></a>

## 山岭巨人的四版要求

[← 画廊](collection.md#camera) · [@andreysuperior](https://x.com/andreysuperior/status/2134798034211160151) · [▶ 12 秒](https://x.com/andreysuperior/status/2134798034211160151) · [原词出处](https://x.com/andreysuperior/status/2134798112971776405)

**作者建议**

**1 / 4**

```text
make a cool 3d video of a guy in a yellow raincoat sitting in a little canoe and waking up a giant made of rocks and trees with his paddle.
```

**2 / 4**

```text
a man in a yellow raincoat paddles across a mountain lake toward a sleeping stone giant. the giant has a forest growing on its head and a long beard made of roots. the man taps its finger with his paddle. the giant opens its eyes and slowly rises from the water. low-poly 3d animation.
```

**3 / 4**

```text
a lone traveler in a yellow raincoat sits in a wooden canoe beneath an enormous sleeping mountain giant. its face is carved from weathered granite, covered in moss, ferns and ancient pine trees. the traveler gently taps its exposed fingertip with a wooden paddle. the giant opens its amber eyes and lifts its head. waterfalls pour from its beard as waves rock the tiny canoe. realistic water physics, detailed vegetation and soft overcast daylight. keep the camera just above the waterline.
```

**4 / 4**

```text
create a single continuous 10-second live-action fantasy film shot. a lone traveler wearing a mustard yellow raincoat sits in a small wooden canoe on a cold mountain lake. directly ahead of him sleeps an enormous ancient giant whose entire body forms part of the surrounding mountain landscape.

its skin consists of fractured granite, wet moss, exposed roots and tiny ferns. hundreds of mature pine trees grow across its head and shoulders. its enormous fingers rest partially submerged beneath the surface of the lake.

the entire encounter is filmed from a second canoe, with subtle handheld movement responding naturally to the water.

at 1 second, the traveler gently taps the giant's fingertip with his wooden paddle. the enormous finger suddenly curls upward, breaking the surface and sending sheets of water cascading into the lake.

at 3 seconds, two massive stone eyelids open, revealing deep amber eyes. the pupils slowly focus on the tiny traveler. a flock of birds erupts from the forest growing on its head.

the giant begins lifting its head. ancient pine trees sway under their own weight. waterfalls pour from the roots of its beard. the displaced water lifts the canoe as the traveler struggles to maintain his balance.

at 6 seconds, the giant leans closer. the camera dips toward the waterline before tilting upward, revealing the overwhelming scale of its face.

at 8 seconds, a subtle smile appears. the giant extends one enormous finger and gently taps the bow of the canoe in return.

at 9 seconds, the canoe slides backward as a wave races toward the camera, completely covering the lens with water on the final frame.

photorealistic geological textures, physically accurate water simulation, realistic mass and inertia, natural atmospheric haze, subtle handheld camera movement, consistent anatomy and soft diffused daylight. authentic sounds of shifting rock, creaking trees and rushing water. square 1:1 format. no cuts, no text, no dialogue, no music.
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2132823489136427135"></a>

## 山体雕像 · 五种交互渲染

[← 画廊](collection.md#camera) · [@diegocabezas01](https://x.com/diegocabezas01/status/2132823489136427135) · [▶ 33 秒](https://x.com/diegocabezas01/status/2132823489136427135) · [原词出处](https://x.com/diegocabezas01/status/2132823490025636342)

**对照测试**

```text
Build a cinematic, photorealistic, interactive 3D recreation of Mount Rushmore in the Black Hills of South Dakota using [STACK]. Make it feel like I’m standing in front of a mountain, not looking at four heads on a backdrop. Surprise me with the scale and the detail.

Open from a three-quarter view with dark ponderosa pines in the foreground, the full monument visible beyond them, and low golden sunlight raking across the granite. I want to scroll in close enough to see chisel marks and fractures, then pull back far enough to see the mountain rising out of the forest. Washington, Jefferson, Theodore Roosevelt, and Lincoln should be recognizable in that order from the front. Carve them into one continuous cliff. Build a believable back and sides so the illusion holds when I go around the mountain.

Click and drag to orbit the full 360° around the monument and tilt up or down. Scroll to zoom in and out smoothly. Add a reset key that returns to the opening view so I can repeat the same move across versions. The scene should stay put when I let go. Keep the camera out of the rock and terrain. Give me a clean fullscreen or presentation view with no controls, labels, or overlays in the shot.

Generate the scene through code in the assigned stack. No ImageGen, downloaded photos, textures, or 3D models, and no reuse from another run. Choose your own techniques for geometry, lighting, atmosphere, and lens effects. Prioritize recognizable faces, believable stone, and responsive controls over effects that only look good from one angle.

Use up to six hours if needed. Get a working scene on screen early, then inspect it and iterate. Actually drag through a full orbit, zoom in on the faces, zoom back out, and check what happens from the rear. Fix anything that breaks the illusion or makes the controls feel rough. If the assigned stack can’t run here, explain what’s missing rather than switching stacks.

Deliver the runnable interactive scene, editable source, and one clear launch instruction. No MP4, prerecorded camera path, or screen recording. Tell me what you tested and what hardware you ran it on.
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2132386930625327174"></a>

## 第一人称浮潜

[← 画廊](collection.md#camera) · [@synabreu](https://x.com/synabreu/status/2132386930625327174) · [▶ 180 秒](https://x.com/synabreu/status/2132386930625327174) · [原词出处](https://x.com/synabreu/status/2132674220111036426)

**作者建议**

```text
Create a photorealistic, immersive first-person video of snorkeling in a blue lagoon with a sea turtle, an octopus, and manta rays.
```

[↑ 返回自然与摄影](collection.md#camera)

---

<a id="p-2131603154680848591"></a>

## 地球与星空延时

[← 画廊](collection.md#camera) · [@softpoo](https://x.com/softpoo/status/2131603154680848591) · [▶ 148 秒](https://x.com/softpoo/status/2131603154680848591)

**作者整理**

```text
Create a standalone Vite + TypeScript + Three.js (WebGL2) real-time Milky Way Earth-rotation timelapse demo running at 60 FPS with zero external textures or photo backdrops—100% procedural 3D geometry and custom GLSL.

1. Procedural Astrophotography Milky Way (GLSL):
- Rotate stars and the galactic plane together around a 36° latitude celestial pole from 19:15 (twilight) through 00:00 (deep night) to 05:05 (pre-dawn).
- Build particulate star clouds from 7 rotated noise octaves with pixel-footprint anti-aliasing—do NOT use domain-warped fluid/marbled swirls.
- Carve the dark Great Rift and dust tendrils using foreground Beer-Lambert extinction: `exp(-dust * column * vec3(1.39, 1.76, 1.93))` so dense cores stay deep near-black while edges redden naturally.
- Add localized rose-crimson H-alpha emission pockets, icy-blue reflection clusters, and dense micro-starfields inside the band.
- Render bright stars with Gaussian PSF cores, altitude-dependent chromatic scintillation, and lens-fixed (view-space) diffraction spikes so spikes don't spin as Earth rotates. Trigger 2 subtle meteor trails across the night.

2. 3D Alpine Valley & Storytelling Cottage:
- Frame a stone hillside cottage (split fieldstone courses, slate roof, dry-stone wall, oak plank door, copper porch lantern, curtained mullioned windows) overlooking a misty valley with a winding river that reflects the live sky cubemap and snow-dusted mountain ridges behind it.
- Animate the night: soft rising chimney smoke + warm hearth glow at dusk; shut lights off room-by-room as night deepens (kitchen → bedroom → porch lantern, chimney smoke fades); hold total quiet darkness through deep midnight; wake the kitchen window and door transom back up as pre-dawn rose returns.
- Add gentle wind sway on grass/trees and drifting low valley inversion mist.

3. Layered Parallax Depth (avoid the flat-postcard look):
- Drive a slow, clock-locked lateral camera glide with gentle counter-pan so the cottage, winding river, and mountain ridges separate naturally by projection while the sky rotates purely from real camera/Earth orientation.
- Place two softly defocused backlit foreground tree boughs on near left/right planes with subtle breeze sway, and apply atmospheric horizon extinction so the Milky Way melts softly into the distant ridges.

4. Dreamy Pro-Mist HDR Bloom:
- Use Three.js EffectComposer + UnrealBloomPass with wide radius (0.86), threshold (0.46), and strength (0.46) plus Neutral tone mapping and final dithering.
- Keep deep midnight sky (< 0.03 linear) and dark dust rifts strictly below bloom threshold so the galactic core, nebulae, bright stars, and warm cottage panes get a soft dreamy halo without turning the sky milky.

5. Controls & Polish:
- Compact collapsible control panel: live HH:MM clock + phase label, Time scrubber, Play/Pause, Speed selector, Look presets (Afterglow, Silver rift, Blue hour), Milky Way Intensity/Width/Tilt/Dust sliders, live Bloom slider, Show Band toggle, and Parallax toggle.
- Verify on real WebGL2 across twilight, midnight, and pre-dawn with zero console errors.
```

[↑ 返回自然与摄影](collection.md#camera)

---

[回到画廊](README.md)
