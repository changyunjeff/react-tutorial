# Fiber 数据结构

> 深入理解 Fiber 节点的数据结构、双缓冲机制和副作用链表

---

## 📚 本节目录

1. [Fiber 节点的关键属性](#1-fiber-节点的关键属性)
2. [Fiber 树的双缓冲机制](#2-fiber-树的双缓冲机制)
3. [WorkInProgress 树与 Current 树](#3-workinprogress-树与-current-树)
4. [副作用链表（Effect List）](#4-副作用链表effect-list)

---

## 1. Fiber 节点的关键属性

### 1.1 Fiber 节点的完整结构

**Fiber 节点**是 React 16+ 中的工作单元，它包含了组件的所有信息。

```typescript
// Fiber 节点的完整结构
interface FiberNode {
  // ========== 节点标识 ==========
  tag: WorkTag;              // 节点类型（函数组件、类组件、原生元素等）
  key: string | null;         // Diff 用的 key
  type: any;                 // 元素类型（'div', Component, 等）
  elementType: any;           // 元素类型（与 type 类似，但可能不同）
  stateNode: any;            // 对应的真实 DOM 节点或组件实例
  
  // ========== 树形结构 ==========
  return: FiberNode | null;   // 父节点
  child: FiberNode | null;    // 第一个子节点
  sibling: FiberNode | null;  // 下一个兄弟节点
  index: number;              // 在父节点中的索引
  
  // ========== 工作相关 ==========
  pendingProps: any;          // 新的 props（待处理）
  memoizedProps: any;         // 旧的 props（已处理）
  memoizedState: any;         // 状态（Hooks、类组件的 state）
  updateQueue: UpdateQueue | null;  // 更新队列
  
  // ========== 副作用 ==========
  flags: Flags;               // 副作用标记（Placement、Update、Deletion 等）
  subtreeFlags: Flags;        // 子树中的副作用标记
  deletions: FiberNode[] | null;  // 待删除的子节点
  
  // ========== 优先级 ==========
  lanes: Lanes;               // 当前节点的优先级
  childLanes: Lanes;          // 子节点的优先级
  
  // ========== 双缓冲 ==========
  alternate: FiberNode | null; // 对应的另一个 Fiber 节点（WorkInProgress 或 Current）
  
  // ========== 其他 ==========
  ref: RefObject | null;       // ref
  mode: TypeOfMode;           // 模式（Concurrent、Blocking、Legacy）
  // ...
}
```

### 1.2 关键属性详解

#### 1.2.1 tag（节点类型）

```typescript
// WorkTag 枚举
enum WorkTag {
  FunctionComponent = 0,      // 函数组件
  ClassComponent = 1,          // 类组件
  IndeterminateComponent = 2,  // 未确定的组件（首次渲染时）
  HostRoot = 3,                // 根节点
  HostPortal = 4,              // Portal
  HostComponent = 5,           // 原生 DOM 元素（div、span 等）
  HostText = 6,                // 文本节点
  Fragment = 7,                // Fragment
  Mode = 8,                    // Mode（StrictMode 等）
  ContextConsumer = 9,         // Context Consumer
  ContextProvider = 10,        // Context Provider
  ForwardRef = 11,             // forwardRef
  Profiler = 12,               // Profiler
  SuspenseComponent = 13,     // Suspense
  MemoComponent = 14,         // React.memo
  SimpleMemoComponent = 15,    // 简单 memo 组件
  LazyComponent = 16,         // lazy 组件
  IncompleteClassComponent = 17, // 未完成的类组件
  // ...
}

// 使用示例
function createFiber(tag: WorkTag, key: string | null, type: any): FiberNode {
  return {
    tag,
    key,
    type,
    // ...
  };
}
```

#### 1.2.2 树形结构属性

```typescript
// Fiber 树的连接方式
interface FiberNode {
  return: FiberNode | null;   // 父节点
  child: FiberNode | null;    // 第一个子节点
  sibling: FiberNode | null;  // 下一个兄弟节点
  index: number;              // 在父节点中的索引
}

// 树形结构示例
//        App (return: null)
//         |
//      child
//         |
//      div (return: App, sibling: null)
//         |
//      child
//         |
//      Header (return: div, sibling: Content)
//         |
//      sibling
//         |
//      Content (return: div, sibling: Footer)
//         |
//      sibling
//         |
//      Footer (return: div, sibling: null)
```

#### 1.2.3 工作相关属性

```typescript
// 工作相关属性
interface FiberNode {
  pendingProps: any;          // 新的 props（待处理）
  memoizedProps: any;         // 旧的 props（已处理）
  memoizedState: any;         // 状态
  updateQueue: UpdateQueue | null;  // 更新队列
}

// 更新流程
function updateFiber(fiber: FiberNode, newProps: any) {
  // 1. 保存新的 props
  fiber.pendingProps = newProps;
  
  // 2. 处理更新
  processUpdateQueue(fiber);
  
  // 3. 更新 memoizedProps
  fiber.memoizedProps = newProps;
}
```

#### 1.2.4 副作用标记（flags）

```typescript
// Flags 枚举（简化）
enum Flags {
  NoFlags = 0,
  Placement = 1 << 0,        // 0b00000001 - 插入
  Update = 1 << 1,            // 0b00000010 - 更新
  Deletion = 1 << 2,          // 0b00000100 - 删除
  ChildDeletion = 1 << 3,     // 0b00001000 - 子节点删除
  ContentReset = 1 << 4,      // 0b00010000 - 内容重置
  Ref = 1 << 5,               // 0b00100000 - ref
  Snapshot = 1 << 6,          // 0b01000000 - 快照
  Passive = 1 << 7,           // 0b10000000 - useEffect
  // ...
}

// 使用示例
function markFiber(fiber: FiberNode, flag: Flags) {
  fiber.flags |= flag;  // 添加标记
}

function hasFlag(fiber: FiberNode, flag: Flags): boolean {
  return (fiber.flags & flag) !== 0;
}
```

#### 1.2.5 优先级（lanes）

```typescript
// Lanes 模型（简化）
type Lanes = number;
type Lane = number;

// 优先级定义
const NoLanes: Lanes = 0;
const NoLane: Lane = 0;

const SyncLane: Lane = 0b0000000000000000000000000000001;  // 同步
const InputContinuousLane: Lane = 0b0000000000000000000000000000010;  // 输入连续
const DefaultLane: Lane = 0b0000000000000000000000000000100;  // 默认
const TransitionLane: Lane = 0b0000000000000000000000000001000;  // 过渡
// ...

// 使用示例
function scheduleUpdate(fiber: FiberNode, lane: Lane) {
  fiber.lanes |= lane;  // 设置优先级
}
```

### 1.3 Fiber 节点的创建

```typescript
// 创建 Fiber 节点
function createFiber(
  tag: WorkTag,
  pendingProps: any,
  key: string | null,
  mode: TypeOfMode
): FiberNode {
  return {
    tag,
    key,
    type: null,
    elementType: null,
    stateNode: null,
    
    return: null,
    child: null,
    sibling: null,
    index: 0,
    
    pendingProps,
    memoizedProps: null,
    memoizedState: null,
    updateQueue: null,
    
    flags: NoFlags,
    subtreeFlags: NoFlags,
    deletions: null,
    
    lanes: NoLanes,
    childLanes: NoLanes,
    
    alternate: null,
    
    ref: null,
    mode,
  };
}

// 从 React 元素创建 Fiber
function createFiberFromElement(element: ReactElement): FiberNode {
  const { type, key, props } = element;
  
  let tag: WorkTag;
  if (typeof type === 'function') {
    tag = FunctionComponent;
  } else if (typeof type === 'string') {
    tag = HostComponent;
  } else {
    tag = IndeterminateComponent;
  }
  
  const fiber = createFiber(tag, props, key, mode);
  fiber.type = type;
  fiber.elementType = type;
  
  return fiber;
}
```

---

## 2. Fiber 树的双缓冲机制

### 2.1 什么是双缓冲？

**双缓冲（Double Buffering）**是一种图形渲染技术，在 React 中用于实现可中断的渲染。

**核心思想**：

```
1. 维护两棵 Fiber 树：
   - Current 树：当前显示在屏幕上的树
   - WorkInProgress 树：正在构建的新树

2. 渲染过程：
   - 在 WorkInProgress 树上进行所有工作
   - 完成后，WorkInProgress 树成为新的 Current 树
   - 旧的 Current 树成为新的 WorkInProgress 树

3. 优势：
   - 可以随时中断 WorkInProgress 树的工作
   - 不会影响 Current 树（用户看到的界面）
   - 可以复用 Current 树的节点
```

### 2.2 双缓冲的工作流程

**初始状态**：

```
Current 树：
  App
   |
  div
   |
  Header

WorkInProgress 树：null（还未创建）
```

**开始渲染**：

```
1. 从 Current 树的根节点开始
2. 创建对应的 WorkInProgress 节点
3. 通过 alternate 连接两个节点

Current 树：          WorkInProgress 树：
  App ←alternate→      App (新建)
   |                    |
  div ←alternate→      div (新建)
   |                    |
  Header ←alternate→   Header (新建)
```

**渲染过程**：

```
1. 在 WorkInProgress 树上进行所有工作
2. 可以随时中断，不会影响 Current 树
3. 如果中断，可以丢弃 WorkInProgress 树
4. 如果完成，WorkInProgress 树成为新的 Current 树
```

**完成渲染**：

```
1. WorkInProgress 树完成
2. 交换两棵树：
   - WorkInProgress 树 → Current 树
   - Current 树 → WorkInProgress 树

新的 Current 树：     新的 WorkInProgress 树：
  App (原 WorkInProgress)  App (原 Current)
   |                        |
  div                       div
   |                        |
  Header                    Header
```

### 2.3 双缓冲的优势

**优势 1：可中断渲染**

```typescript
// 场景：渲染被中断
function renderRoot(root: FiberNode) {
  let workInProgress = root;
  
  while (workInProgress !== null) {
    // 处理当前节点
    workInProgress = performUnitOfWork(workInProgress);
    
    // 检查是否需要中断
    if (shouldYield()) {
      // 中断渲染
      // WorkInProgress 树可以丢弃，不影响 Current 树
      return;
    }
  }
  
  // 完成渲染，交换两棵树
  commitRoot(root);
}
```

**优势 2：状态一致性**

```typescript
// 场景：渲染过程中状态改变
function Component() {
  const [count, setCount] = useState(0);
  
  // 渲染开始
  // WorkInProgress 树：count = 0
  
  // 用户点击，count 变为 1
  // Current 树：count = 0（不变）
  // WorkInProgress 树：可以丢弃，重新开始
  
  // 重新渲染
  // WorkInProgress 树：count = 1
}
```

**优势 3：节点复用**

```typescript
// 场景：复用 Current 树的节点
function reconcileChildFibers(
  returnFiber: FiberNode,
  currentFirstChild: FiberNode | null,
  newChild: any
): FiberNode | null {
  // 如果有对应的 Current 节点，可以复用
  if (currentFirstChild !== null && 
      currentFirstChild.key === newChild.key &&
      currentFirstChild.type === newChild.type) {
    // 复用节点
    const existing = useFiber(currentFirstChild, newChild.props);
    return existing;
  }
  
  // 否则创建新节点
  return createFiberFromElement(newChild);
}
```

### 2.4 alternate 属性的作用

**alternate 属性**连接 Current 树和 WorkInProgress 树中的对应节点。

```typescript
// alternate 的使用
function cloneChildFibers(current: FiberNode, workInProgress: FiberNode) {
  if (current.child === null) {
    workInProgress.child = null;
    return;
  }
  
  // 复用 Current 节点
  let currentChild = current.child;
  let newChild = createWorkInProgress(currentChild, currentChild.pendingProps);
  workInProgress.child = newChild;
  
  // 设置 alternate
  newChild.return = workInProgress;
  newChild.alternate = currentChild;
  currentChild.alternate = newChild;
  
  // 处理兄弟节点
  currentChild = currentChild.sibling;
  while (currentChild !== null) {
    const nextSibling = createWorkInProgress(currentChild, currentChild.pendingProps);
    newChild.sibling = nextSibling;
    nextSibling.return = workInProgress;
    nextSibling.alternate = currentChild;
    currentChild.alternate = nextSibling;
    
    newChild = nextSibling;
    currentChild = currentChild.sibling;
  }
}
```

---

## 3. WorkInProgress 树与 Current 树

### 3.1 两棵树的关系

**Current 树**：
- 当前显示在屏幕上的树
- 用户看到的界面对应的树
- 渲染完成后，WorkInProgress 树会成为新的 Current 树

**WorkInProgress 树**：
- 正在构建的新树
- 所有渲染工作在这棵树上进行
- 可以随时中断，不会影响 Current 树

**关系图**：

```
渲染前：
Current 树：显示在屏幕上
WorkInProgress 树：null

渲染中：
Current 树：显示在屏幕上（不变）
WorkInProgress 树：正在构建（可以中断）

渲染后：
Current 树：新的树（原 WorkInProgress）
WorkInProgress 树：null（等待下次渲染）
```

### 3.2 创建 WorkInProgress 节点

```typescript
// 从 Current 节点创建 WorkInProgress 节点
function createWorkInProgress(
  current: FiberNode,
  pendingProps: any
): FiberNode {
  let workInProgress = current.alternate;
  
  if (workInProgress === null) {
    // 没有对应的 WorkInProgress 节点，创建新的
    workInProgress = createFiber(
      current.tag,
      pendingProps,
      current.key,
      current.mode
    );
    
    workInProgress.type = current.type;
    workInProgress.stateNode = current.stateNode;
    workInProgress.alternate = current;
    current.alternate = workInProgress;
  } else {
    // 复用已有的 WorkInProgress 节点
    workInProgress.pendingProps = pendingProps;
    workInProgress.type = current.type;
    workInProgress.flags = NoFlags;
    workInProgress.subtreeFlags = NoFlags;
    workInProgress.deletions = null;
  }
  
  // 复制其他属性
  workInProgress.child = current.child;
  workInProgress.sibling = current.sibling;
  workInProgress.index = current.index;
  workInProgress.ref = current.ref;
  workInProgress.memoizedProps = current.memoizedProps;
  workInProgress.memoizedState = current.memoizedState;
  workInProgress.updateQueue = current.updateQueue;
  workInProgress.lanes = current.lanes;
  workInProgress.childLanes = current.childLanes;
  
  return workInProgress;
}
```

### 3.3 两棵树的切换

```typescript
// 完成渲染后，切换两棵树
function commitRoot(root: FiberNode) {
  const finishedWork = root.current.alternate;
  
  // 1. 执行副作用（Commit 阶段）
  commitMutationEffects(root, finishedWork);
  
  // 2. 切换两棵树
  root.current = finishedWork;
  
  // 3. 清理
  root.current.alternate = null;
}
```

### 3.4 实际案例

**案例 1：首次渲染**

```typescript
// 首次渲染
function renderRoot(root: FiberNode) {
  // 1. 创建 WorkInProgress 树
  const workInProgress = createWorkInProgress(root.current, null);
  
  // 2. 在 WorkInProgress 树上工作
  workLoopSync(workInProgress);
  
  // 3. 完成渲染，切换两棵树
  root.current = workInProgress;
}
```

**案例 2：更新渲染**

```typescript
// 更新渲染
function updateRoot(root: FiberNode) {
  // 1. 从 Current 树创建 WorkInProgress 树
  const current = root.current;
  const workInProgress = createWorkInProgress(current, null);
  
  // 2. 在 WorkInProgress 树上工作
  workLoopConcurrent(workInProgress);
  
  // 3. 如果完成，切换两棵树
  if (workInProgress !== null) {
    root.current = workInProgress;
  }
}
```

---

## 4. 副作用链表（Effect List）

### 4.1 什么是副作用？

**副作用（Side Effect）**是指在渲染过程中需要执行的操作，如：
- DOM 操作（插入、更新、删除）
- 生命周期方法（componentDidMount、componentDidUpdate）
- Hooks 的 effect（useEffect）

### 4.2 副作用链表的结构

**Effect List**是一个链表，包含所有需要执行副作用的 Fiber 节点。

```typescript
// 副作用链表的结构
interface Effect {
  tag: Flags;              // 副作用类型
  create: () => void;       // 创建函数
  destroy: () => void;      // 销毁函数
  deps: any[];             // 依赖数组
  next: Effect | null;      // 下一个副作用
}

// Fiber 节点中的副作用
interface FiberNode {
  flags: Flags;            // 副作用标记
  firstEffect: FiberNode | null;  // 第一个副作用节点
  lastEffect: FiberNode | null;   // 最后一个副作用节点
  nextEffect: FiberNode | null;   // 下一个副作用节点
}
```

### 4.3 副作用链表的构建

**构建过程**：

```typescript
// 在 completeWork 阶段构建副作用链表
function completeWork(
  current: FiberNode | null,
  workInProgress: FiberNode,
  renderLanes: Lanes
): FiberNode | null {
  const newProps = workInProgress.pendingProps;
  
  switch (workInProgress.tag) {
    case HostComponent: {
      // 原生 DOM 元素
      if (current !== null && workInProgress.stateNode !== null) {
        // 更新
        updateHostComponent(current, workInProgress, newProps);
      } else {
        // 创建
        const instance = createInstance(workInProgress.type, newProps);
        appendAllChildren(instance, workInProgress);
        workInProgress.stateNode = instance;
      }
      
      // 标记副作用
      if (current === null) {
        workInProgress.flags |= Placement;  // 插入
      } else if (needsUpdate(current, workInProgress)) {
        workInProgress.flags |= Update;    // 更新
      }
      
      // 将副作用添加到链表
      if (workInProgress.flags !== NoFlags) {
        appendEffect(workInProgress.return, workInProgress);
      }
      
      return null;
    }
    
    case FunctionComponent: {
      // 函数组件
      // 处理 Hooks 的副作用
      if (workInProgress.flags & Passive) {
        // useEffect 的副作用
        appendEffect(workInProgress.return, workInProgress);
      }
      
      return null;
    }
    
    // ... 其他类型
  }
}

// 将副作用添加到链表
function appendEffect(
  returnFiber: FiberNode | null,
  effectFiber: FiberNode
) {
  if (returnFiber === null) {
    return;
  }
  
  if (returnFiber.lastEffect === null) {
    returnFiber.firstEffect = effectFiber;
  } else {
    returnFiber.lastEffect.nextEffect = effectFiber;
  }
  
  returnFiber.lastEffect = effectFiber;
}
```

### 4.4 副作用链表的执行

**执行顺序**：

```
1. 从根节点开始
2. 遍历副作用链表
3. 按照顺序执行副作用
4. 先执行子节点的副作用，再执行父节点的副作用
```

**执行过程**：

```typescript
// 在 Commit 阶段执行副作用
function commitMutationEffects(
  root: FiberNode,
  finishedWork: FiberNode
) {
  // 1. 执行删除操作（从子节点到父节点）
  commitDeletionEffects(root, finishedWork);
  
  // 2. 执行插入和更新操作（从子节点到父节点）
  commitPlacementEffects(finishedWork);
  commitUpdateEffects(finishedWork);
  
  // 3. 执行 Hooks 的副作用
  commitPassiveEffects(finishedWork);
}

// 执行删除操作
function commitDeletionEffects(
  root: FiberNode,
  returnFiber: FiberNode
) {
  let effect = returnFiber.firstEffect;
  
  while (effect !== null) {
    const nextEffect = effect.nextEffect;
    
    if (effect.flags & Deletion) {
      // 执行删除
      commitDeletion(root, effect);
    }
    
    effect = nextEffect;
  }
}

// 执行插入和更新操作
function commitPlacementEffects(finishedWork: FiberNode) {
  let effect = finishedWork.firstEffect;
  
  while (effect !== null) {
    const nextEffect = effect.nextEffect;
    
    if (effect.flags & Placement) {
      // 执行插入
      commitPlacement(effect);
    } else if (effect.flags & Update) {
      // 执行更新
      commitUpdate(effect);
    }
    
    effect = nextEffect;
  }
}
```

### 4.5 实际案例

**案例 1：DOM 操作**

```jsx
// 组件
function App() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>
        Count: {count}
      </button>
    </div>
  );
}

// 副作用链表（count 从 0 变为 1）：
// 1. button 节点：Update（更新文本）
// 2. div 节点：无副作用
// 3. App 节点：无副作用
```

**案例 2：Hooks 副作用**

```jsx
// 组件
function Component() {
  useEffect(() => {
    console.log('mounted');
    return () => console.log('unmounted');
  }, []);
  
  return <div>Hello</div>;
}

// 副作用链表：
// 1. div 节点：Placement（插入）
// 2. Component 节点：Passive（useEffect）
```

---

## 📝 本节要点总结

### Fiber 节点的关键属性

- **节点标识**：tag、key、type、stateNode
- **树形结构**：return、child、sibling
- **工作相关**：pendingProps、memoizedProps、memoizedState
- **副作用**：flags、subtreeFlags、deletions
- **优先级**：lanes、childLanes

### Fiber 树的双缓冲机制

- **两棵树**：Current 树和 WorkInProgress 树
- **优势**：可中断渲染、状态一致性、节点复用
- **切换**：渲染完成后交换两棵树

### WorkInProgress 树与 Current 树

- **Current 树**：当前显示在屏幕上的树
- **WorkInProgress 树**：正在构建的新树
- **关系**：通过 alternate 属性连接

### 副作用链表

- **结构**：链表形式，包含所有需要执行副作用的节点
- **构建**：在 completeWork 阶段构建
- **执行**：在 Commit 阶段执行，按照顺序执行

---

## 🔗 相关资源

- [React 源码 - Fiber 节点](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactFiber.js)
- [React Fiber 架构详解](https://react.iamkasong.com/process/fiber-mental.html)
- [双缓冲机制](https://react.iamkasong.com/process/doubleBuffer.html)

