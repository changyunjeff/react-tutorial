# State 状态管理基础

> State 是 React 组件的"记忆"，使组件能够响应用户交互。本节深入分析 useState 的使用、原理、异步批处理机制及状态管理最佳实践。

---

## 一、useState 的使用与原理

### 1.1 useState 基本用法

```jsx
import { useState } from 'react';

function Counter() {
  // 声明状态：[当前值, 更新函数] = useState(初始值)
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

### 1.2 状态初始化

```jsx
// 1. 直接传值
const [count, setCount] = useState(0);
const [name, setName] = useState('');
const [items, setItems] = useState([]);
const [user, setUser] = useState(null);

// 2. 惰性初始化（用于昂贵的计算）
// ❌ 每次渲染都会执行 computeExpensiveValue
const [value, setValue] = useState(computeExpensiveValue());

// ✅ 只在首次渲染时执行
const [value, setValue] = useState(() => computeExpensiveValue());

// 实际场景：从 localStorage 读取
const [preferences, setPreferences] = useState(() => {
  const saved = localStorage.getItem('preferences');
  return saved ? JSON.parse(saved) : defaultPreferences;
});
```

### 1.3 状态更新的两种方式

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  // 方式一：直接传入新值
  const handleReset = () => {
    setCount(0);
  };
  
  // 方式二：函数式更新（基于前一个值）
  const handleIncrement = () => {
    setCount(prevCount => prevCount + 1);
  };
  
  // ⚠️ 重要区别
  const handleMultipleUpdates = () => {
    // 使用直接值：只增加 1
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    // 因为这三次 setCount 使用的都是同一个 count 值
    
    // 使用函数式更新：增加 3
    setCount(c => c + 1);
    setCount(c => c + 1);
    setCount(c => c + 1);
    // 每次都基于最新值计算
  };
  
  return <button onClick={handleIncrement}>{count}</button>;
}
```

### 1.4 useState 源码原理（简化版）

```javascript
// React 使用链表存储 Hooks
let hooks = [];
let currentHook = 0;

function useState(initialValue) {
  const hookIndex = currentHook;
  
  // 首次渲染：使用初始值
  // 后续渲染：使用已存储的值
  if (hooks[hookIndex] === undefined) {
    hooks[hookIndex] = typeof initialValue === 'function' 
      ? initialValue() 
      : initialValue;
  }
  
  const setState = (newValue) => {
    // 支持函数式更新
    if (typeof newValue === 'function') {
      hooks[hookIndex] = newValue(hooks[hookIndex]);
    } else {
      hooks[hookIndex] = newValue;
    }
    // 触发组件重新渲染
    scheduleRender();
  };
  
  currentHook++;
  return [hooks[hookIndex], setState];
}

// 每次组件渲染前重置索引
function render(Component) {
  currentHook = 0;
  return Component();
}
```

**Hooks 链表结构**：

```
组件首次渲染：
hooks = [0, 'John', [item1, item2]]
          ↑      ↑         ↑
      useState useState useState

组件更新后：
hooks = [1, 'Jane', [item1, item2, item3]]
```

### 1.5 多个 useState

```jsx
function UserForm() {
  // 每个 state 独立管理
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [age, setAge] = useState(0);
  
  // 或使用 useReducer 管理复杂状态
  // 或合并为一个对象（需注意更新方式）
  const [form, setForm] = useState({
    name: '',
    email: '',
    age: 0
  });
  
  // 更新对象中的单个字段
  const updateField = (field, value) => {
    setForm(prev => ({
      ...prev,
      [field]: value
    }));
  };
  
  return (
    <form>
      <input 
        value={form.name}
        onChange={e => updateField('name', e.target.value)}
      />
    </form>
  );
}
```

---

## 二、状态更新的异步性与批处理

### 2.1 状态更新是异步的

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => {
    setCount(1);
    console.log(count);  // 仍然是 0！
    
    // 状态更新被调度，不会立即执行
    // React 会在事件处理完成后批量更新
  };
  
  // 每次渲染有自己的 count 值
  // handleClick 闭包捕获的是这次渲染的 count
}
```

### 2.2 React 18 自动批处理

React 18 之前，只有 React 事件处理函数中的更新会被批处理：

```jsx
// React 17 及之前
function App() {
  const [count, setCount] = useState(0);
  const [flag, setFlag] = useState(false);
  
  const handleClick = () => {
    // ✅ 批处理：只触发一次渲染
    setCount(c => c + 1);
    setFlag(f => !f);
  };
  
  const handleAsyncClick = () => {
    setTimeout(() => {
      // ❌ 不会批处理：触发两次渲染（React 17）
      setCount(c => c + 1);
      setFlag(f => !f);
    }, 0);
  };
  
  const handleFetchClick = () => {
    fetch('/api').then(() => {
      // ❌ 不会批处理：触发两次渲染（React 17）
      setCount(c => c + 1);
      setFlag(f => !f);
    });
  };
}
```

React 18 自动批处理所有更新：

```jsx
// React 18
function App() {
  const [count, setCount] = useState(0);
  const [flag, setFlag] = useState(false);
  
  const handleClick = () => {
    // ✅ 批处理
    setCount(c => c + 1);
    setFlag(f => !f);
  };
  
  const handleAsyncClick = () => {
    setTimeout(() => {
      // ✅ React 18 自动批处理！
      setCount(c => c + 1);
      setFlag(f => !f);
    }, 0);
  };
  
  const handleFetchClick = () => {
    fetch('/api').then(() => {
      // ✅ React 18 自动批处理！
      setCount(c => c + 1);
      setFlag(f => !f);
    });
  };
  
  console.log('render');  // 每种情况只打印一次
}
```

### 2.3 退出批处理

如果确实需要同步更新 DOM，使用 `flushSync`：

```jsx
import { flushSync } from 'react-dom';

function handleClick() {
  flushSync(() => {
    setCount(c => c + 1);
  });
  // DOM 已经更新
  
  flushSync(() => {
    setFlag(f => !f);
  });
  // DOM 再次更新
}
```

### 2.4 获取更新后的状态

```jsx
// 方式一：使用 useEffect
function Counter() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    console.log('Count updated to:', count);
    // 这里可以获取最新的 count
  }, [count]);
  
  const handleClick = () => {
    setCount(c => c + 1);
    // 无法在这里获取最新值
  };
}

// 方式二：使用函数式更新（获取计算后的值）
function Counter() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => {
    setCount(prevCount => {
      const newCount = prevCount + 1;
      console.log('New count will be:', newCount);
      return newCount;
    });
  };
}

// 方式三：使用 ref 保存最新值
function Counter() {
  const [count, setCount] = useState(0);
  const countRef = useRef(count);
  
  useEffect(() => {
    countRef.current = count;
  }, [count]);
  
  const handleAsyncOperation = () => {
    setCount(c => c + 1);
    
    setTimeout(() => {
      // 使用 ref 获取最新值
      console.log('Latest count:', countRef.current);
    }, 1000);
  };
}
```

---

## 三、不可变数据的重要性

### 3.1 为什么状态必须不可变

```jsx
// ❌ 直接修改状态（React 检测不到变化）
function BadTodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React', done: false }
  ]);
  
  const toggleTodo = (id) => {
    const todo = todos.find(t => t.id === id);
    todo.done = !todo.done;  // 直接修改
    setTodos(todos);  // 引用相同，React 认为没有变化
  };
}

// ✅ 创建新对象/数组
function GoodTodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React', done: false }
  ]);
  
  const toggleTodo = (id) => {
    setTodos(todos.map(todo =>
      todo.id === id
        ? { ...todo, done: !todo.done }  // 新对象
        : todo
    ));
  };
}
```

### 3.2 常见的不可变更新模式

```jsx
// ===================== 数组操作 =====================

// 添加元素
const [items, setItems] = useState([]);

// 末尾添加
setItems([...items, newItem]);
setItems(prev => [...prev, newItem]);

// 开头添加
setItems([newItem, ...items]);

// 指定位置添加
setItems([
  ...items.slice(0, index),
  newItem,
  ...items.slice(index)
]);

// 删除元素
setItems(items.filter(item => item.id !== idToRemove));

// 更新元素
setItems(items.map(item =>
  item.id === idToUpdate
    ? { ...item, ...updates }
    : item
));

// 替换元素
setItems([
  ...items.slice(0, index),
  newItem,
  ...items.slice(index + 1)
]);

// 排序（先复制再排序）
setItems([...items].sort((a, b) => a.name.localeCompare(b.name)));

// 反转
setItems([...items].reverse());

// ===================== 对象操作 =====================

const [user, setUser] = useState({ name: 'John', age: 25 });

// 更新字段
setUser({ ...user, name: 'Jane' });
setUser(prev => ({ ...prev, age: prev.age + 1 }));

// 删除字段
const { fieldToRemove, ...rest } = user;
setUser(rest);

// 添加字段
setUser({ ...user, newField: 'value' });

// ===================== 嵌套对象 =====================

const [state, setState] = useState({
  user: {
    name: 'John',
    address: {
      city: 'New York',
      zip: '10001'
    }
  }
});

// 更新嵌套属性
setState(prev => ({
  ...prev,
  user: {
    ...prev.user,
    address: {
      ...prev.user.address,
      city: 'Los Angeles'
    }
  }
}));

// 使用 Immer 简化嵌套更新（推荐）
import { produce } from 'immer';

setState(produce(draft => {
  draft.user.address.city = 'Los Angeles';
}));
```

### 3.3 使用 Immer 简化状态更新

```jsx
import { useImmer } from 'use-immer';

function TodoApp() {
  const [todos, updateTodos] = useImmer([
    { id: 1, text: 'Learn React', done: false }
  ]);
  
  const toggleTodo = (id) => {
    updateTodos(draft => {
      const todo = draft.find(t => t.id === id);
      todo.done = !todo.done;  // 可以直接修改！
    });
  };
  
  const addTodo = (text) => {
    updateTodos(draft => {
      draft.push({ id: Date.now(), text, done: false });
    });
  };
  
  const removeTodo = (id) => {
    updateTodos(draft => {
      const index = draft.findIndex(t => t.id === id);
      draft.splice(index, 1);
    });
  };
}
```

---

## 四、状态提升（Lifting State Up）

### 4.1 什么是状态提升

当多个组件需要共享状态时，将状态提升到它们最近的共同父组件中。

```jsx
// 问题：两个独立的输入框，无法同步
function IndependentInputs() {
  return (
    <div>
      <Input label="First" />
      <Input label="Second" />
    </div>
  );
}

function Input({ label }) {
  const [value, setValue] = useState('');
  return (
    <label>
      {label}: <input value={value} onChange={e => setValue(e.target.value)} />
    </label>
  );
}
```

```jsx
// 解决：状态提升到父组件
function SyncedInputs() {
  // 状态在父组件中管理
  const [value, setValue] = useState('');
  
  return (
    <div>
      <Input 
        label="First" 
        value={value} 
        onChange={setValue} 
      />
      <Input 
        label="Second" 
        value={value} 
        onChange={setValue} 
      />
    </div>
  );
}

// 子组件变为受控组件
function Input({ label, value, onChange }) {
  return (
    <label>
      {label}: 
      <input 
        value={value} 
        onChange={e => onChange(e.target.value)} 
      />
    </label>
  );
}
```

### 4.2 经典案例：温度转换器

```jsx
function TemperatureCalculator() {
  const [temperature, setTemperature] = useState('');
  const [scale, setScale] = useState('c');
  
  const handleCelsiusChange = (value) => {
    setScale('c');
    setTemperature(value);
  };
  
  const handleFahrenheitChange = (value) => {
    setScale('f');
    setTemperature(value);
  };
  
  // 根据当前 scale 计算另一个温度
  const celsius = scale === 'f' 
    ? tryConvert(temperature, toCelsius) 
    : temperature;
  const fahrenheit = scale === 'c' 
    ? tryConvert(temperature, toFahrenheit) 
    : temperature;
  
  return (
    <div>
      <TemperatureInput
        scale="c"
        temperature={celsius}
        onTemperatureChange={handleCelsiusChange}
      />
      <TemperatureInput
        scale="f"
        temperature={fahrenheit}
        onTemperatureChange={handleFahrenheitChange}
      />
      <BoilingVerdict celsius={parseFloat(celsius)} />
    </div>
  );
}

function TemperatureInput({ scale, temperature, onTemperatureChange }) {
  const scaleNames = { c: 'Celsius', f: 'Fahrenheit' };
  
  return (
    <fieldset>
      <legend>Enter temperature in {scaleNames[scale]}:</legend>
      <input
        value={temperature}
        onChange={e => onTemperatureChange(e.target.value)}
      />
    </fieldset>
  );
}

function BoilingVerdict({ celsius }) {
  if (celsius >= 100) {
    return <p>The water would boil.</p>;
  }
  return <p>The water would not boil.</p>;
}

// 辅助函数
function toCelsius(fahrenheit) {
  return (fahrenheit - 32) * 5 / 9;
}

function toFahrenheit(celsius) {
  return (celsius * 9 / 5) + 32;
}

function tryConvert(temperature, convert) {
  const input = parseFloat(temperature);
  if (Number.isNaN(input)) return '';
  const output = convert(input);
  return Math.round(output * 1000) / 1000 + '';
}
```

### 4.3 状态提升 vs Context

```jsx
// 状态提升：适合少量层级
<Parent>          {/* 状态在这里 */}
  <Child>         {/* 通过 props 传递 */}
    <GrandChild>  {/* 通过 props 传递 */}
    </GrandChild>
  </Child>
</Parent>

// Context：适合深层嵌套或全局状态
<StateContext.Provider value={state}>
  <Parent>
    <Child>
      <GrandChild>  {/* 直接消费 Context */}
      </GrandChild>
    </Child>
  </Parent>
</StateContext.Provider>
```

---

## 五、受控组件 vs 非受控组件

### 5.1 受控组件

表单元素的值由 React 状态控制：

```jsx
function ControlledForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({ name, email });
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={e => setName(e.target.value)}
        placeholder="Name"
      />
      <input
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
        placeholder="Email"
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### 5.2 非受控组件

表单元素的值由 DOM 自己管理：

```jsx
function UncontrolledForm() {
  const nameRef = useRef();
  const emailRef = useRef();
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({
      name: nameRef.current.value,
      email: emailRef.current.value
    });
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} placeholder="Name" defaultValue="" />
      <input ref={emailRef} type="email" placeholder="Email" defaultValue="" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### 5.3 对比与选择

| 特性 | 受控组件 | 非受控组件 |
|------|---------|-----------|
| 值的来源 | React state | DOM |
| 获取值 | 直接访问 state | 通过 ref |
| 验证时机 | 实时验证 | 提交时验证 |
| 动态禁用 | 容易实现 | 较复杂 |
| 条件渲染 | 容易实现 | 较复杂 |
| 代码量 | 较多 | 较少 |
| 推荐场景 | 大多数场景 | 简单表单、文件输入 |

---

## 六、状态设计最佳实践

### 6.1 状态设计原则

```jsx
// 1. 最小化状态
// ❌ 冗余状态
const [items, setItems] = useState([]);
const [itemCount, setItemCount] = useState(0);  // 可以从 items 派生

// ✅ 派生数据
const [items, setItems] = useState([]);
const itemCount = items.length;  // 派生值

// 2. 避免状态重复
// ❌ 同一数据多处存储
const [selectedId, setSelectedId] = useState(null);
const [selectedItem, setSelectedItem] = useState(null);  // 冗余

// ✅ 只存储 ID，按需派生
const [selectedId, setSelectedId] = useState(null);
const selectedItem = items.find(item => item.id === selectedId);

// 3. 扁平化状态结构
// ❌ 深度嵌套
const [state, setState] = useState({
  user: {
    profile: {
      settings: {
        theme: 'dark'
      }
    }
  }
});

// ✅ 扁平结构
const [theme, setTheme] = useState('dark');
const [profile, setProfile] = useState({});
```

### 6.2 何时使用 useReducer

```jsx
// 当状态逻辑复杂或状态更新依赖其他状态时
function todoReducer(state, action) {
  switch (action.type) {
    case 'ADD':
      return [...state, { id: Date.now(), text: action.text, done: false }];
    case 'TOGGLE':
      return state.map(todo =>
        todo.id === action.id ? { ...todo, done: !todo.done } : todo
      );
    case 'DELETE':
      return state.filter(todo => todo.id !== action.id);
    default:
      return state;
  }
}

function TodoApp() {
  const [todos, dispatch] = useReducer(todoReducer, []);
  
  return (
    <div>
      <button onClick={() => dispatch({ type: 'ADD', text: 'New todo' })}>
        Add
      </button>
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={() => dispatch({ type: 'TOGGLE', id: todo.id })}
          onDelete={() => dispatch({ type: 'DELETE', id: todo.id })}
        />
      ))}
    </div>
  );
}
```

---

## 练习题

1. **实践题**：实现一个购物车组件，支持添加、删除、修改数量
2. **分析题**：解释 React 18 自动批处理的原理
3. **重构题**：将一个使用多个 useState 的复杂组件重构为使用 useReducer
4. **设计题**：设计一个多步骤表单的状态结构

---

*下一节：高频面试题*

