# 算法选型路线 / Routing

这些是辅助决策规则，必须读取原文确认适用前提、复杂度及证明。

## 多次静态区间最小值查询 / static RMQ
要求幂等操作时考虑稀疏表；更新场景需其他结构。
- [Sparse Table / 稀疏表 ST 表](docs/data_structures/sparse-table.md)
- [RMQ task (Range Minimum Query - the smallest element in an interval) / 区间最小值查询 RMQ](docs/sequences/rmq.md)

## 动态前缀和、区间修改与查询
比较更新/查询代数性质及内存；懒标记需正确复合。
- [Fenwick Tree / 树状数组 BIT](docs/data_structures/fenwick.md)
- [Segment Tree / 线段树](docs/data_structures/segment_tree.md)
- [Sqrt Decomposition / 分块](docs/data_structures/sqrt_decomposition.md)

## 动态集合连通性 / connectivity
合并为主时并查集；删除操作需要额外离线技术。
- [Disjoint Set Union / 并查集 DSU Union-Find](docs/data_structures/disjoint_set_union.md)
- [Deleting from a data structure in O(T(n) log n) / 数据结构的对数时间因子删除](docs/data_structures/deleting_in_log_n.md)

## 非负边权单源最短路
稠密图与稀疏图分别比较；0/1 权值考虑双端队列。
- [Dijkstra - finding shortest paths from given vertex / Dijkstra 单源最短路](docs/graph/dijkstra.md)
- [Dijkstra on sparse graphs / 稀疏图 Dijkstra](docs/graph/dijkstra_sparse.md)
- [0-1 BFS / 0-1 BFS](docs/graph/01_bfs.md)

## 负边权与负环
检查可达负环与距离定义。
- [Bellman-Ford - finding shortest paths with negative weights / Bellman-Ford 负权最短路](docs/graph/bellman_ford.md)
- [Finding a Negative Cycle in the Graph / 负环检测](docs/graph/finding-negative-cycle-in-graph.md)

## 全源最短路
检查顶点数及二次空间、三次时间预算。
- [Floyd-Warshall - finding all shortest paths / Floyd-Warshall 全源最短路](docs/graph/all-pair-shortest-path-floyd-warshall.md)

## 树上路径查询 / LCA
路径分解后选择支持聚合与更新的数据结构。
- [Heavy-light decomposition / 树链剖分 HLD](docs/graph/hld.md)
- [Lowest Common Ancestor - Binary Lifting / 倍增 LCA](docs/graph/lca_binary_lifting.md)
- [Segment Tree / 线段树](docs/data_structures/segment_tree.md)

## 最小生成树
检查图的连通性，比较边排序与邻接矩阵实现。
- [Minimum Spanning Tree - Kruskal with Disjoint Set Union / Kruskal 与并查集](docs/graph/mst_kruskal_with_dsu.md)
- [Minimum Spanning Tree - Prim's Algorithm / Prim 最小生成树](docs/graph/mst_prim.md)
- [Disjoint Set Union / 并查集 DSU Union-Find](docs/data_structures/disjoint_set_union.md)

## 最大流、匹配与费用
区分容量、费用、二分图约束。
- [Maximum flow - Dinic's algorithm / Dinic 最大流](docs/graph/dinic.md)
- [Minimum-cost flow / 最小费用流](docs/graph/min_cost_flow.md)
- [Kuhn's Algorithm - Maximum Bipartite Matching / Kuhn 二分图最大匹配](docs/graph/kuhn_maximum_bipartite_matching.md)

## 字符串匹配
单模式可考虑前缀函数或 Z；多模式考虑 AC；哈希须处理碰撞。
- [Prefix function - Knuth-Morris-Pratt / 前缀函数 KMP](docs/string/prefix-function.md)
- [Z-function / Z 函数 扩展 KMP](docs/string/z-function.md)
- [Aho-Corasick algorithm / AC 自动机](docs/string/aho_corasick.md)
- [String Hashing / 字符串哈希](docs/string/string-hashing.md)

## 子串索引
比较后缀数组与自动机的适用查询及空间。
- [Suffix Array / 后缀数组 SA](docs/string/suffix-array.md)
- [Suffix Automaton / 后缀自动机 SAM](docs/string/suffix-automaton.md)

## 背包与状态优化
检查物品是否可重复、容量、状态转移顺序及优化前提。
- [Knapsack Problem / 背包问题](docs/dynamic_programming/knapsack.md)
- [Divide and Conquer DP / 分治优化 DP](docs/dynamic_programming/divide-and-conquer-dp.md)
- [Knuth's Optimization / Knuth 优化](docs/dynamic_programming/knuth-optimization.md)

## 最长上升子序列
区分严格递增和非递减，必要时恢复方案。
- [Longest increasing subsequence / 最长上升子序列 LIS](docs/dynamic_programming/longest_increasing_subsequence.md)

## 模运算及整数分解
确认模数、互素性、整数范围。
- [Modular Inverse / 模逆元](docs/algebra/module-inverse.md)
- [Chinese Remainder Theorem / 中国剩余定理](docs/algebra/chinese-remainder-theorem.md)
- [Integer factorization / 整数分解](docs/algebra/factorization.md)

## 卷积及多项式
检查系数范围、精度、模数和变换长度。
- [Fast Fourier transform / 快速傅里叶变换 FFT](docs/algebra/fft.md)
- [Operations on polynomials and series / 多项式与形式幂级数运算](docs/algebra/polynomial.md)

## 凸包、几何判定
确认共线、重复点及整数溢出或浮点误差。
- [Convex hull construction / 凸包构建](docs/geometry/convex-hull.md)
- [Basic Geometry / 基础计算几何](docs/geometry/basic-geometry.md)
- [Check if two segments intersect / 判断两线段相交](docs/geometry/check-segments-intersection.md)

## 单调谓词搜索
验证谓词单调性与边界。
- [Binary Search / 二分查找](docs/num_methods/binary_search.md)

## 计数与组合
确认是否可取模及阶乘逆元条件。
- [Binomial Coefficients / 二项式系数](docs/combinatorics/binomial-coefficients.md)
- [The Inclusion-Exclusion Principle / 容斥原理](docs/combinatorics/inclusion-exclusion.md)

## 线性方程组
确认域、秩及数值精度。
- [Gauss & System of Linear Equations / 高斯消元与线性方程组](docs/linear_algebra/linear-system-gauss.md)
- [Rank of a matrix / 矩阵的秩](docs/linear_algebra/rank-matrix.md)

## 博弈与调度
核对模型是否满足定理所需规则。
- [Sprague-Grundy theorem. Nim / Sprague-Grundy 定理与 Nim](docs/game_theory/sprague-grundy-nim.md)
- [Scheduling jobs on one machine / 单机调度](docs/schedules/schedule_one_machine.md)

