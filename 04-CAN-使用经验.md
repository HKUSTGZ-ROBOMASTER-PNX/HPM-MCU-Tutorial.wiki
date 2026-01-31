### 04 CAN 使用经验

本节以 **HPM5361** 为例，代码主要来自 `[bsp_can.c / bsp_can.h](https://github.com/HKUSTGZ-ROBOMASTER-PNX/-MCU-/blob/main/example_code/bsp_can.c)`。整体流程可以概括为四步：

1  配置 CAN 引脚复用
2  分配并绑定 MCAN Message Buffer 内存（关键）
3  初始化与配置（波特率、模式、滤波器等）
4  收发策略选择（中断回调 或 定期读取 FIFO）

---

### 1  硬件引脚配置

HPM 的外设引脚复用配置非常直接，本质上就是给对应 PAD 写入功能复用寄存器。以 HPM5361 的 4 路 MCAN 为例，示例代码如下：

```c
HPM_IOC->PAD[IOC_PAD_PA01].FUNC_CTL = IOC_PA01_FUNC_CTL_MCAN0_RXD;
HPM_IOC->PAD[IOC_PAD_PA00].FUNC_CTL = IOC_PA00_FUNC_CTL_MCAN0_TXD;

HPM_IOC->PAD[IOC_PAD_PA20].FUNC_CTL = IOC_PA20_FUNC_CTL_MCAN1_RXD;
HPM_IOC->PAD[IOC_PAD_PA21].FUNC_CTL = IOC_PA21_FUNC_CTL_MCAN1_TXD;

HPM_IOC->PAD[IOC_PAD_PA24].FUNC_CTL = IOC_PA24_FUNC_CTL_MCAN2_TXD;
HPM_IOC->PAD[IOC_PAD_PA25].FUNC_CTL = IOC_PA25_FUNC_CTL_MCAN2_RXD;

HPM_IOC->PAD[IOC_PAD_PA14].FUNC_CTL = IOC_PA14_FUNC_CTL_MCAN3_RXD;
HPM_IOC->PAD[IOC_PAD_PA15].FUNC_CTL = IOC_PA15_FUNC_CTL_MCAN3_TXD;
```

工程建议：把引脚配置集中写在 `board_init_can_pins()` 之类的函数里，避免散落在各处导致后期难维护。

---

### 2  分配 MCAN Message Buffer 内存（必须做）

在初始化 CAN 之前，需要为每个 MCAN 通道**手动分配一块消息缓冲区内存**，用于 Filter、RX FIFO、TX FIFO、Message RAM 等配置数据。

缺少这一步，`mcan_init()` 很可能直接失败。

注意两点：

* Message Buffer 必须放在 **AHB RAM**（否则可能无法工作）
* Buffer 大小可以自行调整，示例中默认按官方方式配置，**640 字节级别对 RM 场景非常够用**

示例代码（与官方例程一致的写法）：

```c
/***********************************************************************************************************************
 *
 *  Variables
 *
 *  NOTE:
 *  1. The MCAN Message Buffer Must be placed at AHB RAM, otherwise, it won't work
 *  2. The `MCAN_MSG_BUF_SIZE_IN_WORDS` is the default Message Buffer Size, the size can be smaller or larger depends on
 *     the users' application model, once changing the default buffer size, the software must take care of the
 *     ram_config and adjust the default allocation of the filter, etc.
 *
 **********************************************************************************************************************/
#if defined(MCAN_SOC_MSG_BUF_IN_AHB_RAM) && (MCAN_SOC_MSG_BUF_IN_AHB_RAM == 1)
#if defined(HPM_MCAN0)
ATTR_PLACE_AT(".ahb_sram")
uint32_t mcan0_msg_buf[MCAN_MSG_BUF_SIZE_IN_WORDS];
#endif
#if defined(HPM_MCAN1)
ATTR_PLACE_AT(".ahb_sram")
uint32_t mcan1_msg_buf[MCAN_MSG_BUF_SIZE_IN_WORDS];
#endif
#if defined(HPM_MCAN2)
ATTR_PLACE_AT(".ahb_sram")
uint32_t mcan2_msg_buf[MCAN_MSG_BUF_SIZE_IN_WORDS];
#endif
#if defined(HPM_MCAN3)
ATTR_PLACE_AT(".ahb_sram")
uint32_t mcan3_msg_buf[MCAN_MSG_BUF_SIZE_IN_WORDS];
#endif
#endif
```

然后把每路 CAN 的 base、IRQ、RAM 地址等信息统一组织起来：

```c
static can_info_t s_can_info[] = {
#if defined(HPM_MCAN0)
    {
        .can_base = HPM_MCAN0,
        .irq_num = IRQn_MCAN0,
#if defined(MCAN_SOC_MSG_BUF_IN_AHB_RAM) && (MCAN_SOC_MSG_BUF_IN_AHB_RAM == 1)
        .ram_base = (uint32_t)&mcan0_msg_buf,
        .ram_size = sizeof(mcan0_msg_buf),
#endif
    },
#endif
#if defined(HPM_MCAN1)
    {
        .can_base = HPM_MCAN1,
        .irq_num = IRQn_MCAN1,
#if defined(MCAN_SOC_MSG_BUF_IN_AHB_RAM) && (MCAN_SOC_MSG_BUF_IN_AHB_RAM == 1)
        .ram_base = (uint32_t)&mcan1_msg_buf,
        .ram_size = sizeof(mcan1_msg_buf),
#endif
    },
#endif
#if defined(HPM_MCAN2)
    {
        .can_base = HPM_MCAN2,
        .irq_num = IRQn_MCAN2,
#if defined(MCAN_SOC_MSG_BUF_IN_AHB_RAM) && (MCAN_SOC_MSG_BUF_IN_AHB_RAM == 1)
        .ram_base = (uint32_t)&mcan2_msg_buf,
        .ram_size = sizeof(mcan2_msg_buf),
#endif
    },
#endif
#if defined(HPM_MCAN3)
    {
        .can_base = HPM_MCAN3,
        .irq_num = IRQn_MCAN3,
#if defined(MCAN_SOC_MSG_BUF_IN_AHB_RAM) && (MCAN_SOC_MSG_BUF_IN_AHB_RAM == 1)
        .ram_base = (uint32_t)&mcan3_msg_buf,
        .ram_size = sizeof(mcan3_msg_buf),
#endif
    },
#endif
};
```

初始化时需要把 Message Buffer Attribute 先写进去，再执行 `mcan_init()`：

```c
for (uint32_t i = 0; i < ARRAY_SIZE(s_can_info); i++) {
    can_info_t *info = &s_can_info[i];
    board_init_can(info->can_base);
    info->clock_freq = board_init_can_clock(info->can_base);

#if defined(MCAN_SOC_MSG_BUF_IN_AHB_RAM) && (MCAN_SOC_MSG_BUF_IN_AHB_RAM == 1)
    mcan_msg_buf_attr_t attr = {info->ram_base, info->ram_size};
    status = mcan_set_msg_buf_attr(info->can_base, &attr);
    if (status != status_success) {
        printf("Error was detected during setting message buffer attribute, please check the arguments\n");
        return;
    }
#endif

    mcan_config_t can_config;
    mcan_get_default_config(info->can_base, &can_config);
    can_config.baudrate = 1000000; /* 1Mbps */
    can_config.mode = mcan_mode_normal;

    uint32_t can_src_clk_freq = board_init_can_clock(info->can_base);
    status = mcan_init(info->can_base, &can_config, can_src_clk_freq);
    if (status != status_success) {
        printf("CAN initialization failed, error code: %d\n", status);
        return;
    }
}
```

---

### 3  CAN 配置要点

完成 RAM 绑定后之后，CAN 的常见配置（波特率、模式）非常简单，SDK 会内部完成时钟参数计算。

示例（RM 场景常用 1 Mbps，普通模式）：

```c
mcan_config_t can_config;
mcan_get_default_config(info->can_base, &can_config);

can_config.baudrate = 1000000; /* 1Mbps */
can_config.mode = mcan_mode_normal;

uint32_t can_src_clk_freq = board_init_can_clock(info->can_base);
status = mcan_init(info->can_base, &can_config, can_src_clk_freq);
if (status != status_success) {
    printf("CAN initialization failed, error code: %d\n", status);
    return;
}
```

模式枚举如下：

```c
typedef enum mcan_node_mode_enum {
    mcan_mode_normal = 0,
    mcan_mode_loopback_internal = 1,
    mcan_mode_loopback_external = 2,
    mcan_mode_listen_only = 3,
} mcan_node_mode_t;
```

想启用更丰富功能（时间戳、FD CAN、扩展帧等），直接查看 `struct mcan_config_struct` 的成员并参考官方例程即可。

#### 滤波器配置示例（重点）

```c
mcan_filter_elem_t can3_filters[4];

// Filter 0: 0x11 ~ 0x18
can3_filters[0].filter_type = MCAN_FILTER_TYPE_RANGE_FILTER;
can3_filters[0].filter_config = MCAN_FILTER_ELEM_CFG_STORE_IN_RX_FIFO1_IF_MATCH;
can3_filters[0].can_id_type = MCAN_CAN_ID_TYPE_STANDARD;
can3_filters[0].start_id = 0x11;
can3_filters[0].end_id   = 0x18;

// Filter 1: 0xB0 ~ 0xB8
can3_filters[1].filter_type = MCAN_FILTER_TYPE_RANGE_FILTER;
can3_filters[1].filter_config = MCAN_FILTER_ELEM_CFG_STORE_IN_RX_FIFO1_IF_MATCH;
can3_filters[1].can_id_type = MCAN_CAN_ID_TYPE_STANDARD;
can3_filters[1].start_id = 0xB0;
can3_filters[1].end_id   = 0xB8;

// Filter 2: 0x201 ~ 0x208
can3_filters[2].filter_type = MCAN_FILTER_TYPE_RANGE_FILTER;
can3_filters[2].filter_config = MCAN_FILTER_ELEM_CFG_STORE_IN_RX_FIFO1_IF_MATCH;
can3_filters[2].can_id_type = MCAN_CAN_ID_TYPE_STANDARD;
can3_filters[2].start_id = 0x201;
can3_filters[2].end_id   = 0x208;

can_config.all_filters_config.ext_id_filter_list.mcan_filter_elem_count = 0;

can_config.all_filters_config.std_id_filter_list.filter_elem_list = &can3_filters[0];
can_config.all_filters_config.std_id_filter_list.mcan_filter_elem_count = 3;

can_config.all_filters_config.global_filter_config.accept_non_matching_std_frame_option =
    MCAN_ACCEPT_NON_MATCHING_FRAME_OPTION_IN_RXFIFO1;
can_config.all_filters_config.global_filter_config.accept_non_matching_ext_frame_option =
    MCAN_ACCEPT_NON_MATCHING_FRAME_OPTION_IN_RXFIFO1;

can_config.all_filters_config.global_filter_config.reject_remote_std_frame = true;
can_config.all_filters_config.global_filter_config.reject_remote_ext_frame = true;
```

滤波器类型如下：

```c
#define MCAN_FILTER_TYPE_RANGE_FILTER (0U)
#define MCAN_FILTER_TYPE_SPECIFIED_ID_FILTER (1U)
#define MCAN_FILTER_TYPE_CLASSIC_FILTER (2U)
#define MCAN_FILTER_TYPE_FILTER_DISABLED (3U)
#define MCAN_FILTER_TYPE_DUAL_ID_EXT_FILTER_IGNORE_MASK
```

工程体感上，HPM SDK 的滤波器配置确实比 STM32 HAL 更直观，尤其在“范围 ID”这种 RM 常见模式下，配置成本很低。

---

### 4  CAN 发送

SDK 已提供常用发送接口：

* `mcan_transmit_via_txfifo_nonblocking()`
* `mcan_transmit_blocking()`

这里提供一个笔者自己封装的参考。

```c
void CAN_Transmit(enum CAN_Instance can, uint32_t Id, uint8_t *msg, uint16_t len)
{
    MCAN_Type *ptr = HPM_MCAN0;
    switch (can) {
    case CAN0: break;
    case CAN1: ptr = HPM_MCAN1; break;
    case CAN2: ptr = HPM_MCAN2; break;
    case CAN3: ptr = HPM_MCAN3; break;
    }

    if (mcan_is_txfifo_full(ptr)) {
        return; // 发送 FIFO 满，直接返回（可考虑后续做丢弃策略或覆盖策略）
    }

    mcan_tx_frame_t tx_buf;
    memset(&tx_buf, 0, sizeof(tx_buf));

    uint32_t put_index = mcan_get_txfifo_put_index(ptr);

    tx_buf.std_id = Id;
    tx_buf.dlc = len;
    memcpy(tx_buf.data_8, msg, len);

    mcan_transmit_via_txfifo_nonblocking(ptr, &tx_buf, &put_index);
}
```
---

### 5  中断接收 与 定期读取 FIFO

#### 常见做法的问题点

在很多开源代码中，CAN 接收流程常见为：

CAN 中断回调 → if else 按 ID 分类 → 调用处理函数

这种方式的问题在于：

* CAN 报文密度高时，中断触发频繁
* ISR 中做大量分类和逻辑处理会拉长中断占用时间（代码看起来也很繁琐）
* 可能影响更高优先级的任务调度与系统实时性
* 多通道多电机时，代码可维护性变差

对于资源受限的老平台，这可能是一种无奈选择。但在 HPM5361 或 STM32H7 这类资源更充足的平台上，对于多电机的场景，受到我们队伍一位顾问学长的启发，可以采用另一种CAN接收模式：任务定期直接读取FIFO。

#### 任务周期读取 FIFO 的思路

关键点有两个：

* 跳过中断回调逻辑，不在 ISR 中做分类
* 使用周期任务按固定频率批量读取 FIFO
  只要任务频率与电机反馈频率匹配，RM 场景通常完全够用
仿照SDK函数扩写一个多帧接收函数，并将相关功能简单封装：

```c
hpm_stat_t mcan_read_rxfifo_mutiframe(MCAN_Type *ptr,
                                     uint32_t fifo_index,
                                     mcan_rx_message_t *rx_frame,
                                     uint8_t frame_num,
                                     uint8_t *received_num)
{
    hpm_stat_t status = status_invalid_argument;

    do {
        if ((ptr == NULL) || (rx_frame == NULL)) {
            break;
        }

        uint32_t base_addr;
        uint32_t elem_index;
        uint32_t elem_size;
        uint32_t elem_size_option;

        if (fifo_index == 0) {
            uint32_t rxf0s = ptr->RXF0S;
            if (MCAN_RXF0S_F0FL_GET(rxf0s) == 0) {
                status = status_mcan_rxfifo_empty;
                break;
            }
            base_addr = mcan_get_rxfifo0_base(ptr);
            elem_size_option = MCAN_RXESC_F0DS_GET(ptr->RXESC);
            elem_index = MCAN_RXF0S_F0GI_GET(rxf0s);
        } else {
            uint32_t rxf1s = ptr->RXF1S;
            if (MCAN_RXF1S_F1FL_GET(rxf1s) == 0) {
                status = status_mcan_rxfifo_empty;
                break;
            }
            base_addr = mcan_get_rxfifo1_base(ptr);
            elem_size_option = MCAN_RXESC_F1DS_GET(ptr->RXESC);
            elem_index = MCAN_RXF1S_F1GI_GET(rxf1s);
        }

        if (elem_size_option < 5U) {
            elem_size = 8U + 4U * elem_size_option;
        } else {
            elem_size = 32U + (elem_size_option - 5U) * 16U;
        }
        elem_size += MCAN_MESSAGE_HEADER_SIZE_IN_BYTES;

        uint32_t elem_addr = base_addr + elem_size * elem_index;
        uint32_t *msg_hdr  = (uint32_t *) elem_addr;
        uint32_t *msg_data = msg_hdr + 2;

        uint32_t *rx_frame_u32 = (uint32_t *) (&rx_frame[*received_num]);
        rx_frame_u32[0] = msg_hdr[0];
        rx_frame_u32[1] = msg_hdr[1];

        uint8_t msg_size_words = (mcan_get_message_size_from_dlc(rx_frame[(*received_num)].dlc) + 3) / 4;
        for (uint32_t i = 0; i < msg_size_words; i++) {
            rx_frame[(*received_num)].data_32[i] = msg_data[i];
        }

        if (fifo_index == 0) {
            ptr->RXF0A = elem_index;
        } else {
            ptr->RXF1A = elem_index;
        }

        (*received_num)++;
        status = status_success;

    } while ((*received_num) < frame_num);

    return status;
}
```

再做一个按 CAN 实例选择外设基地址的封装：

```c
void CAN_Receive(enum CAN_Instance can,
                 uint32_t fifo_index,
                 mcan_rx_message_t *rx_frame,
                 uint8_t frame_num,
                 uint8_t *received_num)
{
    MCAN_Type *ptr = HPM_MCAN0;
    switch (can) {
    case CAN0: break;
    case CAN1: ptr = HPM_MCAN1; break;
    case CAN2: ptr = HPM_MCAN2; break;
    case CAN3: ptr = HPM_MCAN3; break;
    }
    mcan_read_rxfifo_mutiframe(ptr, fifo_index, rx_frame, frame_num, received_num);
}
```

可以通过一个 `CAN_Manager` 类来实现统一读取：

* 每路 CAN 的 FIFO0 FIFO1 各自有一个缓冲区
* 每次周期任务清空计数并批量读取
* 上层只需要读取 buffer 并按 ID 处理即可

核心类和周期更新函数如下：

```cpp
class CAN_Manager
{
public:
    mcan_rx_message_t can0_rx1_buff[8];
    mcan_rx_message_t can0_rx0_buff[8];

    mcan_rx_message_t can1_rx1_buff[8];
    mcan_rx_message_t can1_rx0_buff[8];

    mcan_rx_message_t can2_rx1_buff[8];
    mcan_rx_message_t can2_rx0_buff[8];

    mcan_rx_message_t can3_rx1_buff[8];
    mcan_rx_message_t can3_rx0_buff[8];

    uint8_t receive_num[4][2];

    CAN_Manager();
    ~CAN_Manager();

    void UpdateFeedback();

    static CAN_Manager *Instance()
    {
        static CAN_Manager instance;
        return &instance;
    }
};
```

```cpp
void CAN_Manager::UpdateFeedback()
{
    memset(receive_num, 0, sizeof(receive_num));

    mcan_read_rxfifo_mutiframe(HPM_MCAN0, 0, can0_rx0_buff, 8, &receive_num[0][0]);
    mcan_read_rxfifo_mutiframe(HPM_MCAN0, 1, can0_rx1_buff, 8, &receive_num[0][1]);

    mcan_read_rxfifo_mutiframe(HPM_MCAN1, 0, can1_rx0_buff, 8, &receive_num[1][0]);
    mcan_read_rxfifo_mutiframe(HPM_MCAN1, 1, can1_rx1_buff, 8, &receive_num[1][1]);

    mcan_read_rxfifo_mutiframe(HPM_MCAN2, 0, can2_rx0_buff, 8, &receive_num[2][0]);
    mcan_read_rxfifo_mutiframe(HPM_MCAN2, 1, can2_rx1_buff, 8, &receive_num[2][1]);

    mcan_read_rxfifo_mutiframe(HPM_MCAN3, 0, can3_rx0_buff, 8, &receive_num[3][0]);
    mcan_read_rxfifo_mutiframe(HPM_MCAN3, 1, can3_rx1_buff, 8, &receive_num[3][1]);
}
```
 
建立 1 ms 周期任务，定期调用 `CAN_Manager::UpdateFeedback()`，上层逻辑在主循环或任务内读取 buffer 并按业务处理，例如将电机反馈帧分发到对应解析函数。
当然，这里封装的不是特别好，不过基本上就是这个减少中断回调的思想。

---

### 参考资料

* 【Level 2 Lesson 复杂外设】
  [https://www.bilibili.com/video/BV12z421o7WT/?p=22](https://www.bilibili.com/video/BV12z421o7WT/?p=22)
  [https://www.bilibili.com/video/BV12z421o7WT/?p=23](https://www.bilibili.com/video/BV12z421o7WT/?p=23)
  [https://www.bilibili.com/video/BV12z421o7WT/?p=24](https://www.bilibili.com/video/BV12z421o7WT/?p=24)

---
