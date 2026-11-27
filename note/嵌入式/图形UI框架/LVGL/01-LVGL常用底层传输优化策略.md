---
title: LVGL常用底层传输优化策略
date: 2026-11-26
tags:
  - 嵌入式
  - 图形UI框架
  - LVGL
  - DMA
  - 显示优化
aliases:
  - LVGL显示传输优化
  - LVGL底层优化进阶
---

# LVGL常用底层传输优化策略

> [!abstract] 优化主线
> **先减少要发送的像素，再减少每次传输的固定开销，然后让绘制与传输并行，最后处理内存带宽、扫描同步和跨处理器调度。**
> 每次优化都要回答：省下了哪些字节或等待时间？谁正在使用缓冲区？哪个事件证明缓冲区可以复用？

前置知识：[[01-图形UI基础知识点]]。本文围绕 **LVGL 9.4** 的显示接口展开，示例中的 `lv_display_*` 使用 v9 命名。ESP32-S3 的内存与 SPI 例子参考 **ESP-IDF 5.4.3**；平台机制不能直接推广到所有 MCU。文中的数值算例均为明确假设下的推导，不代表某块开发板的实测成绩。[^setup][^spi][^cache]

## 目录

- [[#0. 路线图与显示链路分类]]
- [[#1. 入门：先算带宽，再定位时间花在哪里]]
- [[#2. 初级：少更新、少重绘、少传像素]]
- [[#3. 初级：批量传输与减少事务开销]]
- [[#4. 初级：选择像素格式与处理字节序]]
- [[#5. 中级：选择 PARTIAL、DIRECT、FULL 与缓冲大小]]
- [[#6. 中级：异步 DMA 与双缓冲流水线]]
- [[#7. 中高级：stride、二维 DMA 与描述符链]]
- [[#8. 高级：Cache 一致性与缓冲区所有权]]
- [[#9. 高级：零拷贝、内存放置与 bounce buffer]]
- [[#10. 高级：TE、VSYNC 与无撕裂提交]]
- [[#11. 高级：DMA2D 与多阶段流水线]]
- [[#12. 进阶：跨处理器传输、压缩与差分]]
- [[#13. 进阶：自适应策略与有界调度]]
- [[#14. 实践顺序、验收指标与排障]]
- [[#参考资料]]

## 0. 路线图与显示链路分类

<div role="img" aria-label="从减少像素到多阶段调度的学习路线" style="margin:16px 0;padding:16px;border:1px solid var(--background-modifier-border,#ccd2db);border-radius:12px;background:var(--background-secondary,#f7f8fa);color:var(--text-normal,#253047);line-height:1.7;">
<div style="font-weight:700;margin-bottom:12px;">从简到难：上一层稳定后，再进入下一层</div>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:9px;">
<div style="padding:12px;border-radius:8px;background:#e8f1ff;color:#173d78;"><b>① 少做工作</b><br>测带宽、局部刷新<br>批量发送、像素格式<br><small>第 1～4 节</small></div>
<div style="padding:12px;border-radius:8px;background:#e5f5ed;color:#14583e;"><b>② 重叠执行</b><br>渲染模式、缓冲大小<br>DMA、双缓冲、stride<br><small>第 5～7 节</small></div>
<div style="padding:12px;border-radius:8px;background:#fff3d8;color:#775017;"><b>③ 处理硬件边界</b><br>Cache、内存争用<br>零拷贝、TE/VSYNC<br><small>第 8～10 节</small></div>
<div style="padding:12px;border-radius:8px;background:#f0e9ff;color:#57378b;"><b>④ 系统级调度</b><br>DMA2D、跨处理器<br>压缩、差分、自适应<br><small>第 11～13 节</small></div>
</div>
</div>

### 0.1 先判断像素最终放在哪里

| 链路 | 像素的最终存储位置 | 局部刷新主要节省什么 | 首要优化目标 |
| --- | --- | --- | --- |
| 支持窗口写入的 SPI/QSPI/I80 显示控制器 | 显示控制器的 GRAM | 渲染量、主控到 GRAM 的发送量 | 脏矩形、批量传输、DMA |
| RGB/LTDC 等持续扫描链路 | 主控可访问的 framebuffer | 渲染和部分内存写入；正常扫描仍持续读帧 | 内存带宽、换帧同步、避免供数不足 |
| MCU/AP 经 UART/SPI/共享内存连接显示处理器 | 对端缓存或 framebuffer | 取决于协议能否表达局部更新 | 编码、流控、缓冲所有权、对端提交 |

分类依据是**显示控制器的工作模式和存储结构**。接口名称本身不足以判断：MIPI DSI 也要区分 command mode 与 video mode；带 GRAM 的控制器还可能提供多种接口。[^rgb][^te]

### 0.2 三个不同的“完成”

<div role="img" aria-label="缓冲区可复用、传输结束、像素可见是不同时间点" style="margin:16px 0;padding:16px;border:1px solid var(--background-modifier-border,#ccd2db);border-radius:12px;color:var(--text-normal,#253047);line-height:1.7;">
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:10px;">
<div style="padding:12px;background:#e8f1ff;color:#173d78;border-radius:8px;"><b>源缓冲可复用</b><br>所有消费者停止读取<br>或数据已复制到独立存储</div>
<div style="padding:12px;background:#e5f5ed;color:#14583e;border-radius:8px;"><b>总线事务完成</b><br>外设发完最后数据<br>允许结束当前命令/片选</div>
<div style="padding:12px;background:#fff3d8;color:#775017;border-radius:8px;"><b>像素实际可见</b><br>控制器已经扫描到该区域<br>必要时还包含面板响应时间</div>
</div>
<p style="margin-bottom:0;">不同驱动的回调对应不同节点。DMA 完成事件是否也代表外设 FIFO 已排空，需要查外设和驱动定义。</p>
</div>

`lv_display_flush_ready()` 交还的是 LVGL 刷新流程所需的缓冲使用权，并不证明用户已经看见新画面。对换帧式驱动，还要保证下一轮 LVGL 写入的缓冲已脱离扫描读取。[^setup][^rgb]

## 1. 入门：先算带宽，再定位时间花在哪里

### 1.1 用实际线上字节数计算

设屏幕宽高为 $W,H$，实际线上每像素字节数为 $p$，每次更新的实际发送面积为 $A$，有效吞吐为 $R$：

$$
B_{frame}=WHp,\qquad B_{update}=Ap
$$

$$
T_{payload}=\frac{B_{update}}{R},\qquad
F_{full,max}\leq\frac{R}{WHp}
$$

这里 $R$ 使用 B/s。单线 SDR SPI 的理想上限为 $f_{SPI}/8$ B/s；命令、空闲间隔和软件开销会继续降低有效吞吐。多线传输要按实际数据阶段的线数计算，并单独计入命令阶段。[^spi]

**算例：320×240、RGB565、40 MHz 单线 SPI。**

| 项目 | 计算 | 结果 |
| --- | --- | --- |
| 一帧有效像素数据 | `320 × 240 × 2` | 153,600 B = 150 KiB |
| 理想总线字节率 | `40,000,000 / 8` | 5 MB/s |
| 理想全屏发送时间 | `153,600 / 5,000,000` | 30.72 ms |
| 理想全屏发送上限 | `1 / 0.03072` | 约 32.55 次/s |
| 假设有效吞吐为理想值的 80% | `153,600 / 4,000,000` | 38.4 ms，约 26.04 次/s |
| 只发送 100×40 的矩形 | `100 × 40 × 2 / 4,000,000` | 2 ms，不含每次固定开销 |

因此在这个假设中，单纯提高 CPU 主频，无法让全屏原始像素传输达到 60 次/s。必须减少发送量、提高链路容量或改变数据表示。

### 1.2 用时间线区分瓶颈

建议在适配层记录以下时刻，并用 GPIO 和逻辑分析仪核对实际总线活动：

| 观测点 | 记录内容 | 能发现的问题 |
| --- | --- | --- |
| 渲染开始、渲染结束 | 渲染耗时、脏区域面积 | 软件绘制太慢、无效区域过大 |
| `flush_cb` 进入 | 面积、字节数、队列深度 | 分块过碎、提交压力 |
| 外设真正开始发送 | 等待调度与总线的时间 | 总线争用、排队过长 |
| DMA/驱动完成 | 传输时间、错误计数 | 线上带宽不足、回调丢失 |
| TE/VSYNC、换帧生效 | 等待扫描边界的时间 | 同步等待、错过显示周期 |

不要只记录 `flush_cb` 函数运行时间：异步接口可能很快返回，实际传输仍在进行。也不要把 flush 次数当作显示 FPS：一轮刷新可能包含多个块。[^setup]

本文采用的简化成本模型是：

$$
T_{update}=T_{render}+T_{convert}+T_{cache}+T_{queue}+T_{transfer}+T_{sync}
$$

这个加法模型用于**串行基线**。建立流水线后，部分阶段重叠，应从时间线计算关键路径，不能把重叠耗时重复相加。

## 2. 初级：少更新、少重绘、少传像素

### 2.1 从数据更新频率开始

假设传感器以 200 Hz 产生温度数据，而界面只显示一位小数。可以先把数据量化为显示值，仅在显示值改变时更新标签；再按产品所需的 UI 节奏合并更新。

| 操作 | 对传输的影响 | 适用条件 |
| --- | --- | --- |
| 显示值未变化时跳过 setter | 减少潜在布局、失效和刷新工作 | 状态值显示 |
| 固定标签宽度与布局 | 减少文字变化带来的布局扩散 | 数字仪表、计时器 |
| 同一 UI 周期集中修改相关控件 | 让一次刷新看到完整状态 | 多项数据同时变化 |
| 限制全屏动画与大面积透明层 | 缩小实际重绘范围 | 动画效果允许调整 |
| 仅保留待显示的最新状态 | 避免先显示已经过期的读数 | 可覆盖的状态数据 |

这些是减少工作量的工程策略。LVGL 对象的具体失效范围还受布局、阴影、变换和覆盖关系影响，最终以记录到的刷新区域为准。由专门的 UI 线程集中更新对象，也便于符合 LVGL 的线程约束。[^thread]

### 2.2 局部刷新需要恢复旧内容

文字从 `100` 变成 `9`，需要覆盖旧文字残留的位置；物体从 A 移到 B，通常至少涉及旧位置和新位置。通过正常对象更新让 LVGL 管理失效区域，更容易保留正确的背景重绘关系。

> [!tip] 局部刷新的收益边界
> GRAM 链路可以只传变化的矩形。持续扫描链路虽然少画了像素，但显示外设通常还要按固定时序读取整帧。两者的“刷新面积下降”不能直接换算成相同的链路带宽收益。[^setup][^rgb]

### 2.3 难一点：按成本决定是否合并脏矩形

两个矩形分开发送，会付出两次设置窗口、排队和启动的固定成本；合并成包围矩形，则可能多发中间没有变化的像素。

设每次固定开销为 $t_0$，两个面积分别为 $A_1,A_2$，包围矩形面积为 $A_m$，像素字节数为 $p$，有效传输率为 $R$。只考虑发送阶段时：

$$
T_{separate}=2t_0+\frac{(A_1+A_2)p}{R}
$$

$$
T_{merged}=t_0+\frac{A_mp}{R}
$$

因此合并有利的条件为：

$$
\frac{(A_m-A_1-A_2)p}{R}<t_0
$$

例如假设 $t_0=50\,\mu s$、$R=4\,MB/s$、RGB565，则额外发送少于 100 个像素时，传输成本模型倾向合并。实际决策还要加上新增区域的渲染、取数和 Cache 成本。

**实现位置很关键：**LVGL 自身已有失效区域处理；自定义策略应在渲染前处理区域，或基于含有完整有效像素的 shadow framebuffer 重新打包。收到两个独立的局部 `px_map` 后，仅扩大窗口不能凭空得到中间区域的像素。区域对齐需求可参考 `LV_EVENT_INVALIDATE_AREA`。[^area]

## 3. 初级：批量传输与减少事务开销

### 3.1 把一个区域作为整体发送

在支持窗口连续写入的控制器上，一个矩形通常包含以下阶段，实际命令由控制器定义：

<div role="img" aria-label="矩形传输的三个阶段" style="margin:16px 0;padding:16px;border:1px solid var(--background-modifier-border,#ccd2db);border-radius:12px;color:var(--text-normal,#253047);line-height:1.7;">
<div style="display:flex;flex-wrap:wrap;gap:10px;">
<div style="flex:1 1 160px;padding:12px;background:#e8f1ff;color:#173d78;border-radius:8px;"><b>① 设置窗口</b><br>x/y 起止坐标</div>
<div style="flex:1 1 160px;padding:12px;background:#e5f5ed;color:#14583e;border-radius:8px;"><b>② 开始写像素</b><br>切换命令/数据阶段</div>
<div style="flex:3 1 260px;padding:12px;background:#fff3d8;color:#775017;border-radius:8px;"><b>③ 连续发送有效像素</b><br>一批或多个连续 DMA 片段</div>
</div>
</div>

每像素都重新设置窗口，会让固定成本占据大量时间。优先检查驱动是否已经支持整块发送、事务队列和批量 DMA；ESP-IDF SPI 驱动分别提供同步、轮询和排队方式。[^spi]

### 3.2 时钟与事务间隙要一起看

| 现象 | 优先行动 | 验证方法 |
| --- | --- | --- |
| SCLK 活跃时间占比低 | 合并小事务、减少日志和等待、复用描述符 | 看相邻像素块之间的空闲时间 |
| SCLK 几乎连续，但一帧仍很慢 | 减少数据量；在额定条件内提高总线速率 | 测实际吞吐与错误率 |
| 短控制命令耗时突出 | 比较轮询与中断提交的固定成本 | 单独测短事务 |
| 长像素传输占住 CPU | 使用异步 DMA 与完成通知 | 测 CPU 占用及渲染重叠 |
| 共享总线被显示长期占用 | 设置单次占用预算并在块边界让出 | 测其他设备最大等待时间 |

提高 SPI/QSPI 时钟需要同时满足主控、屏幕控制器和板级信号质量。DMA 片段边界还要保持控制器要求的 CS、D/C 和写入连续性，不能只凭内存地址连续就判断协议正确。[^spi]

## 4. 初级：选择像素格式与处理字节序

### 4.1 带宽按最终传输格式核算

| 格式变化 | 可能获得的收益 | 需要支付的代价 |
| --- | --- | --- |
| RGB888 → RGB565 | 若屏幕接收 16 bit 像素，像素字节数降为原来的 2/3 | 颜色精度下降，可能需要转换 |
| 彩色 → I1 单色 | 适合单色屏，显著减少像素数据 | 位打包、行列布局、区域对齐 |
| 图片资源采用压缩 | 节省资源存储和读取 | 解码后发往普通 GRAM 的像素量可能不变 |
| 传输协议使用索引色/压缩 | 对端支持时减少跨处理器字节数 | 对端需要恢复为面板格式 |

LVGL 9.4 可用 `lv_display_set_color_format()` 指定显示格式。配置后仍需确认驱动的输入格式、缓冲容量以及显示控制器接收格式一致。I1 有专门的布局和调色板前缀约定，不能把 RGB565 的缓冲计算直接套过去。[^color]

### 4.2 RGB565 字节交换只在一个明确位置完成

先检查硬件能否按所需字节顺序发送。需要软件交换时，LVGL 提供：

```c
lv_draw_sw_rgb565_swap(buffer, pixel_count);
```

第二个参数是**像素数**。有 stride 填充时，要按有效像素行处理，或者保证转换函数与当前布局匹配。RGB/BGR 通道交换与 RGB565 两字节交换是两个问题。[^color]

对 PARTIAL 临时块，在消费者开始读取前转换，较容易管理；对 DIRECT 持久 framebuffer，原地转换可能改变下一次混合和区域同步所依赖的格式。可选择硬件字节序、独立发送缓冲，或把格式转换定义为明确的流水线阶段。

> [!warning] 转换与 DMA 必须有先后关系
> DMA 开始读取后，CPU 不能继续对同一批像素做字节交换。缓冲在转换完成、Cache 处理完成后，才转交给发送阶段。

## 5. 中级：选择 PARTIAL、DIRECT、FULL 与缓冲大小

### 5.1 模式决定哪些工作会发生

| LVGL 9.4 模式 | Draw buffer 要求 | 渲染行为 | 常见使用方式 |
| --- | --- | --- | --- |
| `PARTIAL` | 可小于一屏 | 把失效区域分块绘制 | 小块像素经 SPI/I80 发往 GRAM |
| `DIRECT` | 一屏大小，按实际 stride 分配 | 在全屏缓冲的对应坐标更新失效区域 | 可扫描的 framebuffer；双缓冲还涉及区域同步 |
| `FULL` | 一屏大小，按实际 stride 分配 | 需要刷新时重绘整屏 | 整屏动画、传统整帧双缓冲 |

`DIRECT` 双缓冲在 LVGL 9.4 中包含已渲染区域的缓冲同步逻辑；评估成本时需计入这部分复制。`FULL` 的含义是发生刷新时画全屏，并不意味着无变化时也永远强制刷新。模式语义应以项目使用的 LVGL 版本为准。[^setup]

### 5.2 以行数选择 PARTIAL 缓冲

对于紧凑 RGB565、宽度 $W$、每块 $h$ 行：

$$
S_{one}=Wh\times2,\qquad S_{double}=2Wh\times2
$$

以宽 320 为例：

| 每块行数 | 单缓冲 | 双缓冲合计 | 刷满 240 行所需块数 |
| --- | --- | --- | --- |
| 10 | 6.25 KiB | 12.5 KiB | 24 |
| 20 | 12.5 KiB | 25 KiB | 12 |
| 40 | 25 KiB | 50 KiB | 6 |
| 60 | 37.5 KiB | 75 KiB | 4 |

块变大可以摊薄固定开销，但会延长首块准备时间，增加共享总线单次占用，并挤占其他内存。LVGL 文档给出的约 1/10 屏幕缓冲建议适合作为起点，最佳值仍需扫参数测量。[^setup]

下面展示 **v9 配置接口**；缓冲应由板级代码按 DMA 可访问性、基地址对齐和 stride 要求分配：

```c
lv_display_set_color_format(disp, LV_COLOR_FORMAT_RGB565);
lv_display_set_buffers(disp, buf_a, buf_b, bytes_per_buffer,
                       LV_DISPLAY_RENDER_MODE_PARTIAL);
lv_display_set_flush_cb(disp, display_flush_cb);
```

`bytes_per_buffer` 是**每个缓冲的字节数**，不是两个缓冲之和。该配置本身不会替你实现异步发送、分配 DMA 内存或处理 Cache。[^setup]

## 6. 中级：异步 DMA 与双缓冲流水线

### 6.1 从串行到重叠

假设每块渲染 $T_r=2$ ms、传输 $T_t=3$ ms，共 4 块；忽略调度和资源争用。

<div role="img" aria-label="四块像素使用单缓冲和双缓冲的时间对比" style="margin:16px 0;padding:16px;border:1px solid var(--background-modifier-border,#ccd2db);border-radius:12px;color:var(--text-normal,#253047);line-height:1.6;overflow-x:auto;">
<div style="min-width:600px;">
<div style="font-weight:700;margin-bottom:10px;">同样的 4 块：串行 20 ms，理想流水线 14 ms</div>
<div style="display:grid;grid-template-columns:80px repeat(20,1fr);gap:3px;align-items:center;">
<b>单缓冲</b><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画1</div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传1</div><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画2</div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传2</div><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画3</div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传3</div><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画4</div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传4</div>
<b>双缓冲 CPU</b><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画1</div><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画2</div><div style="grid-column:span 1;background:#e5e7eb;color:#374151;text-align:center;">等</div><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画3</div><div style="grid-column:span 1;background:#e5e7eb;color:#374151;text-align:center;">等</div><div style="grid-column:span 2;background:#dbeafe;color:#173d78;text-align:center;">画4</div><div style="grid-column:span 10;"></div>
<b>双缓冲 DMA</b><div style="grid-column:span 2;"></div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传1</div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传2</div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传3</div><div style="grid-column:span 3;background:#d1fae5;color:#14583e;text-align:center;">传4</div><div style="grid-column:span 6;"></div>
</div><div style="font-size:12px;margin-top:10px;">每小格表示 1 ms；绘制第 3、4 块之前，要等待对应的旧缓冲释放。</div>
</div>
</div>

一般化后的理想总耗时为：

$$
T_{single}=N(T_r+T_t)
$$

$$
T_{double}\approx T_r+T_t+(N-1)\max(T_r,T_t)
$$

双缓冲让独立阶段重叠；如果 CPU 和 DMA 争用同一条内存总线，实际收益会小于这个模型。两个缓冲配合同步阻塞的发送函数，也不能自动形成上述流水线。[^setup][^rgb]

### 6.2 把所有权写成状态

| 状态 | 谁能读写像素 | 转移条件 |
| --- | --- | --- |
| `FREE` | 可交给 LVGL 绘制 | 开始渲染 |
| `RENDERING` | LVGL/绘制引擎写入 | 绘制与转换完成 |
| `READY` | 像素只读，等待提交 | Cache 同步完成、传输资源可用 |
| `IN_FLIGHT` | DMA/驱动读取，CPU 不得改写 | 全部相关读取结束 |
| `FREE` | 重新允许复用 | 完成通知已与本次事务匹配 |

### 6.3 `flush_ready` 的准确时机

对于 **PARTIAL 缓冲直接交给发送 DMA** 的情况：

1. `flush_cb` 保存本次矩形、缓冲指针与必要事务信息。
2. 驱动启动异步传输后返回，缓冲保持有效。
3. 最后一个引用该缓冲的传输完成。
4. 完成路径调用 `lv_display_flush_ready(disp)`，交还该次 flush。

如果一次 flush 被拆为多个底层事务，要在整组结束后完成一次通知；一轮刷新有多个 flush 时，每个 flush 都要按对应机制结束。`lv_display_flush_is_last()` 只表示当前是该轮最后一块，不能替代硬件完成事件。[^setup]

LVGL 9.4 允许从其他线程或中断调用 `lv_display_flush_ready()`，但中断路径仍需遵守平台的 ISR 限制。不能由此推导出可以在 DMA ISR 随意修改控件。[^thread]

若用自定义 `lv_display_set_flush_wait_cb()` 等待信号量，则按该机制实现等待：v9.4 文档说明等待回调返回后由调用方清除 flushing 状态。应为一个驱动选定明确的完成协议，避免重复释放。完成信号不能依赖已阻塞在等待回调里的同一个 UI 线程处理。[^setup]

### 6.4 错误路径也是生命周期的一部分

提交失败时，需要确认驱动未持有源指针；传输超时则先停止 DMA，等待硬件停止读取，再回收缓冲。仅因软件超时就调用 ready，会让仍在读取的 DMA 遇到下一块新像素。

建议由每个显示实例的 `DisplayTransport` 对象持有缓冲状态、事务标识、驱动句柄和错误计数。使用 C 时可采用上下文结构体与函数表表达同样的封装关系，避免多个显示器共用一个无归属的全局 busy 标志。

## 7. 中高级：stride、二维 DMA 与描述符链

### 7.1 矩形像素不一定在内存中连续

假设全屏 framebuffer 为 320×240、RGB565、stride=640 B。要发送 `(10,20)` 开始的 100×40 区域：

$$
addr_0=base+20\times640+10\times2
$$

每行需要发送 200 B，但下一行的起点要增加 640 B。直接从 `addr_0` 连发 `100×40×2` 字节，会混入矩形右侧像素并漏掉后续目标行。

<div role="img" aria-label="矩形有效行与 framebuffer 行间距" style="margin:16px 0;padding:16px;border:1px solid var(--background-modifier-border,#ccd2db);border-radius:12px;color:var(--text-normal,#253047);line-height:1.7;overflow-x:auto;">
<div style="min-width:450px;display:grid;grid-template-columns:70px 1fr 3fr 4fr;gap:6px;">
<b>第 20 行</b><div style="padding:8px;background:#e5e7eb;color:#374151;">左侧</div><div style="padding:8px;background:#dbeafe;color:#173d78;">目标：200 B</div><div style="padding:8px;background:#e5e7eb;color:#374151;">右侧及其他像素</div>
<b>第 21 行</b><div style="padding:8px;background:#e5e7eb;color:#374151;">左侧</div><div style="padding:8px;background:#dbeafe;color:#173d78;">目标：200 B</div><div style="padding:8px;background:#e5e7eb;color:#374151;">右侧及其他像素</div>
<b>后续行</b><div style="grid-column:span 3;padding:8px;">目标行起点间隔 640 B，连续发送的有效宽度只有 200 B。</div>
</div>
</div>

### 7.2 三种取数方式

| 方式 | 做法 | 代价与适用场景 |
| --- | --- | --- |
| 行拷贝到紧凑 staging buffer | CPU 按 stride 取每行有效像素 | 实现直观，但增加内存读写 |
| 二维 DMA/DMA2D | 设置源 stride 与目标 stride | 需要硬件支持；DMA2D 通常先写内存目的地 |
| 外设 DMA 的 scatter-gather | 每行或每段配置描述符 | 硬件和驱动都需支持相应地址链与外设请求 |

STM32 DMA2D 支持二维像素复制与格式转换，但是否能把矩形直接交给某个 SPI FIFO，必须查对应芯片的数据通路。**内存到内存二维复制能力，不等于显示外设支持任意二维取数。**[^dma2d]

### 7.3 描述符链优化的真正难点

- **描述符寿命：**硬件消费前，描述符和其引用的像素都必须存在，不能引用已经退出函数的栈对象。
- **一致性：**描述符若位于非一致性 Cache 区域，也需要按平台要求同步。
- **长度限制：**按 DMA 单描述符上限分段，同时满足源地址、长度和传输宽度要求。
- **协议连续性：**多个 DMA 节点是否仍属于同一个 LCD 写像素阶段，取决于驱动与外设。
- **统一完成：**最后一个节点完成后，才释放整次 flush 引用的缓冲。

这套设计属于硬件相关优化；不支持描述符链的控制器可以使用逐行提交或 staging。要比较它们的实测固定开销，而不是只比较调用次数。

### 7.4 区域对齐应在渲染前完成

有的显示控制器要求偶数起点、成对像素或 8 像素对齐。用 `LV_EVENT_INVALIDATE_AREA` 扩展失效区域，让 LVGL 先把扩展部分画出来，再发送。还应约束屏幕边缘，必要时设计物理缓冲 padding 与逻辑可见区域。[^area]

仅在 `flush_cb` 中把 `x2` 扩大，而不补齐有效像素，会造成越界读取或边缘脏数据。

## 8. 高级：Cache 一致性与缓冲区所有权

### 8.1 为什么 CPU 看见的新像素，DMA 可能看不见

在非硬件一致性的平台上，CPU 可以通过 Cache 访问内存，而 DMA 直接访问后端内存。两边可能暂时看到不同内容；`volatile` 不能完成 Cache 写回或失效。ESP32-S3 PSRAM 就需要关注这种访问关系。[^cache]

<div role="img" aria-label="CPU Cache 与 DMA 对内存的访问路径" style="margin:16px 0;padding:16px;border:1px solid var(--background-modifier-border,#ccd2db);border-radius:12px;color:var(--text-normal,#253047);line-height:1.7;">
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px;">
<div style="padding:12px;background:#e8f1ff;color:#173d78;border-radius:8px;"><b>CPU 路径</b><br>CPU → D-Cache → 内存<br>新像素可能尚在 Cache 中</div>
<div style="padding:12px;background:#fff3d8;color:#775017;border-radius:8px;"><b>所有权转移点</b><br>CPU 写完 → clean/writeback<br>DMA 写完 → invalidate 后 CPU 读</div>
<div style="padding:12px;background:#e5f5ed;color:#14583e;border-radius:8px;"><b>DMA 路径</b><br>DMA ↔ 实际内存<br>是否一致由芯片体系结构决定</div>
</div>
</div>

### 8.2 按数据方向执行同步

| 数据方向 | 核心操作 | 还需保证 |
| --- | --- | --- |
| CPU 写，DMA 读 | 提交前 clean/writeback 涉及的 Cache line | 写回完成后才能启动 DMA |
| DMA 写，CPU 读 | 按平台要求准备目标区，完成后 invalidate 再读 | DMA 期间 CPU 不访问目标区；避免脏行回写覆盖 DMA 结果 |
| CPU 写描述符，DMA 读描述符 | 同步描述符后发布所有权 | 地址、长度先有效，再设置可消费状态 |
| DMA2D 写，显示 DMA 读 | 建立硬件完成与后续提交顺序 | 清理可能覆盖目标区的旧 CPU 脏行 |

表格表达的是同步方向。具体 clean/invalidate 组合、屏障和访问限制必须遵守芯片/SDK 契约；有的驱动已代办其中一部分。ESP-IDF 的 `esp_cache_msync()` 区分 C2M 与 M2C 方向。[^cache]

### 8.3 Cache line 对齐要连同内存归属一起设计

设 Cache line 长度为 $L$、地址为 $a$、长度为 $n$，在 $L$ 为 2 的幂时，对齐范围可表达为：

$$
start=\left\lfloor\frac{a}{L}\right\rfloor L,\qquad
end=\left\lceil\frac{a+n}{L}\right\rceil L
$$

但把范围向外扩展后，会包含相邻对象。对共享 Cache line 执行 invalidate，可能丢失旁边对象尚未写回的数据。因此最好让 DMA 缓冲的首尾独占完整 Cache line，并保证整个范围的生命周期与所有权。不能把“允许未对齐”的 API 标志当作正确性保证。[^cache]

对于带 stride 的矩形，可以逐行同步覆盖有效像素的 Cache line，也可以同步一个更大的连续范围。前者调用更多，后者触及更多数据；两种方案都必须保证这些行中的其他字节没有并发写入冲突。

### 8.4 Cache 代价会改变局部刷新的最佳粒度

一个只有 2 B 的像素变化，可能要处理一整条 Cache line。大量离散小矩形的实际成本包括 Cache line、函数调用和描述符维护，而不只是像素数。可在第 2 节的合并模型中加入 $T_{cache}$，比较“多画一点但连续发送”与“极小但碎片很多”的方案。

## 9. 高级：零拷贝、内存放置与 bounce buffer

### 9.1 零拷贝要说明省掉哪一次复制

常见链路可能经历：渲染缓冲 → 格式转换缓冲 → SDK 内部缓冲 → DMA → GRAM。零拷贝优化是让某两个阶段共享同一份有效数据，省掉中间复制。

开始前逐项核对：

| 条件 | 检查问题 |
| --- | --- |
| DMA 可访问 | 该 DMA 主设备能访问这块 SRAM/PSRAM/TCM 吗？ |
| 布局一致 | 格式、字节序、stride、区域起点符合消费者要求吗？ |
| 地址与长度合规 | 满足 DMA 和 Cache 对齐要求吗？ |
| 生命周期充分 | 最后一个消费者结束前，内存会保持有效吗？ |
| 所有权清楚 | CPU、绘制引擎、发送 DMA、扫描 DMA 是否会同时改读？ |
| 驱动行为可见 | SDK 是否仍在内部重新分配并复制？ |

例如 ESP-IDF 5.4.3 的 ESP32-S3 SPI 文档说明，缓冲不满足 DMA 内存和对齐条件时，可能产生临时分配与复制。因此“应用层没有 memcpy”并不能证明传输链路没有复制。[^spi]

### 9.2 按访问方式选择内存

| 内存区域 | 可能优势 | 需要确认的限制 |
| --- | --- | --- |
| 内部 DMA SRAM | 延迟较稳定，常适合发送块 | 容量有限；仍需看具体 DMA 可达性 |
| 外部 PSRAM/SDRAM | 可容纳完整帧与大型资源 | 带宽争用、Cache、突发和刷新开销 |
| TCM/紧耦合内存 | 适合 CPU 的低延迟数据 | 某些 DMA 无法访问 |
| 非缓存 DMA 区 | 简化 CPU/DMA 一致性 | CPU 绘制速度可能下降 |

这些是选型问题，不是固定排序。最好的布局由绘制量、扫描量、DMA 拓扑和实际内存带宽共同决定。

### 9.3 高级折中：PSRAM 大帧缓冲加 SRAM 双 bounce buffer

当大帧必须放在 PSRAM，而外设需要稳定供数时，可使用两个内部 SRAM 小块：发送块 A 的同时，从 PSRAM 把下一段复制到块 B。ESP32-S3 RGB 驱动提供这种模式。[^rgb]

<div role="img" aria-label="大帧缓冲配合两个 SRAM bounce buffer" style="margin:16px 0;padding:16px;border:1px solid var(--background-modifier-border,#ccd2db);border-radius:12px;color:var(--text-normal,#253047);line-height:1.7;">
<div style="display:flex;flex-wrap:wrap;gap:10px;align-items:stretch;">
<div style="flex:1 1 180px;padding:12px;background:#e8f1ff;color:#173d78;border-radius:8px;"><b>PSRAM framebuffer</b><br>存完整画面<br>按块读出</div>
<div style="flex:1 1 180px;padding:12px;background:#fff3d8;color:#775017;border-radius:8px;"><b>SRAM 块 A / B</b><br>A 正在供给 DMA<br>B 正在填入下一块<br>完成后交换角色</div>
<div style="flex:1 1 180px;padding:12px;background:#e5f5ed;color:#14583e;border-radius:8px;"><b>LCD 外设</b><br>按扫描时序消费<br>不等待应用慢慢准备</div>
</div>
</div>

对持续扫描场景，关键约束是最坏情况下的补充速度：

$$
T_{fill,worst}+T_{schedule,worst}<T_{consume}
$$

假设某块能支撑 1 ms 扫描，则只测平均填充 0.5 ms 不够；还要确认中断延迟、Cache miss、其他任务争用时也能及时完成，并保留余量。

bounce buffer 可以吸收短暂带宽抖动，但会增加复制和 CPU 开销，也不能弥补长期平均吞吐不足。ESP32-S3 的该模式还需要关注外部 Cache 不可用的时间段与 Flash 操作配置。[^rgb]

### 9.4 内存带宽要把读和写分别计入

以 800×480、RGB565、60 Hz 为假设：

- 仅一次整帧扫描读：`800 × 480 × 2 × 60 = 46.08 MB/s`。
- 如果 CPU 同时以 60 Hz 完整写帧，再增加约 46.08 MB/s 有效写入。
- 若再做一次整帧复制，额外增加一遍读和一遍写，合计约 92.16 MB/s。

这些只是有效数据量，还没有包括混合时的背景读取、Cache line 搬运和资源取数。多个硬件单元并行工作时，必须看它们争用的内存路径。

## 10. 高级：TE、VSYNC 与无撕裂提交

### 10.1 带 GRAM 屏幕：TE 提供扫描时机参考

主控向 GRAM 写入时，屏幕也可能从同一块 GRAM 扫描。写指针与读指针在一帧内交错，就可能让画面同时出现新旧内容。TE 可帮助选择写入起点，但效果还取决于写入速度、扫描方向、区域位置与控制器配置。[^te]

**设计步骤：**先查 TE 的触发含义和扫描方向，再测 TE 到发送启动的延迟，最后验证目标区域的写入是否避开不安全的读写交叉。

例如假设安全窗口只有 1 ms，某区域传输需要 2 ms，就不能仅凭“收到 TE 后启动”保证整个区域都在该窗口内更新。某些控制器可以利用扫描相位安排更复杂的写入，这需要单独建立时序模型。

一轮刷新分成多个块时，应以整轮更新计划安排 TE 同步；每个块都等下一次 TE，可能把一轮更新拖成多个扫描周期。应在驱动中显式记录本轮开始、块顺序和结束。

### 10.2 持续扫描屏幕：在安全边界切换 framebuffer

典型双 framebuffer 流程：

1. 扫描器读取 `front`，渲染器更新 `back`。
2. `back` 的全部所需绘制、转换和 Cache 同步完成。
3. 提交换帧请求，在硬件允许的 VSYNC/VBlank 边界锁存地址。
4. 确认旧 `front` 不再被扫描器读取，再把它交给下一轮渲染。

VSYNC 中断、地址写入寄存器、地址实际生效，可能是不同事件。必须依据显示驱动的换帧完成语义管理缓冲。只有两个内存数组，但在任意时刻立即改扫描地址，仍可能出现撕裂。[^rgb][^te]

### 10.3 DIRECT 模式的同步与提交边界

`DIRECT` 只重画变化区域，因此两张 framebuffer 轮换时，需要保持未改区域内容正确。使用 LVGL 9.4 自带双缓冲区域同步时，应理解其时机，不要再无条件叠加一套整屏复制。[^setup]

一轮刷新可能包含多个 `flush_cb`。可以结合 `lv_display_flush_is_last()` 在最后一块请求换帧，但前面各次 flush 的完成协议、最终换帧等待和下一张可写缓冲的选择仍须完整实现。把“最后一块已提交”当成“新帧已扫描”会导致错误统计和过早复用。

### 10.4 三缓冲：吞吐、内存与时延的交换

三缓冲可提供一张正在扫描、一张等待显示、一张正在绘制的存储空间。LVGL 9.4 有第三 draw buffer 的配置接口，但驱动仍要实现与实际显示队列一致的生命周期。[^setup]

| 展示策略 | 行为 | 适用场景与代价 |
| --- | --- | --- |
| FIFO | 按顺序显示完整待展示帧 | 帧序稳定；积压会增加交互时延 |
| Mailbox | 用更新的完整帧替换尚未展示的旧帧 | 状态更新更及时；会跳过中间帧 |

这个策略表描述驱动设计选择，不表示 LVGL 自动提供所有展示语义。只能替换尚未被扫描器或 DMA 使用的帧；依赖前帧内容的局部/差分更新，还要先修复基线关系。

## 11. 高级：DMA2D 与多阶段流水线

### 11.1 把像素处理与像素发送分开衡量

DMA2D 一类引擎可以负责填充、二维复制、部分像素格式转换和 Alpha 混合。它减少 CPU 的像素处理负担，但原始像素最终仍要经过显示链路。支持范围由具体硬件与 LVGL draw unit 决定。[^dma2d]

| 工作 | 可以考虑的执行者 | 优化目标 |
| --- | --- | --- |
| 控件布局与绘制任务生成 | CPU / LVGL | 减少不必要布局与失效 |
| 大面积填充、兼容格式的图像混合 | DMA2D 或其他 2D 引擎 | 缩短绘制时间 |
| 带 stride 的搬运、格式转换 | DMA2D/二维 DMA/CPU | 减少 CPU 循环及临时复制 |
| 原始像素发送 | 显示外设 DMA | 降低 CPU 等待并保持链路连续 |

STM32 的 LVGL 9.4 DMA2D draw unit 通过 `LV_USE_DRAW_DMA2D` 启用。不支持的绘制任务仍需其他 draw unit 处理；同时要避免 LVGL 和另一套 flush 代码争用同一个 DMA2D 外设。[^dma2d]

### 11.2 三阶段流水线需要独立资源

设阶段为渲染 $T_r$、转换 $T_c$、发送 $T_t$。有足够缓冲和独立执行资源时，稳态每块输出间隔的理论下界为：

$$
T_{interval}\geq\max(T_r,T_c,T_t)
$$

如果渲染与转换由同一个 CPU 串行执行，则应合并为 $T_r+T_c$，不能继续假设二者完全重叠。若 DMA2D 和显示 DMA 共享内存带宽，二者也可能互相拖慢。

管理每一块时至少记录：源缓冲、目标缓冲、矩形、格式、stride、阶段状态、消费者引用数。只有相关消费者全部完成，才释放相应缓冲。

### 11.3 小任务设置硬件加速门槛

硬件启动、Cache 维护、中断和等待都有固定成本。可以用测量得到的简化模型判断临界面积：

$$
T_{CPU}(A)=aA,\qquad T_{HW}(A)=t_{setup}+bA
$$

当 $a>b$ 时，只有 $A>t_{setup}/(a-b)$ 才开始体现硬件耗时优势。实际模型还应考虑资源是否正忙、任务能否与 CPU 并行；不能只按“用了 GPU”判断性能。

## 12. 进阶：跨处理器传输、压缩与差分

本节是**建立在前述缓冲与同步规则上的协议设计方法**，适用于 LVGL 渲染端和显示端不在同一个处理器的系统。它不是 LVGL 自带的通用远程显示协议。

### 12.1 先比较三种传输内容

| 传输内容 | 优势 | 系统要求 |
| --- | --- | --- |
| 原始像素矩形 | 显示结果容易保持一致，对端只需接收和写入 | 带宽需求大 |
| 压缩像素矩形 | 可降低链路字节数 | 对端解压、解码缓冲与最坏时间可控 |
| 绘图命令或对象状态 | 简单界面可能极大减少数据 | 两端字体、资源、渲染规则与版本一致 |

选择绘图命令意味着把部分渲染职责放到对端，需要定义资源标识、裁剪、坐标、字形和错误恢复语义。对已有像素管线，先加入局部矩形和缓冲复用通常更容易验证。

### 12.2 用收益公式决定是否压缩

设原始数据 $B$、压缩后数据 $B_c$、链路吞吐 $R$，编码和解码耗时分别为 $T_e,T_d$。忽略重叠与附加协议开销时：

$$
T_e+T_d+\frac{B_c}{R}<\frac{B}{R}
$$

才说明压缩缩短了这次更新的总时间。实际还要计入包头、对齐、校验和排队。

例如假设 8,000 B 压缩成 2,000 B，链路为 1 MB/s，则节省 6 ms 传输时间；编码、解码与额外管理合计 2 ms 时，理论净收益约 4 ms。若链路为 20 MB/s，传输只节省 0.3 ms，同样的编码成本就不划算。

RLE 常适合大块纯色或重复数据；纹理、渐变或抗锯齿边缘的压缩率需要实测。可在协议中同时支持原始块与压缩块，根据实际结果选择，并给压缩输出缓冲设置上限。

### 12.3 差分的关键是接收端基线

对于 tile 差分，可以把画面分成固定块，对新旧块做比较，仅发送变化块。成本包括扫描像素、读取旧状态、比较或哈希，以及保存对端状态。

一套可恢复的协议至少应表达：

| 字段或机制 | 用途 |
| --- | --- |
| `frame_id`、`base_frame_id` | 指明本次更新与依赖的基准帧 |
| 矩形坐标、格式、解码后长度 | 约束目标范围与内存大小 |
| 包/块序号与校验 | 检测丢包、重复和数据错误 |
| ACK 与接收信用量 | 确认进度并限制发送中的数据 |
| 全量重同步 | 对端重启或基线丢失后恢复 |

如果块保存的是“当前完整 tile”，覆盖写入较容易；如果传的是相对旧内容的 XOR 或操作增量，就必须精确匹配基线。哈希相同也不天然证明内容相同，需按可接受风险选择更可靠的比较或复核。

### 12.4 分清传输 ACK、释放 ACK 与展示 ACK

对端收到数据，不一定已经写入 framebuffer；写入 framebuffer，也不一定已经显示。可分别定义：

- `RECEIVED`：数据通过校验并进入对端拥有的存储。
- `RELEASED`：某个共享缓冲已不再被对端消费者读取。
- `PRESENTED`：该帧按定义的显示边界生效。

共享内存方案尤其需要 `RELEASED` 或等价的所有权归还机制。发送端必须对像素和描述符完成 Cache 同步，再发布描述符并触发通知；接收端按自身体系结构同步后读取。内存屏障、Cache 同步、消息通知分别解决不同问题，不能互相替代。

## 13. 进阶：自适应策略与有界调度

### 13.1 根据面积、碎片数和固定成本做选择

同一界面可能同时包含小数字变化、列表滚动和整屏切换。固定策略未必适合所有场景。

| 观测结果 | 可以评估的策略 | 需要同时观察 |
| --- | --- | --- |
| 脏区域小、数量少 | 局部发送 | 实际发送面积是否被对齐放大 |
| 矩形很碎、启动时间明显 | 合并邻近区域或按条带发送 | 多发像素与新增渲染量 |
| 大部分画面变化 | 比较整帧路径与局部路径 | 同步复制、Cache 与启动开销 |
| 渲染快而链路长期满载 | 合并过期状态，降低生成频率 | 输入到可见的延迟 |
| 外存出现供数不足 | 调整块大小、资源调度或像素时钟 | 最坏补充时间与画面稳定性 |

对于命令式局部传输，可用估计模型：

$$
T_{partial}\approx N_{rect}t_0+\frac{B_{partial}}{R}+T_{pack}+T_{cache}
$$

与整帧策略的成本比较。这个判断逻辑不意味着可以在 `flush_cb` 随意改 LVGL 渲染模式；运行时切换还涉及缓冲容量、有效内容和同步状态，应在没有在途事务的明确边界执行。

### 13.2 引入滞回，避免策略来回切换

例如可把“连续若干轮大面积变化后采用整帧策略、连续若干轮低面积变化后回到局部策略”作为实验方案。两个门槛应分开，具体比例从测量中选取。

固定的“脏区域超过 50% 就整屏刷”只能作为初始假设；不同事务开销、像素格式和内存路径会改变交叉点。

### 13.3 用有限队列控制交互时延

假设一帧发送需要 30 ms，前面已经排队 4 帧，即使渲染很快，新输入也可能先等待约 120 ms 才轮到发送。

把队列限制在能满足交互目标的长度，并区分数据语义：可覆盖的状态可以合并成最新值；按键事件、日志和有顺序依赖的协议操作不能随意丢弃。任何正在被 DMA 引用的像素块，都不属于可直接替换的待处理数据。

### 13.4 设置单块占用预算

假设共享 SPI 的其他设备最多允许等待 $T_{budget}$，有效吞吐为 $R$、每块固定成本为 $t_0$，则理想化的块大小上限为：

$$
B_{chunk}\leq R(T_{budget}-t_0)
$$

例如假设预算 2 ms、固定开销 0.1 ms、有效吞吐 4 MB/s，则单块应不超过约 7,600 B。RGB565、宽 320 时约为 11 个完整像素行，还应为调度抖动留余量。

这个上限要求驱动确实在块边界释放总线，并让其他设备获得服务。连续排队或持续持有总线会让单块预算失去意义。

## 14. 实践顺序、验收指标与排障

### 14.1 推荐的逐级实验

| 顺序 | 本轮只改变什么 | 主要验收证据 |
| --- | --- | --- |
| 1 | 建立基线、记录传输字节与时间线 | 带宽算式与波形基本对应 |
| 2 | 去掉重复状态更新，启用合理局部刷新 | 同场景每秒像素字节下降 |
| 3 | 把碎事务改成批量像素传输 | 总线空闲间隔减少 |
| 4 | 增加异步 DMA 和第二缓冲 | 看到绘制与传输重叠，画面正确 |
| 5 | 调整块行数、stride、内存位置 | 吞吐、首块延迟、RAM 找到合理平衡 |
| 6 | 处理 Cache 和多消费者生命周期 | 并发负载下无旧像素、错行、越界复用 |
| 7 | 按硬件加入 TE 或 VSYNC 提交 | 动态画面无可见撕裂，时延可接受 |
| 8 | 引入 DMA2D、压缩或自适应调度 | 端到端指标改善，最坏情况可控 |

### 14.2 统一测试场景

建议固定亮度、总线时钟、渲染模式、缓冲大小和后台负载，分别运行：

1. **小区域数字更新：**观察局部刷新是否真正减少发送量。
2. **大面积列表滚动：**观察持续吞吐与内存带宽。
3. **整屏切换或动画：**观察最大更新量和同步行为。
4. **窄条、奇数宽度与屏幕四角：**检查 stride、坐标闭区间、对齐和最后一块。
5. **同时进行资源读取或通信：**观察外存争用、调度延迟和供数不足。
6. **注入提交失败或超时：**检查缓冲能否安全回收并恢复刷新。

有必要时用高速摄影或光电测量验证实际可见时间；LVGL 计数、DMA 回调计数与屏幕真正显示的新帧数应分别记录。

### 14.3 报告至少保留这些指标

| 指标 | 意义 |
| --- | --- |
| 有效像素 B/s 与总线上实际 B/s | 区分有效数据、协议开销和重复发送 |
| 每轮刷新面积、块数、矩形数 | 判断刷新粒度是否合理 |
| 渲染/转换/等待/传输耗时 | 判断优化是否移动了瓶颈 |
| CPU 占用、RAM 峰值 | 判断吞吐收益的资源代价 |
| 端到端时延 P50/P95 与最大值 | 判断交互体验和抖动 |
| 在途队列峰值、丢弃的过期状态数 | 判断背压策略 |
| 撕裂、供数不足、DMA 错误、恢复次数 | 判断稳定性 |

### 14.4 根据症状缩小排查范围

| 症状 | 优先核查 |
| --- | --- |
| 颜色整体异常 | 像素格式、RGB/BGR、字节序 |
| 每行逐渐偏移 | stride、有效行宽、区域坐标边界 |
| 偶发旧图或局部随机像素 | Cache 同步、缓冲过早复用、数据竞争 |
| 开 DMA 后偶发花屏 | DMA 可达性、对齐、完成语义、事务描述符寿命 |
| 两个缓冲但没有变快 | 是否异步、是否仍阻塞、是否争用内存带宽 |
| 刷新逐渐停止 | flush 完成通知遗漏、等待信号丢失、错误路径未收尾 |
| 画面撕裂但像素本身正确 | 扫描与写入同步、换帧地址生效时机 |
| 外存忙时画面移位或闪烁 | LCD 供数不足、bounce buffer 填充超时 |
| 统计 FPS 很高但操作迟钝 | 队列积压、统计的是提交次数而非展示次数 |

> [!summary] 完成一项优化的判据
> 同一场景下，目标指标改善，画面和时序仍正确；增加的 RAM、CPU 或协议复杂度有清楚的收益。随后再进入下一层优化。

## 参考资料

以下为正文使用的官方文档。LVGL 示例以 9.4 为基准；使用其他版本时核对头文件、回调语义和驱动实现。成本模型、数值算例、协议字段及实验步骤属于本文的工程推导。

[^setup]: LVGL 9.4，Setting Up Your Display(s)：https://docs.lvgl.io/9.4/details/main-modules/display/setup.html 。渲染模式、缓冲、flush 完成与等待回调。
[^color]: LVGL 9.4，Color Format：https://docs.lvgl.io/9.4/details/main-modules/display/color_format.html 。像素格式、RGB565 字节交换与 I1 布局。
[^area]: LVGL 9.4，Constraints on Redrawn Area：https://docs.lvgl.io/9.4/details/main-modules/display/redraw_area.html 。失效区域对齐事件。
[^thread]: LVGL 9.4，Threading Considerations：https://docs.lvgl.io/9.4/details/integration/overview/threading.html 。UI 线程约束与 flush 完成通知例外。
[^dma2d]: LVGL 9.4，STM32 DMA2D：https://docs.lvgl.io/9.4/details/integration/chip_vendors/stm32/dma2d_gpu.html 。二维像素处理、draw unit 与外设争用约束。
[^spi]: ESP-IDF 5.4.3 / ESP32-S3，SPI Master Driver：https://docs.espressif.com/projects/esp-idf/en/v5.4.3/esp32s3/api-reference/peripherals/spi_master.html 。事务方式、DMA 缓冲要求与总线占用。
[^cache]: ESP-IDF 5.4.3 / ESP32-S3，Memory Synchronization：https://docs.espressif.com/projects/esp-idf/en/v5.4.3/esp32s3/api-reference/system/mm_sync.html 。Cache 同步方向、对齐与共享 Cache line 风险。
[^rgb]: ESP-IDF 5.4.3 / ESP32-S3，RGB Interfaced LCD：https://docs.espressif.com/projects/esp-idf/en/v5.4.3/esp32s3/api-reference/peripherals/lcd/rgb_lcd.html 。PSRAM framebuffer、双缓冲、bounce buffer 与供数不足。
[^te]: Espressif ESP-IoT-Solution，Detailed Explanation of LCD Screen Tearing：https://docs.espressif.com/projects/esp-iot-solution/en/latest/display/lcd/lcd_screen_tearing.html 。GRAM 读写关系与不同接口的防撕裂方式；该页面使用 latest 路径，查阅日期为 2026-11-26。
