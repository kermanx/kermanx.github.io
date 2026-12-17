---
sidebar: false
outline: [2, 3]
prev:
  text: "Notes"
  link: "/notes/"
next: false
title: Agent Harness
---

# Agent Harness

## Agent = Model + Harness

Harness 承担三个相对独立的方面：

1. **给模型兜底**：上下文压缩、重试、沙箱。
2. **让模型与世界交互**：文件系统工具、computer use。
3. **产品（人怎么使用）**：Steer、Session。

随着模型能力提升，第一点逐渐变小，第二点逐渐变大，第三点则会不断变化。

### Harness 本身有多难？

- 显然瓶颈并非算力，但为啥国内总是落后一步？
- 不需要什么神奇的算法，工程上也没有特殊性，而作为一个产品也没有特殊性
- 很多次注意到 Infra team 的人设计并实现了可能更有潜力的 Harness 功能

## Harness 的迭代困境

### 测评噪声比信号大

固定同一模型权重，改动 Harness 后的评测同时受两类噪声支配：

- **无偏随机噪声**：采样与环境波动导致的多次运行起伏，可通过多次 repeat 取平均解决。
- **有偏噪声**：与任务本身无关的改动，会导致同一模型在某一道题上固定涨点，同时在另一道题上固定跌点。此类偏移无法靠 repeat 消除。“进 pattern 了”。

一个改动本身可能只带来约 0.1 个点的真实提升，但无偏随机噪声可达 5 个点、有偏噪声可达 2 个点，真实信号完全被淹没。

那么如何迭代？
- 分析轨迹（Trajectory）级的行为，找出改动引入的真实影响。
- 根据经验猜一个做法。

### 模型训练协同效果未知

如果一个 Harness 改动你认为应当是有益的，但是现在的模型在它上面会产生一个坏行为。

你无法保证下一版模型一定能避免这个坏行为，更无法保证涨点。

也没有精力去让模型侧专门做实验/专项训练。

加之大家会有不同的看法，你没法说服别人。

结论：做不了。

### 本质：模型过拟合了 Harness

其实上面两个问题的根源都在于此。

为什么会这样？从直接原因来看，是因为训练阶段（尤其是 Midtrain 和 RL）是在特定的 Harness 环境下进行的，模型学会了依赖这些环境特性，从而在推理期对 Harness 的改动表现出敏感性。

尤其是 RL：它事实上鼓励模型背住特定 Harness 环境，这样模型才能表现得更好。

如果给模型一组陌生的 tool，即使模型具有较好的泛化能力，它一定是需要一定的思维量来理解这组 tool 如何搭配使用最为高效。
如果要彻底排除过拟合，那么对于任何一组 tool，模型都应当有这样一个思考过程。但这个在现阶段是不可接受的。

## 成本、缓存与上下文

### 真实推理成本与计价公式

服务端真实硬件成本的构成很复杂，但是计价公式却很简单（线性加权的输入、输出、缓存写、缓存读）。

这里肯定有 gap: 为了推理厂商的成本优化，还是为了用户的钱包优化？暂且认为 gap 不大，只需面向用户的钱包优化。

### 缓存命中率并不能说明 Harness 的优劣

一方面，尽可能保证缓存命中从来不是竞争点，而是不难做到的必做项。

一方面，缓存命中率高和总成本低有时候是矛盾的目标。

例如：一个对话共 3 步、每步输出 `100k`。若将第 2 步拆成连续 2 步各输出 `50k`，整体成本增加，但缓存命中率反而提高。

### 前缀依赖可能是本质的

但是，追加信息的形式和粒度可能会发生变化。比如：

- Skydive: 半双工的音视频输入+computer use 操作
- 一种设想：预先独立 prefill 一块文本，直接拼入当前上下文

## 一种可能的核心设计

### 可扩展架构

- DI Service：职责与装配分离
- HMR
- 可靠的开放扩展：`ExtensibleVariants` 与 `ExtensibleFields`
- Composable Reactivity

带来的好处：

- 不难实现在模型层面和官方版本表现一致的 Agent preset: Codex, DSH, Kimi Code, Pi；此外还有 ACP。
- 插件化的好处不必多说

### 极简的 Context

`Context = history ++ pending`，是一个数组。

只有两种操作：

- 修改 pending 数组里的内容
- 移动 history 和 pending 的边界

带来的好处包括：

- 再也不需要 Inbox、Queue 这样的中间队列来管理待处理消息
- Compaction 不再是基本原语

### Agent Loop 不再是 Loop

传统 Agent 用命令式的 `while (true)` 循环驱动。

将其反转为状态驱动的响应式执行：

```ts
watch(
  () => !isRunning.value                            // 当前空闲
    && !blockingError.value                         // 没有阻塞性错误
    && model.isValidContext(context)                // 请求合法
    && context.pending.some(m => !m.supplementary), // 请求有必要发出
  async (shouldRun) => {
    if (!shouldRun) return;
    context.history.push(...context.pending.splice(0));
    const outputs = model.request(context.history);
    context.pending.push(...outputs);
    for (const output of outputs) {
      // call handler for each output
    }
  },
  { immediate: true }
)
```

不再有 turn 的概念，很多很难界定的边界问题也随之消失。

### 不与现有的 LLM API 协议耦合

大部分 Harness 都有兼容多种 LLM API 协议的抽象层。这件事本身很 trivial，因为市面上的 LLM API 几乎是完全同构的。

如果有一天不再有 `UserMessage`、tool 这样的概念，也不会影响核心逻辑。

### 按状态性质分层的存储

- 并非 JSONL 式的线性 log 结构，也不是只存最终状态

不同性质的状态各归其位：

- **历史消息（`LinkedTree`）**：构造上下文、翻历史逆向懒读，Fork 仅移动指针；
- **随时间线演进的状态（`Context.state`）**：挂在树上，随历史一起回退或分叉；
- **会话级独立状态（`SessionStorage`）**：简单的 KV；
- **统一写入语义（`SqliteService`）**：运行时以内存为真相源，`write()` 同步入队不返回 Promise，同一同步段自动合并为原子事务并保证崩溃前缀一致，业务层不需要异步落盘或防竞态的 hack。

### Workspace - Session 二级管理

Workspace 是对一组相关 Session 的管理单元，可以配置多个文件夹、执行环境、以及其他资源的组合。

Session 是一个具体的会话。

### 运行环境的 X : Y : Z : W 分层

从一开始就按四层概念拆分运行环境，而非按单机 `1:1:1:1` 写死：

- **X（`Surface`）**：前端交互面（多个浏览器 Tab、手机）
- **Y（`Gateway`）**：概念上的接入与路由层（后端）
- **Z（`Harness`）**：Agent Session 的编排和管理
- **W（`Executor`）**：工具执行环境（指向不同目录、设备或沙箱）
