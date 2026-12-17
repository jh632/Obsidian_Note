---
tags: [嵌入式, 通信协议, UART, DMA, STM32]
aliases: [串口驱动设计, UART 循环 DMA 接收]
source: "https://mp.weixin.qq.com/s/Rlzl7-J-BL3B4Nl77y6Mcg"
author: 立芯嵌入式
published: 2026-12-16
---

# UART 串口驱动设计与故障排查

> [!abstract] 高速接收有两个时间限制
> 中断要在 DMA 覆盖旧数据前把字节搬走，解析任务要在软件队列填满前腾出空间。**扩大软件队列只能给解析任务争取时间**，无法挽回 DMA 已经覆盖的数据。

## 先算串口占用多少时间

8N1 每字节占 10 位（起始位 1、数据位 8、停止位 1）。满速字节率为 `波特率 / 10`。

| 场景 | 计算结果 | 对系统的影响 |
| --- | ---: | --- |
| 115200，阻塞发送 100 B 日志 | 8.68 ms 线时 | 主循环若等到发完，1 ms 周期任务会错过多次调度 |
| 921600，每字节一次中断 | 92,160 次/s | 平均间隔仅 10.85 µs |
| 上述中断每次耗时假设为 3 µs | CPU 占用约 27.6% | 还要给其他中断和业务留出时间 |

以上是连续传输的估算。硬件 FIFO 聚合会改变中断频率，实际占用取决于中断处理耗时。

## 循环 DMA 如何接住不定长数据

<div style="border:1px solid var(--background-modifier-border);border-radius:12px;padding:14px;text-align:center">
<div style="font-weight:600">UART RX → DMA 循环写入 256 B</div>
<div style="display:flex;margin:12px 0 4px;gap:3px">
<div style="flex:1;background:#186865;color:white;border-radius:7px 0 0 7px;padding:10px 0">前半区 0–127<br>0 → 1.39 ms</div>
<div style="flex:1;background:#38558d;color:white;border-radius:0 7px 7px 0;padding:10px 0">后半区 128–255<br>1.39 → 2.78 ms</div>
</div>
<div style="display:flex;font-size:0.88em"><div style="flex:1">HT ↓ 搬走前半区</div><div style="flex:1">TC ↓ 搬走后半区</div></div>
<div style="border:1px dashed var(--text-muted);border-radius:6px;padding:7px;margin:10px 0">任意位置出现 IDLE ↓ 提前搬走剩余字节</div>
<div style="background:var(--background-secondary);padding:9px;border-radius:6px">统一读取写入位置 → 仅复制新增区间 → SPSC 队列</div>
<div style="margin-top:8px">↓ 通知任务<br><b>协议状态机 · 找帧头、检查长度、验证 CRC</b></div>
</div>

以 **921600、8N1、连续满速** 为例，DMA 写满一圈需 `256 / 92160 ≈ 2.78 ms`。HT 触发时，DMA 开始写后半区。再过 **1.39 ms** 就会回到前半区，因此中断等待和前半区拷贝合计应控制在这个窗口内，并留出余量。

- **连续长流**可能一直没有 IDLE，靠 HT（半传输）和 TC（传输完成）定期取数。
- **短包**可能只到 20 B 就停下，IDLE 让这 20 B 及时进入队列。帧边界由协议判定，一次回调可能只拿到半帧，也可能拿到多帧。

### 三种事件如何避免重复拷贝

UART 的 IDLE 和 DMA 的 HT、TC 共用一个处理函数。让两路中断使用相同抢占优先级，确保读位置、复制、更新游标的过程不会互相打断。

1. 读取 DMA 剩余计数 `NDTR`，计算下一写入位置 `pos = (N - NDTR) % N`。HAL 的 `HAL_UARTEx_RxEventCallback` 参数 `Size` 已表示位置，不能再当作剩余计数代入。
2. 从上次位置 `old` 复制到 `pos`，左闭右开。若发生回绕，先复制末尾，再复制开头。
3. 更新 `old = pos`。同一位置再次触发时跳过，前提是两次处理之间 DMA 写入不足一圈。

> [!example] 回绕时到底搬多少字节？
> 设 `N = 256`、`old = 240`、`NDTR = 244`，则 `pos = 12`。先取 `[240, 256)` 的 16 B，再取 `[0, 12)` 的 12 B，共 28 B。若恰好错过一整圈，单靠位置无法察觉。

### 软件队列能缓冲多久

空的 1024 B 队列在上述速率下，消费者完全停顿约 **11.11 ms** 就会填满。实际余量取决于剩余空间和下一批入队大小。长期消费速度低于输入速度时，任何有限队列都会溢出。

采用单生产者、单消费者（SPSC）[[环形缓冲区]]。中断写完数据再发布 `head`，任务读完数据再发布 `tail`。双方读取对方索引时用 acquire，发布自身索引时用 release，可采用平台支持的无锁原子操作。避免双方共同增减同一个计数器。

队列放不下时，记录丢弃字节数。解析器遇到残帧后，按[[嵌入式自定义通信协议设计|协议规则]]重新寻找同步点。

## 现场排查先看哪些计数

按串口分别统计，故障前后对比增量。结合报文序号和 CRC 检查端到端丢包。

| 现象或计数变化 | 优先检查 |
| --- | --- |
| `tx_bytes` 增长，`rx_bytes` 停止 | RX 是否仍挂接，错误回调后接收是否恢复 |
| `ore_err` 增长，逐字节中断接收 | 高优先级中断、关中断时长、重新挂接的间隙 |
| `ore_err` 增长，DMA 接收 | DMA 是否运行、请求映射、仲裁与总线争用 |
| `rx_drop_bytes` 增长 | 软件队列空间不足，查解析任务最长停顿和消费速度 |
| `fe_err` 或 `ne_err` 增长 | 波特率、时钟偏差、帧格式、共地与线缆干扰 |
| `tx_drop_bytes` 或 `tx_timeout_reset` 增长 | 分别查 TX 队列拒写、DMA 发送超时与完成回调 |

### 程序还在跑，为什么只能发不能收？

硬件来不及腾出接收空间时可能产生 ORE。部分 STM32 HAL 接收路径会因此终止当前接收。此时主循环和 TX 仍能正常运行。

**恢复顺序** → 记录错误码 → 检查接收状态及 DMA Abort 是否完成 → 按芯片手册处理残留数据与标志 → 重置接收游标 → 重新挂接并检查返回值。

经典 STM32F1/F4 USART 常用先读 `SR` 再读 `DR` 的顺序清除 ORE，部分新型号通过 `ICR.ORECF` 清除。先检查 HAL 已执行的操作，重复读数据寄存器可能取走新字节。若关闭了溢出检测，ORE 计数为零也无法排除丢失。

### DMA 已写入，为什么 CPU 读到旧数据？

在启用 D-Cache 的 Cortex-M7 上，先确认 DMA 能访问缓冲区所在的 SRAM。再检查 MPU 属性，可将 DMA 缓冲区放在非缓存区。使用写回缓存时，缓冲区须独占完整缓存行，按目标芯片的行大小对齐，文中示例为 32 B。

| 方向 | 缓存维护时机 |
| --- | --- |
| RX，DMA 写、CPU 读 | 启动前对专用接收区做 Invalidate，CPU 读取前再次对涉及的完整缓存行做 Invalidate |
| TX，CPU 写、DMA 读 | 启动前做 Clean，传输完成前保持该段数据不变 |

## 如何拆分驱动和协议测试

| 层次 | 职责 | 验证方式 |
| --- | --- | --- |
| 协议与业务 | 处理字节流、时间和超时事件 | PC 模拟分片、粘包、插入噪声、坏 CRC、超长帧，检查下一帧能否恢复 |
| 串口设备接口 | 用设备句柄提供 `open / read / write / ioctl` | 用 Mock 替代硬件，模拟短读、队列满及超时 |
| 平台驱动 | 时钟、UART、DMA、缓存、错误恢复 | 上板连续满速收发，叠加其他中断，核对序号和错误计数 |

发送端由业务写入 TX 队列，DMA 空闲时取一段连续数据启动发送，完成回调再推进读指针并续发。测试 [[modbus|Modbus RTU]] 时还需模拟字符间隔和帧间静默时间。

---

原文 · 立芯嵌入式，2026-12-16 · [同样写一个串口驱动，为什么能一眼看出 10K 和 30K 嵌入式工程师的差距？](https://mp.weixin.qq.com/s/Rlzl7-J-BL3B4Nl77y6Mcg)
