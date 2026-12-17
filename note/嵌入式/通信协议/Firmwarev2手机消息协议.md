---
title: Firmwarev2 手机消息协议
date: 2026-12-11
tags: [嵌入式, 通信协议, Firmwarev2, BLE, MessagePack, PAL]
aliases: [Firmwarev2底层协议, Firmwarev2手机通道]
---

# Firmwarev2 手机消息协议

当前 RxAIG2 真机通路使用 **V1 业务报文 + MessagePack 序列化 + FM 分片 + 加密 BLE GATT**。PAL 在眼镜内部提供完整报文、连接通知和收发队列；应用负责解码、业务路由及应答。

![[image/Firmwarev2手机消息协议.png]]

[[Excalidraw/Firmwarev2手机消息协议.excalidraw|打开可编辑 Excalidraw]] · [[Excalidraw/Firmwarev2-Platform整体架构.excalidraw|Platform 整体架构]] · [[嵌入式/通信协议/MessagePack|MessagePack 编码原理]]

## 沿一条请求读完整链路

1. 手机是 **BLE Central / GATT Client**，眼镜是 **Peripheral / GATT Server**。手机建立加密连接，发现消息特征并向其 CCCD 写入 `02 00`，此时后端才向 PAL 报告消息通道 `CONNECTED`。
2. 手机将下面的对象编码成完整 MessagePack，再切成 FM 分片，依次使用 **Write with Response** 写入眼镜。每次写入的 value 长度为 9–20 字节。
3. RxAIG2 后端按 `Total` 和 `Offset` 重组，收齐后将完整字节复制到 PAL RX 队列。应用 `pal_message_receive()` 得到完整载荷与本地连接元数据。
4. 应用使用 **MPack v1.1.1** 解码，按 `id / biz / cmd` 路由。当前 `tests/demo/phone_message/` 实现 `DeviceInfo` 查询；ACK/NAK 沿用请求的 `id、seq、biz、cmd`。
5. 应用将已编码应答提交 PAL TX 队列。受理成功后 PAL 持有副本，后端按受理顺序通过常驻 SDK 线程逐片调用 `bt_gatts_indicate()`，手机收到并重组 **Indication** 后解码业务应答。

`pal_init()` / `pal_deinit()` 管理一项手机消息服务，内部用 `ops + context` 适配后端。应用借用 RX/TX 句柄。协议实现和业务示例通过 `--demo phone_message` 显式选择，默认 `app/main.c` 保持通用入口。

### 业务对象与实际字节

下面是 `id=0 / DeviceInfo / getAll` 的可靠数据请求。JSON 仅用于阅读，实际发送 MessagePack：

```json
{"id":0,"payload":{"seq":1,"type":128,"biz":"DeviceInfo","cmd":"getAll","data":{}}}
```

按此键序和最短编码，这条请求为 **58 字节**：

```text
82 A2 69 64 00 A7 70 61 79 6C 6F 61 64 85 A3 73 65 71 01 A4
74 79 70 65 CC 80 A3 62 69 7A AA 44 65 76 69 63 65 49 6E 66
6F A3 63 6D 64 A6 67 65 74 41 6C 6C A4 64 61 74 61 80
```

由此生成 5 个 FM 分片，载荷分别为 `12、12、12、12、10` 字节，偏移为 `0、12、24、36、48`；每片的 `Total` 均为 58。首片完整 20 字节：

```text
46 4D 01 00 3A 00 00 00 82 A2 69 64 00 A7 70 61 79 6C 6F 61
```

其中 `46 4D` 是 ASCII `FM`，`01` 是封装版本，`00` 是 MsgPack kind，`3A 00` 是小端总长 58，`00 00` 是小端偏移 0。固定头部为 8 字节；本例 5 个 GATT value 共 98 字节，尚未计入 ATT、L2CAP 与链路层开销。业务等价的 MessagePack 对象可因键序或整数编码宽度不同而产生不同字节数。

图中业务 `type` 用十六进制表示：`0x00` 数据、`0x01` ACK、`0x02` NAK、`0x03` 握手、`0x04` 心跳、`0x80` 可靠数据。`payload.seq` 是业务请求序号；FM 分片自身靠字节 `Offset` 校验顺序。

## GATT、完成阶段与连接边界

| 项目 | 当前约定 |
| --- | --- |
| 服务 UUID | `11111111-1111-1111-1111-111111111111` |
| 消息特征 UUID | `33333333-3333-3333-3333-333333333333` |
| 方向 | 手机写入使用 Write with Response；眼镜发送使用 Indication |
| CCCD | `02 00` 开启，`00 00` 关闭；一次仅一个 peer 订阅消息通道 |
| 安全 | 消息写入与 CCCD 要求 BLE 加密；验证工具请求系统配对。当前配置未要求 MITM/PIN 认证 |
| 分片及整包 | 每片固定最多 20 字节，其中最多 12 字节载荷；完整报文 1–4096 字节。当前实现未随协商 MTU 扩大片长 |
| 格式能力 | RxAIG2 当前支持可靠 MsgPack；RAW 与不可靠传输要求返回 `PAL_ENOTSUP` |

**判断结果时，要明确观察到哪一层。** `enqueue` 返回 `PAL_OK` 表示本地队列已受理并复制载荷。RxAIG2 的最终 `done` 报告 SDK 同步提交结果，成功阶段为 `DISPATCHED`，`bytes_processed` 只累计已成功提交的 MsgPack 载荷字节，不含片头。后续片失败时可能保留部分字节数并同时报告错误。

ATT 自身有确认机制；当前 SDK 完成回调缺少 PAL 请求编号，后端尚未用它证明完整报文 `TRANSFERRED`。业务结果由对端 MessagePack ACK/NAK 与命令结果表达。H6 的 `send2host` 固定返回 `void`，正常返回只报告 `DISPATCHED`，未知处理字节数为 0。

`connection_id`、PAL 请求编号和 `discontinuity` 都是**设备内部服务元数据**，不写入 FM 片头。每次新订阅分配新代次；同一 peer 重复启用有效订阅保持代次。断开或退订会清理后端半包，PAL 丢弃本地未交付的旧代 RX，使旧代待发请求以 `PAL_ENOTCONN` 结束。SDK 内部排队数据跨同地址物理重连的隔离仍缺完整保证，当前保证范围是本地重组、PAL 队列与每片提交前校验。

## 平台接入与实际验证范围

- **RxAIG2：**当前可用的设备通路。2026-12-10 已用 Windows Python/Bleak 客户端连接真实 RxAIG2，完成请求应答、多片报文、半包断开重连及两轮 PAL 生命周期验证；实体手机与 APK 尚未验证。
- **H6：**复用 SDK `send2host` 和 Q-8 连接状态，默认关闭；编译和 SDK 静态边界核对已完成，目标底包与真机验证待完成。接收载荷缺少可证明的连接代次归属，当前按接收丢失处理。
- **Linux：**进程内可控连接及完整报文注入，用于协议、队列和生命周期验证，当前没有手机网络监听。
- **Web：**手机消息服务关闭，显示与输入演示可用。

RxAIG2 原有 `22222222-2222-2222-2222-222222222222` 特征继续承载 `AA 55` 旧二进制命令帧，与新增 `3333…` MsgPack 特征各自处理。图中 FM 头只描述本项目的 RxAIG2 消息封装；H6 的线上封装由其 SDK 管理。

## 源码与证据

笔记按 `feat/phone-message-service` 中已提交的手机消息实现核对，绘制时 HEAD 为 `bbf483b`；手机消息主体提交为 `d1bc1d9`。证据中的硬件验证日期为 2026-12-10，2026-12-11 的演示目录整理仅重新构建验证。

| 内容 | 当前工作树文件 |
| --- | --- |
| 服务设计、五项公共 API、队列和生命周期 | [手机消息服务设计](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/docs/platform/03-手机消息服务/README.md) · [pal/message.h](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/platform/include/pal/message.h) |
| FM 分片、权限、订阅代次和 SDK 完成结果 | [RxAIG2 通道说明](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/docs/platform/03-手机消息服务/RxAIG2-SDK.md) · [RxAIG2 message.c](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/platform/ports/rxaig2/message.c) |
| 编解码、V1 字段及 DeviceInfo 应答 | [应用协议说明](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/tests/demo/phone_message/protocol/README.md) · [message.h](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/tests/demo/phone_message/protocol/message.h) |
| 对端切片、重组与业务应答匹配 | [BLE 验证客户端](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/tools/phone_message_ble.py) |
| H6 SDK 发送缓冲和接收来源边界 | [H6 SDK 边界](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/docs/platform/03-手机消息服务/H6-SDK.md) |
| MPack v1.1.1、固定提交及许可证 | [MPack 来源](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/components/mpack/SOURCE.md)，固定提交 `79d3fcd3e04338b06e82d01a62f4aa98c7bad5f7` |
| 主机编译和真实设备验证记录 | [实施验证](file://wsl.localhost/Ubuntu-26.04/home/jasper/.codex/worktrees/firmwarev2-message/Firmwarev2/docs/platform/03-手机消息服务/VALIDATION.md) |