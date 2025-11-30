# 进阶 Hooks

> 深入理解 useReducer、useRef、useImperativeHandle、useId 等进阶 Hooks 的使用场景与实现原理

---

## 📚 本节目录

1. [useReducer 与复杂状态逻辑](#1-usereducer-与复杂状态逻辑)
2. [useRef 的多种用途](#2-useref-的多种用途)
3. [useImperativeHandle 与 forwardRef](#3-useimperativehandle-与-forwardref)
4. [useId（React 18）](#4-useidreact-18)

---

## 1. useReducer 与复杂状态逻辑

### 1.1 useReducer 的基本用法

```jsx
// Reducer 函数
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return { count: 0 };
    default:
      return state;
  }
}

function Component() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  
  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

### 1.2 useReducer vs useState

| 特性 | useState | useReducer |
|------|---------|-----------|
| 适用场景 | 简单状态 | 复杂状态逻辑 |
| 状态更新 | 直接值或函数 | Action 对象 |
| 可预测性 | 较低 | 较高 |
| 测试性 | 较难 | 较易 |
| 代码量 | 少 | 多 |

### 1.3 复杂状态管理示例

```jsx
// 表单状态管理
function formReducer(state, action) {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        fields: {
          ...state.fields,
          [action.field]: action.value
        }
      };
    case 'SET_ERROR':
      return {
        ...state,
        errors: {
          ...state.errors,
          [action.field]: action.error
        }
      };
    case 'RESET':
      return action.initialState;
    case 'VALIDATE':
      return {
        ...state,
        errors: validateForm(state.fields)
      };
    default:
      return state;
  }
}

function Form() {
  const [state, dispatch] = useReducer(formReducer, {
    fields: { name: '', email: '' },
    errors: {},
    isSubmitting: false
  });
  
  const handleChange = (field, value) => {
    dispatch({ type: 'SET_FIELD', field, value });
  };
  
  const handleSubmit = async () => {
    dispatch({ type: 'VALIDATE'});
    if (Object.keys(state.errors).length === 0) {
      // 提交表单
    }
  };
  
  return (
    <form>
      <input
        value={state.fields.name}
        onChange={e => handleChange('name', e.target.value)}
      />
      {state.errors.name && <span>{state.errors.name}</span>}
      {/* ... */}
    </form>
  );
}
```

### 1.4 惰性初始化

```jsx
// 使用函数初始化
function init(initialCount) {
  return { count: initialCount };
}

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return init(action.payload);
    default:
      return state;
  }
}

function Component({ initialCount }) {
  const [state, dispatch] = useReducer(reducer, initialCount, init);
  
  return (
    <>
      Count: {state.count}
      <button onClick={() => dispatch({ type: 'reset', payload: initialCount })}>
        Reset
      </button>
    </>
  );
}
```

### 1.5 useReducer 的源码实现

```typescript
// useReducer 的简化实现
function useReducer<S, A>(
  reducer: (S, A) => S,
  initialState: S,
  init?: (S) => S
): [S, Dispatch<A>] {
  if (isMount) {
    return mountReducer(reducer, initialState, init);
  } else {
    return updateReducer(reducer, initialState, init);
  }
}

function mountReducer<S, A>(
  reducer: (S, A) => S,
  initialState: S,
  init?: (S) => S
): [S, Dispatch<A>] {
  const hook = mountWorkInProgressHook();
  
  let initialStateValue: S;
  if (init !== undefined) {
    initialStateValue = init(initialState);
  } else {
    initialStateValue = initialState;
  }
  
  hook.memoizedState = hook.baseState = initialStateValue;
  
  const queue: UpdateQueue<A> = {
    pending: null,
    dispatch: null,
    lastRenderedReducer: reducer,
    lastRenderedState: initialStateValue,
  };
  
  hook.queue = queue;
  
  const dispatch: Dispatch<A> = dispatchReducerAction.bind(
    null,
    currentlyRenderingFiber,
    queue
  );
  queue.dispatch = dispatch;
  
  return [hook.memoizedState, dispatch];
}

function dispatchReducerAction<S, A>(
  fiber: Fiber,
  queue: UpdateQueue<A>,
  action: A
) {
  const update: Update<A> = {
    action,
    next: null,
  };
  
  const pending = queue.pending;
  if (pending === null) {
    update.next = update;
  } else {
    update.next = pending.next;
    pending.next = update;
  }
  queue.pending = update;
  
  scheduleUpdateOnFiber(fiber);
}
```

### 1.6 useReducer 与 Context 结合

```jsx
// 全局状态管理
const StateContext = createContext();
const DispatchContext = createContext();

function AppProvider({ children }) {
  const [state, dispatch] = useReducer(appReducer, initialState);
  
  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

function useAppState() {
  const context = useContext(StateContext);
  if (!context) throw new Error('useAppState must be used within AppProvider');
  return context;
}

function useAppDispatch() {
  const context = useContext(DispatchContext);
  if (!context) throw new Error('useAppDispatch must be used within AppProvider');
  return context;
}

// 使用
function Component() {
  const state = useAppState();
  const dispatch = useAppDispatch();
  
  return (
    <button onClick={() => dispatch({ type: 'increment' })}>
      Count: {state.count}
    </button>
  );
}
```

---

## 2. useRef 的多种用途

### 2.1 useRef 的基本用法

```jsx
function Component() {
  // 创建 ref
  const inputRef = useRef(null);
  
  const handleClick = () => {
    // 访问 DOM 元素
    inputRef.current.focus();
  };
  
  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>聚焦</button>
    </>
  );
}
```

### 2.2 useRef 的本质

`useRef` 返回一个可变的 ref 对象，其 `.current` 属性在组件的整个生命周期内保持不变。

```typescript
// useRef 的简化实现
function useRef<T>(initialValue: T): RefObject<T> {
  const hook = updateWorkInProgressHook();
  
  if (currentHook === null) {
    // 首次渲染
    const ref = { current: initialValue };
    hook.memoizedState = ref;
    return ref;
  } else {
    // 更新时返回同一个 ref 对象
    return currentHook.memoizedState;
  }
}
```

### 2.3 用途 1：存储可变值（不触发重渲染）

```jsx
function Component() {
  const renderCount = useRef(0);
  
  // 更新 ref 不会触发重渲染
  renderCount.current += 1;
  
  return <div>渲染次数: {renderCount.current}</div>;
}
```

### 2.4 用途 2：保存前一次的值

```jsx
function Component() {
  const [count, setCount] = useState(0);
  const prevCountRef = useRef();
  
  useEffect(() => {
    // 保存前一次的值
    prevCountRef.current = count;
  }, [count]);
  
  return (
    <div>
      当前: {count}, 之前: {prevCountRef.current}
    </div>
  );
}

// 封装为自定义 Hook
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref.current;
}
```

### 2.5 用途 3：解决闭包陷阱

```jsx
function Component() {
  const [count, setCount] = useState(0);
  const countRef = useRef(count);
  
  // 保持 ref 与 state 同步
  useEffect(() => {
    countRef.current = count;
  }, [count]);
  
  useEffect(() => {
    const id = setInterval(() => {
      // 使用 ref 获取最新值
      console.log(countRef.current);
    }, 1000);
    
    return () => clearInterval(id);
  }, []);  // 空依赖，但可以访问最新值
  
  return <div>{count}</div>;
}
```

### 2.6 用途 4：存储定时器 ID

```jsx
function Timer() {
  const timerRef = useRef(null);
  
  const start = () => {
    if (timerRef.current) return;
    
    timerRef.current = setInterval(() => {
      console.log('tick');
    }, 1000);
  };
  
  const stop = () => {
    if (timerRef.current) {
      clearInterval(timerRef.current);
      timerRef.current = null;
    }
  };
  
  useEffect(() => {
    return () => {
      if (timerRef.current) {
        clearInterval(timerRef.current);
      }
    };
  }, []);
  
  return (
    <>
      <button onClick={start}>开始</button>
      <button onClick={stop}>停止</button>
    </>
  );
}
```

### 2.7 用途 5：存储最新的回调函数

```jsx
function Component() {
  const [count, setCount] = useState(0);
  const callbackRef = useRef(() => {});
  
  // 始终指向最新的回调
  callbackRef.current = () => {
    console.log('当前 count:', count);
  };
  
  useEffect(() => {
    const id = setInterval(() => {
      callbackRef.current();  // 总是使用最新的回调
    }, 1000);
    
    return () => clearInterval(id);
  }, []);  // 空依赖，不会重新订阅
  
  return <div>Count: {count}</div>;
}
```

### 2.8 用途 6：实现防抖/节流

```jsx
function useDebounce(callback, delay) {
  const callbackRef = useRef(callback);
  const timerRef = useRef(null);
  
  // 保持最新的回调
  useEffect(() => {
    callbackRef.current = callback;
  }, [callback]);
  
  const debouncedCallback = useCallback((...args) => {
    if (timerRef.current) {
      clearTimeout(timerRef.current);
    }
    
    timerRef.current = setTimeout(() => {
      callbackRef.current(...args);
    }, delay);
  }, [delay]);
  
  useEffect(() => {
    return () => {
      if (timerRef.current) {
        clearTimeout(timerRef.current);
      }
    };
  }, []);
  
  return debouncedCallback;
}
```

### 2.9 useRef vs useState

| 特性 | useRef | useState |
|------|--------|----------|
| 触发重渲染 | 否 | 是 |
| 值变化时机 | 同步 | 异步（批处理） |
| 适用场景 | 存储可变值、DOM 引用 | 触发 UI 更新的状态 |
| 访问方式 | `.current` | 直接访问 |

---

## 3. useImperativeHandle 与 forwardRef

### 3.1 forwardRef 的基本用法

```jsx
// 子组件使用 forwardRef
const Child = forwardRef((props, ref) => {
  return <input ref={ref} />;
});

// 父组件使用 ref
function Parent() {
  const inputRef = useRef(null);
  
  const handleFocus = () => {
    inputRef.current.focus();
  };
  
  return (
    <>
      <Child ref={inputRef} />
      <button onClick={handleFocus}>聚焦</button>
    </>
  );
}
```

### 3.2 useImperativeHandle 的基本用法

```jsx
const Child = forwardRef((props, ref) => {
  const inputRef = useRef(null);
  
  // 自定义暴露给父组件的方法
  useImperativeHandle(ref, () => ({
    focus: () => {
      inputRef.current.focus();
    },
    getValue: () => {
      return inputRef.current.value;
    },
    setValue: (value) => {
      inputRef.current.value = value;
    }
  }));
  
  return <input ref={inputRef} />;
});

// 父组件
function Parent() {
  const childRef = useRef(null);
  
  return (
    <>
      <Child ref={childRef} />
      <button onClick={() => childRef.current.focus()}>聚焦</button>
      <button onClick={() => childRef.current.setValue('Hello')}>设置值</button>
    </>
  );
}
```

### 3.3 useImperativeHandle 的依赖

```jsx
const Child = forwardRef((props, ref) => {
  const [count, setCount] = useState(0);
  const inputRef = useRef(null);
  
  // 依赖 count，count 改变时重新创建暴露的方法
  useImperativeHandle(ref, () => ({
    getCount: () => count,
    focus: () => inputRef.current.focus()
  }), [count]);  // 依赖数组
  
  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
    </>
  );
});
```

### 3.4 实际案例：表单验证

```jsx
const FormInput = forwardRef(({ label, ...props }, ref) => {
  const inputRef = useRef(null);
  const [error, setError] = useState('');
  
  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    validate: () => {
      const value = inputRef.current.value;
      if (!value) {
        setError('不能为空');
        return false;
      }
      setError('');
      return true;
    },
    getValue: () => inputRef.current.value,
    setError: (msg) => setError(msg)
  }));
  
  return (
    <div>
      <label>{label}</label>
      <input ref={inputRef} {...props} />
      {error && <span className="error">{error}</span>}
    </div>
  );
});

// 使用
function Form() {
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  
  const handleSubmit = () => {
    const isNameValid = nameRef.current.validate();
    const isEmailValid = emailRef.current.validate();
    
    if (isNameValid && isEmailValid) {
      const data = {
        name: nameRef.current.getValue(),
        email: emailRef.current.getValue()
      };
      console.log('提交:', data);
    }
  };
  
  return (
    <form>
      <FormInput ref={nameRef} label="姓名" />
      <FormInput ref={emailRef} label="邮箱" type="email" />
      <button type="button" onClick={handleSubmit}>提交</button>
    </form>
  );
}
```

### 3.5 注意事项

```jsx
// ⚠️ 注意：不要过度使用 useImperativeHandle
// 大多数情况下，应该通过 props 和 state 来控制子组件

// ❌ 不推荐：过度使用命令式 API
useImperativeHandle(ref, () => ({
  setTitle: (title) => {},
  setContent: (content) => {},
  setVisible: (visible) => {},
  // ... 很多方法
}));

// ✅ 推荐：使用 props 控制
function Child({ title, content, visible }) {
  // ...
}
```

---

## 4. useId（React 18）

### 4.1 useId 的基本用法

```jsx
function Component() {
  const id = useId();
  
  return (
    <>
      <label htmlFor={id}>姓名</label>
      <input id={id} />
    </>
  );
}
```

### 4.2 为什么需要 useId？

在 React 18 之前，生成唯一 ID 的方式存在问题：

```jsx
// ❌ 问题1：服务端渲染和客户端不匹配
let idCounter = 0;
function generateId() {
  return `id-${idCounter++}`;
}

// 服务端：id-0, id-1, id-2
// 客户端：id-0, id-1, id-2（可能不匹配）

// ❌ 问题2：多个实例冲突
function Component() {
  const id = `input-${Math.random()}`;  // 可能重复
  return <input id={id} />;
}

// ✅ 解决：使用 useId
function Component() {
  const id = useId();  // 服务端和客户端一致，且唯一
  return <input id={id} />;
}
```

### 4.3 useId 的特性

1. **服务端和客户端一致**：SSR 时生成的 ID 在客户端 hydration 时保持一致
2. **全局唯一**：在整个应用中唯一
3. **稳定**：组件重新渲染时 ID 不变

### 4.4 实际应用场景

```jsx
// 场景1：表单标签关联
function FormField({ label, ...props }) {
  const id = useId();
  
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} {...props} />
    </div>
  );
}

// 场景2：多个相关元素
function CheckboxGroup({ options }) {
  const groupId = useId();
  
  return (
    <div role="group" aria-labelledby={groupId}>
      <div id={groupId}>选择选项</div>
      {options.map((option, index) => {
        const optionId = useId();
        return (
          <div key={index}>
            <input type="checkbox" id={optionId} />
            <label htmlFor={optionId}>{option}</label>
          </div>
        );
      })}
    </div>
  );
}

// 场景3：生成多个 ID
function Component() {
  const id = useId();
  const passwordId = `${id}-password`;
  const confirmId = `${id}-confirm`;
  
  return (
    <>
      <input id={passwordId} type="password" />
      <input id={confirmId} type="password" />
    </>
  );
}
```

### 4.5 useId 的实现原理

```typescript
// useId 的简化实现
function useId(): string {
  const hook = updateWorkInProgressHook();
  
  if (currentHook === null) {
    // 首次渲染，生成 ID
    const id = generateUniqueId();
    hook.memoizedState = id;
    return id;
  } else {
    // 更新时返回相同的 ID
    return currentHook.memoizedState;
  }
}

// ID 生成策略（简化）
function generateUniqueId(): string {
  // React 18 使用特殊的算法生成 ID
  // 确保服务端和客户端一致
  // 格式类似：:r1:, :r2: 等
  return `:${getNextId()}:`;
}
```

### 4.6 注意事项

```jsx
// ⚠️ 注意：useId 不能用于 key
function Component({ items }) {
  const id = useId();
  
  // ❌ 错误：不能用作 key
  return items.map(item => (
    <div key={id}>{item}</div>  // 所有项都是相同的 key！
  ));
  
  // ✅ 正确：使用 item.id 或其他唯一标识
  return items.map(item => (
    <div key={item.id}>{item}</div>
  ));
}

// ⚠️ 注意：useId 生成的 ID 包含特殊字符
function Component() {
  const id = useId();  // 例如：:r1:
  
  // 如果需要作为 CSS 选择器，需要转义
  const cssId = id.replace(/:/g, '\\:');
  
  return <div id={id} className={cssId}>内容</div>;
}
```

---

## 📝 本节要点总结

### useReducer

- **适用场景**：复杂状态逻辑、需要可预测的状态更新
- **优势**：易于测试、逻辑清晰、可配合 Context 使用
- **实现**：类似 useState，但使用 reducer 函数处理更新

### useRef

- **本质**：返回可变对象，`.current` 属性在生命周期内保持不变
- **用途**：DOM 引用、存储可变值、解决闭包陷阱、存储定时器 ID
- **特点**：更新不触发重渲染、同步更新

### useImperativeHandle

- **用途**：自定义暴露给父组件的方法
- **配合**：必须与 forwardRef 一起使用
- **注意**：不要过度使用，优先使用 props 和 state

### useId

- **特性**：服务端和客户端一致、全局唯一、稳定
- **用途**：表单标签关联、无障碍访问、生成唯一 ID
- **注意**：不能用作 key、ID 包含特殊字符

---

## 🔗 相关资源

- [React 官方文档 - useReducer](https://react.dev/reference/react/useReducer)
- [React 官方文档 - useRef](https://react.dev/reference/react/useRef)
- [React 官方文档 - useId](https://react.dev/reference/react/useId)

