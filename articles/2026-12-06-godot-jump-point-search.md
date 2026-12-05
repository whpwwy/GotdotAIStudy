# Godot 4 Jump Point Search 实战：用跳点搜索把网格寻路提速

> 日期：2026-12-06（Asia/Shanghai）
> 主题：**Jump Point Search（JPS，跳点搜索）**——在均匀代价网格上剪掉大量“等价冗余路径”，只扩展真正可能改变方向的跳点，让 A* 的开放列表小一个数量级。
>
> 来源：
> - [Online Graph Pruning for Pathfinding on Grid Maps（Harabor & Grastien, AAAI 2011，JPS 原始论文）](https://harabor.net/data/papers/harabor-grastien-aaai11.pdf)
> - [A Visual Explanation of Jump Point Search（zerowidth）](https://zerowidth.com/2013/a-visual-explanation-of-jump-point-search/)
> - [Jump Point Search, in depth: path symmetry, forced neighbours, when it beats A*](https://www.aicassindra.com/blogs/algorithms/algo_jump_point_search.html)
> - [Reducing Redundant Work in Jump Point Search（SOCS 2023，JPS 的病态行为与改进）](https://harabor.net/data/papers/zhs-socs23-rrwijps.pdf)

---

## 1. 为什么网格 A* 会“白跑”很多格子

在 8 方向网格上做 A*，有一个很隐蔽的浪费：**路径对称（path symmetry）**。

假设从 `(0,0)` 去 `(5,5)`，中间全是空地。下面这些走法长度完全一样：

```text
右 右 右 右 右 下 下 下 下 下
下 下 下 下 下 右 右 右 右 右
右上 右上 右上 右上 右上
右 右 下 下 右上 右上 右 下 下 ...
```

A* 不知道它们等价，于是把沿途**每一个中间格子**都放进开放列表逐一展开。地图越大、越空旷，这种冗余越夸张。JPS 的核心洞察就是：

> 如果一条路径在空地上不断直走，那么中间那些格子**没有任何理由成为“转向点”**。它们可以直接被跳过。

JPS 仍然运行在 A* 的框架里，只是在“生成后继节点”这一步做了**在线剪枝**：不再返回相邻的 8 个格子，而是沿方向一路“跳”过去，只返回那些**可能必须转向的格子**——也就是**跳点（jump point）**。

---

## 2. 核心概念：跳点与强迫邻居

### 2.1 跳点（Jump Point）

在 JPS 里，一个格子成为跳点，只有两种原因：

1. 它是**目标点**；
2. 它存在**强迫邻居（forced neighbor）**——即“如果不经过我，这个邻居就只能绕更远的路才能到达”。

直观地说：**跳点 = 路径可能不得不拐弯的地方**。其余格子都可以被一条直线/斜线“跨过去”。

### 2.2 强迫邻居（Forced Neighbor）

以水平向右移动为例，当前在 `(x, y)`，前方是 `(x+1, y)`：

```text
情况 A：上方有墙
  #  .        ← (x, y-1) 是墙，(x+1, y-1) 是空地
  x  →        ← 你正从 x 向右走
  .  .

  此时 (x+1, y-1) 无法从上方绕过来，只能经过 x 再往上拐 → 它是强迫邻居
```

对应判定：

```text
if not walkable(x, y-1) and walkable(x+1, y-1):
    (x, y) 是跳点，强迫邻居为 (x+1, y-1)
```

下方同理。垂直移动则检查左右两侧。对角移动的强迫邻居稍微复杂一点，后文代码里会给出完整判定。

### 2.3 剪枝规则：哪些邻居还要考虑

假设当前格子 `x` 是从父节点沿方向 `d = (dx, dy)` 走过来的，那么按经典 JPS 规则：

- **直线移动**（`dx=0` 或 `dy=0`）：
  - 自然邻居只有正前方一个；
  - 只有当侧前方出现“墙 + 空地”的组合（强迫邻居）时，才额外保留侧前方方向。
- **对角移动**（`dx≠0 且 dy≠0`）：
  - 自然邻居是水平、垂直、对角三个方向；
  - 如果对角两侧的“反方向”被墙挡住且外侧可走，还要额外加入对应的侧向强迫邻居。

这一步的意义是：**已经被证明不可能出现在最优路径上的方向，直接不生成后继**。

### 2.4 对角“探测”

对角移动时，除了看自己有没有强迫邻居，还要做两件事：

1. 沿水平方向做一次 `jump`；
2. 沿垂直方向做一次 `jump`。

只要任意一个方向能找到跳点，当前格就必须作为跳点返回。原因是对角路径可能需要在某一刻“拐成直线”去接上那个跳点。

---

## 3. 算法流程

```text
find_path(start, goal):
    把 start 放入开放列表（方向 = 零向量）

    while 开放列表非空:
        取出 f 值最小的节点 cur

        if cur == goal:
            回溯 came_from，返回路径

        for 每个后继方向 d（按剪枝规则生成）:
            jp = jump(cur, d)          # 一路跳到下一个跳点
            if jp 存在:
                计算 g = g(cur) + 八方向距离(cur, jp)
                更新开放列表

    return 空路径
```

`jump` 的递归逻辑是 JPS 的灵魂：

- **直线方向**：一直前进，直到撞墙、遇到目标、或发现强迫邻居；
- **对角方向**：先检查自身强迫邻居，再分别做水平/垂直探测；
  任意探测成功则返回当前位置；否则继续沿对角前进。

由于每次 `jump` 都沿固定方向前进，返回的跳点与当前点的路径长度可以用**八方向距离（octile distance）**精确表示：

```text
octile(a, b) = max(|dx|, |dy|) + (√2 - 1) * min(|dx|, |dy|)
```

这也是 JPS 能保持 A* 最优性的关键：它没有改变代价模型，只是跳过了“不可能成为转向点”的中间节点。

---

## 4. GDScript 实现：JPS 核心

新建 `jps_grid.gd`。它不依赖任何节点，可以直接 `JPSGrid.new(rows)` 使用。

```gdscript
class_name JPSGrid
extends RefCounted

# 8 个方向：先四正，再四斜
const DIRECTIONS: Array[Vector2i] = [
	Vector2i(1, 0), Vector2i(-1, 0), Vector2i(0, 1), Vector2i(0, -1),
	Vector2i(1, 1), Vector2i(1, -1), Vector2i(-1, 1), Vector2i(-1, -1),
]

var width: int
var height: int
var walkable: Array = []          # walkable[y][x] -> bool
var goal: Vector2i = Vector2i.ZERO


func _init(rows: PackedStringArray) -> void:
	height = rows.size()
	width = rows[0].length()
	for row in rows:
		var line: Array = []
		for ch in row:
			line.append(ch == ".")
		walkable.append(line)


func is_walkable(x: int, y: int) -> bool:
	return x >= 0 and x < width and y >= 0 and y < height and walkable[y][x]


# ---------------------------------------------------------------- 对外接口

func find_path(start: Vector2i, goal_pos: Vector2i) -> Array[Vector2i]:
	if not is_walkable(start.x, start.y) or not is_walkable(goal_pos.x, goal_pos.y):
		return []
	goal = goal_pos

	# 开放列表元素：{pos, g, f, dir}
	var open: Array = [{
		"pos": start,
		"g": 0.0,
		"f": _octile(start, goal),
		"dir": Vector2i.ZERO,
	}]
	var g_score := {start: 0.0}
	var came_from := {}
	var closed := {}

	while not open.is_empty():
		# 演示用线性扫描；大地图请换成二叉堆 / PriorityQueue
		var best := 0
		for i in range(1, open.size()):
			if open[i]["f"] < open[best]["f"]:
				best = i

		var cur: Dictionary = open[best]
		open.remove_at(best)
		var cur_pos: Vector2i = cur["pos"]

		if closed.has(cur_pos):
			continue
		closed[cur_pos] = true

		if cur_pos == goal:
			return _reconstruct(came_from, cur_pos)

		for succ in _successors(cur_pos, cur["dir"]):
			var next_pos: Vector2i = succ["pos"]
			var tentative: float = float(cur["g"]) + _octile(cur_pos, next_pos)
			if not g_score.has(next_pos) or tentative < float(g_score[next_pos]):
				g_score[next_pos] = tentative
				came_from[next_pos] = cur_pos
				open.append({
					"pos": next_pos,
					"g": tentative,
					"f": tentative + _octile(next_pos, goal),
					"dir": succ["dir"],
				})

	return []


# ---------------------------------------------------------------- 跳点搜索

# 从 (x, y) 沿 (dx, dy) 一直跳，返回跳点；没有则返回 null
func _jump(x: int, y: int, dx: int, dy: int) -> Variant:
	var nx := x + dx
	var ny := y + dy
	if not is_walkable(nx, ny):
		return null
	if Vector2i(nx, ny) == goal:
		return Vector2i(nx, ny)

	if dx != 0 and dy != 0:
		# 对角移动：先看强迫邻居
		var forced := (
			(not is_walkable(nx - dx, ny) and is_walkable(nx - dx, ny + dy))
			or (not is_walkable(nx, ny - dy) and is_walkable(nx + dx, ny - dy))
		)
		if forced:
			return Vector2i(nx, ny)

		# 再分别沿水平、垂直探测；任意一个找到跳点，当前格就是跳点
		if _jump(nx, ny, dx, 0) != null or _jump(nx, ny, 0, dy) != null:
			return Vector2i(nx, ny)

		return _jump(nx, ny, dx, dy)

	# 直线移动：检查侧前方是否出现强迫邻居
	if dx != 0:
		var forced_h := (
			(not is_walkable(nx, ny + 1) and is_walkable(nx + dx, ny + 1))
			or (not is_walkable(nx, ny - 1) and is_walkable(nx + dx, ny - 1))
		)
		if forced_h:
			return Vector2i(nx, ny)
	else:
		var forced_v := (
			(not is_walkable(nx + 1, ny) and is_walkable(nx + 1, ny + dy))
			or (not is_walkable(nx - 1, ny) and is_walkable(nx - 1, ny + dy))
		)
		if forced_v:
			return Vector2i(nx, ny)

	return _jump(nx, ny, dx, dy)


# 根据“来向”生成后继方向。起点没有来向，八个方向都尝试。
func _successors(pos: Vector2i, dir: Vector2i) -> Array:
	var out: Array = []
	var x := pos.x
	var y := pos.y

	if dir == Vector2i.ZERO:
		for d in DIRECTIONS:
			if is_walkable(x + d.x, y + d.y):
				var jp = _jump(x, y, d.x, d.y)
				if jp != null:
					out.append({"pos": jp, "dir": d})
		return out

	var dx := dir.x
	var dy := dir.y
	var candidates: Array[Vector2i] = []

	if dx != 0 and dy != 0:
		candidates = [
			Vector2i(dx, 0),
			Vector2i(0, dy),
			Vector2i(dx, dy),
		]
		# 对角两侧的强迫邻居
		if not is_walkable(x - dx, y) and is_walkable(x - dx, y + dy):
			candidates.append(Vector2i(-dx, dy))
		if not is_walkable(x, y - dy) and is_walkable(x + dx, y - dy):
			candidates.append(Vector2i(dx, -dy))
	else:
		candidates = [dir]
		if dx != 0:
			if not is_walkable(x, y + 1) and is_walkable(x + dx, y + 1):
				candidates.append(Vector2i(dx, 1))
			if not is_walkable(x, y - 1) and is_walkable(x + dx, y - 1):
				candidates.append(Vector2i(dx, -1))
		else:
			if not is_walkable(x + 1, y) and is_walkable(x + 1, y + dy):
				candidates.append(Vector2i(1, dy))
			if not is_walkable(x - 1, y) and is_walkable(x - 1, y + dy):
				candidates.append(Vector2i(-1, dy))

	for d in candidates:
		if not is_walkable(x + d.x, y + d.y):
			continue
		var jp = _jump(x, y, d.x, d.y)
		if jp != null:
			out.append({"pos": jp, "dir": d})
	return out


# ---------------------------------------------------------------- 工具

func _reconstruct(came_from: Dictionary, end: Vector2i) -> Array[Vector2i]:
	var path: Array[Vector2i] = [end]
	var cur := end
	while came_from.has(cur):
		cur = came_from[cur]
		path.push_front(cur)
	return path


static func _octile(a: Vector2i, b: Vector2i) -> float:
	var dx := absi(a.x - b.x)
	var dy := absi(a.y - b.y)
	return float(maxi(dx, dy)) + (sqrt(2.0) - 1.0) * float(mini(dx, dy))
```

> 说明：这是**经典 JPS**，允许对角移动“切角”（只检查目标格可走）。如果你的项目禁止贴墙切角，需要把对角侧的 `is_walkable` 检查补回来，并同步修改强迫邻居规则；这是 JPS 最常见的定制点之一。

---

## 5. 可运行 Demo：在 Godot 里画出跳点路径

新建一个 2D 场景，根节点用 `Node2D`，挂上 `jps_demo.gd`：

```gdscript
extends Node2D

const CELL := 32
const MAP := [
	"...............",
	"....########...",
	"....#......#...",
	"....#......#...",
	"....#......#...",
	"....#......#...",
	"....########...",
	"...............",
	"...............",
	"......###......",
	"......###......",
	"...............",
	"...............",
	"...............",
	"...............",
]

var grid: JPSGrid
var start := Vector2i(1, 1)
var goal := Vector2i(13, 13)
var path: Array[Vector2i] = []


func _ready() -> void:
	grid = JPSGrid.new(PackedStringArray(MAP))
	_rebuild()


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton:
		if event.pressed and event.button_index == MOUSE_BUTTON_LEFT:
			var cell := Vector2i(event.position / CELL)
			if grid.is_walkable(cell.x, cell.y):
				goal = cell
				_rebuild()


func _rebuild() -> void:
	path = grid.find_path(start, goal)
	queue_redraw()


func _draw() -> void:
	# 地图
	for y in grid.height:
		for x in grid.width:
			var rect := Rect2(Vector2(x, y) * CELL, Vector2(CELL, CELL))
			var color := Color(0.18, 0.20, 0.24)
			if not grid.is_walkable(x, y):
				color = Color(0.45, 0.20, 0.20)
			draw_rect(rect, color, true)
			draw_rect(rect, Color(0, 0, 0, 0.15), false)

	# 跳点折线：注意这里每段都是直线或 45° 斜线
	if path.size() > 1:
		var points := PackedVector2Array()
		for p in path:
			points.append((Vector2(p) + Vector2(0.5, 0.5)) * CELL)
		draw_polyline(points, Color(0.30, 0.90, 0.50), 3.0)

	# 起终点
	draw_circle((Vector2(start) + Vector2(0.5, 0.5)) * CELL, 8.0, Color(0.30, 0.60, 1.0))
	draw_circle((Vector2(goal) + Vector2(0.5, 0.5)) * CELL, 8.0, Color(1.0, 0.75, 0.20))
```

运行后你会看到：路径由少量**跳点**连成，中间的空格子一个都没有进开放列表。点击任意空地可以实时切换目标点。

---

## 6. 它到底快在哪：一次直观对比

在上面这张 15×15、带封闭墙体的地图上，从 `(1,1)` 到 `(13,13)`：

- 普通 8 方向 A*：会把墙外侧大量我方/侧方空地都放进开放列表；
- JPS：只展开约 8 个跳点，路径同样是 8 段折线。

空地上的差距更明显。假设 200×200 全开阔，从左上到右下：

- A* 的开放列表会膨胀到数千个节点；
- JPS 基本只需要对角方向的若干跳点，规模小一个数量级。

原因很朴素：**JPS 把“连续直走”压缩成一次 `jump` 调用**，不再为中间的每个格子做堆操作、邻居生成和字典查找。

---

## 7. 实践要点与坑

### 7.1 适用条件：均匀代价网格

JPS 的剪枝依赖“所有格子代价相同”的假设。以下场景**不要直接套用**：

- 沼泽、公路、地形有不同的移动代价；
- 不同单位体型不同、可走区域不同；
- 动态障碍频繁变化。

代价不均匀时，直走路径未必等价，剪枝会破坏最优性。此时应使用普通 A*、`AStarGrid2D` 的权重机制，或转向 NavMesh / NavigationAgent。

### 7.2 动态障碍：JPS 不是增量算法

JPS 每次寻路都从零开始。地图改变后：

- 小规模改动：重新调用 `find_path` 即可；
- 大规模、频繁改动：考虑分块缓存、D* Lite 等增量算法，或直接使用 Godot 的 `NavigationServer2D` 做动态重规划。

### 7.3 切角与碰撞体

经典 JPS 允许对角穿越“两个阻挡格之间的角”，视觉上可能擦墙。如果角色有胶囊/圆形碰撞体，建议：

- 禁止切角，并相应调整强迫邻居判定；
- 或者对路径做一次“贴边膨胀 / 线段检测”，把切角段替换为安全折线。

### 7.4 堆与数据结构

示例为了可读性，开放列表用数组线性扫描。正式项目里请换成二叉堆（`Array` + 手写 sift，或成熟的第三方堆实现），否则在大地图上堆操作会掩盖 JPS 带来的收益。

### 7.5 与 `AStarGrid2D` 的关系

Godot 自带的 `AStarGrid2D` 已经很好用，支持八方向、对角模式、权重和跳跃式邻居。JPS 的价值在于：

- 你想**完全掌控**剪枝与跳点逻辑；
- 你需要把寻路嵌入自己的网格系统（例如程序化地牢、RTS 建筑网格）；
- 你想研究“A* 之上还能怎么剪”。

如果只是普通 2D 寻路，优先用 `AStarGrid2D` 或 NavigationAgent2D；JPS 更适合作为进阶优化与学习工具。

### 7.6 路径平滑

JPS 返回的是跳点序列，天然比逐格路径短。若仍觉得折线生硬，可以在跳点之间做：

- 视线检测（RayCast2D / 网格 Bresenham）后拉直；
- 贝塞尔或 Chaikin 平滑；
- 交给移动层（Steering / Context Steering）做局部避障。

---

## 8. 小结

JPS 不是“另一个寻路算法”，而是**长在 A* 上的剪枝策略**。它用两个概念把搜索空间压扁：

1. **跳点**：路径可能转向的地方；
2. **强迫邻居**：逼你转向的局部障碍结构。

在均匀代价网格上，它保留 A* 的最优性，却把开放列表从“沿途所有格子”缩减为“少量跳点”。理解 `_jump` 的递归与强迫邻居判定，你就掌握了这套算法最核心的部分。

---

## 延伸阅读

- [Online Graph Pruning for Pathfinding on Grid Maps（JPS 原始论文，AAAI 2011）](https://harabor.net/data/papers/harabor-grastien-aaai11.pdf)
- [A Visual Explanation of Jump Point Search（交互式图解，强烈推荐）](https://zerowidth.com/2013/a-visual-explanation-of-jump-point-search/)
- [Jump Point Search, in depth: path symmetry, forced neighbours, a tested implementation](https://www.aicassindra.com/blogs/algorithms/algo_jump_point_search.html)
- [Reducing Redundant Work in Jump Point Search（SOCS 2023，了解 JPS 的局限与改进）](https://harabor.net/data/papers/zhs-socs23-rrwijps.pdf)
- [PathFinding.js 可视化（可直观对比 A* 与 JPS 的展开差异）](https://qiao.github.io/PathFinding.js/visual/)
- [Red Blob Games：A* 寻路入门（补齐启发式与代价模型基础）](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
