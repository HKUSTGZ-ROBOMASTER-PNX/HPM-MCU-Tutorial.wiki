### 05 UART 与 DMA 的使用

HPM5361 的 UART 资源非常丰富，足以覆盖RM场景中常见的多链路需求，例如裁判系统常规链路、图传链路、遥控器接收、调试串口等。

<img width="1280" height="892" alt="image" src="https://github.com/user-attachments/assets/e274a690-974b-4a71-85af-e9c92365a46f" />

---

### 背景经验

我们队伍此前在 RoboMaster C 型开发板上尝试过用“串口空闲中断”处理裁判系统串口数据。

现象是：

* 使用串口助手手动发送数据时，空闲中断触发正常
* 接入裁判系统串口后，空闲中断长期无法触发

当时的判断是“空闲中断的触发阈值或判定条件不匹配”，但 STM32 HAL 并未提供直观的阈值配置接口。由于比赛周期紧张，最终放弃了该方案。

在 HPM SDK 中，这类问题处理起来简单很多。SDK 支持直接配置 **RX Line Idle 的 threshold**，并且这一方案在 25 赛季工程机器人中已经稳定验证。

本节以 HPM5361 为例，给出一个“DMA 发送 + DMA 接收 + 空闲中断触发整包处理”的可落地示例。

先楫官方例程已经覆盖 UART 的各种用法，本节更多是结合 RM 工程场景给出一个参考模板。

---

## 5.1 初始化与辅助函数

下面两个辅助函数用于把 UART 的 RX 和 TX 分别挂到 DMA 通道上。

### DMA 接收触发

```c
hpm_stat_t uart_rx_trigger_dma(DMA_Type *dma_ptr,
                               uint8_t ch_num,
                               UART_Type *uart_ptr,
                               uint32_t dst,
                               uint32_t size)
{
    dma_handshake_config_t config;

    dma_default_handshake_config(dma_ptr, &config);
    config.ch_index = ch_num;
    config.dst = dst;
    config.dst_fixed = false;
    config.src = (uint32_t)&uart_ptr->RBR;
    config.src_fixed = true;
    config.data_width = DMA_TRANSFER_WIDTH_BYTE;
    config.size_in_byte = size;

    return dma_setup_handshake(dma_ptr, &config, true);
}
```

### DMA 发送触发

```c
hpm_stat_t uart_tx_trigger_dma(DMA_Type *dma_ptr,
                               uint8_t ch_num,
                               UART_Type *uart_ptr,
                               uint32_t src,
                               uint32_t size)
{
    dma_handshake_config_t config;

    dma_default_handshake_config(dma_ptr, &config);
    config.ch_index = ch_num;
    config.dst = (uint32_t)&uart_ptr->THR;
    config.dst_fixed = true;
    config.src = src;
    config.src_fixed = false;
    config.data_width = DMA_TRANSFER_WIDTH_BYTE;
    config.size_in_byte = size;

    return dma_setup_handshake(dma_ptr, &config, true);
}
```

---

## 5.2 裁判系统串口示例（DMA 接收 + 空闲中断）

本示例以“裁判系统常规链路 UART7”为例。

* RX：DMA 持续搬运到固定缓冲区
* 触发：UART RX Line Idle 中断
* 处理：在空闲中断中计算“本次收到的字节数”，然后交给上层解析
* 重启：重新配置 DMA，继续下一包接收

### 头文件与宏定义

```c
#include "hpm_uart_drv.h"
#include "hpm_debug_console.h"
#include "hpm_dmav2_drv.h"
#include "hpm_dmamux_drv.h"
#include "hpm_clock_drv.h"
#include "board.h"

#define FPV_UART HPM_UART3
#define IRQn_FPV_UART IRQn_UART3

#define CONVENTION_UART HPM_UART7
#define IRQn_CONVENTION_UART IRQn_UART7

#define REFEREE_MAX_RX_BUFFER_SIZE 256
```

### 缓冲区与状态变量

```c
uint8_t convention_buff[REFEREE_MAX_RX_BUFFER_SIZE] = {0};
volatile bool convention_uart_dma_done;
volatile uint32_t convention_received_data_count;
```

### 初始化函数

```c
void bsp_referee_uart_init(void)
{
    convention_uart_dma_done = false;
    convention_received_data_count = 0;

    hpm_stat_t stat;

    /*------------------------------------- 常规链路 UART7 -------------------------------------*/

    // 1  引脚配置
    HPM_IOC->PAD[IOC_PAD_PA30].FUNC_CTL = IOC_PA30_FUNC_CTL_UART7_RXD;
    HPM_IOC->PAD[IOC_PAD_PA31].FUNC_CTL = IOC_PA31_FUNC_CTL_UART7_TXD;

    // 2  时钟配置
    clock_set_source_divider(clock_uart7, clk_src_pll0_clk2, 8);
    clock_add_to_group(clock_uart7, 0);

    uart_config_t uart7_config;
    uart_default_config(HPM_UART7, &uart7_config);

    // 3  UART 基本参数
    uart7_config.baudrate = 115200;
    uart7_config.num_of_stop_bits = stop_bits_1;
    uart7_config.word_length = word_length_8_bits;
    uart7_config.parity = parity_none;

    // 4  FIFO 与 DMA
    uart7_config.fifo_enable = true;
    uart7_config.dma_enable = true;
    uart7_config.src_freq_in_hz = clock_get_frequency(clock_uart7);
    uart7_config.tx_fifo_level = uart_tx_fifo_trg_not_full;
    uart7_config.rx_fifo_level = uart_fifo_1_byte;

    // 5  RX Line Idle 检测
    uart7_config.rxidle_config.detect_enable = true;
    uart7_config.rxidle_config.detect_irq_enable = true;
    uart7_config.rxidle_config.idle_cond = uart_rxline_idle_cond_rxline_logic_one;
    uart7_config.rxidle_config.threshold = 20U; // 空闲触发阈值，可按链路实际情况调整

    // 6  使能 UART7 中断
    intc_m_enable_irq_with_priority(IRQn_UART7, 1);

    stat = uart_init(HPM_UART7, &uart7_config);
    if (stat != status_success)
    {
        printf("failed to initialize uart7\n");
        while (1) { }
    }

    // 7  DMA RX 配置（通道 1）
    dma_handshake_config_t uart7_rx_dma_config;
    dmamux_config(HPM_DMAMUX, 1, HPM_DMA_SRC_UART7_RX, true);

    dma_disable_channel(HPM_HDMA, 1);
    dma_default_handshake_config(HPM_HDMA, &uart7_rx_dma_config);

    uart7_rx_dma_config.ch_index = 1;
    uart7_rx_dma_config.dst = core_local_mem_to_sys_address(HPM_CORE0, (uint32_t)convention_buff);
    uart7_rx_dma_config.dst_fixed = false;

    uart7_rx_dma_config.src = (uint32_t)&CONVENTION_UART->RBR;
    uart7_rx_dma_config.src_fixed = true;

    uart7_rx_dma_config.data_width = DMA_TRANSFER_WIDTH_BYTE;
    uart7_rx_dma_config.size_in_byte = REFEREE_MAX_RX_BUFFER_SIZE;

    stat = dma_setup_handshake(HPM_HDMA, &uart7_rx_dma_config, true);
    if (stat != status_success)
    {
        printf("uart7 rx dma init failed\n");
    }

    // 8  DMA TX 配置（通道 3，示例）
    dmamux_config(HPM_DMAMUX, UART7_TX_DMA_CHN, HPM_DMA_SRC_UART7_TX, true);

    dma_enable_channel(HPM_HDMA, 1);
    dma_enable_channel(HPM_HDMA, 3);

    /*------------------------------------- 图传链路 UART3 -------------------------------------*/
    // 与 UART7 类似，这里省略
    /*------------------------------------------------------------------------------------------*/
}
```

---

## 5.3 空闲中断 ISR 与 DMA 重启

核心逻辑是：

1  检测到 RX line idle
2  暂停 DMA
3  通过 DMA remaining size 计算本次收到长度
4  交给解析函数处理
5  重新启动 DMA 接收下一包

```c
void uart7_isr(void)
{
    if (uart_is_rxline_idle(CONVENTION_UART))
    {
        dma_disable_channel(HPM_HDMA, 1);

        convention_received_data_count =
            REFEREE_MAX_RX_BUFFER_SIZE - dma_get_remaining_transfer_size(HPM_HDMA, 1);

        Referee::Instance()->ProcessData((uint8_t *)convention_buff, convention_received_data_count);
        Referee::Instance()->convention_alive_flag++;

        uart_rx_trigger_dma(HPM_HDMA,
                            1,
                            CONVENTION_UART,
                            core_local_mem_to_sys_address(HPM_CORE0, (uint32_t)convention_buff),
                            REFEREE_MAX_RX_BUFFER_SIZE);

        uart_clear_rxline_idle_flag(CONVENTION_UART);
        uart_flush(CONVENTION_UART);

        dma_enable_channel(HPM_HDMA, 1);
        convention_uart_dma_done = true;
    }
}
SDK_DECLARE_EXT_ISR_M(IRQn_UART7, uart7_isr)
```

读取状态标志：

```c
bool bsp_get_convention_rx_flag(void)
{
    if (convention_uart_dma_done)
    {
        convention_uart_dma_done = false;
        return true;
    }
    return false;
}
```

这里也可以通过读取标志位的方式在其他线程处理数据，在 ISR 中尽量只做“计算长度 + 触发解析”。

---

## 5.4 UART 发送封装（阻塞 / DMA 两种模式）

```c
void UART_Transmit(enum UART_Instance uart, uint8_t *data, uint8_t size, enum UART_WORK_MODE work_mode)
{
    UART_Type *ptr = HPM_UART0;
    uint8_t *buff = NULL;
    uint8_t CHN = 0;

    switch (uart)
    {
    case UART0:
        break;
    case UART7:
        ptr = HPM_UART7;
        buff = uart7_buff;
        CHN = UART7_TX_DMA_CHN;
        break;
    default:
        break;
    }

    if (ptr == NULL || buff == NULL)
    {
        return;
    }

    memcpy(buff, data, size);

    switch (work_mode)
    {
    case UART_BLOCK_MODE:
        uart_send_data(ptr, data, size);
        break;
    case UART_DMA_MODE:
        uart_tx_trigger_dma(HPM_HDMA,
                            CHN,
                            ptr,
                            core_local_mem_to_sys_address(BOARD_RUNNING_CORE, (uint32_t)buff),
                            size);
        break;
    }
}
```

---

## 5.5 DMA 独立中断示例（DT7 SBUS 接收相关）

DMA也可以设置独立的中断函数，下面提供RM比赛中常用的DT7协议接收相关的函数中会使用到。

本方案是从 STM32 旧代码移植而来，因此流程是“先触发 UART 中断完成一次初始化，再转入 DMA 中断驱动”，属于可用但不够优雅的写法。理论上可以直接用“DMA + 空闲中断整包处理”统一收包。

```c
#include "hpm_uart_drv.h"
#include "hpm_debug_console.h"
#include "hpm_dmav2_drv.h"
#include "hpm_dmamux_drv.h"
#include "hpm_clock_drv.h"
#include "board.h"

#include <stdio.h>
// 略去了部分数据结构体定义，参考DT7的资料即可

uint8_t rc_rx_buffer[18];
RC_raw_t rc_raw;

static bool uart2_rx_dma_done = false;

bool bsp_get_rx_flag(void)
{
    if (uart2_rx_dma_done)
    {
        uart2_rx_dma_done = false;
        return true;
    }
    return false;
}

void SBUS_TO_RC(uint8_t *sbus_buf, RC_raw_t *rc_raw)
{
    if (sbus_buf == NULL || rc_raw == NULL)
    {
        return;
    }

    rc_raw->rc.ch[0] = (sbus_buf[0] | (sbus_buf[1] << 8)) & 0x07ff;        //!< Channel 0
    rc_raw->rc.ch[1] = ((sbus_buf[1] >> 3) | (sbus_buf[2] << 5)) & 0x07ff; //!< Channel 1
    rc_raw->rc.ch[2] = ((sbus_buf[2] >> 6) | (sbus_buf[3] << 2) |          //!< Channel 2
                        (sbus_buf[4] << 10)) &
                       0x07ff;
    rc_raw->rc.ch[3] = ((sbus_buf[4] >> 1) | (sbus_buf[5] << 7)) & 0x07ff; //!< Channel 3
    rc_raw->rc.s[0] = ((sbus_buf[5] >> 4) & 0x0003);                       //!< Switch left
    rc_raw->rc.s[1] = ((sbus_buf[5] >> 4) & 0x000C) >> 2;                  //!< Switch right
    rc_raw->mouse.x = sbus_buf[6] | (sbus_buf[7] << 8);                    //!< Mouse X axis
    rc_raw->mouse.y = sbus_buf[8] | (sbus_buf[9] << 8);                    //!< Mouse Y axis
    rc_raw->mouse.z = sbus_buf[10] | (sbus_buf[11] << 8);                  //!< Mouse Z axis
    rc_raw->mouse.press_l = sbus_buf[12];                                  //!< Mouse Left Is Press ?
    rc_raw->mouse.press_r = sbus_buf[13];                                  //!< Mouse Right Is Press ?
    rc_raw->key.v = sbus_buf[14] | (sbus_buf[15] << 8);                    //!< KeyBoard value
    rc_raw->rc.ch[4] = sbus_buf[16] | (sbus_buf[17] << 8);                 // NULL

    rc_raw->rc.ch[0] -= RC_CH_VALUE_OFFSET;
    rc_raw->rc.ch[1] -= RC_CH_VALUE_OFFSET;
    rc_raw->rc.ch[2] -= RC_CH_VALUE_OFFSET;
    rc_raw->rc.ch[3] -= RC_CH_VALUE_OFFSET;
    rc_raw->rc.ch[4] -= RC_CH_VALUE_OFFSET;
    uart2_rx_dma_done = true;
}

RC_raw_t *get_remote_control_raw()
{
    return &rc_raw;
}

void uart2_isr(void)
{
    if (uart_is_rxline_idle(HPM_UART2))
    {
        uart_clear_rxline_idle_flag(HPM_UART2);
        board_delay_ms(1);
        bsp_rc_init();
        dma_enable_channel(HPM_HDMA, 0); // 开启DMA通道0
        intc_m_disable_irq(IRQn_UART2);
    }
}
SDK_DECLARE_EXT_ISR_M(IRQn_UART2, uart2_isr)

/**
 * @brief 所有的DMA中断处理函数，5361的DMA只有一个句柄，因此所有的DMA中断都会进入这个函数
 */
void dma_isr(void)
{
    volatile hpm_stat_t stat_rx_chn, stat_tx_chn;

    // 接收通道0的DMA传输完成
    stat_rx_chn = dma_check_transfer_status(HPM_HDMA, 0);
    if (stat_rx_chn & DMA_CHANNEL_STATUS_TC)
    {
        SBUS_TO_RC(rc_rx_buffer, &rc_raw);
    }
    // 其他DMA通道传输完成处理
    // ......
}
SDK_DECLARE_EXT_ISR_M(IRQn_HDMA, dma_isr)

void bsp_rc_init(void)
{
    HPM_IOC->PAD[IOC_PAD_PA09].FUNC_CTL = IOC_PA09_FUNC_CTL_UART2_RXD;

    clock_set_source_divider(clock_uart2, clk_src_pll0_clk2, 8);
    clock_add_to_group(clock_uart2, 0);

    hpm_stat_t stat;

    uart_config_t config = {0};
    uart_default_config(HPM_UART2, &config);

    config.baudrate = 100000;
    config.num_of_stop_bits = stop_bits_1;
    config.word_length = word_length_8_bits;
    config.parity = parity_even;
    config.fifo_enable = true;
    config.dma_enable = true;
    config.src_freq_in_hz = clock_get_frequency(clock_uart2);
    config.tx_fifo_level = uart_fifo_1_byte;
    config.rx_fifo_level = uart_fifo_9_bytes;
    config.rxidle_config.detect_enable = true;
    config.rxidle_config.detect_irq_enable = true;
    config.rxidle_config.idle_cond = uart_rxline_idle_cond_rxline_logic_one;
    config.rxidle_config.threshold = 16U; /* 16bit */

    stat = uart_init(HPM_UART2, &config);

    if (stat != status_success)
    {
        printf("failed to initialize uart\n");
        while (1)
        {
        }
    }

    intc_m_enable_irq_with_priority(IRQn_UART2, 1);

    intc_m_enable_irq_with_priority(IRQn_HDMA, 1);

    dmamux_config(HPM_DMAMUX, 0, HPM_DMA_SRC_UART2_RX, true);

    dma_disable_channel(HPM_HDMA, 0);

    dma_handshake_config_t dma_config;

    dma_default_handshake_config(HPM_HDMA, &dma_config);
    dma_config.ch_index = 0;
    dma_config.dst = core_local_mem_to_sys_address(HPM_CORE0, (uint32_t)rc_rx_buffer);
    dma_config.dst_fixed = false;
    dma_config.src = (uint32_t)&HPM_UART2->RBR;
    dma_config.src_fixed = true;
    dma_config.data_width = DMA_TRANSFER_WIDTH_BYTE;
    dma_config.size_in_byte = 18;
    dma_config.en_infiniteloop = true;
    dma_setup_handshake(HPM_HDMA, &dma_config, true);
}
```
---

### 参考资料

* 【Level 1 Lesson 基础外设】
  [https://www.bilibili.com/video/BV1Lx4y1Q7WE/?p=4](https://www.bilibili.com/video/BV1Lx4y1Q7WE/?p=4)