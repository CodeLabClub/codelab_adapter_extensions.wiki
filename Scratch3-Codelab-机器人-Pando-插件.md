
> 当遇到 Scratch3-Codelab，Pando 觉醒了！

> Explore Amazing Moment With Pando

[Pando](http://www.lejurobot.com/pandocn/) 是由[乐聚机器人](http://www.lejurobot.com/)研发，可以进行情感互动的益智编程机器人。**主要功能包括**情感交互、手势控制、自主避障、积木编程、动作编程、任务挑战、拟人步态等功能。

<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417164248.png" width="80%" /></div>
<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417164221.png" width="80%" /></div>

> 图片来源：[lejurobot.com](http://www.lejurobot.com/)

## [Scratch3-Codelab](https://codelab-adapter-docs.codelab.club/)

Scratch3-Codelab 是 [wwj718](https://github.com/wwj718) 在 Scratch3 的基础上，集成 EIM (Everything is Message)插件，配合 [codelab_adapter](https://github.com/Scratch3Lab/codelab_adapter_extensions)，就可以让 Scratch3 可以执行 Python 代码，这就赋予了 Scratch3 几乎无限的可能性。

<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417163658.png" width="80%" /></div>

## 系统框图

如果可以运行 Python 代码，那么理论上就能把任何智能硬件都接入 Scratch3 当中，而且模块和插件越多，Scratch3 的玩法就越千变万化！

<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417182113.png" width="60%" /></div>

> 图片来源: [techziffy.com](https://techziffy.com/self-reconfiguring-modular-robot-market-set-explosive-growth-2026/2234/)

作为一个少儿编程产品，孩子们的想象力其实是远远超过成年的工程师的，如果做到尽可能的开放，让他们去创造和探索机器人的功能，这将是一件非常有意思的事情。

非常有幸邀请文杰来公司一起交流畅谈，被 CodeLab **万物积木化** 的想法深深吸引，第二天花了一些时间，参照 [Codelab-adapter](https://codelab-adapter-docs.codelab.club/) 文档，为 [Pando](http://www.lejurobot.com/pandocn/) 写了 Codelab 插件 [Pando Robot Extension](https://github.com/Scratch3Lab/codelab_adapter_extensions/pull/8) ，成功接入 Pando 到 Scratch3 当中。下面是系统框图：

<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417172843.png" width="80%" /></div>

## 视频演示

#### **YouTube:** [在 Codelab 中控制 Pando 机器人 By 神奇的战士](https://www.youtube.com/watch?v=rwj1etkWIl0&feature=youtu.be)

<a href="http://www.youtube.com/watch?feature=player_embedded&v=rwj1etkWIl0
" target="_blank"><img src="http://img.youtube.com/vi/rwj1etkWIl0/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>


#### **Bilibili**: [在 Codelab 中控制 Pando 机器人 By 神奇的战士](https://www.bilibili.com/video/av49627582/)


## 软件使用

### MacOS/Linux 
 
  - [安装 codelab-adapter 和使用说明](https://codelab-adapter-docs.codelab.club/user_guide/install/)
  - 插件安装
    - Pando 插件 [extension_leju_pando.py](https://github.com/Scratch3Lab/codelab_adapter_extensions/blob/master/extension_leju_pando.py)
    - 蓝牙服务端 [pando_server.py](https://github.com/Scratch3Lab/codelab_adapter_extensions/blob/master/servers/pando_server.py)
  - `pip3 install pyzmq --user`
  - 安装 [Adafruit_Python_BluefruitLE
](https://github.com/adafruit/Adafruit_Python_BluefruitLE)

### 按键控制 Pando

<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417161740.png" width="80%" /></div>

### 微信遥控 Pando

<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417161705.png" width="80%" /></div>

### 语音控制 Pando

<div style="text-align:center"><img src ="https://raw.githubusercontent.com/wangshub/image-hosting/master/img/20190417161932.png" width="40%" /></div>

## 更多玩法

将 Pando 的运动功能封装成 Block，在 Codelab 平台上就能赋予其更多的 AI 能力，例如

- 人脸识别和手势识别控制 Pando
- 与 Pando 聊天对话
- Pando 与任何智能硬件交互
- 更多有趣的玩法请参考[演示视频](https://codelab-adapter-docs.codelab.club/user_guide/gallery/)

**我们相信，孩子的想象力是天马星空的，如果把学习一门编程语言的门槛抹平，他们将能创造出更多令人惊叹的作品。**

## 参考链接

- [Codelab Vector 插件](https://codelab-adapter-docs.codelab.club/extension_guide/vector/)
- [Welcome to codelab-adapter](https://codelab-adapter-docs.codelab.club/)
- [Adafruit_Python_BluefruitLE](https://github.com/adafruit/Adafruit_Python_BluefruitLE)

## 关于作者

> [神奇的战士](https://github.com/wangshub) 
> 公众号【神奇的战士】  
> Github: [wangshub](https://github.com/wangshub)  
> 邮箱：**rocksong.hit@gmail.com**
