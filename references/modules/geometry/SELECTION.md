# geometry / 计算几何

使用问题操作、输入约束与复杂度预算选择候选；下列是主题入口，不代表普遍适用。

- 基础计算几何：[Basic Geometry](../../docs/geometry/basic-geometry.md)
- 线段所在直线方程：[Finding the equation of a line for a segment](../../docs/geometry/segment-to-line.md)
- 直线交点：[Intersection Point of Lines](../../docs/geometry/lines-intersection.md)
- 判断两线段相交：[Check if two segments intersect](../../docs/geometry/check-segments-intersection.md)
- 线段交点：[Intersection of Segments](../../docs/geometry/segments-intersection.md)
- 圆与直线交点：[Circle-Line Intersection](../../docs/geometry/circle-line-intersection.md)
- 两圆交点：[Circle-Circle Intersection](../../docs/geometry/circle-circle-intersection.md)
- 两圆公切线：[Common tangents to two circles](../../docs/geometry/tangents-to-two-circles.md)
- 线段并长度：[Length of the union of segments](../../docs/geometry/length-of-segments-union.md)
- 三角形有向面积：[Oriented area of a triangle](../../docs/geometry/oriented-triangle-area.md)
- 简单多边形面积：[Area of simple polygon](../../docs/geometry/area-of-simple-polygon.md)
- 凸多边形内点判定：[Check if points belong to the convex polygon in O(log N)](../../docs/geometry/point-in-convex-polygon.md)
- 凸多边形闵可夫斯基和：[Minkowski sum of convex polygons](../../docs/geometry/minkowski.md)
- Pick 定理 格点多边形面积：[Pick's Theorem - area of lattice polygons](../../docs/geometry/picks-theorem.md)
- 非格点多边形中的格点：[Lattice points of non-lattice polygon](../../docs/geometry/lattice-points.md)
- 凸包构建：[Convex hull construction](../../docs/geometry/convex-hull.md)
- 斜率优化与李超树 CHT：[Convex hull trick and Li Chao tree](../../docs/geometry/convex_hull_trick.md)
- 扫描线判断相交线段：[Search for a pair of intersecting segments](../../docs/geometry/intersecting_segments.md)
- 平面图的面：[Finding faces of a planar graph](../../docs/geometry/planar.md)
- 平面点定位：[Point location in O(log N)](../../docs/geometry/point-location.md)
- 平面最近点对：[Finding the nearest pair of points](../../docs/geometry/nearest_points.md)
- Delaunay 三角剖分与 Voronoi 图：[Delaunay triangulation and Voronoi diagram](../../docs/geometry/delaunay.md)
- 垂直分解：[Vertical decomposition](../../docs/geometry/vertical_decomposition.md)
- 半平面交：[Half-plane intersection - S&I Algorithm in O(N log N)](../../docs/geometry/halfplane-intersection.md)
- 曼哈顿距离：[Manhattan Distance](../../docs/geometry/manhattan-distance.md)
- 最小覆盖圆：[Minimum Enclosing Circle](../../docs/geometry/enclosing-circle.md)

详细条件见 [ROUTING](../../ROUTING.md) 和文章。

## 按约束选择候选 / Constraint-based routing

### 凸包、几何判定
确认共线、重复点及整数溢出或浮点误差。
- [Convex hull construction / 凸包构建](../../docs/geometry/convex-hull.md)
- [Basic Geometry / 基础计算几何](../../docs/geometry/basic-geometry.md)
- [Check if two segments intersect / 判断两线段相交](../../docs/geometry/check-segments-intersection.md)

