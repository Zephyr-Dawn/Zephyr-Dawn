![Zephyr.D · 浙江大学，山湖日出与信号轨迹](assets/dawn.svg)

你好，我是 **Zephyr.D**，在浙江大学读书。平时做脑电信号分析，准备电赛，也写一些自己上课时就想用的学习工具。

我喜欢把课本上的题改成可以反复调参数的小实验。每次只改一个条件，先猜一猜，再按播放。

## 留给你的两个小实验

<a href="https://soft-toffee-cbd208.netlify.app/#/particle/uniform-b"><img width="49%" src="assets/field.svg" alt="打开 EM Physics Lab 的匀强磁场实验"></a> <a href="https://zephyr-dawn.github.io/Course-helper/analog-circuit/#labs"><img width="49%" src="assets/circuit.svg" alt="打开 Course Helper 的电子电路互动实验"></a>

**01　[粒子跑得更快，会更早绕完一圈吗？](https://soft-toffee-cbd208.netlify.app/#/particle/uniform-b)**

让带电粒子垂直射入匀强磁场。打开「参数」，点一下「A 速度 ×2」。轨道半径和绕一圈的时间，哪个变了？

**02　[两个相同的电阻，为什么没把 12 V 平分？](https://zephyr-dawn.github.io/Course-helper/analog-circuit/#labs)**

找到「分压与负载效应」。两个 10 kΩ 电阻串联，空载时输出 6 V。再并上一个 10 kΩ 的负载，输出就只剩 4 V。试着把负载电阻调大，输出会逐渐接近多少？

两个项目的源码都在这里　[电磁学交互实验室](https://github.com/Zephyr-Dawn/Highschool-physics) · [Course Helper](https://github.com/Zephyr-Dawn/Course-helper)

## 从示波器到脑电图

**电赛 · 设了 10 kHz，示波器却只读到约 421 Hz**

调 AD9910 信号发生器时，我把频率设成 20 kHz，读数也跟着翻倍。更奇怪的是，按下静音，波形还在。后来我回读芯片实际使用的频率控制字，逐项核对时钟和静音设置。改完固件，10 kHz、20 kHz 和静音三项测试都通过了。

从那以后，看到屏幕上的数字变了，我还会多问一句，芯片真的按这个值在工作吗？

**脑电 · 一夜没睡，清醒时的脑电会怎么变？**

我在比较睡眠剥夺前后的脑电频谱和微状态。看频谱，是想知道哪些频段的功率变了。看微状态，是想知道头皮上的电位分布能维持多久，又会怎样切换。

一个人明明还醒着，却已经很难集中注意力。这种日常感受，能在脑电里找到对应的变化吗？这是我想继续弄清楚的问题。
