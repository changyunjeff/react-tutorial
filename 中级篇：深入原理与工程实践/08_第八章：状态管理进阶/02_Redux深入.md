# Redux 深入

> 深入理解 Redux 的核心原理、中间件机制和最佳实践

---

## 📚 本节目录

1. [Redux 三大原则](#1-redux-三大原则)
2. [中间件机制原理](#2-中间件机制原理)
3. [Redux Toolkit 最佳实践](#3-redux-toolkit-最佳实践)
4. [Redux 与 TypeScript 集成](#4-redux-与-typescript-集成)

---

## 1. Redux 三大原则

### 1.1 单一数据源（Single Source of Truth）

**原则**：整个应用的状态存储在一个对象树中，这个对象树只存在于唯一的 store 中。

**优势**：

1. **便于调试**：所有状态集中管理，易于追踪
2. **状态一致性**：避免状态不同步的问题
3. **时间旅行**：可以保存和恢复状态快照

```typescript
// ✅ 正确：单一数据源
const store = createStore(rootReducer);

// Store 结构
{
  user: {
    id: 1,
    name: 'Alice',
  },
  posts: [
    { id: 1, title: 'Post 1' },
    { id: 2, title: 'Post 2' },
  ],
  comments: [
    { id: 1, postId: 1, content: 'Comment 1' },
  ],
}

// ❌ 错误：多个数据源
const userStore = createStore(userReducer);
const postStore = createStore(postReducer);
// 问题：状态分散，难以管理
```

**实际应用**：

```typescript
// 定义 State 结构
interface RootState {
  user: UserState;
  posts: PostsState;
  comments: CommentsState;
  ui: UIState;
}

// 创建 Store
const store = createStore(rootReducer);

// 组件中访问
function UserProfile() {
  const user = useSelector((state: RootState) => state.user);
  const posts = useSelector((state: RootState) => state.posts);
  
  return (
    <div>
      <h1>{user.name}</h1>
      <PostList posts={posts} />
    </div>
  );
}
```

### 1.2 状态只读（State is Read-Only）

**原则**：唯一改变状态的方法是触发 action，不能直接修改 state。

**优势**：

1. **可预测性**：所有状态变化都通过 action 触发
2. **可追踪性**：可以记录所有状态变化
3. **可测试性**：纯函数易于测试

```typescript
// ✅ 正确：通过 action 修改状态
const increment = () => ({
  type: 'INCREMENT',
});

function counterReducer(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1;  // 返回新状态，不修改原状态
    default:
      return state;
  }
}

// ❌ 错误：直接修改状态
function badReducer(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      state++;  // 直接修改，违反原则
      return state;
    default:
      return state;
  }
}
```

**不可变更新模式**：

```typescript
// 1. 对象更新
function userReducer(state = { name: '', age: 0 }, action) {
  switch (action.type) {
    case 'SET_NAME':
      return { ...state, name: action.payload };  // 创建新对象
    case 'SET_AGE':
      return { ...state, age: action.payload };
    default:
      return state;
  }
}

// 2. 数组更新
function postsReducer(state = [], action) {
  switch (action.type) {
    case 'ADD_POST':
      return [...state, action.payload];  // 创建新数组
    case 'DELETE_POST':
      return state.filter(post => post.id !== action.payload);
    case 'UPDATE_POST':
      return state.map(post =>
        post.id === action.payload.id
          ? { ...post, ...action.payload }
          : post
      );
    default:
      return state;
  }
}

// 3. 嵌套对象更新
function appReducer(state = { user: {}, posts: [] }, action) {
  switch (action.type) {
    case 'SET_USER':
      return {
        ...state,
        user: { ...state.user, ...action.payload },
      };
    default:
      return state;
  }
}
```

### 1.3 使用纯函数修改（Changes are Made with Pure Functions）

**原则**：Reducer 是纯函数，相同输入总是产生相同输出。

**纯函数的特征**：

1. **无副作用**：不修改外部状态
2. **可预测性**：相同输入总是产生相同输出
3. **可测试性**：易于测试

```typescript
// ✅ 正确：纯函数
function counterReducer(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1;
    case 'DECREMENT':
      return state - 1;
    default:
      return state;
  }
}

// 测试
test('INCREMENT should increase count by 1', () => {
  expect(counterReducer(0, { type: 'INCREMENT' })).toBe(1);
  expect(counterReducer(5, { type: 'INCREMENT' })).toBe(6);
});

// ❌ 错误：非纯函数
function badReducer(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      console.log('Incrementing');  // 副作用：日志
      fetch('/api/increment');      // 副作用：网络请求
      return state + Math.random();  // 非确定性：随机数
    default:
      return state;
  }
}
```

**Reducer 组合**：

```typescript
// 组合多个 Reducer
function rootReducer(state = {}, action) {
  return {
    user: userReducer(state.user, action),
    posts: postsReducer(state.posts, action),
    comments: commentsReducer(state.comments, action),
  };
}

// 使用 combineReducers
import { combineReducers } from 'redux';

const rootReducer = combineReducers({
  user: userReducer,
  posts: postsReducer,
  comments: commentsReducer,
});
```

---

## 2. 中间件机制原理

### 2.1 什么是中间件？

**中间件（Middleware）**：在 action 被 dispatch 到 reducer 之前，可以拦截、修改或增强 action 的函数。

**中间件的作用**：

1. **日志记录**：记录所有 action 和状态变化
2. **异步处理**：处理异步 action（如 API 请求）
3. **状态持久化**：自动保存和恢复状态
4. **错误处理**：统一处理错误

### 2.2 中间件的实现原理

**中间件的结构**：

```typescript
// 中间件的类型定义
type Middleware = (store: Store) => (next: Dispatch) => (action: Action) => any;

// 中间件的执行流程
const middleware = (store) => (next) => (action) => {
  // 1. 在 action 被 dispatch 之前执行
  console.log('Before dispatch:', action);
  
  // 2. 调用下一个中间件或 reducer
  const result = next(action);
  
  // 3. 在 action 被处理之后执行
  console.log('After dispatch:', store.getState());
  
  // 4. 返回结果
  return result;
};
```

**中间件的链式调用**：

```typescript
// 中间件链
const middleware1 = (store) => (next) => (action) => {
  console.log('Middleware 1 - Before');
  const result = next(action);
  console.log('Middleware 1 - After');
  return result;
};

const middleware2 = (store) => (next) => (action) => {
  console.log('Middleware 2 - Before');
  const result = next(action);
  console.log('Middleware 2 - After');
  return result;
};

// 执行顺序：
// 1. middleware1 - Before
// 2. middleware2 - Before
// 3. reducer
// 4. middleware2 - After
// 5. middleware1 - After
```

### 2.3 常用中间件

#### 2.3.1 redux-logger

**作用**：记录所有 action 和状态变化。

```typescript
import { createStore, applyMiddleware } from 'redux';
import logger from 'redux-logger';

const store = createStore(
  rootReducer,
  applyMiddleware(logger)
);

// 输出：
// action INCREMENT @ 12:34:56
// prev state { count: 0 }
// action { type: 'INCREMENT' }
// next state { count: 1 }
```

#### 2.3.2 redux-thunk

**作用**：允许 dispatch 函数（异步 action）。

```typescript
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';

// 普通 action
const increment = () => ({ type: 'INCREMENT' });

// Thunk action（函数）
const incrementAsync = () => (dispatch, getState) => {
  setTimeout(() => {
    dispatch(increment());
  }, 1000);
};

const store = createStore(
  rootReducer,
  applyMiddleware(thunk)
);

// 使用
store.dispatch(incrementAsync());
```

**redux-thunk 的实现**：

```typescript
// redux-thunk 的简化实现
const thunk = (store) => (next) => (action) => {
  if (typeof action === 'function') {
    // 如果是函数，调用它并传入 dispatch 和 getState
    return action(store.dispatch, store.getState);
  }
  
  // 否则，正常处理 action
  return next(action);
};
```

#### 2.3.3 redux-saga

**作用**：使用 Generator 函数处理异步操作。

```typescript
import { createStore, applyMiddleware } from 'redux';
import createSagaMiddleware from 'redux-saga';
import { takeEvery, call, put } from 'redux-saga/effects';

// Saga
function* fetchUser(action) {
  try {
    const user = yield call(api.fetchUser, action.payload);
    yield put({ type: 'FETCH_USER_SUCCESS', payload: user });
  } catch (error) {
    yield put({ type: 'FETCH_USER_FAILURE', payload: error });
  }
}

function* rootSaga() {
  yield takeEvery('FETCH_USER_REQUEST', fetchUser);
}

const sagaMiddleware = createSagaMiddleware();
const store = createStore(
  rootReducer,
  applyMiddleware(sagaMiddleware)
);

sagaMiddleware.run(rootSaga);
```

#### 2.3.4 redux-persist

**作用**：持久化状态到本地存储。

```typescript
import { createStore } from 'redux';
import { persistStore, persistReducer } from 'redux-persist';
import storage from 'redux-persist/lib/storage';

const persistConfig = {
  key: 'root',
  storage,
};

const persistedReducer = persistReducer(persistConfig, rootReducer);

const store = createStore(persistedReducer);
const persistor = persistStore(store);
```

### 2.4 自定义中间件

**示例 1：错误处理中间件**

```typescript
const errorMiddleware = (store) => (next) => (action) => {
  try {
    return next(action);
  } catch (error) {
    console.error('Error in action:', action, error);
    // 可以 dispatch 错误 action
    store.dispatch({ type: 'ERROR', payload: error });
    throw error;
  }
};
```

**示例 2：性能监控中间件**

```typescript
const performanceMiddleware = (store) => (next) => (action) => {
  const start = performance.now();
  const result = next(action);
  const end = performance.now();
  
  if (end - start > 10) {
    console.warn(`Slow action: ${action.type} took ${end - start}ms`);
  }
  
  return result;
};
```

**示例 3：撤销/重做中间件**

```typescript
const historyMiddleware = (store) => {
  const history: any[] = [];
  let historyIndex = -1;
  
  return (next) => (action) => {
    if (action.type === 'UNDO') {
      if (historyIndex > 0) {
        historyIndex--;
        const previousState = history[historyIndex];
        // 恢复状态（需要特殊处理）
        return previousState;
      }
      return next(action);
    }
    
    if (action.type === 'REDO') {
      if (historyIndex < history.length - 1) {
        historyIndex++;
        const nextState = history[historyIndex];
        // 恢复状态（需要特殊处理）
        return nextState;
      }
      return next(action);
    }
    
    const result = next(action);
    const currentState = store.getState();
    
    // 保存状态到历史记录
    historyIndex++;
    history.splice(historyIndex);
    history.push(currentState);
    
    return result;
  };
};
```

---

## 3. Redux Toolkit 最佳实践

### 3.1 Redux Toolkit 简介

**Redux Toolkit（RTK）**：Redux 官方推荐的工具集，简化 Redux 的使用。

**优势**：

1. **减少样板代码**：使用 createSlice 自动生成 action 和 reducer
2. **内置最佳实践**：使用 Immer 处理不可变更新
3. **TypeScript 支持**：完整的类型定义
4. **开发工具集成**：Redux DevTools 默认启用

### 3.2 createSlice

**createSlice**：自动生成 action creators 和 reducers。

```typescript
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: 0,
  reducers: {
    increment: (state) => state + 1,
    decrement: (state) => state - 1,
    incrementByAmount: (state, action) => state + action.payload,
  },
});

// 自动生成：
// - counterSlice.actions.increment
// - counterSlice.actions.decrement
// - counterSlice.actions.incrementByAmount
// - counterSlice.reducer

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

**使用 Immer 处理不可变更新**：

```typescript
// ✅ 可以直接修改状态（Immer 会自动处理）
const todosSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {
    addTodo: (state, action) => {
      state.push(action.payload);  // 直接 push，Immer 会处理
    },
    toggleTodo: (state, action) => {
      const todo = state.find(t => t.id === action.payload);
      if (todo) {
        todo.completed = !todo.completed;  // 直接修改，Immer 会处理
      }
    },
  },
});
```

### 3.3 createAsyncThunk

**createAsyncThunk**：处理异步操作。

```typescript
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';

// 定义异步 thunk
export const fetchUser = createAsyncThunk(
  'user/fetchUser',
  async (userId: string) => {
    const response = await api.fetchUser(userId);
    return response.data;
  }
);

const userSlice = createSlice({
  name: 'user',
  initialState: {
    user: null,
    loading: false,
    error: null,
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUser.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchUser.fulfilled, (state, action) => {
        state.loading = false;
        state.user = action.payload;
      })
      .addCase(fetchUser.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  },
});
```

### 3.4 configureStore

**configureStore**：配置 Store，包含默认中间件。

```typescript
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';
import userReducer from './userSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer,
    user: userReducer,
  },
  // 默认包含：
  // - redux-thunk
  // - Redux DevTools
  // - 其他中间件
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### 3.5 最佳实践

**实践 1：文件组织**

```
src/
  store/
    index.ts          # Store 配置
    slices/
      counterSlice.ts
      userSlice.ts
    hooks.ts          # Typed hooks
```

**实践 2：Typed Hooks**

```typescript
// hooks.ts
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

**实践 3：使用 Typed Hooks**

```typescript
// 组件中使用
import { useAppDispatch, useAppSelector } from '../store/hooks';
import { increment } from '../store/slices/counterSlice';

function Counter() {
  const count = useAppSelector((state) => state.counter);
  const dispatch = useAppDispatch();
  
  return (
    <div>
      <span>{count}</span>
      <button onClick={() => dispatch(increment())}>+</button>
    </div>
  );
}
```

---

## 4. Redux 与 TypeScript 集成

### 4.1 类型定义

**State 类型**：

```typescript
// 定义 State 类型
interface RootState {
  counter: number;
  user: UserState;
  posts: PostsState;
}

interface UserState {
  user: User | null;
  loading: boolean;
  error: string | null;
}

interface PostsState {
  posts: Post[];
  loading: boolean;
  error: string | null;
}
```

**Action 类型**：

```typescript
// 定义 Action 类型
interface IncrementAction {
  type: 'INCREMENT';
}

interface DecrementAction {
  type: 'DECREMENT';
}

interface SetUserAction {
  type: 'SET_USER';
  payload: User;
}

type CounterAction = IncrementAction | DecrementAction;
type UserAction = SetUserAction;
type RootAction = CounterAction | UserAction;
```

### 4.2 Redux Toolkit 与 TypeScript

**使用 createSlice 的类型推断**：

```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface CounterState {
  value: number;
}

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 } as CounterState,
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action: PayloadAction<number>) => {
      state.value += action.payload;
    },
  },
});

// 类型推断
type CounterActions = typeof counterSlice.actions;
// CounterActions.increment 的类型是 ActionCreator<...>
```

**使用 createAsyncThunk 的类型**：

```typescript
import { createAsyncThunk } from '@reduxjs/toolkit';

interface User {
  id: string;
  name: string;
}

// 定义参数和返回类型
export const fetchUser = createAsyncThunk<
  User,           // 返回类型
  string,         // 参数类型
  { rejectValue: string }  // thunkAPI 的 rejectValue 类型
>(
  'user/fetchUser',
  async (userId: string, { rejectWithValue }) => {
    try {
      const response = await api.fetchUser(userId);
      return response.data;
    } catch (error) {
      return rejectWithValue('Failed to fetch user');
    }
  }
);
```

### 4.3 Typed Hooks

**创建 Typed Hooks**：

```typescript
// store/hooks.ts
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

**使用 Typed Hooks**：

```typescript
// 组件中使用
import { useAppDispatch, useAppSelector } from '../store/hooks';

function UserProfile() {
  // 类型安全
  const user = useAppSelector((state) => state.user.user);
  const loading = useAppSelector((state) => state.user.loading);
  const dispatch = useAppDispatch();
  
  // dispatch 的类型是 AppDispatch
  // state 的类型是 RootState
  
  return (
    <div>
      {loading ? <Loading /> : <UserInfo user={user} />}
    </div>
  );
}
```

### 4.4 完整示例

```typescript
// store/slices/userSlice.ts
import { createSlice, createAsyncThunk, PayloadAction } from '@reduxjs/toolkit';

interface User {
  id: string;
  name: string;
  email: string;
}

interface UserState {
  user: User | null;
  loading: boolean;
  error: string | null;
}

const initialState: UserState = {
  user: null,
  loading: false,
  error: null,
};

export const fetchUser = createAsyncThunk<User, string>(
  'user/fetchUser',
  async (userId: string) => {
    const response = await api.fetchUser(userId);
    return response.data;
  }
);

const userSlice = createSlice({
  name: 'user',
  initialState,
  reducers: {
    setUser: (state, action: PayloadAction<User>) => {
      state.user = action.payload;
    },
    clearUser: (state) => {
      state.user = null;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUser.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchUser.fulfilled, (state, action) => {
        state.loading = false;
        state.user = action.payload;
      })
      .addCase(fetchUser.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message || 'Failed to fetch user';
      });
  },
});

export const { setUser, clearUser } = userSlice.actions;
export default userSlice.reducer;
```

---

## 📝 本节要点总结

### Redux 三大原则

- **单一数据源**：整个应用的状态存储在一个 store 中
- **状态只读**：唯一改变状态的方法是触发 action
- **纯函数修改**：Reducer 是纯函数，相同输入总是产生相同输出

### 中间件机制原理

- **中间件结构**：三层函数（store => next => action）
- **链式调用**：中间件按顺序执行
- **常用中间件**：redux-logger、redux-thunk、redux-saga、redux-persist

### Redux Toolkit 最佳实践

- **createSlice**：自动生成 action 和 reducer
- **createAsyncThunk**：处理异步操作
- **configureStore**：配置 Store，包含默认中间件
- **Typed Hooks**：类型安全的 hooks

### Redux 与 TypeScript 集成

- **类型定义**：State、Action 类型
- **类型推断**：Redux Toolkit 自动推断类型
- **Typed Hooks**：类型安全的 useSelector 和 useDispatch

---

## 🔗 相关资源

- [Redux 官方文档](https://redux.js.org/)
- [Redux Toolkit 官方文档](https://redux-toolkit.js.org/)
- [Redux 中间件文档](https://redux.js.org/tutorials/fundamentals/part-4-store#middleware)

