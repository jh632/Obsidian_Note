---
date: 2026-11-30
tags:
  - 软件工程
  - 软件测试
  - Unity
  - 嵌入式测试
aliases:
  - Unity测试框架
  - Unity单元测试
---

# 03-Unity 测试框架

> [!abstract] 本篇要学会什么
> 用 Unity 为 C 模块编写可重复运行的测试，理解一次 `RUN_TEST()` 如何完成准备、执行、清理与统计，并把同一套测试思路应用到主机和嵌入式设备。
>
> **版本基线：ThrowTheSwitch/Unity v2.7.0**，源码提交 `b6763fbd9cedfacaa89e2ad9fd00d615a234e355`。源码行为与示例以该版本为准，资料核对日期为 2026-11-30。

前置笔记：[[01-软件测试基础]]、[[02-测试框架的内部架构]]。

| 学习阶段 | 对应章节 | 完成后能回答的问题 |
| --- | --- | --- |
| 建立认识 | [[#3.1 Unity 的定位与组成]] | Unity 在测试工程中负责什么？ |
| 跑通第一例 | [[#3.2 接入 Unity：最小可运行示例]] | 测试程序怎样编译、怎样启动？ |
| 写出有效检查 | [[#3.3 断言：怎样表达预期结果]]、[[#3.4 生命周期：setUp、测试体与 tearDown]] | 怎样判断结果、隔离状态、处理失败？ |
| 测试真实模块 | [[#3.5 完整案例：测试字节队列]]、[[#3.6 测试硬件依赖：接口注入与替身]] | 怎样覆盖边界，怎样控制外部依赖？ |
| 理解执行机制 | [[#3.7 内部实现：沿着一次断言追踪源码]]、[[#3.8 用例组织：生成 Runner 与 Fixture 扩展]] | 宏背后怎样工作，用例多了怎样管理？ |
| 接入工程 | [[#3.9 嵌入式移植：配置、输出与运行边界]]、[[#3.10 自动化验证与常见问题]] | 怎样上板、接入构建和持续集成？ |

## 3.1 Unity 的定位与组成

### 3.1.1 它解决什么问题

Unity 是面向 C 的单元测试框架，尤其关注嵌入式工具链。核心由 `unity.c`、`unity.h`、`unity_internals.h` 三个文件组成，可以与业务代码一起编译为普通测试可执行程序，也可以编入目标设备的测试固件。[^getting-started]

它提供断言、逐例生命周期、失败控制流和结果统计。工程中的编译、烧录、设备连接与超时监控，由构建系统和外层执行工具组织。

<div style="border:1px solid var(--background-modifier-border);border-radius:12px;padding:16px;margin:16px 0;background:var(--background-secondary);color:var(--text-normal);">
<div style="font-weight:700;margin-bottom:12px;text-align:center;">测试工程的职责分层</div>
<div style="border:2px solid #648bea;border-radius:9px;padding:12px;"><b>构建与调度层 · CMake / Make / Ceedling / CI</b><br>选择源码、调用编译器、启动测试程序、收集结果</div>
<div style="padding:8px;text-align:center;">编译并运行 ↓</div>
<div style="display:flex;flex-wrap:wrap;gap:10px;">
<div style="flex:1 1 180px;border:2px solid #27a88b;border-radius:9px;padding:12px;"><b>Unity + 测试代码</b><br>准备环境、运行用例、断言、统计</div>
<div style="flex:1 1 180px;border:2px solid #cf9b38;border-radius:9px;padding:12px;"><b>真实业务模块 + 依赖实现</b><br>执行业务逻辑，依赖可以是真实驱动或替身</div>
</div>
<div style="margin-top:12px;padding:10px;border-left:4px solid #648bea;">运行位置：开发机进程 / 仿真器 / 开发板</div>
</div>

### 3.1.2 Unity、CMock、Ceedling 的关系

| 工具或组件 | 主要职责 | 典型输入与输出 |
| --- | --- | --- |
| Unity 核心 | 执行测试和断言，报告结果 | C 测试函数 → PASS / FAIL / IGNORE 与汇总 |
| CMock | 根据 C 头文件生成可配置的 Mock | 函数声明 → 替代实现、期望设置与验证接口 |
| Ceedling | 组织 C 工程的构建和测试工作流 | 工程配置与源码 → 生成、编译、链接、运行与报告 |
| Unity Runner 生成脚本 | 从测试源码生成执行入口 | 测试文件 → 带用例调用列表的 Runner C 文件 |
| Unity Fixture 扩展 | 提供测试分组和组内生命周期接口 | `TEST_GROUP` / `TEST` → 分组执行 |

可以先只使用 Unity 与现有构建系统。需要自动生成交互替身时再接入 CMock；需要统一管理构建与测试流程时可使用 Ceedling。手写函数指针替身也可以直接配合 Unity。[^cmock] [^ceedling] [^helpers] [^fixture]

### 3.1.3 先认识三个核心文件

| 文件 | 作用 | 阅读时关注什么 |
| --- | --- | --- |
| `src/unity.h` | 测试作者使用的公开宏 | `TEST_ASSERT_*`、`UNITY_BEGIN()`、`UNITY_END()` |
| `src/unity_internals.h` | 内部类型、配置和宏展开 | `RUN_TEST`、`TEST_PROTECT`、`TEST_ABORT` |
| `src/unity.c` | 断言、结果打印与默认 Runner 的实现 | `UnityDefaultTestRun`、`UnityConcludeTest`、`UnityEnd` |

日常测试代码包含 `unity.h`，构建时编译 `unity.c`；`unity_internals.h` 由头文件间接包含。[^source]

## 3.2 接入 Unity：最小可运行示例

### 3.2.1 准备源码

以下命令以 **GCC 或 Clang、Git 和 POSIX shell** 为环境，例如 WSL。所有路径都相对于新建的 `unity_demo` 示例工程目录。

```sh
mkdir -p unity_demo/vendor unity_demo/src unity_demo/tests
cd unity_demo
git clone --depth 1 --branch v2.7.0 https://github.com/ThrowTheSwitch/Unity.git vendor/Unity
```

先将下面的内容保存为 `tests/test_smoke.c`：

```c
#include "unity.h"

void setUp(void)
{
}

void tearDown(void)
{
}

void test_integer_equality(void)
{
    TEST_ASSERT_EQUAL_INT(4, 2 + 2);
}

void test_bit_mask(void)
{
    TEST_ASSERT_BITS_HIGH(0x03u, 0x07u);
}

int main(void)
{
    UNITY_BEGIN();
    RUN_TEST(test_integer_equality);
    RUN_TEST(test_bit_mask);
    return UNITY_END();
}
```

### 3.2.2 编译、运行并读懂输出

```sh
cc -std=c11 -Wall -Wextra -Werror -Ivendor/Unity/src tests/test_smoke.c vendor/Unity/src/unity.c -o test_smoke
./test_smoke
```

输出中会出现两个用例的 `PASS` 记录，最后是：

```text
2 Tests 0 Failures 0 Ignored
OK
```

| 代码 | 在执行链中的作用 |
| --- | --- |
| `UNITY_BEGIN()` | 初始化本次测试会话，记录当前测试文件 |
| `RUN_TEST(test_xxx)` | 设置当前用例信息，调用 Setup、测试体与 Teardown，统计本例结果 |
| `TEST_ASSERT_*` | 验证条件；失败时记录并中止当前受保护的执行路径 |
| `UNITY_END()` | 打印汇总并返回失败用例数 |

默认核心 Runner 通过显式的 `RUN_TEST()` 调用执行用例。只写一个以 `test_` 开头的函数，并不会自动把它加入这个手写 Runner。[^getting-started] [^source]

> [!tip] 第一轮只确认测试基础设施
> 上面的两个测试用于确认框架能编译、执行和输出。完成这一轮后，应将测试目标转向实际业务模块，第 3.5 节提供完整案例。

## 3.3 断言：怎样表达预期结果

### 3.3.1 常用断言速查

Unity 的相等比较通常将 **expected 放在前，actual 放在后**；掩码、容差等修饰参数放在更前面，长度或元素数放在后面。这样失败信息中的 `Expected` 和 `Was` 才能准确表达测试意图。[^assertions]

| 要检查什么 | 示例 | 重点 |
| --- | --- | --- |
| 布尔条件 | `TEST_ASSERT_TRUE(ok)` | 检查条件成立 |
| 有符号整数 | `TEST_ASSERT_EQUAL_INT(-1, status)` | 按有符号值解释和输出 |
| 固定宽度无符号数 | `TEST_ASSERT_EQUAL_UINT16(1000, count)` | 明确数值类型与宽度 |
| `size_t` | `TEST_ASSERT_EQUAL_size_t(4, count)` | 适合长度、容量等字段 |
| 十六进制值 | `TEST_ASSERT_EQUAL_HEX8(0xA5, byte)` | 便于阅读协议字节和寄存器值 |
| 非空指针 | `TEST_ASSERT_NOT_NULL(ptr)` | 在解引用前验证 |
| C 字符串内容 | `TEST_ASSERT_EQUAL_STRING("OK", text)` | 比较字符串内容 |
| 数组内容 | `TEST_ASSERT_EQUAL_UINT16_ARRAY(expected, actual, count)` | `count` 是元素个数 |
| 原始内存 | `TEST_ASSERT_EQUAL_MEMORY(expected, actual, bytes)` | 最后一个参数是字节数 |
| 浮点误差 | `TEST_ASSERT_FLOAT_WITHIN(0.01f, 3.3f, value)` | 指定绝对容差 |
| 选定位 | `TEST_ASSERT_BITS(0x0Fu, 0x05u, flags)` | 只比较 mask 中为 1 的位 |
| 附带说明 | `TEST_ASSERT_TRUE_MESSAGE(ok, "send failed")` | 自定义失败说明 |

`_MESSAGE` 参数是一段字符串，不会自动进行 `printf` 格式化。浮点相等断言有框架定义的精度规则；如果误差是业务要求的一部分，使用显式的 `*_WITHIN` 能更清楚地表达该要求。[^assertions]

### 3.3.2 数组长度、结构体和副作用

```c
uint16_t expected[] = {10, 20, 30};
uint16_t actual[] = {10, 20, 30};

TEST_ASSERT_EQUAL_UINT16_ARRAY(
    expected, actual, sizeof(expected) / sizeof(expected[0]));
```

这里要比较 3 个元素。`sizeof(expected)` 表示整个数组的字节数，直接传给数组断言会使其尝试读取过多元素。函数参数中的数组通常已经退化为指针，长度应由调用者另行传入。

| 情况 | 写法原则 |
| --- | --- |
| 比较结构体业务含义 | 逐字段断言；padding 字节不属于业务语义 |
| 比较协议帧或确定布局的字节块 | 可按已知有效长度比较内存 |
| 调用会改变状态的接口 | 先保存返回值，再断言返回值与状态 |
| 比较同类型整数 | 使用对应宽度和符号的宏，避免截断掩盖问题 |

例如将“调用一次”和“检查一次”明确分开：

```c
bool ok = byte_queue_push(&queue, 0x5Au);
TEST_ASSERT_TRUE(ok);
TEST_ASSERT_EQUAL_size_t(1, byte_queue_size(&queue));
```

### 3.3.3 失败与忽略

| 宏 | 用途 | 是否计为成功通过 |
| --- | --- | --- |
| `TEST_FAIL_MESSAGE("reason")` | 明确宣告当前用例失败 | 否，计为失败 |
| `TEST_IGNORE_MESSAGE("reason")` | 当前条件下不执行该例余下部分 | 否，计入 Ignored |
| `TEST_ASSERT_*` | 验证预期条件 | 条件不成立则失败 |

默认配置下，失败断言会跳回 Runner 的保护点，当前测试路径上后续语句不再执行。因此一个测试通常只报告首先遇到的失败，后面的独立用例仍会继续。`IGNORE` 需要结合汇总中的忽略数量判断覆盖情况。[^getting-started] [^source]

## 3.4 生命周期：setUp、测试体与 tearDown

### 3.4.1 每个用例都执行一轮

<div style="border:1px solid var(--background-modifier-border);border-radius:12px;padding:16px;margin:16px 0;color:var(--text-normal);">
<div style="font-weight:700;text-align:center;margin-bottom:12px;">Unity v2.7.0 默认 Runner 的执行路径</div>
<div style="padding:10px;border:2px solid #648bea;border-radius:8px;"><b>RUN_TEST</b> · 设置用例名称和位置，增加用例总数</div>
<div style="display:flex;flex-wrap:wrap;gap:10px;margin-top:12px;">
<div style="flex:1 1 220px;padding:12px;border:2px solid #27a88b;border-radius:8px;"><b>保护区 A</b><br>setUp() → 测试函数<br>正常结束或断言跳出后，进入保护区 B</div>
<div style="flex:1 1 220px;padding:12px;border:2px solid #cf9b38;border-radius:8px;"><b>保护区 B</b><br>tearDown()<br>处理已经取得的资源</div>
</div>
<div style="padding:10px;margin-top:12px;background:var(--background-secondary);border-radius:8px;"><b>UnityConcludeTest</b> · 汇总本例状态，复位失败和忽略标志，再运行下一例</div>
</div>

`setUp(void)` 和 `tearDown(void)` 是**每个用例**前后的回调。若需要整个测试会话只做一次的初始化，可在 `main()` 中、各个 `RUN_TEST()` 之前组织。核心接口的函数名区分大小写。[^getting-started]

### 3.4.2 失败时究竟会发生什么

下表限定为 **v2.7.0、默认 `UnityDefaultTestRun`、默认 setjmp/longjmp 配置**；生成的 Runner、Fixture 扩展或自定义控制流应分别查看其实现。[^source]

| 触发位置 | 测试体是否继续 | 是否进入 `tearDown()` |
| --- | --- | --- |
| `setUp()` 正常返回 | 开始执行测试体 | 是 |
| `setUp()` 中断言失败 | 不进入测试体 | 是 |
| 测试体或其辅助函数中断言失败 | 跳出当前测试调用链 | 是 |
| 测试体中调用 `TEST_IGNORE_MESSAGE` | 跳出当前测试调用链 | 是 |
| 测试代码死循环、进程崩溃、设备复位 | 正常控制流无法保证 | 无法保证 |

Unity 通过全局结果状态判断当前用例是否已经失败或忽略。**虽然 `tearDown()` 会被调用，但其中的常规断言可能因已有失败或忽略标志再次跳出。** 清理步骤应先完成，再进行有必要的结果验证，避免把释放资源放在断言后面。[^source]

### 3.4.3 怎样隔离每个用例

- 在 `setUp()` 中重置被测对象、替身返回值和调用历史。
- 动态资源的句柄先置为空，只在申请成功后保存；`tearDown()` 按实际取得情况清理。
- 不让测试 B 依赖测试 A 先写入的全局状态。
- 对硬件共享状态明确恢复规则，例如退出测试时关闭本例开启的外设。

本文的队列示例只使用静态对象，`setUp()` 每次重新初始化对象，因此不需要动态分配和释放。

## 3.5 完整案例：测试字节队列

### 3.5.1 先定义模块合同

我们设计一个容量为 4 的 FIFO 字节队列：每个 `ByteQueue` 对象独立保存状态，操作函数通过对象指针访问它。

| 操作或状态 | 约定行为 | 对应用例 |
| --- | --- | --- |
| 初始化 | 有效数据数量为 0 | 初始状态 |
| 空队列读取 | 返回 `false`，不修改输出值 | 空队列边界 |
| 连续写入和读取 | 按先进先出顺序返回 | FIFO 顺序 |
| 队列已满 | 新写入返回 `false`，原数据保持完整 | 满队列边界 |
| 读出部分数据后再写入 | 存储下标回绕，逻辑顺序保持正确 | 回绕 |
| 再次初始化 | 丢弃此前的有效数据 | 重置 |

API 约定传入的对象指针和输出指针有效；示例不提供并发访问保证。它用于学习状态与边界测试。

### 3.5.2 文件职责

| 文件 | 内容 |
| --- | --- |
| `src/byte_queue.h` | 类型与公开接口 |
| `src/byte_queue.c` | 队列真实实现 |
| `tests/test_byte_queue.c` | Fixture、用例与手写 Runner |
| `vendor/Unity/src/` | Unity v2.7.0 核心源码 |
| `CMakeLists.txt` | 本例的编译和 CTest 注册 |

`src/byte_queue.h`：

```c
#ifndef BYTE_QUEUE_H
#define BYTE_QUEUE_H

#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#define BYTE_QUEUE_CAPACITY 4u

typedef struct {
    uint8_t data[BYTE_QUEUE_CAPACITY];
    size_t head;
    size_t count;
} ByteQueue;

void byte_queue_init(ByteQueue *self);
bool byte_queue_push(ByteQueue *self, uint8_t value);
bool byte_queue_pop(ByteQueue *self, uint8_t *value);
size_t byte_queue_size(const ByteQueue *self);

#endif
```

`src/byte_queue.c`：

```c
#include "byte_queue.h"

void byte_queue_init(ByteQueue *self)
{
    self->head = 0;
    self->count = 0;
}

bool byte_queue_push(ByteQueue *self, uint8_t value)
{
    if (self->count == BYTE_QUEUE_CAPACITY) {
        return false;
    }
    size_t tail = (self->head + self->count) % BYTE_QUEUE_CAPACITY;
    self->data[tail] = value;
    ++self->count;
    return true;
}

bool byte_queue_pop(ByteQueue *self, uint8_t *value)
{
    if (self->count == 0) {
        return false;
    }
    *value = self->data[self->head];
    self->head = (self->head + 1) % BYTE_QUEUE_CAPACITY;
    --self->count;
    return true;
}

size_t byte_queue_size(const ByteQueue *self)
{
    return self->count;
}
```

### 3.5.3 为行为写测试

`tests/test_byte_queue.c`：

```c
#include "unity.h"
#include "byte_queue.h"

static ByteQueue queue;

void setUp(void)
{
    byte_queue_init(&queue);
}

void tearDown(void)
{
}

void test_init_is_empty(void)
{
    TEST_ASSERT_EQUAL_size_t(0, byte_queue_size(&queue));
}

void test_empty_pop_preserves_output(void)
{
    uint8_t value = 0xA5u;
    bool ok = byte_queue_pop(&queue, &value);
    TEST_ASSERT_FALSE(ok);
    TEST_ASSERT_EQUAL_HEX8(0xA5u, value);
    TEST_ASSERT_EQUAL_size_t(0, byte_queue_size(&queue));
}

void test_fifo_order(void)
{
    const uint8_t expected[] = {10, 20, 30};
    uint8_t actual[3] = {0};
    for (size_t i = 0; i < 3; ++i) {
        TEST_ASSERT_TRUE(byte_queue_push(&queue, expected[i]));
    }
    for (size_t i = 0; i < 3; ++i) {
        TEST_ASSERT_TRUE(byte_queue_pop(&queue, &actual[i]));
    }
    TEST_ASSERT_EQUAL_UINT8_ARRAY(expected, actual, 3);
    TEST_ASSERT_EQUAL_size_t(0, byte_queue_size(&queue));
}

void test_full_rejects_without_losing_data(void)
{
    for (uint8_t i = 0; i < BYTE_QUEUE_CAPACITY; ++i) {
        TEST_ASSERT_TRUE(byte_queue_push(&queue, i));
    }
    TEST_ASSERT_FALSE(byte_queue_push(&queue, 99));
    TEST_ASSERT_EQUAL_size_t(BYTE_QUEUE_CAPACITY, byte_queue_size(&queue));
    for (uint8_t i = 0; i < BYTE_QUEUE_CAPACITY; ++i) {
        uint8_t value = 0;
        TEST_ASSERT_TRUE(byte_queue_pop(&queue, &value));
        TEST_ASSERT_EQUAL_UINT8(i, value);
    }
}

void test_wraparound_keeps_fifo_order(void)
{
    uint8_t value = 0;
    for (uint8_t i = 1; i <= 4; ++i) {
        TEST_ASSERT_TRUE(byte_queue_push(&queue, i));
    }
    TEST_ASSERT_TRUE(byte_queue_pop(&queue, &value));
    TEST_ASSERT_EQUAL_UINT8(1, value);
    TEST_ASSERT_TRUE(byte_queue_pop(&queue, &value));
    TEST_ASSERT_EQUAL_UINT8(2, value);
    TEST_ASSERT_TRUE(byte_queue_push(&queue, 5));
    TEST_ASSERT_TRUE(byte_queue_push(&queue, 6));
    for (uint8_t expected = 3; expected <= 6; ++expected) {
        TEST_ASSERT_TRUE(byte_queue_pop(&queue, &value));
        TEST_ASSERT_EQUAL_UINT8(expected, value);
    }
    TEST_ASSERT_EQUAL_size_t(0, byte_queue_size(&queue));
}

void test_reinit_discards_old_data(void)
{
    TEST_ASSERT_TRUE(byte_queue_push(&queue, 7));
    byte_queue_init(&queue);
    TEST_ASSERT_EQUAL_size_t(0, byte_queue_size(&queue));
    uint8_t value = 0;
    TEST_ASSERT_FALSE(byte_queue_pop(&queue, &value));
}

int main(void)
{
    UNITY_BEGIN();
    RUN_TEST(test_init_is_empty);
    RUN_TEST(test_empty_pop_preserves_output);
    RUN_TEST(test_fifo_order);
    RUN_TEST(test_full_rejects_without_losing_data);
    RUN_TEST(test_wraparound_keeps_fifo_order);
    RUN_TEST(test_reinit_discards_old_data);
    return UNITY_END() == 0 ? 0 : 1;
}
```

用例通过公开 API 检查返回值、数据顺序和数量。即使以后更换内部下标实现，只要行为合同保持不变，这些测试仍然适用。

这里将 `UNITY_END()` 的结果归一化为 `0/1`，适合交给外层构建工具；真实失败数仍然保留在 Unity 汇总中。

### 3.5.4 编译并接入 CMake

直接编译：

```sh
cc -std=c11 -Wall -Wextra -Werror -Isrc -Ivendor/Unity/src src/byte_queue.c tests/test_byte_queue.c vendor/Unity/src/unity.c -o test_byte_queue
./test_byte_queue
```

六个用例全部通过时，汇总为 `6 Tests 0 Failures 0 Ignored`。

也可以在示例根目录创建 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.16)
project(unity_demo LANGUAGES C)

enable_testing()

add_library(unity STATIC vendor/Unity/src/unity.c)
target_include_directories(unity PUBLIC vendor/Unity/src)

add_library(byte_queue STATIC src/byte_queue.c)
target_include_directories(byte_queue PUBLIC src)

add_executable(test_byte_queue tests/test_byte_queue.c)
target_link_libraries(test_byte_queue PRIVATE byte_queue unity)

foreach(target unity byte_queue test_byte_queue)
    target_compile_features(${target} PRIVATE c_std_11)
    set_target_properties(${target} PROPERTIES C_EXTENSIONS OFF)
    if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
        target_compile_options(${target} PRIVATE -Wall -Wextra -Werror)
    endif()
endforeach()

add_test(NAME byte_queue COMMAND test_byte_queue)
set_tests_properties(byte_queue PROPERTIES TIMEOUT 5)
```

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

这里 CTest 注册的是 **1 个测试程序**，程序内部运行 **6 个 Unity 用例**。`TIMEOUT 5` 约束整个测试进程；Unity 内部的单个用例没有因此获得独立超时计时器。[^cmake]

## 3.6 测试硬件依赖：接口注入与替身

### 3.6.1 找到可以替换的边界

测试“采集失败时是否保留上次数据”，需要控制采集接口返回失败。可把硬件读取操作封装为接口，由业务对象在初始化时接收。

<div style="border:1px solid var(--background-modifier-border);border-radius:12px;padding:16px;margin:16px 0;color:var(--text-normal);">
<div style="padding:12px;border:2px solid #648bea;border-radius:9px;text-align:center;"><b>Sampler 业务对象</b><br>决定何时读取、何时更新 last_value</div>
<div style="padding:10px;text-align:center;">持有 SampleInput：ctx + read(ctx, value)</div>
<div style="display:flex;flex-wrap:wrap;gap:12px;">
<div style="flex:1 1 200px;padding:12px;border:2px solid #27a88b;border-radius:9px;"><b>生产环境</b><br>read → ADC / I2C 驱动<br>ctx → 具体硬件实例</div>
<div style="flex:1 1 200px;padding:12px;border:2px solid #cf9b38;border-radius:9px;"><b>测试环境</b><br>read → 手写替身<br>ctx → 本例的返回值与调用计数</div>
</div>
</div>

### 3.6.2 独立可运行的替身示例

保存为 `tests/test_sampler.c`。为便于一次阅读，本例将被测对象和测试放在同一文件；真实工程可按队列示例拆分接口、实现与测试。

```c
#include <stdbool.h>
#include <stdint.h>
#include "unity.h"

typedef struct {
    void *ctx;
    bool (*read)(void *ctx, uint16_t *value);
} SampleInput;

typedef struct {
    SampleInput input;
    uint16_t last_value;
} Sampler;

static void sampler_init(Sampler *self, SampleInput input)
{
    self->input = input;
    self->last_value = 0;
}

static bool sampler_update(Sampler *self)
{
    uint16_t value = 0;
    if (!self->input.read(self->input.ctx, &value)) {
        return false;
    }
    self->last_value = value;
    return true;
}

typedef struct {
    bool succeeds;
    uint16_t value;
    unsigned calls;
} InputDouble;

static bool double_read(void *ctx, uint16_t *value)
{
    InputDouble *self = ctx;
    ++self->calls;
    if (!self->succeeds) {
        return false;
    }
    *value = self->value;
    return true;
}

static InputDouble input;
static Sampler sampler;

void setUp(void)
{
    input = (InputDouble){.succeeds = true, .value = 1234};
    SampleInput port = {&input, double_read};
    sampler_init(&sampler, port);
}

void tearDown(void)
{
}

void test_success_updates_value(void)
{
    bool ok = sampler_update(&sampler);
    TEST_ASSERT_TRUE(ok);
    TEST_ASSERT_EQUAL_UINT16(1234, sampler.last_value);
    TEST_ASSERT_EQUAL_UINT(1, input.calls);
}

void test_failure_preserves_previous_value(void)
{
    TEST_ASSERT_TRUE(sampler_update(&sampler));
    input.succeeds = false;
    input.value = 9999;

    bool ok = sampler_update(&sampler);
    TEST_ASSERT_FALSE(ok);
    TEST_ASSERT_EQUAL_UINT16(1234, sampler.last_value);
    TEST_ASSERT_EQUAL_UINT(2, input.calls);
}

int main(void)
{
    UNITY_BEGIN();
    RUN_TEST(test_success_updates_value);
    RUN_TEST(test_failure_preserves_previous_value);
    return UNITY_END() == 0 ? 0 : 1;
}
```

```sh
cc -std=c11 -Wall -Wextra -Werror -Ivendor/Unity/src tests/test_sampler.c vendor/Unity/src/unity.c -o test_sampler
./test_sampler
```

`succeeds` 和 `value` 提供 Stub 能力，`calls` 提供 Spy 能力。Unity 负责执行用例和断言，替身提供可控制、可观察的外部环境。这里证明的是采集业务对返回值的处理；驱动时序与实际硬件通信需要相应的设备测试。

### 3.6.3 CMock 适合接在哪一层

CMock 从函数声明生成同名替代实现和期望接口，测试目标链接生成的 Mock。真实模块调用依赖函数时，就会进入该替代实现。[^cmock]

例如头文件中有 `int bus_write(uint8_t address, uint8_t value);`，常见的期望设置形式是：

```c
bus_write_ExpectAndReturn(0x50, 0xA5, 0);
```

这表示安排一次具有指定参数的调用并返回 `0`。完整使用还需生成文件、初始化 Mock、验证期望以及清理 Mock 状态；Ceedling 或生成的 Runner 可以承担相关接线。上面的单行只用于说明期望接口，具体生成 API 取决于 CMock 配置。

一个测试目标应明确链接哪套依赖实现，避免真实驱动和同名 Mock 同时进入链接；期望验证也必须实际运行，才能发现“预期调用根本没有发生”。

## 3.7 内部实现：沿着一次断言追踪源码

### 3.7.1 一次整数比较的调用链

下面针对 v2.7.0 的 `TEST_ASSERT_EQUAL_INT` 与默认执行配置，省略了输出样式和可选配置分支。[^source]

<div style="border:1px solid var(--background-modifier-border);border-radius:12px;padding:16px;margin:16px 0;background:var(--background-secondary);color:var(--text-normal);">
<div style="font-weight:700;text-align:center;margin-bottom:12px;">从断言宏到结果统计</div>
<div style="padding:10px;border-left:4px solid #648bea;"><b>1 · TEST_ASSERT_EQUAL_INT(expected, actual)</b><br>传递比较值，附加源代码行号</div>
<div style="padding:10px;border-left:4px solid #648bea;margin-top:8px;"><b>2 · UnityAssertEqualIntNumber(...)</b><br>判断相等；不相等则打印 Expected / Was</div>
<div style="padding:10px;border-left:4px solid #cf9b38;margin-top:8px;"><b>3 · UNITY_FAIL_AND_BAIL → TEST_ABORT</b><br>设置 CurrentTestFailed，再 longjmp 回到 Runner</div>
<div style="padding:10px;border-left:4px solid #27a88b;margin-top:8px;"><b>4 · tearDown → UnityConcludeTest</b><br>进行清理，累计失败用例数，复位本例标志</div>
</div>

`setjmp` 保存 Runner 的返回位置，`longjmp` 在断言失败时跳回该位置。默认情况下，即使断言在较深的辅助函数里失败，也会跳出当前测试调用链。它与“只从辅助函数 `return`”的行为不同。[^source]

### 3.7.2 全局状态保存了什么

| 状态字段 | 作用 |
| --- | --- |
| `Unity.TestFile` | 当前测试文件 |
| `Unity.CurrentTestName` | 当前用例名称 |
| `Unity.CurrentTestLineNumber` | 用例位置，用于结果记录 |
| `Unity.NumberOfTests` | 已开始执行的用例数量 |
| `Unity.CurrentTestFailed` / `CurrentTestIgnored` | 当前用例状态 |
| `Unity.TestFailures` / `TestIgnores` | 会话累计结果 |
| `Unity.AbortFrame` | 默认断言中止机制使用的跳转上下文 |

这解释了两个使用边界：**同一个 Unity 核心实例按顺序运行用例；断言应在当前 Runner 所在线程中执行。** 不应让多个线程或 ISR 同时更新这份全局状态，也不能从另一线程跳转到 Runner 的跳转上下文。异步任务可记录结果并通知测试线程，再由测试线程断言；并行执行可以由外层工具启动独立测试进程。[^source]

### 3.7.3 源码阅读顺序

1. 在 `unity.h` 找到常用断言宏，确认参数顺序和附带的行号。
2. 在 `unity_internals.h` 跟进内部断言宏，以及 `RUN_TEST` 的展开。
3. 在 `unity.c` 阅读 `UnityDefaultTestRun()`，找到两个保护区。
4. 查看比较函数、`UNITY_FAIL_AND_BAIL` 与 `TEST_ABORT()`。
5. 最后阅读 `UnityConcludeTest()` 和 `UnityEnd()`，理解逐例统计与会话汇总。

## 3.8 用例组织：生成 Runner 与 Fixture 扩展

### 3.8.1 多个测试文件怎样组织

最直接的组织方式是**一个被测模块对应一个测试可执行程序**，每个程序拥有自己的 `main()`、`setUp()` 和 `tearDown()`，外层 CTest 或其他工具统一运行它们。

第 3.2、3.5、3.6 节的测试文件各自带有入口和生命周期回调，应分别编译。把它们直接链接到同一可执行程序会产生重复符号。需要在单个程序中组合多个组时，可以选择 Fixture 扩展或自定义统一 Runner。

### 3.8.2 自动生成 Runner

Unity 仓库中的 `auto/generate_test_runner.rb` 用于扫描测试文件并生成 Runner。脚本需要 Ruby，测试程序本身仍然是 C 程序。[^helpers]

以队列示例为例，**先删除 `tests/test_byte_queue.c` 中的 `main()`，保留其他函数**，再执行：

```sh
ruby vendor/Unity/auto/generate_test_runner.rb tests/test_byte_queue.c tests/test_byte_queue_Runner.c
cc -std=c11 -Wall -Wextra -Werror -Isrc -Ivendor/Unity/src src/byte_queue.c tests/test_byte_queue.c tests/test_byte_queue_Runner.c vendor/Unity/src/unity.c -o test_byte_queue
./test_byte_queue
```

测试函数应遵循生成脚本支持的命名和签名约定，例如 `void test_xxx(void)`；独立 Runner 要能链接到这些函数，因此不要将这些测试入口定义为 `static`。

生成 Runner 的工程应把“测试文件变化 → 重新生成 Runner”加入构建依赖，避免新增用例后仍运行旧列表。手写 `RUN_TEST` 与脚本生成是两种用例组织方式，它们最终都会落实为可编译的执行代码。

### 3.8.3 Fixture 扩展中的组与用例

`extras/fixture` 是可选扩展，使用 `unity_fixture.h`，通过 `TEST_GROUP`、`TEST_SETUP`、`TEST_TEAR_DOWN`、`TEST` 描述组内测试。默认还会引用 Memory 扩展；下例定义 `UNITY_FIXTURE_NO_EXTRAS`，仅演示分组机制。[^fixture]

保存为 `tests/test_group.c`：

```c
#include "unity_fixture.h"

static int counter;

TEST_GROUP(Counter);

TEST_SETUP(Counter)
{
    counter = 0;
}

TEST_TEAR_DOWN(Counter)
{
}

TEST(Counter, StartsAtZero)
{
    TEST_ASSERT_EQUAL_INT(0, counter);
}

TEST_GROUP_RUNNER(Counter)
{
    RUN_TEST_CASE(Counter, StartsAtZero);
}

static void run_all_tests(void)
{
    RUN_TEST_GROUP(Counter);
}

int main(int argc, const char *argv[])
{
    return UnityMain(argc, argv, run_all_tests);
}
```

```sh
cc -std=c11 -Wall -Wextra -Werror -DUNITY_FIXTURE_NO_EXTRAS -DUNITY_SKIP_DEFAULT_RUNNER -Ivendor/Unity/src -Ivendor/Unity/extras/fixture/src tests/test_group.c vendor/Unity/src/unity.c vendor/Unity/extras/fixture/src/unity_fixture.c -o test_group
./test_group
```

这里用 `UNITY_SKIP_DEFAULT_RUNNER` 排除核心默认 Runner，因为入口改由 Fixture 扩展组织。`TEST_SETUP(Counter)` 和 `TEST_TEAR_DOWN(Counter)` 仍然是**该组每个用例**前后执行，组名并不表示只初始化一次。`TEST` 声明后仍要在组 Runner 中写入 `RUN_TEST_CASE`。

## 3.9 嵌入式移植：配置、输出与运行边界

### 3.9.1 主机测试与设备测试分别验证什么

<div style="border:1px solid var(--background-modifier-border);border-radius:12px;padding:16px;margin:16px 0;color:var(--text-normal);">
<div style="font-weight:700;text-align:center;margin-bottom:12px;">按被测行为选择执行环境</div>
<div style="display:flex;flex-wrap:wrap;gap:12px;">
<div style="flex:1 1 220px;padding:12px;border:2px solid #648bea;border-radius:9px;"><b>开发机测试</b><br>Unity + 业务模块 + 替身<br><br>队列、解析器、状态机、错误分支<br>快速运行，方便构造边界输入</div>
<div style="flex:1 1 220px;padding:12px;border:2px solid #27a88b;border-radius:9px;"><b>设备测试</b><br>Unity + 目标构建 + 真实适配层<br><br>外设行为、目标 ABI、时序与集成<br>需要烧录、输出采集和设备管理</div>
</div>
<div style="padding:10px;margin-top:12px;background:var(--background-secondary);border-radius:8px;">主机端执行工具记录：构建标识、设备标识、开始与结束、用例数、失败数、超时和串口日志。</div>
</div>

在主机上通过的测试，结论受所选依赖和运行环境限制。与目标平台相关的整数宽度、对齐、字节序、中断与硬件时序，应通过相应的目标环境测试覆盖。

### 3.9.2 使用 unity_config.h

通过编译选项定义 `UNITY_INCLUDE_CONFIG_H`，并把配置文件目录加入 include 路径。配置必须对 `unity.c`、测试源码和 Runner 一致生效。[^config]

下面是板级配置**模板**，`board_test_putchar()` 和 `board_test_flush()` 需要由实际 BSP 实现：

```c
#ifndef UNITY_CONFIG_H
#define UNITY_CONFIG_H

void board_test_putchar(int ch);
void board_test_flush(void);

#define UNITY_OUTPUT_CHAR(ch) board_test_putchar(ch)
#define UNITY_OUTPUT_FLUSH() board_test_flush()
#define UNITY_EXCLUDE_FLOAT

#endif
```

默认输出可由 `UNITY_OUTPUT_CHAR` 重定向到 UART 等通道。若发送存在缓冲，flush 的实现需要保证框架要求刷新时，数据已经按平台约定提交或发送完成。板级时钟与串口初始化应在开始输出前完成。[^config]

| 配置项 | 作用 | 使用原则 |
| --- | --- | --- |
| `UNITY_INCLUDE_CONFIG_H` | 读取自定义配置头文件 | 对所有相关编译单元统一定义 |
| `UNITY_OUTPUT_CHAR` / `UNITY_OUTPUT_FLUSH` | 定制输出和刷新 | 由实际输出通道实现 |
| `UNITY_EXCLUDE_FLOAT` | 去掉浮点断言支持 | 本测试目标不需要浮点断言时使用 |
| `UNITY_INCLUDE_DOUBLE` | 启用 double 断言支持 | 有双精度比较需求时启用 |
| `UNITY_INT_WIDTH` / `UNITY_LONG_WIDTH` / `UNITY_POINTER_WIDTH` | 描述目标类型宽度 | 自动判断不适用时，按实际 ABI 设置 |

> [!warning] 不支持 setjmp 时要重新确认失败控制流
> 默认断言中止机制依赖 setjmp/longjmp。仅定义 `UNITY_EXCLUDE_SETJMP_H` 会改变默认 `TEST_PROTECT` 与 `TEST_ABORT` 的展开，不能继续假定断言能跳出整个测试调用链。特殊平台需要按工具链能力适配并验证 `UNITY_TEST_PROTECT` / `UNITY_TEST_ABORT` 等控制流接口。[^source]

### 3.9.3 RTOS、异步和设备超时

测试可以运行在一个专用 RTOS 任务中。异步接口采用“启动操作 → 等待带超时的完成通知 → 在测试任务检查结果”的流程；回调或 ISR 负责保存结果和通知完成。

测试内部的等待上限与主机端设备超时应分别设置。例如测试等待事件 100 ms，主机允许整个固件测试会话运行若干秒。设备死锁、复位或断电后，即使没有出现 Unity 的 `FAIL`，主机也应将“未正常完成”识别为异常。

## 3.10 自动化验证与常见问题

### 3.10.1 一轮测试怎样算完成

| 检查层次 | 应确认的内容 |
| --- | --- |
| 编译 | 测试目标确实包含业务实现、测试源码和正确版本的 Unity |
| 执行 | 程序或设备成功启动，预期的用例被执行 |
| 结果 | 失败数为 0，忽略数量符合当前测试计划 |
| 完整性 | 用例数量符合预期，测试正常结束，没有超时或崩溃 |
| 可追溯性 | 保存源码版本、构建配置与必要日志 |

CI 应读取进程退出状态。设备执行工具还需要检查会话是否正常结束，不能只在串口中找到一条 `PASS` 就认定整个运行成功。原始日志中应保留首个失败位置，便于回到具体测试和断言。

### 3.10.2 常见问题定位表

| 现象 | 优先检查 |
| --- | --- |
| 找不到 `unity.h` | include 路径是否指向 `vendor/Unity/src` |
| 链接找不到 `UnityBegin` 等函数 | 是否编译并链接了 `unity.c` |
| 链接找不到 `setUp` / `tearDown` | 手写核心 Runner 是否定义了正确签名的回调 |
| `main` 或生命周期回调重复定义 | 是否把多个独立测试程序的源码合并链接了 |
| 新增测试没有运行 | 是否遗漏 `RUN_TEST`，或没有重新生成 Runner |
| 全部显示 PASS，但测试数量为 0 | 是否确实注册并执行了用例 |
| 单独运行成功，组合运行失败 | 静态状态、替身记录、共享资源是否被重置 |
| 数组断言异常读取 | 长度是否把元素个数误写成字节数，指针是否有效 |
| 结构体内存比较失败 | 是否把未定义的 padding 字节当作业务数据比较 |
| 板上没有结果输出 | 输出通道初始化、宏配置可见性、缓冲刷新是否正确 |
| 测试卡住且没有 FAIL | 是否发生无限等待，需要外层超时与故障处理 |

### 3.10.3 本文示例的验证范围

本文示例于 2026-11-30 在 WSL Ubuntu、GCC 15.2.0、Unity v2.7.0 环境下验证：

| 验证对象 | 结果 |
| --- | --- |
| 最小接入示例 | 2 个用例通过 |
| 字节队列示例 | 6 个用例通过 |
| 依赖注入示例 | 2 个用例通过 |
| Fixture 分组示例 | 1 个用例通过 |
| 编译检查 | 四组示例均通过 `-std=c11 -Wall -Wextra -Werror` |
| CMake / CTest | 构建成功，注册的 1 个测试程序通过 |
| 生命周期核对 | 辅助函数断言失败、Setup 失败、忽略用例后均进入清理，后续用例继续运行 |

Runner 生成命令已按官方脚本和文档核对，本次未运行 Ruby 生成流程。CMock 单行示例用于解释生成 API，板级配置需要实际硬件适配；本文不包含硬件实测结果。

## 参考资料

Unity 的具体宏和生命周期行为以固定标签 `v2.7.0` 为基线。下面的源码路径可以直接在该标签的官方仓库中定位。

[^getting-started]: Unity v2.7.0，`docs/UnityGettingStartedGuide.md` 与仓库 README：核心文件、测试函数、生命周期回调与入口。`https://github.com/ThrowTheSwitch/Unity/tree/v2.7.0`
[^assertions]: Unity v2.7.0，`docs/UnityAssertionsReference.md` 与 `src/unity.h`：参数顺序、整数、数组、内存、浮点及消息断言。`https://github.com/ThrowTheSwitch/Unity/blob/v2.7.0/docs/UnityAssertionsReference.md`
[^source]: Unity v2.7.0，`src/unity.c`、`src/unity.h`、`src/unity_internals.h`：宏展开、全局上下文、两个保护区、失败跳转与统计。`https://github.com/ThrowTheSwitch/Unity/tree/v2.7.0/src`
[^helpers]: Unity v2.7.0，`docs/UnityHelperScriptsGuide.md` 与 `auto/generate_test_runner.rb`。`https://github.com/ThrowTheSwitch/Unity/blob/v2.7.0/docs/UnityHelperScriptsGuide.md`
[^fixture]: Unity v2.7.0，`extras/fixture/readme.md`、`extras/fixture/src` 及模板用例。`https://github.com/ThrowTheSwitch/Unity/tree/v2.7.0/extras/fixture`
[^config]: Unity v2.7.0，`docs/UnityConfigurationGuide.md`。`https://github.com/ThrowTheSwitch/Unity/blob/v2.7.0/docs/UnityConfigurationGuide.md`
[^cmock]: CMock 官方文档，`docs/CMock_Summary.md`：根据头文件生成 Mock、预设返回值和调用期望。`https://github.com/ThrowTheSwitch/CMock/blob/master/docs/CMock_Summary.md`
[^ceedling]: Ceedling 官方 README：C 工程构建与测试工作流。`https://github.com/ThrowTheSwitch/Ceedling`
[^cmake]: CMake 官方文档：`add_test` 注册测试，`TIMEOUT` 设置测试进程的执行时限。`https://cmake.org/cmake/help/latest/command/add_test.html`；`https://cmake.org/cmake/help/latest/prop_test/TIMEOUT.html`
