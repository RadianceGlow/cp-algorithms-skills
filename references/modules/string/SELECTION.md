# string / 字符串

使用问题操作、输入约束与复杂度预算选择候选；下列是主题入口，不代表普遍适用。

- 字符串哈希：[String Hashing](../../docs/string/string-hashing.md)
- Rabin-Karp 字符串匹配：[Rabin-Karp for String Matching](../../docs/string/rabin-karp.md)
- 前缀函数 KMP：[Prefix function - Knuth-Morris-Pratt](../../docs/string/prefix-function.md)
- Z 函数 扩展 KMP：[Z-function](../../docs/string/z-function.md)
- 后缀数组 SA：[Suffix Array](../../docs/string/suffix-array.md)
- AC 自动机：[Aho-Corasick algorithm](../../docs/string/aho_corasick.md)
- 后缀树 Ukkonen：[Suffix Tree](../../docs/string/suffix-tree-ukkonen.md)
- 后缀自动机 SAM：[Suffix Automaton](../../docs/string/suffix-automaton.md)
- Lyndon 分解：[Lyndon factorization](../../docs/string/lyndon_factorization.md)
- 表达式解析：[Expression parsing](../../docs/string/expression_parsing.md)
- Manacher 回文算法：[Manacher's Algorithm - Finding all sub-palindromes in O(N)](../../docs/string/manacher.md)
- 重复串查找：[Finding repetitions](../../docs/string/main_lorentz.md)

详细条件见 [ROUTING](../../ROUTING.md) 和文章。

## 按约束选择候选 / Constraint-based routing

### 字符串匹配
单模式可考虑前缀函数或 Z；多模式考虑 AC；哈希须处理碰撞。
- [Prefix function - Knuth-Morris-Pratt / 前缀函数 KMP](../../docs/string/prefix-function.md)
- [Z-function / Z 函数 扩展 KMP](../../docs/string/z-function.md)
- [Aho-Corasick algorithm / AC 自动机](../../docs/string/aho_corasick.md)
- [String Hashing / 字符串哈希](../../docs/string/string-hashing.md)

### 子串索引
比较后缀数组与自动机的适用查询及空间。
- [Suffix Array / 后缀数组 SA](../../docs/string/suffix-array.md)
- [Suffix Automaton / 后缀自动机 SAM](../../docs/string/suffix-automaton.md)

