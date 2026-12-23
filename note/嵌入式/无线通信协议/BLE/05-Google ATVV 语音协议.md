---
date: 2026-12-22
tags: [嵌入式, 无线通信协议, BLE, 蓝牙音频, AndroidTV, ATVV]
aliases: [ATVV, ATV Voice Service, Android TV Voice, Google Voice over BLE]
---


# Google ATVV 语音协议

ATVV（ATV Voice Service）是 Android TV 遥控器通过 BLE GATT 向电视传送语音的协议。**电视写入命令，遥控器分别通过两个通知通道返回状态和音频。**

## 三个通信通道

遥控器是 GATT Server，电视是 GATT Client。服务 UUID 为 `ab5e0001-5a21-4f05-bc7d-af01f617b664`。三个特征的 UUID 仅前 8 位不同，TX、RX 以电视为参照。

| 特征 | UUID 前缀 | 方向 | 用途 |
|---|---|---|---|
| TX | `ab5e0002` | 电视 → 遥控器 · Write | 查询能力、开麦、关麦 |
| CTL | `ab5e0004` | 遥控器 → 电视 · Notify | 能力响应、语音请求、录音状态 |
| RX | `ab5e0003` | 遥控器 → 电视 · Notify | 压缩音频数据 |

## 一次语音会话

以 ATVV 0.4 为例，电视先订阅 CTL 和 RX，再查询遥控器支持的音频格式。图中报文用十六进制表示。

```mermaid
sequenceDiagram
    participant T as 电视
    participant R as 遥控器
    T->>R: 订阅 CTL 和 RX
    T->>R: TX · 0A GET_CAPS 查询能力
    R-->>T: CTL · 0B GET_CAPS_RESP 返回能力
    Note over R: 用户按下语音键
    R-->>T: CTL · 08 START_SEARCH 请求语音搜索
    T->>R: TX · 0C 00 01 MIC_OPEN 开麦
    R-->>T: CTL · 04 AUDIO_START 开始录音
    loop 录音期间
        R-->>T: RX · ADPCM 音频数据
    end
    T->>R: TX · 0D MIC_CLOSE 关麦
    R-->>T: CTL · 00 AUDIO_STOP 录音结束
```

**按键请求和开麦是两步。** 遥控器发出 `08` 请求语音搜索，电视用 `0C` 指定编码并请求开麦。遥控器用 `04` 确认启动，随后通过 RX 上传音频。

## 怎样读能力响应

[G20S Pro 抓包](https://github.com/b0o/ATVVoice/blob/main/docs/research/report.md#get_caps-handshake-works) 中，电视写入 `0A 00 01 00 01`，遥控器通过 CTL 返回以下 9 字节。

| `0B` | `00 04` | `00 01` | `00 86` | `00 14` |
|---|---|---|---|---|
| 能力响应 | 版本 0.4 | 8 kHz ADPCM | 134 字节/帧 | 声明每次 20 字节 |

编码字段按大端序传输，因此选用 `0x0001` 时，完整开麦命令是 `0C 00 01`。实际每次通知的长度还要看设备和协商后的 ATT MTU。

> [!note] 版本差异
> [Google 遥控器参考固件](https://android.googlesource.com/platform/hardware/google/atv/refDesignRcu/realtek/+/refs/heads/master/src/app/google_rcu/voice_module/voice.c#904) 中，1.0 将响应的第 4、5 字节分别用于编码掩码和交互模式。解析时先读版本，再按对应格式拆包。
