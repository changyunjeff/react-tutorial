# React 事件系统

> 深入理解 React 合成事件机制，从源码层面剖析事件处理的核心原理

---

## 📚 本节目录

1. [合成事件（SyntheticEvent）机制](#1-合成事件syntheticevent机制)
2. [事件委托与事件池](#2-事件委托与事件池)
3. [原生事件与合成事件的交互](#3-原生事件与合成事件的交互)
4. [事件冒泡与阻止默认行为](#4-事件冒泡与阻止默认行为)
5. [源码深入：事件系统实现原理](#5-源码深入事件系统实现原理)

---

## 1. 合成事件（SyntheticEvent）机制

### 1.1 什么是合成事件

React 的合成事件（SyntheticEvent）是一个跨浏览器的原生事件包装器。它拥有与浏览器原生事件相同的接口，包括 `stopPropagation()` 和 `preventDefault()`，但底层实现完全不同。

```jsx
function Button() {
  const handleClick = (event) => {
    // event 是 SyntheticEvent，不是原生 Event
    console.log(event);                    // SyntheticBaseEvent
    console.log(event.nativeEvent);        // 原生 MouseEvent
    console.log(event.type);               // 'click'
    console.log(event.target);             // DOM 元素
    console.log(event.currentTarget);      // DOM 元素
  };

  return <button onClick={handleClick}>点击我</button>;
}
```

### 1.2 为什么需要合成事件

React 设计合成事件系统有以下几个核心目的：

#### 1. 跨浏览器兼容性

不同浏览器的事件实现存在差异，React 通过合成事件抹平了这些差异：

```jsx
// 不同浏览器的事件差异示例
// 原生方式需要处理兼容性
element.addEventListener('click', function(e) {
  // IE 使用 window.event
  e = e || window.event;
  // IE 使用 srcElement
  var target = e.target || e.srcElement;
  // IE 使用 returnValue
  e.preventDefault ? e.preventDefault() : (e.returnValue = false);
});

// React 合成事件 - 无需关心兼容性
function Button() {
  const handleClick = (e) => {
    e.preventDefault();  // 所有浏览器一致
    console.log(e.target);  // 所有浏览器一致
  };
  return <button onClick={handleClick}>Click</button>;
}
```

#### 2. 统一的事件对象接口

合成事件提供了统一的 API 接口：

```jsx
// SyntheticEvent 的核心属性
interface SyntheticEvent<T = Element, E = Event> {
  bubbles: boolean;              // 是否冒泡
  cancelable: boolean;           // 是否可取消
  currentTarget: T;              // 当前处理事件的元素
  defaultPrevented: boolean;     // 是否已阻止默认行为
  eventPhase: number;            // 事件阶段
  isTrusted: boolean;            // 是否由用户触发
  nativeEvent: E;                // 原生事件对象
  target: EventTarget;           // 触发事件的元素
  timeStamp: number;             // 事件时间戳
  type: string;                  // 事件类型
  
  preventDefault(): void;         // 阻止默认行为
  stopPropagation(): void;       // 阻止冒泡
  isPropagationStopped(): boolean;
  persist(): void;               // 保持事件对象（React 17 前需要）
}
```

#### 3. 性能优化

通过事件委托机制，React 只需在根节点上绑定少量事件监听器，而非为每个元素都绑定：

```jsx
// 传统方式：每个按钮都绑定事件
function TraditionalButtons() {
  useEffect(() => {
    // 假设有 1000 个按钮，需要 1000 个事件监听器
    document.querySelectorAll('.btn').forEach(btn => {
      btn.addEventListener('click', handleClick);
    });
  }, []);
}

// React 方式：事件委托到根节点
function ReactButtons() {
  // 无论多少个按钮，都只有一个事件监听器在根节点
  return (
    <div>
      {Array(1000).fill(0).map((_, i) => (
        <button key={i} onClick={handleClick}>按钮 {i}</button>
      ))}
    </div>
  );
}
```

### 1.3 合成事件的类型

React 支持多种类型的合成事件，每种都有特定的属性：

```jsx
// 鼠标事件
function MouseEvents() {
  const handleMouseMove = (e: React.MouseEvent) => {
    console.log(`坐标: (${e.clientX}, ${e.clientY})`);
    console.log(`按键: ${e.button}`);  // 0=左键, 1=中键, 2=右键
  };
  
  return <div onMouseMove={handleMouseMove}>移动鼠标</div>;
}

// 键盘事件
function KeyboardEvents() {
  const handleKeyDown = (e: React.KeyboardEvent) => {
    console.log(`键码: ${e.keyCode}`);
    console.log(`按键: ${e.key}`);
    console.log(`Ctrl: ${e.ctrlKey}`);
    console.log(`Shift: ${e.shiftKey}`);
    
    if (e.key === 'Enter' && e.ctrlKey) {
      console.log('Ctrl + Enter 被按下');
    }
  };
  
  return <input onKeyDown={handleKeyDown} />;
}

// 焦点事件
function FocusEvents() {
  const handleFocus = (e: React.FocusEvent) => {
    console.log('获得焦点:', e.target);
    console.log('失去焦点的元素:', e.relatedTarget);
  };
  
  return <input onFocus={handleFocus} />;
}

// 表单事件
function FormEvents() {
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    console.log('输入值:', e.target.value);
  };
  
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log('表单提交');
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} />
      <button type="submit">提交</button>
    </form>
  );
}

// 触摸事件
function TouchEvents() {
  const handleTouch = (e: React.TouchEvent) => {
    const touch = e.touches[0];
    console.log(`触摸位置: (${touch.clientX}, ${touch.clientY})`);
  };
  
  return <div onTouchStart={handleTouch}>触摸区域</div>;
}
```

---

## 2. 事件委托与事件池

### 2.1 事件委托机制

React 使用事件委托将所有事件统一绑定到容器节点上（React 17+ 绑定到 root 容器，React 16 绑定到 document）。

#### React 16 vs React 17+ 的事件委托变化

```jsx
// React 16: 事件委托到 document
// 所有 React 应用共享同一个 document，可能产生冲突

// React 17+: 事件委托到 root 容器
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
// 事件现在绑定到 #root 元素，而非 document
```

这个改变的意义：

```jsx
// 场景：页面中存在多个 React 应用
// React 16 的问题
function App1() {
  return (
    <div onClick={(e) => e.stopPropagation()}>
      App1
    </div>
  );
}

function App2() {
  return (
    <div onClick={() => console.log('App2 clicked')}>
      App2
    </div>
  );
}

// React 16: 两个应用的事件都委托到 document
// stopPropagation 可能影响另一个应用

// React 17+: 事件委托到各自的 root 容器
// 应用之间相互隔离
```

#### 事件委托的工作流程

```jsx
// 事件委托流程图解
/*
用户点击按钮
     ↓
浏览器触发原生 click 事件
     ↓
事件冒泡到 root 容器
     ↓
React 捕获事件，创建 SyntheticEvent
     ↓
React 根据 target 找到对应的 Fiber 节点
     ↓
从 Fiber 节点向上收集所有事件处理函数
     ↓
按照冒泡/捕获顺序执行事件处理函数
     ↓
事件对象被回收到事件池（React 17 前）
*/

function DelegationDemo() {
  return (
    <div onClick={() => console.log('父元素')}>
      <button onClick={() => console.log('按钮')}>
        点击
      </button>
    </div>
  );
}

// 点击按钮后的执行顺序：
// 1. 原生事件从 button 冒泡到 root
// 2. React 在 root 捕获到事件
// 3. React 找到 button 对应的 Fiber
// 4. 收集路径上的所有 onClick：[button的onClick, div的onClick]
// 5. 模拟冒泡：先执行 button 的 onClick，再执行 div 的 onClick
```

### 2.2 事件池机制（React 16 及之前）

React 16 及之前版本使用事件池来复用事件对象，以减少内存分配。

```jsx
// React 16 的事件池问题
function OldReactEvent() {
  const handleClick = (e) => {
    console.log(e.type);  // 'click' - 正常

    setTimeout(() => {
      console.log(e.type);  // null - 事件对象已被回收！
    }, 0);

    // 必须调用 persist() 保留事件对象
    e.persist();
    setTimeout(() => {
      console.log(e.type);  // 'click' - 正常
    }, 0);
  };
  
  return <button onClick={handleClick}>Click</button>;
}

// React 17+ 移除了事件池
function ModernReactEvent() {
  const handleClick = (e) => {
    console.log(e.type);  // 'click'

    setTimeout(() => {
      console.log(e.type);  // 'click' - 正常，无需 persist()
    }, 0);
  };
  
  return <button onClick={handleClick}>Click</button>;
}
```

#### 事件池的源码实现原理（React 16）

```javascript
// React 16 事件池简化实现
const EVENT_POOL_SIZE = 10;

class SyntheticEvent {
  static eventPool = [];
  
  // 从事件池获取或创建事件对象
  static getPooled(nativeEvent) {
    if (this.eventPool.length) {
      const instance = this.eventPool.pop();
      instance.init(nativeEvent);
      return instance;
    }
    return new this(nativeEvent);
  }
  
  // 释放事件对象到事件池
  static release(event) {
    event.destructor();
    if (this.eventPool.length < EVENT_POOL_SIZE) {
      this.eventPool.push(event);
    }
  }
  
  // 清空事件对象属性
  destructor() {
    this.type = null;
    this.target = null;
    this.currentTarget = null;
    this.nativeEvent = null;
    // ... 清空所有属性
  }
  
  // 阻止事件对象被回收
  persist() {
    this.isPersistent = true;
  }
}
```

---

## 3. 原生事件与合成事件的交互

### 3.1 混合使用的场景与问题

有时我们需要同时使用原生事件和 React 合成事件，理解它们的执行顺序至关重要：

```jsx
function MixedEvents() {
  const buttonRef = useRef(null);
  
  useEffect(() => {
    const button = buttonRef.current;
    
    // 原生事件 - 捕获阶段
    button.addEventListener('click', () => {
      console.log('原生捕获');
    }, true);
    
    // 原生事件 - 冒泡阶段
    button.addEventListener('click', () => {
      console.log('原生冒泡');
    }, false);
    
    // document 级别的原生事件
    document.addEventListener('click', () => {
      console.log('document 原生');
    });
    
    return () => {
      // 清理事件监听
    };
  }, []);
  
  return (
    <div onClick={() => console.log('React 父元素')}>
      <button 
        ref={buttonRef}
        onClick={() => console.log('React 按钮')}
      >
        点击测试
      </button>
    </div>
  );
}

// 点击按钮后的执行顺序 (React 17+):
// 1. 原生捕获
// 2. 原生冒泡
// 3. React 按钮
// 4. React 父元素
// 5. document 原生
```

### 3.2 事件执行顺序图解

```
                          ┌─────────────────────────────────────────┐
                          │             Document                     │
                          │  ┌─────────────────────────────────────┐ │
                          │  │           Root Container             │ │
                          │  │  ┌─────────────────────────────────┐ │ │
                          │  │  │              Div                 │ │ │
                          │  │  │  ┌─────────────────────────────┐ │ │ │
                          │  │  │  │           Button             │ │ │ │
                          │  │  │  └─────────────────────────────┘ │ │ │
                          │  │  └─────────────────────────────────┘ │ │
                          │  └─────────────────────────────────────┘ │
                          └─────────────────────────────────────────┘

事件执行顺序:
1. 捕获阶段（原生）:   Document → Root → Div → Button
2. 目标阶段（原生）:   Button 上的原生监听器
3. 冒泡阶段（原生）:   Button → Div → Root
4. React 处理:        Root 捕获事件，执行 React 事件处理器
5. 继续冒泡（原生）:   Root → Document
```

### 3.3 阻止事件传播的影响

```jsx
function StopPropagationDemo() {
  const buttonRef = useRef(null);
  
  useEffect(() => {
    const button = buttonRef.current;
    
    button.addEventListener('click', (e) => {
      // 在原生事件中阻止冒泡
      e.stopPropagation();
      console.log('原生事件 - 阻止冒泡');
    });
  }, []);
  
  return (
    <button 
      ref={buttonRef}
      onClick={() => console.log('React 事件')}  // 不会执行！
    >
      点击
    </button>
  );
}

// 原因：原生事件先于 React 事件执行
// stopPropagation 阻止了事件冒泡到 root 容器
// React 无法捕获到事件，合成事件处理器不会执行
```

### 3.4 正确混合使用的模式

```jsx
function CorrectMixedUsage() {
  const modalRef = useRef(null);
  const [isOpen, setIsOpen] = useState(false);
  
  useEffect(() => {
    if (!isOpen) return;
    
    // 点击遮罩层外部关闭弹窗
    const handleClickOutside = (e) => {
      if (modalRef.current && !modalRef.current.contains(e.target)) {
        setIsOpen(false);
      }
    };
    
    // 使用 mousedown 而非 click，避免与 React click 冲突
    document.addEventListener('mousedown', handleClickOutside);
    
    return () => {
      document.removeEventListener('mousedown', handleClickOutside);
    };
  }, [isOpen]);
  
  return (
    <>
      <button onClick={() => setIsOpen(true)}>打开弹窗</button>
      {isOpen && (
        <div className="modal-overlay">
          <div ref={modalRef} className="modal">
            <button onClick={() => setIsOpen(false)}>关闭</button>
            弹窗内容
          </div>
        </div>
      )}
    </>
  );
}
```

---

## 4. 事件冒泡与阻止默认行为

### 4.1 事件冒泡与捕获

React 支持在捕获阶段处理事件，通过在事件名后添加 `Capture` 后缀：

```jsx
function CaptureDemo() {
  return (
    <div 
      onClickCapture={() => console.log('div 捕获')}
      onClick={() => console.log('div 冒泡')}
    >
      <button 
        onClickCapture={() => console.log('button 捕获')}
        onClick={() => console.log('button 冒泡')}
      >
        点击
      </button>
    </div>
  );
}

// 执行顺序：
// 1. div 捕获
// 2. button 捕获
// 3. button 冒泡
// 4. div 冒泡
```

### 4.2 阻止事件传播

```jsx
function StopPropagationExamples() {
  const handleParentClick = () => {
    console.log('父元素被点击');
  };
  
  const handleChildClick = (e) => {
    e.stopPropagation();  // 阻止冒泡到父元素
    console.log('子元素被点击');
  };
  
  return (
    <div onClick={handleParentClick}>
      <button onClick={handleChildClick}>
        点击我
      </button>
    </div>
  );
}

// 只输出：子元素被点击
// 父元素的 onClick 不会执行
```

#### 使用场景：阻止事件冒泡

```jsx
// 场景1：下拉菜单中的按钮
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <div 
      className="dropdown"
      onClick={() => setIsOpen(!isOpen)}
    >
      <span>菜单</span>
      {isOpen && (
        <div className="menu">
          <button 
            onClick={(e) => {
              e.stopPropagation();  // 不触发 dropdown 的 onClick
              console.log('删除');
            }}
          >
            删除
          </button>
        </div>
      )}
    </div>
  );
}

// 场景2：可点击的卡片中的按钮
function Card() {
  const handleCardClick = () => {
    console.log('进入详情页');
  };
  
  const handleButtonClick = (e) => {
    e.stopPropagation();  // 不跳转详情页
    console.log('点赞');
  };
  
  return (
    <div className="card" onClick={handleCardClick}>
      <h3>文章标题</h3>
      <p>文章内容...</p>
      <button onClick={handleButtonClick}>点赞</button>
    </div>
  );
}
```

### 4.3 阻止默认行为

```jsx
function PreventDefaultExamples() {
  // 阻止表单提交的页面刷新
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('表单提交');
  };
  
  // 阻止链接跳转
  const handleLinkClick = (e) => {
    e.preventDefault();
    console.log('链接被点击，但不跳转');
  };
  
  // 阻止右键菜单
  const handleContextMenu = (e) => {
    e.preventDefault();
    console.log('显示自定义菜单');
  };
  
  return (
    <div>
      <form onSubmit={handleSubmit}>
        <button type="submit">提交</button>
      </form>
      
      <a href="https://google.com" onClick={handleLinkClick}>
        点击不跳转
      </a>
      
      <div onContextMenu={handleContextMenu}>
        右键点击
      </div>
    </div>
  );
}
```

### 4.4 事件处理函数的返回值

在 React 中，不能通过 `return false` 来阻止默认行为，必须显式调用 `preventDefault()`：

```jsx
// ❌ 错误：return false 不起作用
function WrongWay() {
  const handleClick = () => {
    return false;  // 不会阻止默认行为！
  };
  
  return <a href="/" onClick={handleClick}>链接</a>;
}

// ✅ 正确：使用 preventDefault
function RightWay() {
  const handleClick = (e) => {
    e.preventDefault();  // 正确阻止默认行为
  };
  
  return <a href="/" onClick={handleClick}>链接</a>;
}
```

---

## 5. 源码深入：事件系统实现原理

### 5.1 React 事件系统架构

React 事件系统主要由以下几个部分组成：

```
┌─────────────────────────────────────────────────────────────────┐
│                      React 事件系统架构                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐    ┌──────────────────┐                   │
│  │   事件注册模块     │    │   事件分发模块     │                   │
│  │                  │    │                  │                   │
│  │  - 注册事件名称    │    │  - 事件监听       │                   │
│  │  - 事件优先级     │    │  - 事件分发       │                   │
│  │  - 事件插件      │    │  - 事件冒泡模拟    │                   │
│  └──────────────────┘    └──────────────────┘                   │
│                                                                  │
│  ┌──────────────────┐    ┌──────────────────┐                   │
│  │   事件合成模块     │    │   事件执行模块     │                   │
│  │                  │    │                  │                   │
│  │  - 创建合成事件    │    │  - 收集监听器     │                   │
│  │  - 事件属性标准化  │    │  - 按顺序执行     │                   │
│  │  - 事件池管理     │    │  - 批量更新      │                   │
│  └──────────────────┘    └──────────────────┘                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 事件注册源码分析

当 React 渲染 JSX 时，会处理事件 props：

```javascript
// 简化的事件注册逻辑
// packages/react-dom/src/client/ReactDOMComponent.js

function setInitialDOMProperties(
  tag,
  domElement,
  rootContainerElement,
  nextProps
) {
  for (const propKey in nextProps) {
    const nextProp = nextProps[propKey];
    
    if (registrationNameDependencies.hasOwnProperty(propKey)) {
      // 这是一个事件属性
      // 如 onClick, onChange 等
      ensureListeningTo(rootContainerElement, propKey, domElement);
    } else if (propKey === 'style') {
      // 处理样式
    } else if (propKey === 'children') {
      // 处理子元素
    } else {
      // 处理其他属性
      setValueForProperty(domElement, propKey, nextProp);
    }
  }
}

// 确保事件被监听
function ensureListeningTo(rootContainerElement, registrationName, domElement) {
  // 获取对应的原生事件名
  const dependencies = registrationNameDependencies[registrationName];
  
  for (let i = 0; i < dependencies.length; i++) {
    const dependency = dependencies[i];
    // 在 root 容器上注册监听
    listenToNativeEvent(dependency, rootContainerElement);
  }
}
```

### 5.3 事件监听与分发

```javascript
// 简化的事件监听逻辑
// packages/react-dom/src/events/ReactDOMEventListener.js

function listenToNativeEvent(domEventName, target) {
  // 避免重复监听
  const listenerSet = getEventListenerSet(target);
  const listenerSetKey = getListenerSetKey(domEventName);
  
  if (listenerSet.has(listenerSetKey)) {
    return;
  }
  
  listenerSet.add(listenerSetKey);
  
  // 创建统一的事件监听器
  const listener = createEventListenerWrapperWithPriority(
    target,
    domEventName,
    eventSystemFlags
  );
  
  // 绑定到 target（React 17+ 是 root 容器）
  target.addEventListener(domEventName, listener, capture);
}

// 根据事件类型创建不同优先级的监听器
function createEventListenerWrapperWithPriority(target, domEventName, flags) {
  const eventPriority = getEventPriorityForPluginSystem(domEventName);
  
  switch (eventPriority) {
    case DiscreteEventPriority:
      // 离散事件：click, input, focus 等
      return dispatchDiscreteEvent.bind(null, domEventName, flags, target);
    case ContinuousEventPriority:
      // 连续事件：scroll, drag, mousemove 等
      return dispatchContinuousEvent.bind(null, domEventName, flags, target);
    default:
      // 默认优先级
      return dispatchEvent.bind(null, domEventName, flags, target);
  }
}
```

### 5.4 事件分发流程

```javascript
// 事件分发的核心逻辑
function dispatchEvent(domEventName, eventSystemFlags, targetContainer, nativeEvent) {
  // 1. 找到事件触发的目标 DOM 节点
  const nativeEventTarget = getEventTarget(nativeEvent);
  
  // 2. 通过 DOM 节点找到对应的 Fiber 节点
  const targetInst = getClosestInstanceFromNode(nativeEventTarget);
  
  // 3. 进入 React 批量更新模式
  batchedUpdates(() => {
    // 4. 分发事件到 React 事件系统
    dispatchEventForPluginEventSystem(
      domEventName,
      eventSystemFlags,
      nativeEvent,
      targetInst,
      targetContainer
    );
  });
}

function dispatchEventForPluginEventSystem(
  domEventName,
  eventSystemFlags,
  nativeEvent,
  targetInst,
  targetContainer
) {
  // 5. 创建合成事件
  const syntheticEvent = createSyntheticEvent(domEventName, nativeEvent);
  
  // 6. 收集从目标节点到 root 的所有事件处理函数
  const dispatchQueue = [];
  extractEvents(
    dispatchQueue,
    domEventName,
    targetInst,
    nativeEvent,
    nativeEventTarget,
    eventSystemFlags,
    targetContainer
  );
  
  // 7. 按顺序执行事件处理函数
  processDispatchQueue(dispatchQueue, eventSystemFlags);
}
```

### 5.5 收集事件监听器

```javascript
// 收集事件监听器的逻辑
function extractEvents(
  dispatchQueue,
  domEventName,
  targetInst,
  nativeEvent,
  nativeEventTarget,
  eventSystemFlags,
  targetContainer
) {
  // 获取 React 事件名
  const reactName = topLevelEventsToReactNames.get(domEventName);
  const listeners = [];
  
  // 从目标 Fiber 向上遍历，收集所有监听器
  let instance = targetInst;
  while (instance !== null) {
    const { stateNode, tag } = instance;
    
    if (tag === HostComponent && stateNode !== null) {
      // 获取该节点上的事件处理函数
      const listener = getListener(instance, reactName);
      
      if (listener != null) {
        listeners.push({
          instance,
          listener,
          currentTarget: stateNode
        });
      }
    }
    
    instance = instance.return;  // 向上遍历
  }
  
  if (listeners.length > 0) {
    dispatchQueue.push({
      event: syntheticEvent,
      listeners
    });
  }
}
```

### 5.6 事件优先级

React 17+ 将事件分为不同优先级，与 Concurrent Mode 配合：

```javascript
// 事件优先级定义
const DiscreteEventPriority = 1;      // 离散事件：最高优先级
const ContinuousEventPriority = 4;    // 连续事件：较低优先级
const DefaultEventPriority = 16;      // 默认优先级

// 不同事件的优先级映射
function getEventPriorityForPluginSystem(domEventName) {
  switch (domEventName) {
    // 离散事件 - 用户交互相关，需要立即响应
    case 'click':
    case 'keydown':
    case 'keyup':
    case 'mousedown':
    case 'mouseup':
    case 'input':
    case 'change':
    case 'focus':
    case 'blur':
      return DiscreteEventPriority;
    
    // 连续事件 - 频繁触发，可以合并处理
    case 'scroll':
    case 'drag':
    case 'dragover':
    case 'mousemove':
    case 'mouseenter':
    case 'mouseleave':
    case 'touchmove':
    case 'wheel':
      return ContinuousEventPriority;
    
    default:
      return DefaultEventPriority;
  }
}
```

---

## 📝 本节要点总结

### 核心概念

1. **合成事件**：React 对原生事件的跨浏览器包装，提供统一的 API
2. **事件委托**：所有事件委托到 root 容器（React 17+），减少内存占用
3. **事件池**：React 16 使用事件池复用对象，React 17+ 已移除
4. **事件优先级**：React 17+ 将事件分为不同优先级，配合 Concurrent Mode

### 常见陷阱

1. 原生事件 `stopPropagation` 会阻止 React 事件执行
2. React 16 中异步访问事件对象需要 `e.persist()`
3. `return false` 不能阻止默认行为，必须使用 `e.preventDefault()`

### 性能考虑

1. 事件委托机制天然具有性能优势
2. 避免在渲染中创建新的事件处理函数
3. 使用 `useCallback` 缓存事件处理函数

```jsx
// ❌ 每次渲染创建新函数
function Bad() {
  return <button onClick={() => doSomething()}>Click</button>;
}

// ✅ 使用 useCallback 缓存
function Good() {
  const handleClick = useCallback(() => {
    doSomething();
  }, []);
  
  return <button onClick={handleClick}>Click</button>;
}
```

---

## 🔗 相关资源

- [React 官方文档 - 事件处理](https://react.dev/learn/responding-to-events)
- [React 源码 - 事件系统](https://github.com/facebook/react/tree/main/packages/react-dom/src/events)
- [SyntheticEvent API](https://react.dev/reference/react-dom/components/common#react-event-object)

