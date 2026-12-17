---
title: MessagePack：二进制序列化与嵌入式通信
date: 2026-12-10
tags: [嵌入式, 通信协议, 序列化, MessagePack]
aliases: [msgpack, MessagePack 二进制序列化]
---

# MessagePack：二进制序列化与嵌入式通信

MessagePack 把整数、字符串、数组和映射等结构化数据编码成字节，C、Python、JavaScript 等语言可以用各自的库读写同一份负载。嵌入式设备可以把这份负载放进 SPP 或 UART 的应用帧。应用协议同时约定帧怎么接收，以及字段的含义和取值范围。

## 逐字节看一条设备状态

同一条状态用紧凑 JSON 写成下面这样，占 **48 字节**。JSON 把 `25` 写成两个 UTF-8 字节 `32 35`，MessagePack 可以用一个字节 `19` 表示整数 25。

```json
{"temperature":25,"battery":80,"connected":true}
```

按相同键顺序采用最短编码，MessagePack 负载占 **34 字节**。空格和换行仅用于分隔十六进制字节。

```text
83
AB 74 65 6D 70 65 72 61 74 75 72 65 19
A7 62 61 74 74 65 72 79 50
A9 63 6F 6E 6E 65 63 74 65 64 C3
```

<table>
<thead><tr><th>标记</th><th>怎么读</th></tr></thead>
<tbody>
<tr><td><code>83</code></td><td><code>fixmap</code>，接下来有 3 对键值，按键、值交替读。</td></tr>
<tr><td><code>AB … 19</code></td><td><code>fixstr</code>，键 <code>temperature</code> 占 11 字节，值 <code>19</code> 是整数 25。</td></tr>
<tr><td><code>A7 … 50</code></td><td>键 <code>battery</code> 占 7 字节，值 <code>50</code> 是整数 80。</td></tr>
<tr><td><code>A9 … C3</code></td><td>键 <code>connected</code> 占 9 字节，值 <code>C3</code> 是布尔值 <code>true</code>。</td></tr>
</tbody>
</table>

首字节往往同时携带类型和短值。比如 `AB = A0 | 0B`，高位识别出 `fixstr`，低 5 位给出字符串的 **UTF-8 字节数**。字符串键名仍然逐字节发送，负载节省量取决于键长、值类型和消息结构。

## 类型与编码

<table>
<thead><tr><th>类型</th><th>编码要点</th></tr></thead>
<tbody>
<tr><td>Integer</td><td><code>0–127</code> 和 <code>−32–−1</code> 的整数可直接放进一个首字节。按最短编码，<code>127 → 7F</code>，<code>128 → CC 80</code>，<code>1000 → CD 03 E8</code>。后两项的首字节指明整数类型与宽度，多字节整数按大端序存放。</td></tr>
<tr><td>Float / Boolean / Nil</td><td>浮点数有 IEEE 754 float32 和 float64 两种格式。<code>C2</code> 表示 <code>false</code>，<code>C3</code> 表示 <code>true</code>，<code>C0</code> 表示 <code>nil</code>。</td></tr>
<tr><td>String / Binary</td><td><code>str</code> 用于 UTF-8 文本，<code>bin</code> 用于原始字节。两者的长度都按字节计。</td></tr>
<tr><td>Array / Map</td><td>头部记录数组的元素数，或映射的键值对数。容器内的值可以继续嵌套。</td></tr>
<tr><td>Extension</td><td>携带一个有符号 8 位类型编号和一段字节负载。应用可分配 <code>0–127</code>，规范用 <code>−1</code> 表示 Timestamp。</td></tr>
</tbody>
</table>

例如，为 IMU 自定义 `ext` 类型时，两端可以约定按加速度 XYZ、角速度 XYZ 的顺序逐项编码 6 个 float32，共 24 字节负载。类型编号、单位和负载字节序由应用约定。

## 手机通过 SPP 设置眼镜亮度

手机把请求编码为一个 MessagePack Map。下面用 JSON 展示它的逻辑结构。示例约定 `version` 标识协议版本，`msg_id` 关联请求与响应，`type = 2` 对应 `set_brightness` 操作，`brightness` 为 0–100 的整数百分比。

```json
{"version":1,"msg_id":1001,"type":2,"payload":{"brightness":80}}
```

### 外层帧

SPP 或 UART 每次交付的是一段字节。一段可能只含半帧，也可能同时含上一帧的尾部和下一帧。MessagePack 可以从有效起点逐个解析对象。外层帧再提供负载长度、校验和错误后的重新同步依据。

<table>
<thead><tr><th>Magic</th><th>Length</th><th>MessagePack Payload</th><th>CRC16</th></tr></thead>
<tbody>
<tr><td>2 字节</td><td>4 字节</td><td>N 字节</td><td>2 字节</td></tr>
<tr><td>定位候选帧头</td><td>负载字节数 N</td><td>完整的亮度请求</td><td>检测传输错误</td></tr>
</tbody>
</table>

这是帧布局示例。实现时需约定 Magic 值、Length 和 CRC16 的字节序、CRC16 算法和覆盖范围，以及最大负载长度。

```mermaid
sequenceDiagram
    participant P as 手机 App
    participant R as 眼镜收包器
    participant T as message_task
    P->>P: 编码 MessagePack 负载并封帧
    P->>R: SPP 交付帧 A 的前半段
    P->>R: SPP 交付帧 A 的后半段与完整帧 B
    R->>R: 按长度组帧并逐帧校验 CRC
    R->>T: 依次交付 A、B 的完整负载
    T->>T: 解码并校验字段，按 type 分发
```

收包器先找 Magic，读出 Length 后检查上限，再等待完整帧。遇到坏长度、CRC 错误或超时，按协议规则继续搜索帧头。`message_task` 对每帧解出一个完整对象，确认消费完负载，再校验版本、必填字段、数据类型和亮度范围。迭代协议时，收发两端还要约定如何处理新增的可选字段、未知消息类型和不支持的版本。

如果需要在解码业务负载前按消息类型分发，可以把 `version`、`msg_id` 和 `type` 放进固定应用消息头，同时逐字段规定线上宽度和字节序。对于固定布局的高频 IMU 样本，也可以评估逐字段编码的定长负载，并在目标硬件上比较传输量、解码耗时和内存占用。

## C 端用 msgpack-c 编码

`msgpack_packer` 把字节写进 `msgpack_sbuffer`。下面编码同一条亮度请求，成功时可用 `buffer.data` 和 `buffer.size` 封帧。Map 的计数填键值对数量。

```c
#include <msgpack.h>
#include <stdio.h>

int main(void)
{
    msgpack_sbuffer buffer;
    msgpack_packer packer;
    msgpack_sbuffer_init(&buffer);
    msgpack_packer_init(&packer, &buffer, msgpack_sbuffer_write);

    int failed = msgpack_pack_map(&packer, 4)
              || msgpack_pack_str_with_body(&packer, "version", 7)
              || msgpack_pack_uint8(&packer, 1)
              || msgpack_pack_str_with_body(&packer, "msg_id", 6)
              || msgpack_pack_uint16(&packer, 1001)
              || msgpack_pack_str_with_body(&packer, "type", 4)
              || msgpack_pack_uint8(&packer, 2)
              || msgpack_pack_str_with_body(&packer, "payload", 7)
              || msgpack_pack_map(&packer, 1)
              || msgpack_pack_str_with_body(&packer, "brightness", 10)
              || msgpack_pack_uint8(&packer, 80);

    if (!failed) {
        for (size_t i = 0; i < buffer.size; ++i) {
            printf("%02X ", (unsigned int)(unsigned char)buffer.data[i]);
        }
        putchar('\n');
    }
    msgpack_sbuffer_destroy(&buffer);
    return failed;
}
```

`msgpack_pack_str_with_body()` 合并了字符串头和字符串内容的写入。接收端可用 `msgpack_unpack_next()` 解析完整负载，检查返回状态和消费长度。固件需要为帧长度、容器大小和嵌套深度设上限，同时管理解析结果和原始缓冲区的生命周期。异步发送若借用 `buffer.data`，应等发送结束再释放缓冲区。

## 和 JSON、Protobuf 放在一起看

<table>
<thead><tr><th>格式</th><th>线上怎么表示字段</th><th>应用怎么知道字段含义</th><th>常见用途</th></tr></thead>
<tbody>
<tr><td>JSON</td><td>UTF-8 文本，直接包含字段名。</td><td>由应用约定，可用 JSON Schema 校验。</td><td>配置、Web API、联调日志。</td></tr>
<tr><td>MessagePack</td><td>二进制类型标记，Map 仍携带实际键值。</td><td>通用解码器能还原值。业务字段的含义、必填性和范围由应用约定。</td><td>设备消息、IPC、缓存。</td></tr>
<tr><td>Protobuf</td><td>二进制字段号和 wire type，字段名通常来自定义文件。</td><td>两端根据 <code>.proto</code> 解释字段编号和声明类型。</td><td>RPC、多个端共享消息定义。</td></tr>
</tbody>
</table>

## 来源与延伸阅读

- 原始讲解 [ChatGPT · 介绍 MessagePack](https://chatgpt.com/c/6b1a42ab-018c-83ea-b076-9b12842491c5)
- 类型与字节格式 [MessagePack Specification](https://github.com/msgpack/msgpack/blob/master/spec.md)
- C 接口 [msgpack-c](https://github.com/msgpack/msgpack-c)
- 字段编号与 wire type [Protocol Buffers Encoding](https://protobuf.dev/programming-guides/encoding/)
- 帧格式与流式解析 [[嵌入式自定义通信协议设计]]
- 格式和 Schema 的关系 [[结构化数据格式与序列化#格式、Schema 与通信协议]]
