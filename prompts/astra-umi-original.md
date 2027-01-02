# 潜艇灯下，深海巨物醒了

[← 全部](../README.md)　·　[打开画廊](https://barryallen903.github.io/awesome-gpt-6.3-astra-video-prompts/?group=models#astra-umi-original)　·　[@satsuki-c6s](https://github.com/satsuki-c6s/ai-3d-films/blob/c5541468e26f1a96e2b170023e7fa6b23e43d041/README.md)　·　[播放动画](https://satsuki-c6s.github.io/ai-3d-films/umi-astra63.html)

**作者原词**　·　Three.js · 50 秒

作者还给了模型一份通用的创作说明。

## 日文原词

```text
three.js で、50 秒の映像作品を作ってください。できるだけリアルに。

お題:
深い海の底。小さな潜水艇の明かりが、光る生き物の群れを照らす。その奥で、眠っていた巨大な何かが目を覚ます。何が目を覚ますかは自由。

カメラワーク、カット割り、展開は自由です。あなたが考えて決めてください。
お題に書いていない事は、自由に足してください。季節が書いていなければ、季節も、時間も、天気も自由です。お題に無い生き物が、冒頭に出てきてもかまいません。
映画の一場面のような品質と、見る人が驚く瞬間を期待しています。

これは、複数の AI に同じ文を渡して、できた作品を見比べる企画です。1 回の答えを、そのまま作品として流します。あなたの最高の出来を出してください。

条件:
- index.html 1 ファイルだけで作る。CSS と JavaScript は、全部その中に書く
- three.js は、次の URL を importmap で固定して読み込む (0.170.0・あることは確認済み)
  - three : https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js
  - three/addons/ : https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/
- それ以外の外の素材 (画像、3D モデル、フォント、音、ほかのライブラリ) は読み込まない。形も質感も、全部コードで作る
- 開いたら、操作なしで始まる。50 秒で 1 周して、くり返す
- 動きの時間は、requestAnimationFrame に渡される時刻か performance.now() だけから計算する (1 コマずつ進めて録画するため)
- ウィンドウいっぱいに表示する。大きさが変わったら合わせる
- 録画は 1920x1080・60fps。ゲーム用の GPU が入ったパソコンの Chrome で動かす
- 画面に、題、AI の名前、操作の説明、読み込み中の表示を出さない
- 実在の作品、人、会社の印に似せない。血や残酷な場面は入れない
- コンソールにエラーを出さない

質問はしないで、自分で決めて作ってください。ブラウザで動かして確かめる事はできないので、書きまちがいや、定義していない名前が無いかを、自分で見直してから答えてください。

環境注記: ツール無し。index.html の全文を html コードブロック 1 個で返す
```

[出处 ↗](https://github.com/satsuki-c6s/ai-3d-films/blob/c5541468e26f1a96e2b170023e7fa6b23e43d041/prompt-umi.txt)

## 中文译写

```text
用 Three.js 做一段 50 秒的深海短片。海底一片漆黑，一艘小潜艇打开探照灯，照出成群的发光生物。光束扫过它们背后，沉睡在那里的庞然大物醒了。它究竟是什么，由你来设计。

镜头怎么走、故事怎么展开，由你决定。画面尽量写实，像电影里的一个段落。留一个能让观众吃惊的瞬间。

把所有 HTML、CSS 和 JavaScript 写进一个 index.html。用 importmap 固定 Three.js 0.170.0，three 指向 https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js ，three/addons/ 指向 https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/ 。模型和材质全部用代码生成，别再加载外部图片、模型、字体、声音或其他库。

打开网页就全屏播放，50 秒循环，窗口大小变了画面跟着适配。以 requestAnimationFrame 的时间戳或 performance.now() 计算动画，方便逐帧录制。录制环境是带独立显卡的电脑，Chrome，1920 × 1080，60 帧每秒。

画面里不放片名、模型名、操作说明和加载提示。避免近似已有作品、真人或公司标志的形象，不拍血腥场面。检查变量名和代码拼写，控制台不要报错。只返回一个含完整 index.html 的 HTML 代码块。
```

[原词出处](https://github.com/satsuki-c6s/ai-3d-films/blob/c5541468e26f1a96e2b170023e7fa6b23e43d041/prompt-umi.txt)　·　[署名与许可](credits.md#license-satsuki-c6s)
