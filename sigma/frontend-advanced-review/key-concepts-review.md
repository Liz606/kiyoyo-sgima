# React核心概念重点复习

## 🎯 Hook链表机制

### **核心原理**
```javascript
function Counter() {
  const [count, setCount] = useState(0);  // Hook 1: hookIndex = 0
  const [name, setName] = useState('');    // Hook 2: hookIndex = 1
  useEffect(() => {}, [count]);             // Hook 3: hookIndex = 2
}
```

### **内部实现机制**
```javascript
// React内部的Hook链表
let hookIndex = 0;
let hooks = [];

function useState(initialValue) {
  const hook = hooks[hookIndex] || {
    state: initialValue,
    queue: []
  };
  
  hooks[hookIndex] = hook;
  hookIndex++;
  
  return [hook.state, (newValue) => {
    hook.queue.push(newValue);
    scheduleUpdate();
  }];
}
```

### **关键规则**
- **Hook必须在顶层调用** - 保证调用顺序固定
- **不能在条件语句中使用Hook** - 会破坏链表结构
- **Hook调用顺序必须一致** - 每次渲染都要相同

---

## 🎯 批量更新机制

### **自动批处理**
```javascript
function Counter() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => {
    setCount(count + 1);  // 加入更新队列
    setCount(count + 1);  // 加入更新队列
    setCount(count + 1);  // 加入更新队列
    // 最终结果：count = 1（不是3！）
  };
}
```

### **更新队列处理**
```javascript
// React内部处理过程
hook.queue = [1, 1, 1];  // 3次setCount调用
hook.state = hook.queue.reduce((state, action) => 
  typeof action === 'function' ? action(state) : action, 
  hook.state
);
// 结果：0 → 1（批量合并）
```

### **useEffect依赖检查**
```javascript
useEffect(() => {
  console.log('Effect:', count);
}, [count]);  // 只有count变化时才执行

// 批量更新时，useEffect只执行一次
```

---

## 🎯 实际应用场景

### **1. Hook链表错误示例**
```javascript
// ❌ 错误：条件调用Hook
function BadComponent({ condition }) {
  if (condition) {
    const [count, setCount] = useState(0);  // 有时存在，有时不存在
  }
  
  const [name, setName] = useState('');    // Hook索引混乱
}

// ✅ 正确：固定调用顺序
function GoodComponent({ condition }) {
  const [count, setCount] = useState(0);  // 始终存在
  const [name, setName] = useState('');    // 始终存在
  
  if (condition) {
    // 条件逻辑放在Hook之后
  }
}
```

### **2. 批量更新陷阱**
```javascript
// ❌ 陷阱：函数式更新
function TrapComponent() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => {
    setCount(count + 1);  // 基于旧值
    setCount(count + 1);  // 基于旧值
    // 结果：count = 1
  };
}

// ✅ 正确：函数式更新
function CorrectComponent() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => {
    setCount(prev => prev + 1);  // 基于最新值
    setCount(prev => prev + 1);  // 基于最新值
    // 结果：count = 2
  };
}
```

---

## 🎯 面试重点

### **必问问题**
1. **为什么Hook必须在顶层调用？**
   - 答：保证Hook链表的调用顺序固定，避免状态错乱

2. **批量更新的原理是什么？**
   - 答：React将多个setState调用合并到一个更新队列中，统一处理

3. **useEffect的依赖检查机制？**
   - 答：浅比较依赖数组，只有依赖变化时才重新执行

### **代码分析题**
```javascript
function TestComponent() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    console.log('Mount');
    return () => console.log('Unmount');
  }, []);
  
  useEffect(() => {
    console.log('Count changed:', count);
  }, [count]);
  
  const handleClick = () => {
    setCount(count + 1);
    setCount(count + 1);
  };
  
  return <button onClick={handleClick}>Click</button>;
}
```

**问题：点击按钮后输出什么？**
```
// 输出：
Count changed: 1  // 只执行一次（批量更新）
// Unmount 不会执行
```

---

## 🎯 记忆要点

### **Hook链表**
- 调用顺序 = 状态索引
- 顶层调用 = 链表稳定
- 条件调用 = 链表错乱

### **批量更新**
- 多个setState = 一次更新
- **值更新**：基于快照，会被合并覆盖
- **函数式更新**：基于最新值，会累积效果
- 自动批处理 = 性能优化

### **useEffect**
- 依赖数组 = 执行条件
- 浅比较 = 性能考虑
- 清理函数 = 内存管理
