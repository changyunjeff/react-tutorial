# Fiber 架构的诞生背景

> 深入理解 React Fiber 架构的设计动机，从 Stack Reconciler 的问题到 Concurrent Mode 的愿景

---

## 📚 本节目录

1. [Stack Reconciler 的问题](#1-stack-reconciler-的问题)
2. [浏览器渲染机制与卡顿原因](#2-浏览器渲染机制与卡顿原因)
3. [时间切片的必要性](#3-时间切片的必要性)
4. [Concurrent Mode 的设计目标](#4-concurrent-mode-的设计目标)

---

## 1. Stack Reconciler 的问题

### 1.1 Stack Reconciler 的工作原理

**React 15 及之前版本**使用 Stack Reconciler（栈协调器）来处理组件更新。

**工作流程**：

```javascript
// Stack Reconciler 的简化流程
function reconcileChildren(children) {
  // 递归处理所有子节点
  children.forEach(child => {
    // 处理当前节点
    processNode(child);
    
    // 递归处理子节点（深度优先）
    if (child.children) {
      reconcileChildren(child.children);
    }
  });
}

// 问题：这是一个同步的递归过程
// 一旦开始，必须完成整个树的遍历
// 无法中断，无法暂停
```

**特点**：

1. **同步递归**：深度优先遍历整个组件树
2. **无法中断**：一旦开始，必须完成所有工作
3. **阻塞主线程**：长时间运行会阻塞浏览器渲染

### 1.2 Stack Reconciler 的问题

**问题 1：无法中断的递归**

```jsx
// 场景：大型组件树
function App() {
  return (
    <div>
      {/* 1000 个组件 */}
      {Array.from({ length: 1000 }).map((_, i) => (
        <ExpensiveComponent key={i} />
      ))}
    </div>
  );
}

// Stack Reconciler 的行为：
// 1. 开始处理第一个组件
// 2. 递归处理所有子组件
// 3. 必须完成所有 1000 个组件才能返回
// 4. 整个过程可能耗时 100ms+
// 5. 在这 100ms 内，浏览器无法响应其他任务
```

**问题 2：阻塞主线程**

```javascript
// 浏览器主线程的任务队列
// 时间轴：
// 0ms:   React 开始渲染
// 0-100ms: React 递归处理组件树（阻塞）
// 100ms:  React 完成，浏览器可以处理其他任务
// 100ms:  用户点击按钮（但浏览器在 0-100ms 无法响应）
// 100ms:  浏览器处理点击事件（延迟了 100ms）

// 结果：用户感觉界面"卡顿"
```

**问题 3：优先级无法区分**

```jsx
// 场景：同时有多个更新
function App() {
  const [urgent, setUrgent] = useState(false);
  const [normal, setNormal] = useState(false);
  
  // 用户输入（紧急）
  const handleInput = (e) => {
    setUrgent(e.target.value);
  };
  
  // 数据更新（普通）
  useEffect(() => {
    fetchData().then(setNormal);
  }, []);
  
  // Stack Reconciler 的问题：
  // - 无法区分紧急更新和普通更新
  // - 所有更新都按顺序处理
  // - 紧急更新可能被普通更新阻塞
}
```

### 1.3 实际案例：卡顿问题

**案例 1：长列表渲染**

```jsx
// 问题场景：渲染大量数据
function DataTable({ data }) {
  return (
    <table>
      {data.map(item => (
        <tr key={item.id}>
          <td>{item.name}</td>
          <td>{item.email}</td>
          <td>{item.phone}</td>
          {/* 更多列 */}
        </tr>
      ))}
    </table>
  );
}

// 如果 data 有 10000 条记录
// Stack Reconciler 需要：
// 1. 创建 10000 个虚拟 DOM 节点
// 2. 执行 10000 次 Diff
// 3. 更新 10000 个 DOM 节点
// 
// 整个过程可能需要 500ms+
// 在这 500ms 内，用户无法与页面交互
```

**案例 2：复杂组件树**

```jsx
// 问题场景：深层嵌套的组件树
function App() {
  return (
    <Level1>
      <Level2>
        <Level3>
          {/* ... 嵌套 10 层 */}
          <Level10>
            <ExpensiveComponent />
          </Level10>
        </Level3>
      </Level2>
    </Level1>
  );
}

// Stack Reconciler 需要：
// 1. 递归遍历所有层级
// 2. 处理每个组件
// 3. 无法中断，必须完成
```

### 1.4 Stack Reconciler 的局限性总结

| 问题 | 描述 | 影响 |
|------|------|------|
| 无法中断 | 递归过程必须完成 | 长时间阻塞主线程 |
| 无法暂停 | 不能暂停处理其他任务 | 无法响应高优先级任务 |
| 无法恢复 | 中断后无法继续 | 必须重新开始 |
| 优先级单一 | 所有更新同等重要 | 紧急更新可能被阻塞 |

---

## 2. 浏览器渲染机制与卡顿原因

### 2.1 浏览器渲染流程

**关键流程**：

```
1. JavaScript 执行
   ↓
2. 样式计算（Style）
   ↓
3. 布局（Layout/Reflow）
   ↓
4. 绘制（Paint）
   ↓
5. 合成（Composite）
```

**时间线**：

```
帧 1 (0-16.67ms):
  JavaScript: 5ms
  Style: 2ms
  Layout: 3ms
  Paint: 2ms
  Composite: 1ms
  空闲: 3.67ms ✅

帧 2 (16.67-33.34ms):
  JavaScript: 100ms ❌ (阻塞！)
  Style: 未执行
  Layout: 未执行
  Paint: 未执行
  Composite: 未执行
  结果: 卡顿！
```

### 2.2 60fps 的要求

**目标**：每帧 16.67ms（1000ms / 60fps）

```javascript
// 浏览器渲染循环
function renderLoop() {
  const startTime = performance.now();
  
  // 执行 JavaScript
  executeJavaScript();
  
  // 样式计算
  calculateStyles();
  
  // 布局
  performLayout();
  
  // 绘制
  paint();
  
  // 合成
  composite();
  
  const endTime = performance.now();
  const frameTime = endTime - startTime;
  
  if (frameTime > 16.67) {
    console.warn('帧时间过长:', frameTime, 'ms');
    // 用户可能感觉到卡顿
  }
  
  // 下一帧
  requestAnimationFrame(renderLoop);
}
```

### 2.3 卡顿的原因

**原因 1：JavaScript 执行时间过长**

```javascript
// 问题：JavaScript 执行超过 16.67ms
function heavyComputation() {
  const start = performance.now();
  
  // 大量计算
  for (let i = 0; i < 10000000; i++) {
    Math.sqrt(i);
  }
  
  const end = performance.now();
  console.log('耗时:', end - start, 'ms');  // 可能 > 16.67ms
}

// 结果：阻塞浏览器渲染
```

**原因 2：同步的 DOM 操作**

```javascript
// 问题：大量同步 DOM 操作
function updateDOM() {
  const container = document.getElementById('container');
  
  for (let i = 0; i < 10000; i++) {
    const div = document.createElement('div');
    div.textContent = `Item ${i}`;
    container.appendChild(div);  // 每次都可能触发重排
  }
  
  // 整个过程可能耗时 100ms+
  // 阻塞浏览器渲染
}
```

**原因 3：React Stack Reconciler 的递归**

```jsx
// 问题：React 的递归渲染
function App() {
  return (
    <div>
      {Array.from({ length: 1000 }).map((_, i) => (
        <ExpensiveComponent key={i} />
      ))}
    </div>
  );
}

// Stack Reconciler 的行为：
// 1. 递归处理所有组件
// 2. 整个过程是同步的
// 3. 可能耗时 100ms+
// 4. 阻塞浏览器渲染
```

### 2.4 实际测量：卡顿问题

```javascript
// 测量 React 渲染时间
function measureRenderTime() {
  const start = performance.now();
  
  // React 渲染
  ReactDOM.render(<App />, document.getElementById('root'));
  
  const end = performance.now();
  const renderTime = end - start;
  
  console.log('渲染时间:', renderTime, 'ms');
  
  if (renderTime > 16.67) {
    console.warn('渲染时间过长，可能导致卡顿');
  }
}

// 测量帧率
function measureFPS() {
  let lastTime = performance.now();
  let frameCount = 0;
  
  function countFrame() {
    frameCount++;
    const currentTime = performance.now();
    
    if (currentTime - lastTime >= 1000) {
      const fps = frameCount;
      console.log('FPS:', fps);
      
      if (fps < 60) {
        console.warn('帧率过低，可能存在性能问题');
      }
      
      frameCount = 0;
      lastTime = currentTime;
    }
    
    requestAnimationFrame(countFrame);
  }
  
  requestAnimationFrame(countFrame);
}
```

---

## 3. 时间切片的必要性

### 3.1 什么是时间切片？

**时间切片（Time Slicing）**：将长时间运行的任务分割成多个小任务，在每个任务之间让出控制权给浏览器。

**对比**：

```javascript
// ❌ 没有时间切片：长时间阻塞
function renderWithoutTimeSlicing() {
  // 处理 1000 个组件
  for (let i = 0; i < 1000; i++) {
    processComponent(i);  // 每个 1ms，总共 1000ms
  }
  // 阻塞主线程 1000ms
}

// ✅ 有时间切片：分段处理
function renderWithTimeSlicing() {
  let index = 0;
  
  function processChunk() {
    const startTime = performance.now();
    
    // 处理一小批组件（5ms 的工作量）
    while (index < 1000 && performance.now() - startTime < 5) {
      processComponent(index);
      index++;
    }
    
    if (index < 1000) {
      // 还有工作，让出控制权后继续
      setTimeout(processChunk, 0);
    }
  }
  
  processChunk();
  // 每 5ms 让出控制权，浏览器可以处理其他任务
}
```

### 3.2 时间切片的实现原理

**核心思想**：

```
1. 将工作分成多个小任务
2. 每个任务执行一小段时间（如 5ms）
3. 检查是否还有时间（剩余时间 > 1ms）
4. 如果有时间，继续执行下一个任务
5. 如果没有时间，让出控制权给浏览器
6. 浏览器处理其他任务（用户输入、动画等）
7. 下一帧继续执行剩余任务
```

**实现示例**：

```typescript
// 时间切片的简化实现
interface TimeSliceConfig {
  timeRemaining: () => number;  // 剩余时间
  deadline: number;              // 截止时间
}

function workLoop(workInProgress: Fiber, config: TimeSliceConfig) {
  while (workInProgress !== null && config.timeRemaining() > 1) {
    // 处理当前 Fiber 节点
    workInProgress = performUnitOfWork(workInProgress);
  }
  
  // 如果还有工作，返回继续处理
  if (workInProgress !== null) {
    return workInProgress;
  }
  
  // 工作完成
  return null;
}

function performUnitOfWork(unitOfWork: Fiber): Fiber | null {
  // 处理当前节点
  const next = beginWork(unitOfWork);
  
  if (next === null) {
    // 没有子节点，完成当前节点
    completeUnitOfWork(unitOfWork);
  }
  
  return next;
}
```

### 3.3 时间切片的优势

**优势 1：保持响应性**

```javascript
// 场景：用户输入 + 大量渲染
function App() {
  const [input, setInput] = useState('');
  const [data, setData] = useState(largeDataSet);
  
  return (
    <div>
      <input 
        value={input} 
        onChange={e => setInput(e.target.value)} 
      />
      <DataTable data={data} />
    </div>
  );
}

// 没有时间切片：
// - 渲染 DataTable 需要 100ms
// - 用户输入在 0-100ms 内无法响应
// - 用户感觉卡顿

// 有时间切片：
// - 渲染 DataTable 分成 20 个 5ms 的任务
// - 每个任务之间，浏览器可以处理用户输入
// - 用户输入可以及时响应
```

**优势 2：优先级调度**

```javascript
// 场景：紧急更新 + 普通更新
function App() {
  const [urgent, setUrgent] = useState(false);
  const [normal, setNormal] = useState(false);
  
  // 紧急更新（用户输入）
  const handleInput = (e) => {
    setUrgent(e.target.value);  // 高优先级
  };
  
  // 普通更新（数据加载）
  useEffect(() => {
    fetchData().then(setNormal);  // 低优先级
  }, []);
  
  // 有时间切片：
  // - 紧急更新可以中断普通更新
  // - 优先处理紧急更新
  // - 然后继续处理普通更新
}
```

### 3.4 时间切片的挑战

**挑战 1：状态一致性**

```javascript
// 问题：中断后如何恢复？
function renderComponent(component) {
  // 处理到一半，被中断
  const partialState = computePartialState();
  
  // 中断...
  
  // 恢复时，如何知道之前的状态？
  // 需要保存中间状态
}
```

**挑战 2：副作用处理**

```javascript
// 问题：副作用何时执行？
function Component() {
  useEffect(() => {
    // 这个 effect 应该在什么时候执行？
    // - 渲染过程中？
    // - 渲染完成后？
    // - 如果渲染被中断，何时执行？
  }, []);
}
```

**Fiber 架构的解决方案**：

1. **可恢复的工作单元**：Fiber 节点保存工作进度
2. **副作用标记**：使用 flags 标记副作用，在 Commit 阶段统一执行
3. **双缓冲机制**：WorkInProgress 树和 Current 树

---

## 4. Concurrent Mode 的设计目标

### 4.1 Concurrent Mode 的愿景

**目标**：让 React 应用保持响应，即使在执行大量工作时。

**核心特性**：

1. **可中断渲染**：可以暂停、中断、恢复渲染
2. **优先级调度**：高优先级任务可以中断低优先级任务
3. **时间切片**：将工作分成小任务，保持响应性

### 4.2 设计目标详解

**目标 1：保持响应性**

```jsx
// 场景：大量渲染 + 用户交互
function App() {
  const [input, setInput] = useState('');
  const [data, setData] = useState(largeDataSet);
  
  return (
    <div>
      <input 
        value={input} 
        onChange={e => setInput(e.target.value)} 
      />
      <DataTable data={data} />
    </div>
  );
}

// Concurrent Mode 的目标：
// - 即使 DataTable 有 10000 行数据
// - 用户输入仍然可以及时响应
// - 不会感觉卡顿
```

**目标 2：优先级调度**

```jsx
// 场景：紧急更新 + 普通更新
function App() {
  const [urgent, setUrgent] = useState(false);
  const [normal, setNormal] = useState(false);
  
  // 紧急更新（用户输入）
  const handleInput = (e) => {
    setUrgent(e.target.value);  // 高优先级
  };
  
  // 普通更新（数据加载）
  useEffect(() => {
    fetchData().then(setNormal);  // 低优先级
  }, []);
  
  // Concurrent Mode 的目标：
  // - 紧急更新可以中断普通更新
  // - 优先处理紧急更新
  // - 然后继续处理普通更新
}
```

**目标 3：渐进式渲染**

```jsx
// 场景：大型列表渲染
function App() {
  const [items, setItems] = useState(largeList);
  
  return (
    <div>
      {items.map(item => (
        <Item key={item.id} data={item} />
      ))}
    </div>
  );
}

// Concurrent Mode 的目标：
// - 可以先渲染可见部分
// - 然后逐步渲染其他部分
// - 用户可以看到渐进式的加载
```

### 4.3 Concurrent Mode 的实现基础

**Fiber 架构提供了基础**：

1. **可中断的工作单元**：Fiber 节点
2. **优先级系统**：Lane 模型
3. **调度器**：Scheduler
4. **双缓冲机制**：WorkInProgress 和 Current 树

**实现流程**：

```
1. 创建 Fiber 节点（可中断的工作单元）
   ↓
2. 使用 Scheduler 调度任务（优先级）
   ↓
3. 时间切片执行（保持响应性）
   ↓
4. 双缓冲机制（状态一致性）
   ↓
5. Commit 阶段（副作用执行）
```

### 4.4 React 18 的 Concurrent Features

**React 18 引入的并发特性**：

1. **自动批处理（Automatic Batching）**

```jsx
// React 18：自动批处理所有更新
function Component() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  const handleClick = () => {
    setCount(c => c + 1);  // 批处理
    setName('Alice');      // 批处理
    // 只触发一次渲染
  };
  
  // 即使在异步操作中也会批处理
  useEffect(() => {
    setTimeout(() => {
      setCount(c => c + 1);  // 批处理
      setName('Bob');        // 批处理
      // 只触发一次渲染
    }, 1000);
  }, []);
}
```

2. **Transitions（过渡更新）**

```jsx
// 使用 useTransition 标记非紧急更新
function App() {
  const [isPending, startTransition] = useTransition();
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  
  const handleChange = (e) => {
    // 紧急更新：输入框
    setQuery(e.target.value);
    
    // 非紧急更新：搜索结果
    startTransition(() => {
      setResults(search(e.target.value));
    });
  };
  
  return (
    <div>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <Results results={results} />
    </div>
  );
}
```

3. **Suspense 完整支持**

```jsx
// Suspense 用于数据获取
function App() {
  return (
    <Suspense fallback={<Loading />}>
      <DataComponent />
    </Suspense>
  );
}

function DataComponent() {
  const data = use(fetchData());  // 异步数据获取
  
  return <div>{data}</div>;
}
```

### 4.5 Concurrent Mode 的未来

**发展方向**：

1. **更细粒度的优先级控制**
2. **更好的 Suspense 集成**
3. **服务端组件的并发渲染**
4. **更智能的调度策略**

---

## 📝 本节要点总结

### Stack Reconciler 的问题

- **无法中断**：递归过程必须完成
- **阻塞主线程**：长时间运行导致卡顿
- **优先级单一**：无法区分紧急和普通更新

### 浏览器渲染机制

- **60fps 要求**：每帧 16.67ms
- **卡顿原因**：JavaScript 执行时间过长
- **解决方案**：时间切片

### 时间切片的必要性

- **核心思想**：将工作分成小任务，让出控制权
- **优势**：保持响应性、支持优先级调度
- **挑战**：状态一致性、副作用处理

### Concurrent Mode 的设计目标

- **保持响应性**：即使执行大量工作
- **优先级调度**：高优先级任务优先
- **渐进式渲染**：逐步渲染内容

---

## 🔗 相关资源

- [React 官方文档 - Concurrent Mode](https://react.dev/blog/2022/03/29/react-v18)
- [React Fiber 架构详解](https://react.iamkasong.com/process/fiber-mental.html)
- [浏览器渲染机制](https://web.dev/rendering-performance/)

