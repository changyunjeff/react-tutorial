# Hooks 核心原理

> 深入理解 React Hooks 的底层实现机制，掌握 Fiber 架构中 Hooks 的存储与调用原理

---

## 📚 本节目录

1. [Hooks 的调用规则与原因](#1-hooks-的调用规则与原因)
2. [Fiber 架构中 Hooks 的存储机制](#2-fiber-架构中-hooks-的存储机制)
3. [链表结构与调用顺序的关系](#3-链表结构与调用顺序的关系)
4. [闭包陷阱的本质与解决方案](#4-闭包陷阱的本质与解决方案)

---

## 1. Hooks 的调用规则与原因

### 1.1 Hooks 的两条核心规则

React Hooks 有两条必须遵守的规则：

1. **只在函数组件的顶层调用 Hooks**
   - 不要在循环、条件语句或嵌套函数中调用
   
2. **只在 React 函数中调用 Hooks**
   - 在函数组件中调用
   - 在自定义 Hooks 中调用

### 1.2 为什么不能在条件语句中使用？

```jsx
// ❌ 错误示例
function Component() {
  if (condition) {
    const [state, setState] = useState(0);  // 违反规则
  }
  
  useEffect(() => {
    // ...
  }, []);
}

// ✅ 正确示例
function Component() {
  const [state, setState] = useState(0);  // 始终在顶层调用
  
  useEffect(() => {
    // ...
  }, []);
}
```

**原因**：React 依赖 Hooks 的**调用顺序**来识别每个 Hook。如果顺序改变，React 无法正确匹配 Hooks 和它们的状态。

### 1.3 Hooks 的识别机制

React 通过**调用顺序**来识别每个 Hook：

```jsx
// 第一次渲染
function Component() {
  useState(0);  // Hook 0
  useState(''); // Hook 1
  useEffect(() => {}); // Hook 2
}

// 第二次渲染（如果条件改变）
function Component() {
  if (condition) {
    useState(0);  // Hook 0 - 位置可能改变！
  }
  useState(''); // Hook 1 - 可能对应错误的 Hook！
  useEffect(() => {}); // Hook 2 - 可能对应错误的 Hook！
}
```

**问题**：如果第一次渲染时 `condition` 为 `true`，第二次为 `false`，Hook 的调用顺序就改变了，React 无法正确匹配。

### 1.4 React 如何追踪 Hooks？

React 使用**链表结构**来存储 Hooks，每个 Hook 节点包含：

```typescript
// Hook 节点的简化结构
interface Hook {
  memoizedState: any;      // 存储的状态值
  baseState: any;       // 基础状态
  baseQueue: Update | null;  // 更新队列
  queue: UpdateQueue | null; // 更新队列
  next: Hook | null;   // 指向下一个 Hook（链表）
}
```

**调用顺序的重要性**：

```
第一次渲染：
Hook 0 (useState) → Hook 1 (useState) → Hook 2 (useEffect) → null

第二次渲染（顺序必须相同）：
Hook 0 (useState) → Hook 1 (useState) → Hook 2 (useEffect) → null

如果顺序改变，链表结构就会错乱！
```

### 1.5 实际案例演示

```jsx
// ❌ 错误：条件调用
function BadComponent({ showCount }) {
  if (showCount) {
    const [count, setCount] = useState(0);  // 有时调用，有时不调用
  }
  
  const [name, setName] = useState('');  // 位置会变化
  
  // React 无法正确匹配 count 和 name 的状态
}

// ✅ 正确：始终调用
function GoodComponent({ showCount }) {
  const [count, setCount] = useState(0);  // 始终调用
  const [name, setName] = useState('');     // 位置固定
  
  // 根据条件决定是否使用
  return (
    <div>
      {showCount && <div>Count: {count}</div>}
      <input value={name} onChange={e => setName(e.target.value)} />
    </div>
  );
}
```

---

## 2. Fiber 架构中 Hooks 的存储机制

### 2.1 Fiber 节点中的 Hooks 存储

在 Fiber 架构中，每个函数组件对应一个 Fiber 节点，Hooks 存储在 Fiber 节点的 `memoizedState` 属性中。

```typescript
// Fiber 节点结构（简化）
interface FiberNode {
  tag: WorkTag;              // 组件类型
  type: Function;             // 组件函数
  memoizedState: Hook | null; // Hooks 链表的头节点
  // ... 其他属性
}
```

### 2.2 Hooks 链表的存储位置

```
┌─────────────────────────────────────────────────────────┐
│                  Fiber 节点结构                             │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  FiberNode {                                            │
│    memoizedState: Hook → Hook → Hook → null             │
│              │      │      │                             │
│              │      │      └─ Hook 2 (useEffect)        │
│              │      └─ Hook 1 (useState)                 │
│              └─ Hook 0 (useState)                        │
│                                                          │
│    每个 Hook 节点包含：                                   │
│    - memoizedState: 存储的状态值                         │
│    - queue: 更新队列                                     │
│    - next: 指向下一个 Hook                              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 2.3 Hook 节点的详细结构

```typescript
// Hook 节点的完整结构
interface Hook {
  memoizedState: any;        // 当前状态值
  baseState: any;            // 基础状态（用于计算）
  baseQueue: Update | null; // 基础更新队列
  queue: UpdateQueue | null; // 更新队列
  next: Hook | null;         // 下一个 Hook（链表）
}

// Update 结构
interface Update {
  action: any;               // 更新动作（值或函数）
  next: Update | null;        // 下一个更新
  priority?: number;          // 优先级
}

// UpdateQueue 结构
interface UpdateQueue {
  pending: Update | null;     // 待处理的更新
  dispatch: Dispatch | null;   // 派发函数
  lastRenderedReducer: Reducer | null;
  lastRenderedState: any;
}
```

### 2.4 Hooks 的挂载过程（Mount）

```jsx
function Component() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  useEffect(() => {}, []);
}

// React 内部执行流程：
// 1. 创建 Fiber 节点
const fiber = createFiber(Component);

// 2. 第一次渲染（Mount）
// 2.1 调用 useState(0)
const hook0 = {
  memoizedState: 0,
  queue: { pending: null, dispatch: setCount },
  next: null
};

// 2.2 调用 useState('')
const hook1 = {
  memoizedState: '',
  queue: { pending: null, dispatch: setName },
  next: null
};

// 2.3 调用 useEffect
const hook2 = {
  memoizedState: { effect: fn, deps: [] },
  queue: null,
  next: null
};

// 2.4 连接成链表
hook0.next = hook1;
hook1.next = hook2;
fiber.memoizedState = hook0;  // 链表头
```

### 2.5 Hooks 的更新过程（Update）

```jsx
// 第二次渲染（Update）
// 1. 从 Fiber 节点获取 Hooks 链表
let currentHook = fiber.memoizedState;  // hook0

// 2. 调用 useState(0) - 复用 hook0
const [count, setCount] = useState(0);
// React 内部：currentHook = currentHook.next;  // 移动到 hook1

// 3. 调用 useState('') - 复用 hook1
const [name, setName] = useState('');
// React 内部：currentHook = currentHook.next;  // 移动到 hook2

// 4. 调用 useEffect - 复用 hook2
useEffect(() => {}, []);
// React 内部：currentHook = currentHook.next;  // null
```

### 2.6 源码级别的理解

```typescript
// React 内部简化实现
let currentlyRenderingFiber: Fiber | null = null;
let workInProgressHook: Hook | null = null;
let currentHook: Hook | null = null;

function mountWorkInProgressHook(): Hook {
  const hook: Hook = {
    memoizedState: null,
    baseState: null,
    baseQueue: null,
    queue: null,
    next: null,
  };
  
  if (workInProgressHook === null) {
    // 第一个 Hook
    currentlyRenderingFiber!.memoizedState = workInProgressHook = hook;
  } else {
    // 后续 Hook，连接到链表
    workInProgressHook = workInProgressHook.next = hook;
  }
  
  return workInProgressHook;
}

function updateWorkInProgressHook(): Hook {
  let nextCurrentHook: Hook | null;
  
  if (currentHook === null) {
    // 第一次更新，从 Fiber 获取
    const current = currentlyRenderingFiber!.alternate;
    if (current !== null) {
      nextCurrentHook = current.memoizedState;
    } else {
      nextCurrentHook = null;
    }
  } else {
    nextCurrentHook = currentHook.next;
  }
  
  currentHook = nextCurrentHook;
  
  const newHook: Hook = {
    memoizedState: currentHook!.memoizedState,
    baseState: currentHook!.baseState,
    baseQueue: currentHook!.baseQueue,
    queue: currentHook!.queue,
    next: null,
  };
  
  if (workInProgressHook === null) {
    currentlyRenderingFiber!.memoizedState = workInProgressHook = newHook;
  } else {
    workInProgressHook = workInProgressHook.next = newHook;
  }
  
  return workInProgressHook;
}
```

---

## 3. 链表结构与调用顺序的关系

### 3.1 为什么使用链表？

**链表结构的优势**：

1. **动态扩展**：可以动态添加 Hook 节点
2. **顺序保持**：保持 Hooks 的调用顺序
3. **高效查找**：按顺序遍历，O(n) 复杂度
4. **内存友好**：只存储实际使用的 Hooks

### 3.2 链表结构示意图

```
组件函数执行：
  ↓
useState(0) ──┐
              │
              ▼
        创建 Hook 0
        memoizedState: 0
        next: null
              │
              ▼
useState('') ─┐
              │
              ▼
        创建 Hook 1
        memoizedState: ''
        next: null
        Hook 0.next = Hook 1
              │
              ▼
useEffect(...) ─┐
                │
                ▼
          创建 Hook 2
          memoizedState: { effect, deps }
          next: null
          Hook 1.next = Hook 2
                │
                ▼
        最终链表：
        Hook 0 → Hook 1 → Hook 2 → null
```

### 3.3 调用顺序的重要性

```jsx
// 场景1：正常调用
function Component() {
  const [a, setA] = useState(0);  // Hook 0
  const [b, setB] = useState(1);   // Hook 1
  useEffect(() => {});            // Hook 2
  
  // 链表：Hook 0 → Hook 1 → Hook 2 → null
}

// 场景2：条件调用（错误）
function Component({ condition }) {
  if (condition) {
    const [a, setA] = useState(0);  // Hook 0（有时存在）
  }
  const [b, setB] = useState(1);    // Hook 1（位置会变化）
  useEffect(() => {});              // Hook 2（位置会变化）
  
  // 当 condition 改变时：
  // condition=true:  Hook 0 → Hook 1 → Hook 2 → null
  // condition=false: Hook 1 → Hook 2 → null（缺少 Hook 0！）
  // React 无法正确匹配！
}
```

### 3.4 链表遍历过程

```typescript
// React 内部遍历 Hooks 链表
function renderWithHooks(Component, props) {
  // 1. 获取当前 Fiber 的 Hooks 链表
  const current = workInProgress.alternate;
  const hooks = current?.memoizedState || null;
  
  // 2. 重置工作指针
  workInProgressHook = null;
  currentHook = hooks;
  
  // 3. 执行组件函数（组件函数内部调用 Hooks）
  const children = Component(props);
  
  // 4. Hooks 调用过程：
  //    - useState(0) → 创建/复用 Hook 0
  //    - useState('') → 创建/复用 Hook 1
  //    - useEffect(...) → 创建/复用 Hook 2
  //    每次调用都会移动 currentHook 指针
  
  return children;
}
```

### 3.5 实际调试：查看 Hooks 链表

```jsx
// 在 React DevTools 中可以看到 Hooks 链表
function Component() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  const [age, setAge] = useState(0);
  
  // React DevTools 显示：
  // Hooks (3)
  //   - useState: 0
  //   - useState: ''
  //   - useState: 0
}
```

---

## 4. 闭包陷阱的本质与解决方案

### 4.1 什么是闭包陷阱？

**闭包陷阱**是指在使用 Hooks 时，由于闭包的特性，函数内部访问的变量可能是旧值，而不是最新值。

### 4.2 闭包陷阱的典型场景

```jsx
// ❌ 闭包陷阱示例
function Timer() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    const id = setInterval(() => {
      // 问题：这里的 count 永远是初始值 0
      // 因为闭包捕获了第一次渲染时的 count
      setCount(count + 1);
    }, 1000);
    
    return () => clearInterval(id);
  }, []);  // 空依赖数组，effect 只执行一次
  
  return <div>Count: {count}</div>;
}
```

**问题分析**：

```
第一次渲染：
  count = 0
  useEffect 执行，创建闭包
  闭包中的 count = 0（捕获的值）
  
点击按钮，count 变为 1：
  组件重新渲染
  新的 count = 1
  但 useEffect 不执行（依赖数组为空）
  定时器中的闭包仍然使用旧的 count = 0
  
结果：count 永远是 0 + 1 = 1
```

### 4.3 闭包陷阱的本质

**闭包的本质**：函数可以访问定义时的外部变量，即使外部函数已经执行完毕。

```jsx
function outer() {
  let count = 0;
  
  function inner() {
    console.log(count);  // 闭包：访问外部变量
    count++;
  }
  
  return inner;
}

const fn = outer();
fn();  // 0
fn();  // 1
fn();  // 2

// 在 React 中：
function Component() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    // 这个函数形成了闭包，捕获了 count
    const fn = () => {
      setCount(count + 1);  // count 是闭包捕获的值
    };
    
    setInterval(fn, 1000);
  }, []);  // 只执行一次，闭包中的 count 永远是 0
}
```

### 4.4 解决方案 1：函数式更新

```jsx
// ✅ 解决方案：使用函数式更新
function Timer() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    const id = setInterval(() => {
      // 使用函数式更新，不依赖闭包中的 count
      setCount(prevCount => prevCount + 1);
    }, 1000);
    
    return () => clearInterval(id);
  }, []);  // 空依赖数组，但函数式更新总是使用最新值
  
  return <div>Count: {count}</div>;
}
```

**原理**：`setCount(prevCount => prevCount + 1)` 不依赖闭包中的 `count`，而是从 React 内部获取最新值。

### 4.5 解决方案 2：添加依赖

```jsx
// ✅ 解决方案：添加 count 到依赖数组
function Timer() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    const id = setInterval(() => {
      setCount(count + 1);  // 现在可以访问最新的 count
    }, 1000);
    
    return () => clearInterval(id);
  }, [count]);  // count 改变时重新创建定时器
  
  return <div>Count: {count}</div>;
}
```

**注意**：这种方式会导致每次 `count` 改变时都重新创建定时器，可能不是最优解。

### 4.6 解决方案 3：使用 useRef

```jsx
// ✅ 解决方案：使用 useRef 存储最新值
function Timer() {
  const [count, setCount] = useState(0);
  const countRef = useRef(count);
  
  // 保持 ref 与 state 同步
  useEffect(() => {
    countRef.current = count;
  }, [count]);
  
  useEffect(() => {
    const id = setInterval(() => {
      // 使用 ref 获取最新值
      setCount(countRef.current + 1);
    }, 1000);
    
    return () => clearInterval(id);
  }, []);  // 只执行一次
  
  return <div>Count: {count}</div>;
}
```

**原理**：`useRef` 返回的对象在组件整个生命周期中保持不变，`.current` 属性可以存储可变值。

### 4.7 解决方案 4：使用 useReducer

```jsx
// ✅ 解决方案：使用 useReducer
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return state + 1;
    default:
      return state;
  }
}

function Timer() {
  const [count, dispatch] = useReducer(reducer, 0);
  
  useEffect(() => {
    const id = setInterval(() => {
      dispatch({ type: 'increment' });
    }, 1000);
    
    return () => clearInterval(id);
  }, []);  // dispatch 函数是稳定的，不需要依赖
  
  return <div>Count: {count}</div>;
}
```

### 4.8 复杂场景：多个状态

```jsx
// ❌ 问题：多个状态的闭包陷阱
function ComplexComponent() {
  const [count, setCount] = useState(0);
  const [step, setStep] = useState(1);
  
  useEffect(() => {
    const id = setInterval(() => {
      // 问题：count 和 step 都是旧值
      setCount(count + step);
    }, 1000);
    
    return () => clearInterval(id);
  }, []);  // 空依赖
  
  return (
    <div>
      <div>Count: {count}</div>
      <button onClick={() => setStep(s => s + 1)}>Step: {step}</button>
    </div>
  );
}

// ✅ 解决：使用函数式更新
function ComplexComponent() {
  const [count, setCount] = useState(0);
  const [step, setStep] = useState(1);
  
  useEffect(() => {
    const id = setInterval(() => {
      // 使用函数式更新，获取最新的 count 和 step
      setCount(c => c + step);
    }, 1000);
    
    return () => clearInterval(id);
  }, [step]);  // step 改变时重新创建
  
  return (
    <div>
      <div>Count: {count}</div>
      <button onClick={() => setStep(s => s + 1)}>Step: {step}</button>
    </div>
  );
}
```

### 4.9 闭包陷阱的检测工具

```jsx
// ESLint 插件：react-hooks/exhaustive-deps
// 可以检测依赖数组的问题

function Component() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    console.log(count);  // ESLint 警告：count 应该添加到依赖数组
  }, []);  // ⚠️ React Hook useEffect has a missing dependency: 'count'
}
```

### 4.10 最佳实践总结

| 场景 | 推荐方案 | 原因 |
|------|---------|------|
| 状态更新 | 函数式更新 | 不依赖闭包，总是使用最新值 |
| 需要最新值 | useRef | 存储可变值，不触发重渲染 |
| 复杂状态逻辑 | useReducer | dispatch 稳定，逻辑清晰 |
| 简单依赖 | 添加到依赖数组 | 确保使用最新值 |

---

## 📝 本节要点总结

### Hooks 调用规则

- **必须在顶层调用**：保证调用顺序一致
- **只在 React 函数中调用**：组件或自定义 Hooks
- **原因**：React 依赖调用顺序来识别和匹配 Hooks

### Fiber 架构中的存储

- Hooks 存储在 Fiber 节点的 `memoizedState` 中
- 使用**链表结构**存储多个 Hooks
- 每个 Hook 节点包含状态值和更新队列

### 链表结构

- **为什么使用链表**：动态扩展、保持顺序、高效查找
- **调用顺序的重要性**：顺序改变会导致状态错乱
- **遍历过程**：按顺序遍历，复用或创建 Hook 节点

### 闭包陷阱

- **本质**：闭包捕获了旧值，而不是最新值
- **解决方案**：
  1. 函数式更新（推荐）
  2. 添加依赖
  3. 使用 useRef
  4. 使用 useReducer

---

## 🔗 相关资源

- [React 官方文档 - Hooks 规则](https://react.dev/reference/rules/rules-of-hooks)
- [React Hooks 源码解析](https://react.iamkasong.com/hooks/hooks.html)
- [React Hooks 实现原理](https://github.com/brickspert/blog/issues/26)

