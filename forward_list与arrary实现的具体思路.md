## 1. forward_list的成员变量
`forward_list`的底层其实就是我们在数据结构学习的带头单链表，它由一个节点指针`head_`以及记录有效节点个数的`size_`组成。每个节点只需维护一个指向下一个节点的指针，相比`list`（双向链表）节省了约 50% 的指针空间。

下面是`forward_list`的成员变量：

```cpp
// 单向链表节点定义
template <typename T>
struct ForwardListNode
{
    T data_;                          // 节点存储的数据
    ForwardListNode *next_ = nullptr; // 指向下一个节点的指针

    // 完美转发构造函数
    template <typename... Args>
    ForwardListNode(Args &&...args) : data_(std::forward<Args>(args)...)
    {
    }
};
// 自定义 forward_list 容器
template <typename T>
class forward_list
{
    using Node = ForwardListNode<T>;
public:
    //...成员变量
private:
    Node *header_; // 哨兵头节点，不存储有效数据
};
```

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746763206409-499cdb8c-2785-4666-a56f-15fcae4af41a.jpeg)

## 2. forward_list 的迭代器
接下来我们来模拟实现一下迭代器`iterator`，而在`foward_list`的迭代器是一种前向迭代器，所以重载的操作并不多。

而我们知道迭代器又分为`iterator`与`const_iterator`两种，常规情况下我们这两个类都要实现。但他们功能就显得过于冗余了，所以我们可以采用增加模版参数的方法简化。第一个模版参数`T`代表节点类型，第二个模版参数`Ref`代表迭代器引用，第三个模版参数`Ptr`代表迭代器指针类型。

```cpp
// 迭代器模板：支持可读写与只读两种模式
template <typename T, typename Ref, typename Ptr>
struct ForwardListIterator
{
    using Node = ForwardListNode<T>;
    using Self = ForwardListIterator<T, Ref, Ptr>;

    Node *node_; // 当前指向的节点

    // 构造：可指定起始节点，默认为空
    ForwardListIterator(Node *node = nullptr)
        : node_(node)
    {
    }

    // 解引用：获取节点数据引用
    Ref operator*() const { return node_->data_; }

    // 成员访问：获取数据指针
    Ptr operator->() const { return &node_->data_; }

    // 前置++：移动到下一个节点
    Self &operator++()
    {
        if (node_)
            node_ = node_->next_;
        return *this;
    }

    // 后置++：返回递增前的迭代器
    Self operator++(int)
    {
        Self tmp(*this);
        ++(*this);
        return tmp;
    }

    // 相等比较
    bool operator==(const Self &other) const { return node_ == other.node_; }
    bool operator!=(const Self &other) const { return node_ != other.node_; }
};
```

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746771362983-b201de48-d9a7-465a-bb0d-7876cefadbf8.jpeg)

然后再来`forward_list`中对不同迭代器类型进行 `using`取别名。

```cpp
using iterator = ForwardListIterator<T, T &, T *>;
using const_iterator = ForwardListIterator<T, const T &, const T *>;
```

接下来我们来实现`begin()`与`end()`，其中`begin()`指向的是列表的起始位置即第一个有效节点，而`end()`指向有效长度最后的下一位即头节点的位置，这些我们直接通过头节点与头节点的下一位构造。

```cpp
// 获取头前迭代器（哨兵节点）
iterator before_begin() { return iterator(header_); }
const_iterator before_begin() const { return const_iterator(header_); }

// 获取首元素迭代器
iterator begin() { return iterator(header_->next_); }
const_iterator begin() const { return const_iterator(header_->next_); }

// 获取尾后迭代器（空）
iterator end() { return iterator(nullptr); }
const_iterator end() const { return const_iterator(nullptr); }
```

## 3. forward_list的成员函数
在知道`forward_list`的成员变量之后，接下来我们将探究`forward_list`的成员函数。

### 3.1 forward_list的构造与析构
我们之前在学习`forward_list`时知道其初始化方式有很多，可以通过默认构造函数给其初始化，`n` 个 `val` 初始化，也可以通过迭代器区间初始化，这里我就实现主要初始化方式。

```cpp
// 构造：创建哨兵头节点
forward_list()
    : header_(new Node(T()))
{
}

// 析构：清空所有节点并删除头节点
~forward_list()
{
    if (header_)
    {
        clear();
        delete header_;
        header_ = nullptr;
    }
}

// 复制构造：深拷贝链表数据
forward_list(const forward_list &other)
    : header_(new Node(T()))
{
    Node *cur = other.header_->next_;
    Node *prev = header_;
    while (cur)
    {
        Node *new_node = new Node(cur->data_);
        prev->next_ = new_node;
        prev = new_node;
        cur = cur->next_;
    }
}

// 赋值运算：拷贝并交换
forward_list &operator=(const forward_list &other)
{
    if (this != &other)
    {
        forward_list<T> tmp(other);
        swap(tmp);
    }
    return *this;
}

// 移动构造函数
forward_list(forward_list &&other) noexcept
    : header_(other.header_)
{
    other.header_ = nullptr;
}

// 移动赋值运算符
forward_list &operator=(forward_list &&other) noexcept
{
    if (this != &other)
    {
        clear();
        delete header_;
        header_ = other.header_;
        other.header_ = nullptr;
    }
    return *this;
}

// initializer_list 构造函数
forward_list(std::initializer_list<T> il)
    : header_(new Node(T()))
{
    Node *tail = header_;
    for (const auto &val : il)
    {
        Node *new_node = new Node(val);
        tail->next_ = new_node;
        tail = new_node;
    }
}
```

### 3.2 forward_list的容量操作
`forward_list`并没有 `size()`的成员函数，因为STL 设计者认为，对于频繁需要长度信息的场景，应使用其他容器（如 `list` 或 `vector`）；而 `forward_list` 专注于提供轻量级、无额外负担的链表操作。当然`empty`与`clear`是提供的。

```cpp
// 判断是否为空（仅检查首节点是否存在）
bool empty() const { return header_->next_ == nullptr; }
// 清空链表中所有元素
void clear()
{
    while (!empty())
    {
        pop_front();
    }
}
```

### 3.3 forward_list的访问操作
因为列表并不支持重载`operator[]`，因为在链表中遍历查找时间复杂度为`O(N)`，所以我们支持`front()`	，分别包含可读可写与可读不可写。并且使用引用返回，减少不必要的拷贝。

```cpp
// 访问首元素
T &front() { return header_->next_->data_; }
const T &front() const { return header_->next_->data_; }
```

### 3.4 forward_list的修改操作
首先我们将实现两个常用的修改函数：`push_front()`与`pop_front()`，这两个函数实现本质就是对单链表进行头插与头删。

```cpp
// 在头部插入元素
void push_front(const T &val)
{
    Node *new_node = new Node(val);
    new_node->next_ = header_->next_;
    header_->next_ = new_node;
}

// 删除头部元素
void pop_front()
{
    if (header_->next_)
    {
        Node *tmp = header_->next_;
        header_->next_ = tmp->next_;
        delete tmp;
    }
}

```

随后我们来实现数组的交换`swap()`函数，我们知道`forward_list`的交换其实就是指针`header_`。

```cpp
// 与另一个列表交换节点
void swap(forward_list &other)
{
    std::swap(header_->next_, other.header_->next_);
}
```

接下来我们实现`insert()`与`erase()`两个函数，虽然插入并没有使迭代器失效，但为了与其他容量的功能匹配，迭代器应指向新插入的节点。而为了防止迭代器失效，需要返回删除元素下一个元素的迭代器。

```cpp
// 在指定位置之后插入元素，返回新节点迭代器
iterator insert_after(iterator pos, const T &val)
{
    Node *new_node = new Node(val);
    new_node->next_ = pos.node_->next_;
    pos.node_->next_ = new_node;
    return iterator(new_node);
}

// 删除指定位置之后的节点，返回下一个节点迭代器
iterator erase_after(iterator pos)
{
    if (pos.node_ && pos.node_->next_)
    {
        Node *tmp = pos.node_->next_;
        pos.node_->next_ = tmp->next_;
        delete tmp;
        return iterator(pos.node_->next_);
    }
    return end();
}
```

并且 C++11 之后，`forward_list`还支持了 `emplace_back`，能直接在 `forward_list`容器空间上直接构造元素，实现如下。

```cpp
// emplace_after 接口
template <typename... Args>
iterator emplace_after(iterator pos, Args &&...args)
{
    Node *new_node = new Node(std::forward<Args>(args)...);
    new_node->next_ =  pos.node_->next_;
    pos.node_->next_ = new_node;
    return iterator(new_node);
}
```

## 4. array 的实现
`array`是STL提供的固定大小数组容器，本质是C语言数组，结合了原生数组的性能优势与标准容器的安全性和易用性，实现时直接对C语言数组二次封装，迭代器与`vector` 一样用`using` 关键字对原生指针取别名即可。

```cpp
// 固定大小的数组容器，模拟 std::array
template <typename T, size_t N>
class array
{
public:
    using iterator = T *;             // 可写迭代器
    using const_iterator = const T *; // 只读迭代器

    // 返回指向第一个元素的迭代器
    iterator begin() noexcept { return data_; }
    const_iterator begin() const noexcept { return data_; }

    // 返回指向末尾后位置的迭代器
    iterator end() noexcept { return data_ + N; }
    const_iterator end() const noexcept { return data_ + N; }

    // 访问第一个元素
    T &front() { return data_[0]; }
    const T &front() const { return data_[0]; }

    // 访问最后一个元素
    T &back() { return data_[N - 1]; }
    const T &back() const { return data_[N - 1]; }

    // 返回底层原始指针
    T *data() noexcept { return data_; }
    const T *data() const noexcept { return data_; }

    // 带范围检查的元素访问，越界抛出异常
    T &at(size_t pos)
    {
        if (pos >= N)
            throw std::out_of_range("array:at");
        return data_[pos];
    }
    const T &at(size_t pos) const
    {
        if (pos >= N)
            throw std::out_of_range("array:at");
        return data_[pos];
    }

    // 无范围检查的下标访问，调试模式下断言
    T &operator[](size_t pos)
    {
        assert(pos < N);
        return data_[pos];
    }
    const T &operator[](size_t pos) const
    {
        assert(pos < N);
        return data_[pos];
    }

    // 将所有元素设为相同值
    void fill(const T &val)
    {
        for (size_t i = 0; i < N; ++i)
        {
            data_[i] = val;
        }
    }

    array() = default;
    array(const array&) = default;
    array&operator=(const array&) = default;
    ~array() = default;

    array(std::initializer_list<T> il)
    {
        size_t i = 0;
        assert(il.size() <= N);
        for(auto&e:il)
        {
            data_[i++] = e;
        }
    }
    // 返回数组大小
    constexpr size_t size() const noexcept { return N; }
    constexpr size_t max_size() const noexcept { return N; }
    // 判断数组是否为空（N==0）
    constexpr bool empty() const noexcept { return N == 0; }

private:
    T data_[N]; // 静态分配的存储空间
};
```

