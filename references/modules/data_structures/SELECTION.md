# data_structures / 数据结构

使用问题操作、输入约束与复杂度预算选择候选；下列是主题入口，不代表普遍适用。

- 最小栈与最小队列：[Minimum Stack / Minimum Queue](../../docs/data_structures/stack_queue_modification.md)
- 稀疏表 ST 表：[Sparse Table](../../docs/data_structures/sparse-table.md)
- 并查集 DSU Union-Find：[Disjoint Set Union](../../docs/data_structures/disjoint_set_union.md)
- 树状数组 BIT：[Fenwick Tree](../../docs/data_structures/fenwick.md)
- 分块：[Sqrt Decomposition](../../docs/data_structures/sqrt_decomposition.md)
- 线段树：[Segment Tree](../../docs/data_structures/segment_tree.md)
- Treap 树堆：[Treap](../../docs/data_structures/treap.md)
- 平方根树：[Sqrt Tree](../../docs/data_structures/sqrt-tree.md)
- 随机化堆：[Randomized Heap](../../docs/data_structures/randomized_heap.md)
- 数据结构的对数时间因子删除：[Deleting from a data structure in O(T(n) log n)](../../docs/data_structures/deleting_in_log_n.md)

详细条件见 [ROUTING](../../ROUTING.md) 和文章。

## 按约束选择候选 / Constraint-based routing

### 多次静态区间最小值查询 / static RMQ
要求幂等操作时考虑稀疏表；更新场景需其他结构。
- [Sparse Table / 稀疏表 ST 表](../../docs/data_structures/sparse-table.md)
- [RMQ task (Range Minimum Query - the smallest element in an interval) / 区间最小值查询 RMQ](../../docs/sequences/rmq.md)

### 动态前缀和、区间修改与查询
比较更新/查询代数性质及内存；懒标记需正确复合。
- [Fenwick Tree / 树状数组 BIT](../../docs/data_structures/fenwick.md)
- [Segment Tree / 线段树](../../docs/data_structures/segment_tree.md)
- [Sqrt Decomposition / 分块](../../docs/data_structures/sqrt_decomposition.md)

### 动态集合连通性 / connectivity
合并为主时并查集；删除操作需要额外离线技术。
- [Disjoint Set Union / 并查集 DSU Union-Find](../../docs/data_structures/disjoint_set_union.md)
- [Deleting from a data structure in O(T(n) log n) / 数据结构的对数时间因子删除](../../docs/data_structures/deleting_in_log_n.md)

### 树上路径查询 / LCA
路径分解后选择支持聚合与更新的数据结构。
- [Heavy-light decomposition / 树链剖分 HLD](../../docs/graph/hld.md)
- [Lowest Common Ancestor - Binary Lifting / 倍增 LCA](../../docs/graph/lca_binary_lifting.md)
- [Segment Tree / 线段树](../../docs/data_structures/segment_tree.md)

### 最小生成树
检查图的连通性，比较边排序与邻接矩阵实现。
- [Minimum Spanning Tree - Kruskal with Disjoint Set Union / Kruskal 与并查集](../../docs/graph/mst_kruskal_with_dsu.md)
- [Minimum Spanning Tree - Prim's Algorithm / Prim 最小生成树](../../docs/graph/mst_prim.md)
- [Disjoint Set Union / 并查集 DSU Union-Find](../../docs/data_structures/disjoint_set_union.md)

