# React Router 深入

> 深入理解 React Router 的路由匹配原理、嵌套路由设计、动态路由和路由守卫实现

---

## 📚 本节目录

1. [路由匹配原理](#1-路由匹配原理)
2. [嵌套路由设计](#2-嵌套路由设计)
3. [动态路由与参数](#3-动态路由与参数)
4. [路由守卫实现](#4-路由守卫实现)

---

## 1. 路由匹配原理

### 1.1 什么是路由？

**路由（Routing）**：根据 URL 路径决定渲染哪个组件的机制。

**核心概念**：

```
URL: /users/123
  ↓
路由匹配
  ↓
渲染对应的组件
```

### 1.2 React Router 的工作原理

**React Router**：基于组件的路由库，通过组件树管理路由。

**基本结构**：

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:id" element={<UserProfile />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**工作流程**：

```
1. 用户访问 URL: /users/123
   ↓
2. BrowserRouter 监听 URL 变化
   ↓
3. Routes 组件匹配路由
   ↓
4. 找到匹配的 Route: /users/:id
   ↓
5. 渲染对应的组件: UserProfile
   ↓
6. 传递路由参数: { id: '123' }
```

### 1.3 路由匹配算法

**匹配规则**：

1. **精确匹配**：路径完全匹配
2. **参数匹配**：使用 `:param` 匹配动态段
3. **通配符匹配**：使用 `*` 匹配所有路径

```jsx
// 精确匹配
<Route path="/about" element={<About />} />
// 匹配：/about
// 不匹配：/about/team

// 参数匹配
<Route path="/users/:id" element={<UserProfile />} />
// 匹配：/users/123
// 匹配：/users/456
// 不匹配：/users

// 通配符匹配
<Route path="*" element={<NotFound />} />
// 匹配：所有路径
```

**匹配优先级**：

```jsx
// 路由按顺序匹配，第一个匹配的路由会被使用
<Routes>
  <Route path="/users/:id" element={<UserProfile />} />
  <Route path="/users/new" element={<NewUser />} />
  {/* 问题：/users/new 会被 /users/:id 匹配 */}
</Routes>

// ✅ 解决：将具体路由放在前面
<Routes>
  <Route path="/users/new" element={<NewUser />} />
  <Route path="/users/:id" element={<UserProfile />} />
</Routes>
```

### 1.4 路由匹配的实现原理

**简化实现**：

```typescript
// 路由匹配的简化实现
function matchRoute(pathname: string, routePath: string): MatchResult | null {
  const pathSegments = pathname.split('/').filter(Boolean);
  const routeSegments = routePath.split('/').filter(Boolean);
  
  if (pathSegments.length !== routeSegments.length) {
    return null;
  }
  
  const params: Record<string, string> = {};
  
  for (let i = 0; i < routeSegments.length; i++) {
    const routeSegment = routeSegments[i];
    const pathSegment = pathSegments[i];
    
    if (routeSegment.startsWith(':')) {
      // 参数匹配
      const paramName = routeSegment.slice(1);
      params[paramName] = pathSegment;
    } else if (routeSegment === '*') {
      // 通配符匹配
      return { params, remaining: pathSegments.slice(i) };
    } else if (routeSegment !== pathSegment) {
      // 精确匹配失败
      return null;
    }
  }
  
  return { params };
}

// 使用
const match = matchRoute('/users/123', '/users/:id');
// 结果：{ params: { id: '123' } }
```

---

## 2. 嵌套路由设计

### 2.1 什么是嵌套路由？

**嵌套路由（Nested Routes）**：路由可以包含子路由，形成路由树。

**结构**：

```
/              → App
  /about       → About
  /users       → Users
    /users/:id → UserProfile
  /posts       → Posts
    /posts/:id → PostDetail
```

### 2.2 嵌套路由的实现

**使用 Outlet**：

```jsx
import { Routes, Route, Outlet } from 'react-router-dom';

function App() {
  return (
    <Routes>
      <Route path="/" element={<Layout />}>
        <Route index element={<Home />} />
        <Route path="about" element={<About />} />
        <Route path="users" element={<Users />}>
          <Route index element={<UserList />} />
          <Route path=":id" element={<UserProfile />} />
        </Route>
      </Route>
    </Routes>
  );
}

function Layout() {
  return (
    <div>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/users">Users</Link>
      </nav>
      <Outlet />  {/* 子路由在这里渲染 */}
    </div>
  );
}

function Users() {
  return (
    <div>
      <h1>Users</h1>
      <Outlet />  {/* 子路由在这里渲染 */}
    </div>
  );
}
```

**路由结构**：

```
/              → Layout
  /            → Home (index)
  /about       → About
  /users       → Users
    /users     → UserList (index)
    /users/:id → UserProfile
```

### 2.3 相对路径和绝对路径

**相对路径**：相对于父路由的路径。

```jsx
// 相对路径
<Route path="users" element={<Users />}>
  <Route path=":id" element={<UserProfile />} />
  {/* 实际路径：/users/:id */}
</Route>
```

**绝对路径**：从根路径开始的路径。

```jsx
// 绝对路径
<Route path="/users" element={<Users />}>
  <Route path="/users/:id" element={<UserProfile />} />
  {/* 实际路径：/users/:id */}
</Route>
```

**使用建议**：

```jsx
// ✅ 推荐：使用相对路径
<Route path="users" element={<Users />}>
  <Route path=":id" element={<UserProfile />} />
</Route>

// ❌ 不推荐：使用绝对路径（容易出错）
<Route path="/users" element={<Users />}>
  <Route path="/users/:id" element={<UserProfile />} />
</Route>
```

### 2.4 嵌套路由的最佳实践

**实践 1：清晰的层级结构**

```jsx
// ✅ 好：清晰的层级结构
<Routes>
  <Route path="/" element={<Layout />}>
    <Route index element={<Home />} />
    <Route path="dashboard" element={<Dashboard />}>
      <Route index element={<DashboardHome />} />
      <Route path="analytics" element={<Analytics />} />
      <Route path="settings" element={<Settings />} />
    </Route>
  </Route>
</Routes>
```

**实践 2：使用 index 路由**

```jsx
// ✅ 好：使用 index 路由
<Route path="users" element={<Users />}>
  <Route index element={<UserList />} />  {/* /users */}
  <Route path=":id" element={<UserProfile />} />  {/* /users/:id */}
</Route>
```

**实践 3：共享布局**

```jsx
// ✅ 好：共享布局
function DashboardLayout() {
  return (
    <div>
      <DashboardSidebar />
      <Outlet />
    </div>
  );
}

<Route path="dashboard" element={<DashboardLayout />}>
  <Route index element={<DashboardHome />} />
  <Route path="analytics" element={<Analytics />} />
  <Route path="settings" element={<Settings />} />
</Route>
```

---

## 3. 动态路由与参数

### 3.1 路由参数

**路由参数**：URL 中的动态部分。

```jsx
// 定义路由参数
<Route path="/users/:id" element={<UserProfile />} />

// 访问参数
import { useParams } from 'react-router-dom';

function UserProfile() {
  const { id } = useParams();
  return <div>User ID: {id}</div>;
}
```

**多个参数**：

```jsx
// 多个参数
<Route path="/users/:userId/posts/:postId" element={<PostDetail />} />

function PostDetail() {
  const { userId, postId } = useParams();
  return (
    <div>
      <p>User ID: {userId}</p>
      <p>Post ID: {postId}</p>
    </div>
  );
}
```

### 3.2 可选参数

**可选参数**：参数可能不存在。

```jsx
// 方式 1：使用两个路由
<Route path="/users" element={<UserList />} />
<Route path="/users/:id" element={<UserProfile />} />

// 方式 2：使用可选参数（React Router 6 不支持，需要手动处理）
function UserPage() {
  const { id } = useParams();
  
  if (id) {
    return <UserProfile id={id} />;
  }
  
  return <UserList />;
}
```

### 3.3 查询参数（Search Params）

**查询参数**：URL 中的 `?key=value` 部分。

```jsx
// URL: /users?page=1&limit=10
import { useSearchParams } from 'react-router-dom';

function UserList() {
  const [searchParams, setSearchParams] = useSearchParams();
  
  const page = searchParams.get('page') || '1';
  const limit = searchParams.get('limit') || '10';
  
  const updatePage = (newPage: string) => {
    setSearchParams({ page: newPage, limit });
  };
  
  return (
    <div>
      <p>Page: {page}</p>
      <p>Limit: {limit}</p>
      <button onClick={() => updatePage('2')}>Next Page</button>
    </div>
  );
}
```

**设置查询参数**：

```jsx
// 方式 1：使用 setSearchParams
setSearchParams({ page: '2', limit: '20' });

// 方式 2：使用 navigate
import { useNavigate } from 'react-router-dom';

const navigate = useNavigate();
navigate('/users?page=2&limit=20');

// 方式 3：保留现有参数
setSearchParams(prev => {
  prev.set('page', '2');
  return prev;
});
```

### 3.4 路由参数的类型安全

**TypeScript 支持**：

```typescript
// 定义参数类型
interface RouteParams {
  id: string;
}

function UserProfile() {
  const { id } = useParams<RouteParams>();
  
  // id 的类型是 string | undefined
  if (!id) {
    return <div>User not found</div>;
  }
  
  return <div>User ID: {id}</div>;
}
```

**多个参数的类型**：

```typescript
interface PostParams {
  userId: string;
  postId: string;
}

function PostDetail() {
  const { userId, postId } = useParams<PostParams>();
  
  // 类型安全
  return (
    <div>
      <p>User ID: {userId}</p>
      <p>Post ID: {postId}</p>
    </div>
  );
}
```

---

## 4. 路由守卫实现

### 4.1 什么是路由守卫？

**路由守卫（Route Guard）**：在路由切换前进行检查，决定是否允许访问。

**常见场景**：

1. **身份验证**：检查用户是否登录
2. **权限控制**：检查用户是否有权限
3. **数据加载**：确保数据已加载

### 4.2 身份验证守卫

**基本实现**：

```jsx
// 保护路由组件
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const isAuthenticated = useAuth();
  
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }
  
  return <>{children}</>;
}

// 使用
<Routes>
  <Route path="/login" element={<Login />} />
  <Route
    path="/dashboard"
    element={
      <ProtectedRoute>
        <Dashboard />
      </ProtectedRoute>
    }
  />
</Routes>
```

**使用自定义 Route 组件**：

```jsx
// 自定义 Route 组件
function PrivateRoute({ element, ...rest }: any) {
  const isAuthenticated = useAuth();
  
  return (
    <Route
      {...rest}
      element={isAuthenticated ? element : <Navigate to="/login" />}
    />
  );
}

// 使用（React Router v5 风格）
<Routes>
  <Route path="/login" element={<Login />} />
  <PrivateRoute path="/dashboard" element={<Dashboard />} />
</Routes>
```

### 4.3 权限控制守卫

**基于角色的权限控制**：

```jsx
// 权限守卫
function RoleProtectedRoute({
  children,
  requiredRole,
}: {
  children: React.ReactNode;
  requiredRole: string;
}) {
  const { user } = useAuth();
  
  if (!user) {
    return <Navigate to="/login" replace />;
  }
  
  if (user.role !== requiredRole) {
    return <Navigate to="/unauthorized" replace />;
  }
  
  return <>{children}</>;
}

// 使用
<Routes>
  <Route
    path="/admin"
    element={
      <RoleProtectedRoute requiredRole="admin">
        <AdminPanel />
      </RoleProtectedRoute>
    }
  />
</Routes>
```

**基于权限的访问控制**：

```jsx
// 权限检查
function hasPermission(user: User, permission: string): boolean {
  return user.permissions.includes(permission);
}

// 权限守卫
function PermissionProtectedRoute({
  children,
  permission,
}: {
  children: React.ReactNode;
  permission: string;
}) {
  const { user } = useAuth();
  
  if (!user || !hasPermission(user, permission)) {
    return <Navigate to="/unauthorized" replace />;
  }
  
  return <>{children}</>;
}
```

### 4.4 数据加载守卫

**确保数据已加载**：

```jsx
// 数据加载守卫
function DataProtectedRoute({
  children,
  loader,
}: {
  children: React.ReactNode;
  loader: () => Promise<any>;
}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    loader()
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [loader]);
  
  if (loading) {
    return <Loading />;
  }
  
  if (error) {
    return <Error error={error} />;
  }
  
  if (!data) {
    return <Navigate to="/not-found" replace />;
  }
  
  return <>{children}</>;
}
```

### 4.5 路由守卫的最佳实践

**实践 1：组合多个守卫**

```jsx
// 组合守卫
function MultiGuardRoute({
  children,
  guards,
}: {
  children: React.ReactNode;
  guards: Array<(children: React.ReactNode) => React.ReactNode>;
}) {
  return guards.reduce(
    (acc, guard) => guard(acc),
    children
  );
}

// 使用
<MultiGuardRoute
  guards={[
    (children) => <ProtectedRoute>{children}</ProtectedRoute>,
    (children) => <RoleProtectedRoute requiredRole="admin">{children}</RoleProtectedRoute>,
  ]}
>
  <AdminPanel />
</MultiGuardRoute>
```

**实践 2：使用高阶组件**

```jsx
// 高阶组件
function withAuth(Component: React.ComponentType) {
  return function AuthenticatedComponent(props: any) {
    const isAuthenticated = useAuth();
    
    if (!isAuthenticated) {
      return <Navigate to="/login" replace />;
    }
    
    return <Component {...props} />;
  };
}

// 使用
const ProtectedDashboard = withAuth(Dashboard);
```

**实践 3：使用 Context**

```jsx
// 路由守卫 Context
const RouteGuardContext = createContext({
  checkAuth: () => true,
  checkRole: (role: string) => true,
  checkPermission: (permission: string) => true,
});

// 使用
function App() {
  const { user } = useAuth();
  
  const guardContext = {
    checkAuth: () => !!user,
    checkRole: (role: string) => user?.role === role,
    checkPermission: (permission: string) =>
      user?.permissions.includes(permission),
  };
  
  return (
    <RouteGuardContext.Provider value={guardContext}>
      <Router />
    </RouteGuardContext.Provider>
  );
}
```

---

## 📝 本节要点总结

### 路由匹配原理

- **路由匹配**：根据 URL 路径决定渲染哪个组件
- **匹配规则**：精确匹配、参数匹配、通配符匹配
- **匹配优先级**：按顺序匹配，第一个匹配的路由被使用

### 嵌套路由设计

- **嵌套路由**：路由可以包含子路由，形成路由树
- **Outlet**：用于渲染子路由
- **相对路径**：推荐使用相对路径

### 动态路由与参数

- **路由参数**：使用 `:param` 匹配动态段
- **查询参数**：使用 `useSearchParams` 访问
- **类型安全**：使用 TypeScript 定义参数类型

### 路由守卫实现

- **身份验证**：检查用户是否登录
- **权限控制**：检查用户权限
- **数据加载**：确保数据已加载
- **最佳实践**：组合守卫、使用高阶组件、使用 Context

---

## 🔗 相关资源

- [React Router 官方文档](https://reactrouter.com/)
- [React Router 教程](https://reactrouter.com/en/main/start/tutorial)
- [React Router API 参考](https://reactrouter.com/en/main/route/route)

