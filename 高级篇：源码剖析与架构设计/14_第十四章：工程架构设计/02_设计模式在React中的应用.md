# 设计模式在 React 中的应用

> 深入理解设计模式在 React 中的应用，包括容器/展示组件模式、复合组件模式、控制反转模式和状态机模式

---

## 📚 本节目录

1. [容器/展示组件模式](#1-容器展示组件模式)
2. [复合组件模式](#2-复合组件模式)
3. [控制反转模式](#3-控制反转模式)
4. [状态机模式（XState）](#4-状态机模式xstate)

---

## 1. 容器/展示组件模式

### 1.1 什么是容器/展示组件模式？

**容器/展示组件模式（Container/Presentational Pattern）**：将组件分为容器组件和展示组件。

**容器组件（Container Component）**：
- 负责数据获取和状态管理
- 包含业务逻辑
- 通常使用 Hooks 或状态管理库

**展示组件（Presentational Component）**：
- 负责 UI 渲染
- 通过 props 接收数据
- 不包含业务逻辑

### 1.2 基本实现

**展示组件**：

```jsx
// Presentational Component
interface UserListProps {
  users: User[];
  loading: boolean;
  error: string | null;
  onUserClick: (userId: string) => void;
}

function UserList({ users, loading, error, onUserClick }: UserListProps) {
  if (loading) return <Loading />;
  if (error) return <Error message={error} />;
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id} onClick={() => onUserClick(user.id)}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

**容器组件**：

```jsx
// Container Component
function UserListContainer() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const navigate = useNavigate();
  
  useEffect(() => {
    setLoading(true);
    fetchUsers()
      .then(setUsers)
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, []);
  
  const handleUserClick = (userId: string) => {
    navigate(`/users/${userId}`);
  };
  
  return (
    <UserList
      users={users}
      loading={loading}
      error={error}
      onUserClick={handleUserClick}
    />
  );
}
```

### 1.3 使用 Hooks 的现代实现

**自定义 Hook 作为容器**：

```jsx
// 自定义 Hook（容器逻辑）
function useUserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  useEffect(() => {
    setLoading(true);
    fetchUsers()
      .then(setUsers)
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, []);
  
  return { users, loading, error };
}

// 展示组件
function UserList() {
  const { users, loading, error } = useUserList();
  const navigate = useNavigate();
  
  const handleUserClick = (userId: string) => {
    navigate(`/users/${userId}`);
  };
  
  if (loading) return <Loading />;
  if (error) return <Error message={error} />;
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id} onClick={() => handleUserClick(user.id)}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

### 1.4 容器/展示组件模式的优势

**优势 1：关注点分离**

```jsx
// ✅ 好：关注点分离
// Container: 数据获取、状态管理
// Presentational: UI 渲染
```

**优势 2：可复用性**

```jsx
// ✅ 好：展示组件可复用
function UserList({ users, onUserClick }) {
  // 可以在不同场景复用
}

// 场景 1：从 API 获取数据
function UserListContainer() {
  const { users } = useUserList();
  return <UserList users={users} />;
}

// 场景 2：从 props 传递数据
function UserListPage({ users }) {
  return <UserList users={users} />;
}
```

**优势 3：易于测试**

```jsx
// ✅ 好：展示组件易于测试
test('UserList renders users', () => {
  const users = [{ id: '1', name: 'John' }];
  render(<UserList users={users} />);
  expect(screen.getByText('John')).toBeInTheDocument();
});
```

---

## 2. 复合组件模式

### 2.1 什么是复合组件模式？

**复合组件模式（Compound Components Pattern）**：多个组件组合使用，共享隐式状态。

**核心思想**：

```
多个组件组合，通过 Context 共享状态
```

**示例**：

```jsx
// 传统方式
<Select
  value={value}
  onChange={onChange}
  options={options}
/>

// 复合组件方式
<Select value={value} onChange={onChange}>
  <Select.Trigger>请选择</Select.Trigger>
  <Select.Option value="1">选项一</Select.Option>
  <Select.Option value="2">选项二</Select.Option>
</Select>
```

### 2.2 基本实现

**使用 Context 共享状态**：

```jsx
// Select Context
interface SelectContextValue {
  value: string;
  onChange: (value: string) => void;
  isOpen: boolean;
  setIsOpen: (open: boolean) => void;
}

const SelectContext = createContext<SelectContextValue | null>(null);

// Select 主组件
function Select({
  children,
  value,
  onChange,
}: {
  children: React.ReactNode;
  value: string;
  onChange: (value: string) => void;
}) {
  const [isOpen, setIsOpen] = useState(false);
  
  const contextValue: SelectContextValue = {
    value,
    onChange,
    isOpen,
    setIsOpen,
  };
  
  return (
    <SelectContext.Provider value={contextValue}>
      <div className="select">{children}</div>
    </SelectContext.Provider>
  );
}

// Select.Trigger
Select.Trigger = function SelectTrigger({ children }) {
  const context = useContext(SelectContext);
  if (!context) throw new Error('Select.Trigger must be used inside Select');
  
  return (
    <button
      onClick={() => context.setIsOpen(!context.isOpen)}
      className="select-trigger"
    >
      {children}
    </button>
  );
};

// Select.Option
Select.Option = function SelectOption({
  children,
  value: optionValue,
}: {
  children: React.ReactNode;
  value: string;
}) {
  const context = useContext(SelectContext);
  if (!context) throw new Error('Select.Option must be used inside Select');
  
  const isSelected = context.value === optionValue;
  
  return (
    <div
      className={`select-option ${isSelected ? 'selected' : ''}`}
      onClick={() => {
        context.onChange(optionValue);
        context.setIsOpen(false);
      }}
    >
      {children}
    </div>
  );
};
```

### 2.3 复合组件模式的优势

**优势 1：灵活性**

```jsx
// ✅ 好：灵活的组件组合
<Select value={value} onChange={onChange}>
  <Select.Trigger>请选择</Select.Trigger>
  <Select.Option value="1">选项一</Select.Option>
  <Select.Option value="2">选项二</Select.Option>
</Select>

// 可以自定义顺序和内容
<Select value={value} onChange={onChange}>
  <Select.Option value="1">选项一</Select.Option>
  <Select.Trigger>请选择</Select.Trigger>
  <Select.Option value="2">选项二</Select.Option>
</Select>
```

**优势 2：可扩展性**

```jsx
// ✅ 好：易于扩展
<Select value={value} onChange={onChange}>
  <Select.Trigger>请选择</Select.Trigger>
  <Select.Search />  {/* 新增搜索功能 */}
  <Select.Option value="1">选项一</Select.Option>
  <Select.Option value="2">选项二</Select.Option>
  <Select.Footer>  {/* 新增底部 */}
    <button>自定义操作</button>
  </Select.Footer>
</Select>
```

### 2.4 实际案例

**案例 1：Accordion 组件**

```jsx
// Accordion 组件
const AccordionContext = createContext<{
  openItems: Set<string>;
  toggleItem: (id: string) => void;
} | null>(null);

function Accordion({ children, multiple = false }) {
  const [openItems, setOpenItems] = useState<Set<string>>(new Set());
  
  const toggleItem = (id: string) => {
    setOpenItems(prev => {
      const next = new Set(prev);
      if (next.has(id)) {
        next.delete(id);
      } else {
        if (!multiple) {
          next.clear();
        }
        next.add(id);
      }
      return next;
    });
  };
  
  return (
    <AccordionContext.Provider value={{ openItems, toggleItem }}>
      <div className="accordion">{children}</div>
    </AccordionContext.Provider>
  );
}

Accordion.Item = function AccordionItem({
  id,
  children,
}: {
  id: string;
  children: React.ReactNode;
}) {
  const context = useContext(AccordionContext);
  if (!context) throw new Error('Accordion.Item must be used inside Accordion');
  
  const isOpen = context.openItems.has(id);
  
  return (
    <div className="accordion-item">
      {React.Children.map(children, child => {
        if (React.isValidElement(child)) {
          return React.cloneElement(child, { id, isOpen });
        }
        return child;
      })}
    </div>
  );
};

Accordion.Header = function AccordionHeader({
  id,
  isOpen,
  children,
}: {
  id: string;
  isOpen: boolean;
  children: React.ReactNode;
}) {
  const context = useContext(AccordionContext);
  if (!context) throw new Error('Accordion.Header must be used inside Accordion.Item');
  
  return (
    <div
      className="accordion-header"
      onClick={() => context.toggleItem(id)}
    >
      {children}
      <span>{isOpen ? '▼' : '▶'}</span>
    </div>
  );
};

Accordion.Content = function AccordionContent({
  isOpen,
  children,
}: {
  isOpen: boolean;
  children: React.ReactNode;
}) {
  if (!isOpen) return null;
  
  return <div className="accordion-content">{children}</div>;
};

// 使用
<Accordion>
  <Accordion.Item id="1">
    <Accordion.Header>标题一</Accordion.Header>
    <Accordion.Content>内容一</Accordion.Content>
  </Accordion.Item>
  <Accordion.Item id="2">
    <Accordion.Header>标题二</Accordion.Header>
    <Accordion.Content>内容二</Accordion.Content>
  </Accordion.Item>
</Accordion>
```

---

## 3. 控制反转模式

### 3.1 什么是控制反转？

**控制反转（Inversion of Control, IoC）**：将控制权从组件内部转移到外部。

**核心思想**：

```
组件不直接创建依赖，而是通过 props 接收
```

**传统方式（控制内聚）**：

```jsx
// ❌ 不好：组件内部创建依赖
function UserList() {
  const [users, setUsers] = useState([]);
  
  useEffect(() => {
    // 直接调用 API
    fetch('/api/users')
      .then(res => res.json())
      .then(setUsers);
  }, []);
  
  return <ul>{users.map(user => <li>{user.name}</li>)}</ul>;
}
```

**控制反转方式**：

```jsx
// ✅ 好：通过 props 接收依赖
function UserList({ fetchUsers }: { fetchUsers: () => Promise<User[]> }) {
  const [users, setUsers] = useState([]);
  
  useEffect(() => {
    fetchUsers().then(setUsers);
  }, [fetchUsers]);
  
  return <ul>{users.map(user => <li>{user.name}</li>)}</ul>;
}

// 使用
function App() {
  const fetchUsers = () => fetch('/api/users').then(res => res.json());
  return <UserList fetchUsers={fetchUsers} />;
}
```

### 3.2 控制反转的实现方式

**方式 1：依赖注入**

```jsx
// 依赖注入
interface UserService {
  fetchUsers: () => Promise<User[]>;
  createUser: (user: User) => Promise<User>;
}

function UserList({ userService }: { userService: UserService }) {
  const [users, setUsers] = useState([]);
  
  useEffect(() => {
    userService.fetchUsers().then(setUsers);
  }, [userService]);
  
  return <ul>{users.map(user => <li>{user.name}</li>)}</ul>;
}

// 使用
const userService: UserService = {
  fetchUsers: () => fetch('/api/users').then(res => res.json()),
  createUser: (user) => fetch('/api/users', {
    method: 'POST',
    body: JSON.stringify(user),
  }).then(res => res.json()),
};

function App() {
  return <UserList userService={userService} />;
}
```

**方式 2：使用 Context**

```jsx
// 使用 Context 注入依赖
const UserServiceContext = createContext<UserService | null>(null);

function UserList() {
  const userService = useContext(UserServiceContext);
  if (!userService) throw new Error('UserService not provided');
  
  const [users, setUsers] = useState([]);
  
  useEffect(() => {
    userService.fetchUsers().then(setUsers);
  }, [userService]);
  
  return <ul>{users.map(user => <li>{user.name}</li>)}</ul>;
}

// 使用
function App() {
  const userService: UserService = {
    fetchUsers: () => fetch('/api/users').then(res => res.json()),
  };
  
  return (
    <UserServiceContext.Provider value={userService}>
      <UserList />
    </UserServiceContext.Provider>
  );
}
```

**方式 3：使用 Render Props**

```jsx
// Render Props
function DataFetcher<T>({
  fetchData,
  children,
}: {
  fetchData: () => Promise<T>;
  children: (data: T | null, loading: boolean, error: Error | null) => React.ReactNode;
}) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);
  
  useEffect(() => {
    setLoading(true);
    fetchData()
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [fetchData]);
  
  return <>{children(data, loading, error)}</>;
}

// 使用
function UserList() {
  return (
    <DataFetcher
      fetchData={() => fetch('/api/users').then(res => res.json())}
    >
      {(users, loading, error) => {
        if (loading) return <Loading />;
        if (error) return <Error error={error} />;
        return <ul>{users?.map(user => <li>{user.name}</li>)}</ul>;
      }}
    </DataFetcher>
  );
}
```

### 3.3 控制反转的优势

**优势 1：可测试性**

```jsx
// ✅ 好：易于测试
test('UserList renders users', () => {
  const mockUserService = {
    fetchUsers: jest.fn().mockResolvedValue([{ id: '1', name: 'John' }]),
  };
  
  render(<UserList userService={mockUserService} />);
  expect(mockUserService.fetchUsers).toHaveBeenCalled();
});
```

**优势 2：可复用性**

```jsx
// ✅ 好：可复用
// 场景 1：使用真实 API
<UserList userService={realUserService} />

// 场景 2：使用 Mock API
<UserList userService={mockUserService} />

// 场景 3：使用缓存 API
<UserList userService={cachedUserService} />
```

**优势 3：灵活性**

```jsx
// ✅ 好：灵活切换实现
function App() {
  const userService = useMemo(() => {
    if (process.env.NODE_ENV === 'test') {
      return mockUserService;
    }
    return realUserService;
  }, []);
  
  return <UserList userService={userService} />;
}
```

---

## 4. 状态机模式（XState）

### 4.1 什么是状态机？

**状态机（State Machine）**：用于管理复杂状态转换的模型。

**核心概念**：

```
状态（State）→ 事件（Event）→ 新状态（State）
```

**示例**：

```
状态：idle → loading → success/error
事件：FETCH → FETCH_SUCCESS / FETCH_ERROR
```

### 4.2 XState 的基本使用

**安装**：

```bash
npm install xstate @xstate/react
```

**定义状态机**：

```typescript
import { createMachine } from 'xstate';

const fetchMachine = createMachine({
  id: 'fetch',
  initial: 'idle',
  states: {
    idle: {
      on: {
        FETCH: 'loading',
      },
    },
    loading: {
      on: {
        FETCH_SUCCESS: 'success',
        FETCH_ERROR: 'error',
      },
    },
    success: {
      on: {
        FETCH: 'loading',
      },
    },
    error: {
      on: {
        FETCH: 'loading',
        RETRY: 'loading',
      },
    },
  },
});
```

**在 React 中使用**：

```jsx
import { useMachine } from '@xstate/react';

function DataFetcher() {
  const [state, send] = useMachine(fetchMachine);
  
  useEffect(() => {
    if (state.matches('loading')) {
      fetch('/api/data')
        .then(res => res.json())
        .then(data => send('FETCH_SUCCESS'))
        .catch(() => send('FETCH_ERROR'));
    }
  }, [state, send]);
  
  return (
    <div>
      {state.matches('idle') && <button onClick={() => send('FETCH')}>Fetch</button>}
      {state.matches('loading') && <Loading />}
      {state.matches('success') && <div>Success!</div>}
      {state.matches('error') && (
        <div>
          <p>Error occurred</p>
          <button onClick={() => send('RETRY')}>Retry</button>
        </div>
      )}
    </div>
  );
}
```

### 4.3 XState 的高级特性

**带上下文的状态机**：

```typescript
const fetchMachine = createMachine({
  id: 'fetch',
  initial: 'idle',
  context: {
    data: null,
    error: null,
  },
  states: {
    idle: {
      on: {
        FETCH: 'loading',
      },
    },
    loading: {
      invoke: {
        id: 'fetchData',
        src: () => fetch('/api/data').then(res => res.json()),
        onDone: {
          target: 'success',
          actions: assign({
            data: (_, event) => event.output,
          }),
        },
        onError: {
          target: 'error',
          actions: assign({
            error: (_, event) => event.error,
          }),
        },
      },
    },
    success: {
      on: {
        FETCH: 'loading',
      },
    },
    error: {
      on: {
        FETCH: 'loading',
        RETRY: 'loading',
      },
    },
  },
});
```

**并行状态**：

```typescript
const appMachine = createMachine({
  id: 'app',
  type: 'parallel',
  states: {
    auth: {
      initial: 'unauthenticated',
      states: {
        unauthenticated: {
          on: {
            LOGIN: 'authenticated',
          },
        },
        authenticated: {
          on: {
            LOGOUT: 'unauthenticated',
          },
        },
      },
    },
    data: {
      initial: 'idle',
      states: {
        idle: {
          on: {
            FETCH: 'loading',
          },
        },
        loading: {
          on: {
            FETCH_SUCCESS: 'success',
            FETCH_ERROR: 'error',
          },
        },
        success: {},
        error: {},
      },
    },
  },
});
```

### 4.4 状态机模式的优势

**优势 1：状态转换清晰**

```typescript
// ✅ 好：状态转换清晰
states: {
  idle → FETCH → loading
  loading → FETCH_SUCCESS → success
  loading → FETCH_ERROR → error
}
```

**优势 2：可预测性**

```typescript
// ✅ 好：状态转换可预测
// 每个状态只能转换到定义的状态
// 不会出现未定义的状态
```

**优势 3：可视化**

```typescript
// ✅ 好：可以使用 XState Viz 可视化状态机
// https://stately.ai/viz
```

### 4.5 状态机模式的实际应用

**应用 1：表单状态管理**

```typescript
const formMachine = createMachine({
  id: 'form',
  initial: 'idle',
  context: {
    values: {},
    errors: {},
  },
  states: {
    idle: {
      on: {
        START_EDITING: 'editing',
      },
    },
    editing: {
      on: {
        CHANGE: {
          actions: assign({
            values: (context, event) => ({
              ...context.values,
              [event.field]: event.value,
            }),
          }),
        },
        SUBMIT: 'validating',
        CANCEL: 'idle',
      },
    },
    validating: {
      invoke: {
        src: 'validateForm',
        onDone: 'submitting',
        onError: {
          target: 'editing',
          actions: assign({
            errors: (_, event) => event.data,
          }),
        },
      },
    },
    submitting: {
      invoke: {
        src: 'submitForm',
        onDone: 'success',
        onError: {
          target: 'editing',
          actions: assign({
            errors: (_, event) => event.data,
          }),
        },
      },
    },
    success: {
      on: {
        RESET: 'idle',
      },
    },
  },
});
```

**应用 2：异步操作状态管理**

```typescript
const asyncOperationMachine = createMachine({
  id: 'asyncOperation',
  initial: 'idle',
  states: {
    idle: {
      on: {
        START: 'loading',
      },
    },
    loading: {
      invoke: {
        src: 'performOperation',
        onDone: {
          target: 'success',
          actions: assign({
            result: (_, event) => event.output,
          }),
        },
        onError: {
          target: 'error',
          actions: assign({
            error: (_, event) => event.error,
          }),
        },
      },
      on: {
        CANCEL: 'idle',
      },
    },
    success: {
      on: {
        RESET: 'idle',
        RETRY: 'loading',
      },
    },
    error: {
      on: {
        RETRY: 'loading',
        RESET: 'idle',
      },
    },
  },
});
```

---

## 📝 本节要点总结

### 容器/展示组件模式

- **容器组件**：负责数据获取和状态管理
- **展示组件**：负责 UI 渲染
- **优势**：关注点分离、可复用性、易于测试

### 复合组件模式

- **核心思想**：多个组件组合，通过 Context 共享状态
- **优势**：灵活性、可扩展性
- **实现**：使用 Context 共享隐式状态

### 控制反转模式

- **核心思想**：将控制权从组件内部转移到外部
- **实现方式**：依赖注入、Context、Render Props
- **优势**：可测试性、可复用性、灵活性

### 状态机模式（XState）

- **核心概念**：状态 → 事件 → 新状态
- **优势**：状态转换清晰、可预测性、可视化
- **应用**：表单状态管理、异步操作状态管理

---

## 🔗 相关资源

- [React 设计模式](https://reactpatterns.com/)
- [XState 官方文档](https://xstate.js.org/)
- [复合组件模式](https://kentcdodds.com/blog/compound-components-with-react-hooks)

