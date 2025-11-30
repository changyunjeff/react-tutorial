# Fiber 工作原理

> 深入理解 Fiber 的工作流程，包括任务调度、Render 阶段、Commit 阶段和 Lane 模型

---

## 📚 本节目录

1. [任务调度与优先级](#1-任务调度与优先级)
2. [Render 阶段（可中断）](#2-render-阶段可中断)
3. [Commit 阶段（不可中断）](#3-commit-阶段不可中断)
4. [Lane 模型与优先级调度](#4-lane-模型与优先级调度)

---

## 1. 任务调度与优先级

### 1.1 Scheduler 调度器

**Scheduler**是 React 的任务调度器，负责调度所有需要执行的任务。

**核心功能**：

1. **任务优先级管理**
2. **时间切片**
3. **任务队列管理**

```typescript
// Scheduler 的简化实现
interface Task {
  id: number;
  callback: () => void;
  priorityLevel: number;
  startTime: number;
  expirationTime: number;
}

class Scheduler {
  private taskQueue: Task[] = [];
  private timerQueue: Task[] = [];
  private isHostCallbackScheduled: boolean = false;
  private isPerformingWork: boolean = false;
  
  // 调度任务
  scheduleCallback(
    priorityLevel: number,
    callback: () => void,
    options?: { delay?: number }
  ): Task {
    const currentTime = getCurrentTime();
    let startTime: number;
    
    if (options?.delay) {
      startTime = currentTime + options.delay;
    } else {
      startTime = currentTime;
    }
    
    let timeout: number;
    switch (priorityLevel) {
      case ImmediatePriority:
        timeout = -1;  // 立即执行
        break;
      case UserBlockingPriority:
        timeout = 250;  // 250ms
        break;
      case NormalPriority:
        timeout = 5000;  // 5s
        break;
      case LowPriority:
        timeout = 10000;  // 10s
        break;
      case IdlePriority:
        timeout = 1073741823;  // 最大时间
        break;
    }
    
    const expirationTime = startTime + timeout;
    const task: Task = {
      id: taskIdCounter++,
      callback,
      priorityLevel,
      startTime,
      expirationTime,
    };
    
    if (startTime > currentTime) {
      // 延迟任务
      pushTimerQueue(task);
    } else {
      // 立即任务
      pushTaskQueue(task);
    }
    
    requestHostCallback();
    return task;
  }
  
  // 执行任务
  private flushWork(hasTimeRemaining: boolean, initialTime: number) {
    this.isPerformingWork = true;
    
    try {
      if (hasTimeRemaining) {
        // 有时间，执行任务
        let currentTime = initialTime;
        advanceTimers(currentTime);
        
        currentTask = peekTaskQueue();
        while (currentTask !== null) {
          if (currentTask.expirationTime > currentTime && hasTimeRemaining) {
            // 任务未过期，执行
            const callback = currentTask.callback;
            if (callback !== null) {
              currentTask.callback = null;
              const didUserCallbackTimeout = currentTask.expirationTime <= currentTime;
              const continuationCallback = callback(didUserCallbackTimeout);
              
              if (typeof continuationCallback === 'function') {
                // 还有工作，继续
                currentTask.callback = continuationCallback;
              } else {
                // 工作完成
                popTaskQueue();
              }
            } else {
              popTaskQueue();
            }
          } else {
            // 任务过期或没有时间，退出
            break;
          }
          
          currentTask = peekTaskQueue();
        }
      } else {
        // 没有时间，执行过期任务
        currentTask = peekTaskQueue();
        while (currentTask !== null) {
          const callback = currentTask.callback;
          if (callback !== null) {
            currentTask.callback = null;
            callback(true);  // 过期
          }
          popTaskQueue();
          currentTask = peekTaskQueue();
        }
      }
    } finally {
      this.isPerformingWork = false;
    }
  }
}
```

### 1.2 优先级系统

**优先级定义**：

```typescript
// 优先级枚举
enum PriorityLevel {
  ImmediatePriority = 1,      // 立即（同步）
  UserBlockingPriority = 2,   // 用户阻塞（用户交互）
  NormalPriority = 3,        // 普通（默认）
  LowPriority = 4,           // 低（数据获取）
  IdlePriority = 5,          // 空闲（后台任务）
}

// 优先级到超时时间的映射
const timeoutForPriorityLevel = {
  [ImmediatePriority]: -1,
  [UserBlockingPriority]: 250,
  [NormalPriority]: 5000,
  [LowPriority]: 10000,
  [IdlePriority]: 1073741823,
};
```

### 1.3 时间切片

**时间切片**：将长时间运行的任务分割成多个小任务。

```typescript
// 时间切片的实现
function shouldYield(): boolean {
  const timeElapsed = getCurrentTime() - startTime;
  
  if (timeElapsed < frameInterval) {
    // 还有时间，继续执行
    return false;
  }
  
  // 没有时间了，让出控制权
  return true;
}

// 工作循环
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    workInProgress = performUnitOfWork(workInProgress);
  }
}
```

---

## 2. Render 阶段（可中断）

### 2.1 Render 阶段的流程

**Render 阶段**是 Fiber 架构的核心，负责构建 WorkInProgress 树。

**主要步骤**：

```
1. beginWork：处理当前节点
   ↓
2. 递归处理子节点
   ↓
3. completeWork：完成当前节点
   ↓
4. 移动到下一个节点
```

### 2.2 beginWork

**beginWork**：处理当前 Fiber 节点，返回第一个子节点。

```typescript
// beginWork 的简化实现
function beginWork(
  current: FiberNode | null,
  workInProgress: FiberNode,
  renderLanes: Lanes
): FiberNode | null {
  // 检查优先级
  if (current !== null) {
    const oldProps = current.memoizedProps;
    const newProps = workInProgress.pendingProps;
    
    if (oldProps !== newProps || hasLegacyContextChanged()) {
      // Props 改变，需要更新
      didReceiveUpdate = true;
    } else {
      // Props 未改变，可以复用
      const didBailout = attemptBailoutOnAlreadyFinishedWork(
        current,
        workInProgress,
        renderLanes
      );
      
      if (didBailout) {
        return workInProgress.child;
      }
    }
  } else {
    // 首次渲染
    didReceiveUpdate = false;
  }
  
  // 根据节点类型处理
  switch (workInProgress.tag) {
    case FunctionComponent:
      return updateFunctionComponent(
        current,
        workInProgress,
        renderLanes
      );
    
    case ClassComponent:
      return updateClassComponent(
        current,
        workInProgress,
        renderLanes
      );
    
    case HostComponent:
      return updateHostComponent(
        current,
        workInProgress,
        renderLanes
      );
    
    // ... 其他类型
  }
}

// 更新函数组件
function updateFunctionComponent(
  current: FiberNode | null,
  workInProgress: FiberNode,
  renderLanes: Lanes
): FiberNode | null {
  const Component = workInProgress.type;
  const props = workInProgress.pendingProps;
  
  // 执行组件函数
  let nextChildren = renderWithHooks(
    current,
    workInProgress,
    Component,
    props
  );
  
  // 处理子节点
  reconcileChildren(current, workInProgress, nextChildren, renderLanes);
  
  return workInProgress.child;
}

// 更新类组件
function updateClassComponent(
  current: FiberNode | null,
  workInProgress: FiberNode,
  renderLanes: Lanes
): FiberNode | null {
  const Component = workInProgress.type;
  const instance = workInProgress.stateNode;
  
  if (instance === null) {
    // 首次渲染
    constructClassInstance(workInProgress, Component, workInProgress.pendingProps);
    mountClassInstance(workInProgress, Component, workInProgress.pendingProps);
  } else {
    // 更新
    updateClassInstance(
      current,
      workInProgress,
      Component,
      workInProgress.pendingProps
    );
  }
  
  // 调用 render
  const nextChildren = instance.render();
  reconcileChildren(current, workInProgress, nextChildren, renderLanes);
  
  return workInProgress.child;
}
```

### 2.3 completeWork

**completeWork**：完成当前节点的处理，返回下一个兄弟节点。

```typescript
// completeWork 的简化实现
function completeWork(
  current: FiberNode | null,
  workInProgress: FiberNode,
  renderLanes: Lanes
): FiberNode | null {
  const newProps = workInProgress.pendingProps;
  
  switch (workInProgress.tag) {
    case HostComponent: {
      // 原生 DOM 元素
      const rootContainerInstance = getRootHostContainer();
      const type = workInProgress.type;
      
      if (current !== null && workInProgress.stateNode !== null) {
        // 更新
        updateHostComponent(
          current,
          workInProgress,
          type,
          newProps,
          rootContainerInstance
        );
        
        if (current.ref !== workInProgress.ref) {
          markRef(workInProgress);
        }
      } else {
        // 创建
        const instance = createInstance(
          type,
          newProps,
          rootContainerInstance,
          workInProgress
        );
        
        appendAllChildren(instance, workInProgress);
        workInProgress.stateNode = instance;
        
        if (workInProgress.ref !== null) {
          markRef(workInProgress);
        }
      }
      
      return null;
    }
    
    case FunctionComponent:
    case ClassComponent: {
      // 组件
      return null;
    }
    
    // ... 其他类型
  }
}

// 创建 DOM 实例
function createInstance(
  type: string,
  props: any,
  rootContainerInstance: Container,
  hostContext: HostContext
): Instance {
  const domElement = document.createElement(type);
  
  // 设置属性
  updateFiberProps(domElement, props);
  
  return domElement;
}

// 添加所有子节点
function appendAllChildren(
  parent: Instance,
  workInProgress: FiberNode
) {
  let node = workInProgress.child;
  
  while (node !== null) {
    if (node.tag === HostComponent || node.tag === HostText) {
      // 原生元素或文本，直接添加
      appendInitialChild(parent, node.stateNode);
    } else if (node.child !== null) {
      // 组件，递归处理子节点
      node = node.child;
      continue;
    }
    
    // 移动到下一个兄弟节点
    if (node === workInProgress) {
      return;
    }
    
    while (node.sibling === null) {
      if (node.return === null || node.return === workInProgress) {
        return;
      }
      node = node.return;
    }
    
    node = node.sibling;
  }
}
```

### 2.4 工作循环

**工作循环**：遍历整个 Fiber 树，处理每个节点。

```typescript
// 并发工作循环
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}

// 同步工作循环
function workLoopSync() {
  while (workInProgress !== null) {
    performUnitOfWork(workInProgress);
  }
}

// 执行工作单元
function performUnitOfWork(unitOfWork: FiberNode): void {
  const current = unitOfWork.alternate;
  let next;
  
  // beginWork：处理当前节点
  next = beginWork(current, unitOfWork, subtreeRenderLanes);
  
  unitOfWork.memoizedProps = unitOfWork.pendingProps;
  
  if (next === null) {
    // 没有子节点，完成当前节点
    completeUnitOfWork(unitOfWork);
  } else {
    // 有子节点，继续处理
    workInProgress = next;
  }
}

// 完成工作单元
function completeUnitOfWork(unitOfWork: FiberNode): void {
  let completedWork = unitOfWork;
  
  do {
    const current = completedWork.alternate;
    const returnFiber = completedWork.return;
    
    // completeWork：完成当前节点
    const next = completeWork(current, completedWork, subtreeRenderLanes);
    
    if (next !== null) {
      // 有下一个节点，继续处理
      workInProgress = next;
      return;
    }
    
    // 移动到下一个兄弟节点
    const siblingFiber = completedWork.sibling;
    if (siblingFiber !== null) {
      workInProgress = siblingFiber;
      return;
    }
    
    // 没有兄弟节点，回到父节点
    completedWork = returnFiber;
    workInProgress = completedWork;
  } while (completedWork !== null);
}
```

### 2.5 Render 阶段的可中断性

**可中断的原因**：

1. **时间切片**：每个工作单元执行后检查是否还有时间
2. **优先级调度**：高优先级任务可以中断低优先级任务
3. **状态保存**：Fiber 节点保存工作进度，可以恢复

**中断示例**：

```typescript
// 渲染被中断
function renderRootConcurrent(root: FiberNode, lanes: Lanes) {
  do {
    try {
      workLoopConcurrent();
      break;
    } catch (thrownValue) {
      handleError(root, thrownValue);
    }
  } while (true);
  
  // 检查是否完成
  if (workInProgress !== null) {
    // 未完成，返回继续处理
    return RootInProgress;
  } else {
    // 完成，进入 Commit 阶段
    const finishedWork = root.current.alternate;
    root.finishedWork = finishedWork;
    root.finishedLanes = lanes;
    commitRoot(root);
    return RootCompleted;
  }
}
```

---

## 3. Commit 阶段（不可中断）

### 3.1 Commit 阶段的流程

**Commit 阶段**负责将 Render 阶段的结果应用到真实 DOM，**不可中断**。

**主要步骤**：

```
1. beforeMutation：DOM 更新前
   ↓
2. mutation：DOM 更新
   ↓
3. layout：DOM 更新后（同步）
   ↓
4. passive：副作用执行（异步）
```

### 3.2 beforeMutation 阶段

**beforeMutation**：在 DOM 更新前执行的操作。

```typescript
// beforeMutation 阶段
function commitBeforeMutationEffects(
  root: FiberNode,
  firstChild: FiberNode
) {
  // 1. 调用 getSnapshotBeforeUpdate
  nextEffect = firstChild;
  while (nextEffect !== null) {
    const current = nextEffect.alternate;
    
    if (nextEffect.flags & Snapshot) {
      // 类组件的 getSnapshotBeforeUpdate
      const snapshot = instance.getSnapshotBeforeUpdate(
        prevProps,
        prevState
      );
      instance.__reactInternalSnapshotBeforeUpdate = snapshot;
    }
    
    nextEffect = nextEffect.nextEffect;
  }
  
  // 2. 调度 useEffect
  if (rootDoesHavePassiveEffects) {
    rootDoesHavePassiveEffects = false;
    rootWithPendingPassiveEffects = root;
    pendingPassiveEffectsLanes = lanes;
  }
}
```

### 3.3 mutation 阶段

**mutation**：执行 DOM 操作（插入、更新、删除）。

```typescript
// mutation 阶段
function commitMutationEffects(
  root: FiberNode,
  finishedWork: FiberNode,
  committedLanes: Lanes
) {
  // 1. 执行删除操作
  commitDeletionEffects(root, finishedWork, committedLanes);
  
  // 2. 执行插入和更新操作
  nextEffect = finishedWork;
  while (nextEffect !== null) {
    const primaryFlags = nextEffect.flags & (Placement | Update | Deletion);
    
    if (primaryFlags !== NoFlags) {
      const current = nextEffect.alternate;
      let isHydrating = false;
      
      switch (primaryFlags) {
        case Placement:
          commitPlacement(nextEffect);
          nextEffect.flags &= ~Placement;
          break;
        
        case PlacementAndUpdate:
          commitPlacement(nextEffect);
          nextEffect.flags &= ~Placement;
          commitWork(current, nextEffect);
          break;
        
        case Update:
          commitWork(current, nextEffect);
          break;
        
        case Deletion:
          commitDeletion(root, nextEffect);
          break;
      }
    }
    
    nextEffect = nextEffect.nextEffect;
  }
}

// 执行插入操作
function commitPlacement(finishedWork: FiberNode) {
  const parentFiber = getHostParentFiber(finishedWork);
  const parent = parentFiber.stateNode;
  
  const before = getHostSibling(finishedWork);
  
  if (isContainer) {
    insertOrAppendPlacementNodeIntoContainer(finishedWork, before, parent);
  } else {
    insertOrAppendPlacementNode(finishedWork, before, parent);
  }
}

// 执行更新操作
function commitWork(current: FiberNode | null, finishedWork: FiberNode) {
  switch (finishedWork.tag) {
    case FunctionComponent:
    case ForwardRef:
    case MemoComponent:
    case SimpleMemoComponent:
      // 函数组件：清理 effect
      commitHookEffectListUnmount(
        HookLayout | HookHasEffect,
        finishedWork
      );
      break;
    
    case ClassComponent:
      // 类组件：无操作（在 layout 阶段处理）
      break;
    
    case HostComponent:
      // 原生元素：更新属性
      const instance = finishedWork.stateNode;
      if (instance !== null) {
        const newProps = finishedWork.memoizedProps;
        const oldProps = current !== null ? current.memoizedProps : newProps;
        const type = finishedWork.type;
        updateFiberProps(instance, newProps);
        commitUpdate(instance, updatePayload, type, oldProps, newProps);
      }
      break;
    
    // ... 其他类型
  }
}
```

### 3.4 layout 阶段

**layout**：DOM 更新后立即执行的操作（同步）。

```typescript
// layout 阶段
function commitLayoutEffects(
  finishedWork: FiberNode,
  root: FiberNode,
  committedLanes: Lanes
) {
  nextEffect = finishedWork;
  while (nextEffect !== null) {
    const flags = nextEffect.flags;
    
    if (flags & (Update | Callback)) {
      const current = nextEffect.alternate;
      commitLayoutEffectOnFiber(root, current, nextEffect, committedLanes);
    }
    
    if (flags & Ref) {
      commitAttachRef(nextEffect);
    }
    
    nextEffect = nextEffect.nextEffect;
  }
}

// 执行 layout effect
function commitLayoutEffectOnFiber(
  finishedRoot: FiberNode,
  current: FiberNode | null,
  finishedWork: FiberNode,
  committedLanes: Lanes
) {
  switch (finishedWork.tag) {
    case FunctionComponent:
    case ForwardRef:
    case MemoComponent:
    case SimpleMemoComponent:
      // useLayoutEffect
      commitHookEffectListMount(HookLayout | HookHasEffect, finishedWork);
      break;
    
    case ClassComponent:
      // componentDidMount / componentDidUpdate
      const instance = finishedWork.stateNode;
      if (finishedWork.flags & Update) {
        if (current === null) {
          instance.componentDidMount();
        } else {
          const prevProps = current.memoizedProps;
          const prevState = current.memoizedState;
          instance.componentDidUpdate(prevProps, prevState);
        }
      }
      break;
    
    // ... 其他类型
  }
}
```

### 3.5 passive 阶段

**passive**：异步执行副作用（useEffect）。

```typescript
// passive 阶段
function commitPassiveEffects(
  root: FiberNode,
  finishedWork: FiberNode
) {
  if ((finishedWork.subtreeFlags & PassiveMask) !== NoFlags ||
      (finishedWork.flags & PassiveMask) !== NoFlags) {
    scheduleCallback(NormalPriority, () => {
      flushPassiveEffects();
      return null;
    });
  }
}

// 执行 passive effects
function flushPassiveEffects() {
  if (rootWithPendingPassiveEffects !== null) {
    const root = rootWithPendingPassiveEffects;
    rootWithPendingPassiveEffects = null;
    pendingPassiveEffectsLanes = NoLanes;
    
    const lanes = pendingPassiveEffectsLanes;
    const effects = root.pendingPassiveEffects;
    
    // 执行清理函数
    commitPassiveUnmountEffects(root.current);
    
    // 执行 effect 函数
    commitPassiveMountEffects(root, root.current);
  }
}
```

---

## 4. Lane 模型与优先级调度

### 4.1 Lane 模型

**Lane 模型**是 React 18 引入的优先级系统，使用位掩码表示优先级。

```typescript
// Lane 定义
type Lanes = number;
type Lane = number;

// 优先级 Lane
const NoLanes: Lanes = 0b0000000000000000000000000000000;
const NoLane: Lane = 0b0000000000000000000000000000000;

const SyncLane: Lane = 0b0000000000000000000000000000001;  // 同步
const InputContinuousHydrationLane: Lane = 0b0000000000000000000000000000010;
const InputContinuousLane: Lane = 0b0000000000000000000000000000100;  // 输入连续
const DefaultHydrationLane: Lane = 0b0000000000000000000000000001000;
const DefaultLane: Lane = 0b0000000000000000000000000010000;  // 默认
const TransitionHydrationLane: Lane = 0b0000000000000000000000000100000;
const TransitionLane1: Lane = 0b0000000000000000000000001000000;  // 过渡
const TransitionLane2: Lane = 0b0000000000000000000000010000000;
// ... 更多 Transition Lane

const RetryLane1: Lane = 0b0000000100000000000000000000000;
const RetryLane2: Lane = 0b0000001000000000000000000000000;
// ... 更多 Retry Lane

const SomeRetryLane: Lane = RetryLane1;

const SelectiveHydrationLane: Lane = 0b0000010000000000000000000000000;

const NonIdleLanes: Lanes = 0b0000111111111111111111111111111;

const IdleHydrationLane: Lane = 0b0001000000000000000000000000000;
const IdleLane: Lane = 0b0010000000000000000000000000000;  // 空闲
const OffscreenLane: Lane = 0b0100000000000000000000000000000;
```

### 4.2 Lane 的操作

```typescript
// 获取最高优先级的 Lane
function getHighestPriorityLane(lanes: Lanes): Lane {
  return lanes & -lanes;
}

// 移除 Lane
function removeLanes(set: Lanes, subset: Lanes): Lanes {
  return set & ~subset;
}

// 合并 Lane
function mergeLanes(a: Lanes, b: Lanes): Lanes {
  return a | b;
}

// 检查是否包含 Lane
function includesSomeLane(a: Lanes, b: Lanes): boolean {
  return (a & b) !== NoLanes;
}

// 检查是否包含所有 Lane
function includesNonIdleWork(lanes: Lanes): boolean {
  return (lanes & NonIdleLanes) !== NoLanes;
}
```

### 4.3 优先级调度

**调度流程**：

```typescript
// 调度更新
function scheduleUpdateOnFiber(
  fiber: FiberNode,
  lane: Lane,
  eventTime: number
) {
  // 1. 标记优先级
  fiber.lanes = mergeLanes(fiber.lanes, lane);
  
  // 2. 向上标记
  const alternate = fiber.alternate;
  if (alternate !== null) {
    alternate.lanes = mergeLanes(alternate.lanes, lane);
  }
  
  // 3. 调度根节点
  const root = markUpdateLaneFromFiberToRoot(fiber, lane);
  if (root !== null) {
    markRootUpdated(root, lane, eventTime);
    ensureRootIsScheduled(root);
  }
}

// 确保根节点被调度
function ensureRootIsScheduled(root: FiberNode) {
  const nextLanes = getNextLanes(
    root,
    root === workInProgressRoot ? workInProgressRootRenderLanes : NoLanes
  );
  
  const newCallbackPriority = getHighestPriorityLane(nextLanes);
  const existingCallbackPriority = root.callbackPriority;
  
  if (newCallbackPriority === existingCallbackPriority) {
    // 优先级相同，复用现有调度
    return;
  }
  
  // 取消现有调度
  if (existingCallbackNode !== null) {
    cancelCallback(existingCallbackNode);
  }
  
  // 调度新任务
  let newCallbackNode;
  if (newCallbackPriority === SyncLane) {
    // 同步任务
    newCallbackNode = scheduleSyncCallback(performSyncWorkOnRoot.bind(null, root));
  } else {
    // 异步任务
    const schedulerPriorityLevel = lanePriorityToSchedulerPriority(
      newCallbackPriority
    );
    newCallbackNode = scheduleCallback(
      schedulerPriorityLevel,
      performConcurrentWorkOnRoot.bind(null, root)
    );
  }
  
  root.callbackNode = newCallbackNode;
  root.callbackPriority = newCallbackPriority;
}
```

### 4.4 优先级示例

**示例 1：用户输入（高优先级）**

```jsx
// 用户输入：高优先级
function App() {
  const [input, setInput] = useState('');
  
  const handleChange = (e) => {
    // 调度更新：InputContinuousLane（高优先级）
    setInput(e.target.value);
  };
  
  return <input value={input} onChange={handleChange} />;
}
```

**示例 2：数据加载（低优先级）**

```jsx
// 数据加载：低优先级
function App() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    // 调度更新：TransitionLane（低优先级）
    fetchData().then(setData);
  }, []);
  
  return <div>{data}</div>;
}
```

**示例 3：Transition（过渡更新）**

```jsx
// Transition：低优先级
function App() {
  const [isPending, startTransition] = useTransition();
  const [results, setResults] = useState([]);
  
  const handleSearch = (query) => {
    // 紧急更新：DefaultLane（高优先级）
    setQuery(query);
    
    // 过渡更新：TransitionLane（低优先级）
    startTransition(() => {
      setResults(search(query));
    });
  };
  
  return (
    <div>
      <input onChange={e => handleSearch(e.target.value)} />
      {isPending && <Spinner />}
      <Results results={results} />
    </div>
  );
}
```

---

## 📝 本节要点总结

### 任务调度与优先级

- **Scheduler**：任务调度器，负责调度所有任务
- **优先级系统**：5 个优先级级别
- **时间切片**：将长时间任务分割成小任务

### Render 阶段（可中断）

- **beginWork**：处理当前节点，返回第一个子节点
- **completeWork**：完成当前节点，返回下一个兄弟节点
- **工作循环**：遍历整个 Fiber 树
- **可中断性**：可以随时中断，不会影响 Current 树

### Commit 阶段（不可中断）

- **beforeMutation**：DOM 更新前
- **mutation**：DOM 更新（插入、更新、删除）
- **layout**：DOM 更新后（同步）
- **passive**：副作用执行（异步）

### Lane 模型与优先级调度

- **Lane 模型**：使用位掩码表示优先级
- **优先级调度**：高优先级任务可以中断低优先级任务
- **实际应用**：用户输入（高优先级）、数据加载（低优先级）

---

## 🔗 相关资源

- [React 源码 - Scheduler](https://github.com/facebook/react/blob/main/packages/scheduler/src/forks/Scheduler.js)
- [React 源码 - Fiber 工作流程](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactFiberWorkLoop.js)
- [React Fiber 架构详解](https://react.iamkasong.com/process/fiber-mental.html)

