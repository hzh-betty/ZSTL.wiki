## 1. list的成员变量
`list`的底层其实就是我们在数据结构学习的带头双向循环链表，它由一个节点指针`head_`以及记录有效节点个数的`size_`组成。

下面是`list`的成员变量以及主体架构，其中为了让 `list`的节点指针与数据解耦，我们将其分为两个类 `ListNodeBase`与 `ListNode`。最后因为我们之后会频繁使用这两种类型，所以我们单独定义一个类型萃取类 `node_traits`统一获取该类型。

```cpp
// 前置声明
template <typename T>
struct ListNodeBase;
template <typename T>
struct ListNode;

// 节点特性萃取
template <typename T>
struct node_traits
{
    using base_ptr = ListNodeBase<T> *;
    using node_ptr = ListNode<T> *;
};

/* 链表基节点（不包含数据）*/
template <typename T>
struct ListNodeBase
{
    using base_ptr = typename node_traits<T>::base_ptr;
    using node_ptr = typename node_traits<T>::node_ptr;

    base_ptr prev_;
    base_ptr next_;

    ListNodeBase()
        : prev_(this), next_(this)
    {
    }

    // 转换为节点数据指针
    node_ptr as_node()
    {
        return static_cast<node_ptr>(this);
    }
};

/*带头双向链表的节点模板*/
template <typename T>
struct ListNode : public ListNodeBase<T>
{
    using base_ptr = typename node_traits<T>::base_ptr;

    // 完美转发构造函数
    template <typename... Args>
    ListNode(Args &&...args) : data_(std::forward<Args>(args)...)
    {
    }

    // 转换为基节点指针
    base_ptr as_base()
    {
        return static_cast<base_ptr>(this);
    }

    T data_; // 节点存储的数据
};
```

![yuque_diagram.jpg](https://img.picui.cn/free/2025/05/04/681749522ebfb.jpg)

## 2. list 的迭代器
接下来我们来模拟实现一下迭代器`iterator`，而在`list`中迭代器`iterator`与`vector`，`string`中的迭代器都不同，因为`list`每个节点在物理空间都不连续，所以我们不可能直接使用原生指针，而是要对原生指针进行封装形成一个`list_iterator`类。然后再这个类中进行运算符重载`++，--，*，->，==，!=`等操作符。

而我们知道迭代器又分为`iterator`与`const_iterator`两种，常规情况下我们这两个类都要实现。但他们功能就显得过于冗余了，所以我们可以采用增加模版参数的方法简化。第一个模版参数`T`代表节点类型，第二个模版参数`Ref`代表迭代器引用，第三个模版参数`Ptr`代表迭代器指针类型。

```cpp
/*封装为迭代器，根据数据类型、引用类型和指针类型实例化*/
template <typename T, typename Ref, typename Ptr>
struct ListIterator
{
    using base_ptr = typename node_traits<T>::base_ptr;
    using node_ptr = typename node_traits<T>::node_ptr;
    using Self = ListIterator<T, Ref, Ptr>; // 当前迭代器类型

    // 转换构造函数
    ListIterator(const ListIterator<T, T &, T *> &rhs)
        : base_(rhs.base_) {}

    base_ptr base_; // 当前迭代器指向的节点

    // 构造函数，传入节点指针
    ListIterator(base_ptr node) : base_(node)
    {
    }

    // 重载解引用运算符，返回节点存储的数据
    Ref operator*()
    {
        return base_->as_node()->data_;
    }

    // 重载成员访问运算符，返回数据的指针
    Ptr operator->()
    {
        return &(base_->as_node()->data_);
    }

    // 前置++运算符，迭代器前移到下一个节点
    Self &operator++()
    {
        base_ = base_->next_;
        return *this;
    }

    // 后置++运算符，先保存当前状态再前移到下一个节点
    Self operator++(int)
    {
        Self self(*this);
        base_ = base_->next_;
        return self;
    }

    // 前置--运算符，迭代器后移到上一个节点
    Self &operator--()
    {
        base_ = base_->prev_;
        return *this;
    }

    // 后置--运算符，先保存当前状态再后移到上一个节点
    Self operator--(int)
    {
        Self self(*this);
        base_ = base_->prev_;
        return self;
    }

    // 重载相等运算符，判断两个迭代器是否指向同一节点
    bool operator==(const Self &s) const
    {
        return base_ == s.base_;
    }

    // 重载不等运算符，判断两个迭代器是否不指向同一节点
    bool operator!=(const Self &s) const
    {
        return base_ != s.base_;
    }
};
```

![yuque_diagram2.jpg](https://img.picui.cn/free/2025/05/04/6817499186521.jpg)

然后再来`list`中对不同迭代器类型进行 `using`取别名。

```cpp
using iterator = ListIterator<T, T &, T *>;             // 普通迭代器类型
using const_iterator = ListIterator<T, const T &, T *>; // const 迭代器类型
```

接下来我们来实现`begin()`与`end()`，其中`begin()`指向的是列表的起始位置即第一个有效节点，而`end()`指向有效长度最后的下一位即头节点的位置，这些我们直接通过头节点与头节点的下一位构造。

```cpp
// 返回指向首个有效数据节点的迭代器
iterator begin()
{
    return head_->next_;
}

// 返回指向尾部（头节点）的迭代器
iterator end()
{
    return head_;
}

// const 版本的 begin
const_iterator begin() const
{
    return head_->next_;
}

// const 版本的 end
const_iterator end() const
{
    return head_;
}
```

## 3. list的成员函数
在知道`list`的成员变量之后，接下来我们将探究`list`的成员函数、

### 3.1 list的初始化与销毁
我们之前在学习`list`时知道其初始化方式有很多，可以通过默认构造函数给其初始化，`n` 个 `val` 初始化，也可以通过迭代器区间初始化。

```cpp
// 默认构造函数
list()
{
    empty_init();
}

list(int n, const T &val = T())
{
    fill_init(n, val);
}
list(size_t n, const T &val = T())
{
    fill_init(n, val);
}

template <typename InputIter>
list(InputIter first, InputIter last)
{
    range_init(first, last);
}

// initializer_list 构造函数
list(std::initializer_list<T> il)
{
    range_init(il.begin(), il.end());
}

// 拷贝构造函数，将传入的链表中的每个元素插入到新链表中
list(const list &other)
{
    empty_init();
    // 通过迭代器遍历源链表，并依次尾插数据
    for (auto &it : other)
    {
        push_back(it);
    }
}

// 赋值运算符，采用拷贝-交换策略
list<T> &operator=(const list<T> &it)
{
    if (this != &it)
    {
        list<T> tmp(it);
        swap(tmp);
    }
    return *this;
}

// 移动构造函数
list(list &&other)
    : head_(other.head_), size_(other.size_)
{
    other.head_ = nullptr;
    other.size_ = 0;
}

// 移动赋值运算符
list<T> &operator=(list<T> &&other)
{
    if (this != &other)
    {
        clear();
        delete head_;
        head_ = other.head_;
        size_ = other.size_;
        other.head_ = nullptr;
        other.size_ = 0;
    }
    return *this;
}
// 析构函数，清空链表并释放头节点内存
~list()
{
    if (head_ != nullptr)
    {
        clear();
        delete head_;
        head_ = nullptr;
    }
}
// 初始化空链表，构造头节点，并使链表空（环状连接头节点）
void empty_init()
{
    head_ = new ListNodeBase<T>(); // 构造头节点，注意头节点不存数据
    head_->next_ = head_;
    head_->prev_ = head_;
    size_ = 0; // 初始时链表中无数据节点
}

void fill_init(size_t n, const T &val)
{
    empty_init();
    while (n--)
    {
        emplace_back(val);
    }
}

template <typename InputIter>
void range_init(InputIter first, InputIter last)
{
    empty_init();
    for (; first != last; ++first)
    {
        emplace_back(*first);
    }
}
```

这里有个问题就是`empty_initialize`是非`const`成员函数，那定义`const`成员是否还能来调用呢？答案自然是可以的，因为`const`变量在定义的时候是不具有`const`属性的，定义完成之后才有。比如说：

```cpp
//如果在定义之前就具有const属性，那么n就无法赋值
const int n = 10;
const list<int> l1;
```

至于为什么要同时重载`int`与`size_t`两种不同类型，那是为了防止在传两个`int`类型的参数时被编译器交给模版`InputIterator`识别，然后报错。

### 3.2 list的容量操作
首先`size()`直接返回有效元素的个数，`empty()`判断有效元素个数是否为0。而 `clear`直接重复调用 `pop_front`直到只剩头节点。

```cpp
size_t size()const
{
    return size_;
}
bool empty()const
{
    return size_ == 0;
}
// 清空链表中所有元素
void clear()
{
    while (!empty())
    {
        pop_front();
    }
}
```

当使用 `resize(n)` 时，如果 `n` 大于当前列表的大小，那么会在列表末尾添加足够数量的默认值元素，使列表大小达到 `n` 。如果 `n` 小于当前列表的大小，那么会从列表末尾删除一些元素，使列表大小变为 `n` 。

```cpp
// 调整大小：newSize>size时填充字符，否则截断
void resize(size_t n, const T &val = T())
{
    if (n < size_)
    {
        while (size_ != n)
        {
            pop_back();
        }
    }
    else
    {
        while (size_ != n)
        {
            push_back(val);
        }
    }
}
```

### 3.3 list的访问操作
因为列表并不支持重载`operator[]`，因为在链表中遍历查找时间复杂度为`O(N)`，所以我们支持`front()`与`back()`函数，分别包含可读可写与可读不可写。并且使用引用返回，减少不必要的拷贝。

```cpp
// 可读可写
T& front()
{
    return *(begin());
}
T& back()
{
    return *(--end());
}
// 可读不可写
const T& front()const
{
    return  *(begin());
}
const T& back()const
{
    return  *(--end());
}
```

### 3.4 list的修改操作
首先我们将实现两个常用的修改函数：`push_back()`与`pop_back()`。这两个函数也都可以复用`insert()`与·`earse()`。

```cpp
void push_back(const T& x)
{
    insert(end(), x);
}
void pop_back()
{
    erase(--end());
}
```

然后我们同理可以实现`push_front()`与`pop_front()`。

```cpp
void push_front(const T&x)
{
    insert(begin(), x);
}
void pop_front()
{
    erase(begin());
}
```

随后我们来实现数组的交换`swap()`函数，我们知道`list`的交换其实就是指针`head_`，与有效个数`size_`的交换。

```cpp
void swap(list<T>& lt)
{
    std::swap(_head, lt._head);
    std::swap(_size, lt._size);
}
```

![yuque_diagram3.jpg](https://img.picui.cn/free/2025/05/04/681749b0e2e09.jpg)

接下来我们实现`insert()`与`erase()`两个函数，虽然插入并没有使迭代器失效，但为了与其他容量的功能匹配，迭代器应指向新插入的节点。而为了防止迭代器失效，需要返回删除元素下一个元素的迭代器。

```cpp
// 在迭代器 pos 之前插入值为 val 的新节点，并返回新节点的迭代器
iterator insert(iterator pos, const T &val)
{
    // 1. 创建新节点
    node_ptr new_node = create_node(val);

    // 2. 将节点链接到链表
    link_nodes(pos.base_, new_node->as_base(), new_node->as_base());

    // 3. 更新大小并返回迭代器
    ++size_;
    return iterator(new_node->as_base());
}

// 删除迭代器 pos 指向的节点，并返回下一个节点的迭代器
iterator erase(const_iterator pos)
{
    // 1. 删除前检查，确保 pos 不是尾节点（头节点）
    assert(pos.base_ != head_);
    // 获取被删除节点前后的节点
    base_ptr prev_node = pos.base_->prev_;
    base_ptr next_node = pos.base_->next_;

    // 2. 重新链接前后节点
    prev_node->next_ = next_node;
    next_node->prev_ = prev_node;

    // 3. 删除节点
    destory_node(static_cast<node_ptr>(pos.base_));
    --size_;
    return iterator(next_node);
}

// 制造节点
template <typename... Args>
node_ptr create_node(Args &&...args)
{
    return new ListNode<T>(std::forward<Args>(args)...);
}

// 销毁节点
void destory_node(node_ptr p)
{
    delete p;
}

// 在pos之前链接节点
void link_nodes(base_ptr pos, base_ptr first, base_ptr last)
{
    first->prev_ = pos->prev_;
    last->next_ = pos;
    pos->prev_->next_ = first;
    pos->prev_ = last;
}

```

并且 C++11 之后，`list`还支持了 `emplace_back`，能直接在 `list`容器空间上直接构造元素，实现如下。

```cpp
// 在pos之前插入节点
template <typename... Args>
iterator insert_node(const_iterator pos, Args &&...args)
{
    node_ptr new_node = create_node(std::forward<Args>(args)...);
    link_nodes(pos.base_, new_node->as_base(), new_node->as_base());
    ++size_;
    return iterator(new_node);
}
// emplace_back 接口
template <typename... Args>
void emplace_back(Args &&...args)
{
    insert_node(end(), std::forward<Args>(args)...);
}
```

