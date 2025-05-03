# 一、string的具体实现思路
在实现 `string`之前，我们要先知道`basic_string`，它是一个动态字符串模板类，支持多种字符类型（如`char`、`wchar_t`），而 `string`就是`basic_string<char>`的一个别名。

## 1. char_traits 的实现
因为`basic_string`支持不同的种类字符的字符串，为了复用同一个容器 `basic_string`的操作，我们可以首先实现一个类，这个类的目的就是让将字符操作与容器管理解耦，而这个类我们就叫做 `char_traits`。

```cpp
    // 通用字符特性模板，提供字符类型的基本操作
    template <class CharType>
    struct char_traits
    {
        using char_type = CharType; // 字符类型别名

        // 计算以终止符结尾的字符串长度
        static size_t length(const char_type *str) noexcept
        {
            size_t len = 0;
            for (; *str != char_type(0); ++str) // 遍历直到遇到终止符
                ++len;
            return len;
        }

        // 按字典序比较两个字符串的前n个字符
        static int compare(const char_type *s1, const char_type *s2, size_t n) noexcept
        {
            for (; n; --n, ++s1, ++s2) // 逐字符比较
            {
                if (*s1 < *s2)
                    return -1; // 小于时返回-1
                if (*s2 < *s1)
                    return 1; // 大于时返回1
            }
            return 0; // 相等时返回0
        }

        // 安全拷贝n个字符（要求源和目标内存不重叠）
        static char_type *copy(char_type *dst, const char_type *src, size_t n) noexcept
        {
            assert(src + n <= dst || dst + n <= src); // 确保内存不重叠
            char_type *r = dst;
            for (; n; --n, ++dst, ++src) // 逐字符拷贝
                *dst = *src;
            return r;
        }

        // 安全移动n个字符（支持内存重叠情况）
        static char_type *move(char_type *dst, const char_type *src, size_t n) noexcept
        {
            char_type *r = dst;
            if (dst < src) // 正向拷贝（当目标在源前面时）
            {
                for (; n; --n, ++dst, ++src)
                    *dst = *src;
            }
            else if (src < dst) // 逆向拷贝（当目标在源后面时）
            {
                dst += n;
                src += n;
                for (; n; --n)
                    *--dst = *--src;
            }
            return r;
        }

        // 用指定字符填充内存区域
        static char_type *fill(char_type *dst, char_type ch, size_t count) noexcept
        {
            char_type *r = dst;
            for (; count; --count, ++dst) // 逐字符填充
                *dst = ch;
            return r;
        }
    };
```

其中 `move`操作，之所以会分为正向拷贝与逆向拷贝，就是因为可能存在同一个字符串拷贝，字符之间存在重叠的情况，如果都采用正向拷贝，`src < dst`时，末尾重叠的字符就会提前被覆盖，所以得逆向拷贝。

最后我们也可以为了 `string`特化一个 `char_traits<char>`，让其使用标准库函数，优化点性能。

```cpp
 // char类型特化版本，使用标准库函数优化性能
    template <>
    struct char_traits<char>
    {
        using char_type = char;
        // 直接调用标准库函数实现各操作
        static size_t length(const char_type *str) noexcept { return strlen(str); }
        static int compare(const char_type *s1, const char_type *s2, size_t n) noexcept { return memcmp(s1, s2, n); }
        static char_type *copy(char_type *dst, const char_type *src, size_t n) noexcept
        {
            assert(src + n <= dst || dst + n <= src);
            return (char *)memcpy(dst, src, n); // 内存拷贝
        }
        static char_type *move(char_type *dst, const char_type *src, size_t n) noexcept { return (char *)memmove(dst, src, n); } // 内存移动
        static char_type *fill(char_type *dst, char_type ch, size_t count) noexcept { return (char *)memset(dst, ch, count); }   // 内存填充
    };
```

## 2. basic_string的成员变量
`basic_string` 简单来说就是一个被封装可动态增长的字符顺序表，这与我们在数据结构中学的串非常类似，所以我们可以借助实现串的思路来大致模拟 `basic_string` 的结构。

其中`basic_string` 有三个成员变量，有存储数据的指针 `str_`，代表元素实际数量的 `size_`与 方便扩容的容量大小 `capacity_`

```cpp
 // 动态字符串模板类
    template <typename CharT, typename Traits = char_traits<CharT>>
    class basic_string
    {
        // 类型别名定义
        using char_type = CharT;
        using size_type = size_t;
    public:
        //....成员函数
    private:
        char_type *str_ = nullptr;   // 数据存储指针
        size_type size_ = 0;     // 当前元素数量
        size_type capacity_ = 0; // 当前分配容量
    };
```

值得注意的是`\0`既不占据有效长度的大小，也不占据容量的大小。

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746244928959-f2773f89-53a2-443a-901a-b2e3c4661e2f.jpeg)

## 3. basic_string的迭代器
在实现 `basic_string`的成员函数前，首先我们来模拟实现一下迭代器`iterator`，而在`basic_string`中迭代器`iterator`就是一个指针。所以我们直接使用 `using`取别名实现，`const_iterator`也是同理。

```cpp
using iterator = CharT *;
using const_iterator = const CharT *;
```

接下来我们来实现`begin()`与`end()`，其中`begin()`指向的是字符串的起始位置即`str_`，而`end()`指向有效字符最后的下一位即`\0`的位置。

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1721898756604-c0b369e8-47c1-42b4-9c33-12a6eb32d0b5.jpeg)

```cpp
 // 迭代器访问接口
iterator begin() noexcept { return str_; }             // 起始迭代器
const_iterator begin() const noexcept { return str_; } // const版本
iterator end() noexcept { return str_ + size_; }       // 末尾迭代器
const_iterator end() const noexcept { return str_ + size_; }
```

## 4. basic_string的成员函数
在知道 `basic_string` 的成员变量之后，接下来我们将探究`basic_string` 的成员函数，而常见成员函数的用法我相信早已熟悉 ，下面我们将来具体实现一下

### 4.1 basic_string的初始化与销毁
我们之前在学习`string`时知道其初始化方式有很多，可以通过默认构造函数给其初始化，也可以通过字符数组给其初始化。而移动构造与移动赋值，直接夺取源字符串资源即可。

```cpp
// 默认构造函数：创建空字符串（含终止符）
basic_string()
{
    str_ = new CharT[1];             // 分配最小内存
    Traits::fill(str_, CharT(0), 1); // 写入终止符
}

// C风格字符串构造函数：深拷贝内容
basic_string(const CharT *s)
{
    size_ = Traits::length(s);        // 获取源字符串长度
    capacity_ = size_;                // 容量与长度一致
    str_ = new CharT[capacity_ + 1];  // 分配足够内存
    Traits::copy(str_, s, size_ + 1); // 拷贝内容含终止符
}

// 拷贝构造函数：深拷贝对象
basic_string(const basic_string &o)
    : size_(o.size_), capacity_(o.capacity_)
{
    str_ = new CharT[capacity_ + 1];       // 分配新内存
    Traits::copy(str_, o.str_, size_ + 1); // 拷贝内容
}

// 移动构造函数：资源转移（原对象置空）
basic_string(basic_string &&o) noexcept
    : str_(o.str_), size_(o.size_), capacity_(o.capacity_)
{
    o.str_ = nullptr;          // 源对象指针置空
    o.size_ = o.capacity_ = 0; // 源对象尺寸清零
}

~basic_string() 
{ 
    size_ = capacity_ = 0;
    delete[] str_; 
    str_ = nullptr;
} // 析构时释放内存

// 拷贝赋值运算符：使用拷贝交换范式
basic_string &operator=(const basic_string &o)
{
    if (this != &o) // 防止自赋值
    {
        basic_string tmp(o); // 创建临时副本
        swap(tmp);           // 交换资源
    }
    return *this;
}

// 移动赋值运算符：直接接管资源
basic_string &operator=(basic_string &&o) noexcept
{
    if (this != &o) // 防止自移动
    {
        delete[] str_;           // 释放原有内存
        str_ = o.str_;           // 接管指针
        size_ = o.size_;         // 转移尺寸
        capacity_ = o.capacity_; // 转移容量
        o.str_ = nullptr;        // 置空源对象
        o.size_ = o.capacity_ = 0;
    }
    return *this;
}
```

其中拷贝构造我们可以通过一种取巧的方式实现：

首先通过构造出一个与原字符串相同的字符串`tmp`，然后让`this`所指向的字符串与其交换，这样出了作用域之后销毁的就是原`this`所指向的字符串。当然我们必须先将`this`所指向的字符串先初始化，不然析构函数去释放未初始化的空间会出错。

### 4.2 basic_string 的容量操作
`basic_string` 的常见的如 `size`，`empty`等成员函数，实现十分简单，直接实现即可。

```cpp
// 容量相关方法
size_type size() const { return size_; }           // 当前元素数量
size_type capacity() const { return capacity_; }   // 当前分配容量
bool empty() const noexcept { return size_ == 0; } // 判空检查
// 清空内容（尺寸归零，保留终止符）
void clear() noexcept
{
    size_ = 0;
    if (str_)
        Traits::fill(str_, CharT(0), 1); // 写入终止符
}
```

接下来我们来实现扩容函数`reserve()`与·`resize()`，其中`reserve()`最简单，只要新容量大于旧容量就发生扩容。

```cpp
// 预分配内存（至少扩容到n）
void reserve(size_type n)
{
    if (n > capacity_) // 仅当需要扩容时操作
    {
        CharT *tmp = new CharT[n + 1];      // 分配新内存
        Traits::copy(tmp, str_, size_ + 1); // 拷贝原有内容
        delete[] str_;                      // 释放旧内存
        str_ = tmp;                         // 更新指针
        capacity_ = n;                      // 更新容量
    }
}
```

而`resize()`的逻辑就比较复杂，需要分三种情况讨论。设字符串原来有效长度为`size`，容量为`capacity`，新容量为`n`

> 1. 当`n<size`时，`resize`会删除有效字符到指定大小。
> 2. 当`size<n<capcity`时，`resize`会补充有效字符(默认为'\0)到指定大小。
> 3. 当`n>capacity`时，`resize`会补充有效字符(默认为'\0)到指定大小。
>

```cpp
// 调整字符串长度（扩展时填充指定字符）
void resize(size_type n, CharT c = CharT())
{
    if (n > size_) // 扩展操作
    {
        reserve(n);                               // 确保容量足够
        Traits::fill(str_ + size_, c, n - size_); // 填充新增空间
    }
    size_ = n;              // 更新尺寸
    str_[size_] = CharT(0); // 确保终止符
}
```

### 4.3 basic_string的访问操作
为了符合我们C语言访问数组的习惯，我们可以先重载`operator[]`。当然我们也要提供两种不同的接口：可读可写与可读不可写。并且使用引用返回，减少不必要的拷贝。

```cpp
// 元素访问接口
CharT &operator[](size_type p) // 非const下标访问
{
    assert(p < size_); // 边界检查
    return str_[p];
}
const CharT &operator[](size_type p) const // const下标访问
{
    assert(p < size_);
    return str_[p];
}

```

同理我们也可以实现`front()`与`back()`函数。

```cpp
CharT &front() { return operator[](0); } // 首元素
const CharT &front() const { return operator[](0); }
CharT &back() { return operator[](size_ - 1); } // 末元素
const CharT &back() const { return operator[](size_ - 1); }
```

### 4.4 basic_string的修改操作
#### 4.4.1 字符串的添加
首先我们将实现两个常用的修改函数：`push_back()`与`append()`

```cpp
// 修改操作
void push_back(CharT ch) // 追加单个字符
{
    if (size_ + 1 > capacity_)                  // 容量检查
        reserve(capacity_ ? capacity_ * 2 : 4); // 按需扩容（初始容量为4）
    str_[size_++] = ch;                         // 写入字符
    str_[size_] = CharT(0);                     // 更新终止符
}
```

```cpp
void append(const CharT *s) // 追加字符串
{
    size_type l = Traits::length(s);      // 计算追加长度
    if (size_ + l > capacity_)            // 容量检查
        reserve(size_ + l);               // 扩容到刚好容纳
    Traits::copy(str_ + size_, s, l + 1); // 拷贝内容（含终止符）
    size_ += l;                           // 更新尺寸
}
```

而后我们可以复用前两个函数实现`operator+=()`。

```cpp
basic_string &operator+=(CharT ch)
{
    push_back(ch);
    return *this;
} // 追加字符运算符

basic_string &operator+=(const CharT *s)
{
    append(s);
    return *this;
} // 追加字符串运算符
```

最后我们来实现随机插入`insert()`函数。将`pos`位置后所有字符移动`len`个单位，如果为字符`len=1`，否则`len=字符串长度`

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1721978824007-f65d869d-a8ef-4c5c-a26b-ab41643ec435.jpeg)

```cpp
// 在指定位置插入字符（可能引发内存移动）
void insert(size_type pos, CharT ch)
{
    assert(pos <= size_);                       // 位置合法性检查
    if (size_ + 1 > capacity_)                  // 容量检查
        reserve(capacity_ ? capacity_ * 2 : 4); // 扩容策略

    // 移动后续字符腾出位置
    Traits::move(str_ + pos + 1, str_ + pos, size_ - pos + 1);
    str_[pos] = ch; // 插入新字符
    ++size_;        // 更新尺寸
}

// 在指定位置插入字符串
void insert(size_type pos, const CharT *s)
{
    assert(pos <= size_);
    size_type l = Traits::length(s); // 计算插入长度
    if (size_ + l > capacity_)       // 容量检查
        reserve(size_ + l);          // 扩容到刚好容纳

    // 移动原有数据腾出空间
    Traits::move(str_ + pos + l, str_ + pos, size_ - pos + 1);
    Traits::copy(str_ + pos, s, l); // 插入新内容
    size_ += l;                     // 更新尺寸
}
```

#### 4.4.2 字符串的删除
字符串的删除我们需要实现`pop_back()`与`erase()`两个函数。

```cpp
void pop_back() // 删除末尾字符
{
    if (size_ != 0)
    {
        --size_;                // 尺寸减一
        str_[size_] = CharT(0); // 更新终止符
    }
}
```

而随机删除`erase()`需要再定义一个类成员变量`npos`来实现，它为无符号数的`-1`，一般为整型的最大值

```cpp
inline static const size_type npos = -1; // 特殊常量表示无效位置
```

将`pos`位置后所有字符往前移动`len`个单位，如果为字符`len=1`，否则`len=字符串长度`

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1721979895720-d5b80844-a799-47a3-bb42-8cdc6c7933ac.jpeg)

```cpp
// 删除从pos开始的len个字符
void erase(size_type pos, size_type len = npos)
{
    assert(pos < size_);                   // 位置合法性检查
    if (len == npos || pos + len >= size_) // 删除到末尾的情况
    {
        size_ = pos;          // 直接截断
        str_[pos] = CharT(0); // 写入终止符
    }
    else // 部分删除
    {
        // 将后续内容前移覆盖
        Traits::move(str_ + pos, str_ + pos + len, size_ - pos - len + 1);
        size_ -= len; // 更新尺寸
    }
}
```



#### 4.4.3 字符串的交换
最后我们来实现字符串的交换`swap()`函数，我们知道`basic_string`的交换其实就是指针`str_`，`size_`，`capacity_`的交换。

```cpp
void swap(basic_string &o) noexcept // 交换两个对象内容
{
    std::swap(str_, o.str_);           // 交换指针
    std::swap(size_, o.size_);         // 交换尺寸
    std::swap(capacity_, o.capacity_); // 交换容量
}
```

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746249850526-9b7c701f-8db4-4895-9cee-140f8bfa1490.jpeg)

### 4.5 basic_string的其他操作
首先我们将常见字符串的比较函数实现，实现时相互之间还可以复用。

```cpp
// 比较运算符
bool operator<(const basic_string &s) const // 字典序小于比较
{
    size_type m = std::min(size_, s.size_);
    int c = Traits::compare(str_, s.str_, m);    // 比较共同长度部分
    return c < 0 || (c == 0 && size_ < s.size_); // 短字符串优先
}
bool operator>(const basic_string &s) const { return s < *this; } // 反向调用
bool operator==(const basic_string &s) const                      // 完全相等比较
{
    return size_ == s.size_ && Traits::compare(str_, s.str_, size_) == 0;
}
bool operator<=(const basic_string &s) const { return !(*this > s); } // 组合逻辑
bool operator>=(const basic_string &s) const { return !(*this < s); }
bool operator!=(const basic_string &s) const { return !(*this == s); }
```

接下来让我们实现流插入`operator<<()`与流提取`operator>>()`。为了让流插入与流提取符合我们的代码习惯 `(cin>>str cout<<str)`，我们将其定义为友元函数。

```cpp
// I/O操作友元函数
friend std::istream &operator>>(std::istream &is, basic_string &str)
{
    CharT *buf = new CharT[4096]; // 临时缓冲区
    is >> buf;                    // 从输入流读取
    basic_string t(buf);          // 构造临时对象
    str = std::move(t);           // 移动赋值
    delete[] buf;                 // 释放缓冲区
    return is;
}

friend std::ostream &operator<<(std::ostream &os, const basic_string &str)
{
    for (size_type i = 0; i < str.size_; ++i) // 逐字符输出
        os << str.str_[i];
    return os;
}
```

最后我们实现`c_str()` ，`find()`与`substr()`等函数即可。

```cpp
const CharT *c_str() const { return str_; } // C风格字符串指针
// 查找功能
size_type find(CharT ch, size_type pos = 0) const // 查找字符
{
    for (; pos < size_; ++pos) // 线性搜索
        if (str_[pos] == ch)
            return pos;
    return npos; // 未找到
}

size_type find(const CharT *s, size_type pos = 0) const noexcept // 查找子串
{
    size_type l = Traits::length(s); // 子串长度
    for (; pos + l <= size_; ++pos)  // 滑动窗口遍历
    {
        if (Traits::compare(str_ + pos, s, l) == 0) // 匹配检查
            return pos;
    }
    return npos;
}

basic_string substr(size_type pos, size_type len = npos) const // 获取子串
{
    basic_string r;
    if (pos > size_)
        return r; // 非法位置返回空

    if (len == npos || pos + len > size_) // 处理默认长度
        len = size_ - pos;

    r.reserve(len + 1);                    // 预分配内存
    Traits::copy(r.str_, str_ + pos, len); // 拷贝内容
    r.size_ = len;                         // 设置尺寸
    r.str_[len] = CharT(0);                // 终止符
    return r;
}

```

最后我们按照不同种类的字符，去复用 `basic_string`即可。

```cpp
using string = basic_string<char>;
using wstring = basic_string<wchar_t>;
```

