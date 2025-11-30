# Diff 算法详解

> 深入理解 React Diff 算法的设计思想、实现原理与优化策略

---

## 📚 本节目录

1. [传统 Diff 算法的复杂度问题](#1-传统-diff-算法的复杂度问题)
2. [React Diff 的三个假设](#2-react-diff-的三个假设)
3. [同层比较策略](#3-同层比较策略)
4. [key 在 Diff 中的作用原理](#4-key-在-diff-中的作用原理)

---

## 1. 传统 Diff 算法的复杂度问题

### 1.1 树形结构的 Diff 问题

**问题描述**：比较两棵树的差异，找出需要更新的节点。

```
旧树：
    A
   / \
  B   C
 / \
D   E

新树：
    A
   / \
  C   B
     / \
    E   D
```

**传统算法**：树形编辑距离（Tree Edit Distance）

- **时间复杂度**：O(n³)，其中 n 是节点数
- **原因**：需要比较所有可能的节点组合

```typescript
// 传统 Diff 算法（伪代码）
function treeDiff(oldTree, newTree) {
  // 需要比较所有节点对
  for (let oldNode of oldTree.nodes) {
    for (let newNode of newTree.nodes) {
      // 计算编辑距离
      const distance = editDistance(oldNode, newNode);
      // 复杂度：O(n²) 的节点比较 × O(n) 的编辑距离计算 = O(n³)
    }
  }
}
```

### 1.2 复杂度分析

**完全比较的复杂度**：

```
节点数 n = 1000
比较次数 = n² = 1,000,000
如果每个比较需要 O(n) 时间，总复杂度 = O(n³) = 1,000,000,000
```

**实际影响**：
- 对于大型应用（数千个节点），完全比较会非常慢
- 无法满足 60fps 的渲染要求（16.67ms 一帧）

### 1.3 React 的优化思路

React 通过**启发式算法**（Heuristic Algorithm）将复杂度降低到 **O(n)**：

1. **三个假设**：限制比较范围
2. **同层比较**：只比较同一层级的节点
3. **key 优化**：快速识别相同节点

---

## 2. React Diff 的三个假设

### 2.1 假设一：不同类型的元素会产生不同的树

**规则**：如果两个元素的类型不同，React 会销毁旧树，构建新树。

```jsx
// 场景 1：元素类型改变
// 旧树
<div>
  <Counter />
</div>

// 新树
<span>
  <Counter />
</span>

// React 的行为：
// 1. 销毁 <div> 及其所有子节点（包括 Counter）
// 2. 创建新的 <span> 和 Counter
// 3. Counter 会重新挂载（componentDidMount 会再次执行）
```

**源码实现**：

```typescript
// React 内部简化实现
function reconcileChildFibers(
  returnFiber: Fiber,
  currentFirstChild: Fiber | null,
  newChild: any
): Fiber | null {
  // 判断元素类型
  if (typeof newChild.type === 'string') {
    // 原生元素（div, span 等）
    if (currentFirstChild && currentFirstChild.type !== newChild.type) {
      // 类型不同，删除旧节点
      deleteRemainingChildren(returnFiber, currentFirstChild);
      // 创建新节点
      return createFiberFromElement(newChild);
    }
  } else if (typeof newChild.type === 'function') {
    // 组件（函数组件或类组件）
    if (currentFirstChild && currentFirstChild.type !== newChild.type) {
      // 类型不同，删除旧节点
      deleteRemainingChildren(returnFiber, currentFirstChild);
      // 创建新节点
      return createFiberFromElement(newChild);
    }
  }
  
  // 类型相同，继续比较...
}
```

**实际案例**：

```jsx
// ❌ 问题：类型改变导致重新挂载
function App({ showHeader }) {
  return (
    <div>
      {showHeader ? (
        <Header />  // 类型：Header
      ) : (
        <Sidebar />  // 类型：Sidebar
      )}
    </div>
  );
}

// ✅ 优化：保持类型一致
function App({ showHeader }) {
  return (
    <div>
      <ConditionalComponent 
        type={showHeader ? 'header' : 'sidebar'} 
      />
    </div>
  );
}
```

### 2.2 假设二：可以通过 key 来标识哪些子元素是稳定的

**规则**：如果两个元素的 key 相同，React 会复用该元素。

```jsx
// 场景：列表重新排序
// 旧列表
<ul>
  <li key="1">Item 1</li>
  <li key="2">Item 2</li>
  <li key="3">Item 3</li>
</ul>

// 新列表（顺序改变）
<ul>
  <li key="3">Item 3</li>
  <li key="1">Item 1</li>
  <li key="2">Item 2</li>
</ul>

// React 的行为：
// 1. 通过 key 识别：key="3" 的元素从位置 3 移动到位置 1
// 2. 复用 DOM 节点，只更新位置
// 3. 避免不必要的创建和销毁
```

**没有 key 的情况**：

```jsx
// ❌ 没有 key：React 按位置比较
// 旧列表
<ul>
  <li>Item 1</li>  // 位置 0
  <li>Item 2</li>  // 位置 1
  <li>Item 3</li>  // 位置 2
</ul>

// 新列表（在开头插入）
<ul>
  <li>Item 0</li>  // 位置 0（React 认为这是原来的 Item 1）
  <li>Item 1</li>  // 位置 1（React 认为这是原来的 Item 2）
  <li>Item 2</li>  // 位置 2（React 认为这是原来的 Item 3）
  <li>Item 3</li>  // 位置 3（新增）
</ul>

// React 的行为：
// 1. 位置 0：更新文本（Item 1 → Item 0）
// 2. 位置 1：更新文本（Item 2 → Item 1）
// 3. 位置 2：更新文本（Item 3 → Item 2）
// 4. 位置 3：创建新节点（Item 3）
// 
// 结果：3 次更新 + 1 次创建（效率低）
```

**有 key 的情况**：

```jsx
// ✅ 有 key：React 通过 key 识别
// 旧列表
<ul>
  <li key="1">Item 1</li>
  <li key="2">Item 2</li>
  <li key="3">Item 3</li>
</ul>

// 新列表（在开头插入）
<ul>
  <li key="0">Item 0</li>  // key="0" 不存在，创建新节点
  <li key="1">Item 1</li>  // key="1" 存在，复用节点
  <li key="2">Item 2</li>  // key="2" 存在，复用节点
  <li key="3">Item 3</li>  // key="3" 存在，复用节点
</ul>

// React 的行为：
// 1. key="0"：创建新节点
// 2. key="1"：复用节点（可能只需要移动位置）
// 3. key="2"：复用节点（可能只需要移动位置）
// 4. key="3"：复用节点（可能只需要移动位置）
// 
// 结果：1 次创建 + 可能的移动（效率高）
```

### 2.3 假设三：相同类型的组件，实例会被保持

**规则**：如果两个组件的类型相同，React 会复用组件实例，只更新 props。

```jsx
// 场景：组件类型相同，props 改变
// 旧树
<Counter count={0} />

// 新树
<Counter count={1} />

// React 的行为：
// 1. 识别类型相同（都是 Counter）
// 2. 复用组件实例
// 3. 更新 props（count: 0 → 1）
// 4. 调用 componentDidUpdate（类组件）或重新渲染（函数组件）
// 5. 不会调用 componentDidMount（不会重新挂载）
```

**源码实现**：

```typescript
// React 内部简化实现
function updateComponent(
  current: Fiber,
  workInProgress: Fiber,
  newProps: any
): Fiber | null {
  // 检查类型是否相同
  if (current.type === workInProgress.type) {
    // 类型相同，复用实例
    // 更新 props
    workInProgress.memoizedProps = newProps;
    
    // 调用更新生命周期
    if (typeof workInProgress.type === 'function') {
      // 函数组件：重新执行
      const nextChildren = workInProgress.type(newProps);
      reconcileChildren(workInProgress, nextChildren);
    } else {
      // 类组件：调用 componentDidUpdate
      const instance = workInProgress.stateNode;
      instance.props = newProps;
      instance.componentDidUpdate?.(prevProps, prevState);
    }
    
    return workInProgress;
  } else {
    // 类型不同，删除旧组件，创建新组件
    deleteRemainingChildren(workInProgress, current);
    return createFiberFromElement(newProps);
  }
}
```

**实际案例**：

```jsx
// ✅ 好的实践：保持组件类型一致
function App({ user }) {
  return (
    <div>
      <UserProfile user={user} />  // 类型始终是 UserProfile
    </div>
  );
}

// ❌ 不好的实践：改变组件类型
function App({ isAdmin }) {
  return (
    <div>
      {isAdmin ? (
        <AdminProfile />  // 类型：AdminProfile
      ) : (
        <UserProfile />   // 类型：UserProfile
      )}
    </div>
  );
  // 问题：isAdmin 改变时，组件会重新挂载
}
```

### 2.4 三个假设的意义

**为什么需要这三个假设？**

1. **降低复杂度**：从 O(n³) 降低到 O(n)
2. **提高性能**：快速识别需要更新的节点
3. **简化实现**：不需要复杂的树形编辑距离算法

**假设的局限性**：

- 如果假设不成立（如没有 key 的列表），性能可能下降
- 需要开发者遵循最佳实践（如使用 key）

---

## 3. 同层比较策略

### 3.1 为什么只比较同层？

**原因 1：降低复杂度**

```
完全比较（跨层）：
- 需要比较所有可能的节点组合
- 复杂度：O(n³)

同层比较：
- 只比较同一层级的节点
- 复杂度：O(n)
```

**原因 2：实际场景中跨层移动很少**

```jsx
// 实际场景：大多数更新都是同层的
// 旧树
<div>
  <Header />
  <Content />
  <Footer />
</div>

// 新树（Content 和 Footer 交换位置）
<div>
  <Header />
  <Footer />    // 从第 3 层移动到第 2 层
  <Content />   // 从第 2 层移动到第 3 层
</div>

// 这种情况在实际开发中很少见
// 大多数情况是：
// - 同层节点的顺序改变
// - 同层节点的增删
// - 子节点的更新
```

### 3.2 同层比较的实现

**算法流程**：

```
1. 从根节点开始，逐层比较
2. 对于每一层：
   a. 比较第一个子节点
   b. 如果类型相同，继续比较子节点
   c. 如果类型不同，删除旧节点，创建新节点
   d. 移动到下一个兄弟节点
3. 递归处理子节点
```

**源码实现（简化）**：

```typescript
// React 内部简化实现
function reconcileChildren(
  returnFiber: Fiber,
  currentFirstChild: Fiber | null,
  newChild: any
): Fiber | null {
  // 处理单个子节点
  if (typeof newChild === 'object' && newChild !== null) {
    switch (newChild.$$typeof) {
      case REACT_ELEMENT_TYPE:
        // 单个元素
        return reconcileSingleElement(
          returnFiber,
          currentFirstChild,
          newChild
        );
      case REACT_FRAGMENT_TYPE:
        // Fragment
        return reconcileSingleFragment(
          returnFiber,
          currentFirstChild,
          newChild
        );
    }
  }
  
  // 处理多个子节点（数组）
  if (Array.isArray(newChild)) {
    return reconcileChildrenArray(
      returnFiber,
      currentFirstChild,
      newChild
    );
  }
  
  // 其他情况...
}

// 单个元素比较
function reconcileSingleElement(
  returnFiber: Fiber,
  currentFirstChild: Fiber | null,
  element: ReactElement
): Fiber {
  const key = element.key;
  let child = currentFirstChild;
  
  // 查找是否有相同 key 的节点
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
        // 类型不同，删除旧节点
        deleteRemainingChildren(returnFiber, child);
        break;
      }
    } else {
      // key 不同，删除该节点
      deleteChild(returnFiber, child);
    }
    child = child.sibling;
  }
  
  // 没有找到相同 key 的节点，创建新节点
  const created = createFiberFromElement(element);
  created.return = returnFiber;
  return created;
}
```

### 3.3 同层比较的示例

**示例 1：节点顺序改变**

```jsx
// 旧树
<div>
  <A />
  <B />
  <C />
</div>

// 新树（B 和 C 交换）
<div>
  <A />
  <C />
  <B />
</div>

// React 的同层比较过程：
// 1. 比较 A：类型相同，复用
// 2. 比较 B 和 C：类型不同（B vs C），删除 B，创建 C
// 3. 比较 C 和 B：类型不同（C vs B），删除 C，创建 B
// 
// 结果：2 次删除 + 2 次创建（效率低）
// 
// 如果有 key：
// 1. 比较 key="a"：相同，复用 A
// 2. 比较 key="b" 和 key="c"：key 不同，删除 B，创建 C
// 3. 比较 key="c" 和 key="b"：key 不同，删除 C，创建 B
// 
// 结果：仍然 2 次删除 + 2 次创建
// 
// 优化：使用 key，React 可以识别移动操作
// 结果：2 次移动（效率高）
```

**示例 2：节点增删**

```jsx
// 旧树
<div>
  <A />
  <B />
</div>

// 新树（添加 C，删除 B）
<div>
  <A />
  <C />
</div>

// React 的同层比较过程（没有 key）：
// 1. 比较 A：类型相同，复用
// 2. 比较 B 和 C：类型不同，删除 B，创建 C
// 
// 结果：1 次删除 + 1 次创建
```

### 3.4 同层比较的局限性

**局限性 1：跨层移动无法识别**

```jsx
// 场景：节点跨层移动
// 旧树
<div>
  <A>
    <B />
  </A>
</div>

// 新树（B 移动到顶层）
<div>
  <A />
  <B />
</div>

// React 的行为：
// 1. 比较 A：类型相同，继续比较子节点
// 2. A 的子节点：B 被删除
// 3. 顶层：创建新的 B
// 
// 结果：删除旧的 B，创建新的 B（无法识别是移动）
```

**局限性 2：需要 key 来优化**

```jsx
// 没有 key：按位置比较，可能效率低
// 有 key：可以识别移动，效率高
```

---

## 4. key 在 Diff 中的作用原理

### 4.1 key 的作用

**核心作用**：帮助 React 识别哪些元素是相同的，哪些是新增的，哪些是删除的。

```jsx
// 没有 key：React 按位置比较
<ul>
  <li>Item 1</li>  // 位置 0
  <li>Item 2</li>  // 位置 1
</ul>

// 有 key：React 按 key 比较
<ul>
  <li key="1">Item 1</li>  // key="1"
  <li key="2">Item 2</li>  // key="2"
</ul>
```

### 4.2 key 的比较算法

**算法流程**：

```
1. 遍历新列表，为每个元素查找相同 key 的旧元素
2. 如果找到：
   - 类型相同：复用节点
   - 类型不同：删除旧节点，创建新节点
3. 如果没找到：创建新节点
4. 遍历旧列表，删除没有在新列表中的元素
```

**源码实现（简化）**：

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
    // 创建新节点...
  }
  
  // 第三轮遍历：删除剩余的旧节点
  if (oldFiber !== null) {
    // 删除旧节点...
  }
  
  return resultingFirstChild;
}
```

### 4.3 key 的使用场景

**场景 1：列表渲染**

```jsx
// ✅ 正确：使用唯一且稳定的 key
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>  // id 是唯一且稳定的
      ))}
    </ul>
  );
}

// ❌ 错误：使用 index 作为 key（不稳定）
function UserList({ users }) {
  return (
    <ul>
      {users.map((user, index) => (
        <li key={index}>{user.name}</li>  // index 会改变
      ))}
    </ul>
  );
}

// ❌ 错误：没有 key
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li>{user.name}</li>  // 缺少 key
      ))}
    </ul>
  );
}
```

**场景 2：条件渲染**

```jsx
// ✅ 正确：使用 key 强制重新挂载
function App({ userId }) {
  return (
    <div>
      <UserProfile key={userId} userId={userId} />
      {/* userId 改变时，key 改变，组件会重新挂载 */}
    </div>
  );
}

// ❌ 错误：没有 key，组件可能不会重新挂载
function App({ userId }) {
  return (
    <div>
      <UserProfile userId={userId} />
      {/* userId 改变时，组件只会更新 props，不会重新挂载 */}
    </div>
  );
}
```

### 4.4 为什么不能用 index 作为 key？

**问题 1：列表重新排序**

```jsx
// 初始列表
const users1 = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Charlie' }
];

// 渲染
users1.map((user, index) => (
  <UserItem key={index} user={user} />
))
// key=0: Alice
// key=1: Bob
// key=2: Charlie

// 列表重新排序（在开头插入）
const users2 = [
  { id: 4, name: 'David' },  // 新增
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Charlie' }
];

// 渲染
users2.map((user, index) => (
  <UserItem key={index} user={user} />
))
// key=0: David（React 认为这是原来的 Alice）
// key=1: Alice（React 认为这是原来的 Bob）
// key=2: Bob（React 认为这是原来的 Charlie）
// key=3: Charlie（新增）

// React 的行为：
// 1. key=0：更新 Alice → David（错误！应该创建新节点）
// 2. key=1：更新 Bob → Alice（错误！应该移动）
// 3. key=2：更新 Charlie → Bob（错误！应该移动）
// 4. key=3：创建 Charlie（正确）
// 
// 结果：
// - 所有组件都会更新（效率低）
// - 组件状态可能错乱（如输入框的值）
```

**问题 2：组件状态错乱**

```jsx
// 场景：带输入框的列表
function UserList({ users }) {
  return (
    <ul>
      {users.map((user, index) => (
        <li key={index}>
          <input placeholder={user.name} />
          {/* 问题：如果列表重新排序，输入框的值会错乱 */}
        </li>
      ))}
    </ul>
  );
}

// 用户操作：
// 1. 在第一个输入框输入 "test"
// 2. 列表重新排序
// 3. "test" 会出现在错误的输入框中
```

**解决方案**：

```jsx
// ✅ 正确：使用唯一且稳定的 key
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          <input placeholder={user.name} />
          {/* key 稳定，输入框状态不会错乱 */}
        </li>
      ))}
    </ul>
  );
}
```

### 4.5 key 的最佳实践

**规则 1：使用唯一且稳定的标识符**

```jsx
// ✅ 好：使用唯一 ID
{items.map(item => (
  <Item key={item.id} item={item} />
))}

// ✅ 好：使用组合键（如果没有唯一 ID）
{items.map((item, index) => (
  <Item key={`${item.category}-${index}`} item={item} />
))}

// ❌ 差：使用 index
{items.map((item, index) => (
  <Item key={index} item={item} />
))}

// ❌ 差：使用随机数
{items.map(item => (
  <Item key={Math.random()} item={item} />
))}
```

**规则 2：key 应该在列表的上下文中唯一**

```jsx
// ✅ 好：在列表内唯一
function App() {
  return (
    <div>
      <ul>
        {users.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
      <ul>
        {posts.map(post => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}

// key 只需要在同一个列表内唯一
// users 列表和 posts 列表可以使用相同的 key 值
```

**规则 3：不要将 key 作为 props**

```jsx
// ❌ 错误：key 不会传递给组件
function Item({ key, item }) {  // key 是 undefined
  return <div>{item.name}</div>;
}

// ✅ 正确：使用其他 prop 名
function Item({ itemId, item }) {
  return <div>{item.name}</div>;
}

{items.map(item => (
  <Item key={item.id} itemId={item.id} item={item} />
))}
```

---

## 📝 本节要点总结

### 传统 Diff 算法的复杂度问题

- **完全比较**：O(n³) 复杂度，无法满足性能要求
- **React 优化**：通过启发式算法降低到 O(n)

### React Diff 的三个假设

1. **不同类型产生不同树**：类型不同时，销毁旧树，构建新树
2. **key 标识稳定元素**：通过 key 识别可以复用的节点
3. **相同类型复用实例**：类型相同时，复用组件实例，只更新 props

### 同层比较策略

- **只比较同层节点**：降低复杂度，提高性能
- **局限性**：无法识别跨层移动，需要 key 优化

### key 的作用原理

- **核心作用**：帮助 React 识别相同、新增、删除的元素
- **最佳实践**：使用唯一且稳定的标识符，不要使用 index
- **常见错误**：使用 index 作为 key 会导致状态错乱和性能问题

---

## 🔗 相关资源

- [React 官方文档 - 列表与 key](https://react.dev/learn/rendering-lists)
- [React 源码 - reconcileChildren](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactChildFiber.js)
- [React Diff 算法详解](https://react.iamkasong.com/diff/prepare.html)

