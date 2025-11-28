# Props 深入

> Props 是 React 组件间通信的核心机制。本节深入探讨 Props 的工作原理、类型检查、高级用法及最佳实践。

---

## 一、Props 的单向数据流

### 1.1 单向数据流原理

Props 在 React 中遵循严格的单向数据流：数据从父组件流向子组件。

```
┌─────────────────────────────────────────────────────────────┐
│                    Props 单向数据流                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ParentComponent                                           │
│        │                                                    │
│        │ props = { name, onClick }                         │
│        ▼                                                    │
│   ChildComponent                                            │
│        │                                                    │
│        │ props = { title }                                 │
│        ▼                                                    │
│   GrandchildComponent                                       │
│                                                             │
│   数据只能向下流动，不能反向修改                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Props 是只读的

```jsx
// ❌ 错误：不能修改 props
function UserCard({ user }) {
  user.name = 'Modified';  // 不要这样做！
  return <h1>{user.name}</h1>;
}

// ❌ 错误：不能直接修改 props 值
function Counter({ count }) {
  count++;  // 无效操作，不会影响任何东西
  return <span>{count}</span>;
}

// ✅ 正确：通过回调函数通知父组件
function Counter({ count, onIncrement }) {
  return (
    <button onClick={onIncrement}>
      Count: {count}
    </button>
  );
}

function Parent() {
  const [count, setCount] = useState(0);
  
  return (
    <Counter 
      count={count} 
      onIncrement={() => setCount(c => c + 1)} 
    />
  );
}
```

### 1.3 Props 不可变性的源码分析

```javascript
// React 源码中，props 对象在开发模式下被冻结
if (__DEV__) {
  Object.freeze(props);
}

// 尝试修改会抛出错误（严格模式下）
function Component({ name }) {
  props.name = 'new';  // TypeError: Cannot assign to read only property
}

// 为什么 Props 必须是只读的？
// 1. 保证数据流的可预测性
// 2. 便于 React 进行变化检测（引用比较）
// 3. 支持 React 的并发特性（Concurrent Mode）
// 4. 避免子组件意外影响父组件状态
```

### 1.4 Props 传递方式

```jsx
// 1. 基本传递
<UserCard name="John" age={25} />

// 2. 表达式传递
<UserCard 
  name={user.name}
  age={calculateAge(user.birthDate)}
  isActive={status === 'active'}
/>

// 3. 展开操作符传递所有属性
const userProps = { name: 'John', age: 25, email: 'john@example.com' };
<UserCard {...userProps} />

// 4. 剩余属性收集
function UserCard({ name, ...restProps }) {
  return <div {...restProps}>{name}</div>;
}

// 5. 透传 props
function Wrapper({ children, ...props }) {
  return <div className="wrapper" {...props}>{children}</div>;
}
```

---

## 二、Props 类型检查

### 2.1 PropTypes（运行时检查）

PropTypes 提供运行时的类型检查，适用于 JavaScript 项目：

```jsx
import PropTypes from 'prop-types';

function UserCard({ name, age, email, role, friends, onUpdate }) {
  return (
    <div>
      <h1>{name}</h1>
      <p>Age: {age}</p>
      <p>Email: {email}</p>
    </div>
  );
}

UserCard.propTypes = {
  // 基本类型
  name: PropTypes.string.isRequired,
  age: PropTypes.number,
  email: PropTypes.string,
  
  // 枚举类型
  role: PropTypes.oneOf(['admin', 'user', 'guest']),
  
  // 多种类型
  id: PropTypes.oneOfType([
    PropTypes.string,
    PropTypes.number
  ]),
  
  // 数组类型
  tags: PropTypes.arrayOf(PropTypes.string),
  
  // 对象类型
  user: PropTypes.shape({
    id: PropTypes.number.isRequired,
    name: PropTypes.string.isRequired,
    email: PropTypes.string
  }),
  
  // 精确对象结构（不允许额外属性）
  config: PropTypes.exact({
    enabled: PropTypes.bool,
    count: PropTypes.number
  }),
  
  // 数组中的对象
  friends: PropTypes.arrayOf(
    PropTypes.shape({
      id: PropTypes.number.isRequired,
      name: PropTypes.string.isRequired
    })
  ),
  
  // 函数类型
  onUpdate: PropTypes.func.isRequired,
  
  // React 元素
  header: PropTypes.element,
  
  // React 节点（可渲染的任何内容）
  children: PropTypes.node,
  
  // 自定义验证器
  customProp: function(props, propName, componentName) {
    if (!/^[A-Z]/.test(props[propName])) {
      return new Error(
        `Invalid prop \`${propName}\` supplied to ` +
        `\`${componentName}\`. Must start with uppercase.`
      );
    }
  },
  
  // 自定义数组项验证
  items: PropTypes.arrayOf(function(propValue, key, componentName) {
    if (typeof propValue[key] !== 'number') {
      return new Error(
        `Invalid prop \`items[${key}]\` of type ` +
        `\`${typeof propValue[key]}\` supplied to \`${componentName}\`.`
      );
    }
  })
};

// 默认值
UserCard.defaultProps = {
  age: 0,
  role: 'user',
  tags: [],
  friends: []
};
```

### 2.2 TypeScript（编译时检查，推荐）

TypeScript 提供更强大的静态类型检查：

```tsx
// 基础接口定义
interface UserCardProps {
  name: string;
  age?: number;  // 可选属性
  email: string;
  role: 'admin' | 'user' | 'guest';
  friends: Friend[];
  onUpdate: (user: User) => void;
  children?: React.ReactNode;
}

interface Friend {
  id: number;
  name: string;
}

// 函数组件类型
function UserCard({ 
  name, 
  age = 0,  // 默认值
  email, 
  role, 
  friends, 
  onUpdate,
  children 
}: UserCardProps) {
  return (
    <div>
      <h1>{name}</h1>
      <p>Age: {age}</p>
      <p>Email: {email}</p>
      <p>Role: {role}</p>
      <ul>
        {friends.map(f => <li key={f.id}>{f.name}</li>)}
      </ul>
      {children}
    </div>
  );
}

// 使用 React.FC（可选，有争议）
const UserCard: React.FC<UserCardProps> = ({ name, age = 0 }) => {
  return <div>{name}</div>;
};

// 不推荐 React.FC 的原因：
// 1. 隐式定义 children（React 18 已移除）
// 2. 不支持泛型组件
// 3. defaultProps 处理复杂
```

### 2.3 高级 TypeScript 类型模式

```tsx
// 1. 泛型组件
interface ListProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  keyExtractor: (item: T) => string | number;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={keyExtractor(item)}>
          {renderItem(item, index)}
        </li>
      ))}
    </ul>
  );
}

// 使用
<List<User>
  items={users}
  renderItem={(user) => <span>{user.name}</span>}
  keyExtractor={(user) => user.id}
/>

// 2. 条件类型
interface BaseButtonProps {
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
}

interface LinkButtonProps extends BaseButtonProps {
  as: 'a';
  href: string;
  target?: '_blank' | '_self';
}

interface NormalButtonProps extends BaseButtonProps {
  as?: 'button';
  type?: 'button' | 'submit' | 'reset';
  onClick?: () => void;
}

type ButtonProps = LinkButtonProps | NormalButtonProps;

function Button(props: ButtonProps) {
  if (props.as === 'a') {
    const { as, size, disabled, ...linkProps } = props;
    return <a {...linkProps}>{props.children}</a>;
  }
  
  const { as, size, disabled, ...buttonProps } = props;
  return <button disabled={disabled} {...buttonProps} />;
}

// 3. 排除和选取属性
type InputProps = Omit<React.InputHTMLAttributes<HTMLInputElement>, 'size'> & {
  size: 'small' | 'medium' | 'large';
  label?: string;
};

function Input({ size, label, ...inputProps }: InputProps) {
  return (
    <div className={`input-wrapper input-${size}`}>
      {label && <label>{label}</label>}
      <input {...inputProps} />
    </div>
  );
}

// 4. 获取组件 Props 类型
type ButtonComponentProps = React.ComponentProps<typeof Button>;

// 5. 必需化可选属性
type RequiredProps<T, K extends keyof T> = T & Required<Pick<T, K>>;

interface FormProps {
  onSubmit?: () => void;
  onCancel?: () => void;
}

// onSubmit 变为必需
type SubmitableFormProps = RequiredProps<FormProps, 'onSubmit'>;
```

### 2.4 PropTypes vs TypeScript 对比

| 特性 | PropTypes | TypeScript |
|------|-----------|------------|
| 检查时机 | 运行时 | 编译时 |
| 性能影响 | 开发环境有开销 | 无运行时开销 |
| IDE 支持 | 较弱 | 强大 |
| 学习成本 | 低 | 中高 |
| 类型表达能力 | 有限 | 强大 |
| 错误提示 | 控制台警告 | 编译错误 |
| 生产环境 | 通常移除 | 类型被擦除 |

**推荐**：新项目使用 TypeScript，老项目可保留 PropTypes 或逐步迁移。

---

## 三、children props 的高级用法

### 3.1 children 的基本用法

```jsx
// children 是特殊的 prop，代表组件的子内容
function Container({ children }) {
  return <div className="container">{children}</div>;
}

// 使用
<Container>
  <h1>Title</h1>
  <p>Content</p>
</Container>

// 等价于
<Container children={<><h1>Title</h1><p>Content</p></>} />
```

### 3.2 children 的类型

```tsx
// children 可以是多种类型
interface Props {
  children: React.ReactNode;  // 最通用的类型
}

// React.ReactNode 包括：
// - React.ReactElement（JSX 元素）
// - string
// - number
// - boolean（不渲染）
// - null | undefined（不渲染）
// - React.ReactNode[]（数组）

// 更具体的类型
interface StrictProps {
  // 必须是单个元素
  children: React.ReactElement;
  
  // 必须是元素数组
  children: React.ReactElement[];
  
  // 必须是字符串
  children: string;
  
  // 函数作为 children（Render Props）
  children: (data: DataType) => React.ReactNode;
}
```

### 3.3 操作 children

```jsx
import React, { Children, cloneElement, isValidElement } from 'react';

// 1. 遍历 children
function List({ children }) {
  return (
    <ul>
      {Children.map(children, (child, index) => (
        <li key={index}>{child}</li>
      ))}
    </ul>
  );
}

// 2. 统计 children 数量
function CountedContainer({ children }) {
  const count = Children.count(children);
  return (
    <div>
      <p>Contains {count} children</p>
      {children}
    </div>
  );
}

// 3. 只允许单个 child
function SingleChildContainer({ children }) {
  const child = Children.only(children);  // 多个会抛错
  return <div>{child}</div>;
}

// 4. 克隆并修改 children
function EnhancedContainer({ children }) {
  return (
    <div>
      {Children.map(children, child => {
        if (isValidElement(child)) {
          // 克隆元素并添加新的 props
          return cloneElement(child, {
            className: `${child.props.className || ''} enhanced`,
            'data-enhanced': true
          });
        }
        return child;
      })}
    </div>
  );
}

// 5. 将 children 转换为数组
function ReversedContainer({ children }) {
  const childArray = Children.toArray(children);
  return <div>{childArray.reverse()}</div>;
}
```

### 3.4 Render Props 模式

children 也可以是一个函数，这就是 Render Props 模式：

```jsx
// 传统的 Render Props
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  
  useEffect(() => {
    const handleMove = (e) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };
    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);
  
  return render(position);
}

<MouseTracker render={({ x, y }) => <p>Mouse at ({x}, {y})</p>} />

// 使用 children 作为函数（更常见）
function MouseTracker({ children }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  // ... 同上
  return children(position);
}

<MouseTracker>
  {({ x, y }) => <p>Mouse at ({x}, {y})</p>}
</MouseTracker>

// 实际应用：数据获取
function DataFetcher({ url, children }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [url]);
  
  return children({ data, loading, error });
}

<DataFetcher url="/api/users">
  {({ data, loading, error }) => {
    if (loading) return <Spinner />;
    if (error) return <Error message={error} />;
    return <UserList users={data} />;
  }}
</DataFetcher>
```

### 3.5 插槽模式（Named Slots）

```jsx
// 使用多个 props 实现具名插槽
function Layout({ header, sidebar, content, footer }) {
  return (
    <div className="layout">
      <header className="header">{header}</header>
      <aside className="sidebar">{sidebar}</aside>
      <main className="content">{content}</main>
      <footer className="footer">{footer}</footer>
    </div>
  );
}

<Layout
  header={<Header />}
  sidebar={<Navigation />}
  content={<ArticleList />}
  footer={<Footer />}
/>

// 使用复合组件模式
function Card({ children }) {
  return <div className="card">{children}</div>;
}

Card.Header = function CardHeader({ children }) {
  return <div className="card-header">{children}</div>;
};

Card.Body = function CardBody({ children }) {
  return <div className="card-body">{children}</div>;
};

Card.Footer = function CardFooter({ children }) {
  return <div className="card-footer">{children}</div>;
};

// 使用
<Card>
  <Card.Header>Title</Card.Header>
  <Card.Body>Content goes here</Card.Body>
  <Card.Footer>
    <button>OK</button>
  </Card.Footer>
</Card>
```

---

## 四、默认 Props 与必需 Props

### 4.1 函数组件中的默认值

```jsx
// 方式一：ES6 解构默认值（推荐）
function Button({ 
  variant = 'primary',
  size = 'medium',
  disabled = false,
  children 
}) {
  return (
    <button 
      className={`btn btn-${variant} btn-${size}`}
      disabled={disabled}
    >
      {children}
    </button>
  );
}

// 方式二：defaultProps（不推荐用于函数组件）
Button.defaultProps = {
  variant: 'primary',
  size: 'medium',
  disabled: false
};

// TypeScript 中的默认值
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  children: React.ReactNode;
}

function Button({ 
  variant = 'primary',
  size = 'medium',
  disabled = false,
  children 
}: ButtonProps) {
  // ...
}
```

### 4.2 类组件中的默认值

```jsx
class Button extends Component {
  // 方式一：静态属性
  static defaultProps = {
    variant: 'primary',
    size: 'medium',
    disabled: false
  };
  
  render() {
    const { variant, size, disabled, children } = this.props;
    return (
      <button className={`btn btn-${variant} btn-${size}`} disabled={disabled}>
        {children}
      </button>
    );
  }
}

// 方式二：外部定义
Button.defaultProps = {
  variant: 'primary',
  size: 'medium'
};
```

### 4.3 默认值与 undefined/null 的处理

```jsx
// 解构默认值只在 undefined 时生效
function Component({ value = 'default' }) {
  console.log(value);
}

<Component />                // 'default'
<Component value={undefined} />  // 'default'
<Component value={null} />   // null（不会使用默认值！）
<Component value="" />       // ''
<Component value={0} />      // 0
<Component value={false} />  // false

// 处理 null 的情况
function Component({ value }) {
  const actualValue = value ?? 'default';  // null 和 undefined 都使用默认值
  // 或
  const actualValue = value || 'default';  // 所有 falsy 值都使用默认值
}
```

### 4.4 必需 Props 的强制检查

```tsx
// TypeScript：必需属性不加 ?
interface Props {
  id: string;              // 必需
  name: string;            // 必需
  description?: string;    // 可选
}

// 运行时检查（开发环境）
function Component({ id, name }) {
  if (process.env.NODE_ENV === 'development') {
    if (!id) {
      console.error('Component: id is required');
    }
    if (!name) {
      console.error('Component: name is required');
    }
  }
  
  return <div>{name}</div>;
}
```

---

## 五、Props 最佳实践

### 5.1 Props 命名规范

```jsx
// 1. 使用清晰描述性的名称
// ❌
<Button c="red" s="lg" d={true} />
// ✅
<Button color="red" size="large" disabled={true} />

// 2. 布尔属性使用 is/has/can/should 前缀
<Modal isOpen={true} />
<User hasAvatar={true} />
<Button canSubmit={true} />
<Form shouldValidate={true} />

// 3. 事件处理使用 on 前缀
<Button onClick={handleClick} />
<Input onChange={handleChange} />
<Form onSubmit={handleSubmit} />

// 4. 渲染函数使用 render 前缀
<List renderItem={(item) => <Item {...item} />} />
<Table renderHeader={() => <Header />} />

// 5. 组件/元素类型的 props 使用 Component/Element 后缀
<Route component={HomePage} />
<Layout headerElement={<Header />} />
```

### 5.2 避免过度传递 Props

```jsx
// ❌ Props 钻透问题
function App({ user }) {
  return <Layout user={user} />;
}

function Layout({ user }) {
  return <Sidebar user={user} />;
}

function Sidebar({ user }) {
  return <UserInfo user={user} />;
}

function UserInfo({ user }) {
  return <div>{user.name}</div>;
}

// ✅ 解决方案一：组件组合
function App({ user }) {
  return (
    <Layout>
      <Sidebar>
        <UserInfo user={user} />
      </Sidebar>
    </Layout>
  );
}

// ✅ 解决方案二：Context
const UserContext = createContext(null);

function App({ user }) {
  return (
    <UserContext.Provider value={user}>
      <Layout />
    </UserContext.Provider>
  );
}

function UserInfo() {
  const user = useContext(UserContext);
  return <div>{user.name}</div>;
}
```

### 5.3 Props 解构最佳实践

```jsx
// 1. 在参数中解构
function UserCard({ name, age, email }) {
  return (
    <div>
      <h1>{name}</h1>
      <p>{age}</p>
      <p>{email}</p>
    </div>
  );
}

// 2. 分离关注点
function UserCard({ name, age, email, ...wrapperProps }) {
  return (
    <div {...wrapperProps}>
      <h1>{name}</h1>
    </div>
  );
}

// 3. 重命名解构
function UserCard({ userName: name, userAge: age }) {
  return <div>{name} - {age}</div>;
}

// 4. 嵌套解构（谨慎使用）
function UserCard({ user: { name, age } }) {
  return <div>{name} - {age}</div>;
}

// 5. 复杂 props 的处理
function ComplexComponent(props) {
  const {
    // 基础属性
    id,
    name,
    
    // 样式相关
    className,
    style,
    
    // 事件处理
    onClick,
    onHover,
    
    // 子组件
    children,
    
    // 其他
    ...restProps
  } = props;
  
  return (
    <div 
      id={id}
      className={className}
      style={style}
      onClick={onClick}
      {...restProps}
    >
      {children}
    </div>
  );
}
```

### 5.4 Props 的性能考虑

```jsx
// ❌ 每次渲染创建新对象，导致子组件重新渲染
function Parent() {
  return (
    <Child 
      style={{ color: 'red' }}
      data={{ id: 1 }}
      onClick={() => console.log('click')}
    />
  );
}

// ✅ 提取到组件外部或使用 useMemo/useCallback
const style = { color: 'red' };
const data = { id: 1 };

function Parent() {
  const handleClick = useCallback(() => {
    console.log('click');
  }, []);
  
  const memoizedData = useMemo(() => ({ id: 1 }), []);
  
  return (
    <Child 
      style={style}
      data={memoizedData}
      onClick={handleClick}
    />
  );
}

// ✅ 子组件使用 memo 进行优化
const Child = memo(function Child({ style, data, onClick }) {
  return <div style={style} onClick={onClick}>{data.id}</div>;
});
```

---

## 六、特殊 Props

### 6.1 key 和 ref

`key` 和 `ref` 是特殊的 props，不会传递给组件：

```jsx
function Child({ key, ref }) {
  console.log(key);  // undefined
  console.log(ref);  // undefined
  return <div />;
}

<Child key="unique" ref={myRef} />

// 如何在组件内部获取 key？
// 答：作为单独的 prop 传递
<Child key="unique" itemKey="unique" />

// 如何转发 ref？
const Child = forwardRef(function Child(props, ref) {
  return <div ref={ref}>{props.children}</div>;
});
```

### 6.2 dangerouslySetInnerHTML

```jsx
function RawHTML({ html }) {
  return (
    <div dangerouslySetInnerHTML={{ __html: html }} />
  );
}

// ⚠️ XSS 风险！确保内容已消毒
import DOMPurify from 'dompurify';

function SafeHTML({ html }) {
  const sanitizedHTML = DOMPurify.sanitize(html);
  return (
    <div dangerouslySetInnerHTML={{ __html: sanitizedHTML }} />
  );
}
```

### 6.3 suppressHydrationWarning

```jsx
// 服务端和客户端渲染内容可能不同时使用
function Timestamp() {
  return (
    <time suppressHydrationWarning>
      {new Date().toISOString()}
    </time>
  );
}
```

---

## 练习题

1. **实践题**：实现一个支持多种类型 children 的 Tooltip 组件
2. **类型题**：为一个复杂表单组件编写完整的 TypeScript 类型定义
3. **优化题**：分析并优化一个存在 Props 性能问题的组件
4. **设计题**：设计一个使用复合组件模式的 Tabs 组件

---

*下一节：State 状态管理基础*

