## 1. 容器适配器
在 C++ 标准库中，`queue` 与 `stack` 都被称为**容器适配器（container adapter）**，它们并不是独立的数据结构实现，而是对已有底层容器（如 `deque`、`vector`、`list` 等）进行**接口转换**与**功能约束**，以提供队列（FIFO）或栈（LIFO）的操作视图。这恰好契合“适配器模式（Adapter Pattern）”的核心思想：在不改变原有类（Adaptee）代码的情况下，通过适配器（Adapter）将其接口转换为客户端（Client）所期望的目标接口（Target）。

| 设计模式角色 | STL 对应组件 | 职责 |
| --- | --- | --- |
| Adaptee | 底层容器（如 `std::deque`<br/>） | 已有的通用容器，提供完整的插入、删除、访问等操作 |
| Target | `std::queue`<br/> / `std::stack` | 客户端期望的有限操作集（队列或栈接口），如 `push()/pop()`<br/>、`front()/top()` |
| Adapter | 容器适配器类模板 | 实现 Target 接口；内部持有（或继承）Adaptee，将调用委派给底层容器 |
| Client | 用户代码 | 通过统一的队列或栈接口使用容器 |


## 2. 模拟实现
### 2.1 stack 与 queue
C++ 标准将 `queue`、`priority_queue`、`stack` 等称为**容器适配器**，即它们“适配”了底层容器以呈现特定的数据结构视图。

底层容器无需知道自己被当作队列或栈使用；`queue`/`stack` 通过组合（对象适配器）或继承（类适配器）实现，而不修改底层容器代码。

`queue<T,Container>` 默认底层容器为 `deque<T>`；也可指定为 `list<T>` 等支持前端删除和末端插入的容器。`stack<T,Container>` 默认底层容器为 `deque<T>`；也可使用 `vector<T>` 或 `list<T>`。

```cpp
template <typename T, typename Container = deque<T>>
class stack
{
public:
    stack() = default;
    ~stack() = default;
    // 移动构造函数
    stack(stack &&other) 
        : con_(std::move(other.con_))
    {
    }

    // 移动赋值运算符
    stack &operator=(stack &&other) 
    {
        if (this != &other)
        {
            con_ = std::move(other.con_);
        }
        return *this;
    }

    // emplace 接口
    template <typename... Args>
    void emplace(Args &&...args)
    {
        con_.emplace_back(std::forward<Args>(args)...);
    }

    // 向栈顶插入元素
    void push(const T &x)
    {
        con_.push_back(x);
    }

    // 弹出栈顶元素
    void pop()
    {
        con_.pop_back();
    }

    // 获取栈顶元素
    T &top()
    {
        return con_.back();
    }

    const T &top() const
    {
        return con_.back();
    }

    // 判断是否为空
    bool empty() const
    {
        return con_.empty();
    }

    // 获取大小
    size_t size()
    {
        return con_.size();
    }

private:
    Container con_;
};
template <typename T, typename Container = deque<T>>
class queue
{
public:
    queue() = default;
    ~queue() = default;

    // 移动构造函数
    queue(queue &&other)
        : con_(std::move(other.con_))
    {
    }

    // 移动赋值运算符
    queue &operator=(queue &&other)
    {
        if (this != &other)
        {
            con_ = std::move(other.con_);
        }
        return *this;
    }

    // 在 queue 类中添加以下代码
    template <typename... Args>
    void emplace(Args &&...args)
    {
        con_.emplace_back(std::forward<Args>(args)...);
    }
    // 插入元素
    void push(const T &x)
    {
        con_.push_back(x);
    }

    // 弹出一个元素
    void pop()
    {
        con_.pop_front();
    }

    // 获取队头元素
    T &front()
    {
        return con_.front();
    }

    const T &front() const
    {
        return con_.front();
    }

    // 获取队尾元素
    T &back()
    {
        return con_.back();
    }

    const T &back() const
    {
        return con_.back();
    }

    // 判断是否为空
    bool empty() const
    {
        return con_.empty();
    }

    // 获取大小
    size_t size() const
    {
        return con_.size();
    }

private:
    Container con_;
};

```

你可能会疑惑为什么`queue`不适配 `vector`，很简单，因为 `queue`需要支持尾插与头删，而 `vector`只支持尾插 `pop_back`不支持头删 `pop_front`。

### 2.2 priority_queue
`priority_queue`本质是优先级队列，也就是堆，当前其同样也是一个容器适配器，其可以适配 `vector`与 `deque`，默认为 `vector`。之所以不能是 `list`，是因为 `priority_queue`需要支持下标的随机访问，`list`并不支持。其中相比 `queue`，`priority_queue`还多一个模版参数 `Compare`来判断是大堆还是小堆。

```cpp
// 比较器
template <typename T>
struct less
{
    bool operator()(const T &t1, const T &t2)
    {
        return t1 < t2;
    }
};

template <typename T>
struct greater
{
    bool operator()(const T &t1, const T &t2)
    {
        return t1 > t2;
    }
};
```

因为绝大数接口都是直接复用适配容器的接口，所以接下来我们着重看两个函数 `push`与 `pop`。当然也是常规的数据结构堆的操作，如果你对堆比较熟悉，也可以直接跳过。

首先是向堆插入一个元素，向堆的末尾插入新的元素，然后与父节点比较，然后判断是否需要向上调整。假设插入元素23，如下图：

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1723437111011-fae3ffda-dadd-45e3-9a1b-562918a62c7d.jpeg)

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746521429620-c57185a9-78d2-4ca6-85bc-4013128b83e1.jpeg)

```cpp
// 插入元素
void push(const T &x)
{
    con_.push_back(x);
    adjust_up(con_.size() - 1);
}
// 向上调整
void adjust_up(size_t child)
{
    Compare com;
    size_t parent = (child - 1) / 2;
    while (child > 0)
    {
        if (com(con_[parent], con_[child]))
        {
            std::swap(con_[child], con_[parent]);
            child = parent;
            parent = (child - 1) / 2;
        }
        else
        {
            break;
        }
    }
}
```

其次先将堆顶元素与最后一个元素交换，将删除堆顶元素转化为删除末尾元素，然后再对堆顶元素进行向下调整。

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1723437438123-0c1e2d20-2ed6-4a72-90ef-586ef7d7a0d4.jpeg)

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1723441644317-fd1c9dc9-39b9-4177-ba57-5ac0fd76970a.jpeg)

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1723442041181-3163cacb-5059-4228-98ce-2b1c7745711c.jpeg)

```cpp

// 向下调整
void adjust_down(size_t parent)
{
    int child = 2 * parent + 1;
    Compare com;
    while (child < con_.size())
    {
        // 找到最大孩子
        if (child + 1 < con_.size() && com(con_[child], con_[child + 1]))
        {
            child++;
        }

        if (com(con_[parent], con_[child]))
        {
            std::swap(con_[parent], con_[child]);
            parent = child;
            child = 2 * parent + 1;
        }
        else
        {
            break;
        }
    }
}
// 弹出一个元素
void pop()
{
    // 交换
    std::swap(con_[0], con_[con_.size() - 1]);
    con_.pop_back();

    // 向下调整
    adjust_down(0);
}
```

```cpp
/*优先级队列*/
template <typename T, typename Container = vector<T>, typename Compare = less<T>>
class priority_queue
{
public:
    priority_queue() = default;

    template <typename Inputinterpreator>
    priority_queue(Inputinterpreator first, Inputinterpreator last)
    {
        while (first != last)
        {
            con_.push_back(*first);
            ++first;
        }

        // 向下调整建堆
        for (int i = ((con_.size() - 1) - 1) / 2; i >= 0; i--)
        {
            adjust_down(i);
        }
    }

    // 移动构造函数
    priority_queue(priority_queue &&other) noexcept
        : con_(std::move(other.con_))
    {
    }

    // 移动赋值运算符
    priority_queue &operator=(priority_queue &&other) noexcept
    {
        if (this != &other)
        {
            con_ = std::move(other.con_);
        }
        return *this;
    }

    template <typename... Args>
    void emplace(Args &&...args)
    {
        con_.emplace_back(std::forward<Args>(args)...);
        adjust_up(con_.size() - 1);
    }
 
    // 获取队尾元素
    T &top()
    {
        return con_.front();
    }

    const T &top() const
    {
        return con_.front();
    }

    // 判断是否为空
    bool empty() const
    {
        return con_.empty();
    }

    // 获取大小
    size_t size() const
    {
        return con_.size();
    }

private:
    Container con_;
};
```

剩下的接口也都非常简单，直接复用接口，其中唯一需要注意的是建堆要采用向下调整建堆，因为其时间复杂度为$ O(N) $，而向上调整建堆的时间复杂度为 $ O(logN) $。

