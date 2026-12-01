# graph / 图论

使用问题操作、输入约束与复杂度预算选择候选；下列是主题入口，不代表普遍适用。

- 广度优先搜索 BFS：[Breadth First Search](../../docs/graph/breadth-first-search.md)
- 深度优先搜索 DFS：[Depth First Search](../../docs/graph/depth-first-search.md)
- 连通分量：[Finding Connected Components](../../docs/graph/search-for-connected-components.md)
- 桥 割边：[Finding Bridges in O(N+M)](../../docs/graph/bridge-searching.md)
- 在线找桥：[Finding Bridges Online](../../docs/graph/bridge-searching-online.md)
- 割点：[Finding Articulation Points in O(N+M)](../../docs/graph/cutpoints.md)
- 强连通分量 SCC 与缩点图：[Strongly Connected Components and Condensation Graph](../../docs/graph/strongly-connected-components.md)
- 强定向：[Strong Orientation](../../docs/graph/strong-orientation.md)
- Dijkstra 单源最短路：[Dijkstra - finding shortest paths from given vertex](../../docs/graph/dijkstra.md)
- 稀疏图 Dijkstra：[Dijkstra on sparse graphs](../../docs/graph/dijkstra_sparse.md)
- Bellman-Ford 负权最短路：[Bellman-Ford - finding shortest paths with negative weights](../../docs/graph/bellman_ford.md)
- 0-1 BFS：[0-1 BFS](../../docs/graph/01_bfs.md)
- D’Esopo-Pape 算法：[D´Esopo-Pape algorithm](../../docs/graph/desopo_pape.md)
- Floyd-Warshall 全源最短路：[Floyd-Warshall - finding all shortest paths](../../docs/graph/all-pair-shortest-path-floyd-warshall.md)
- 固定长度路径计数与最短路：[Number of paths of fixed length / Shortest paths of fixed length](../../docs/graph/fixed_length_paths.md)
- Prim 最小生成树：[Minimum Spanning Tree - Prim's Algorithm](../../docs/graph/mst_prim.md)
- Kruskal 最小生成树：[Minimum Spanning Tree - Kruskal](../../docs/graph/mst_kruskal.md)
- Kruskal 与并查集：[Minimum Spanning Tree - Kruskal with Disjoint Set Union](../../docs/graph/mst_kruskal_with_dsu.md)
- 次小生成树：[Second best Minimum Spanning Tree - Using Kruskal and Lowest Common Ancestor](../../docs/graph/second_best_mst.md)
- Kirchhoff 矩阵树定理：[Kirchhoff Theorem](../../docs/graph/kirchhoff-theorem.md)
- Prüfer 编码：[Prüfer code](../../docs/graph/pruefer_code.md)
- 判环与找环：[Checking a graph for acyclicity and finding a cycle in O(M)](../../docs/graph/finding-cycle.md)
- 负环检测：[Finding a Negative Cycle in the Graph](../../docs/graph/finding-negative-cycle-in-graph.md)
- 欧拉路径：[Eulerian Path](../../docs/graph/euler_path.md)
- 最近公共祖先 LCA：[Lowest Common Ancestor](../../docs/graph/lca.md)
- 倍增 LCA：[Lowest Common Ancestor - Binary Lifting](../../docs/graph/lca_binary_lifting.md)
- Farach-Colton 与 Bender LCA：[Lowest Common Ancestor - Farach-Colton and Bender algorithm](../../docs/graph/lca_farachcoltonbender.md)
- 通过 LCA 求 RMQ：[Solve RMQ by finding LCA](../../docs/graph/rmq_linear.md)
- Tarjan 离线 LCA：[Lowest Common Ancestor - Tarjan's off-line algorithm](../../docs/graph/lca_tarjan.md)
- Ford-Fulkerson 与 Edmonds-Karp 最大流：[Maximum flow - Ford-Fulkerson and Edmonds-Karp](../../docs/graph/edmonds_karp.md)
- 推送重贴标签最大流：[Maximum flow - Push-relabel algorithm](../../docs/graph/push-relabel.md)
- 改进推送重贴标签：[Maximum flow - Push-relabel algorithm improved](../../docs/graph/push-relabel-faster.md)
- Dinic 最大流：[Maximum flow - Dinic's algorithm](../../docs/graph/dinic.md)
- MPM 最大流：[Maximum flow - MPM algorithm](../../docs/graph/mpm.md)
- 有上下界的流：[Flows with demands](../../docs/graph/flow_with_demands.md)
- 最小费用流：[Minimum-cost flow](../../docs/graph/min_cost_flow.md)
- 分配问题：[Assignment problem](../../docs/graph/Assignment-problem-min-flow.md)
- Stoer-Wagner 最小割：[Minimum cut - Stoer-Wagner algorithm](../../docs/graph/stoer_wagner_mincut.md)
- 二分图判定：[Bipartite Graph Check](../../docs/graph/bipartite-check.md)
- Kuhn 二分图最大匹配：[Kuhn's Algorithm - Maximum Bipartite Matching](../../docs/graph/kuhn_maximum_bipartite_matching.md)
- 匈牙利算法：[Hungarian Algorithm](../../docs/graph/hungarian-algorithm.md)
- 拓扑排序：[Topological Sorting](../../docs/graph/topological-sort.md)
- 边连通度与点连通度：[Edge connectivity / Vertex connectivity](../../docs/graph/edge_vertex_connectivity.md)
- 树上染色：[Tree painting](../../docs/graph/tree_painting.md)
- 2-SAT：[2-SAT](../../docs/graph/2SAT.md)
- 树链剖分 HLD：[Heavy-light decomposition](../../docs/graph/hld.md)
- 点分治 重心分解：[Centroid decomposition](../../docs/graph/centroid_decomposition.md)

详细条件见 [ROUTING](../../ROUTING.md) 和文章。

## 按约束选择候选 / Constraint-based routing

### 非负边权单源最短路
稠密图与稀疏图分别比较；0/1 权值考虑双端队列。
- [Dijkstra - finding shortest paths from given vertex / Dijkstra 单源最短路](../../docs/graph/dijkstra.md)
- [Dijkstra on sparse graphs / 稀疏图 Dijkstra](../../docs/graph/dijkstra_sparse.md)
- [0-1 BFS / 0-1 BFS](../../docs/graph/01_bfs.md)

### 负边权与负环
检查可达负环与距离定义。
- [Bellman-Ford - finding shortest paths with negative weights / Bellman-Ford 负权最短路](../../docs/graph/bellman_ford.md)
- [Finding a Negative Cycle in the Graph / 负环检测](../../docs/graph/finding-negative-cycle-in-graph.md)

### 全源最短路
检查顶点数及二次空间、三次时间预算。
- [Floyd-Warshall - finding all shortest paths / Floyd-Warshall 全源最短路](../../docs/graph/all-pair-shortest-path-floyd-warshall.md)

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

### 最大流、匹配与费用
区分容量、费用、二分图约束。
- [Maximum flow - Dinic's algorithm / Dinic 最大流](../../docs/graph/dinic.md)
- [Minimum-cost flow / 最小费用流](../../docs/graph/min_cost_flow.md)
- [Kuhn's Algorithm - Maximum Bipartite Matching / Kuhn 二分图最大匹配](../../docs/graph/kuhn_maximum_bipartite_matching.md)

