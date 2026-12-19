# 🛶 数智方舟 SmartArk Pro

<div align="center">

<img src="images/slide_01.jpg" width="600" alt="数智方舟封面">

**"让 TA 在现实中陪伴你"**

</div>

---

## 数智方舟是什么？

数智方舟是一款**能与你对话、能看见你、甚至能驱动机械臂的随身终端**。

拥有强大的自定义能力，包括**音色克隆**、**自定义形象**、**自定义提示词**、**自定义唤醒词**。更重要的是，我们的**对话 LLM 和视觉 VLM 都是永久免费**的。

<div align="center">
<img src="images/slide_02.jpg" width="600" alt="产品功能总览">
</div>

**六大特点**：能对话 · 多模态 · 自定义 · 一次买断 · MCPRO 协议 · 让 TA 拥有触达世界的"身体"

<div align="center">
<img src="images/slide_06.jpg" width="600" alt="六大特点">
</div>

你的角色以动态立绘形态"活"在设备上——她有呼吸起伏、会眨眼、说话时配合口型。

<div align="center">

| 开机即见角色 | 竖屏通行证 |
|:---:|:---:|
| <img src="images/boot_cover.jpg" width="270"> | <img src="images/portrait_pass.jpg" width="270"> |

| 横屏动态立牌 | 双形态一体机 |
|:---:|:---:|
| <img src="images/standee_demo.jpg" width="270"> | <img src="images/dual_display.jpg" width="270"> |

</div>

支持 **8 个 IP 角色库**：明日方舟(400+ 干员)、原神、崩铁、终末地、鸣潮、绝区零、虚拟角色、原创角色。

<div align="center">

| 400+ 角色选择页 | 已上线角色一览 |
|:---:|:---:|
| <img src="images/role_index.jpg" width="270"> | <img src="images/p_done.jpg" width="270"> |

</div>

---

## 我们为什么想做？

我们团队中有"粥批""原批""崩批"——沉迷于一个个充满遗憾世界中的玩家。

<div align="center">
<img src="images/slide_03.jpg" width="600" alt="如果TA能活下来">
</div>

> **如果 TA 能活下来，如果 TA 能离开那个世界，来到我们身边，该多好。**

<div align="center">
<img src="images/slide_04.jpg" width="600" alt="立牌角色">
</div>

> **"如果立牌里的角色能活过来跟我对话，那该有多酷！"**

<div align="center">
<img src="images/slide_05.jpg" width="600" alt="泛二次元市场">
</div>

中国泛二次元用户 **5 亿**，核心消费群体 **1.2 亿**。但立牌、徽章、手机壳都是静态的。

于是我们决定做一款**能对话、能看见、甚至触摸到你的通行证**。经过数个月的迭代，从一张只能播放图片的显示屏，变成了一台具有具身前景的随身终端。

<div align="center">
<img src="images/slide_10.jpg" width="600" alt="让文创拥有身体">
</div>

---

## 开发过程中攻克了哪些壁垒？

### 静图转 LIVE2D — 纸偶引擎

<div align="center">
<img src="images/slide_07.jpg" width="600" alt="纸偶引擎技术">
</div>

我们打通了静图转 LIVE2D 的难关，并**原创了 PPD 格式**——

通过"增量思想"和"SVG 函数思想"将旋转变化转为函数与矩阵的变化，将成千上万个零件的 LIVE2D 模型精简为**数十个**。

> 在仅仅 **32MB PSRAM** 的单片机中，能同时完成 **15fps** 的 LIVE2D 渲染和常驻对话、以及拍摄功能。

大家别看现在静图转 LIVE2D 很火，要考虑到我们打通这项技术的时间是**八月份**——那个时候可没有 GPT-6.3、没有 ASTRA-6，能复用的仅仅是 Seethrough。

我们**重新量化了核心拆分的 SEETHROUGH 模型**，使其能塞入 RTX 3090 中。虽然拉到 98% 占用率，但确实能**本地部署**。

### 图传 + MACPro 硬件通信协议

<div align="center">
<img src="images/slide_09.jpg" width="600" alt="MACPro协议">
</div>

我们优化了图传算法，将拍摄到反馈的通讯链路降低到 **3 秒以内**——你喜欢的角色可以**几乎和你实时欣赏这个世界**。

我们**原创了 MACPro 硬件通信协议**，基于 ESPNOW，使用同步锁存机制将延迟降低到 **30ms** 以内，使得**一证控万物**成为可能。

从自然语言表达意图，到 Agent 自主推理规划，最终完成抓取——**总共调用了三次 MACPro 协议**：
1. 调用 espcam 摄像头，通过 apriltag 计算深度和目标的位姿
2. 调用机械臂的逆解
3. 调用抓取

完成了**从视觉识别到抓取的闭环**。

### 觉醒 · 三层架构

<div align="center">
<img src="images/slide_11.jpg" width="600" alt="三层架构">
</div>

技术上还有非常多壁垒——续航超过 6 小时、SDMMC 总线冲突、嵌入式内存分配、云端 OTA……介于时间因素，此处略过。

---

## 我们获得了哪些成就？

### 量化成果

<div align="center">
<img src="images/slide_14.jpg" width="600" alt="90台终端">
</div>

在**三个月**内：

| 指标 | 数据 |
|:---|:---|
| 硬件终端 | **90 台** |
| 产业链产值 | **超 3 万元** |
| 后台系统 | 1 个完整后台 + **3 台服务器** |

<div align="center">
<img src="images/slide_16.jpg" width="600" alt="公司成立">
</div>

| 指标 | 数据 |
|:---|:---|
| 公司 | **启舟智远济南科技有限公司** |
| 首轮融资 | **2.2 万元**（个人持股超 30%） |
| 提供岗位 | **10+ 个**（画师/制作/剪辑/运营/技术/财务） |

<div align="center">
<img src="images/slide_18.jpg" width="600" alt="157名预定">
</div>

| 指标 | 数据 |
|:---|:---|
| 测试用户 | 8 省 **51 名** |
| 预定订单 | **157 名**用户 |
| 商标 / OC | 1 个商标 + **2 个原创角色** |

### 社会影响力

<div align="center">
<img src="images/slide_21.jpg" width="600" alt="10万曝光">
</div>

| 影响 | 详情 |
|:---|:---|
| 社交媒体 | B站 / 抖音 / 小红书 / 贴吧累计**超 10 万曝光** |
| 人民日报 | **两次登报刊首表扬** |
| 济南新闻 | 产品报道 |

<div align="center">
<img src="images/slide_23.jpg" width="600" alt="校长体验">
</div>

我校**李术才校长**（中国工程院院士、山东大学校长）亲自体验了我们的数智方舟：

> *"你们做的这个东西，有理论、有实践，真正走通了'产学研用'的路子。能不能做成系列？"*

<div align="center">
<img src="images/slide_24.jpg" width="600" alt="人民日报">
</div>

### 用户与角色合影

<div align="center">

| 与干员「维什戴尔」合影 | 与干员「逻各斯」合影 |
|:---:|:---:|
| <img src="images/wisadel.jpg" width="270"> | <img src="images/logos.jpg" width="270"> |

| 与干员「普瑞塞斯」合影 | 多 IP 角色库 |
|:---:|:---:|
| <img src="images/prts.jpg" width="270"> | <img src="images/p_sr.jpg" width="270"> |

</div>

### 核心成员分工

<div align="center">
<img src="images/slide_25.jpg" width="600" alt="团队分工">
</div>

| 成员 | 职责 |
|:---|:---|
| **李平安**（负责人） | 项目管理 / 固件开发 / 云端架构 / 机械臂控制 |
| **赵鹏**（资源组组长） | **70%+ 资源制作** / 实机组装 / OC 创作（最早元老，从第一代到第七代全程参与） |
| **尹弘泰**（3D 技术骨干） | 3D 渲染 / RK 芯片适配（已实现 30+ 物体渲染和光追） |
| **宋宸宇**（建模/测试） | 外壳建模 / 测试 / 联动硬件（智能小车 / 机械臂） |
| **胡克岩**（视频/后期） | 宣传视频脚本 / 拍摄 / 剪辑 / Seethrough 补缺 |

---

## 未来

这门课结项了，但并不意味着我们数智方舟走到了终点。

**今天于我们而言，是新的起点。**

<div align="center">
<img src="images/slide_26.jpg" width="600" alt="未来展望">
</div>

我们将从一个 IP 走向**多个 IP**，从一个世界走向**更多的世界**。

我们刚刚成功部署了**双足机器人的 sim2real**——基于手搓等身机械臂灵巧手的经验，我们真切希望：

**未来，每个人都能与自己喜欢的角色在现实中相逢。**

<div align="center">
<img src="images/slide_28.jpg" width="600" alt="结尾">
</div>

---

<div align="center">

## *"你是万千星辰中的一颗，于我而言却是整个世界"*

</div>

---

| | |
|:---|:---|
| 负责人 | 李平安 |
| 邮箱 | 2198823120@qq.com |
| 公司 | 启舟智远济南科技有限公司 |

---

> ⚠️ **版权声明**：本项目经指导老师同意，GitHub 仓库仅作为产品展示门户，**不包含任何源代码**，以保护知识产权及商业守则。游戏角色素材版权归原版权方所有，仅用于个人学习研究。
