
## 1. vector的成员变量
`vector`的底层其实就是我们在数据结构学习的顺序表，但是与顺序表不同的是`vector`的成员变量是三个迭代器，也可以说是三个指针。但是这里有一个很特殊的存在 vector<bool>，这个类型非常特殊，并不是特别好处理，所以我直接在这里禁止。

下面是`vector`的成员变量：

```cpp
template <typename T>
class vector
{
    static_assert(!std::is_same<bool, T>::value, "vector<bool> is abandoned in zstl");
public:
    // 用原始指针模拟迭代器
    using iterator = T *;
    using const_iterator = const T *;
public:
    //...成员函数
private:
    // 指向容器第一个元素的指针
    iterator start_ = nullptr;
    // 指向容器最后一个元素之后的位置的指针
    iterator finish_ = nullptr;
    // 指向已分配内存结束位置的指针
    iterator end_of_storage_ = nullptr;
};
```

其中`start_`指向起始位置，`finish_`指向有效数据末尾的后一个位置，最后`end_of_storage_`指向容量大小末尾的后一个位置。

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1722584824831-b06ed5bb-1c2c-4896-b9bb-b3195dc2f1c8.jpeg)

## 2. vector 的迭代器
首先我们来模拟实现一下迭代器`iterator`，而在`vector`中迭代器`iterator`与`string`中的迭代器类似 本质就是一个指针。所以我们直接使用 `using`取别名直接实现。

```cpp
// 用原始指针模拟迭代器
using iterator = T *;
using const_iterator = const T *;
```

接下来我们来实现`begin()`与`end()`，其中`begin()`指向的是数组的起始位置即`start_`，而`end_`指向有效长度最后的下一位即`finish_`的位置。

```cpp
// 返回指向起始元素的迭代器
iterator begin()
{
    return start_;
}

// 返回指向最后一个元素之后的迭代器
iterator end()
{
    return finish_;
}

// 常量版本的 begin()，用于只读访问
const_iterator begin() const
{
    return start_;
}

// 常量版本的 end()
const_iterator end() const
{
    return finish_;
}

```

## 3. vector的成员函数
在知道 `vector` 的成员变量之后，接下来我们将探究`vector` 的成员函数，而常见成员函数的用法我相信早已熟悉 ，下面我们将来具体实现一下。

### 3.1 vector的初始化与销毁
我们之前在学习`vector`时知道其初始化方式有很多，可以通过默认构造函数给其初始化，`n` 个 `val` 初始化，也可以通过迭代器初始化。而移动构造与移动赋值，直接夺取资源即可。

```cpp
// 默认构造函数，不做任何初始化
vector() = default;
// 析构函数，释放 vector 内部申请的内存空间
~vector()
{
    if (start_)
    {
        delete[] start_;
        start_ = finish_ = end_of_storage_ = nullptr;
    }
}

// 拷贝构造函数：复制另一个 vector 对象
vector(const vector<T> &v)
{
    // 分配足够的内存存储 v 的所有元素
    reserve(v.size());

    // 逐个调用 push_back 将 v 中的元素复制进来
    for (auto &e : v)
    {
        push_back(e);
    }
}

vector(std::initializer_list<T> lt)
{
    // 分配足够的内存存储 v 的所有元素
    reserve(lt.size());

    // 逐个调用 push_back 将 v 中的元素复制进来
    for (auto &e : lt)
    {
        push_back(e);
    }
}

// 赋值重载
vector<T> &operator=(const vector<T> &v)
{
    if(this != &v)
    {
        vector<T> tmp(v);
        swap(tmp);
    }
    return *this;
}

// 范围构造函数：根据迭代器 [first, last) 内的元素构造 vector
template <typename InputIterator>
vector(InputIterator first, InputIterator last)
{
    while (first != last)
    {
        push_back(*first);
        ++first;
    }
}

// 构造函数：创建包含 n 个元素，并用 val 初始化每个元素
vector(int n, const T &val = T())
{
    reserve(n);
    for (int i = 0; i < n; i++)
    {
        push_back(val);
    }
}

// 重载构造函数：支持 size_t 类型的 n
vector(size_t n, const T &val = T())
{
    reserve(n);
    for (int i = 0; i < n; i++)
    {
        push_back(val);
    }
}

// 移动构造
vector(vector&& v)
:start_(v.start_),finish_(v.finish_),end_of_storage_(v.end_of_storage_)
{
    v.start_ = v.finish_ = v.end_of_storage_ = nullptr;
}

// 移动赋值
vector &operator=(vector &&v)
{
    if (this != &v)
    {
        delete[] start_;
        start_ = v.start_;
        finish_ = v.finish_;
        end_of_storage_ = v.end_of_storage_;
        v.start_ = v.finish_ = v.end_of_storage_ = nullptr;
    }
    return *this;
}
```

这里注意不能利用`memcpy()`等库函数进行拷贝拷贝构造，因为这些函数都是进行的**浅拷贝**。如果模版参数`T`是`string`，`vector`等自定义类型，拷贝的是地址，指向的是同一片空间。当程序结束回收内存时就会发生内存错误。

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1723217512545-e8e6ec94-b4a5-42a7-8199-b952997c59d4.jpeg)

### 3.2 vector的容量操作
首先我们先实现返回数组有效长度的`size()` 与容量大小的`capacity()`。并且为了适配`const`对象，最后用`const`修饰`this`指针。而 `clear`不释放内存，仅重置结束指针。

```cpp
// 返回当前 vector 中存储的元素个数
size_t size() const
{
    return finish_ - start_;
}
// 返回当前分配的内存容量（单位：元素个数）
size_t capacity() const
{
    return end_of_storage_ - start_;
}
// 判断 vector 是否为空
bool empty() const
{
    return size() == 0;
}
// 清空 vector 中的所有元素（不释放内存，仅重置结束指针）
void clear()
{
    finish_ = start_;
}
```

接下来我们来实现扩容函数`reserve()`与·`resize()`，其中`reserve()`最简单，只要新容量大于旧容量就发生扩容，其中注意需要提前记录`size`大小，防止数组异地扩容原数组释放之后找不到原数组大小。

```cpp
// 为 vector 分配至少 n 个元素的存储空间（扩容操作）
void reserve(size_t n)
{
    // 当请求的容量大于当前容量时才扩容
    if (n > capacity())
    {
        size_t old_size = size();
        T *tmp = new T[n]; // 申请新的内存块

        // 将原有元素复制到新的内存中
        for (size_t i = 0; i < old_size; i++)
        {
            tmp[i] = start_[i];
        }
        // 释放旧的内存块
        delete[] start_;

        // 更新内部指针
        start_ = tmp;
        finish_ = start_ + old_size;
        end_of_storage_ = start_ + n;
    }
}
```

而`resize()`的逻辑就比较复杂，需要分三种情况讨论。设字符串原来有效长度为`size`，容量为`capacity`，新容量为`n`

> 1. 当`n<size`时，`resize`会删除有效字符到指定大小。
> 2. 当`size<n<capcity`时，`resize`会补充有效字符(默认为0)到指定大小。
> 3. 当`n>capacity`时，`resize`会补充有效字符(默认为0)到指定大小。
>

```cpp
// 改变 vector 的大小为 n，若扩容则新增元素使用 val 初始化
void resize(size_t n, const T &val = T())
{
    if (n < size())
    {
        // 缩容时，直接将结束指针移到新位置（不释放内存）
        finish_ = start_ + n;
    }
    else
    {
        // 若扩容，则先确保内存足够，然后依次赋值初始化新区域
        reserve(n);
        while (finish_ != start_ + n)
        {
            *finish_ = val;
            ++finish_;
        }
    }
}

```

### 3.3 vector的访问操作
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

### 3.4 vector的修改操作
首先我们将实现两个常用的修改函数：`push_back()`与`pop_back()`。其中 `push_back`我可以直接复用 `insert`进行尾插，而`pop_back`只需要进行伪删除 `--finish_`即可。

```cpp
// 在 vector 尾部添加一个新元素
void push_back(const T &val)
{
    insert(end(), val);
}

// 移除 vector 尾部的元素
void pop_back()
{
    // 先确保 vector 非空，再移动结束指针
    assert(!empty());
    --finish_;
}
```

随后我们来实现数组的交换`swap()`函数，我们知道`vector`的交换其实就是指针`start_`，`finish_`，`end_of_storage_`的交换。

```cpp
// 交换两个 vector 内部数据的指针，效率高，不需要复制元素
void swap(vector<T> &v)
{
    std::swap(start_, v.start_);
    std::swap(finish_, v.finish_);
    std::swap(end_of_storage_, v.end_of_storage_);
}
```

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1722607469718-a84c9f0f-a5f5-453c-81db-df568e9285af.jpeg)

接下来我们实现`insert()`与`erase()`两个函数。其中`insert()`在插入时可能扩容，这时就需要记录起始长度，方便更新迭代器返回。同样的为了防止迭代器失效，需要返回新的迭代器。

```cpp
// 在指定位置 pos 插入元素 val
iterator insert(iterator pos, const T &val)
{
    assert(pos >= start_);
    assert(pos <= finish_);

    // 如果当前内存不足，则先扩容并重新定位 pos
    if (finish_ == end_of_storage_)
    {
        size_t len = pos - start_;
        size_t new_size = capacity() == 0 ? 4 : capacity() * 2;
        reserve(new_size);
        pos = start_ + len;
    }

    // 将 pos 后的元素全部向后移动一位，空出插入位置
    iterator end = finish_;
    while (end > pos)
    {
        *end = *(end - 1);
        --end;
    }
    // 插入新元素
    *end = val;
    ++finish_;
    return pos;
}

// 删除指定位置 pos 的元素，并返回删除位置
iterator erase(iterator pos)
{
    assert(pos >= start_ && pos < finish_);
    iterator end = pos + 1;
    // 将 pos 后面的所有元素依次前移覆盖被删除的元素
    while (end != finish_)
    {
        *(end - 1) = *end;
        ++end;
    }
    --finish_;
    return pos;
}
```

并且 C++11 之后，`vector`还支持了 `emplace_back`，能直接在 `vector`容器空间上直接构造元素，这点我们可以通过可变模版参数与定位 `new`实现。

```cpp
// emplace_back 接口
template <typename... Args>
void emplace_back(Args &&...args)
{
    if (finish_ == end_of_storage_)
    {
        reserve(capacity() == 0 ? 4 : capacity() * 2);
    }
    // 在 finish_ 位置原地构造元素
    new (finish_) T(std::forward<Args>(args)...);
    ++finish_;
}
```



