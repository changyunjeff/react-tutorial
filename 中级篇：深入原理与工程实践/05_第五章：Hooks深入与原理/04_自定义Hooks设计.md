# 自定义 Hooks 设计

> 掌握自定义 Hooks 的设计原则、常用实现模式和测试策略

---

## 📚 本节目录

1. [抽象逻辑的最佳实践](#1-抽象逻辑的最佳实践)
2. [常用自定义 Hooks 实现](#2-常用自定义-hooks-实现)
3. [自定义 Hooks 的测试策略](#3-自定义-hooks-的测试策略)

---

## 1. 抽象逻辑的最佳实践

### 1.1 什么是自定义 Hooks？

自定义 Hooks 是一个以 `use` 开头的 JavaScript 函数，可以调用其他 Hooks。

```jsx
// 自定义 Hook
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  
  const increment = () => setCount(c => c + 1);
  const decrement = () => setCount(c => c - 1);
  const reset = () => setCount(initialValue);
  
  return { count, increment, decrement, reset };
}

// 使用
function Component() {
  const { count, increment, decrement, reset } = useCounter(10);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

### 1.2 设计原则

#### 原则 1：单一职责

```jsx
// ❌ 不好：职责过多
function useUserData() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const [theme, setTheme] = useState('light');  // 不相关
  
  // ...
}

// ✅ 好：单一职责
function useUserData() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  // ...
}

function useTheme() {
  const [theme, setTheme] = useState('light');
  // ...
}
```

#### 原则 2：可复用性

```jsx
// ❌ 不好：硬编码，不可复用
function useUserData() {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch('/api/user/123').then(setUser);  // 硬编码 ID
  }, []);
  
  return user;
}

// ✅ 好：参数化，可复用
function useUserData(userId) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    if (!userId) return;
    fetch(`/api/user/${userId}`).then(setUser);
  }, [userId]);
  
  return user;
}
```

#### 原则 3：返回稳定的引用

```jsx
// ❌ 不好：每次渲染返回新对象
function useCounter() {
  const [count, setCount] = useState(0);
  
  return {
    count,
    increment: () => setCount(c => c + 1)  // 新函数
  };
}

// ✅ 好：使用 useCallback 稳定引用
function useCounter() {
  const [count, setCount] = useState(0);
  
  const increment = useCallback(() => {
    setCount(c => c + 1);
  }, []);
  
  return { count, increment };
}
```

#### 原则 4：清晰的 API

```jsx
// ❌ 不好：API 不清晰
function useData() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  
  return [data, loading, error, setData, setLoading, setError];  // 太多返回值
}

// ✅ 好：清晰的 API
function useData() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  
  return {
    data,
    loading,
    error,
    refetch: () => { /* ... */ }
  };
}
```

### 1.3 命名规范

```jsx
// ✅ 正确：以 use 开头
function useCounter() {}
function useUserData() {}
function useLocalStorage() {}

// ❌ 错误：不以 use 开头
function getCounter() {}  // 不是 Hook
function userData() {}    // 不是 Hook

// ✅ 正确：描述性命名
function useDebounce() {}      // 清楚表达功能
function useWindowSize() {}    // 清楚表达功能

// ❌ 错误：命名不清晰
function useData() {}          // 太泛泛
function useHook() {}          // 无意义
```

### 1.4 参数设计

```jsx
// ✅ 好：合理的默认值
function useCounter(initialValue = 0) {
  // ...
}

// ✅ 好：配置对象（参数多时）
function useFetch(url, options = {}) {
  const {
    method = 'GET',
    headers = {},
    onSuccess,
    onError
  } = options;
  // ...
}

// ✅ 好：可选参数
function useLocalStorage(key, initialValue) {
  // ...
}
```

### 1.5 返回值设计

```jsx
// ✅ 好：对象形式（推荐，可扩展）
function useCounter() {
  return {
    count,
    increment,
    decrement,
    reset
  };
}

// ✅ 好：数组形式（类似 useState）
function useToggle(initialValue = false) {
  return [value, toggle];
}

// ✅ 好：单一值
function useWindowSize() {
  return { width, height };
}
```

---

## 2. 常用自定义 Hooks 实现

### 2.1 useToggle

```jsx
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  
  const toggle = useCallback(() => {
    setValue(v => !v);
  }, []);
  
  const setTrue = useCallback(() => {
    setValue(true);
  }, []);
  
  const setFalse = useCallback(() => {
    setValue(false);
  }, []);
  
  return [value, { toggle, setTrue, setFalse }];
}

// 使用
function Component() {
  const [isOpen, { toggle, setTrue, setFalse }] = useToggle();
  
  return (
    <>
      <button onClick={toggle}>切换</button>
      <button onClick={setTrue}>打开</button>
      <button onClick={setFalse}>关闭</button>
    </>
  );
}
```

### 2.2 useDebounce

```jsx
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);
    
    return () => clearTimeout(timer);
  }, [value, delay]);
  
  return debouncedValue;
}

// 使用
function SearchComponent() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);
  
  useEffect(() => {
    if (debouncedQuery) {
      // 执行搜索
      searchAPI(debouncedQuery);
    }
  }, [debouncedQuery]);
  
  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

### 2.3 useThrottle

```jsx
function useThrottle<T>(value: T, delay: number): T {
  const [throttledValue, setThrottledValue] = useState(value);
  const lastRan = useRef(Date.now());
  
  useEffect(() => {
    const handler = setTimeout(() => {
      if (Date.now() - lastRan.current >= delay) {
        setThrottledValue(value);
        lastRan.current = Date.now();
      }
    }, delay - (Date.now() - lastRan.current));
    
    return () => clearTimeout(handler);
  }, [value, delay]);
  
  return throttledValue;
}
```

### 2.4 usePrevious

```jsx
function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T>();
  
  useEffect(() => {
    ref.current = value;
  }, [value]);
  
  return ref.current;
}

// 使用
function Component() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);
  
  return (
    <div>
      当前: {count}, 之前: {prevCount}
    </div>
  );
}
```

### 2.5 useLocalStorage

```jsx
function useLocalStorage<T>(key: string, initialValue: T) {
  // 读取初始值
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(error);
      return initialValue;
    }
  });
  
  // 设置值
  const setValue = useCallback((value: T | ((val: T) => T)) => {
    try {
      const valueToStore = value instanceof Function ? value(storedValue) : value;
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.error(error);
    }
  }, [key, storedValue]);
  
  return [storedValue, setValue] as const;
}

// 使用
function Component() {
  const [name, setName] = useLocalStorage('name', '');
  
  return (
    <input
      value={name}
      onChange={e => setName(e.target.value)}
    />
  );
}
```

### 2.6 useFetch

```jsx
interface UseFetchOptions {
  method?: string;
  headers?: Record<string, string>;
  body?: any;
  onSuccess?: (data: any) => void;
  onError?: (error: Error) => void;
}

function useFetch<T>(url: string, options: UseFetchOptions = {}) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);
  
  const fetchData = useCallback(async () => {
    setLoading(true);
    setError(null);
    
    try {
      const response = await fetch(url, {
        method: options.method || 'GET',
        headers: options.headers || {},
        body: options.body ? JSON.stringify(options.body) : undefined
      });
      
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      
      const result = await response.json();
      setData(result);
      options.onSuccess?.(result);
    } catch (err) {
      const error = err instanceof Error ? err : new Error('Unknown error');
      setError(error);
      options.onError?.(error);
    } finally {
      setLoading(false);
    }
  }, [url, options.method, JSON.stringify(options.headers), JSON.stringify(options.body)]);
  
  useEffect(() => {
    fetchData();
  }, [fetchData]);
  
  const refetch = useCallback(() => {
    fetchData();
  }, [fetchData]);
  
  return { data, loading, error, refetch };
}

// 使用
function Component() {
  const { data, loading, error, refetch } = useFetch('/api/users');
  
  if (loading) return <div>加载中...</div>;
  if (error) return <div>错误: {error.message}</div>;
  
  return (
    <div>
      <button onClick={refetch}>刷新</button>
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </div>
  );
}
```

### 2.7 useWindowSize

```jsx
function useWindowSize() {
  const [windowSize, setWindowSize] = useState({
    width: typeof window !== 'undefined' ? window.innerWidth : 0,
    height: typeof window !== 'undefined' ? window.innerHeight : 0
  });
  
  useEffect(() => {
    function handleResize() {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight
      });
    }
    
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  
  return windowSize;
}

// 使用
function Component() {
  const { width, height } = useWindowSize();
  
  return (
    <div>
      窗口大小: {width} x {height}
    </div>
  );
}
```

### 2.8 useClickOutside

```jsx
function useClickOutside(ref: RefObject<HTMLElement>, handler: () => void) {
  useEffect(() => {
    function handleClickOutside(event: MouseEvent) {
      if (ref.current && !ref.current.contains(event.target as Node)) {
        handler();
      }
    }
    
    document.addEventListener('mousedown', handleClickOutside);
    return () => document.removeEventListener('mousedown', handleClickOutside);
  }, [ref, handler]);
}

// 使用
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  const dropdownRef = useRef<HTMLDivElement>(null);
  
  useClickOutside(dropdownRef, () => setIsOpen(false));
  
  return (
    <div ref={dropdownRef}>
      <button onClick={() => setIsOpen(!isOpen)}>打开</button>
      {isOpen && <div>下拉内容</div>}
    </div>
  );
}
```

### 2.9 useAsync

```jsx
function useAsync<T>(asyncFunction: () => Promise<T>, immediate = true) {
  const [status, setStatus] = useState<'idle' | 'pending' | 'success' | 'error'>('idle');
  const [value, setValue] = useState<T | null>(null);
  const [error, setError] = useState<Error | null>(null);
  
  const execute = useCallback(async () => {
    setStatus('pending');
    setValue(null);
    setError(null);
    
    try {
      const response = await asyncFunction();
      setValue(response);
      setStatus('success');
    } catch (err) {
      const error = err instanceof Error ? err : new Error('Unknown error');
      setError(error);
      setStatus('error');
    }
  }, [asyncFunction]);
  
  useEffect(() => {
    if (immediate) {
      execute();
    }
  }, [execute, immediate]);
  
  return { execute, status, value, error };
}

// 使用
function Component() {
  const { execute, status, value, error } = useAsync(
    () => fetch('/api/data').then(res => res.json())
  );
  
  if (status === 'pending') return <div>加载中...</div>;
  if (status === 'error') return <div>错误: {error?.message}</div>;
  if (status === 'success') return <div>{JSON.stringify(value)}</div>;
  
  return <button onClick={execute}>执行</button>;
}
```

### 2.10 useInterval

```jsx
function useInterval(callback: () => void, delay: number | null) {
  const savedCallback = useRef<() => void>();
  
  // 保存最新的回调
  useEffect(() => {
    savedCallback.current = callback;
  }, [callback]);
  
  useEffect(() => {
    function tick() {
      savedCallback.current?.();
    }
    
    if (delay !== null) {
      const id = setInterval(tick, delay);
      return () => clearInterval(id);
    }
  }, [delay]);
}

// 使用
function Timer() {
  const [count, setCount] = useState(0);
  
  useInterval(() => {
    setCount(c => c + 1);
  }, 1000);
  
  return <div>Count: {count}</div>;
}
```

---

## 3. 自定义 Hooks 的测试策略

### 3.1 测试工具

```bash
# 安装测试工具
npm install --save-dev @testing-library/react @testing-library/react-hooks
```

### 3.2 使用 renderHook 测试

```jsx
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('应该初始化计数为 0', () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });
  
  it('应该增加计数', () => {
    const { result } = renderHook(() => useCounter());
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });
  
  it('应该接受初始值', () => {
    const { result } = renderHook(() => useCounter(10));
    expect(result.current.count).toBe(10);
  });
});
```

### 3.3 测试异步 Hooks

```jsx
import { renderHook, waitFor } from '@testing-library/react';
import { useFetch } from './useFetch';

describe('useFetch', () => {
  it('应该加载数据', async () => {
    global.fetch = jest.fn(() =>
      Promise.resolve({
        ok: true,
        json: () => Promise.resolve({ data: 'test' })
      })
    );
    
    const { result } = renderHook(() => useFetch('/api/data'));
    
    expect(result.current.loading).toBe(true);
    
    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });
    
    expect(result.current.data).toEqual({ data: 'test' });
  });
  
  it('应该处理错误', async () => {
    global.fetch = jest.fn(() =>
      Promise.reject(new Error('Network error'))
    );
    
    const { result } = renderHook(() => useFetch('/api/data'));
    
    await waitFor(() => {
      expect(result.current.error).toBeTruthy();
    });
    
    expect(result.current.error?.message).toBe('Network error');
  });
});
```

### 3.4 测试依赖变化

```jsx
import { renderHook } from '@testing-library/react';
import { useDebounce } from './useDebounce';

describe('useDebounce', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });
  
  afterEach(() => {
    jest.useRealTimers();
  });
  
  it('应该延迟更新值', () => {
    const { result, rerender } = renderHook(
      ({ value, delay }) => useDebounce(value, delay),
      { initialProps: { value: 'hello', delay: 500 } }
    );
    
    expect(result.current).toBe('hello');
    
    rerender({ value: 'world', delay: 500 });
    
    // 立即检查，应该还是旧值
    expect(result.current).toBe('hello');
    
    // 快进时间
    act(() => {
      jest.advanceTimersByTime(500);
    });
    
    // 现在应该是新值
    expect(result.current).toBe('world');
  });
});
```

### 3.5 测试清理函数

```jsx
import { renderHook } from '@testing-library/react';
import { useInterval } from './useInterval';

describe('useInterval', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });
  
  afterEach(() => {
    jest.useRealTimers();
  });
  
  it('应该清理定时器', () => {
    const callback = jest.fn();
    const { unmount } = renderHook(() => useInterval(callback, 1000));
    
    act(() => {
      jest.advanceTimersByTime(1000);
    });
    
    expect(callback).toHaveBeenCalledTimes(1);
    
    unmount();
    
    act(() => {
      jest.advanceTimersByTime(1000);
    });
    
    // 卸载后不应该再调用
    expect(callback).toHaveBeenCalledTimes(1);
  });
});
```

### 3.6 测试最佳实践

1. **测试行为，不测试实现**：测试 Hook 的输出和行为，而不是内部实现
2. **使用 act**：所有状态更新都应该包裹在 `act` 中
3. **清理副作用**：确保测试后清理所有副作用
4. **模拟依赖**：使用 jest.mock 模拟外部依赖
5. **测试边界情况**：测试错误情况、空值、边界值等

---

## 📝 本节要点总结

### 设计原则

- **单一职责**：每个 Hook 只做一件事
- **可复用性**：参数化，避免硬编码
- **稳定引用**：使用 useCallback/useMemo 稳定返回值
- **清晰 API**：命名清晰，返回值结构合理

### 常用 Hooks

- **useToggle**：布尔值切换
- **useDebounce/useThrottle**：防抖和节流
- **usePrevious**：获取前一次值
- **useLocalStorage**：本地存储
- **useFetch**：数据获取
- **useWindowSize**：窗口尺寸
- **useClickOutside**：点击外部
- **useAsync**：异步操作
- **useInterval**：定时器

### 测试策略

- 使用 `@testing-library/react-hooks`
- 测试行为而非实现
- 使用 `act` 包裹状态更新
- 测试异步操作和清理函数

---

## 🔗 相关资源

- [React 官方文档 - 自定义 Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [Testing Library - renderHook](https://testing-library.com/docs/react-testing-library/api/#renderhook)
- [Awesome React Hooks](https://github.com/rehooks/awesome-react-hooks)

