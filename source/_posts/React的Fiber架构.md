---
title: React的Fiber架构
date: 2026-12-06 11:40:17
categories: 前端
tags: React
---

# 1. 为什么需要 Fiber 架构

早期React（16版本之前）生成 DOM 树的算法，采用的是JS引擎原生的**函数递归调用**的形式。由于是**同步递归**，任务一旦开始就无法中断，主线程被长时间占用，可能导致页面卡顿等情况。

Fiber 的设计目标：

- **可中断异步渲染**：将同步递归的调和过程拆解为可暂停/恢复的异步任务
- **优先级调度**：高优先级任务（如用户输入）可打断低优先级任务（如数据更新）
- **并发模式基础**：为  `Suspense`、`useTransition`  等特性提供底层支持

<br/>

# 2. Fiber 节点的设计

Fiber 本质是**基于链表的增量式协调模型**，每个组件对应一个 Fiber 节点，构成**双向链表树结构**，包含以下信息：

- 组件类型：函数组件、类组件、原生标签
- 状态与副作用：Hooks 状态等
- 调度信息：任务优先级（`lane` 模型）
- 链表指针：`child`（子节点）、`sibling`（兄弟节点）、`return`（父节点）

<br/>

# 3. Fiber 协调流程（两阶段提交）

**阶段一：Render 阶段（可中断）**

React 通过**遍历**代替递归的方式结合 Diff 算法和双缓存机制构建 Fiber 树。

- 其内部实现了一套独有的调度机制，实现类似 `requestIdleCallback` API 的方式，仅在浏览器空闲时执行，避免阻塞主线程。

- Fiber Scheduler 内部维护了一个 `taskQueue`，每个任务对象按照**优先级**进行排列（从这个角度讲，这个 `taskQueue` 的名字存在误导，不是一个队列，而是一个**小顶堆**）。

  任务优先级分为五种：

  ```js
  // 优先级从高到低
  ImmediatePriority（用户输入）
  UserBlockingPriority（悬停、点击）
  NormalPriority（数据请求）
  LowPriority（分析日志）
  IdlePriority（非必要任务）
  ```

- 首先，Scheduler 会通过 `MessageChannel` 向宏任务队列投递一条消息，产生一个宏任务作为“闹钟”；它本身几乎不做业务，只负责唤醒调度循环继续工作。

  另外，Scheduler 还将调度任务拆分为多个工作单元，且有**5ms时间窗口**限制，当处理完一个 Fiber 节点，调度任务会向 Scheduler 询问是否可以继续，如果超过了5ms，调度任务将会暂停，同时 Scheduler 会再次投递宏任务，等待下一次被唤醒。

  所以，Fiber 架构的调度机制，实际上是依靠**宏任务队列和时间窗口**实现的，借助这种方式释放主线程，从而实现**可暂停/恢复**的特性。

- 如果出现更高优先级任务，正在进行中的任务会被中断，没有构建完成的树可能会被舍弃，但由于更新操作保存在 Fiber 节点内部的 `updateQueue` 中，所以更新内容不会丢失。这体现了 Fiber 架构的**优先级调度**特性和**可中断**特性。

- 每个 Fiber 节点上保存了 `lanes` 记录待处理更新的优先级，它的粒度比 Scheduler 更细。当一个更新产生时，React 会根据事件/更新类型计算一个合适的 `lane` ，这个新生成的 `lane` 会被合并到源 Fiber 及其父路径上相关 Fiber 节点的 `lanes` 字段中。

  Reconciler 会选出本次更新的 `renderLanes` ，在随后的渲染阶段，每个 Fiber 节点会基于 `renderLanes` 进行**与运算**，判断是否包含本次需要处理的更新，只有匹配上的节点才会被实际处理。

  >完整链路：
  >
  >事件/更新优先级 -> Lane -> 合并到 Fiber/Root -> Reconciler 选出 nextLanes/renderLanes -> 转换为 Scheduler 优先级 -> Scheduler 调度回调 -> 渲染阶段按 renderLanes 处理 Fiber

<br/>

**阶段一：Commit 阶段（不可中断）**

将阶段一收集到的副作用（如 DOM 操作、生命周期调用）同步应用到DOM，确保 UI 一致性。

- 副作用类型：
  - **BeforeMutation**：`getSnapshotBeforeUpdate`

  - **Mutation**：DOM 插入/更新/删除

  - **Layout**：`useLayoutEffect`、`componentDidMount`/`Update`

<br/>

# 补充：Scheduler 和 Reconciler

1. 职责定位

   * Scheduler：宏观的任务调度。它的核心是**优先级排序**，确保高优先级的任务优先获得执行权

   * Reconciler：具体的协调（Reconcile）工作。它的核心是**找出变化**，调用组件的 `render` 方法，执行 Diff 算法，并给需要变更的 Fiber 节点打上副作用标记（如 `Placement`、`Update`）

2. 工作循环

   * Scheduler：运行的是**任务调度循环**
   * Reconciler：运行的是**Fiber 构造循环**（`workLoop`）

3. 可中断性的实现层级

   * Scheduler：提供**让出主线程的机制**。它通过 `shouldYield` 等机制，在时间切片用尽时，通知 Reconciler 暂停工作，把控制权交还给浏览器。**它决定“何时该暂停”**。
   * Reconciler：执行**具体的暂停与恢复**。它在 `workLoop` 中配合 `shouldYield()` 检查，真正地停止 Fiber 树的遍历，并在后续被调度时从暂停处恢复。**它负责“如何暂停与继续”**。

4. 依赖关系

   * Scheduler：相对独立，不依赖 Reconciler
   * Reconciler：**依赖 Scheduler**

总结：Scheduler 是**决策层**，决定了渲染工作的**节奏和顺序**；Reconciler 是**执行层**，决定了渲染工作的**内容和结果**。
