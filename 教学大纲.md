# React 技能培训手册 - 教学大纲

> 面向 MIT / 清华大学博士研究生的专业技能培训课程
> 
> 目标：系统掌握 React 核心原理、工程实践与性能优化，具备独立设计复杂前端架构的能力

---

## 📚 课程总览

| 阶段 | 主题 | 课时 | 目标 |
|------|------|------|------|
| 初级 | React 基础与核心概念 | 16h | 掌握 React 开发范式与基本应用 |
| 中级 | 深入原理与工程实践 | 24h | 理解底层机制，具备工程化能力 |
| 高级 | 源码剖析与架构设计 | 20h | 深入源码，掌握复杂系统设计 |

---

## 🟢 初级篇：React 基础与核心概念

### 第一章：React 哲学与开发范式

#### 1.1 React 设计哲学
- 声明式编程 vs 命令式编程
- 组件化思想的演进历程
- 单向数据流的设计理念
- 函数式编程在 React 中的体现

#### 1.2 现代前端开发环境搭建
- Node.js 与包管理器（npm/yarn/pnpm）
- Vite vs Create React App vs Next.js
- TypeScript 集成与配置
- ESLint + Prettier 代码规范

#### 1.3 JSX 深入理解
- JSX 的本质：`React.createElement` 的语法糖
- Babel 转译过程分析
- JSX 与虚拟 DOM 的关系
- 条件渲染与列表渲染的最佳实践

```jsx
// JSX 转译示例
const element = <h1 className="title">Hello</h1>;
// 等价于
const element = React.createElement('h1', { className: 'title' }, 'Hello');
```

**🎯 面试高频题**
- JSX 和 HTML 的区别是什么？
- 为什么 JSX 中的属性要用 camelCase？
- key 的作用是什么？为什么不推荐用 index 作为 key？

---

### 第二章：组件基础与数据流

#### 2.1 函数组件与类组件
- 函数组件的定义与演进
- 类组件的生命周期方法
- 两种组件的对比与选择策略
- 从类组件迁移到函数组件的实践

#### 2.2 Props 深入
- Props 的单向数据流
- Props 类型检查（PropTypes vs TypeScript）
- children props 的高级用法
- 默认 props 与必需 props

#### 2.3 State 状态管理基础
- useState 的使用与原理初探
- 状态更新的异步性与批处理
- 不可变数据的重要性
- 状态提升（Lifting State Up）

```jsx
// 状态批处理示例
function Counter() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => {
    // React 18 自动批处理
    setCount(c => c + 1);
    setCount(c => c + 1);
    setCount(c => c + 1);
    // 最终 count 只增加 3
  };
}
```

**🎯 面试高频题**
- setState 是同步还是异步的？
- 为什么不能直接修改 state？
- 如何在 setState 后立即获取最新的 state？

---

### 第三章：事件处理与表单

#### 3.1 React 事件系统
- 合成事件（SyntheticEvent）机制
- 事件委托与事件池
- 原生事件与合成事件的交互
- 事件冒泡与阻止默认行为

#### 3.2 受控组件与非受控组件
- 受控组件的实现模式
- useRef 与非受控组件
- 表单验证策略
- 第三方表单库（React Hook Form, Formik）

#### 3.3 实战：复杂表单设计
- 动态表单生成
- 表单联动逻辑
- 异步校验与防抖处理

**🎯 面试高频题**
- React 的事件和原生事件有什么区别？
- 什么是事件委托？React 是如何实现的？
- 受控组件和非受控组件的区别与使用场景？

---

### 第四章：组件通信与组合

#### 4.1 组件通信模式
- 父子组件通信
- 兄弟组件通信
- 跨层级组件通信（Context API）
- 发布订阅模式

#### 4.2 组件组合模式
- 组合 vs 继承
- Render Props 模式
- 高阶组件（HOC）基础
- Compound Components 模式

#### 4.3 Context API 详解
- createContext 与 Provider/Consumer
- useContext Hook
- Context 性能优化策略
- 多 Context 组合使用

```jsx
// Compound Components 示例
<Select value={value} onChange={onChange}>
  <Select.Option value="1">选项一</Select.Option>
  <Select.Option value="2">选项二</Select.Option>
  <Select.Trigger>请选择</Select.Trigger>
</Select>
```

**🎯 面试高频题**
- React 组件间通信有哪些方式？
- Context 的使用场景和注意事项？
- 如何避免 Context 导致的不必要渲染？

---

## 🟡 中级篇：深入原理与工程实践

### 第五章：Hooks 深入与原理

#### 5.1 Hooks 核心原理
- Hooks 的调用规则与原因
- Fiber 架构中 Hooks 的存储机制
- 链表结构与调用顺序的关系
- 闭包陷阱的本质与解决方案

#### 5.2 核心 Hooks 详解
- useState 源码级理解
- useEffect 的执行时机与清理机制
- useLayoutEffect vs useEffect
- useMemo 与 useCallback 的正确使用

#### 5.3 进阶 Hooks
- useReducer 与复杂状态逻辑
- useRef 的多种用途
- useImperativeHandle 与 forwardRef
- useId（React 18）

#### 5.4 自定义 Hooks 设计
- 抽象逻辑的最佳实践
- 常用自定义 Hooks 实现
- 自定义 Hooks 的测试策略

```jsx
// useEffect 依赖陷阱示例
function Timer() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    const id = setInterval(() => {
      // ❌ 闭包陷阱：count 永远是 0
      setCount(count + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []); // 空依赖数组
  
  // ✅ 正确做法：使用函数式更新
  useEffect(() => {
    const id = setInterval(() => {
      setCount(c => c + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);
}
```

**🎯 面试高频题**
- 为什么 Hooks 不能在条件语句中使用？
- useEffect 和 useLayoutEffect 的区别？
- useMemo 和 useCallback 的使用场景？什么时候不需要用？
- 如何解决 useEffect 中的闭包陷阱？

---

### 第六章：虚拟 DOM 与 Diff 算法

#### 6.1 虚拟 DOM 原理
- 虚拟 DOM 的数据结构
- 为什么需要虚拟 DOM
- 虚拟 DOM 的优缺点分析
- 与直接操作 DOM 的性能对比

#### 6.2 Diff 算法详解
- 传统 Diff 算法的复杂度问题
- React Diff 的三个假设
- 同层比较策略
- key 在 Diff 中的作用原理

#### 6.3 Reconciliation 调和过程
- 元素类型相同的处理
- 元素类型不同的处理
- 列表 Diff 的具体实现
- Diff 优化策略

```
// Diff 算法示意
旧树:  A - B - C - D
新树:  A - C - B - E

1. A 类型相同，复用
2. B vs C，类型相同但位置不同
3. 通过 key 识别移动操作
4. D 被删除，E 被创建
```

**🎯 面试高频题**
- 虚拟 DOM 一定比真实 DOM 快吗？
- React Diff 算法的时间复杂度是多少？为什么？
- 为什么 React 采用同层比较策略？

---

### 第七章：Fiber 架构

#### 7.1 Fiber 架构的诞生背景
- Stack Reconciler 的问题
- 浏览器渲染机制与卡顿原因
- 时间切片的必要性
- Concurrent Mode 的设计目标

#### 7.2 Fiber 数据结构
- Fiber 节点的关键属性
- Fiber 树的双缓冲机制
- WorkInProgress 树与 Current 树
- 副作用链表（Effect List）

#### 7.3 Fiber 工作原理
- 任务调度与优先级
- Render 阶段（可中断）
- Commit 阶段（不可中断）
- Lane 模型与优先级调度

```typescript
// Fiber 节点简化结构
interface FiberNode {
  tag: WorkTag;           // 组件类型
  key: string | null;     // diff 用的 key
  type: any;              // 元素类型
  stateNode: any;         // DOM 节点或组件实例
  
  return: FiberNode | null;    // 父节点
  child: FiberNode | null;     // 第一个子节点
  sibling: FiberNode | null;   // 兄弟节点
  
  pendingProps: any;      // 新 props
  memoizedProps: any;     // 旧 props
  memoizedState: any;     // 状态
  
  flags: Flags;           // 副作用标记
  lanes: Lanes;           // 优先级
}
```

**🎯 面试高频题**
- 什么是 Fiber？为什么需要 Fiber？
- React 16 之前和之后的架构有什么区别？
- Fiber 是如何实现可中断渲染的？

---

### 第八章：状态管理进阶

#### 8.1 状态管理方案对比
- React 内置状态管理的边界
- Redux 设计理念与适用场景
- MobX 响应式方案
- Zustand / Jotai / Recoil 现代方案
- 选型决策框架

#### 8.2 Redux 深入
- Redux 三大原则
- 中间件机制原理
- Redux Toolkit 最佳实践
- Redux 与 TypeScript 集成

#### 8.3 原子化状态管理
- Jotai 的设计理念
- 原子依赖与派生状态
- 与 React Suspense 的集成
- 性能优化策略

#### 8.4 服务端状态管理
- TanStack Query（React Query）
- SWR
- 缓存策略与失效机制
- 乐观更新实现

**🎯 面试高频题**
- Redux 的工作流程是什么？
- Redux 中间件的原理是什么？
- 什么时候需要使用状态管理库？

---

### 第九章：性能优化

#### 9.1 渲染优化
- React.memo 的正确使用
- useMemo 与 useCallback 的权衡
- 组件拆分策略
- 状态下沉与状态提升

#### 9.2 避免不必要的渲染
- 渲染触发条件分析
- shouldComponentUpdate 与 PureComponent
- Context 优化技巧
- 使用 React DevTools Profiler

#### 9.3 大数据列表优化
- 虚拟滚动原理与实现
- react-window / react-virtualized
- 无限滚动加载
- 懒加载与预加载策略

#### 9.4 代码分割与懒加载
- React.lazy 与 Suspense
- 路由级代码分割
- 组件级代码分割
- 预加载关键资源

```jsx
// 性能优化示例：避免 Context 导致的全量渲染
const ThemeContext = createContext();
const UserContext = createContext();

// ❌ 不好：单一 Context 包含多个值
const AppContext = createContext({ theme: 'light', user: null });

// ✅ 好：拆分 Context
function App() {
  return (
    <ThemeContext.Provider value={theme}>
      <UserContext.Provider value={user}>
        <Content />
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}
```

**🎯 面试高频题**
- React 有哪些性能优化手段？
- 什么时候使用 useMemo？什么时候不需要？
- 如何优化长列表渲染？

---

### 第十章：路由与导航

#### 10.1 React Router 深入
- 路由匹配原理
- 嵌套路由设计
- 动态路由与参数
- 路由守卫实现

#### 10.2 数据路由（React Router 6.4+）
- loader 与 action
- 数据预加载策略
- 错误边界处理
- Form 组件与导航

#### 10.3 路由状态管理
- 路由参数作为状态
- URL Search Params
- 路由与全局状态同步
- 历史记录管理

---

## 🔴 高级篇：源码剖析与架构设计

### 第十一章：React 源码解读

#### 11.1 源码阅读准备
- 源码目录结构
- 核心包职责划分
- 调试环境搭建
- 关键流程追踪方法

#### 11.2 渲染流程源码分析
- ReactDOM.render / createRoot 入口
- beginWork 与 completeWork
- commitRoot 三个子阶段
- Scheduler 调度器实现

#### 11.3 Hooks 源码实现
- useState 的 mountState 与 updateState
- useEffect 的 pushEffect 与 commitHookEffectList
- Hook 对象的链表结构
- 依赖比较算法

#### 11.4 事件系统源码
- 事件插件机制
- 事件注册与分发
- 合成事件对象池（React 17 前）
- 事件优先级

```typescript
// useState 源码简化
function mountState<S>(initialState: S): [S, Dispatch<SetStateAction<S>>] {
  const hook = mountWorkInProgressHook();
  
  if (typeof initialState === 'function') {
    initialState = initialState();
  }
  
  hook.memoizedState = hook.baseState = initialState;
  
  const queue = {
    pending: null,
    lanes: NoLanes,
    dispatch: null,
    lastRenderedReducer: basicStateReducer,
    lastRenderedState: initialState,
  };
  
  hook.queue = queue;
  
  const dispatch = dispatchSetState.bind(null, currentlyRenderingFiber, queue);
  queue.dispatch = dispatch;
  
  return [hook.memoizedState, dispatch];
}
```

---

### 第十二章：并发特性（React 18+）

#### 12.1 并发模式核心概念
- 什么是并发渲染
- 自动批处理（Automatic Batching）
- Transitions 过渡更新
- Suspense 完整支持

#### 12.2 并发 Hooks
- useTransition 使用与原理
- useDeferredValue 使用与原理
- useSyncExternalStore
- useInsertionEffect

#### 12.3 Suspense 深入
- Suspense 的工作机制
- 数据获取与 Suspense
- Suspense 边界设计
- 流式 SSR 支持

#### 12.4 Server Components（RSC）
- RSC 设计动机
- 服务端组件 vs 客户端组件
- 序列化与传输机制
- Next.js App Router 实践

```jsx
// useTransition 示例
function SearchResults() {
  const [query, setQuery] = useState('');
  const [isPending, startTransition] = useTransition();
  
  const handleChange = (e) => {
    // 紧急更新：输入框响应
    setQuery(e.target.value);
    
    // 非紧急更新：搜索结果
    startTransition(() => {
      setSearchQuery(e.target.value);
    });
  };
  
  return (
    <div>
      <input value={query} onChange={handleChange} />
      {isPending ? <Spinner /> : <Results query={searchQuery} />}
    </div>
  );
}
```

**🎯 面试高频题**
- React 18 有哪些新特性？
- useTransition 和 useDeferredValue 的区别？
- 什么是 Server Components？解决什么问题？

---

### 第十三章：测试策略

#### 13.1 测试金字塔与 React
- 单元测试 / 集成测试 / E2E 测试
- 测试粒度的选择
- Mock 策略
- 测试覆盖率指标

#### 13.2 组件测试
- React Testing Library 理念
- 用户行为驱动的测试
- 异步操作测试
- 自定义 Hooks 测试

#### 13.3 端到端测试
- Playwright / Cypress 选型
- 视觉回归测试
- 性能测试
- CI/CD 集成

---

### 第十四章：工程架构设计

#### 14.1 项目结构设计
- Feature-based 结构
- Domain-driven 结构
- 模块边界划分
- 代码复用策略

#### 14.2 设计模式在 React 中的应用
- 容器/展示组件模式
- 复合组件模式
- 控制反转模式
- 状态机模式（XState）

#### 14.3 微前端架构
- 微前端适用场景
- Module Federation
- qiankun / single-spa
- 通信与状态共享

#### 14.4 设计系统构建
- 组件库架构设计
- Token 系统
- 主题定制方案
- 文档与 Storybook

---

### 第十五章：全栈 React

#### 15.1 Next.js 深入
- Pages Router vs App Router
- 渲染策略（SSR/SSG/ISR）
- API Routes 设计
- 中间件机制

#### 15.2 SSR/SSG 原理
- 服务端渲染流程
- Hydration 过程
- Streaming SSR
- 选择性 Hydration

#### 15.3 部署与运维
- Vercel / AWS / 自建部署
- CDN 与缓存策略
- 监控与告警
- 性能指标（Core Web Vitals）

---

## 📝 实战项目

### 项目一：组件库开发（初级）
- 设计 5-10 个基础组件
- TypeScript 类型定义
- 单元测试覆盖
- Storybook 文档

### 项目二：电商管理后台（中级）
- 路由与权限设计
- 表格与表单复杂场景
- 状态管理实践
- 性能优化实战

### 项目三：实时协作应用（高级）
- WebSocket 集成
- 乐观更新策略
- 冲突解决机制
- 离线支持

### 项目四：React 简易实现（高级）
- 实现 createElement 与 render
- 实现简化版 Fiber 与调度
- 实现 useState 与 useEffect
- 实现简化版 Diff 算法

---

## 📖 参考资源

### 官方资源
- [React 官方文档](https://react.dev)
- [React GitHub 仓库](https://github.com/facebook/react)
- [React RFC](https://github.com/reactjs/rfcs)

### 推荐书籍
- 《React 设计原理》- 卡颂
- 《深入浅出 React 和 Redux》- 程墨

### 源码学习
- [React 源码解析](https://react.iamkasong.com/)
- [React 技术揭秘](https://7kms.github.io/react-illustration-series/)

### 社区资源
- [React Status Newsletter](https://react.statuscode.com/)
- [React 官方博客](https://react.dev/blog)

---

## 📋 学习路线图

```
Week 1-2:   JSX、组件基础、Props/State
Week 3-4:   事件处理、表单、组件通信
Week 5-6:   Hooks 深入、自定义 Hooks
Week 7-8:   虚拟 DOM、Diff 算法、Fiber
Week 9-10:  状态管理、性能优化
Week 11-12: 路由、测试
Week 13-14: 源码阅读、并发特性
Week 15-16: 工程架构、全栈实践
```

---

> 💡 **学习建议**
> 
> 1. **理论与实践结合**：每学完一个章节，立即动手实践
> 2. **源码阅读习惯**：遇到问题先看源码，培养阅读能力
> 3. **输出倒逼输入**：写技术博客、做分享，加深理解
> 4. **关注 React 动态**：订阅官方博客，跟进最新特性

---

*最后更新：2025年11月*

