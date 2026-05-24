# 数据结构 DataStructure

数据结构是计算机存储、组织数据的方式，是数据领域从业者必须掌握的基础知识。本章将系统介绍常用的数据结构，包括线性结构、树形结构和图结构，以及它们在数据处理中的应用场景。

## 📋 目录

- [数据结构基础](#数据结构基础)
- [线性结构](#线性结构)
- [树形结构](#树形结构)
- [图结构](#图结构)
- [哈希表](#哈希表)
- [数据结构选型](#数据结构选型)
- [实战应用](#实战应用)

## 数据结构基础

### 📖 什么是数据结构？

**数据结构**是计算机存储、组织数据的方式。良好的数据结构可以提高程序的效率和可靠性。

### 复杂度分析

在评估数据结构性能时，常用**时间复杂度**和**空间复杂度**来描述：

```python
# 复杂度分析示例
complexity_examples = {
    'O(1)': '常数时间，如数组随机访问',
    'O(log n)': '对数时间，如二分查找',
    'O(n)': '线性时间，如遍历数组',
    'O(n log n)': '线性对数时间，如快速排序',
    'O(n²)': '平方时间，如冒泡排序',
    'O(2^n)': '指数时间，如递归斐波那契'
}
```

### 数据结构分类

```
数据结构
├── 线性结构
│   ├── 数组 (Array)
│   ├── 链表 (Linked List)
│   ├── 栈 (Stack)
│   └── 队列 (Queue)
├── 非线性结构
│   ├── 树 (Tree)
│   │   ├── 二叉树
│   │   ├── 平衡树
│   │   └── 堆
│   └── 图 (Graph)
└── 特殊结构
    ├── 哈希表 (Hash Table)
    └── 并查集 (Union-Find)
```

## 线性结构

### 📊 数组 (Array)

数组是最基本的数据结构，提供连续的内存空间存储相同类型的元素。

```python
# Python 数组操作示例
class ArrayOperations:
    @staticmethod
    def basic_operations():
        # 创建数组
        arr = [1, 2, 3, 4, 5]
        
        # 访问元素 - O(1)
        first_element = arr[0]
        last_element = arr[-1]
        
        # 更新元素 - O(1)
        arr[2] = 10
        
        # 查找元素 - O(n)
        index = arr.index(4) if 4 in arr else -1
        
        # 切片操作 - O(k)
        sub_arr = arr[1:4]
        
        return arr
    
    @staticmethod
    def two_sum(nums, target):
        """
        两数之和 - 使用哈希表优化
        时间复杂度: O(n)
        空间复杂度: O(n)
        """
        seen = {}
        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:
                return [seen[complement], i]
            seen[num] = i
        return []
```

### 🔗 链表 (Linked List)

链表通过指针连接节点，支持高效的插入和删除操作。

```python
# 链表实现
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class LinkedList:
    def __init__(self):
        self.head = None
        self.size = 0
    
    def append(self, val):
        """尾部添加 - O(n)"""
        new_node = ListNode(val)
        if not self.head:
            self.head = new_node
        else:
            current = self.head
            while current.next:
                current = current.next
            current.next = new_node
        self.size += 1
    
    def prepend(self, val):
        """头部添加 - O(1)"""
        new_node = ListNode(val)
        new_node.next = self.head
        self.head = new_node
        self.size += 1
    
    def delete(self, val):
        """删除节点 - O(n)"""
        if not self.head:
            return False
        
        if self.head.val == val:
            self.head = self.head.next
            self.size -= 1
            return True
        
        current = self.head
        while current.next:
            if current.next.val == val:
                current.next = current.next.next
                self.size -= 1
                return True
            current = current.next
        return False
    
    def find(self, val):
        """查找节点 - O(n)"""
        current = self.head
        index = 0
        while current:
            if current.val == val:
                return index
            current = current.next
            index += 1
        return -1
```

### 📚 栈 (Stack)

栈是后进先出 (LIFO) 的数据结构，常用于括号匹配、函数调用等场景。

```python
class Stack:
    def __init__(self):
        self.items = []
    
    def push(self, item):
        """入栈 - O(1)"""
        self.items.append(item)
    
    def pop(self):
        """出栈 - O(1)"""
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.items.pop()
    
    def peek(self):
        """查看栈顶 - O(1)"""
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.items[-1]
    
    def is_empty(self):
        return len(self.items) == 0
    
    def size(self):
        return len(self.items)


def is_valid_parentheses(s):
    """
    有效的括号 - 栈应用
    时间复杂度: O(n)
    """
    stack = []
    mapping = {')': '(', ']': '[', '}': '{'}
    
    for char in s:
        if char in mapping:
            top = stack.pop() if stack else '#'
            if mapping[char] != top:
                return False
        else:
            stack.append(char)
    
    return len(stack) == 0


def reverse_string(s):
    """字符串反转 - 栈应用"""
    stack = Stack()
    for char in s:
        stack.push(char)
    
    result = []
    while not stack.is_empty():
        result.append(stack.pop())
    return ''.join(result)
```

### 🎯 队列 (Queue)

队列是先进先出 (FIFO) 的数据结构，常用于任务调度、广度优先搜索等。

```python
from collections import deque

class Queue:
    def __init__(self):
        self.items = deque()
    
    def enqueue(self, item):
        """入队 - O(1)"""
        self.items.append(item)
    
    def dequeue(self):
        """出队 - O(1)"""
        if self.is_empty():
            raise IndexError("Queue is empty")
        return self.items.popleft()
    
    def front(self):
        """查看队首"""
        if self.is_empty():
            raise IndexError("Queue is empty")
        return self.items[0]
    
    def is_empty(self):
        return len(self.items) == 0
    
    def size(self):
        return len(self.items)


def bfs_graph(graph, start):
    """
    广度优先搜索 - 队列应用
    时间复杂度: O(V + E)
    """
    visited = set()
    queue = Queue()
    
    queue.enqueue(start)
    visited.add(start)
    
    while not queue.is_empty():
        node = queue.dequeue()
        print(node, end=' ')
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.enqueue(neighbor)


def bfs_shortest_path(grid, start, end):
    """
    最短路径搜索 - BFS
    适用于无权图的最短路径
    """
    if start == end:
        return [start]
    
    queue = deque([(start, [start])])
    visited = {start}
    
    while queue:
        node, path = queue.popleft()
        
        for neighbor in grid[node]:
            if neighbor == end:
                return path + [neighbor]
            
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))
    
    return []
```

## 树形结构

### 🌲 二叉树 (Binary Tree)

二叉树是每个节点最多有两个子树的树结构。

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class BinaryTree:
    def __init__(self):
        self.root = None
    
    def insert(self, val):
        """插入节点"""
        new_node = TreeNode(val)
        if not self.root:
            self.root = new_node
            return
        
        queue = [self.root]
        while queue:
            node = queue.pop(0)
            
            if not node.left:
                node.left = new_node
                return
            else:
                queue.append(node.left)
            
            if not node.right:
                node.right = new_node
                return
            else:
                queue.append(node.right)
    
    def level_order_traversal(self):
        """层序遍历 - BFS"""
        if not self.root:
            return []
        
        result = []
        queue = [self.root]
        
        while queue:
            node = queue.pop(0)
            result.append(node.val)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        return result
    
    def inorder_traversal(self, node):
        """中序遍历 - 左-根-右"""
        result = []
        if node:
            result.extend(self.inorder_traversal(node.left))
            result.append(node.val)
            result.extend(self.inorder_traversal(node.right))
        return result
    
    def preorder_traversal(self, node):
        """前序遍历 - 根-左-右"""
        result = []
        if node:
            result.append(node.val)
            result.extend(self.preorder_traversal(node.left))
            result.extend(self.preorder_traversal(node.right))
        return result
    
    def postorder_traversal(self, node):
        """后序遍历 - 左-右-根"""
        result = []
        if node:
            result.extend(self.postorder_traversal(node.left))
            result.extend(self.postorder_traversal(node.right))
            result.append(node.val)
        return result
```

### 🔍 二叉搜索树 (BST)

二叉搜索树是有序的二叉树，左子树所有节点小于根节点，右子树所有节点大于根节点。

```python
class BST:
    def __init__(self):
        self.root = None
    
    def insert(self, val):
        """插入 - O(log n) 平均"""
        self.root = self._insert_recursive(self.root, val)
    
    def _insert_recursive(self, node, val):
        if not node:
            return TreeNode(val)
        
        if val < node.val:
            node.left = self._insert_recursive(node.left, val)
        else:
            node.right = self._insert_recursive(node.right, val)
        
        return node
    
    def search(self, val):
        """搜索 - O(log n) 平均"""
        return self._search_recursive(self.root, val)
    
    def _search_recursive(self, node, val):
        if not node or node.val == val:
            return node
        
        if val < node.val:
            return self._search_recursive(node.left, val)
        return self._search_recursive(node.right, val)
    
    def delete(self, val):
        """删除"""
        self.root = self._delete_recursive(self.root, val)
    
    def _delete_recursive(self, node, val):
        if not node:
            return None
        
        if val < node.val:
            node.left = self._delete_recursive(node.left, val)
        elif val > node.val:
            node.right = self._delete_recursive(node.right, val)
        else:
            if not node.left:
                return node.right
            if not node.right:
                return node.left
            
            successor = self._find_min(node.right)
            node.val = successor.val
            node.right = self._delete_recursive(node.right, successor.val)
        
        return node
    
    def _find_min(self, node):
        while node.left:
            node = node.left
        return node
```

### ⚖️ 平衡二叉树 (AVL)

AVL 树是最早提出的自平衡二叉搜索树，通过旋转保持平衡。

```python
class AVLNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
        self.height = 1


class AVLTree:
    def get_height(self, node):
        if not node:
            return 0
        return node.height
    
    def get_balance(self, node):
        if not node:
            return 0
        return self.get_height(node.left) - self.get_height(node.right)
    
    def right_rotate(self, y):
        x = y.left
        T2 = x.right
        
        x.right = y
        y.left = T2
        
        y.height = 1 + max(self.get_height(y.left), self.get_height(y.right))
        x.height = 1 + max(self.get_height(x.left), self.get_height(x.right))
        
        return x
    
    def left_rotate(self, x):
        y = x.right
        T2 = y.left
        
        y.left = x
        x.right = T2
        
        x.height = 1 + max(self.get_height(x.left), self.get_height(x.right))
        y.height = 1 + max(self.get_height(y.left), self.get_height(y.right))
        
        return y
    
    def insert(self, root, val):
        if not root:
            return AVLNode(val)
        
        if val < root.val:
            root.left = self.insert(root.left, val)
        else:
            root.right = self.insert(root.right, val)
        
        root.height = 1 + max(self.get_height(root.left), self.get_height(root.right))
        
        balance = self.get_balance(root)
        
        # Left Left
        if balance > 1 and val < root.left.val:
            return self.right_rotate(root)
        
        # Right Right
        if balance < -1 and val > root.right.val:
            return self.left_rotate(root)
        
        # Left Right
        if balance > 1 and val > root.left.val:
            root.left = self.left_rotate(root.left)
            return self.right_rotate(root)
        
        # Right Left
        if balance < -1 and val < root.right.val:
            root.right = self.right_rotate(root.right)
            return self.left_rotate(root)
        
        return root
```

### 🏔️ 堆 (Heap)

堆是一棵完全二叉树，分为最大堆和最小堆。

```python
import heapq

class MinHeap:
    def __init__(self):
        self.heap = []
    
    def push(self, val):
        heapq.heappush(self.heap, val)
    
    def pop(self):
        return heapq.heappop(self.heap)
    
    def peek(self):
        return self.heap[0] if self.heap else None
    
    def size(self):
        return len(self.heap)


class MaxHeap:
    def __init__(self):
        self.heap = []
    
    def push(self, val):
        heapq.heappush(self.heap, -val)
    
    def pop(self):
        return -heapq.heappop(self.heap)
    
    def peek(self):
        return -self.heap[0] if self.heap else None


def top_k_elements(nums, k):
    """
    Top K 问题 - 堆应用
    时间复杂度: O(n log k)
    """
    if k >= len(nums):
        return sorted(nums, reverse=True)[:k]
    
    heap = []
    for num in nums:
        if len(heap) < k:
            heapq.heappush(heap, num)
        else:
            if num > heap[0]:
                heapq.heapreplace(heap, num)
    
    return sorted(heap, reverse=True)


def merge_sorted_arrays(arrays):
    """
    合并 K 个有序数组 - 堆应用
    时间复杂度: O(N log k)
    """
    heap = []
    result = []
    
    for i, arr in enumerate(arrays):
        if arr:
            heapq.heappush(heap, (arr[0], i, 0))
    
    while heap:
        val, i, idx = heapq.heappop(heap)
        result.append(val)
        
        if idx + 1 < len(arrays[i]):
            heapq.heappush(heap, (arrays[i][idx + 1], i, idx + 1))
    
    return result
```

## 图结构

### 📈 图的表示

```python
from collections import defaultdict

class Graph:
    def __init__(self, directed=False):
        self.graph = defaultdict(list)
        self.directed = directed
    
    def add_edge(self, u, v, weight=None):
        """添加边"""
        if weight is not None:
            self.graph[u].append((v, weight))
        else:
            self.graph[u].append(v)
        
        if not self.directed:
            if weight is not None:
                self.graph[v].append((u, weight))
            else:
                self.graph[v].append(u)
    
    def add_vertex(self, v):
        """添加顶点"""
        if v not in self.graph:
            self.graph[v] = []
    
    def dfs(self, start):
        """深度优先搜索"""
        visited = set()
        result = []
        
        def dfs_recursive(node):
            visited.add(node)
            result.append(node)
            
            for neighbor in self.graph[node]:
                if neighbor not in visited:
                    dfs_recursive(neighbor)
        
        if start in self.graph:
            dfs_recursive(start)
        
        return result
    
    def bfs(self, start):
        """广度优先搜索"""
        if start not in self.graph:
            return []
        
        visited = {start}
        queue = [start]
        result = []
        
        while queue:
            node = queue.pop(0)
            result.append(node)
            
            for neighbor in self.graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        
        return result
```

### 🛤️ 最短路径算法

```python
import heapq

def dijkstra(graph, start, end):
    """
    Dijkstra 算法 - 单源最短路径
    时间复杂度: O((V + E) log V)
    适用于非负权重图
    """
    distances = {vertex: float('infinity') for vertex in graph}
    distances[start] = 0
    previous = {vertex: None for vertex in graph}
    pq = [(0, start)]
    
    while pq:
        current_distance, current_vertex = heapq.heappop(pq)
        
        if current_distance > distances[current_vertex]:
            continue
        
        if current_vertex == end:
            break
        
        for neighbor, weight in graph[current_vertex]:
            distance = current_distance + weight
            
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                previous[neighbor] = current_vertex
                heapq.heappush(pq, (distance, neighbor))
    
    path = []
    current = end
    while current is not None:
        path.append(current)
        current = previous[current]
    
    return path[::-1] if distances[end] != float('infinity') else []


def bellman_ford(graph, start, end):
    """
    Bellman-Ford 算法
    时间复杂度: O(V * E)
    可以处理负权重边
    """
    vertices = list(graph.keys())
    distances = {v: float('infinity') for v in vertices}
    distances[start] = 0
    
    for _ in range(len(vertices) - 1):
        for u in graph:
            for v, weight in graph[u]:
                if distances[u] + weight < distances[v]:
                    distances[v] = distances[u] + weight
    
    return distances[end]
```

## 哈希表

### 🔑 哈希表基础

```python
class HashTable:
    def __init__(self, size=100):
        self.size = size
        self.table = [[] for _ in range(size)]
    
    def _hash(self, key):
        """哈希函数"""
        return hash(key) % self.size
    
    def set(self, key, value):
        """插入/更新"""
        index = self._hash(key)
        bucket = self.table[index]
        
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        
        bucket.append((key, value))
    
    def get(self, key):
        """获取"""
        index = self._hash(key)
        bucket = self.table[index]
        
        for k, v in bucket:
            if k == key:
                return v
        
        return None
    
    def delete(self, key):
        """删除"""
        index = self._hash(key)
        bucket = self.table[index]
        
        for i, (k, v) in enumerate(bucket):
            if k == key:
                del bucket[i]
                return True
        
        return False
    
    def contains(self, key):
        """检查是否存在"""
        return self.get(key) is not None


# 使用示例
def word_frequency_counter(text):
    """词频统计 - 哈希表应用"""
    words = text.lower().split()
    freq = HashTable()
    
    for word in words:
        count = freq.get(word) or 0
        freq.set(word, count + 1)
    
    return freq


def find_duplicate_characters(s):
    """找出重复字符 - 哈希表应用"""
    char_count = HashTable()
    
    for char in s:
        count = char_count.get(char) or 0
        char_count.set(char, count + 1)
    
    duplicates = []
    for char in s:
        if char_count.get(char) > 1:
            duplicates.append(char)
            char_count.set(char, 0)  # 避免重复添加
    
    return duplicates
```

## 数据结构选型

### 📊 常见场景与数据结构选择

| 场景 | 推荐数据结构 | 原因 |
|------|------------|------|
| 快速查找 | 数组、哈希表 | O(1) 随机访问 |
| 有序遍历 | 二叉搜索树、平衡树 | O(log n) 查找 + 有序 |
| 优先队列 | 堆 | O(log n) 插入/删除 + 有序 |
| 最近最少使用 | 哈希表 + 双向链表 | O(1) 访问 + O(1) 更新 |
| 括号匹配 | 栈 | LIFO 特性 |
| 层序遍历 | 队列 | FIFO 特性 |
| 最短路径 | 图 + 堆 | Dijkstra 算法 |
| 并查集 | 并查集 | 高效合并和查找 |

### 🔧 Python 内置数据结构选择

```python
# Python 数据结构选择指南
data_structure_choices = {
    # 序列操作
    '需要频繁随机访问': 'list (数组)',
    '频繁在头部插入/删除': 'deque (双端队列)',
    
    # 查找操作
    '需要 O(1) 查找': 'dict/set (哈希表)',
    '需要有序查找': 'sorted list 或 TreeMap',
    
    # 集合操作
    '需要去重': 'set',
    '需要计数': 'collections.Counter',
    
    # 队列操作
    'FIFO 队列': 'deque',
    '优先队列': 'heapq 或 PriorityQueue',
    
    # 映射操作
    '键值对存储': 'dict',
    '有序映射': 'collections.OrderedDict 或 dict (Python 3.7+)',
}
```

## 实战应用

### 📝 实战案例 1：LRU 缓存

```python
from collections import OrderedDict

class LRUCache:
    """
    LRU 缓存实现
    时间复杂度: O(1)
    空间复杂度: O(capacity)
    """
    
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = OrderedDict()
    
    def get(self, key):
        if key not in self.cache:
            return -1
        
        self.cache.move_to_end(key)
        return self.cache[key]
    
    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        
        self.cache[key] = value
        
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)
```

### 📝 实战案例 2：Trie 字典树

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False


class Trie:
    """
    前缀树/字典树
    应用：前缀搜索、自动补全
    时间复杂度: O(m) 其中 m 为字符串长度
    """
    
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
    
    def search(self, word):
        node = self._search_prefix(word)
        return node is not None and node.is_end
    
    def starts_with(self, prefix):
        return self._search_prefix(prefix) is not None
    
    def _search_prefix(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]
        return node
    
    def auto_complete(self, prefix):
        """自动补全"""
        node = self._search_prefix(prefix)
        if not node:
            return []
        
        results = []
        self._dfs(node, prefix, results)
        return results
    
    def _dfs(self, node, current_word, results):
        if node.is_end:
            results.append(current_word)
        
        for char, child in node.children.items():
            self._dfs(child, current_word + char, results)
```

### 📝 实战案例 3：滑动窗口算法

```python
def sliding_window_max(nums, k):
    """
    滑动窗口最大值
    时间复杂度: O(n)
    空间复杂度: O(k)
    """
    if not nums or k == 0:
        return []
    
    from collections import deque
    
    window = deque()
    result = []
    
    for i, num in enumerate(nums):
        # 移除超出窗口的元素
        while window and window[0] < i - k + 1:
            window.popleft()
        
        # 移除比当前元素小的元素
        while window and nums[window[-1]] < num:
            window.pop()
        
        window.append(i)
        
        # 记录窗口最大值
        if i >= k - 1:
            result.append(nums[window[0]])
    
    return result


def min_window_substring(s, t):
    """
    最小覆盖子串
    时间复杂度: O(|s| + |t|)
    """
    from collections import Counter
    
    need = Counter(t)
    window = Counter()
    
    left, right = 0, 0
    valid = 0
    start = 0
    min_len = float('inf')
    
    while right < len(s):
        c = s[right]
        right += 1
        
        if c in need:
            window[c] += 1
            if window[c] == need[c]:
                valid += 1
        
        while valid == len(need):
            if right - left < min_len:
                start = left
                min_len = right - left
            
            d = s[left]
            left += 1
            
            if d in need:
                if window[d] == need[d]:
                    valid -= 1
                window[d] -= 1
    
    return s[start:start + min_len] if min_len != float('inf') else ''
```

## 📚 参考资源

- 《算法导论》- Thomas H. Cormen
- 《剑指 Offer》- 何海涛
- LeetCode 刷题
- [Python 官方文档 - collections](https://docs.python.org/3/library/collections.html)

## 🔗 相关章节

- [Python 实践](Python.md)
- [数据中台](../Industry/DataAPI.md)

---

**声明**：本章节内容整理自公开资料和学习笔记，仅供学习参考。
