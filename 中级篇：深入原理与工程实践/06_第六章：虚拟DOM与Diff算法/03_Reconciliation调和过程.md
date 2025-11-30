# Reconciliation 调和过程

> 深入理解 React Reconciliation（协调）过程的完整流程，包括元素类型处理、列表 Diff 和优化策略

---

## 📚 本节目录

1. [元素类型相同的处理](#1-元素类型相同的处理)
2. [元素类型不同的处理](#2-元素类型不同的处理)
3. [列表 Diff 的具体实现](#3-列表-diff-的具体实现)
4. [Diff 优化策略](#4-diff-优化策略)

---

## 1. 元素类型相同的处理

### 1.1 原生元素类型相同

**场景**：相同类型的 DOM 元素，只更新变化的属性。

```jsx
// 旧元素
<div className="container" id="app">
  Hello
</div>

// 新元素（只改变了 className）
<div className="wrapper" id="app">
  Hello
</div>

// React 的行为：
// 1. 识别类型相同（都是 div）
// 2. 复用 DOM 节点
// 3. 比较属性：
//    - className: "container" → "wrapper"（更新）
//    - id: "app" → "app"（相同，不更新）
// 4. 比较子节点：文本 "Hello" 相同，不更新
```

**源码实现（简化）**：

```typescript
// React 内部简化实现
function updateHostComponent(
  current: Fiber,
  workInProgress: Fiber,
  newProps: any
): Fiber {
  // 类型相同，复用 DOM 节点
  const instance = current.stateNode;
  
  // 更新属性
  updateFiberProps(instance, newProps);
  
  // 比较并更新子节点
  const nextChildren = newProps.children;
  reconcileChildren(workInProgress, current.child, nextChildren);
  
  return workInProgress.child;
}

// 更新 DOM 属性
function updateFiberProps(domElement: Element, newProps: any) {
  const oldProps = domElement._reactInternalFiber?.memoizedProps || {};
  
  // 比较并更新属性
  for (const propKey in newProps) {
    if (propKey === 'children') continue;
    
    const newValue = newProps[propKey];
    const oldValue = oldProps[propKey];
    
    if (newValue !== oldValue) {
      // 更新属性
      if (propKey === 'className') {
        domElement.className = newValue;
      } else if (propKey === 'style') {
        updateStyle(domElement, oldValue, newValue);
      } else {
        domElement.setAttribute(propKey, newValue);
      }
    }
  }
  
  // 删除不再存在的属性
  for (const propKey in oldProps) {
    if (propKey === 'children') continue;
    if (!(propKey in newProps)) {
      domElement.removeAttribute(propKey);
    }
  }
}
```

### 1.2 组件类型相同

**场景 1：函数组件**

```jsx
// 旧组件
<Counter count={0} />

// 新组件（props 改变）
<Counter count={1} />

// React 的行为：
// 1. 识别类型相同（都是 Counter）
// 2. 复用组件（函数组件没有实例，重新执行函数）
// 3. 更新 props：count: 0 → 1
// 4. 重新执行组件函数
// 5. 比较新的虚拟 DOM 和旧的虚拟 DOM
```

**场景 2：类组件**

```jsx
// 旧组件
<Counter count={0} />

// 新组件（props 改变）
<Counter count={1} />

// React 的行为：
// 1. 识别类型相同（都是 Counter）
// 2. 复用组件实例
// 3. 更新 props：count: 0 → 1
// 4. 调用 componentWillReceiveProps（已废弃）或 getDerivedStateFromProps
// 5. 调用 shouldComponentUpdate（如果返回 false，不更新）
// 6. 调用 render 方法
// 7. 比较新的虚拟 DOM 和旧的虚拟 DOM
// 8. 调用 componentDidUpdate
```

**源码实现（简化）**：

```typescript
// React 内部简化实现
function updateClassComponent(
  current: Fiber | null,
  workInProgress: Fiber,
  Component: any,
  newProps: any
): Fiber | null {
  const instance = workInProgress.stateNode;
  
  if (instance === null) {
    // 首次渲染
    constructClassInstance(workInProgress, Component, newProps);
    mountClassInstance(workInProgress, Component, newProps);
  } else {
    // 更新
    updateClassInstance(
      current,
      workInProgress,
      Component,
      newProps
    );
  }
  
  return finishClassComponent(
    current,
    workInProgress,
    Component
  );
}

function updateClassInstance(
  current: Fiber,
  workInProgress: Fiber,
  Component: any,
  newProps: any
) {
  const instance = workInProgress.stateNode;
  const oldProps = workInProgress.memoizedProps;
  
  // 更新 props
  instance.props = newProps;
  
  // 调用生命周期方法
  if (typeof instance.getDerivedStateFromProps === 'function') {
    const partialState = instance.getDerivedStateFromProps(newProps, instance.state);
    if (partialState !== null) {
      instance.state = { ...instance.state, ...partialState };
    }
  }
  
  // 调用 shouldComponentUpdate
  let shouldUpdate = true;
  if (typeof instance.shouldComponentUpdate === 'function') {
    shouldUpdate = instance.shouldComponentUpdate(newProps, instance.state);
  }
  
  if (shouldUpdate) {
    // 调用 render
    const nextChildren = instance.render();
    reconcileChildren(workInProgress, current.child, nextChildren);
  }
  
  return shouldUpdate;
}
```

### 1.3 属性比较优化

**React 的属性比较策略**：

```typescript
// React 内部简化实现
function updateProperties(
  domElement: Element,
  updatePayload: Array<string | any>,
  oldProps: any,
  newProps: any
) {
  // updatePayload 格式：[propName1, newValue1, propName2, newValue2, ...]
  for (let i = 0; i < updatePayload.length; i += 2) {
    const propKey = updatePayload[i];
    const propValue = updatePayload[i + 1];
    
    if (propKey === 'style') {
      // 特殊处理 style 对象
      setValueForStyles(domElement, propValue);
    } else if (propKey === 'dangerouslySetInnerHTML') {
      // 特殊处理 HTML
      setInnerHTML(domElement, propValue);
    } else if (propKey.startsWith('on')) {
      // 事件处理函数
      setEventListener(domElement, propKey, propValue);
    } else {
      // 普通属性
      setValueForProperty(domElement, propKey, propValue);
    }
  }
}
```

**实际案例**：

```jsx
// 场景：大量属性更新
function Component({ data }) {
  return (
    <div
      className={data.className}
      id={data.id}
      style={data.style}
      data-testid={data.testId}
      onClick={data.onClick}
      onMouseEnter={data.onMouseEnter}
      // ... 更多属性
    >
      {data.children}
    </div>
  );
}

// React 会：
// 1. 比较所有属性
// 2. 只更新变化的属性
// 3. 批量更新 DOM（减少重排和重绘）
```

---

## 2. 元素类型不同的处理

### 2.1 类型不同时的处理流程

**规则**：如果元素类型不同，React 会销毁旧树，构建新树。

```jsx
// 旧元素
<div>
  <Counter />
</div>

// 新元素（div → span）
<span>
  <Counter />
</span>

// React 的行为：
// 1. 识别类型不同（div vs span）
// 2. 标记 div 及其所有子节点为删除
// 3. 创建新的 span 节点
// 4. 创建新的 Counter 组件（重新挂载）
// 5. 删除旧的 div 节点
```

**源码实现（简化）**：

```typescript
// React 内部简化实现
function reconcileChildFibers(
  returnFiber: Fiber,
  currentFirstChild: Fiber | null,
  newChild: any
): Fiber | null {
  // 处理单个元素
  if (typeof newChild === 'object' && newChild !== null) {
    switch (newChild.$$typeof) {
      case REACT_ELEMENT_TYPE:
        return reconcileSingleElement(
          returnFiber,
          currentFirstChild,
          newChild
        );
    }
  }
  
  // ...
}

function reconcileSingleElement(
  returnFiber: Fiber,
  currentFirstChild: Fiber | null,
  element: ReactElement
): Fiber {
  const key = element.key;
  let child = currentFirstChild;
  
  // 查找相同 key 的节点
  while (child !== null) {
    if (child.key === key) {
      // 找到相同 key 的节点
      if (child.type === element.type) {
        // 类型相同，复用节点
        deleteRemainingChildren(returnFiber, child.sibling);
        const existing = useFiber(child, element.props);
        existing.return = returnFiber;
        return existing;
      } else {
        // 类型不同，删除旧节点及其所有兄弟节点
        deleteRemainingChildren(returnFiber, child);
        break;
      }
    } else {
      // key 不同，删除该节点
      deleteChild(returnFiber, child);
    }
    child = child.sibling;
  }
  
  // 创建新节点
  const created = createFiberFromElement(element);
  created.return = returnFiber;
  return created;
}
```

### 2.2 组件类型不同的处理

**场景 1：函数组件 → 类组件**

```jsx
// 旧组件
<FunctionCounter count={0} />

// 新组件（类型改变）
<ClassCounter count={0} />

// React 的行为：
// 1. 识别类型不同
// 2. 卸载 FunctionCounter（调用清理函数）
// 3. 挂载 ClassCounter（调用 componentDidMount）
// 4. 不会复用任何状态或 DOM 节点
```

**场景 2：组件 → 原生元素**

```jsx
// 旧组件
<CustomButton>Click</CustomButton>

// 新元素（类型改变）
<button>Click</button>

// React 的行为：
// 1. 识别类型不同（CustomButton vs button）
// 2. 卸载 CustomButton
// 3. 创建新的 button 元素
// 4. 不会复用任何内容
```

### 2.3 删除节点的处理

**删除流程**：

```typescript
// React 内部简化实现
function deleteChild(returnFiber: Fiber, childToDelete: Fiber) {
  // 标记为删除
  childToDelete.flags = Deletion;
  
  // 添加到删除列表
  if (returnFiber.deletions === null) {
    returnFiber.deletions = [childToDelete];
  } else {
    returnFiber.deletions.push(childToDelete);
  }
}

function deleteRemainingChildren(
  returnFiber: Fiber,
  currentFirstChild: Fiber | null
) {
  if (currentFirstChild === null) {
    return null;
  }
  
  let childToDelete = currentFirstChild;
  while (childToDelete !== null) {
    const nextChild = childToDelete.sibling;
    deleteChild(returnFiber, childToDelete);
    childToDelete = nextChild;
  }
  
  return null;
}
```

**实际案例**：

```jsx
// 场景：条件渲染
function App({ showHeader }) {
  return (
    <div>
      {showHeader && <Header />}
      <Content />
    </div>
  );
}

// showHeader: true → false
// React 的行为：
// 1. 识别 Header 不再存在
// 2. 标记 Header 为删除
// 3. 在 Commit 阶段删除 DOM 节点
// 4. 调用 Header 的清理函数（useEffect 的 return）
```

---

## 3. 列表 Diff 的具体实现

### 3.1 列表 Diff 的挑战

**挑战**：高效地比较两个列表，找出需要更新、移动、删除、新增的元素。

```jsx
// 旧列表
<ul>
  <li key="a">A</li>
  <li key="b">B</li>
  <li key="c">C</li>
</ul>

// 新列表（顺序改变，添加新元素）
<ul>
  <li key="d">D</li>  // 新增
  <li key="c">C</li>  // 移动
  <li key="a">A</li>  // 移动
  <li key="b">B</li>  // 移动
</ul>

// 需要识别：
// - D：新增
// - C、A、B：移动
```

### 3.2 列表 Diff 的三轮遍历

React 使用**三轮遍历**来优化列表 Diff：

**第一轮遍历**：处理可以复用的节点（key 和 type 都相同）

```typescript
// React 内部简化实现
function reconcileChildrenArray(
  returnFiber: Fiber,
  currentFirstChild: Fiber | null,
  newChildren: Array<any>
): Fiber | null {
  let resultingFirstChild: Fiber | null = null;
  let previousNewFiber: Fiber | null = null;
  
  let oldFiber = currentFirstChild;
  let lastPlacedIndex = 0;
  let newIdx = 0;
  let nextOldFiber = null;
  
  // 第一轮遍历：处理可以复用的节点
  for (; oldFiber !== null && newIdx < newChildren.length; newIdx++) {
    if (oldFiber.index > newIdx) {
      nextOldFiber = oldFiber;
      oldFiber = null;
    } else {
      nextOldFiber = oldFiber.sibling;
    }
    
    const newFiber = updateSlot(
      returnFiber,
      oldFiber,
      newChildren[newIdx],
      // ...
    );
    
    if (newFiber === null) {
      // 无法复用，跳出第一轮遍历
      if (oldFiber === null) {
        oldFiber = nextOldFiber;
      }
      break;
    }
    
    if (shouldTrackSideEffects) {
      if (oldFiber && newFiber.alternate === null) {
        // 删除旧节点
        deleteChild(returnFiber, oldFiber);
      }
    }
    
    // 记录位置
    lastPlacedIndex = placeChild(newFiber, lastPlacedIndex, newIdx);
    
    if (previousNewFiber === null) {
      resultingFirstChild = newFiber;
    } else {
      previousNewFiber.sibling = newFiber;
    }
    previousNewFiber = newFiber;
    oldFiber = nextOldFiber;
  }
  
  // 第二轮遍历：处理新增的节点
  if (newIdx < newChildren.length) {
    // ...
  }
  
  // 第三轮遍历：删除剩余的旧节点
  if (oldFiber !== null) {
    // ...
  }
  
  return resultingFirstChild;
}
```

**第二轮遍历**：处理新增的节点

```typescript
// 第二轮遍历：处理新增的节点
if (newIdx < newChildren.length) {
  if (oldFiber === null) {
    // 没有旧节点了，剩下的都是新增的
    for (; newIdx < newChildren.length; newIdx++) {
      const newFiber = createChild(returnFiber, newChildren[newIdx]);
      if (newFiber === null) continue;
      
      lastPlacedIndex = placeChild(newFiber, lastPlacedIndex, newIdx);
      
      if (previousNewFiber === null) {
        resultingFirstChild = newFiber;
      } else {
        previousNewFiber.sibling = newFiber;
      }
      previousNewFiber = newFiber;
    }
  } else {
    // 还有旧节点，需要查找可以复用的
    const existingChildren = mapRemainingChildren(returnFiber, oldFiber);
    
    for (; newIdx < newChildren.length; newIdx++) {
      const newFiber = updateFromMap(
        existingChildren,
        returnFiber,
        newIdx,
        newChildren[newIdx]
      );
      
      if (newFiber !== null) {
        if (shouldTrackSideEffects) {
          if (newFiber.alternate !== null) {
            // 从 map 中删除，避免重复使用
            existingChildren.delete(
              newFiber.key === null ? newIdx : newFiber.key
            );
          }
        }
        
        lastPlacedIndex = placeChild(newFiber, lastPlacedIndex, newIdx);
        
        if (previousNewFiber === null) {
          resultingFirstChild = newFiber;
        } else {
          previousNewFiber.sibling = newFiber;
        }
        previousNewFiber = newFiber;
      }
    }
    
    // 删除剩余的旧节点
    if (shouldTrackSideEffects) {
      existingChildren.forEach(child => deleteChild(returnFiber, child));
    }
  }
}
```

**第三轮遍历**：删除剩余的旧节点

```typescript
// 第三轮遍历：删除剩余的旧节点
if (oldFiber !== null) {
  deleteRemainingChildren(returnFiber, oldFiber);
}
```

### 3.3 列表 Diff 的示例

**示例 1：列表重新排序**

```jsx
// 旧列表
<ul>
  <li key="a">A</li>
  <li key="b">B</li>
  <li key="c">C</li>
</ul>

// 新列表（顺序改变）
<ul>
  <li key="c">C</li>
  <li key="a">A</li>
  <li key="b">B</li>
</ul>

// React 的 Diff 过程：
// 第一轮遍历：
//   - newIdx=0, key="c": 在旧列表中查找 key="c"，找到，复用
//   - newIdx=1, key="a": 在旧列表中查找 key="a"，找到，复用
//   - newIdx=2, key="b": 在旧列表中查找 key="b"，找到，复用
// 
// 结果：所有节点都复用，只需要移动位置
```

**示例 2：列表增删**

```jsx
// 旧列表
<ul>
  <li key="a">A</li>
  <li key="b">B</li>
  <li key="c">C</li>
</ul>

// 新列表（删除 B，添加 D）
<ul>
  <li key="a">A</li>
  <li key="d">D</li>
  <li key="c">C</li>
</ul>

// React 的 Diff 过程：
// 第一轮遍历：
//   - newIdx=0, key="a": 找到，复用
//   - newIdx=1, key="d": 找不到，跳出第一轮
// 
// 第二轮遍历：
//   - newIdx=1, key="d": 在剩余旧节点中查找，找不到，创建新节点
//   - newIdx=2, key="c": 在剩余旧节点中查找，找到 key="c"，复用
// 
// 第三轮遍历：
//   - 删除剩余的旧节点（key="b"）
// 
// 结果：1 次创建 + 1 次删除
```

### 3.4 位置计算（placeChild）

**作用**：判断节点是否需要移动。

```typescript
// React 内部简化实现
function placeChild(
  newFiber: Fiber,
  lastPlacedIndex: number,
  newIndex: number
): number {
  newFiber.index = newIndex;
  
  if (!shouldTrackSideEffects) {
    // 不需要追踪副作用（如 SSR）
    return lastPlacedIndex;
  }
  
  const current = newFiber.alternate;
  if (current !== null) {
    // 节点可以复用
    const oldIndex = current.index;
    if (oldIndex < lastPlacedIndex) {
      // 旧位置在已放置节点的前面，需要移动
      newFiber.flags |= Placement;
      return lastPlacedIndex;
    } else {
      // 旧位置在已放置节点的后面，不需要移动
      return oldIndex;
    }
  } else {
    // 新节点，需要插入
    newFiber.flags |= Placement;
    return lastPlacedIndex;
  }
}
```

---

## 4. Diff 优化策略

### 4.1 批量更新

**策略**：将多个更新合并为一次 DOM 操作。

```jsx
// React 自动批量更新
function Component() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  const handleClick = () => {
    setCount(c => c + 1);  // 不会立即更新 DOM
    setName('Alice');      // 不会立即更新 DOM
    // React 会批量处理，只更新一次 DOM
  };
}
```

### 4.2 跳过未变化的子树

**策略**：如果组件的 props 和 state 都没有变化，跳过整个子树。

```jsx
// React.memo 优化
const MemoizedComponent = React.memo(function Component({ data }) {
  return <div>{data}</div>;
});

// 如果 props 没有变化，不会重新渲染
<MemoizedComponent data={data} />
```

**源码实现（简化）**：

```typescript
// React.memo 的简化实现
function memo<Props>(
  Component: React.ComponentType<Props>,
  compare?: (prevProps: Props, nextProps: Props) => boolean
) {
  function MemoizedComponent(props: Props) {
    const prevProps = useRef<Props>();
    
    if (prevProps.current !== undefined) {
      if (compare) {
        // 自定义比较函数
        if (compare(prevProps.current, props)) {
          // props 相同，复用之前的渲染结果
          return prevProps.current._cachedResult;
        }
      } else {
        // 默认浅比较
        if (shallowEqual(prevProps.current, props)) {
          return prevProps.current._cachedResult;
        }
      }
    }
    
    // props 不同，重新渲染
    const result = Component(props);
    prevProps.current = { ...props, _cachedResult: result };
    return result;
  }
  
  return MemoizedComponent;
}
```

### 4.3 使用 key 优化列表

**策略**：使用稳定的 key 帮助 React 识别可以复用的节点。

```jsx
// ✅ 好的实践：使用唯一且稳定的 key
function List({ items }) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}

// ❌ 不好的实践：使用 index 作为 key
function List({ items }) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item.name}</li>
      ))}
    </ul>
  );
}
```

### 4.4 避免不必要的类型改变

**策略**：保持组件类型稳定，避免不必要的重新挂载。

```jsx
// ❌ 不好：类型改变导致重新挂载
function App({ isAdmin }) {
  return (
    <div>
      {isAdmin ? (
        <AdminPanel />  // 类型：AdminPanel
      ) : (
        <UserPanel />   // 类型：UserPanel
      )}
    </div>
  );
}

// ✅ 好：保持类型一致
function App({ isAdmin }) {
  return (
    <div>
      <Panel role={isAdmin ? 'admin' : 'user'} />
    </div>
  );
}
```

### 4.5 使用 useMemo 和 useCallback

**策略**：缓存计算结果和函数，避免不必要的重新计算。

```jsx
// ✅ 使用 useMemo 缓存计算结果
function Component({ items }) {
  const sortedItems = useMemo(
    () => items.sort((a, b) => a.value - b.value),
    [items]
  );
  
  return (
    <ul>
      {sortedItems.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}

// ✅ 使用 useCallback 缓存函数
function Component({ onSave }) {
  const handleClick = useCallback(() => {
    onSave();
  }, [onSave]);
  
  return <button onClick={handleClick}>Save</button>;
}
```

### 4.6 性能监控

**策略**：使用 React DevTools Profiler 监控性能。

```jsx
// React DevTools Profiler 可以显示：
// - 哪些组件渲染了
// - 渲染耗时
// - 为什么重新渲染（props/state 变化）
```

---

## 📝 本节要点总结

### 元素类型相同的处理

- **原生元素**：复用 DOM 节点，只更新变化的属性
- **组件**：复用组件实例，更新 props，重新渲染
- **属性比较**：只更新变化的属性，批量更新 DOM

### 元素类型不同的处理

- **规则**：类型不同时，销毁旧树，构建新树
- **删除流程**：标记为删除，在 Commit 阶段删除 DOM 节点
- **影响**：组件会重新挂载，状态会丢失

### 列表 Diff 的具体实现

- **三轮遍历**：
  1. 第一轮：处理可以复用的节点
  2. 第二轮：处理新增的节点
  3. 第三轮：删除剩余的旧节点
- **位置计算**：判断节点是否需要移动
- **key 的作用**：帮助识别可以复用的节点

### Diff 优化策略

- **批量更新**：合并多个更新为一次 DOM 操作
- **跳过未变化的子树**：使用 React.memo 等优化
- **使用 key 优化列表**：使用唯一且稳定的 key
- **避免类型改变**：保持组件类型稳定
- **使用 useMemo 和 useCallback**：缓存计算结果和函数

---

## 🔗 相关资源

- [React 官方文档 - Reconciliation](https://react.dev/learn/preserving-and-resetting-state)
- [React 源码 - reconcileChildrenArray](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactChildFiber.js)
- [React Diff 算法详解](https://react.iamkasong.com/diff/multi.html)

