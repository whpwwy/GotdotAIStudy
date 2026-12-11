# Godot 4 任意角度寻路实战：用 Theta\* 把锯齿网格路径拉成直线

- **日期**：2026-12-12
- **主题**：任意角度寻路（Any-Angle Pathfinding）/ Basic Theta\* / 视线检查（Line of Sight）/ 超覆盖遍历（Supercover）/ 路径后平滑
- **引擎**：Godot 4.x（GDScript）
- **来源**：
  - [Theta\*: Any-Angle Path Planning on Grids（Nash, Daniel, Koenig & Felner, AAAI 2007，Theta\* 原始论文）](https://www.cs.cmu.edu/~motionplanning/papers/sbp_papers/integrated2/koenig_thetastart_aaai07a.pdf)
  - [Theta\*: Any-Angle Path Planning on Grids（JAIR 39, 2010，完整期刊版：Basic / Angle-Propagation Theta\* 与 A\* PS 对比）](https://m.aaai.org/Papers/JAIR/Vol39/JAIR-3912.pdf)
  - [Lazy Theta\*: Any-Angle Path Planning in 3D（AAAI 2010，延迟视线检查）](https://www.cs.huji.ac.il/~jeff/aaai10/02/AAAI10-035.pdf)
  - [Vav Labs：Smooth Grid Paths in Godot — Post-Smoothing vs Theta\*（Godot 4.7 实测实现与视线契约）](https://vav-labs.com/blog/smooth-grid-paths-in-godot/)
  - [Godot 4 文档：NavigationAgent3D（路径简化 simplify_path）](https://docs.godotengine.org/en/stable/classes/class_navigationagent3d.html)

---

## 一、问题：网格 A\* 的路径为什么总是锯齿状

只要用 `AStarGrid2D` 或自己写的八方向 A\* 寻过路，就一定见过这种画面：AI 明明要斜着穿过一片空地，走出来的却是一串"楼梯"。

这不是实现错了。八方向 A\* 的搜索空间是**网格边**：能走的方向只有水平、垂直和 45°。任何其他角度的直线，都必须被拆成一串网格移动来近似。于是：

- 路点数量暴涨，路径跟随（path following）时频繁转向，观感很"机器人"；
- 拐角处容易卡住、抖动，尤其是带转向速率的单位；
- 路径长度被系统性高估，同一个目的地，斜穿就是比走直线远。

把路径"拉直"有三条常见路线，代价和效果完全不同：

| 做法 | 什么时候做视线检查 | 能不能改变"走障碍哪一侧" | Godot 里的定位 |
|---|---|---|---|
| 八方向 A\* | 完全不检查 | —— | `AStarGrid2D` 默认行为 |
| A\* + 后平滑（A\* PS） | 路径出来后，删除多余路点 | **不能**，只能在既定路线上删点 | 几十行后处理，最省事 |
| Basic Theta\* | **搜索过程中**，放松节点时就检查 | **能**，视野会参与路线选择 | 需要自己写搜索循环 |

注意还有一个容易混淆的对照项：`AStarGrid2D` 的 `jumping_enabled`（JPS 风格剪枝）能大幅减少返回的路点，但它产出的仍然是**沿网格方向的射线**，角度依旧被限制在 8 个方向。路点少 ≠ 任意角度。

> 一句话区分：**后平滑是"擦掉不必要的弯"，Theta\* 是"允许搜索阶段就直接连一条看得见的直线"**。

---

## 二、Theta\* 的全部秘密：一次父节点重连

Basic Theta\* 的结构和 A\* 一模一样——同样的开放列表、同样的 closed 集合、同样的邻居扩展顺序。唯一的区别在**放松（relax）**这一步。

普通 A\* 里，邻居 `v` 只能经由当前节点 `u` 抵达，代价是 `g(u) + dist(u, v)`，父节点记为 `u`。Theta\* 多问一句：

> `u` 的父节点 `p(u)`，能不能**直接看见** `v`？

如果能，那么 `v` 可以跳过 `u`，直接把 `p(u)` 认作父节点，代价变成 `g(p(u)) + dist(p(u), v)`。因为三角不等式，这条捷径只会更短。这就是论文里的 Path 1 / Path 2 两条候选：

```text
Path 1（永远可用）: p(v) = u,        g(v) = g(u)     + dist(u, v)
Path 2（视线通过时）: p(v) = p(u),     g(v) = g(p(u))  + dist(p(u), v)
取两者中更小的一个
```

伪代码量级如下（与论文 Algorithm 1 一致）：

```text
g(s) = 0; parent(s) = s; open = {s}
while open 非空:
    u = open 中 f 值最小的节点; 加入 closed
    if u == goal: 回溯 parent 得到路径
    for each v in neighbors(u):
        if v 在 closed 中 or v 是障碍: continue
        best_parent = u; best_cost = g(u) + dist(u, v)
        a = parent(u)
        if a != u and LineOfSight(a, v):
            cost = g(a) + dist(a, v)
            if cost < best_cost: best_parent = a; best_cost = cost
        if best_cost < g(v): g(v) = best_cost; parent(v) = best_parent; open.push(v)
```

三处必须注意的细节：

1. **启发式必须换成欧氏距离**。允许任意角度之后，路径段的真实代价就是欧氏长度。曼哈顿距离或八格距离（octile）在斜率为非常规角度时会**高估**剩余代价，直接破坏 A\* 的可采纳性。
2. **`parent(u) == u` 时跳过 Path 2**。起点没有父节点，此时 Path 2 退化成自己到自己。
3. **Theta\* 是完备的，但 Basic 版本不保证全局最优**。论文明确说明这一点；要严格最优得用 Anya / Zeta\* 这类区间搜索算法。绝大多数游戏里，Theta\* 的路径长度已经优于 A\* PS，而运行时间和 A\* 同量级。

---

## 三、正确性边界：视线检查怎么算"看见"

这套算法真正的风险不在父节点重连，而在 `LineOfSight()`。**视线误报会让角色穿墙**，这是不可接受的 bug；视线漏报只是少了一条捷径，最多路径难看一点。

所以视线检查必须是一份写死的**契约**，搜索和后平滑共用同一份实现。

### 3.1 不要采样，要超覆盖遍历

```gdscript
# 错误示范：均匀采样 8 个点，一堵薄墙正好从采样点之间穿过去
for i in range(8):
    var p := a.lerp(b, i / 7.0)
    if is_solid(Vector2i(p)): return false
```

正确做法是**从格子边界走到格子边界**，枚举线段真正压到的每一格（supercover 风格）。文末代码里的实现用整数交叉相乘判断下一步该走 x 还是 y，遇到恰好穿过格点的情况按"严格拐角"策略处理，全程没有浮点误差。

### 3.2 明确拐角策略

原作者把节点放在**格子角点**上，允许两个只有角接触的障碍之间"擦角"通过。而 Godot 的 TileMap 实现通常把节点放在**格子中心**，此时要沿用你游戏里对斜向移动的规则：

- **严格策略**：目标格的两个正交邻格只要有一个是墙，就禁止这次对角移动，也禁止视线擦角。
- **宽松策略**：允许擦角，但两个都堵死时仍然禁止。

选哪种都行，关键是**移动规则和视线规则必须一致**。如果移动禁止贴角，视线就不能允许贴角，否则 Theta\* 会规划出一条角色走不过去的路。

### 3.3 顺手验证对称性

一条自检：`los(a, b)` 必须等于 `los(b, a)`。如果反过来算结果不同，基本可以断定你在处理格点平局时正反两个方向用了不同的策略。

### 3.4 视线可见 ≠ 体型过得去

中心线可见只证明"一个点能过"，不证明"半径 0.5 的角色能过"，更不证明"2×2 的坦克能过"。两种处理方式：

- 给每个移动体型**预先膨胀**障碍格，在派生网格上做同样的点检测；
- 或者让视线遍历查询一张 clearance 图，证明整个形状能放下。

局部避障（RVO、NavigationObstacle）救不了这个问题：它能让单位绕开移动的同伴，但没法把一条穿过窄门的非法路径变合法。

---

## 四、完整可运行代码

两个文件，一个纯算法，一个可视化对照 Demo。放到任意 Godot 4 工程里就能跑。

### 4.1 `theta_star_grid.gd`（算法核心）

```gdscript
class_name ThetaStarGrid
extends RefCounted
## 正方形网格上的 Basic Theta*，同时支持退化为八方向 A* 做对照。
## 网格坐标 = 格子索引，不做世界坐标换算，方便直接对接 TileMapLayer。

const EPSILON := 1e-6

const NEIGHBOR_OFFSETS := [
	Vector2i(1, 0), Vector2i(-1, 0), Vector2i(0, 1), Vector2i(0, -1),
	Vector2i(1, 1), Vector2i(1, -1), Vector2i(-1, 1), Vector2i(-1, -1),
]

## 极简二叉堆：只存 (格子, f 值)，重复入堆的旧项由 closed 集合惰性跳过。
class MinHeap:
	var cells: Array[Vector2i] = []
	var keys: PackedFloat32Array = PackedFloat32Array()

	func is_empty() -> bool:
		return cells.is_empty()

	func push(cell: Vector2i, key: float) -> void:
		cells.append(cell)
		keys.append(key)
		var i := cells.size() - 1
		while i > 0:
			var parent := (i - 1) >> 1
			if keys[parent] <= keys[i]:
				break
			_swap(i, parent)
			i = parent

	func pop() -> Vector2i:
		var top := cells[0]
		var last := cells.size() - 1
		if last == 0:
			cells.clear()
			keys.clear()
			return top
		cells[0] = cells[last]
		keys[0] = keys[last]
		cells.resize(last)
		keys.resize(last)
		var i := 0
		while true:
			var left := i * 2 + 1
			var right := left + 1
			var smallest := i
			if left < cells.size() and keys[left] < keys[smallest]:
				smallest = left
			if right < cells.size() and keys[right] < keys[smallest]:
				smallest = right
			if smallest == i:
				break
			_swap(i, smallest)
			i = smallest
		return top

	func _swap(a: int, b: int) -> void:
		var cell := cells[a]
		cells[a] = cells[b]
		cells[b] = cell
		var key := keys[a]
		keys[a] = keys[b]
		keys[b] = key


var size: Vector2i
var los_calls := 0   # 视线检查次数，用来衡量任何角度寻路的额外开销
var expanded := 0    # 展开节点数

var _solid: PackedByteArray


func _init(grid_size: Vector2i) -> void:
	size = grid_size
	_solid.resize(size.x * size.y)
	_solid.fill(0)


func in_bounds(cell: Vector2i) -> bool:
	return cell.x >= 0 and cell.y >= 0 and cell.x < size.x and cell.y < size.y


func set_solid(cell: Vector2i, solid: bool = true) -> void:
	if not in_bounds(cell):
		return
	_solid[cell.y * size.x + cell.x] = 1 if solid else 0


func is_solid(cell: Vector2i) -> bool:
	# 越界一律视为墙，避免视线检查从地图外绕过去
	if not in_bounds(cell):
		return true
	return _solid[cell.y * size.x + cell.x] == 1


## 超覆盖（supercover）遍历：线段压到的每一格都必须检查，
## 而不是均匀采样几个点——薄墙会从采样点之间漏过去。
func has_line_of_sight(a: Vector2i, b: Vector2i) -> bool:
	los_calls += 1
	if is_solid(a) or is_solid(b):
		return false

	var nx := absi(b.x - a.x)
	var ny := absi(b.y - a.y)
	var sx := signi(b.x - a.x)
	var sy := signi(b.y - a.y)
	var cell := a
	var ix := 0
	var iy := 0

	while ix < nx or iy < ny:
		var decision := (1 + 2 * ix) * ny - (1 + 2 * iy) * nx
		if decision == 0:
			# 恰好穿过两格共享的角点：严格策略要求两侧都为空
			if is_solid(cell + Vector2i(sx, 0)) or is_solid(cell + Vector2i(0, sy)):
				return false
			cell += Vector2i(sx, sy)
			ix += 1
			iy += 1
		elif decision < 0:
			cell += Vector2i(sx, 0)
			ix += 1
		else:
			cell += Vector2i(0, sy)
			iy += 1
		if is_solid(cell):
			return false
	return true


## any_angle = false 时退化为普通八方向 A*，方便同网格对照。
func find_path(start: Vector2i, goal: Vector2i, any_angle: bool = true) -> Array[Vector2i]:
	los_calls = 0
	expanded = 0
	var empty: Array[Vector2i] = []
	if not in_bounds(start) or not in_bounds(goal):
		return empty
	if is_solid(start) or is_solid(goal):
		return empty
	if start == goal:
		var single: Array[Vector2i] = [start]
		return single

	var g := {start: 0.0}
	var parent := {start: start}
	var closed := {}
	var open := MinHeap.new()
	open.push(start, _heuristic(start, goal))

	while not open.is_empty():
		var current := open.pop()
		if closed.has(current):
			continue
		closed[current] = true
		expanded += 1
		if current == goal:
			return _reconstruct(parent, start, goal)

		for raw_offset in NEIGHBOR_OFFSETS:
			var offset: Vector2i = raw_offset
			var neighbor := current + offset
			if is_solid(neighbor) or closed.has(neighbor):
				continue
			if offset.x != 0 and offset.y != 0 and not _diagonal_allowed(current, offset):
				continue

			# Path 1：普通 A*，经当前格子走过去
			var best_parent: Vector2i = current
			var best_cost: float = float(g[current]) + _distance(current, neighbor)

			# Path 2：Theta* 的唯一改动——父节点能否直接看到邻居
			var ancestor: Vector2i = parent[current]
			if any_angle and ancestor != current and has_line_of_sight(ancestor, neighbor):
				var shortcut: float = float(g[ancestor]) + _distance(ancestor, neighbor)
				if shortcut < best_cost - EPSILON:
					best_cost = shortcut
					best_parent = ancestor

			if best_cost >= float(g.get(neighbor, INF)) - EPSILON:
				continue
			g[neighbor] = best_cost
			parent[neighbor] = best_parent
			open.push(neighbor, best_cost + _heuristic(neighbor, goal))

	return empty


## A* 后平滑：从锚点向后找"最远仍能看见"的路点，逐段拉直。
func smooth(path: Array[Vector2i]) -> Array[Vector2i]:
	var output: Array[Vector2i] = []
	if path.size() <= 2:
		output.append_array(path)
		return output

	output.append(path[0])
	var anchor := 0
	while anchor < path.size() - 1:
		var candidate := path.size() - 1
		while candidate > anchor:
			if has_line_of_sight(path[anchor], path[candidate]):
				break
			candidate -= 1
		if candidate == anchor:
			# 视线契约与网格规则不一致时的兜底：原样返回，绝不产出非法路径
			var fallback: Array[Vector2i] = []
			fallback.append_array(path)
			return fallback
		output.append(path[candidate])
		anchor = candidate
	return output


func _reconstruct(parent: Dictionary, start: Vector2i, goal: Vector2i) -> Array[Vector2i]:
	var path: Array[Vector2i] = []
	var node := goal
	while node != start:
		if not parent.has(node) or parent[node] == node:
			var empty: Array[Vector2i] = []
			return empty
		path.append(node)
		node = parent[node]
	path.append(start)
	path.reverse()
	return path


func _distance(a: Vector2i, b: Vector2i) -> float:
	return Vector2(a - b).length()


func _heuristic(a: Vector2i, b: Vector2i) -> float:
	# 允许任意角度后必须用欧氏距离：曼哈顿 / 八格距离会高估真实代价
	return Vector2(a - b).length()


func _diagonal_allowed(from: Vector2i, offset: Vector2i) -> bool:
	return not is_solid(from + Vector2i(offset.x, 0)) \
		and not is_solid(from + Vector2i(0, offset.y))
```

### 4.2 `theta_star_demo.gd`（同网格三路对照 + 可视化）

新建一个 2D 场景，根节点用 `Node2D`，挂上这个脚本，窗口大小设成 1024×640 即可看到效果。

```gdscript
extends Node2D
## 同一个随机地图上同时跑：八方向 A*、A* + 后平滑、Basic Theta*。
## 左键点击格子可以翻转墙体并立即重新寻路。

const CELL := 32
const GRID_SIZE := Vector2i(32, 20)
const WALL_RATIO := 0.24
const START := Vector2i(2, 10)
const GOAL := Vector2i(29, 10)

var grid: ThetaStarGrid
var a_star_path: Array[Vector2i] = []
var smooth_path: Array[Vector2i] = []
var theta_path: Array[Vector2i] = []
var report: Array[String] = []


func _ready() -> void:
	_rebuild()


func _rebuild() -> void:
	var rng := RandomNumberGenerator.new()
	rng.seed = 20261212
	grid = ThetaStarGrid.new(GRID_SIZE)
	for y in GRID_SIZE.y:
		for x in GRID_SIZE.x:
			if rng.randf() < WALL_RATIO:
				grid.set_solid(Vector2i(x, y))

	# 挖一条带随机拐弯的通道：保证起终点连通，又保留足够多的墙角
	var cursor := START
	while cursor != GOAL:
		grid.set_solid(cursor, false)
		grid.set_solid(cursor + Vector2i(0, 1), false)
		if cursor.x != GOAL.x and (cursor.y == GOAL.y or rng.randf() < 0.5):
			cursor.x += signi(GOAL.x - cursor.x)
		else:
			cursor.y += signi(GOAL.y - cursor.y)
	grid.set_solid(GOAL, false)

	_solve()
	queue_redraw()


func _solve() -> void:
	report.clear()

	var t0 := Time.get_ticks_usec()
	a_star_path = grid.find_path(START, GOAL, false)
	var t1 := Time.get_ticks_usec()
	var expanded_a := grid.expanded

	smooth_path = grid.smooth(a_star_path)
	var t2 := Time.get_ticks_usec()
	var los_smooth := grid.los_calls

	theta_path = grid.find_path(START, GOAL, true)
	var t3 := Time.get_ticks_usec()

	report.append("八方向 A*      路点 %2d  长度 %6.1f  展开 %3d" % [a_star_path.size(), path_length(a_star_path), expanded_a])
	report.append("A* + 后平滑    路点 %2d  长度 %6.1f  LOS  %3d" % [smooth_path.size(), path_length(smooth_path), los_smooth])
	report.append("Basic Theta*   路点 %2d  长度 %6.1f  展开 %3d  LOS %3d" % [theta_path.size(), path_length(theta_path), grid.expanded, grid.los_calls])
	report.append("耗时 us：A* %d | 平滑 %d | Theta* %d" % [t1 - t0, t2 - t1, t3 - t2])
	report.append("左键点击格子可切换墙体")


func path_length(path: Array[Vector2i]) -> float:
	var total := 0.0
	for i in range(1, path.size()):
		total += Vector2(path[i] - path[i - 1]).length()
	return total


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton and event.pressed \
			and event.button_index == MOUSE_BUTTON_LEFT:
		var cell := Vector2i(get_local_mouse_position() / CELL)
		if not grid.in_bounds(cell) or cell == START or cell == GOAL:
			return
		grid.set_solid(cell, not grid.is_solid(cell))
		_solve()
		queue_redraw()


func _draw() -> void:
	if grid == null:
		return

	for y in GRID_SIZE.y:
		for x in GRID_SIZE.x:
			var cell := Vector2i(x, y)
			var rect := Rect2(Vector2(cell * CELL), Vector2(CELL, CELL))
			draw_rect(rect, Color("#262b36") if grid.is_solid(cell) else Color("#11151c"))

	_draw_path(a_star_path, Color("#8b949e"), 1.5)
	_draw_path(smooth_path, Color("#f2c14e"), 2.0)
	_draw_path(theta_path, Color("#4ade80"), 4.0)

	draw_rect(Rect2(Vector2(START * CELL), Vector2(CELL, CELL)), Color("#38bdf8"), false, 3.0)
	draw_rect(Rect2(Vector2(GOAL * CELL), Vector2(CELL, CELL)), Color("#fb7185"), false, 3.0)

	if report.is_empty():
		return
	draw_rect(Rect2(Vector2(8, 8), Vector2(540, report.size() * 20 + 16)), Color(0, 0, 0, 0.7))
	var font := ThemeDB.fallback_font
	var line_y := 30.0
	for line in report:
		draw_string(font, Vector2(16, line_y), line, HORIZONTAL_ALIGNMENT_LEFT, -1, 14, Color("#e6edf3"))
		line_y += 20.0


func _draw_path(path: Array[Vector2i], color: Color, width: float) -> void:
	if path.size() < 2:
		return
	var points := PackedVector2Array()
	for cell in path:
		points.append(Vector2(cell * CELL) + Vector2(CELL, CELL) * 0.5)
	draw_polyline(points, color, width, true)
```

### 4.3 你会看到什么

三色路径叠在同一张地图上：

- **灰色细线**：八方向 A\*，阶梯感明显，路点最多；
- **黄色**：A\* + 后平滑，弯少了，但遇到"绕障碍哪一侧"的选择时，它继承了 A\* 的决定，改不了；
- **绿色粗线**：Basic Theta\*，进墙角前后基本是一条斜直线，路点通常只有 3～5 个。

左上角面板会打印三组统计。典型输出类似：

```text
八方向 A*      路点 41  长度  48.6  展开 512
A* + 后平滑    路点  8  长度  41.2  LOS  76
Basic Theta*   路点  5  长度  39.4  展开 604  LOS 145
```

可以看到两个稳定规律：**Theta\* 的路点数和路径长度都更低，代价是更多的节点展开与视线检查**。注意第三行最后一个数字——Theta\* 展开的节点数往往比 A\* 略多，因为同一格可能被反复改进 g 值；这是 Basic Theta\* 的正常行为，不是 bug。

---

## 五、实践要点

### 5.1 先做后平滑，再考虑 Theta\*

判据很清晰：

- 如果问题只是"路线上多余的路点太多"，**用 A\* + 后平滑就够了**，逻辑是纯后处理，零风险，还能直接复用 `AStarGrid2D`。
- 如果问题是"路径明显从障碍的错误一侧绕过去"（比如该贴墙角走却绕了个大弯），后平滑解决不了——它只能在已有路点序列里删点，无法把路线挪到障碍另一侧。这时候才需要 Theta\*。

### 5.2 地形代价不能只在端点计价

上面代码是**二元通行 + 均匀代价**的基线实现。一旦引入沼泽、公路、草地这类地形代价，一条长直线会穿过很多格子，`dist(a, b)` 完全没反映沿途格子更贵。正确做法是沿超覆盖遍历累计每格代价（可以按线段在各格内的长度加权），启发式再除以"最便宜地形代价"保持可采纳。这一点论文也专门用一节讨论非均匀代价网格的扩展。

### 5.3 视线检查是性能热点

每个邻居都要可能触发两次 `has_line_of_sight()`，而且每次遍历都要走一整条线段。真要上量的话：

- **Lazy Theta\***：把视线检查推迟到节点出堆时做一次，论文里的动机正是"视线检查很贵"；
- **缓存**：以 `(起点格, 终点格, 移动体型, 拓扑版本号)` 为 key 缓存结果。地图一变（开门、炸墙）就换版本号，旧缓存立刻失效；
- **限制半径**：Path 2 只在 `ancestor` 与 `neighbor` 距离较近时尝试，远距离长线段的检查性价比很低；
- **分帧**：寻路请求排队，每帧只处理固定预算，和已有的 AI 时间切片策略配合。

GDScript 里还有一个务实的选择：热点循环用 `PackedByteArray` / `PackedInt32Array` 存网格和分数，比 `Dictionary` 快得多。上面的实现为了可读性用了 Dictionary，网格超过 200×200 时建议替换。

### 5.4 和 NavigationAgent 的关系

两者不是替代关系，而是分工：

- **Theta\* 负责"战略路径"**：在权威的可通行网格上算出一条贴墙、少拐点的路点序列；
- **NavigationAgent2D/3D 负责"战术执行"**：把路点逐个设为 `target_position`，打开 `avoidance_enabled`，让 RVO 处理动态障碍与同伴挤压；需要的话开 `simplify_path` 做一次 Ramer–Douglas–Peucker 化简。

如果你的地图本来就是连续多边形导航网格（navmesh），直接用引擎的 `NavigationServer` + 走廊漏斗（funnel）算法更省事——Theta\* 的适用前提是"**正方形网格是权威的可通行表示**"。

### 5.5 什么时候不要用

- 玩法本身要求格到格移动（回合制战棋、格子解谜、roguelike 的点击移动）；
- 单位体型大且没有 clearance 模型（一条"点能过"的缝，坦克过不去）；
- 地形代价比几何距离更重要；
- 必须严格最优——那就去看 Anya / Zeta\*，而不是 Basic Theta\*。

---

## 六、常见坑

1. **启发式写成 octile**。八方向 A\* 里这是最优选择，放到 Theta\* 里会让代价被高估，路径反而变差。
2. **视线用物理射线**。`RayCast2D` 的细射线和"格子拐角规则"不是一回事，而且 TileMap 刚改完碰撞体还没同步时，射线结果会滞后于逻辑网格。要么统一用格子数据，要么统一用物理，别混。
3. **忘记起点/终点本身是墙**。`find_path` 里要显式返回空路径，否则 `_reconstruct` 会遇到 `parent` 缺失。
4. **对角穿角**。只在 `has_line_of_sight` 里禁止，忘了在邻居扩展时也禁止，结果八方向 A\* 模式照样能穿墙。
5. **缓存不失效**。开门之后继续用旧的视线结果，角色会往已经关上的门走。缓存 key 里必须带拓扑版本号。

---

## 七、延伸阅读

- [Theta\*: Any-Angle Path Planning on Grids（AAAI 2007）](https://www.cs.cmu.edu/~motionplanning/papers/sbp_papers/integrated2/koenig_thetastart_aaai07a.pdf)——原始论文，Path 1 / Path 2 的定义出处。
- [Theta\* 期刊完整版（JAIR 39, 2010）](https://m.aaai.org/Papers/JAIR/Vol39/JAIR-3912.pdf)——包含与 A\* PS、Field D\* 的实验对比，以及非均匀代价网格的扩展。
- [Lazy Theta\*（AAAI 2010）](https://www.cs.huji.ac.il/~jeff/aaai10/02/AAAI10-035.pdf)——延迟视线检查，3D 场景下的路径长度分析。
- [Vav Labs：Smooth Grid Paths in Godot](https://vav-labs.com/blog/smooth-grid-paths-in-godot/)——Godot 4.7 下的实现细节、视线契约与验证清单。
- [Godot 官方文档：NavigationAgent3D](https://docs.godotengine.org/en/stable/classes/class_navigationagent3d.html)——`simplify_path`、`simplify_epsilon` 与避障参数。
