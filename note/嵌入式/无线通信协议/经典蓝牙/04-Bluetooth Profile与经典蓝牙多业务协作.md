---
tags:
  - 嵌入式
  - 无线通信协议
  - 经典蓝牙
  - Bluetooth
---

# Bluetooth Profile 与经典蓝牙多业务协作

## 1. 什么是 Bluetooth Profile

不同厂商的蓝牙耳机连上手机后，通常不用安装专用 App 就能听歌、切歌、接电话。手机和耳机能理解彼此的命令，靠的是 Bluetooth SIG 定义的标准应用规范。熟悉的 **SPP 也是一种 Profile**。

Bluetooth Profile（应用规范）约定了完成一项业务时，双方分别扮演什么角色、使用哪些协议、按什么顺序交互，以及必须支持和可以选配的功能。比如 RFCOMM 提供串口式数据通道，SPP 用它传应用数据，HFP 用它传电话控制指令。

| Profile | 英文全称 | 中文含义 | 典型设备 |
|---|---|---|---|
| SPP | Serial Port Profile | 串口配置规范 | MCU、工业设备 |
| A2DP | Advanced Audio Distribution Profile | 高级音频分发规范 | 蓝牙耳机、音箱 |
| AVRCP | Audio/Video Remote Control Profile | 音视频遥控规范 | 蓝牙耳机、车机 |
| HFP | Hands-Free Profile | 免提通话规范 | 耳机、智能眼镜 |
| HSP | Headset Profile | 耳机规范 | 早期蓝牙耳机 |
| HID | Human Interface Device Profile | 人机接口设备规范 | 键盘、鼠标 |
| PBAP | Phone Book Access Profile | 电话簿访问规范 | 车机 |
| MAP | Message Access Profile | 消息访问规范 | 车机 |
| OPP | Object Push Profile | 对象推送规范 | 文件传输 |
| PAN | Personal Area Networking Profile | 个人局域网规范 | 蓝牙网络共享 |
| GAP | Generic Access Profile | 通用访问规范 | 各类蓝牙设备 |
## 2. Profile 在协议栈中的位置

**Protocol 定义数据怎么传，Profile 约定如何组合协议完成业务。** 从眼镜应用向下看，经典蓝牙的数据路径可以分成以下几层。

<table style="width:100%">
<tr><th>层次</th><th>代表组件</th><th>职责</th></tr>
<tr><td>Application</td><td>音乐、通话、AI</td><td>处理按键、界面和业务策略</td></tr>
<tr style="background:rgba(45,160,220,.15)"><td>Profile</td><td>SPP、A2DP、AVRCP、HFP</td><td>规定角色、流程、必选与可选能力</td></tr>
<tr><td>Protocol</td><td>RFCOMM、AVDTP、AVCTP</td><td>提供串口、音视频流和遥控传输机制</td></tr>
<tr><td>L2CAP</td><td>逻辑通道</td><td>复用数据、分段与重组</td></tr>
<tr style="background:rgba(225,150,45,.14)"><td>HCI</td><td>Host ↔ Controller</td><td>传递命令、事件和数据</td></tr>
<tr><td>Controller</td><td>LMP、Baseband</td><td>管理链路、调度传输与重传</td></tr>
<tr><td>PHY</td><td>Radio</td><td>收发无线信号</td></tr>
</table>

### 同一副眼镜上的五条数据路径

<table style="width:100%;text-align:center">
<thead><tr><th>手机</th><th>业务与方向</th><th>眼镜</th><th>承载路径</th></tr></thead>
<tbody>
<tr><td>App</td><td>↔ SPP 自定义数据</td><td>业务程序</td><td>RFCOMM → L2CAP → ACL</td></tr>
<tr style="background:rgba(45,160,220,.12)"><td>Source</td><td>→ A2DP 媒体音频</td><td>Sink</td><td>AVDTP → L2CAP → ACL</td></tr>
<tr style="background:rgba(45,160,220,.12)"><td>Target</td><td>← AVRCP 下一首</td><td>Controller</td><td>AVCTP → L2CAP → ACL</td></tr>
<tr style="background:rgba(225,150,45,.14)"><td rowspan="2">AG<br>音频网关</td><td>↔ HFP 电话控制</td><td rowspan="2">HF<br>免提设备</td><td>RFCOMM → L2CAP → ACL</td></tr>
<tr style="background:rgba(225,150,45,.14)"><td>↔ HFP 双向语音</td><td>SCO / eSCO</td></tr>
</tbody></table>

中间的箭头表示示例数据的方向，最右列从上到下列出协议层次。同一对设备可以共用一条 ACL 链路，L2CAP 把不同通道的数据交给对应协议。通话语音另用同步链路。

## 3. SPP · 手机如何调节眼镜亮度

假设手机和眼镜约定了下面的应用帧。字段来自原回复的示例，实际传输时还要约定字节序、有效载荷长度和 CRC 覆盖范围。

| 帧头 | 命令 | 长度 | 数据 | 校验 |
| --- | --- | --- | --- | --- |
| `uint8_t head` | `uint8_t cmd` | `uint16_t length` | `uint8_t data[64]` | `uint16_t crc` |

```c
#define CMD_SET_BRIGHTNESS  0x01
#define CMD_SET_VOLUME      0x02
#define CMD_GET_BATTERY     0x03
#define CMD_START_RECORD    0x04
```

手机把 `cmd` 设为 `0x01`，在 `data` 中放入亮度值。眼镜收到完整帧并校验通过后，按双方约定执行调光。另一台支持 SPP 的设备也能收取字节，但只有实现了这套命令表才能理解 `0x01`。

典型流程是服务端通过 SDP 公布服务 UUID 和 RFCOMM 通道号，客户端查询后打开通道。SPP 提供连续字节流，一次写入可能分多次收到。应用需要自己定义帧边界，例如用长度字段判断一帧是否收齐。

详见 [[02-SPP应用层开发与关键配置]]。

## 4. A2DP · 手机如何把音乐送到眼镜

**为什么不直接用 SPP 发音乐？** 调用 `spp_send(audio_data, audio_length)` 可以发送音频字节。要让手机里的任意播放器都能把声音送到眼镜，还得解决系统音频路由、编解码与采样率协商、缓存、时钟同步、延迟、丢包和跨设备兼容等问题。

A2DP 让手机把眼镜识别为媒体音频输出设备。手机作为 Source（SRC），眼镜作为 Sink（SNK），通过 AVDTP 协商编码和参数。典型的单向播放路径如下。

```mermaid
flowchart LR
    A[手机 PCM] --> B[SBC 或 AAC 编码] --> C[AVDTP 媒体流] --> D[眼镜缓冲与解码] --> E[PCM 输出到扬声器]
```

原回复以 `PAL_SYSTEM_EVENT_A2DP_STATE` 为例，说明平台层如何向应用报告媒体流状态。

## 5. AVRCP · 眼镜如何控制手机切歌

眼镜按下按键时是遥控端 Controller（CT），手机是执行命令的 Target（TG）。AVCTP 承载遥控命令和响应。这里的 Controller 指遥控角色，协议栈里的 Bluetooth Controller 负责底层无线通信。

| 操作 | AVRCP 命令 | 原回复中的 PAL 枚举 |
| --- | --- | --- |
| 播放 | Play | `PAL_MEDIA_PLAY` |
| 暂停 | Pause | `PAL_MEDIA_PAUSE` |
| 下一首 | Forward | `PAL_MEDIA_NEXT` |
| 上一首 | Backward | `PAL_MEDIA_PREVIOUS` |

手机切歌后，眼镜可以用 `GetPlayStatus` 查播放状态和进度，用 `GetElementAttributes` 读歌名与歌手，用 `RegisterNotification` 订阅变化。元数据、通知和绝对音量等能力取决于双方支持情况。

> [!tip] 播放图标看哪个状态？
> A2DP Streaming 表示媒体流正在传输，导航播报也可能触发它。播放器的播放或暂停图标应优先依据 AVRCP 返回的播放状态。

详见 [[03-A2DP音频传输与开发基础]]。

## 6. HFP 为什么要分两条路径

手机是 Audio Gateway（AG），眼镜是 Hands-Free Unit（HF）。双方先通过 RFCOMM 交换 AT 指令和状态，建立服务级连接（SLC）。待机时可以一直保留 SLC，等需要传语音时再建立 SCO 或 eSCO。

```mermaid
sequenceDiagram
    participant P as 手机 AG
    participant G as 眼镜 HF
    Note over P,G: HFP 控制已连接，A2DP 正在传音乐
    P->>G: RING 来电提示
    G->>P: ATA 接听
    Note over P,G: 典型策略为暂停媒体，将音频路由切到通话
    P->>G: SCO/eSCO 对方语音
    G->>P: SCO/eSCO 麦克风上行
    G->>P: AT+CHUP 挂断
    Note over P,G: 释放语音链路，按通话前状态恢复媒体
```

图中省略了命令响应和状态上报。支持带内铃声时，手机也可能在接听前建立语音链路。

SCO 和 eSCO 为语音保留周期性的传输机会。SCO 不重传，eSCO 可以在有限时间内重传。常见语音编码有 CVSD（8 kHz 窄带）、mSBC（16 kHz 宽带），双方支持时还可使用 LC3-SWB（32 kHz 超宽带）。电脑启用耳机麦克风后，系统可能从 A2DP 切到 HFP，听到的音质也会随之改变。

## 7. 其他常用 Profile

| 需求 | 规范 | 眼镜或手机上的例子 |
| --- | --- | --- |
| 把镜腿当遥控器 | HID | 前后滑动映射左右方向键，双击发送 Enter |
| 来电显示姓名 | PBAP | HFP 提供来电状态和可能的号码，经授权读取电话簿并匹配姓名，最后由 LVGL 显示 |
| 收发消息 | MAP | 获取消息列表、内容与新消息通知，具体范围由手机决定，微信和 QQ 通知未必可用 |
| 发送图片、名片 | OPP | 通过 OBEX 交换对象 |
| 共享手机网络 | PAN | 通过 BNEP 承载网络数据 |

## 8. 多个 Profile 同时运行时，如何判断“已连接”

以听歌时等待来电为例，同一台手机对应的状态可以同时如下。

| 状态 | 当前值 | 能说明什么 |
| --- | --- | --- |
| ACL | Connected | 基础数据链路已建立 |
| SPP | Connected | App 可以收发业务数据 |
| A2DP | Connected | 媒体服务已连接 |
| A2DP Streaming | True | 媒体流正在传输 |
| AVRCP | Connected | 媒体控制通道已建立 |
| HFP SLC | Connected | 可以交换电话状态与指令 |
| HFP Call | Idle | 当前没有通话 |
| SCO/eSCO | Disconnected | 当前没有同步语音链路 |

按设备分别保存各 Profile 的连接和业务状态。排查故障时，从缺失的功能找到对应路径。

- **能听歌，无法切歌**。检查 AVRCP 连接、CT/TG 角色，以及手机有没有响应按键命令。
- **能接听，对方听不到声音**。检查 SCO/eSCO 是否建立，再沿麦克风采集、音频路由、上行编码逐段检查。
- **挂断后没有恢复音乐**。先确认来电前是否正在播放，再看媒体流是否恢复、扬声器路由是否切回。

## 9. 经典蓝牙和 BLE 的关系

| 维度 | 经典蓝牙 BR/EDR | BLE |
| --- | --- | --- |
| 基础访问与数据复用 | GAP、L2CAP | GAP、L2CAP |
| 服务发现 | SDP | GATT 服务发现 |
| 自定义通信 | SPP / RFCOMM 字节流 | Service 和 Characteristic |
| 标准输入 | HID | HOGP |
| 音频与控制 | A2DP、AVRCP、HFP | LE Audio 相关规范 |
| Host 与 Controller 接口 | HCI | HCI |
| 底层链路管理 | LMP 等 | LL |

在 BLE 中，双方可以约定 Service UUID、Characteristic UUID、数据格式和 Read、Write、Notify、Indicate 的使用流程。标准 Profile 同样会规定这些行为，例如心率监测 HRP、血糖监测 Glucose Profile。LE Audio 体系中还可以分别学习基础音频 BAP、媒体控制 MCP、通话控制 CCP 和音量控制 VCP。

## 10. 从 SPP 到智能眼镜音频系统的学习路线

| 阶段 | 按顺序学习 | 学完能回答的问题 |
| --- | --- | --- |
| 1–3 基础连接 | ① Host、Controller、HCI → ② ACL、SCO、eSCO、L2CAP → ③ GAP、SDP、配对与连接管理 | 手机找到眼镜、完成配对后，怎样发现可用服务？ |
| 4–5 数据与音乐 | ④ RFCOMM、SPP → ⑤ A2DP、AVDTP、SBC、AAC | 手机发一条亮度命令和播放一首歌，分别经过哪些环节？ |
| 6–7 遥控与通话 | ⑥ AVRCP、AVCTP → ⑦ HFP、AT 指令、语音链路 | 为什么眼镜可以接听电话，对方却可能听不到声音？ |
| 8–9 系统调度 | ⑧ 音频路由、DSP、缓存、时钟同步 → ⑨ 多设备连接、低功耗、蓝牙共存 | 来电时谁暂停媒体、切换麦克风、释放和恢复资源？ |
| 10 LE Audio | ⑩ ISO、LC3 | LE Audio 如何承载等时音频？ |

> [!question] 综合场景
> BES1700 眼镜同时进行 SPP 投屏、A2DP 音乐播放和 BLE 数据同步，突然有电话打进来。沿着来电、接听、挂断三个时刻，分别追踪 Controller 的无线时隙、RTOS 的任务与缓冲区，以及 DSP 和麦克风的占用情况。

先读 [ESP-IDF 经典蓝牙 Profiles and Protocols](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/classic-bt/profiles-protocols.html) 了解依赖关系，再到 [Bluetooth SIG 规范库](https://www.bluetooth.com/specifications/specs/) 查各角色的必选功能和交互流程。

相关笔记 · [[01-经典蓝牙协议与开发基础]] · [[01-蓝牙入门]] · [[蓝牙音频方案全景]]

来源 · [ChatGPT 对话中的 Bluetooth Profile 讲解](https://chatgpt.com/c/6b2a1976-c7b8-83ee-b9cf-9535e39726d8)
