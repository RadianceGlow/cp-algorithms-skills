# sequences / 序列算法

使用问题操作、输入约束与复杂度预算选择候选；下列是主题入口，不代表普遍适用。

- 区间最小值查询 RMQ：[RMQ task (Range Minimum Query - the smallest element in an interval)](../../docs/sequences/rmq.md)
- 第 K 小 顺序统计量：[K-th order statistic in O(N)](../../docs/sequences/k-th.md)
- 最小未出现非负整数 MEX：[MEX task (Minimal Excluded element in an array)](../../docs/sequences/mex.md)

详细条件见 [ROUTING](../../ROUTING.md) 和文章。

## 按约束选择候选 / Constraint-based routing

### 多次静态区间最小值查询 / static RMQ
要求幂等操作时考虑稀疏表；更新场景需其他结构。
- [Sparse Table / 稀疏表 ST 表](../../docs/data_structures/sparse-table.md)
- [RMQ task (Range Minimum Query - the smallest element in an interval) / 区间最小值查询 RMQ](../../docs/sequences/rmq.md)

