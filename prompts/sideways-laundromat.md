# 重力突然转了 90 度

[← 全部](../README.md)　·　[打开画廊](https://barryallen903.github.io/awesome-gpt-6.3-astra-video-prompts/?group=models#sideways-laundromat)　·　[@Densitylucky](https://x.com/Densitylucky/status/2133573191788282332)　·　[看演示](https://agentplugins.pro/gallery-media/gpt-6-3-astra/sideways-gravity-disaster-film.mp4)

**中文复刻**　·　Three.js

```text
用 Three.js、Rapier 和自定义水面着色器，做一条 22 秒的一镜到底城市异变短片，交付能直接运行的网页、源码和可重放的固定时间轴。深夜的自助洗衣店，一枚硬币在白瓷砖上越滚越慢。本该倒下的瞬间，它突然向右加速，撞在落地窗上。桌上半杯水的液面同时斜过来，倒映着街对面的红色灯箱。

把店面右墙做成通往街道的整排玻璃窗。给场景统一使用米、千克和秒。Y 轴向上，X 轴从店里指向街对面。用 4 秒把重力从竖直向下连续转到水平向右，重力向量取 (9.81 sin θ, −9.81 cos θ, 0)，长度保持不变。让硬币先滚、洗衣篮随后滑、带刹车的推车最后侧翻。洗衣机用地脚螺栓固定。推车撞窗后，裂缝从接触点向外走，窗框边缘仍咬住几块残片。

用每秒 120 次的固定步长推进刚体，快物体打开连续碰撞检测。水面受重力方向和杯子运动影响，有短暂的晃动和滞后。水漫过杯口才生成能脱离杯子的水珠。转向完成后，别让整条街缓缓飘浮，离开支撑的物体会迅速加速。镜头追过破窗，看见一排自行车正向对楼的百叶窗坠落。

直到此刻摄影机才绕光轴转过 90 度。对面楼的外墙变成地面，散落的白衬衫盖在一扇发亮的窗上，刚才那枚硬币还在窗台上打转。店里用偏青的日光管，街上只留一盏暖黄路灯。支持拖进度条回看，再按一次重播应能看见同一条运动轨迹。
```

[演示作者](https://x.com/Densitylucky/status/2133573191788282332)　·　[演示出处](https://agentplugins.pro/ai-videos/gpt-6-3-astra/sideways-gravity-disaster-film/)
