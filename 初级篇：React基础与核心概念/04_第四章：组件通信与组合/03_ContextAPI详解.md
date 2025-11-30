# Context API 详解

> 深入理解 React Context API 的原理、使用方法和性能优化策略

---

## 📚 本节目录

1. [Context 基础](#1-context-基础)
2. [Context 的工作原理](#2-context-的工作原理)
3. [Context 的使用方法](#3-context-的使用方法)
4. [Context 性能优化](#4-context-性能优化)
5. [多 Context 组合使用](#5-多-context-组合使用)
6. [Context 最佳实践](#6-context-最佳实践)

---

## 1. Context 基础

### 1.1 什么是 Context？

**Context** 提供了一种在组件树中传递数据的方法，无需通过 props 逐层传递。

### 1.2 为什么需要 Context？

#### Prop Drilling 问题

```jsx
// ❌ Prop Drilling：需要经过多层传递
function App() {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState({ name: 'Alice' });
  
  return (
    <Layout theme={theme} user={user}>
      <Sidebar theme={theme} user={user} />
      <Main theme={theme} user={user} />
    </Layout>
  );
}

function Main({ theme, user }) {
  return (
    <div>
      <Header theme={theme} user={user} />
      <Content theme={theme} />
    </div>
  );
}

function Header({ theme, user }) {
  return (
    <header className={theme}>
      <UserInfo user={user} />  {/* 最终使用 */}
    </header>
  );
}
```

#### Context 解决方案

```jsx
// ✅ 使用 Context：直接获取
const ThemeContext = createContext('light');
const UserContext = createContext(null);

function App() {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState({ name: 'Alice' });
  
  return (
    <ThemeContext.Provider value={theme}>
      <UserContext.Provider value={user}>
        <Layout>
          <Sidebar />
          <Main />
        </Layout>
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}

function Header() {
  const theme = useContext(ThemeContext);
  const user = useContext(UserContext);
  
  return (
    <header className={theme}>
      <UserInfo user={user} />
    </header>
  );
}
```

### 1.3 Context 的适用场景

**适合使用 Context**：
- 主题（theme）
- 用户信息（user）
- 语言设置（locale）
- 全局配置

**不适合使用 Context**：
- 频繁变化的数据（会导致大量重渲染）
- 局部状态（应该用 props）
- 需要细粒度控制更新的场景

---

## 2. Context 的工作原理

### 2.1 Context 的数据结构

```jsx
// createContext 创建的对象结构
const MyContext = createContext(defaultValue);

// Context 对象包含：
// {
//   Provider: Component,
//   Consumer: Component,
//   _currentValue: defaultValue,
//   _currentValue2: defaultValue,
//   // ... 其他内部属性
// }
```

### 2.2 Context 值存储机制

```
┌─────────────────────────────────────────────────────────┐
│                  Context 值存储                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  每个 Context 在 Fiber 树中维护一个值栈：                 │
│                                                          │
│  ┌──────────┐                                           │
│  │ Provider │ ──── value ────┐                          │
│  └──────────┘                │                          │
│         │                    │                          │
│         │                    ▼                          │
│    ┌────┴────┐        ┌─────────────┐                 │
│    │  Child  │        │ Context 栈  │                 │
│    └─────────┘        │             │                 │
│         │              │ Provider1   │                 │
│         │              │ Provider2   │                 │
│    ┌────┴────┐        │ ...         │                 │
│    │  Child  │        └─────────────┘                 │
│    └─────────┘                │                        │
│         │                      │                        │
│    useContext() ──────────────┘                        │
│         │                                              │
│   从栈顶读取值                                           │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 2.3 useContext 的工作原理

```jsx
// useContext 的简化实现原理
function useContext(Context) {
  // 1. 获取当前 Fiber 节点
  const fiber = getCurrentFiber();
  
  // 2. 向上遍历 Fiber 树，查找最近的 Provider
  let contextValue = Context._defaultValue;
  let node = fiber;
  
  while (node !== null) {
    // 检查是否是 Provider
    if (node.type === Context.Provider) {
      contextValue = node.memoizedProps.value;
      break;
    }
    node = node.return;  // 向上查找
  }
  
  // 3. 订阅 Context 变化
  subscribeToContext(fiber, Context);
  
  return contextValue;
}
```

### 2.4 Provider 的更新机制

```jsx
// Provider 更新时的流程
function Provider({ value, children }) {
  // 1. 比较新旧 value
  const oldValue = currentContextValue;
  const newValue = value;
  
  // 2. 如果值改变，标记所有消费者需要更新
  if (oldValue !== newValue) {
    // 使用 Object.is 进行浅比较
    if (!Object.is(oldValue, newValue)) {
      // 标记所有订阅的组件需要更新
      markConsumersForUpdate(Context);
    }
  }
  
  // 3. 更新 Context 值
  currentContextValue = newValue;
  
  return children;
}
```

---

## 3. Context 的使用方法

### 3.1 基础用法

```jsx
import { createContext, useContext, useState } from 'react';

// 1. 创建 Context
const ThemeContext = createContext('light');

// 2. 创建 Provider 组件
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3. 使用 useContext Hook
function ThemedButton() {
  const { theme, setTheme } = useContext(ThemeContext);
  
  return (
    <button
      className={theme}
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
    >
      当前主题: {theme}
    </button>
  );
}

// 4. 使用
function App() {
  return (
    <ThemeProvider>
      <ThemedButton />
    </ThemeProvider>
  );
}
```

### 3.2 使用 Consumer（类组件或旧代码）

```jsx
// Consumer 组件（主要用于类组件）
function ThemedButton() {
  return (
    <ThemeContext.Consumer>
      {({ theme, setTheme }) => (
        <button
          className={theme}
          onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
        >
          当前主题: {theme}
        </button>
      )}
    </ThemeContext.Consumer>
  );
}
```

### 3.3 默认值

```jsx
// 创建时设置默认值
const ThemeContext = createContext('light');

// 当组件不在 Provider 内时，使用默认值
function ThemedButton() {
  const theme = useContext(ThemeContext);
  // 如果不在 Provider 内，theme 为 'light'
  
  return <button className={theme}>按钮</button>;
}
```

### 3.4 动态 Context 值

```jsx
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const [count, setCount] = useState(0);
  
  // ❌ 问题：每次渲染创建新对象，导致所有消费者重渲染
  // const value = { theme, setTheme, count, setCount };
  
  // ✅ 解决：使用 useMemo 或 useReducer
  const value = useMemo(
    () => ({ theme, setTheme, count, setCount }),
    [theme, count]
  );
  
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

### 3.5 自定义 Context Hook

```jsx
// 封装自定义 Hook，提供更好的 API
function useTheme() {
  const context = useContext(ThemeContext);
  
  if (context === undefined) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  
  return context;
}

// 使用
function ThemedButton() {
  const { theme, setTheme } = useTheme();  // 更清晰的 API
  // ...
}
```

---

## 4. Context 性能优化

### 4.1 Context 性能问题

Context 的主要性能问题：**Provider 的 value 改变时，所有消费者都会重渲染**。

```jsx
// ❌ 性能问题示例
function App() {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState({ name: 'Alice' });
  const [count, setCount] = useState(0);
  
  // 问题：任何状态改变都会导致所有消费者重渲染
  return (
    <AppContext.Provider value={{ theme, user, count }}>
      <ExpensiveComponent1 />  {/* 只关心 theme */}
      <ExpensiveComponent2 />  {/* 只关心 user */}
      <ExpensiveComponent3 />  {/* 只关心 count */}
    </AppContext.Provider>
  );
}
```

### 4.2 优化策略 1：拆分 Context

```jsx
// ✅ 拆分 Context，按需订阅
const ThemeContext = createContext('light');
const UserContext = createContext(null);
const CountContext = createContext(0);

function App() {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState({ name: 'Alice' });
  const [count, setCount] = useState(0);
  
  return (
    <ThemeContext.Provider value={theme}>
      <UserContext.Provider value={user}>
        <CountContext.Provider value={count}>
          <ExpensiveComponent1 />  {/* 只订阅 ThemeContext */}
          <ExpensiveComponent2 />  {/* 只订阅 UserContext */}
          <ExpensiveComponent3 />  {/* 只订阅 CountContext */}
        </CountContext.Provider>
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}
```

### 4.3 优化策略 2：使用 useMemo

```jsx
// ✅ 使用 useMemo 稳定 value 引用
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState({ name: 'Alice' });
  
  const value = useMemo(
    () => ({ theme, setTheme, user, setUser }),
    [theme, user]  // 只有 theme 或 user 改变时才创建新对象
  );
  
  return (
    <AppContext.Provider value={value}>
      {children}
    </AppContext.Provider>
  );
}
```

### 4.4 优化策略 3：分离状态和更新函数

```jsx
// ✅ 分离只读状态和更新函数
const ThemeStateContext = createContext('light');
const ThemeDispatchContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeStateContext.Provider value={theme}>
      <ThemeDispatchContext.Provider value={setTheme}>
        {children}
      </ThemeDispatchContext.Provider>
    </ThemeStateContext.Provider>
  );
}

// 只订阅状态的组件不会因为更新函数改变而重渲染
function ThemedComponent() {
  const theme = useContext(ThemeStateContext);
  // setTheme 改变不会导致这里重渲染
  return <div className={theme}>内容</div>;
}

// 需要更新的组件
function ThemeToggle() {
  const setTheme = useContext(ThemeDispatchContext);
  return <button onClick={() => setTheme('dark')}>切换</button>;
}
```

### 4.5 优化策略 4：使用 useReducer

```jsx
// ✅ 使用 useReducer 管理复杂状态
const ThemeStateContext = createContext(null);
const ThemeDispatchContext = createContext(null);

function themeReducer(state, action) {
  switch (action.type) {
    case 'SET_THEME':
      return { ...state, theme: action.payload };
    case 'SET_USER':
      return { ...state, user: action.payload };
    default:
      return state;
  }
}

function ThemeProvider({ children }) {
  const [state, dispatch] = useReducer(themeReducer, {
    theme: 'light',
    user: null
  });
  
  // dispatch 函数是稳定的，不会导致重渲染
  return (
    <ThemeStateContext.Provider value={state}>
      <ThemeDispatchContext.Provider value={dispatch}>
        {children}
      </ThemeDispatchContext.Provider>
    </ThemeStateContext.Provider>
  );
}

// 自定义 Hooks
function useThemeState() {
  const context = useContext(ThemeStateContext);
  if (!context) throw new Error('useThemeState must be used within ThemeProvider');
  return context;
}

function useThemeDispatch() {
  const context = useContext(ThemeDispatchContext);
  if (!context) throw new Error('useThemeDispatch must be used within ThemeProvider');
  return context;
}

// 使用
function ThemedComponent() {
  const { theme } = useThemeState();  // 只有 theme 改变时才重渲染
  return <div className={theme}>内容</div>;
}
```

### 4.6 优化策略 5：使用 React.memo

```jsx
// ✅ 使用 React.memo 防止不必要的重渲染
const ExpensiveComponent = React.memo(function ExpensiveComponent({ theme }) {
  // 复杂计算
  return <div className={theme}>昂贵组件</div>;
});

function App() {
  const [theme, setTheme] = useState('light');
  const [count, setCount] = useState(0);
  
  return (
    <ThemeContext.Provider value={theme}>
      <ExpensiveComponent theme={theme} />
      <button onClick={() => setCount(c => c + 1)}>
        Count: {count}  {/* 改变 count 不会导致 ExpensiveComponent 重渲染 */}
      </button>
    </ThemeContext.Provider>
  );
}
```

### 4.7 性能优化对比

```jsx
// ❌ 不优化：所有消费者都重渲染
function BadApp() {
  const [state, setState] = useState({ theme: 'light', count: 0 });
  
  return (
    <AppContext.Provider value={state}>
      <Component1 />  {/* 重渲染 */}
      <Component2 />  {/* 重渲染 */}
      <Component3 />  {/* 重渲染 */}
    </AppContext.Provider>
  );
}

// ✅ 优化后：只有相关组件重渲染
function GoodApp() {
  const [theme, setTheme] = useState('light');
  const [count, setCount] = useState(0);
  
  return (
    <ThemeContext.Provider value={theme}>
      <CountContext.Provider value={count}>
        <Component1 />  {/* 只订阅 theme，theme 改变时才重渲染 */}
        <Component2 />  {/* 只订阅 count，count 改变时才重渲染 */}
        <Component3 />  {/* 不订阅任何 Context，不重渲染 */}
      </CountContext.Provider>
    </ThemeContext.Provider>
  );
}
```

---

## 5. 多 Context 组合使用

### 5.1 嵌套 Provider

```jsx
// 多个 Context 嵌套使用
function App() {
  return (
    <ThemeProvider>
      <UserProvider>
        <LocaleProvider>
          <AppContent />
        </LocaleProvider>
      </UserProvider>
    </ThemeProvider>
  );
}

// 在组件中使用多个 Context
function AppContent() {
  const theme = useContext(ThemeContext);
  const user = useContext(UserContext);
  const locale = useContext(LocaleContext);
  
  return <div>...</div>;
}
```

### 5.2 Provider 组合模式

```jsx
// 组合多个 Provider
function AppProviders({ children }) {
  return (
    <ThemeProvider>
      <UserProvider>
        <LocaleProvider>
          {children}
        </LocaleProvider>
      </UserProvider>
    </ThemeProvider>
  );
}

// 使用
function App() {
  return (
    <AppProviders>
      <AppContent />
    </AppProviders>
  );
}
```

### 5.3 使用 useMemo 优化组合

```jsx
// 使用 useMemo 避免重复创建 Provider
function AppProviders({ children }) {
  const providers = useMemo(
    () => (
      <ThemeProvider>
        <UserProvider>
          <LocaleProvider>
            {children}
          </LocaleProvider>
        </UserProvider>
      </ThemeProvider>
    ),
    [children]
  );
  
  return providers;
}
```

### 5.4 自定义组合 Hook

```jsx
// 创建组合多个 Provider 的 Hook
function useProviders(providers, children) {
  return providers.reduceRight(
    (acc, Provider) => <Provider>{acc}</Provider>,
    children
  );
}

// 使用
function AppProviders({ children }) {
  return useProviders(
    [ThemeProvider, UserProvider, LocaleProvider],
    children
  );
}
```

---

## 6. Context 最佳实践

### 6.1 创建 Context 的最佳实践

```jsx
// ✅ 推荐：创建独立的 Context 文件
// contexts/ThemeContext.js
import { createContext, useContext, useState, useMemo } from 'react';

const ThemeContext = createContext(undefined);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const value = useMemo(
    () => ({ theme, setTheme }),
    [theme]
  );
  
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  
  if (context === undefined) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  
  return context;
}
```

### 6.2 避免的常见错误

```jsx
// ❌ 错误1：在组件内部创建 Context
function App() {
  const ThemeContext = createContext();  // 每次渲染都创建新 Context
  // ...
}

// ✅ 正确：在组件外部创建
const ThemeContext = createContext();

// ❌ 错误2：直接传递对象字面量
<Context.Provider value={{ theme, setTheme }}>  // 每次渲染都是新对象

// ✅ 正确：使用 useMemo
const value = useMemo(() => ({ theme, setTheme }), [theme]);

// ❌ 错误3：不检查 Context 是否存在
function Component() {
  const context = useContext(ThemeContext);  // 可能为 undefined
  return <div>{context.theme}</div>;  // 可能报错
}

// ✅ 正确：检查并抛出错误
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
}
```

### 6.3 Context 与状态管理库的选择

| 场景 | 推荐方案 |
|------|---------|
| 主题、语言等全局配置 | Context |
| 用户信息 | Context |
| 简单的全局状态 | Context + useReducer |
| 复杂的状态管理 | Redux / Zustand |
| 服务端状态 | React Query / SWR |
| 频繁更新的状态 | 状态管理库（避免 Context） |

### 6.4 完整示例：主题切换

```jsx
// contexts/ThemeContext.js
import { createContext, useContext, useState, useEffect, useMemo } from 'react';

const ThemeContext = createContext(undefined);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(() => {
    // 从 localStorage 读取
    return localStorage.getItem('theme') || 'light';
  });
  
  useEffect(() => {
    // 保存到 localStorage
    localStorage.setItem('theme', theme);
    // 应用到 document
    document.documentElement.setAttribute('data-theme', theme);
  }, [theme]);
  
  const value = useMemo(
    () => ({
      theme,
      setTheme,
      toggleTheme: () => setTheme(prev => prev === 'light' ? 'dark' : 'light')
    }),
    [theme]
  );
  
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  
  if (context === undefined) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  
  return context;
}

// 使用
function App() {
  return (
    <ThemeProvider>
      <ThemedApp />
    </ThemeProvider>
  );
}

function ThemedApp() {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <div>
      <button onClick={toggleTheme}>
        当前主题: {theme}
      </button>
    </div>
  );
}
```

---

## 📝 本节要点总结

### Context 基础

- Context 用于跨层级传递数据
- 避免 Prop Drilling 问题
- 适合全局配置，不适合频繁更新的数据

### 工作原理

- Context 值存储在 Fiber 树中
- Provider 更新时，所有消费者都会检查是否需要更新
- 使用 Object.is 进行值比较

### 性能优化

1. **拆分 Context**：按功能拆分，避免不必要的重渲染
2. **使用 useMemo**：稳定 value 引用
3. **分离状态和更新**：使用两个 Context
4. **使用 useReducer**：管理复杂状态
5. **使用 React.memo**：防止子组件不必要的重渲染

### 最佳实践

- 在组件外部创建 Context
- 提供自定义 Hook 封装使用逻辑
- 检查 Context 是否存在
- 合理选择 Context 或状态管理库

---

## 🔗 相关资源

- [React 官方文档 - Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React Context 性能优化](https://kentcdodds.com/blog/how-to-optimize-your-context-value)
- [Context API 源码解析](https://react.iamkasong.com/context/createcontext.html)

