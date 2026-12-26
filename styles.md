# GPT-6.3 Astra · 12 种风格模板

[全部画面](README.md) · [署名与来源](sources.md)

<a id="p-style-10"></a>

## 像素画动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/01-pixel-art.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/01-pixel-art.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/01-pixel-art.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: pixel art, like a 16-bit console game at night.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- The whole picture lives on a small grid of 216 x 270 blocks. One block is 5 x 5 real pixels. Scale it up with image smoothing turned off, so every edge is a hard step.
- Use few colors. The background has at most 16 levels per color channel, and a 4 x 4 Bayer dither pattern hides the steps. The dither must be visible in the sky. The hero keeps the exact colors below.
- Sky from top to bottom: #0a0b25, #1a1750, #4a2a7c, #8a3f86. Ground: #5a4fae with a bright top line #8f84e0.
- Hero: #f3f5ff in the light, #aab4e0 in the shadow. Accents: orange #ff8a3d and gold #ffd35c.
- Every shape has only two tones, light and shadow. No smooth gradients on the hero.
- Add a very soft glow over the final picture: blur a copy by 20 pixels and add it at 25 percent.

HOW IT MOVES
- Redraw the art 30 times per second, not 60. That small step is part of the style.
- Moving things snap to the 5 pixel grid. Nothing may sit between two blocks.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-11"></a>

## 剪纸动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/02-paper-cut.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/02-paper-cut.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/02-paper-cut.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: layered paper cut-out animation, like a handmade pop-up book filmed from above.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Every part is a separate sheet of colored paper: each arm, each leg, the head, each hill, each star. Flat color only, no gradients and no outlines.
- Each sheet casts a real shadow on the sheet below it: color rgba(6,8,28,0.55), moved 4 pixels right and 8 pixels down, blurred by 13 pixels. Big background sheets get a bigger and softer shadow.
- Each sheet has a thin light edge, like the white core of cut paper.
- Background: 4 big wavy rings of dark blue paper stacked around the planet: #111a3f, #17224f, #1d2a5f, #243470.
- Hero: cream #f7efdf and #e3d6bd. Accents: #ef6a3a, #f6a74a, #f7bf45, #58b98a. Ground: #5066ad.
- The planet hangs on a thin thread from the top of the frame.
- Cover the picture with a paper fiber texture: thousands of short curved hairs in light and dark gray, blended with overlay.

HOW IT MOVES
- Stop motion feeling: redraw only 15 times per second.
- Shift the fiber texture a little 5 times per second, as if each photo was taken again.
- Stars swing softly on their own, like paper on a string.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-12"></a>

## 霓虹线稿动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/03-neon-lines.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/03-neon-lines.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/03-neon-lines.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: glowing neon line art, like bent glass tubes on a black wall.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Background is almost black: #05050d at the top, #0a0820 in the middle, #1a0d3c near the ground.
- All shapes are filled with near black #06060f, so parts in front hide parts behind. Only the outlines glow.
- Lines are 4.5 pixels wide with round ends. Each line has a glow of its own color, blurred by 18 pixels.
- Give each part its own color: body #eef2ff, helmet glass #48e0ff, belt and trim #ff8a3d, gloves #ffb13d, shoe soles and planet #ff4fa0, hills and craters #7a6bff, small creatures #4dffa6.
- Below the ground line, add a soft purple glow that fades out in 150 pixels.
- Keep big empty black areas. Neon looks expensive only when there is a lot of dark around it.

HOW IT MOVES
- Smooth, 60 frames per second.
- When the hero catches something, that object flashes brighter for 0.2 seconds and throws short sparks.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-13"></a>

## 美漫分格动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/04-comic-book.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/04-comic-book.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/04-comic-book.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: a printed superhero comic page that came to life.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Thick black ink outline around everything: #0b0a14, 7 pixels wide on the hero.
- Shadows are never soft. Fill them with halftone dots: a dot every 6 pixels, dot radius 3.5 pixels, in a regular diagonal grid. The lit side stays flat.
- Hero: #fffaf0 with blue dots #4f7dff in the shadow. Accents: #ff6a2b, #ffb52e, #ffd23f. Planet: #ff3f7f with dark dots #7a1468.
- Background: 40 wide rays from one center point behind the hero, in two close purples #231659 and #2a1c6b.
- The helmet glass has two hard diagonal shines, one blue #57b7ff and one white.

HOW IT MOVES
- Redraw 30 times per second.
- The rays turn in small steps, about 7 times per second, like a hand-made loop.
- White speed lines behind the hero change place 15 times per second.
- When the hero catches something, show a star-shaped burst in 4 layers: black, yellow, orange, cream. It pops out fast and shrinks slowly. No words inside it.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-14"></a>

## 木刻版画动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/05-woodblock-print.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/05-woodblock-print.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/05-woodblock-print.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: an old Japanese woodblock print (ukiyo-e) that moves.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Flat areas of ink with a thin dark contour #161a2b, about 3.5 pixels wide.
- Only a few old pigments: deep blue #17335a, sea blue #2d5f88, cream #efe3c4, brick red #c9402c, ochre #e0a83c, soft green #6f9d74.
- The sky uses one slow hand-wiped gradient: #0d1a38, #17335a, #3d6a86, and warm #b98f62 at the horizon.
- Far away stands one mountain with a snow cap. In front of it roll big curling waves with claw-shaped foam made of small cream circles.
- The ground is the classic pattern of overlapping wave circles in cream and blue.
- Long flat clouds with round ends cross the sky.
- Cover everything with a wood grain texture: long wavy lines that bend around one knot, blended with overlay at about 55 percent.
- Put one small red seal in the top left corner with a simple star sign. Do not write fake Japanese letters.

HOW IT MOVES
- Redraw 15 times per second. Each pose should look like its own print.
- The waves move slower than the ground, the mountain does not move at all.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-15"></a>

## 复古卡通动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/06-1930s-cartoon.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/06-1930s-cartoon.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/06-1930s-cartoon.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: a black and white cartoon from the 1930s, scanned from old film.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Only black, white and grays. No other color at all.
- Rubber hose arms and legs: smooth bent tubes with no elbows and no knees. Thick black outline, 6 pixels.
- The hero has a big white face with tall black pie-cut eyes (an oval with a slice missing) and a wide open smile.
- White gloves with three short black lines on the back of the hand. Big dark shoes.
- Give a face to something that should not have one: the planet, a rock, a tree.
- Background: gray watercolor look, light in the middle #5a5a5a and dark at the edges #111111.

OLD FILM
- Film grain over everything, changed on every drawing.
- The whole picture shakes by 1 to 3 pixels, as if the film is loose.
- A few thin white scratches from top to bottom, small black dust spots, a dark vignette that flickers a little.

HOW IT MOVES
- 20 drawings per second.
- Everything bounces to one steady beat, also the things in the background.
- The hero blinks once every 3 seconds.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-16"></a>

## 动画风格动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/07-anime.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/07-anime.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/07-anime.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: a modern anime film, clean cel drawing in front of a bright painted sky.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- The hero is drawn with thin lines, 2.6 pixels, in dark purple #262052. Never use pure black.
- Cel shading with exactly two tones and a hard edge between them: white #ffffff in the light, blue #9db2f2 in the shadow. Accents: #ff7a3c and #ffb25e.
- Sky from top to bottom: #0c1550, #2b3aa8, #7a56c8, #ff8fb0, #ffd2a0. The horizon is the brightest place.
- Big soft clouds built from circles in three layers: purple shadow #b98fe0, pink middle #ffc2d0, warm white top #fff3e6.
- The helmet glass shows a small sunset and a few stars, plus one curved white shine.
- Over 100 small stars in the dark part of the sky, and a wide soft band of light across it.

LIGHT
- Add bloom: blur a copy of the picture by 16 pixels and add it with screen at about 34 percent.
- A warm glow rises from the horizon on one side.
- The top and the bottom of the frame get a little darker and bluer.

HOW IT MOVES
- Smooth, 60 frames per second. Clouds drift in two layers at different speeds.
- A shooting star crosses the sky for half a second now and then.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-17"></a>

## 厚涂笔触动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/08-van-gogh.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/08-van-gogh.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/08-van-gogh.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: a thick oil painting in the manner of Van Gogh, with every brush stroke visible.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- First draw the scene with simple flat shapes on a hidden canvas. Then paint it again with brush strokes that take their color from that hidden picture. Show only the strokes.
- Three passes: big strokes 40 x 12 pixels, middle strokes 23 x 7, small strokes 14 x 5. The small ones go only where there are edges and details: the face, the hands, the outline.
- Strokes in the sky follow a flow field: they swirl around the planet and around every star. On the edge of an object, strokes run along the edge.
- Every stroke is different: change its length and width by up to 40 percent, make it a little lighter, darker, warmer or colder than its neighbor, and bend it slightly. Add a thin light line on its upper side and a thin dark line on its lower side, so the paint looks thick.
- Colors of the sky mix into each other through the strokes. There are no clean bands with a hard border.
- Sky: #102a6b, #1f4c9c, #4f8fb8, and #a9c9a6 near the horizon. Stars are big yellow spots #fff3a6 with rings of yellow and blue around them.
- Hero: warm white #f4ecc8 with blue shadows #8fb0cf. Accents: #ee8a24, #f4b73a, #ffe14d.

HOW IT MOVES
- 15 paintings per second.
- Keep every stroke at the same place from frame to frame and change only its color and, slowly, its angle. If the strokes jump around, the picture flickers and the style breaks.

EXTRA CHECK
- The hero must be easy to see. If it melts into the sky, add more small strokes on the hero and more contrast around it.
- If the picture looks like embroidery, the strokes are too small and too equal. Make the big ones bigger.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-18"></a>

## 机械蓝图动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/09-blueprint.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/09-blueprint.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/09-blueprint.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: an engineering blueprint where the drawing moves.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Background: solid blue #0f3f97 with a square grid every 25 pixels. Every fifth line is brighter.
- Everything is thin white line art #f2f8ff, 1.8 to 2.4 pixels. Fill the shapes with half transparent dark blue, so you can see the parts behind.
- One second color only: warm yellow #ffcf7a, for center lines and important parts.
- Show how the object is built: joints as small circles with a cross, dashed center lines, hidden edges as dashes, diagonal hatching on glass and under the ground line.
- Add measurement lines with arrows on both ends: one for the height of the hero, one for the width of another object. The numbers must fit the drawing.
- A white frame around the sheet and a small title block in the bottom right corner with the name of the object, the scale and the sheet number. Use a monospace font.

HOW IT MOVES
- Smooth, 60 frames per second.
- The center lines and the round guide on the head move together with the hero. The measurement line stays on the ground.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-19"></a>

## 黑板粉笔动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/10-chalkboard.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/10-chalkboard.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/10-chalkboard.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: a chalk drawing on a school board that moves.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Board: dark green #1b2b26 with wide, very soft smears of old chalk dust, as if somebody wiped it five minutes ago.
- All lines are chalk: 5 pixels wide, broken by a grain texture so the board shows through. Draw each outline twice, the second time thinner and moved by 2 pixels.
- Never fill a shape with solid color. Fill it with diagonal chalk hatching.
- Chalk colors: white #f4f4ee, blue #8fc7e8, orange #ff9a5c, yellow #ffd166, pink #ff8fa3, green #8fe0a0. Use white for the hero and color for the small parts.
- A little chalk dust glows around the bright lines.

HOW IT MOVES
- 15 drawings per second.
- The lines boil: make 4 slightly different wobbles of the picture and switch between them about 7 times per second. The wobble is only 2 pixels.
- The grain changes together with the wobble.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-20"></a>

## 掌机像素动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/11-game-boy.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/11-game-boy.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/11-game-boy.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: a game on an old green handheld console from 1989.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- The whole picture uses exactly four colors: #0f2a18, #2a5628, #789e24, #c0d640. Not one pixel may have another color before the screen effect.
- The grid is 180 x 225 blocks, one block is 6 x 6 real pixels. Image smoothing is off.
- Draw the scene in gray first. Then turn brightness into the four greens with a 4 x 4 Bayer dither.
- The hero must stand out: use the lightest green on the hero, a thick darkest outline around it, and the two middle greens for the background.
- Details are big and simple. The helmet glass is one dark shape with two light blocks as a shine.

THE SCREEN
- On top, draw a thin dark line between all blocks, like a real LCD.
- Add a very light reflection in the top left corner.

HOW IT MOVES
- 15 frames per second. Everything jumps from block to block.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

<a id="p-style-21"></a>

## 字符画动画

[← 画廊](README.md#style) · [@anstapnever](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/12-ascii.md) · [示例](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/12-ascii.md) · [模板出处](https://github.com/anstapnever/astra-animation-styles/blob/main/prompts/12-ascii.md)

**风格模板**　将 [YOUR IDEA] 换成自己的画面

```text
Make a short looping animation in this style: a movie made only of colored text symbols on a black screen.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- First draw the scene in bright colors on a hidden canvas. Then cover the frame with cells of 8 x 12 pixels and put one symbol in each cell.
- Choose the symbol by brightness, from dark to bright: space . : - = + * c o a s z X O D # % @
- Color each symbol with the color of the scene under it, and make it a bit brighter than the original.
- Bold monospace font, 13 pixels. Background #040409. Under the symbols, show the hidden picture at 20 percent, so the shapes hold together.
- Scene colors: hero #ffffff with blue shadow #8ea2ff, orange #ff8a3d, gold #ffe04d, pink planet #ff6a9a, purple ground #4a3fb0, almost black sky.
- Keep the sky empty, with only a few stars. The hero must be the brightest thing in the frame.

HOW IT MOVES
- Redraw 30 times per second. The cells never move, only the symbols inside them change.

EXTRA CHECK
- Look at the result at phone size. If the hero is hard to read, use simpler shapes and more contrast, not smaller letters.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

> 原作者用 Canvas 2D 做了预览，效果供参考。此模板按 [MIT 许可](sources.md#anstap) 分享。

[↑ 返回风格模板](README.md#style)

---

[回到画廊](README.md)
