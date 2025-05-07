在`STL`标准库中的`unordered_set`与`unordered_map`都是用哈希表实现的，所以我们实现方式自然是对哈希表进行二次封装。所以在讲解 `unordered_set`与 `unordered_map`之前，会对哈希表进行调整与封装。当然，我在这里并不会对哈希表的细节进行任何讨论，如果你对哈希表这种数据结构比较陌生，或许你可以看看我的上一篇哈希表的文章。

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/40801459/1746601116155-ff07cb1e-36ea-498e-b008-5e3bd6df8699.jpeg)

## 1. 哈希表的迭代器
我们实现的哈希表迭代器通过模板参数 `Ref` 和 `Ptr` 区分普通迭代器与const迭代器（分别对应 `T&/T*` 和 `const T&/const T*`），内部维护节点指针 `node_`（ 指向当前元素）和哈希表指针ht_（用于访问桶数组）。为访问哈希表私有成员（如桶数组 `tables_`），迭代器被声明为哈希表的友元类。迭代器重载了 `*`、`->` 操作符以访问节点数据，因为 `unordered_set` 与 `unordered_map` 时典型的单向迭代器，所有只有 `++` 运算符，其中 `++` 操作符实现跨桶遍历：若当前节点有后继则直接移动，否则按哈希函数计算下一桶索引，直至找到非空桶或结束。

```cpp
// 前向声明哈希表模板
template <typename K, typename T, typename Hash, typename Compare>
class HashTable;

// 哈希表迭代器，用于遍历所有元素
template <typename Key, typename Value, typename Ref, typename Ptr,
      typename HashFunc, typename CompareFunc>
struct HashTableIterator
{
    using Node = HashNode<Value>;
    using HT = HashTable<Key, Value, HashFunc, CompareFunc>;
    using Self = HashTableIterator<Key, Value, Ref, Ptr, HashFunc, CompareFunc>;
    
    Node *node_;   // 当前节点
    const HT *ht_; // 所属哈希表
    
    HashTableIterator(Node *node, const HT *ht)
        : node_(node), ht_(ht) {}
    
    // 获取节点数据
    Ref operator*()const { return node_->data_; }
    Ptr operator->()const { return &node_->data_; }
    
    // 前置++：移动到下一个节点或下一个非空桶
    Self &operator++()
    {
        UKeyOfValue kov_;
        HashFunc hash_;
        if (node_ && node_->next_)
        {
            node_ = node_->next_;
        }
        else if (node_)
        {
            // 当前链表结束，查找下一个非空桶
            size_t bucket_num = ht_->tables_.size();
            size_t index = hash_(kov_(node_->data_)) % bucket_num;
            ++index;
            while (index < bucket_num)
            {
                if (ht_->tables_[index])
                {
                    node_ = ht_->tables_[index];
                    break;
                }
                ++index;
            }
            if (index == bucket_num)
                node_ = nullptr; // 结束
        }
        return *this;
}

// 后置++：保留旧状态
Self operator++(int)
{
    Self tmp(*this);
    ++(*this);
    return tmp;
}

bool operator!=(const Self &s) const { return node_ != s.node_; }
bool operator==(const Self &s) const { return node_ == s.node_; }
};

```

而在 `unordered_set`与 `unordered_map`中，直接 `using`关键字对对应的迭代器取别名即可，其中需要注意的就是 `unordered_set` 容器使用 `iterator`就是`const_iterator` ，以禁止修改键值。

```cpp
// hash_table.hpp
using iterator = HashTableIterator<K, T, T &, T *, Hash, Compare>;
using const_iterator = HashTableIterator<K, T, const T &, const T *, Hash, Compare>;


// assoc_hash.hpp
// 底层哈希表类型
using hash_type = HashTable<Key, value_type, Hash, Compare>;
// unordered_set容器使用const_iterator禁止修改键值，map使用普通iterator允许修改value部分
using const_iterator = typename hash_type::const_iterator;
using iterator = std::conditional_t<
    std::is_same_v<Mapped, hash_null_type>,
    const_iterator,
    typename hash_type::iterator>;
```

因为`unordered_set`中的迭代器为了防止`key`被修改，将普通迭代器也设为`const`迭代器。但这就引发了一个问题就是：普通迭代器调用仍是哈希表的普通迭代器，返回普通迭代器并不与`const`迭代器兼容，为了解决这个问题我们仍需要在迭代器中重载一个普通迭代器初始化`const`迭代器的构造函数。

```cpp
// 允许不同类型的迭代器转换
HashTableIterator(const HashTableIterator<Key, Value, Value &, Value *, HashFunc, CompareFunc> &it)
    : node_(it.node_), ht_(it.ht_) {}
```

当然`++`运算符的实现不止上面一种，我同样可将哈希表中的数据维护成一个链表。这时桶中节点就有两个指针，一个维护哈希桶，一个维护单链表。这时`begin()`就可以指向单链表的起始节点，`end()`同样为`nullptr`，`++`运算符就可以直接通过下一个节点指针来得到。

![画板](https://cdn.nlark.com/yuque/0/2024/jpeg/40801459/1724835397635-7a6e7b33-1d7f-4e3f-a71d-4378df58821a.jpeg)

最后我们直接在对应的类中复用哈希表中的接口就可以实现`unordered_set/unordered_map`的成员函数。

```cpp
// hash_table.hpp
// 返回第一个元素与末尾的迭代器
iterator begin()
{
    Node *cur = nullptr;
    for (int i = 0; i < tables_.size(); ++i)
    {
        if (tables_[i])
        {
            cur = tables_[i];
            break;
        }
    }
    return iterator(cur, this);
}
iterator end() { return iterator(nullptr, this); }

// assoc_hash.hpp
/* 迭代器访问 */
iterator begin() noexcept { return hash_.begin(); }
const_iterator begin() const noexcept { return hash_.begin(); }
iterator end() noexcept { return hash_.end(); }
const_iterator end() const noexcept { return hash_.end(); }
```

## 2. 哈希表的改造
其中哈希表的接口如下：

```cpp
template<class K, class V>
class HashTable
```

第一个参数代表`key`，第二个参数为`key`或者`key`与`value`形成的键值对。对于`unordered_set`来说，第一个模版参数与第二个模版参数相同；对于`unordered_map`来说，第一个参数为`key`，第二个参数为`key`与`value`形成的键值对。

当然你可能会疑惑为什么需要第一个模版参数K，不是可以通过第二个模版参数获取K吗？

因为对于`unordered_set`来说，直接使用第二个模版参数时没有任何问题的，但是对于`unordered_map`来说，查找与删除等操作是以`key`作为查找基准的，虽然说可以通过`.first`获取对应的`key`元素，但是由于`unordered_set`与`unordered_map`封装的是同一个哈希表，`unordered_set`中的`key`并不存在像`.first`这样的操作。所以为了使`unordered_set`与`unordered_map`能封装同一个哈希表，最好增加一个模版参数获取对应的`key`

### 2.1 改造哈希表的节点
其中哈希表的节点类型就是模版参数`T`，并且构造函数我们采用完美转发构造，适配左值，右值与参数包所有情况，所以我们对节点改造如下：

```cpp
// 哈希节点，用于链表存储冲突的元素
template <typename T>
struct HashNode
{
    T data_;         // 存储的数据
    HashNode *next_ = nullptr; // 指向下一个节点

    // 完美转发构造函数
    template <typename... Args>
    HashNode(Args &&...args)
    :data_(std::forward<Args>(args)...)
    {
    }
};
```

### 2.2 改造哈希表
#### 2.2.1 增加仿函数
因为我们的哈希表是同时适配 `unordered_set`与 `unordered_map`的，所有为了方便获取其 `key`值，我们需要在哈希表中定义一个仿函数 `KeyOfValue`。

```cpp
// hash_table.hpp
// 键提取器：从 value_type 中获取 key
struct UKeyOfValue
{
    template <typename K, typename V>
    const K &operator()(const std::pair<const K, V> &kv) const
    {
        return kv.first;
    }

    template <typename K>
    const K &operator()(const K &k) const
    {
        return k;
    }
};
```

同时我们也可以在 `unordered_set`与 `unordered_map`中定义一个仿函数，通过模板参数传入，进行比较方式的控制。当然我们也可以将这些仿函数放入一个单独的头文件，方便其他容器使用，这个公共的头文件其实就是我们 `functional`。

```cpp
// set.hpp与map.hpp中
// 比较仿函数
// 比较器
template <typename T>
struct equal_to
{
    bool operator()(const T &t1, const T &t2)const
    {
        return t1 < t2;
    }
};

```

然后我们将所有需要比较`key`的函数利用仿函数进行替换，我们这里就以 `find` 为例。

```cpp
// 查找元素
iterator find(const K &key) const
{
    if (tables_.empty())
        return iterator(nullptr, this);

    size_t index = hash_(key) % tables_.size();
    Node *cur = tables_[index];
    while (cur)
    {
        if (com_(kov_(cur->data_), key))
            return iterator(cur, this);
        cur = cur->next_;
    }
    return iterator(nullptr, this);
}
```

但是还有一个问题就是：在哈希表中的哈希函数一般都需要进行取模操作，而有些自定义类型如`string`就无法直接进行取模操作，这时我们就需要通过某种方法将`string`转化为整型，然后再带入哈希函数求对应的下标。但遗憾的是，我们无法找到一种能实现字符串和整型之间一对一转换的方法，因为在计算机中，整型的大小是有限的，比如用无符号整型能存储的最大数字是`4294967295`，但是不同字符串能组合的数字是无限的，以无限对有限，这就意味着无论哪种哈希函数都可能存在哈希冲突。

> 经过大量研究发现`BKDRHash`算法无论是在实际效果还是编码实现中，效果都是最突出的。该算法由于在**Brian Kernighan**与**Dennis Ritchie**的`《The C Programing Language》`一书被展示而得名，是一种简单快捷的`hash`算法，也是`Java`目前采用的字符串的`hash`算法
>

所以同理我们也需要在哈希表中的模版参数添加一个仿函数作为默认的转换函数，这个转换函数我们将其设为缺省值，方便使用者根据不同类型传参不同的仿函数。

```cpp
template <typename K, typename T, typename Hash, typename Compare>
class HashTable
```

然后我们在哈希表中实现对应的转换函数，并针对特定的类型进行特化：

```cpp
//assoc_hash.hpp
namespace std
{
    template <>
    struct hash<zstl::string>
    {
        size_t operator()(const zstl::string &s) const
        {
            size_t value = 0;
            for (auto ch : s)
            {
                value = value * 131 + ch;
            }
            return value;
        }
    };
}
```

#### 2.2.2 改造插入
接下来我们改造`insert`函数，除了比较大于需要用仿函数替换以外，我们还需要对返回值进行改造：对于 `unordered_set/unordered_map`返回值是一个`pair`，第一个参数是一个迭代器，第二个参数是一个`bool`值。但是对于 `unordered_multiset/unordered_multimap`返回的就是一个迭代器 `iterator`。

> + 若待插入元素的键值`key`在容器当中不存在，则`insert`函数插入成功，并返回插入后元素的迭代器和`true`/迭代器。
> + 若待插入元素的键值`key`在容器当中已经存在，则`insert`函数插入失败，并返回容器当中键值为`key`的元素的迭代器和`false`/迭代器。
>

因为 `multiset/multimap`与 `set/map`唯一的区别就是是否支持键值冗余，所有我们只需要在红黑树中最后统一实现的对应的函数 `emplace_unique`与 `emplace_duplicate`即可。

```cpp
// emplace 接口（唯一插入）
template <typename... Args>
std::pair<iterator, bool> emplace_unique(Args &&...args)
{
    Node *new_node = new Node(std::forward<Args>(args)...);
    // 已存在则不插入
    auto it_pair = find(kov_(new_node->data_));
    if (it_pair != end())
        return {it_pair, false};

    // 负载因子 >= 1 时扩容
    if (size_ == tables_.size())
    {
        rehash();
    }
    // 插入到头部
    size_t index = hash_(kov_(new_node->data_)) % tables_.size();
    new_node->next_ = tables_[index];
    tables_[index] = new_node;
    ++size_;
    return {iterator(new_node, this), true};
}

// emplace 接口（重复插入）
template <typename... Args>
iterator emplace_duplicate(Args &&...args)
{
    Node *new_node = new Node(std::forward<Args>(args)...);
    // 负载因子 >= 1 时扩容
    if (size_ == tables_.size())
    {
        rehash();
    }
    // 插入到头部
    size_t index = hash_(kov_(new_node->data_)) % tables_.size();
    Node *cur = tables_[index];
    Node *prev = nullptr; // 尾插
    while (cur)
    {
        if (com_(kov_(cur->data_), kov_(new_node->data_)))
        {
            break;
        }
        prev = cur;
        cur = cur->next_;
    }

    if (prev == nullptr)
    {
        new_node->next_ = tables_[index];
        tables_[index] = new_node;
    }
    else
    {
        prev->next_ = new_node;
        new_node->next_ = cur;
    }

    ++size_;
    return iterator(new_node, this);
}
```

#### 2.2.3 改造删除
删除函数中除了比较需要用仿函数替换，以及需要将`key`通过对应的转换函数转换以外没什么需要注意的地方。

```cpp
// 删除元素，返回是否成功
iterator erase(const_iterator pos)
{
    // 1. 如果不存在
    if (pos.node_ == nullptr || tables_.empty())
    {
        return iterator(nullptr, this);
    }

    // 2. 如果存在
    size_t index = hash_(kov_(*pos)) % tables_.size();
    const_iterator tmp = pos;
    ++tmp;
    iterator next_it(tmp.node_, this); // 找到下一个迭代器
    Node *prev = nullptr;
    Node *cur = tables_[index];
    while (cur)
    {
        if (cur == pos.node_)
        {
            if (prev != nullptr)
            {
                prev->next_ = cur->next_;
            }
            else
            {
                tables_[index] = cur->next_;
            }
            delete cur;
            --size_;
            break;
        }
        prev = cur;
        cur = cur->next_;
    }
    return next_it;
}
iterator erase(const_iterator first, const_iterator last)
{
    // 如果删除整个树，直接 clear
    if (first == begin() && last == end())
    {
        clear();
        return end();
    }
    const_iterator it = first;
    const_iterator it_end = last;
    while (it != it_end)
    {
        it = erase(it);
    }
    return iterator(it_end.node_, this);
}
size_t erase(const K &key)
{
    const_iterator iter = find(key);
    if (iter == end())
        return 0;
    erase(iter);
    return 1;
}
```

### 2.3 其他接口
最后我们再来实现 `equal_range`，`equal_range`函数即返回所有与 key 相等的元素范围，直接根据 `key`值遍历查找即可。

```cpp
// equal_range: 返回所有与 key 相等的元素范围
std::pair<iterator, iterator> equal_range(const K &key) const
{
    // 为空直接返回
    if (tables_.empty())
        return {iterator(nullptr, this), iterator(nullptr, this)};
    size_t index = hash_(key) % tables_.size();
    Node *cur = tables_[index];
    Node *first = nullptr;
    Node *last = nullptr;

    // 在链表中查找所有匹配节点
    while (cur)
    {
        if (com_(kov_(cur->data_), key))
        {
            if (first == nullptr)
            {
                first = cur;
            }
            last = cur;
        }
        cur = cur->next_;
    }

    if (first == nullptr)
    {
        return {iterator(nullptr, this), iterator(nullptr, this)};
    }

    iterator it_first(first, this);
    iterator it_last(last, this);
    ++it_last;
    return {it_first, it_last};
}
```

## 3. unordered_set与unordered_map的结构
构造完哈希表之后，我们可以着手实现 `unordered_set`与 `unordered_map`， 因为`unordered_set`与 `unordered_map`在实现的过程中，会出现大量冗余代码，毕竟是对同一个哈希表进行封装。并且不要忘记了，`unordered_multiset`与 `unordered_multimap`也同样会复用这个哈希表。所以我们可以采用一下一些模版元编程的技巧，进行简化代码。

```cpp
// 空类型标记，用于模板元编程中区分unordered_set和map
struct hash_null_type
{
};

/**
 * @brief 通用关联容器模板，基于哈希表实现
 *
 * @tparam Key        键类型
 * @tparam Mapped     映射值类型。设为null_type时表示unordered_set容器
 * @tparam Compare    键比较函数对象类型
 * @tparam Unique     是否强制键唯一。true为类似std::unordered_set/map，false为类似unordered_multiset/map
 */
template <typename Key, typename Mapped, typename Hash, typename Compare, bool Unique>
class assoc_hash
{
public:
    // 根据Mapped类型决定值类型：unordered_set时为Key，map时为pair<const Key, Mapped>
    using value_type = std::conditional_t<
        std::is_same_v<Mapped, hash_null_type>,
        Key,
        std::pair<const Key, Mapped>>;

    // 底层哈希表类型
    using hash_type = HashTable<Key, value_type, Hash, Compare>;
private:
    hash_type hash_; // 底层红黑树实现
};
```

其中需要注意的是，很多模版元编程的使用语法都是 C++17 之后支持的，所以使用这些语法之前，需要将编译器标准调到 C++17 以及以上。

最后我们直接调用哈希表相对应的函数，即可完成实现。

```cpp
#pragma once
#include "hash_table.hpp"
// 空类型标记，用于模板元编程中区分unordered_set和map
struct hash_null_type
{
};

/**
 * @brief 通用关联容器模板，基于哈希表实现
 *
 * @tparam Key        键类型
 * @tparam Mapped     映射值类型。设为null_type时表示unordered_set容器
 * @tparam Compare    键比较函数对象类型
 * @tparam Unique     是否强制键唯一。true为类似std::unordered_set/map，false为类似unordered_multiset/map
 */
template <typename Key, typename Mapped, typename Hash, typename Compare, bool Unique>
class assoc_hash
{
public:
    // 根据Mapped类型决定值类型：unordered_set时为Key，map时为pair<const Key, Mapped>
    using value_type = std::conditional_t<
        std::is_same_v<Mapped, hash_null_type>,
        Key,
        std::pair<const Key, Mapped>>;

    // 底层哈希表类型
    using hash_type = HashTable<Key, value_type, Hash, Compare>;

    // unordered_set容器使用const_iterator禁止修改键值，map使用普通iterator允许修改value部分
    using const_iterator = typename hash_type::const_iterator;
    using iterator = std::conditional_t<
        std::is_same_v<Mapped, hash_null_type>,
        const_iterator,
        typename hash_type::iterator>;

public:
    /* 迭代器访问 */
    iterator begin() noexcept { return hash_.begin(); }
    const_iterator begin() const noexcept { return hash_.begin(); }
    iterator end() noexcept { return hash_.end(); }
    const_iterator end() const noexcept { return hash_.end(); }

public:
    // 默认构造/拷贝/移动构造函数
    assoc_hash() = default;
    assoc_hash(const assoc_hash &) = default;
    assoc_hash &operator=(const assoc_hash &) = default;
    assoc_hash(assoc_hash &&h) = default;
    assoc_hash &operator=(assoc_hash &&h) = default;
    ~assoc_hash() = default;

    /**
     * @brief 初始化列表构造函数
     * @param il 包含初始元素的初始化列表
     * @details 逐个元素构造，允许重复元素的插入（取决于Unique参数）
     */
    assoc_hash(std::initializer_list<value_type> il)
    {
        for (auto &e : il)
        {
            emplace(std::move(e));
        }
    }

    /* 容量查询 */
    bool empty() const noexcept { return hash_.empty(); }
    size_t size() const noexcept { return hash_.size(); }

    /* 查找操作 */
    iterator find(const Key &k) const { return hash_.find(k); }

    // 获取键值范围
    std::pair<iterator, iterator> equal_range(const Key &k)
    {
        return hash_.equal_range(k);
    }
    std::pair<const_iterator, const_iterator> equal_range(const Key &k) const
    {
        return hash_.equal_range(k);
    }

    /**
     * @brief 统计键出现的次数
     * @param key 要统计的键值
     * @return size_t 键在容器中的出现次数
     * @note Unique=true时返回0或1，Unique=false时返回实际数量
     */
    size_t count(const Key &key) const
    {
        auto p = equal_range(key);
        size_t cnt = 0;
        for (auto it = p.first; it != p.second; ++it)
            ++cnt;
        return cnt;
    }

    /* 删除操作 */
    iterator erase(const_iterator pos) { return hash_.erase(pos); }
    iterator erase(const_iterator first, const_iterator last) { return hash_.erase(first, last); }

    /**
     * @brief 删除所有匹配键的元素
     * @param k 要删除的键
     * @return size_t 被删除的元素数量
     * @note Unique=true时最多删除1个元素，Unique=false时删除所有匹配元素
     */
    size_t erase(const Key &k)
    {
        if constexpr (Unique)
        {
            return hash_.erase(k); // 唯一键直接删除
        }
        else
        { // 允许多个相同键，删除区间
            auto [l, r] = equal_range(k);
            size_t old_size = size();
            hash_.erase(l, r);
            return old_size - size();
        }
    }

    /* 插入操作 */

    /**
     * @brief 原位构造元素
     * @tparam Args 构造参数类型
     * @param args 构造参数
     * @return 对于Unique容器返回pair<iterator, bool>，表示插入位置和是否成功插入
     *         对于非Unique容器返回iterator，指向插入位置
     * @note Unique容器插入失败时返回已存在元素的位置和false
     */
    template <typename... Args>
    auto emplace(Args &&...args)
    {
        if constexpr (Unique)
        {
            return hash_.emplace_unique(std::forward<Args>(args)...);
        }
        else
        {
            return hash_.emplace_duplicate(std::forward<Args>(args)...);
        }
    }

    // 传统插入方法
    auto insert(const value_type &v)
    {
        return emplace(v);
    }

    // 只在 value_type 可由 P&& 构造时才参与重载，等价于 emplace 的完美转发
    template <typename P,
              typename = std::enable_if_t<std::is_constructible_v<value_type, P &&>>>
    auto insert(P &&x)
    {
        return emplace(std::forward<P>(x));
    }

    /**
     * @brief 下标访问运算符（仅适用于map且键唯一的情况）
     * @param key 要访问的键
     * @return Mapped& 对应的映射值的引用
     * @note 如果键不存在，插入一个值初始化的元素
     */
    template <typename M = Mapped, bool U = Unique>
    std::enable_if_t<!std::is_same_v<M, hash_null_type> && U, M &>
    operator[](const Key &key)
    {
        auto [it, inserted] = hash_.emplace_unique(key, M());
        return it->second;
    }

    /* 其他操作 */
    void clear() noexcept { hash_.clear(); }
    void swap(assoc_hash &o) noexcept { hash_.swap(o.hash_); }

private:
    hash_type hash_; // 底层哈希表实现
};
```

最后我们直接通过通过模板传参，生成不同的类就能使用同一份代码实例化出 `unordered_set/unordered_multiset`，`unordered_map/unordered_multimap`。

```cpp
// unordered_set/unordered_multiset
template <typename K, typename Hash = std::hash<K>, typename Compare = std::equal_to<K>>
using unordered_set = assoc_hash<K, hash_null_type, Hash, Compare, true>;

template <typename K, typename Hash = std::hash<K>, typename Compare = std::equal_to<K>>
using unordered_multiset = assoc_hash<K, hash_null_type, Hash, Compare, false>;

//unordered_map/unordered_multimap
template <typename K, typename V, typename Compare = std::less<K>>
using map = assoc_tree<K, V, Compare, true>;
template <typename K, typename V, typename Compare = std::less<K>>
using multimap = assoc_tree<K, V, Compare, false>;
```



