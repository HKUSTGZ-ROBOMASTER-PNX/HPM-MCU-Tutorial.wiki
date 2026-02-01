## 02 配置 HPM 开发环境

### 硬件获取

如果你此前从未使用过基于 HPM 芯片的开发板，**强烈建议先从官方验证板开始**。

推荐的方式是：

* 先采购 **官方 EVK 验证板**，如 HPM5300 系列或 HPM5E00 系列开发板
* 或选择部分第三方开发板（例如野火等厂商）
* 在验证板上完成**最基本的程序下载与运行验证**

这样可以在早期快速排除：

* 环境配置问题
* 调试器或驱动问题
* 板级硬件问题

在完成前期验证后，**真正上车使用时**，考虑到成本与结构适配，建议：

* 自研控制板
* 或直接参考 RoboMaster 论坛中的开源方案（如首都师范大学开源设计）

本教程中，部分示例将基于：

* HPM5300EVK 开发板
* HPM5E00EVK 开发板

同时也推荐 **HPM5361ICB** 这款芯片：

* 硬件设计相对简单
* 成本可控
* 片上资源非常丰富
* 在工程机器人应用中，完全可以对标甚至超出 STM32H7 系列

---

### 开发环境搭建

<img width="602" height="244" alt="image" src="https://github.com/user-attachments/assets/15a7c43c-c983-47ed-9e3d-1b2292d0be70" />

首先，下载 **01-HPMicro 简介与选型** 中提到的 SDK 资料，并完成基础环境安装。

#### SDK 与环境包说明

下载完成后，需要安装以下路径下的驱动与工具：

```
sdk_env_(版本号)\tools
```

本教程以 **HPM SDK v1.11** 作为示例说明。
需要注意的是，先楫半导体通常 **每半年左右会更新一次 SDK**，并修复不少问题，因此**强烈建议使用官网提供的较新版本**。

⚠️ 注意事项（非常重要）

* **仅下载 GitHub Release 中的 SDK 本体是不够的**
* 至少需要下载 **SDK 环境包**（包含后续会用到的官方代码生成 GUI 工具）
* 或者直接下载完整的 **先楫系列资料包**

---

### 开发工具安装顺序说明

在开始之前，这里默认你已经安装好了一些常用的开发工具，例如：

* Git
* STM32CubeMX
* 其他基础嵌入式开发环境

HPM 官方提供了两种主要的开发方式：

* 使用 **GNU GCC 工具链**
* 使用 **Segger Embedded Studio（SES）**

本教程**统一采用第二种方式**，原因很简单：

* 配置流程更简单
* 使用体验更好
* 对工程开发而言完全足够
* 没有必要在早期投入精力折腾 GCC 工具链

---

### 安装 Segger Embedded Studio（SES）

下载地址：
[https://www.segger.com/downloads/embedded-studio/](https://www.segger.com/downloads/embedded-studio/)

<img width="589" height="229" alt="image" src="https://github.com/user-attachments/assets/5973c541-5b81-48e7-93fc-0826f21c129e" />

安装过程：

* 直接按默认选项安装即可
* 版本选择最新版本即可
* 对版本号没有特殊要求（目前没有出现版本兼容问题）

---

### 安装 Ozone

Ozone 用于高级调试与图形化分析。
这里不展开详细说明，选择相对较新的版本即可
* 版本过旧可能无法识别先楫的芯片型号

---

### 安装 J-Link 驱动

下载地址：
[https://www.segger.com/downloads/jlink/](https://www.segger.com/downloads/jlink/)

注意事项：

* J-Link 驱动版本**不能过旧**
* 需要支持 RISC-V 架构
* 使用 J-Link 调试器时，**硬件版本需为 V11 或以上**

根据实际使用经验：

* J-Link 驱动版本 **≥ V7** 才能识别 HPM53 系列（如 v7.98）
* J-Link 驱动版本 **≥ V8** 才能识别 HPM5E 系列（如 v8.32）

由于先楫仍在持续推出新芯片，请以**实际可用版本为准**。

<img width="1280" height="576" alt="image" src="https://github.com/user-attachments/assets/39950755-ae15-47b2-b688-7e276ef6716b" />

安装 J-Link 驱动时，安装程序会检测系统中已安装的相关软件（如 SES、Keil、Ozone），并询问是否同步更新其使用的 J-Link 组件。

* **全部勾选即可**
* 这也是为什么建议 **最后一步再安装 J-Link 驱动**

网络上没有找到合适的图片，如果你有安装keil，Ozone之类的软件会在这里出现选项，勾选更新就好了。
<img width="795" height="427" alt="image" src="https://github.com/user-attachments/assets/3f0eb607-5cbc-4d91-b5f9-68a86068f2f4" />

---

### 硬件连接注意事项

HPM 芯片对上电顺序存在一定要求。

如果是自研开发板，且 **未对供电与调试接口进行隔离**，建议遵循以下顺序：

1. 先给板子提供 5V 供电（准确的说是给芯片的VIO，V_SOC等主要电源域供电，要求供电引脚要先于其他引脚供电）
2. 再连接调试器

否则可能会出现芯片无法正常启动的问题。

如果使用的是官方的EKC开发板，一般会有板上的ft2232，只需要连接特定的type C口就可以debug。EKV的使用方法有官方提供的教程，这里就不展开了。

---

### 使用 Segger Embedded Studio（SES）

完成上述步骤后，即可打开工程并尝试下载程序。

如果你是 PnX 队员：

* 可以直接从 GitHub 克隆 25 赛季工程机器人代码

```
git clone https://github.com/HKUSTGZ-ROBOMASTER-PNX/RM25_Engineer/tree/final
```

以 `.emProject` 结尾的文件即为 SES 工程文件。
打开后，你应当可以看到 SES 的工程界面。

<img width="1280" height="696" alt="image" src="https://github.com/user-attachments/assets/281b776d-cb69-49a5-9e50-370086461a4f" />

或者，你也可以打开"\SDK\sdk_env_v1.11.0\start_gui.exe"，随便生成一个例程，然后点击打开IDE（SES）。后面会具体介绍这个代码生成工具的用法。
也可以参考官方FAE：
【Level 1 Lesson---基础外设】 https://www.bilibili.com/video/BV1Lx4y1Q7WE/?share_source=copy_web&vd_source=2e8d044fced6ea1b4b3c29b2c67bdc12
<img width="1022" height="745" alt="image" src="https://github.com/user-attachments/assets/970e8c3d-9c07-49c0-8af7-ee3946075d13" />

---

### Build（编译）

点击右上角的编译按钮即可进行构建。

<img width="395" height="344" alt="image" src="https://github.com/user-attachments/assets/c3b0c799-8e14-4908-bf6b-bfc405c98d10" />

需要注意：

* 编译按钮在打开工程文件后才会显示
* 也可以通过顶部菜单栏进行：

  * 编译
  * 清除编译
  * Debug 等操作
<img width="726" height="452" alt="image" src="https://github.com/user-attachments/assets/78580a85-c098-4690-89de-97f4632643be" />

---

### Debug（调试）

SES 提供了类似 Keil 的基础调试功能：

* 实时查看全局变量
* 非实时查看寄存器与内存地址

配置步骤：

1. 右键左侧工程（solution）
<img width="801" height="410" alt="image" src="https://github.com/user-attachments/assets/c967e4ad-f347-46e6-aa01-acfa7b9ed01b" />

2. 进入 **Options**
3. 选择 **Debug** 选项卡
<img width="1181" height="642" alt="image" src="https://github.com/user-attachments/assets/487c8d78-ef90-49a7-90d0-f40948be8568" />

4. 选择调试器类型（以 J-Link 为例）
<img width="1203" height="895" alt="image" src="https://github.com/user-attachments/assets/5614cb28-e4c5-466e-af72-89062203fa2d" />


在 J-Link 选项中：

* 选择正确的 USB 设备
* 设置调试协议与频率
* 一般保持默认配置即可

完成后点击 **OK** 保存设置。

⚠️ Debug 前请再次确认：

* 芯片供电正常
* 调试器连线正确
* JTAG 接线较多，容易接错

完成检查后，点击右上角调试按钮即可下载并进入调试。

---

### Debug + Ozone（推荐）

如果需要更高级的调试功能（如波形、时间轴分析等）：

* 在 SES 中按 **ALT + F5**
* 可直接启动 Ozone
* 并自动完成调试配置

这一点非常方便。
<img width="1280" height="696" alt="image" src="https://github.com/user-attachments/assets/5377f0d1-30a9-4452-9fa3-326070604f4f" />
---

### 官方 SDK 的基本结构说明

HPM 官方 SDK 已基本覆盖软件开发所需的全部内容。
具体使用可参考官方文档：
[https://hpm-sdk.readthedocs.io/zh-cn/latest/](https://hpm-sdk.readthedocs.io/zh-cn/latest/)

<img width="775" height="380" alt="image" src="https://github.com/user-attachments/assets/12d38bb7-e963-46d7-9dc3-b4983d63e435" />

以完整资料包为例，路径结构通常如下：

```
SDK\sdk_env_v1.10.0
```

其中：

* `hpm_sdk`
  主要的驱动库与组件代码
* `tools`
  包含调试与辅助工具

  * `FTDI_InstallDriver.exe`：使用官方 EKV 板载调试器时所需驱动
  * `start_gui.exe`：官方工程生成工具

在开始自定义工程前，**强烈建议先运行几个官方例程**，以确认环境和硬件均工作正常。
运行start_gui.exe，点击左上角的使用手册或在线资源即可查看相关使用手册。
<img width="1280" height="900" alt="image" src="https://github.com/user-attachments/assets/9d52145b-3792-4bfa-8c8b-5773044f8164" />

---

### 配置自定义工程（推荐流程）

官方推荐的 SDK 使用方式如下：

1. **不要直接修改官方 SDK**
2. 新建独立工作目录，本地化 SDK 进行开发
3. 基于接近需求的官方例程二次开发
4. 使用 `start_gui` 生成工程
5. 使用 CMake 管理工程配置

官方文档对这部分说明相对简略，后续章节会详细展开。
<img width="2278" height="630" alt="whiteboard_exported_image (1)" src="https://github.com/user-attachments/assets/189cc9bd-9e36-4ac7-a6e3-cae1f5562b43" />

---

#### 1. 配置 board 文件

官方 board 文件路径：

```
HPM\SDK\sdk_env_v1.10.0\hpm_sdk\boards
```

<img width="623" height="461" alt="image" src="https://github.com/user-attachments/assets/e461328c-fc44-49c9-ae4a-09a552698015" />

`board.c/h` 和 `pinmux.c/h` 中：

* 定义了官方 EKV 板的外设配置
* 包含 SOC 与引脚相关的宏与初始化代码

如果使用自定义开发板，笔者个人**不推荐直接修改官方 board 文件**。
更推荐的方式是：

* 仅复制对应芯片的 board 文件
* 在工程中自行完成引脚与外设初始化

这里需选择对应芯片的board文件，直接复制到自定义路径下新建的board文件夹内
<img width="778" height="281" alt="image" src="https://github.com/user-attachments/assets/ba57fd74-a1a2-4331-8c77-397c42b9b97c" />
---

#### 2. 配置 application

在自定义路径下新建 `app` 文件夹。

从官方 SDK 示例路径中：

```
HPM\SDK\sdk_env_v1.11.0\hpm_sdk\samples
```

选择一个接近需求的例程（或 hello world），将整个文件夹复制到 `app` 目录下。

如果你只维护单一工程，也可以直接与 `board` 目录同级放置。

关键在于：

* board 目录中有 CMake 文件
* sample 目录中也有 CMake 文件
* 官方 GUI 能识别即可

---

#### 3. 修改 CMakeLists.txt

打开复制后的示例工程中的 `CMakeLists.txt`（注意是你复制的application文件夹下的CMakeLists）。
<img width="778" height="436" alt="image" src="https://github.com/user-attachments/assets/0026fd94-bfdc-401f-8f62-f8acf6e77d59" />

<img width="589" height="389" alt="image" src="https://github.com/user-attachments/assets/2bc43a36-3104-4352-bf46-110a0bd6ee31" />

该文件用于：

* 描述SES工程配置
* 添加源文件与头文件
* 设置编译选项
* 添加组件与中间件

例如：

* 若需要使用 FreeRTOS
* 可参考 FreeRTOS 示例工程中的 CMake 配置
* 复制相关配置代码到当前工程

---

#### 4. 生成工程并本地化

打开：

```
start_gui.exe
```

在 GUI 中：

* 勾选使用自定义 board 路径
* 勾选使用自定义 application 路径
* 选择前两步中配置的目录

如果配置正确：

* 下拉框中可看到自定义 board 与 app

<img width="1004" height="188" alt="image" src="https://github.com/user-attachments/assets/df0bf9c5-4d0e-4691-87bc-ba547531fa21" />
这里显示的是你自定义路径下的board文件夹和application文件夹的名称，可以根据需要自行修改文件夹名称。代码生成工具应该是通过两个CMake文件所在的路径识别的。
点击生成工程后，打开 IDE 测试是否可以正常编译。
<img width="1026" height="752" alt="image" src="https://github.com/user-attachments/assets/476faaa7-6ef2-40ce-b28d-0bab4e7062a9" />

随后退出 SES，在 GUI 中点击 **本地化**。

<img width="1026" height="752" alt="image" src="https://github.com/user-attachments/assets/ff31d29e-bfe1-47a8-99be-072770ce6044" />

本地化后：

* 自定义路径下会生成完整 SDK 副本
* 后续开发不再依赖官方原始 SDK

如果后续添加 middleware 或组件：

* 修改 CMake 文件
* 重新使用 GUI 生成工程即可

---

### 外设与组件开发（经验向）

在实际开发中：

* 几乎所有功能都能在 SDK 示例中找到对应例程
* 优先参考官方文档与示例代码

推荐流程：

1. 在 GUI 中选择芯片
2. 选择所需功能示例
3. 生成代码
4. 使用 SES 打开查看并参考例程中的代码

不推荐直接修改示例工程，而是：

* 在本地化工程中参考其配置方式进行实现

SDK 中也提供了多种组件与中间件：

* FreeRTOS
* ThreadX
* CherryUSB 等

使用方式一致：

* 复制组件到本地工程
* 参考示例的 CMake 配置
* 重新生成工程

---

### 参考资料

* [https://hpm-sdk.readthedocs.io/zh-cn/latest/](https://hpm-sdk.readthedocs.io/zh-cn/latest/)
* [https://www.bilibili.com/video/BV1TauAzhEUK](https://www.bilibili.com/video/BV1TauAzhEUK)
* [[https://kb.hpmicro.com/2024/10/08/如何快速创建用户自定义board和app工程/](https://kb.hpmicro.com/2024/10/08/%E5%A6%82%E4%BD%95%E5%BF%AB%E9%80%9F%E5%88%9B%E5%BB%BA%E7%94%A8%E6%88%B7%E8%87%AA%E5%AE%9A%E4%B9%89board%E5%92%8Capp%E5%B7%A5%E7%A8%8B/)](https://kb.hpmicro.com/2024/10/08/如何快速创建用户自定义board和app工程/)
* [[https://kb.hpmicro.com/2024/07/10/hpm杂谈你想要了解的先楫hpm_sdk开发都在这里系列-一-2/](https://kb.hpmicro.com/2024/07/10/hpm%E6%9D%82%E8%B0%88%E4%BD%A0%E6%83%B3%E8%A6%81%E4%BA%86%E8%A7%A3%E7%9A%84%E5%85%88%E6%A5%ABhpm_sdk%E5%BC%80%E5%8F%91%E9%83%BD%E5%9C%A8%E8%BF%99%E9%87%8C%E7%B3%BB%E5%88%97-%E4%B8%80-2/)](https://kb.hpmicro.com/2024/07/10/hpm杂谈你想要了解的先楫hpm_sdk开发都在这里系列-一-2/)
* [https://hpm-sdk.readthedocs.io/en/v1.6.0/docs/cmake_intro.html](https://hpm-sdk.readthedocs.io/en/v1.6.0/docs/cmake_intro.html)