## 1. deque的成员变量
`deque`的数据结构原型就是我们常说的双端队列，一种允许在队列的前端和尾端进行插入和删除操作的线性数据结构。它结合了队列和栈的特性，两端的插入和删除操作是 $O(1)$ ，不过在 `STL`中并没有限制其中间操作，也就是说 `deque`支持下标的随机访问，只不过与 `vector`不同，`deque`的空间并不是连续的，所以 时间复杂度会劣化为 $O(N)$ 。

`deque` 采用分块存储机制，由多个固定大小的缓冲区（`buffer`）构成。这些缓冲区在物理内存中不连续，但通过中央控制数组（`map_`）管理，形成逻辑上的连续空间。其中`deque` 有四个成员变量分别如下：

```cpp
// Deque 容器实现
template <typename T, size_t BufferSize = 25>
class deque
{
private:
    using pointer = T *;
    using map_pointer = pointer *;
public:
    //...成员函数
private:
    iterator start_;  // 起始迭代器
    iterator finish_; // 末尾迭代器
    map_pointer map_; // 中控数组指针
    size_t map_size_; // 中控数组大小
};
```

其中 `start_`与 `finish_`分别代表有效数据起始位置与结束位置的下一个，而 `map_`则是管理所有 `buffer`的数组，所以是一个指针数组。`map_size_`则代表中控数组的大小，方便之后的扩容。

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746499836391-5048214b-b13f-4533-8f33-b2206602cf6a.jpeg)

## 2. deque 的迭代器
`deque`的迭代器比之前的 `vector`，`list`的迭代器都要复杂，因为它的空间并不连续，又是一个随机迭代器，所以我们不仅得知道该迭代器指向的位置 `cur_`，还得知道 `buffer`的起始位置 `first_`与结束位置 `last_`的下一个，以及中控数组所在位置 `node_`才能正确的 `++`，`--`等操作。

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746514299676-86736425-fc0f-464c-a150-90feff3d068b.jpeg)

而我们知道迭代器又分为`iterator`与`const_iterator`两种，常规情况下我们这两个类都要实现。但他们功能就显得过于冗余了，所以我们可以采用增加模版参数的方法简化。第一个模版参数`T`代表节点类型，第二个模版参数`Ref`代表迭代器引用，第三个模版参数`Ptr`代表迭代器指针类型。

```cpp
// T: 元素类型；Ptr: 指针类型；Ref: 引用类型；BufferSize: 每个缓冲区的大小
template <typename T, typename Ptr, typename Ref, size_t BufferSize>
struct DequeIterator
{
private:
    using pointer = T *;           // 元素指针类型
    using map_pointer = pointer *; // 指向缓冲区指针的指针类型
    using Self = DequeIterator<T, Ptr, Ref, BufferSize>;

public:
    // 默认构造，初始化所有指针为空
    DequeIterator()
        : first_(nullptr), last_(nullptr), cur_(nullptr), node_(nullptr)
    {
    }

    // 构造函数：传入新的缓冲区节点指针
    DequeIterator(map_pointer newnode)
    {
        set_node(newnode); // 切换到该节点
        cur_ = first_;     // 当前指向缓冲区起始
    }

    // 切换到新的缓冲区节点，并更新 first_、last_
    void set_node(map_pointer newnode)
    {
        node_ = newnode;             // 保存中控数组中的节点位置
        first_ = *node_;             // 缓冲区首地址
        last_ = first_ + BufferSize; // 缓冲区尾后地址
    }

    pointer first_;    // 当前缓冲区首地址
    pointer last_;     // 当前缓冲区尾后地址
    pointer cur_;      // 当前元素地址
    map_pointer node_; // 指向中控数组中缓冲区指针的位置
};
```

因为 `deque`是随机迭代器，所以要重载的运算符比较多，具体如下：

```cpp
    // 解引用运算符，返回当前元素的引用
    Ref operator*() const
    {
        return *cur_;
    }

    // -> 运算符，返回当前元素指针
    Ptr operator->() const
    {
        return cur_;
    }

    // 计算两个迭代器之间的距离（元素个数差）
    int operator-(const Self &x) const
    {
        if (*this == x)
            return 0;
        // 跨缓冲区距离 = 完整缓冲区数 * BufferSize + 本区偏移 + 对方区剩余
        return int(BufferSize * (node_ - x.node_ - 1)) +
               (cur_ - first_) +
               (x.last_ - x.cur_);
    }

    // 前置++：移动到下一个元素，若到达缓冲区末尾则跳到下一个缓冲区
    Self &operator++()
    {
        ++cur_;
        if (cur_ == last_) // 到达本缓冲区末尾
        {
            set_node(node_ + 1); // 切换到下一个缓冲区
            cur_ = first_;       // 指向下一区起始
        }
        return *this;
    }

    // 后置++：返回旧值，再++
    Self operator++(int)
    {
        Self tmp(*this);
        ++(*this);
        return tmp;
    }

    // 前置--：移动到前一个元素，若到达缓冲区起始则跳到前一个缓冲区末尾
    Self &operator--()
    {
        if (cur_ == first_) // 在本区起始
        {
            set_node(node_ - 1); // 切换到前一个缓冲区
            cur_ = last_ - 1;    // 指向该缓冲区最后一个元素
        }
        else
        {
            --cur_;
        }
        return *this;
    }

    // 后置--：返回旧值，再--
    Self operator--(int)
    {
        Self tmp(*this);
        --(*this);
        return tmp;
    }

    // += 偏移 n 个位置：可能跨缓冲区
    Self &operator+=(int n)
    {
        // 计算相对于 first_ 的新偏移
        int offset = n + (cur_ - first_);
        if (offset >= 0 && offset < BufferSize)
        {
            // 仍在同一缓冲区内
            cur_ += n;
        }
        else
        {
            // 计算需要移动的缓冲区数（向下取整）
            int offset_node = offset > 0 ? offset / int(BufferSize)
                                         : (offset + 1) / int(BufferSize) - 1;
            set_node(node_ + offset_node);                       // 切换缓冲区
            cur_ = first_ + (offset - offset_node * BufferSize); // 定位新元素
        }
        return *this;
    }

    // + 运算符，生成临时并调用 +=
    Self operator+(int n)
    {
        Self tmp(*this);
        return tmp += n;
    }

    // -= 运算符，调用 +=(-n)
    Self &operator-=(int n)
    {
        return *this += (-n);
    }

    // - n 运算符
    Self operator-(int n)
    {
        Self tmp(*this);
        return tmp += (-n);
    }

    // 下标运算符，通过 +n 后解引用
    Ref operator[](int n)
    {
        return *(*this + n);
    }

    // 比较运算符，只比较 cur_ 或 node_
    bool operator!=(const Self &s) const { return cur_ != s.cur_; }
    bool operator==(const Self &s) const { return cur_ == s.cur_; }
    bool operator<(const Self &s) const
    {
        // 同一缓冲区比较 cur_
        return node_ == s.node_ ? cur_ < s.cur_ : node_ < s.node_;
    }
    bool operator>=(const Self &s) const { return !(*this < s); }
    bool operator<=(const Self &s) const { return *this < s || *this == s; }
    bool operator>(const Self &s) const { return !(*this <= s); }

```

最后我直接在 `deque`类中填加对应的迭代器类型，与 `begin`与 `end`即可。

```cpp
using iterator = DequeIterator<T, T *, T &, BufferSize>;
using const_iterator = DequeIterator<T, const T *, const T &, BufferSize>;

// 返回首尾迭代器
iterator begin() { return start_; }
iterator end() { return finish_; }
const_iterator begin() const { return start_; }
const_iterator end() const { return finish_; }
```

## 3. deque的成员函数
### 3.1 deque 的初始化与销毁
我们之前在学习`deque`时知道其初始化方式有很多，可以通过默认构造函数给其初始化，`n` 个 `val` 初始化，也可以通过迭代器初始化。而移动构造与移动赋值，直接夺取资源即可。

```cpp
// 默认构造：创建空的 map 和一个缓冲区
deque() { create_map(0); }

// 列表初始化
deque(std::initializer_list<T> it)
{
    create_map(it.size()); // 根据元素数分配缓冲区
    iterator iter = start_;
    for (auto &e : it)
    {
        *iter = e; // 逐个拷贝元素
        ++iter;
    }
}

// 指定大小和初始值
deque(size_t n, const T &val)
{
    create_map(n);
    iterator iter = start_;
    while (iter != finish_)
    {
        *iter = val; // 初始化每个位置
        ++iter;
    }
}

// 拷贝构造：从另一个 deque 逐元素 push_back
deque(const deque &d)
{
    create_map(0);
    iterator iter = d.start_;
    while (iter != d.finish_)
    {
        push_back(*iter);
        ++iter;
    }
}

// 赋值运算符：拷贝-交换习惯用法
deque<T> &operator=(const deque &d)
{
    if (this != &d)
    {
        deque<T> tmp(d);
        swap(tmp);
    }
    return *this;
}

// 移动构造：直接拿走对方资源，置空对方
deque(deque &&d)
    : start_(d.start_), finish_(d.finish_), map_(d.map_), map_size_(d.map_size_)
{
    d.start_ = d.finish_ = iterator();
    d.map_ = nullptr;
    d.map_size_ = 0;
}

// 移动赋值：释放自身资源，再抢占对方资源
deque &operator=(deque &&d)
{
    if (this != &d)
    {
        clear();
        delete[] map_;
        start_ = d.start_;
        finish_ = d.finish_;
        map_ = d.map_;
        map_size_ = d.map_size_;
        d.start_ = d.finish_ = iterator();
        d.map_ = nullptr;
        d.map_size_ = 0;
    }
    return *this;
}
// 析构：释放所有缓冲区与中控数组
~deque()
{
    if (map_)
    {
        for (map_pointer node = start_.node_; node <= finish_.node_; ++node)
            delete[] *node;
        delete[] map_;
    }
}
```

其中最重要的就是 `create_map`函数，其核心设计思路是：首先根据所需元素总数 `n` 和每块缓冲区大小 `BufferSize` 计算需要的节点数（缓冲区块数），并在此基础上为“中控数组”预留额外空间以支持两端增长（`map_size_ = nodes < 8 ? 8 : nodes + 2`）；然后分配一段指针数组（map），并将实际用到的那几块缓冲区指针放在数组的中间位置，以确保两端都有富余的 “缓冲” 区域可以动态扩展（居中分配）。接着，逐一为每个节点分配实际存放元素的定长数组（`new T[BufferSize]`），从而形成分段连续的存储结构。最后，将 `start_` 和 `finish_` 迭代器指向这段分段区间的头尾，并把 `finish_.cur_` 调整到恰好容纳 `n` 个元素的位置，完成初始化。

```cpp
// 创建初始中控数组和缓冲区
void create_map(size_t n)
{
    // 计算需要的节点数与中控数组大小
    size_t nodes = n / BufferSize + 1;
    map_size_ = nodes < 8 ? 8 : nodes + 2;
    map_ = new pointer[map_size_];

    // 居中分配节点区间
    map_pointer nstart = map_ + (map_size_ - nodes) / 2;
    map_pointer nfinish = nstart + nodes - 1;
    for (map_pointer p = nstart; p <= nfinish; ++p)
        *p = new T[BufferSize]; // 为每个节点分配缓冲区数组

    // 设置 start_ / finish_
    start_.set_node(nstart);
    finish_.set_node(nfinish);
    start_.cur_ = start_.first_;
    finish_.cur_ = finish_.first_ + (n % BufferSize);
}
```

### 3.2 deque 的容量操作
因为我们对迭代器进行了运算符重载，所以 `size()`直接可以返回 `finish_`与 `start_`相减即可，`empty`就直接判断`finish_`与 `start_`是否相当即可。而 `clear`的实现，用来清除整个 `deque`。但是需要 `deque` 的最初状态（无任何元素时）保有一个缓冲区，因此，`clear`完成之后恢复初始状态，一样要保留一个缓冲区 。

```cpp
// 大小与空判断
size_t size() const { return finish_ - start_; }
bool empty() const { return start_ == finish_; }

// 清空所有元素，重置为单区状态
void clear()
{
    for (map_pointer node = start_.node_; node <= finish_.node_; ++node)
        delete[] *node; // 释放每个缓冲区数组

    map_pointer center = map_ + map_size_ / 2;
    *center = new T[BufferSize]; // 新建单个缓冲区
    start_.set_node(center);
    start_.cur_ = start_.first_;
    finish_ = start_;
}

```

当使用 `resize(n)` 时，如果 `n` 大于当前列表的大小，那么会在列表末尾添加足够数量的默认值元素，使列表大小达到 `n` 。如果 `n` 小于当前列表的大小，那么会从列表末尾删除一些元素，使列表大小变为 `n` 。

```cpp
// 调整大小：缩小则移动 finish_，扩大则 push_back
void resize(size_t n, const T &val = T())
{
    if (n < size())
        finish_ = start_ + n;
    else
        while (size() < n)
            push_back(val);
}
```

### 3.3 deque 的访问操作
为了符合我们C语言访问数组的习惯，我们可以先重载`operator[]`。当然我们也要提供两种不同的接口：可读可写与可读不可写。并且使用引用返回，减少不必要的拷贝。

```cpp
// 重载 [] 运算符，提供对元素的可读写访问
T &operator[](size_t pos)
{
    assert(pos < size());
    return start_[pos];
}

// 常量版本的 [] 运算符，仅提供只读访问
const T &operator[](size_t pos) const
{
    assert(pos < size());
    return start_[pos];
}
```

同理我们也可以实现`front()`与`back()`函数。

```cpp
// 获取首尾元素
T &front() { return start_[0]; }
T &back() { return start_[size() - 1]; }
const T &front() const { return start_[0]; }
const T &back() const { return start_[size() - 1]; }
```

### 3.4 deque的修改操作
`deque`支持首尾操作， 首先我们将实现两个常用的修改函数：`push_back()`，`push_front`，与·`pop_front`，`pop_back`。其中 `push_back`，`push_front` 我可以直接复用 `insert`进行插入，而 `pop_front`，`pop_back`只需要复用 `erase`进行插入``即可。

```cpp
// push_back / push_front / pop_back / pop_front
void push_back(const T &val) { insert(end(), val); }
void push_front(const T &val) { insert(begin(), val); }
void pop_back() { erase(end() - 1); }
void pop_front() { erase(begin()); }
```

随后我们来实现数组的交换`swap()`函数，我们知道`deque`的交换其实就是指针`start_`，`finish_`，`map_`以及 `map_size_` 的交换。

```cpp
// 交换两者底层指针与状态
void swap(deque<T> &d)
{
    std::swap(start_, d.start_);
    std::swap(finish_, d.finish_);
    std::swap(map_, d.map_);
    std::swap(map_size_, d.map_size_);
}
```

接下来我们实现`insert()`与`erase()`两个函数。其中`insert()`在插入时可能扩容，这时就需要记录起始长度，方便更新迭代器返回。同样的为了防止迭代器失效，需要返回新的迭代器。

```cpp
// 在 pos 插入左值，逻辑同上，仅拷贝而非移动
iterator insert(iterator pos, const T &val)
{
    assert(pos >= begin() && pos <= end());
    size_t index = pos - start_;
    size_t sz = size();
    bool expanded = check_map_size();
    iterator iter;
    if (index < sz / 2)
    {
        if (expanded)
            *(start_.node_ - 1) = new T[BufferSize];
        iter = start_ - 1;
        while (iter + 1 != pos)
        {
            *iter = *(iter + 1);
            ++iter;
        }
        --start_;
    }
    else
    {
        if (expanded)
            *(finish_.node_ + 1) = new T[BufferSize];
        iter = finish_;
        while (iter != pos)
        {
            *iter = *(iter - 1);
            --iter;
        }
        ++finish_;
    }
    *iter = val;
    return iter;
}

// 删除 pos 位置元素，返回下一位置迭代器
iterator erase(iterator pos)
{
    assert(pos >= begin() && pos < end() && !empty());
    size_t index = pos - start_;
    size_t sz = size();
    iterator iter;

    if (index < sz / 2) // 前半段，向前覆盖
    {
        iter = pos;
        while (iter != start_)
        {
            *iter = *(iter - 1);
            --iter;
        }
        ++start_;
    }
    else // 后半段，向后覆盖
    {
        iter = pos + 1;
        while (iter != finish_)
        {
            *(iter - 1) = *iter;
            ++iter;
        }
        --finish_;
    }
    return start_ + index;
}
```

其中插入元素之后，可能会触发扩容机制，其核心逻辑是由 `check_map_size`控制。该函数的核心逻辑 通过检测 `start_` 或 `finish_` 的当前指针是否已经触及内部“中控数组”（map）最前或最后的缓冲区边缘来决定是否需要扩容，以保证两端插入不会越界。

一旦发现 `start_.cur_ == *map_` 或 `finish_.cur_ == (*(map_ + map_size_ - 1) + BufferSize - 1)`，就调用 `expanse_capacity(map_size_)` 分配一个更大的 map 并将已有的缓冲区指针居中复制过去，腾出两端空间这样在执行 `push_front` 或 `push_back` 时，map 始终保留足够的空闲节点，避免频繁的边界失败和拷贝移动带来的性能损耗其扩容策略 `new_map_sz = map_size_ + max(map_size_, add_num) + 2` 能够以摊销常数时间实现容量增长，兼顾空间与时间效率最后重新设置 `start_`/`finish_` 的 `node_`、`first_`、`last_`，确保迭代器在新 `map` 上仍然有效。

```cpp
// 检查中控数组边界，触发扩容返回 true
bool check_map_size()
{
    // 如果 start_ 或 finish_ 已经达到 map 边缘，则需要扩容
    if (start_.cur_ == *map_ || finish_.cur_ == (*(map_ + map_size_ - 1) + BufferSize - 1))
    {
        expanse_capacity(map_size_);
        return true;
    }
    return false;
}

// 扩展中控数组及其缓冲区容量
void expanse_capacity(size_t add_num)
{
    size_t old_nodes = finish_.node_ - start_.node_ + 1;              // 旧节点数
    size_t new_nodes = old_nodes + add_num;                           // 扩展后节点数
    size_t new_map_sz = map_size_ + std::max(map_size_, add_num) + 2; // 新 map 大小
    map_pointer new_map = new pointer[new_map_sz];                    // 分配新中控数组
    map_pointer new_start = new_map + (new_map_sz - new_nodes) / 2;
    map_pointer new_finish = new_start + old_nodes - 1;

    // 将旧缓冲区指针复制到新中控数组
    map_pointer dst = new_start;
    for (map_pointer src = start_.node_; src != finish_.node_ + 1; ++src)
        *dst++ = *src;

    delete[] map_; // 释放旧中控数组
    map_ = new_map;
    map_size_ = new_map_sz;
    // 更新 start_ 和 finish_ 的 node、first、last
    start_.set_node(new_start);
    finish_.set_node(new_finish);
}
```

并且 C++11 之后，`deque`还支持了 `emplace_back`与·`emplace_front`，能直接在 `deque`容器空间上直接构造元素，这点我们可以通过可变模版参数与定位 `new`实现。

```cpp
/** 在前端原地构造 */
template <typename... Args>
void emplace_front(Args &&...args)
{
    if (start_.cur_ != start_.first_)
    {
        new (start_.cur_ - 1) T(std::forward<Args>(args)...);
        --start_.cur_;
    }
    else
    {
        bool expanded = check_map_size();
        if (expanded)
            *(start_.node_ - 1) = new T[BufferSize];
        start_.set_node(start_.node_ - 1);
        start_.cur_ = start_.last_ - 1;
        new (start_.cur_) T(std::forward<Args>(args)...);
    }
}

// 原地构造新元素到末尾
template <typename... Args>
void emplace_back(Args &&...args)
{
    if (finish_.cur_ != finish_.last_) // 当前缓冲区还有空间
    {
        // 直接在当前位置构造对象
        new (finish_.cur_) T(std::forward<Args>(args)...);
        ++finish_.cur_;
    }
    else // 当前缓冲区已满，需要新的缓冲区
    {
        bool expanded = check_map_size(); // 检查并扩展中控数组
        if (expanded)
        {
            // 扩展后分配新缓冲区
            *(finish_.node_ + 1) = new T[BufferSize];
        }
        // 切换到下一个缓冲区节点
        finish_.set_node(finish_.node_ + 1);
        finish_.cur_ = finish_.first_;
        // 构造新元素
        new (finish_.cur_) T(std::forward<Args>(args)...);
        ++finish_.cur_;
    }
}

```



