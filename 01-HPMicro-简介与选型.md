## 01-HPMicro 简介与选型

### 了解 HPMicro

**HPMicro（先楫半导体）** 是一家专注于高性能 MCU 与实时控制芯片的国产半导体厂商，其产品主要面向工业控制、机器人、电机驱动与高实时性嵌入式应用场景。

HPMicro 当前产品线的一个显著特点是：

* **高主频**
* **丰富的外设资源**
* **强调实时性与系统集成能力**

在工程机器人等复杂控制系统中，HPM 系列芯片在外设数量与性能上，相比传统竞赛中常用的 STM32F4 系列，具备明显优势。

---

### 官方资料来源

HPMicro 的官方网站提供了目前**最权威、更新最快**的芯片与开发资料，是进行选型、开发和问题排查时的首选信息来源。

官方主要资料入口如下：

* **芯片相关资料**
  [https://www.hpmicro.com/design-resources/chip-information](https://www.hpmicro.com/design-resources/chip-information)
  用于查看各系列芯片的规格、外设资源、数据手册与参考设计。

* **软件与开发资源**
  [https://www.hpmicro.com/design-resources/development-software](https://www.hpmicro.com/design-resources/development-software)
  包含 SDK、开发工具、示例工程及配套软件。

在实际开发中，**优先参考官方文档与示例**，可以显著减少由于资料过时或理解偏差带来的问题。

---

### 获取官方与社区资料（生态现状说明）

目前，HPMicro 的整体生态和资料完善度仍不及 STM32 等成熟平台。
在实际开发过程中，**主要参考来源仍以官方文档与官方社区为主**。
下面对当前可用的官方与社区资料做一个集中整理，方便查阅。

---

* **HPMicro 知识库**
  [https://kb.hpmicro.com/](https://kb.hpmicro.com/)

  官方维护的技术文档集合，内容涵盖各类外设与组件的使用指南、注意事项，以及部分软硬件相关的经验总结与技术杂谈。
  适合在具体开发、调试或遇到问题时进行针对性查阅。

---

* **先楫半导体官网**
  [https://www.hpmicro.com/](https://www.hpmicro.com/)

  HPMicro 官方网站，用于芯片选型、下载数据手册、参考手册、用户手册以及硬件设计参考文档等。
  是进行芯片选型和查阅权威资料时的首选入口。

---

* **HPM SDK 文档**
  [https://hpm-sdk.readthedocs.io/zh-cn/latest/](https://hpm-sdk.readthedocs.io/zh-cn/latest/)

  HPM SDK 的官方文档站点，包含 SDK 使用说明以及官方 EKV 验证板的相关教程。
  非常适合初次上手 HPM 平台、运行示例工程和理解 SDK 工程结构时参考。

---

* **先楫半导体 HPMicro（B 站官方账号）**
  [https://space.bilibili.com/1306310554](https://space.bilibili.com/1306310554)

  官方在 B 站发布的账号，内容覆盖芯片介绍、平台讲解及部分演示视频，整体偏介绍与科普性质。
  适合理解产品线与平台方向，但不作为系统学习的主要资料来源。

---

* **HPM-FAE（官方技术支持账号）**
  [https://space.bilibili.com/592932589](https://space.bilibili.com/592932589)

  由官方技术支持人员发布的视频教程，主要介绍部分开发流程与功能模块。
  需要注意：由于 HPM 的软硬件更新节奏较快，部分视频内容可能存在版本差异或已不完全适用。

---

此外，B 站上也有少量个人开发者分享的 HPM 使用经验与教程，但整体数量较少，内容相对零散，建议仅作为补充参考，而不作为主要学习来源。
---

### 开发所需软硬件资料下载建议

HPM 的开发资料主要集中在以下页面：
[https://www.hpmicro.com/design-resources/development-software](https://www.hpmicro.com/design-resources/development-software)

在实际工程中，**并不需要下载所有内容**。

#### 推荐方案一（最常用）

下载 **先楫系列资料包**：
[https://www.hpmicro.com/design-resources/development-software/11](https://www.hpmicro.com/design-resources/development-software/11)

该资料包通常包含：

* 各系列芯片的文档
* HPM SDK
* 示例工程与配套说明

适合同时进行软硬件开发或初次系统性了解 HPM 平台的开发者。

---

#### 推荐方案二（仅进行软件开发）

如果你：

* 已经明确芯片型号
* 仅进行软件开发或代码验证

可以只下载 **HPM SDK**：
[https://www.hpmicro.com/design-resources/development-software/5](https://www.hpmicro.com/design-resources/development-software/5)

这样可以显著减少下载体积和本地存储占用。

---

### 其他官方工具说明（按需使用）

在上述页面中，还可以看到一些官方提供的辅助工具，例如：

* HPM Pinmux Tool
* HPM Monitor Studio
* 其他配置或调试相关工具

这些工具并非所有项目都会用到，部分工具笔者在实际工程中也未使用。
是否使用可根据项目复杂度与个人开发习惯自行评估。

---

### 小结

在使用 HPMicro 平台进行工程开发时，建议遵循以下原则：

* **优先官方资料**，避免依赖过时或未经验证的第三方内容
* **按需下载资料**，不必一次性获取全部资源
* 在开发初期，充分利用 SDK 示例与官方文档建立正确的工程认知

在下一章节中，将结合具体开发环境，介绍 HPM 的实际工程配置流程。

