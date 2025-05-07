在`STL`标准库中的`set`与`map`都是用红黑树实现的，所以我们实现方式自然是对红黑树进行二次封装。所以在讲解 `set`与 `map`之前，会对红黑树进行调整与封装。当然，我在这里并不会对红黑树的细节进行任何讨论，如果你对红黑树这种数据结构比较陌生，或许你可以看看我的上一篇介绍红黑树的文章。

![](https://cdn.nlark.com/yuque/0/2024/png/40801459/1724764021356-6fe2f7ca-212a-44b7-92ee-bb57fef91f14.png)

## 1. 红黑树的迭代器
红黑树的迭代器是一种双向迭代器，但是其节点与节点之间并不连续，所以迭代器也肯定需要进行封装。为了同时支持`const`迭代器与普通迭代器，我们需要三个模版参数，第一个模版参数`T`代表数据存储类型，第二个模版参数`Ref`代表存储类型的引用，第三个模版参数`Ptr`代表存储类型的指针。然后我们重载如`++`，`--`等常见操作符。

```cpp
// 红黑树的迭代器
template <typename T, typename Ref, typename Ptr>
struct RBTreeIterator
{
    using Node = RBNode<T>;
    using Self = RBTreeIterator<T, Ref, Ptr>;
    RBTreeIterator(Node *node)
        : node_(node)
    {
    }

    Self &operator=(const Self &it)
    {
        node_ = it.node_;
        return *this;
    }

    Ref operator*() const
    {
        return node_->data_;
    }

    Ptr operator->() const
    {
        return &node_->data_;
    }

    // 判断是否相同
    bool operator==(const Self &self) const
    {
        return node_ == self.node_;
    }

    // 判断是否不相同
    bool operator!=(const Self &self) const
    {
        return node_ != self.node_;
    }

    // 前置++
    Self &operator++()
    {
        // 如果右子树不为空
        if (node_->right_)
        {
            // 找到右子树的最小值
            Node *left = node_->right_;
            while (left->left_)
            {
                left = left->left_;
            }
            node_ = left;
        }
        else
        {
            // 找到孩子不在右的祖先
            Node *cur = node_;
            Node *parent = node_->parent_;
            while (cur != parent->parent_ && cur == parent->right_)
            {
                cur = parent;
                parent = parent->parent_;
            }
            node_ = parent;
        }
        return *this;
    }

    // 后置++
    Self operator++(int)
    {
        Self tmp(*this);
        ++(*this);
        return tmp;
    }

    // 前置--
    Self &operator--()
    {
        // 如果是header
        if (node_->parent_->parent_ == node_ && node_->col_ == Color::RED)
        {
            node_ = node_->right_;
        }
        // 左子树不为空
        else if (node_->left_)
        {
            // 找到左子树的最大值
            Node *right = node_->left_;
            while (right->right_)
            {
                right = right->right_;
            }
            node_ = right;
        }
        else
        {
            // 找到孩子不在左的祖先
            Node *cur = node_;
            Node *parent = cur->parent_;
            while (cur != parent->parent_ && cur == parent->left_)
            {
                cur = parent;
                parent = parent->parent_;
            }
            node_ = parent;
        }

        return *this;
    }

    // 后置++
    Self operator--(int)
    {
        Self tmp(*this);
        --(*this);
        return tmp;
    }

    Node *node_; // 节点
};
```

这里值得探讨的就是迭代器的`++`与`--`的具体实现逻辑，其中`++`的逻辑为找到中序遍历的下一个节点，其遍历逻辑为：

> + 如果当前结点的右子树不为空，则`++`操作后应该找到其右子树当中的最左结点。
> + 如果当前结点的右子树为空，则`++`操作后应该往上找到孩子不在父亲右的祖先。
>

而`--`的逻辑恰好相反：

> + 如果当前结点的左子树不为空，则`--`操作后应该找到其左子树当中的最右结点。
> + 如果当前结点的左子树为空，则`--`操作后应该往上找到孩子不在父亲左的祖先。
>

而在 `set`与 `map`中，直接 `using`关键字对对应的迭代器取别名即可，其中需要注意的就是 `set` 容器使用 `iterator`就是`const_iterator` ，以禁止修改键值。

```cpp
// rb_tree.hpp
using iterator = RBTreeIterator<T, T &, T *>;
using const_iterator = RBTreeIterator<T, const T &, const T *>;

// assoc_tree.hpp
// set容器使用const_iterator禁止修改键值，map使用普通iterator允许修改value部分
using const_iterator = typename tree_type::const_iterator;
using iterator = std::conditional_t<
    std::is_same_v<Mapped, tree_null_type>,
    const_iterator,
    typename tree_type::iterator>;
```

因为`set`中的迭代器为了防止`key`被修改，将普通迭代器也设为`const`迭代器。但这就引发了一个问题就是：普通迭代器调用仍是红黑树的普通迭代器，返回普通迭代器并不与`const`迭代器兼容，为了解决这个问题我们仍需要在迭代器中重载一个普通迭代器初始化`const`迭代器的构造函数。

```cpp
    // 普通迭代器构造const迭代器
    RBTreeIterator(const RBTreeIterator<T, T &, T *> &it)
        : node_(it.node_)
    {
    }
```

其中`begin`代表红黑树的最小值，即最左边的节点，但是 `end`需要注意的是，不能用 `nullptr`初始化，因为虽然用 `nullptr`绝大部分逻辑是正确的，但是进行`--`操作按理来说应该是最后一个节点，但是我们设置为`nullptr`就无法实现这一点。所以此时我们为了解决这个问题，就应该对原本的红黑树进行构造，**增加一个 **`**header_**`**头节点**，让其左指针 `left_` 指向最小值，右指针 `right_` 指向最大值，而 父指针`parent_`指向根节点 `root`。

当然这样红黑树的初始化与销毁，插入与删除，之前都需要提前判断是否是最小节点或者最大节点，以此来改变 `header_`的指向。

![](https://cdn.nlark.com/yuque/0/2024/png/40801459/1724763920779-c308eec9-67a6-43fe-a149-932d88873344.png)

这样 `begin`与 `end`就很好实现了，`begin`就是 `header_->left_`，而 `end`就用 `header_`初始化。

```cpp
// rb_tree.hpp
iterator begin()
{
    return this->header_->left_;
}
const_iterator begin() const
{
    return this->header_->left_;
}

iterator end()
{
    return this->header_;
}
const_iterator end() const
{
    return this->header_;
}

// set与map中
 /* 迭代器访问 */
iterator begin() noexcept { return tree_.begin(); }
const_iterator begin() const noexcept { return tree_.begin(); }
iterator end() noexcept { return tree_.end(); }
const_iterator end() const noexcept { return tree_.end(); }
```

## 2. 红黑树的改造
为了让红黑树都能适配 `set`与 `map`，所有我们需要将红黑树的代码进行一定的改造，首先 所以将红黑树的声明如下：

```cpp
template<class K, class T>
class RBTree
```

第一个参数代表`key`，第二个参数为`key`或者`key`与`value`形成的键值对。对于`set`来说，第一个模版参数与第二个模版参数相同；对于`map`来说，第一个参数为`key`，第二个参数为`key`与`value`形成的键值对。

当然你可能会疑惑为什么需要第一个模版参数K，不是可以通过第二个模版参数获取K吗？

因为对于`set`来说，直接使用第二个模版参数时没有任何问题的，但是对于`map`来说，查找与删除等操作是以`key`作为查找基准的，虽然说可以通过`.first`获取对应的`key`元素，但是由于`set`与`map`封装的是同一颗红黑树，`set`中的`key`并不存在像`.first`这样的操作。所以为了使`set`与`map`能封装同一棵红黑树，最好增加一个模版参数获取对应的`key`。

### 2.1 改造红黑树的节点
其中红黑树的节点类型就是模版参数`T`，并且构造函数我们采用完美转发构造，适配左值，右值与参数包所有情况，所以我们对节点改造如下：

```cpp
// 红黑树的节点
template <typename T>
struct RBNode
{
    // 完美转发构造函数
    template <typename... Args>
    RBNode(Args &&...args) : data_(std::forward<Args>(args)...)
    {
    }

    RBNode<T> *left_ = nullptr;   // 左子树
    RBNode<T> *right_ = nullptr;  // 右子树
    RBNode<T> *parent_ = nullptr; // 父节点
    T data_;                      // 键值
    Color col_ = Color::RED;      // 颜色
};
```

### 2.2 改造红黑树
#### 2.2.1 增加仿函数
因为我们的红黑树是同时适配 `set`与 `map`的，所有为了方便获取其 `key`值，我们需要在红黑树中定义一个仿函数 `KeyOfValue`。

```cpp
// rb_tree.hpp
// 键提取器：从 value_type 中获取 key
struct KeyOfValue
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

同时我们也可以在 `set`与 `map`中定义一个仿函数，通过模板参数传入，进行比较方式的控制。当然我们也可以将这些仿函数放入一个单独的头文件，方便其他容器使用，如 `priority_queue`，这个公共的头文件其实就是我们 `functional`。

```cpp
// set.hpp与map.hpp中
// 比较仿函数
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

然后我们将所有需要比较`key`的函数利用仿函数进行替换，我们这里就以 `find` 为例。

```cpp
// 查找节点
Node *find_impl(const K &val) const
{
    Node *cur = this->header_->parent_;
    while (cur)
    {
        if (this->com_(val, this->kov_(cur->data_)))
        {
            // 左子树中查找
            cur = cur->left_;
        }
        else if (this->com_(this->kov_(cur->data_), val))
        {
            // 右子树中查找
            cur = cur->right_;
        }
        else
        {
            // 找到了
            return cur;
        }
    }
    return this->header_;
}
// 查找
iterator find(const K &val) const
{
    return this->find_impl(val);
}
```

#### 2.2.2 改造插入
接下来我们改造`insert`函数，除了比较大于需要用仿函数替换以外，我们还需要对返回值进行改造：对于 `set/map` 返回值是一个`pair`，第一个参数是一个迭代器，第二个参数是一个`bool`值。但是对于 `multiset/multimap`返回的就是一个迭代器 `iterator`。

> + 若待插入元素的键值`key`在容器当中不存在，则`insert`函数插入成功，并返回插入后元素的迭代器和`true`/迭代器。
> + 若待插入元素的键值`key`在容器当中已经存在，则`insert`函数插入失败，并返回容器当中键值为`key`的元素的迭代器和`false`/迭代器。
>

因为对于 `set/map`需要支持键值唯一，而 `multiset/multimap`就可以支持键值冗余，所有我们这里统一用模板参数 `Unique`控制是否支持键值冗余。

```cpp
// 辅助插入节点
template <bool Unique, typename... Args>
auto insert_impl(Args &&...args)
{
    Node *parent = this->header_;
    Node *cur = this->header_->parent_;
    Node *newnode = create_node(std::forward<Args>(args)...);

    // 定位插入点（重复时统一走右支）
    while (cur)
    {
        parent = cur;
        if (this->com_(this->kov_(newnode->data_), this->kov_(cur->data_)))
            cur = cur->left_;
        else
        {
            if constexpr (Unique) // —— 编译期分支
            {
                // 运行时判断是否重复
                if (!this->com_(this->kov_(cur->data_), this->kov_(newnode->data_)))
                {
                    this->destroy_node(newnode);
                    return std::pair<Node*, bool>{cur, false};
                }
            }
            // 对于 Unique==false 或者 未重复，都走右支
            cur = cur->right_;
        }
    }

    // 创建并挂接
    newnode->parent_ = parent;
    this->link_node(newnode, parent);

    // 平衡调整
    this->adjust_insert(newnode, parent);
    this->header_->parent_->col_ = Color::BLACK;

    if constexpr (Unique)
        return std::pair<Node*, bool>{newnode, true};
    else
        return newnode;
}
```

因为 `multiset/multimap`与 `set/map`唯一的区别就是是否支持键值冗余，所有我们只需要在红黑树中最后统一实现的对应的函数 `emplace_unique`与 `emplace_duplicate`即可。

```cpp
// emplace 接口（不支持重复插入）
template <typename... Args>
std::pair<iterator, bool> emplace_unique(Args &&...args)
{
    auto p = this->template insert_impl<true>(std::forward<Args>(args)...);
    if (p.second == true)
    {
        ++size_;
    }
    return p;
}

// emplace 接口（支持重复插入）
template <typename... Args>
iterator emplace_duplicate(Args &&...args)
{
    ++size_;
    return this->template insert_impl<false>(std::forward<Args>(args)...);
}
```

#### 2.2.3 改造删除
改造删除时，我们会遇见一个问题，那就是对于`map`的键值中的`K`是被`const`修饰的无法修改的，而在红黑树删除中如果左右孩子都不为空需要采用伪删除法，就需要对节点的值进行覆盖。为了解决这个问题，我们可以采用 `const_cast`去掉其 `const`属性的方式修改。

```cpp
// 删除的辅助函数
Node *erase_impl(Node *target, Node *successor)
{
    // 1. 定位待真正删除的节点 del and its parent delP
    Node *del = nullptr, *delP = nullptr;
    if (!target->left_ || !target->right_)
    {
        // 度0或1：直接删除 target
        del = target;
        delP = target->parent_;
    }
    else
    {
        // 情况 B/双子：交换数据后，将后继节点（必为半叶）设为删除对象
        this->copy_delete_node(target->data_, successor->data_);
        del = successor;
        delP = successor->parent_;
        successor = target;
    }

    // 2. 红黑树删除调整
    Node *del_node = del;
    Node *del_node_parent = delP;
    this->adjust_erase(del, delP);                // 恢复红黑性质
    this->delete_node(del_node, del_node_parent); // 实际摘除节点并释放
    return successor;
}

// 复制节点
template <typename L, typename R>
void copy_delete_node(std::pair<const L, R> &a, std::pair<const L, R> &b)
{
    // 赋值 const key —— const_cast 是常见 hack
    const_cast<L &>(a.first) = b.first;
    // 赋值 mapped value
    a.second = b.second;
}

template <typename L>
void copy_delete_node(L &a, L &b)
{
    const_cast<L &>(a) = b;
}
```

<font style="color:rgb(28, 31, 35);">在实现红黑树的范围删除接口</font>`<font style="color:rgb(28, 31, 35);">iterator erase(const_iterator first, const_iterator last)</font>`<font style="color:rgb(28, 31, 35);">时，需处理因替换删除（如通过后继节点替换被删节点）导致的迭代器指向异常问题。具体逻辑如下： 首先判断是否删除整个树（</font>`<font style="color:rgb(28, 31, 35);">first == begin() && last == end()</font>`<font style="color:rgb(28, 31, 35);">），若是则直接清空并返回</font>`<font style="color:rgb(28, 31, 35);">end()</font>`<font style="color:rgb(28, 31, 35);">。否则，逐节点删除：每次删除当前节点</font>`<font style="color:rgb(28, 31, 35);">cur</font>`<font style="color:rgb(28, 31, 35);">（从</font>`<font style="color:rgb(28, 31, 35);">first</font>`<font style="color:rgb(28, 31, 35);">开始），通过</font>`<font style="color:rgb(28, 31, 35);">erase(cur)</font>`<font style="color:rgb(28, 31, 35);">获取删除后的后继迭代器</font>`<font style="color:rgb(28, 31, 35);">ret</font>`<font style="color:rgb(28, 31, 35);">（即被删节点的中序后继）。若删除后</font>`<font style="color:rgb(28, 31, 35);">ret</font>`<font style="color:rgb(28, 31, 35);">不等于</font>`<font style="color:rgb(28, 31, 35);">first++</font>`<font style="color:rgb(28, 31, 35);">（说明后继节点因替换删除发生变化，例如原</font>`<font style="color:rgb(28, 31, 35);">last</font>`<font style="color:rgb(28, 31, 35);">节点被替换），则将</font>`<font style="color:rgb(28, 31, 35);">first</font>`<font style="color:rgb(28, 31, 35);">更新为</font>`<font style="color:rgb(28, 31, 35);">ret</font>`<font style="color:rgb(28, 31, 35);">，避免因迭代器指向失效节点导致</font>`<font style="color:rgb(28, 31, 35);">first</font>`<font style="color:rgb(28, 31, 35);">与</font>`<font style="color:rgb(28, 31, 35);">last</font>`<font style="color:rgb(28, 31, 35);">永远不相等的死循环。循环直至</font>`<font style="color:rgb(28, 31, 35);">first == last</font>`<font style="color:rgb(28, 31, 35);">，最终返回</font>`<font style="color:rgb(28, 31, 35);">ret</font>`<font style="color:rgb(28, 31, 35);">以指向删除范围后的下一个有效位置，确保删除逻辑在替换场景下仍能正确终止并维持迭代器有效性。</font>

```cpp
// 删除接口
iterator erase(const_iterator pos)
{
    iterator next = pos.node_;
    ++next;
    // 计算中序后继，作为返回值
    Node *target = pos.node_; // 待删除节点
    Node *successor = next.node_;
    successor = this->erase_impl(target, successor);
    --size_;
    return successor;
}
// 迭代器范围删除
iterator erase(const_iterator first, const_iterator last)
{
    // 如果删除整个树，直接 clear
    if (first == begin() && last == end())
    {
        clear();
        return end();
    }

    // 否则逐节点删除，因为删除存在替换删除逻辑
    // 如果last被替换，就会出现一直first!=last的情况
    const_iterator ret = last.node_;
    while (first != last)
    {
        const_iterator cur = first++;
        ret = erase(cur);
        if (ret != first && first != last)
        {
            first = ret;
        }
    }
    return iterator(ret.node_); // 返回下一个有效迭代器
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
最后我们再来实现 `lower_bound`与 `upper_bound`函数，分别返回第一个 `>=k`的节点，与第一个 `>k`的节点。

```cpp
// lower_bound：第一个 ≥ k
iterator lower_bound(const K &k)
{
    // 根节点
    Node *cur = this->header_->parent_;
    // 候选，初始为 header_（即 end()）
    Node *res = this->header_;
    while (cur)
    {
        if (this->com_(this->kov_(cur->data_), k))
        {
            // cur->data_ < k: 下界不可能在左子树
            cur = cur->right_;
        }
        else
        {
            // cur->data_ >= k: 记录候选，继续往左找更小的 ≥ k
            res = cur;
            cur = cur->left_;
        }
    }
    return iterator(res);
}

const_iterator lower_bound(const K &k) const
{
    Node *cur = this->header_->parent_;
    Node *res = this->header_;
    while (cur)
    {
        if (this->com_(this->kov_(cur->data_), k))
        {
            cur = cur->right_;
        }
        else
        {
            res = cur;
            cur = cur->left_;
        }
    }
    return const_iterator(res);
}

// upper_bound：第一个 > k
iterator upper_bound(const K &k)
{
    Node *cur = this->header_->parent_;
    Node *res = this->header_;
    while (cur)
    {
        if (this->com_(k, this->kov_(cur->data_)))
        {
            // k < cur->data_: cur 是一个 > k 的候选
            res = cur;
            cur = cur->left_;
        }
        else
        {
            // cur->data_ ≤ k: 跳过左侧
            cur = cur->right_;
        }
    }
    return iterator(res);
}

const_iterator upper_bound(const K &k) const
{
    Node *cur = this->header_->parent_;
    Node *res = this->header_;
    while (cur)
    {
        if (this->com_(k, this->kov_(cur->data_)))
        {
            res = cur;
            cur = cur->left_;
        }
        else
        {
            cur = cur->right_;
        }
    }
    return const_iterator(res);
}
```

## 3. set与map的结构
构造完红黑树之后，我们可以着手实现 `set`与 `map`， 因为`set`与 `map`在实现的过程中，会出现大量冗余代码，毕竟是对同一颗红黑树进行封装。并且不要忘记了，`multiset`与 `multimap`也同样会复用这颗红黑树。所以我们可以采用一下一些模版元编程的技巧，进行简化代码。

```cpp
// 空类型标记，用于模板元编程中区分set和map
struct tree_null_type
{
};
/**
 * @brief 通用关联容器模板，基于红黑树实现，支持set和map两种容器
 *
 * @tparam Key        键类型
 * @tparam Mapped     映射值类型。设为null_type时表示set容器
 * @tparam Compare    键比较函数对象类型
 * @tparam Unique     是否强制键唯一。true为类似set/map，false为类似multiset/map
 */
template <typename Key, typename Mapped, typename Compare, bool Unique>
class assoc_tree
{
public:
    // 根据Mapped类型决定值类型：set时为Key，map时为pair<const Key, Mapped>
    using value_type = std::conditional_t<
        std::is_same_v<Mapped, tree_null_type>,
        Key,
        std::pair<const Key, Mapped>>;

    // 底层红黑树类型
    using tree_type = RBTree<Key, value_type, Compare>;

private:
    tree_type tree_; // 底层红黑树实现
};
```

其中需要注意的是，很多模版元编程的使用语法都是 C++17 之后支持的，所以使用这些语法之前，需要将编译器标准调到 C++17 以及以上。

最后我们直接调用红黑树相对应的函数，即可完成实现。

```cpp
#pragma once
#include "rb_tree.hpp"
#include <type_traits>

namespace zstl
{
    // 空类型标记，用于模板元编程中区分set和map
    struct tree_null_type
    {
    };

    /**
     * @brief 通用关联容器模板，基于红黑树实现，支持set和map两种容器
     *
     * @tparam Key        键类型
     * @tparam Mapped     映射值类型。设为null_type时表示set容器
     * @tparam Compare    键比较函数对象类型
     * @tparam Unique     是否强制键唯一。true为类似std::set/map，false为类似multiset/map
     */
    template <typename Key, typename Mapped, typename Compare, bool Unique>
    class assoc_tree
    {
    public:
        // 根据Mapped类型决定值类型：set时为Key，map时为pair<const Key, Mapped>
        using value_type = std::conditional_t<
            std::is_same_v<Mapped, tree_null_type>,
            Key,
            std::pair<const Key, Mapped>>;

        // 底层红黑树类型
        using tree_type = RBTree<Key, value_type, Compare>;

        // set容器使用const_iterator禁止修改键值，map使用普通iterator允许修改value部分
        using const_iterator = typename tree_type::const_iterator;
        using iterator = std::conditional_t<
            std::is_same_v<Mapped, tree_null_type>,
            const_iterator,
            typename tree_type::iterator>;

    public:
        /* 迭代器访问 */
        iterator begin() noexcept { return tree_.begin(); }
        const_iterator begin() const noexcept { return tree_.begin(); }
        iterator end() noexcept { return tree_.end(); }
        const_iterator end() const noexcept { return tree_.end(); }

    public:
        // 默认构造/拷贝/移动构造函数
        assoc_tree() = default;
        assoc_tree(const assoc_tree &) = default;
        assoc_tree &operator=(const assoc_tree &) = default;
        assoc_tree(assoc_tree &&) = default;
        assoc_tree &operator=(assoc_tree &&) = default;
        ~assoc_tree() = default;

        /**
         * @brief 初始化列表构造函数
         * @param il 包含初始元素的初始化列表
         * @details 逐个元素构造，允许重复元素的插入（取决于Unique参数）
         */
        assoc_tree(std::initializer_list<value_type> il)
        {
            for (auto &e : il)
            {
                emplace(std::move(e));
            }
        }

        /* 容量查询 */
        bool empty() const noexcept { return tree_.empty(); }
        size_t size() const noexcept { return tree_.size(); }

        /* 查找操作 */
        iterator find(const Key &k) const { return tree_.find(k); }

        // 范围查找
        iterator lower_bound(const Key &k) { return tree_.lower_bound(k); }
        iterator upper_bound(const Key &k) { return tree_.upper_bound(k); }
        const_iterator lower_bound(const Key &k) const { return tree_.lower_bound(k); }
        const_iterator upper_bound(const Key &k) const { return tree_.upper_bound(k); }

        // 获取键值范围
        std::pair<iterator, iterator> equal_range(const Key &k)
        {
            return {lower_bound(k), upper_bound(k)};
        }
        std::pair<const_iterator, const_iterator> equal_range(const Key &k) const
        {
            return {lower_bound(k), upper_bound(k)};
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
        iterator erase(const_iterator pos) { return tree_.erase(pos); }
        iterator erase(const_iterator first, const_iterator last) { return tree_.erase(first, last); }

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
                return tree_.erase(k); // 唯一键直接删除
            }
            else
            { // 允许多个相同键，删除区间
                auto [l, r] = equal_range(k);
                size_t old_size = size();
                tree_.erase(l, r);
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
                return tree_.emplace_unique(std::forward<Args>(args)...);
            }
            else
            {
                return tree_.emplace_duplicate(std::forward<Args>(args)...);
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
        std::enable_if_t<!std::is_same_v<M, tree_null_type> && U, M &>
        operator[](const Key &key)
        {
            auto [it, inserted] = tree_.emplace_unique(key, M());
            return it->second;
        }

        /* 其他操作 */
        void clear() noexcept { tree_.clear(); }
        void swap(assoc_tree &o) noexcept { tree_.swap(o.tree_); }

    private:
        tree_type tree_; // 底层红黑树实现
    };
};
```

最后我们直接通过通过模板传参，生成不同的类就能使用同一份代码实例化出 `set/multiset`，`map/multimap`。

```cpp
// set/multiset
template <typename K, typename Compare = std::less<K>>
using set = assoc_tree<K, tree_null_type, Compare, true>;
template <typename K, typename Compare = std::less<K>>
using multiset = assoc_tree<K, tree_null_type, Compare, false>;

//map/multimap
template <typename K, typename V, typename Compare = std::less<K>>
using map = assoc_tree<K, V, Compare, true>;
template <typename K, typename V, typename Compare = std::less<K>>
using multimap = assoc_tree<K, V, Compare, false>;
```

