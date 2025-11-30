# 核心 Hooks 详解

> 深入理解 useState、useEffect、useLayoutEffect、useMemo、useCallback 的源码实现与使用技巧

---

## 📚 本节目录

1. [useState 源码级理解](#1-usestate-源码级理解)
2. [useEffect 的执行时机与清理机制](#2-useeffect-的执行时机与清理机制)
3. [useLayoutEffect vs useEffect](#3-uselayouteffect-vs-useeffect)
4. [useMemo 与 useCallback 的正确使用](#4-usememo-与-usecallback-的正确使用)

---

## 1. useState 源码级理解

### 1.1 useState 的基本用法

```jsx
function Component() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState(() => '初始值');  // 惰性初始化
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(c => c + 1)}>函数式更新</button>
    </div>
  );
}
```

### 1.2 useState 的源码结构

```typescript
// useState 的简化实现
function useState<S>(initialState: S | (() => S)): [S, Dispatch<SetStateAction<S>>] {
  // 判断是首次渲染还是更新
  if (isMount) {
    return mountState(initialState);
  } else {
    return updateState(initialState);
  }
}

// 首次渲染（Mount）
function mountState<S>(initialState: S | (() => S)): [S, Dispatch<SetStateAction<S>>] {
  // 1. 创建 Hook 节点
  const hook = mountWorkInProgressHook();
  
  // 2. 处理初始值（可能是函数）
  if (typeof initialState === 'function') {
    initialState = initialState();
  }
  
  // 3. 初始化 Hook 的状态
  hook.memoizedState = hook.baseState = initialState;
  
  // 4. 创建更新队列
  const queue: UpdateQueue<S> = {
    pending: null,              // 待处理的更新
    dispatch: null,              // 派发函数
    lastRenderedReducer: basicStateReducer,
    lastRenderedState: initialState,
  };
  
  hook.queue = queue;
  
  // 5. 创建 dispatch 函数
  const dispatch: Dispatch<SetStateAction<S>> = 
    dispatchSetState.bind(null, currentlyRenderingFiber, queue);
  queue.dispatch = dispatch;
  
  return [hook.memoizedState, dispatch];
}

// 更新（Update）
function updateState<S>(initialState: S | (() => S)): [S, Dispatch<SetStateAction<S>>] {
  // 1. 获取当前 Hook
  const hook = updateWorkInProgressHook();
  
  // 2. 处理更新队列
  const queue = hook.queue!;
  const pending = queue.pending;
  
  if (pending !== null) {
    // 有待处理的更新
    let first = pending.next;
    let newState = hook.baseState;
    let update = first;
    
    do {
      // 处理每个更新
      const action = update.action;
      if (typeof action === 'function') {
        newState = action(newState);  // 函数式更新
      } else {
        newState = action;  // 直接值
      }
      update = update.next!;
    } while (update !== first);
    
    hook.memoizedState = newState;
    hook.baseState = newState;
    queue.lastRenderedState = newState;
  }
  
  const dispatch: Dispatch<SetStateAction<S>> = queue.dispatch!;
  return [hook.memoizedState, dispatch];
}
```

### 1.3 更新队列的处理机制

```typescript
// 更新队列的结构
interface UpdateQueue<S> {
  pending: Update<S> | null;  // 循环链表，指向最后一个更新
  dispatch: Dispatch<SetStateAction<S>> | null;
  lastRenderedReducer: Reducer<S>;
  lastRenderedState: S;
}

// 更新节点的结构
interface Update<S> {
  action: SetStateAction<S>;  // 更新动作（值或函数）
  next: Update<S> | null;      // 下一个更新
  priority?: number;           // 优先级
}

// dispatchSetState 的实现
function dispatchSetState<S>(
  fiber: Fiber,
  queue: UpdateQueue<S>,
  action: SetStateAction<S>
) {
  // 1. 创建更新节点
  const update: Update<S> = {
    action,
    next: null,
    priority: getCurrentPriority(),
  };
  
  // 2. 将更新添加到队列
  const pending = queue.pending;
  if (pending === null) {
    // 第一个更新，形成自循环
    update.next = update;
  } else {
    // 插入到循环链表
    update.next = pending.next;
    pending.next = update;
  }
  queue.pending = update;
  
  // 3. 调度更新
  scheduleUpdateOnFiber(fiber);
}
```

### 1.4 批处理机制

React 18 引入了**自动批处理**，多个状态更新会被合并。

```jsx
function Component() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  const handleClick = () => {
    // React 18：自动批处理，只触发一次渲染
    setCount(c => c + 1);
    setName('Alice');
    setCount(c => c + 1);
    // 最终：count = 2, name = 'Alice'，只渲染一次
  };
  
  // React 17 及之前：需要手动批处理
  // 在事件处理函数中会自动批处理
  // 但在 setTimeout、Promise 等异步操作中不会
}
```

### 1.5 函数式更新 vs 直接值

```jsx
function Component() {
  const [count, setCount] = useState(0);
  
  const handleClick1 = () => {
    // ❌ 问题：如果快速点击，可能丢失更新
    setCount(count + 1);
    setCount(count + 1);  // 基于旧的 count
  };
  
  const handleClick2 = () => {
    // ✅ 正确：函数式更新，总是基于最新值
    setCount(c => c + 1);
    setCount(c => c + 1);  // 基于前一个更新的结果
  };
  
  // 结果：
  // handleClick1: count 只增加 1（丢失一次更新）
  // handleClick2: count 增加 2（正确）
}
```

### 1.6 惰性初始化

```jsx
// ❌ 不推荐：每次渲染都执行
function Component() {
  const [data, setData] = useState(expensiveCalculation());
}

// ✅ 推荐：惰性初始化，只执行一次
function Component() {
  const [data, setData] = useState(() => expensiveCalculation());
}

// 等价于
function Component() {
  const [data, setData] = useState(() => {
    console.log('只执行一次');
    return expensiveCalculation();
  });
}
```

---

## 2. useEffect 的执行时机与清理机制

### 2.1 useEffect 的基本用法

```jsx
function Component() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    // Effect 函数
    document.title = `Count: ${count}`;
    
    // 清理函数（可选）
    return () => {
      console.log('清理');
    };
  }, [count]);  // 依赖数组
  
  return <div>{count}</div>;
}
```

### 2.2 useEffect 的执行时机

```
┌─────────────────────────────────────────────────────────┐
│              useEffect 执行时机流程图                      │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  组件渲染                                                 │
│    │                                                      │
│    ▼                                                      │
│  生成虚拟 DOM                                             │
│    │                                                      │
│    ▼                                                      │
│  提交到 DOM（Commit 阶段）                                 │
│    │                                                      │
│    ├─ beforeMutation（DOM 更新前）                        │
│    │                                                      │
│    ├─ mutation（DOM 更新）                               │
│    │                                                      │
│    ├─ layout（DOM 更新后，同步执行）                      │
│    │   └─ useLayoutEffect 在这里执行                      │
│    │                                                      │
│    └─ passive（异步执行）                                 │
│        └─ useEffect 在这里执行                            │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 2.3 useEffect 的源码实现

```typescript
// useEffect 的简化实现
function useEffect(
  effect: EffectCallback,
  deps: DependencyList | undefined
): void {
  if (isMount) {
    return mountEffect(effect, deps);
  } else {
    return updateEffect(effect, deps);
  }
}

// 首次渲染（Mount）
function mountEffect(
  effect: EffectCallback,
  deps: DependencyList | undefined
): void {
  const hook = mountWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  
  // 标记为副作用
  hook.memoizedState = pushEffect(
    HookHasEffect | HookPassive,  // 标记
    effect,                        // effect 函数
    undefined,                     // 销毁函数（首次渲染没有）
    nextDeps                       // 依赖数组
  );
}

// 更新（Update）
function updateEffect(
  effect: EffectCallback,
  deps: DependencyList | undefined
): void {
  const hook = updateWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  let destroy: (() => void) | undefined = undefined;
  
  if (currentHook !== null) {
    const prevEffect = currentHook.memoizedState;
    destroy = prevEffect.destroy;
    
    if (nextDeps !== null) {
      const prevDeps = prevEffect.deps;
      // 比较依赖是否改变
      if (areHookInputsEqual(nextDeps, prevDeps)) {
        // 依赖未改变，不执行 effect
        pushEffect(HookPassive, effect, destroy, nextDeps);
        return;
      }
    }
  }
  
  // 依赖改变，标记需要执行
  hook.memoizedState = pushEffect(
    HookHasEffect | HookPassive,
    effect,
    destroy,
    nextDeps
  );
}

// pushEffect 创建 effect 节点
function pushEffect(
  tag: number,
  create: EffectCallback,
  destroy: (() => void) | undefined,
  deps: DependencyList | null
): Effect {
  const effect: Effect = {
    tag,           // 标记
    create,        // effect 函数
    destroy,       // 清理函数
    deps,          // 依赖数组
    next: null,    // 下一个 effect（链表）
  };
  
  // 添加到 effect 链表
  let componentUpdateQueue = currentlyRenderingFiber.updateQueue;
  if (componentUpdateQueue === null) {
    componentUpdateQueue = createFunctionComponentUpdateQueue();
    currentlyRenderingFiber.updateQueue = componentUpdateQueue;
    componentUpdateQueue.lastEffect = effect.next = effect;
  } else {
    const lastEffect = componentUpdateQueue.lastEffect;
    if (lastEffect === null) {
      componentUpdateQueue.lastEffect = effect.next = effect;
    } else {
      const firstEffect = lastEffect.next;
      lastEffect.next = effect;
      effect.next = firstEffect;
      componentUpdateQueue.lastEffect = effect;
    }
  }
  
  return effect;
}
```

### 2.4 清理函数的执行时机

```jsx
function Component() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    console.log('Effect 执行', count);
    
    // 清理函数
    return () => {
      console.log('清理函数执行', count);
    };
  }, [count]);
  
  // 执行顺序：
  // 1. 首次渲染：Effect 执行 0
  // 2. count 变为 1：
  //    - 清理函数执行 0（旧的 count）
  //    - Effect 执行 1（新的 count）
  // 3. 组件卸载：
  //    - 清理函数执行 1（最后的 count）
}
```

### 2.5 依赖数组的比较机制

```typescript
// 依赖比较函数
function areHookInputsEqual(
  nextDeps: DependencyList,
  prevDeps: DependencyList | null
): boolean {
  if (prevDeps === null) {
    return false;  // 首次渲染，需要执行
  }
  
  // 使用 Object.is 进行浅比较
  for (let i = 0; i < prevDeps.length && i < nextDeps.length; i++) {
    if (Object.is(nextDeps[i], prevDeps[i])) {
      continue;  // 相等，继续比较下一个
    }
    return false;  // 不相等，需要执行
  }
  
  return true;  // 所有依赖都相等
}
```

### 2.6 常见陷阱与解决方案

```jsx
// ❌ 陷阱1：依赖数组为空，但使用了外部变量
function Component() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  useEffect(() => {
    // 使用了 count，但依赖数组为空
    console.log(count);  // 永远是初始值 0
  }, []);  // ⚠️ 缺少 count
}

// ✅ 解决：添加依赖
useEffect(() => {
  console.log(count);
}, [count]);

// ❌ 陷阱2：对象/数组依赖，引用改变导致无限循环
function Component() {
  const [user, setUser] = useState({ name: 'Alice' });
  
  useEffect(() => {
    // 每次渲染 user 都是新对象，导致无限循环
    fetchUser(user);
  }, [user]);  // ⚠️ user 引用每次都不同
}

// ✅ 解决：使用具体属性
useEffect(() => {
  fetchUser(user.name);
}, [user.name]);

// ✅ 或使用 useMemo 稳定引用
const stableUser = useMemo(() => user, [user.name, user.age]);
useEffect(() => {
  fetchUser(stableUser);
}, [stableUser]);
```

### 2.7 Effect 的执行顺序

```jsx
function Component() {
  useEffect(() => {
    console.log('Effect 1');
    return () => console.log('Cleanup 1');
  });
  
  useEffect(() => {
    console.log('Effect 2');
    return () => console.log('Cleanup 2');
  });
  
  // 执行顺序：
  // 首次渲染：Effect 1 → Effect 2
  // 更新时：Cleanup 1 → Cleanup 2 → Effect 1 → Effect 2
  // 卸载时：Cleanup 1 → Cleanup 2
}
```

---

## 3. useLayoutEffect vs useEffect

### 3.1 执行时机的区别

```jsx
// useEffect：异步执行，在浏览器绘制之后
useEffect(() => {
  // 在浏览器绘制完成后执行
  // 不会阻塞浏览器绘制
}, []);

// useLayoutEffect：同步执行，在浏览器绘制之前
useLayoutEffect(() => {
  // 在 DOM 更新后、浏览器绘制前执行
  // 会阻塞浏览器绘制
}, []);
```

### 3.2 执行时机对比图

```
┌─────────────────────────────────────────────────────────┐
│              执行时机对比                                  │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  React 渲染                                               │
│    │                                                      │
│    ▼                                                      │
│  生成虚拟 DOM                                             │
│    │                                                      │
│    ▼                                                      │
│  Commit 阶段                                              │
│    │                                                      │
│    ├─ beforeMutation                                      │
│    │                                                      │
│    ├─ mutation（DOM 更新）                                │
│    │                                                      │
│    ├─ layout（同步）                                      │
│    │   └─ useLayoutEffect 执行 ← 在这里                 │
│    │                                                      │
│    ▼                                                      │
│  浏览器绘制 ← 阻塞在这里（如果 useLayoutEffect 执行时间长）│
│    │                                                      │
│    ▼                                                      │
│  passive（异步）                                          │
│    └─ useEffect 执行 ← 在这里                           │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 3.3 使用场景对比

| 场景 | 推荐 Hook | 原因 |
|------|---------|------|
| 数据获取 | useEffect | 不阻塞渲染 |
| DOM 测量 | useLayoutEffect | 需要同步获取 DOM 尺寸 |
| 动画 | useLayoutEffect | 避免闪烁 |
| 订阅事件 | useEffect | 不阻塞渲染 |
| 修改 DOM 样式 | useLayoutEffect | 避免闪烁 |

### 3.4 实际案例：避免闪烁

```jsx
// ❌ 使用 useEffect：可能闪烁
function Component() {
  const [width, setWidth] = useState(0);
  const divRef = useRef(null);
  
  useEffect(() => {
    // 异步执行，可能在浏览器绘制后
    if (divRef.current) {
      setWidth(divRef.current.offsetWidth);
    }
  }, []);
  
  return (
    <div ref={divRef} style={{ width: width }}>
      {/* 可能先渲染 width=0，然后闪烁 */}
    </div>
  );
}

// ✅ 使用 useLayoutEffect：避免闪烁
function Component() {
  const [width, setWidth] = useState(0);
  const divRef = useRef(null);
  
  useLayoutEffect(() => {
    // 同步执行，在浏览器绘制前
    if (divRef.current) {
      setWidth(divRef.current.offsetWidth);
    }
  }, []);
  
  return (
    <div ref={divRef} style={{ width: width }}>
      {/* 在绘制前就设置好 width，不会闪烁 */}
    </div>
  );
}
```

### 3.5 性能考虑

```jsx
// ⚠️ 注意：useLayoutEffect 会阻塞渲染
function Component() {
  useLayoutEffect(() => {
    // 如果这里执行时间很长，会阻塞浏览器绘制
    // 用户会看到页面卡顿
    heavyCalculation();
  }, []);
  
  // 推荐：将耗时操作移到 useEffect
  useEffect(() => {
    // 异步执行，不阻塞渲染
    heavyCalculation();
  }, []);
}
```

---

## 4. useMemo 与 useCallback 的正确使用

### 4.1 useMemo 的基本用法

```jsx
function Component({ items }) {
  // ❌ 不优化：每次渲染都重新计算
  const expensiveValue = expensiveCalculation(items);
  
  // ✅ 优化：只有 items 改变时才重新计算
  const expensiveValue = useMemo(
    () => expensiveCalculation(items),
    [items]
  );
  
  return <div>{expensiveValue}</div>;
}
```

### 4.2 useMemo 的源码实现

```typescript
// useMemo 的简化实现
function useMemo<T>(
  factory: () => T,
  deps: DependencyList | undefined
): T {
  const hook = updateWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  
  if (currentHook !== null) {
    const prevState = currentHook.memoizedState;
    if (nextDeps !== null) {
      const prevDeps = prevState[1];
      // 比较依赖
      if (areHookInputsEqual(nextDeps, prevDeps)) {
        // 依赖未改变，返回缓存的值
        return prevState[0];
      }
    }
  }
  
  // 依赖改变，重新计算
  const nextValue = factory();
  hook.memoizedState = [nextValue, nextDeps];
  return nextValue;
}
```

### 4.3 useCallback 的基本用法

```jsx
function Component({ items }) {
  // ❌ 不优化：每次渲染都创建新函数
  const handleClick = (id) => {
    console.log(id);
  };
  
  // ✅ 优化：只有依赖改变时才创建新函数
  const handleClick = useCallback((id) => {
    console.log(id);
  }, []);  // 空依赖，函数永远不变
  
  return <Child onClick={handleClick} />;
}
```

### 4.4 useCallback 的源码实现

```typescript
// useCallback 的简化实现
function useCallback<T extends (...args: any[]) => any>(
  callback: T,
  deps: DependencyList | undefined
): T {
  const hook = updateWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  
  if (currentHook !== null) {
    const prevState = currentHook.memoizedState;
    if (nextDeps !== null) {
      const prevDeps = prevState[1];
      // 比较依赖
      if (areHookInputsEqual(nextDeps, prevDeps)) {
        // 依赖未改变，返回缓存的函数
        return prevState[0];
      }
    }
  }
  
  // 依赖改变，返回新函数
  hook.memoizedState = [callback, nextDeps];
  return callback;
}
```

### 4.5 何时使用 useMemo？

```jsx
// ✅ 适合使用 useMemo 的场景

// 1. 昂贵的计算
function Component({ items }) {
  const sortedItems = useMemo(
    () => items.sort((a, b) => a.value - b.value),
    [items]
  );
}

// 2. 创建对象/数组（作为 props 传递）
function Component() {
  const config = useMemo(
    () => ({ theme: 'dark', size: 'large' }),
    []
  );
  return <Child config={config} />;
}

// 3. 避免子组件不必要的重渲染
function Component({ items }) {
  const filteredItems = useMemo(
    () => items.filter(item => item.active),
    [items]
  );
  return <ExpensiveChild items={filteredItems} />;
}
```

### 4.6 何时使用 useCallback？

```jsx
// ✅ 适合使用 useCallback 的场景

// 1. 作为 props 传递给子组件（配合 React.memo）
function Component() {
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []);
  
  return <MemoizedChild onClick={handleClick} />;
}

// 2. 作为依赖传递给其他 Hooks
function Component() {
  const fetchData = useCallback(() => {
    // ...
  }, []);
  
  useEffect(() => {
    fetchData();
  }, [fetchData]);
}

// 3. 作为 ref 的回调
function Component() {
  const handleRef = useCallback((node) => {
    if (node) {
      node.focus();
    }
  }, []);
  
  return <input ref={handleRef} />;
}
```

### 4.7 何时不需要使用？

```jsx
// ❌ 不需要使用 useMemo/useCallback 的场景

// 1. 简单的计算（计算成本低于缓存成本）
function Component({ a, b }) {
  // 不需要：加法很快
  const sum = useMemo(() => a + b, [a, b]);
  
  // 直接计算即可
  const sum = a + b;
}

// 2. 原始值（字符串、数字等）
function Component() {
  // 不需要：原始值本身不会改变引用
  const name = useMemo(() => 'Alice', []);
  
  // 直接使用
  const name = 'Alice';
}

// 3. 子组件没有使用 React.memo
function Component() {
  // 不需要：子组件没有优化，函数引用不影响性能
  const handleClick = useCallback(() => {}, []);
  
  return <Child onClick={handleClick} />;  // Child 没有 React.memo
}
```

### 4.8 常见误区

```jsx
// ❌ 误区1：过度使用 useMemo
function Component({ items }) {
  // 不需要：items.length 计算很快
  const count = useMemo(() => items.length, [items]);
  
  // 直接使用
  const count = items.length;
}

// ❌ 误区2：useMemo 依赖错误
function Component({ items }) {
  const filtered = useMemo(
    () => items.filter(item => item.active),
    []  // 缺少 items，永远不会更新
  );
}

// ✅ 正确
const filtered = useMemo(
  () => items.filter(item => item.active),
  [items]
);

// ❌ 误区3：useCallback 依赖错误
function Component({ id }) {
  const handleClick = useCallback(() => {
    console.log(id);  // 使用了 id，但依赖数组为空
  }, []);  // ⚠️ 缺少 id
}

// ✅ 正确
const handleClick = useCallback(() => {
  console.log(id);
}, [id]);
```

### 4.9 性能测试

```jsx
// 测试 useMemo 的性能影响
function Component({ items }) {
  console.time('计算');
  const result = useMemo(
    () => expensiveCalculation(items),
    [items]
  );
  console.timeEnd('计算');
  
  // 首次渲染：计算时间较长
  // 后续渲染（items 未变）：几乎为 0（使用缓存）
}
```

---

## 📝 本节要点总结

### useState

- **源码机制**：使用链表存储状态，更新队列处理批处理
- **函数式更新**：避免闭包陷阱，总是基于最新值
- **惰性初始化**：使用函数形式，避免重复计算

### useEffect

- **执行时机**：在浏览器绘制后异步执行
- **清理机制**：返回清理函数，在下次 effect 执行前或组件卸载时执行
- **依赖比较**：使用 Object.is 进行浅比较

### useLayoutEffect

- **执行时机**：在浏览器绘制前同步执行
- **使用场景**：DOM 测量、避免闪烁
- **性能注意**：会阻塞渲染，避免耗时操作

### useMemo & useCallback

- **useMemo**：缓存计算结果，适合昂贵计算
- **useCallback**：缓存函数引用，适合作为 props 传递
- **使用原则**：只在真正需要时使用，避免过度优化

---

## 🔗 相关资源

- [React 官方文档 - Hooks API](https://react.dev/reference/react)
- [useState 源码解析](https://react.iamkasong.com/hooks/usestate.html)
- [useEffect 源码解析](https://react.iamkasong.com/hooks/useeffect.html)

