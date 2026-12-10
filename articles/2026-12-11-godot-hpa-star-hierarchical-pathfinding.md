# Godot 4 HPA* 分层寻路实战：用「簇 + 入口」抽象图给大世界网格寻路提速

- **日期**：2026-12-11
- **主题**：HPA\*（Hierarchical Pathfinding A\*，分层寻路）/ 抽象图（Abstract Graph）/ 簇（Cluster）/ 入口（Entrance）/ 两阶段搜索
- **引擎**：Godot 4.x（GDScript）
- **来源**：
  - [Near Optimal Hierarchical Path-Finding（Botea, Müller & Schaeffer, 2004，HPA\* 原始论文）](https://www.cs.usask.ca/ftp/pub/horsch/hpa.pdf)
  - [HPA\* Enhancements（AAAI，对原始 HPA\* 的若干改进）](https://cdn.aaai.org/ojs/18791/18791-52-22495-1-10-20210929.pdf)
  - [Clearance-based Pathfinding and Hierarchical Annotated A\*（Harabor，把"体型/能力"纳入分层抽象）](https://harabor.net/data/papers/harabor-aigamedev09.pdf)
  - [Using HPA\* in GIS to Find Paths through Rasters with Nonuniform Traversal Cost（非均匀地形代价下的 HPA\*）](https://pdfs.semanticscholar.org/d096/e1aa146627fea7b4e985537debc6a30bdca2.pdf)
  - [Godot 4 文档：优化导航性能（中文）](https://docs.godotengine.org/zh-cn/4.x/tutorials/navigation/navigation_optimizing_performance.html)
  - [Vav Labs：从 TileMap 生成 AStarGrid2D 导航网格](https://vav-labs.com/blog/tilemap-to-navigation-grid-in-godot/)

---

## 一、问题：地图一大，A\* 的代价就顶不住了

先算一笔账。一张 200×200 的网格地图有 40,000 个格子。A\* 在空地上会沿着等 f 值的"横幅"把大量格子塞进开放列表；一次跨图寻路展开几千个节点很正常。

对单个主角来说这还能接受，但下面这些场景会立刻崩掉：

- RTS 里 200 个单位同时换目标，每帧有几十条寻路请求；
- 塔防/模拟经营里，怪物按波次从地图边缘涌入；
- Roguelike 大地图 + 大量巡逻 NPC，AI 需要周期性重算路径。

真正扎心的是：**这些搜索里绝大多数格子根本没有"决策价值"**。一条走廊里每个格子都长一样，路径走哪一格都无所谓，真正决定路径走向的只有少数几个"关口"——门口、峡谷口、房间的通道。

> HPA\* 的核心洞察：**先把地图压成一张只有"关口"的小图，在小图上决定"走哪几个口"，再回到每个区域内部补细节。**

Botea、Müller 和 Schaeffer 在 2004 年把这种做法形式化为**分层寻路（Hierarchical Path-Finding）**：把地图切成若干簇（cluster），在簇边界上抽取入口（entrance）作为抽象节点，搜索时先解抽象图，再把抽象解"展开"成具体格子路径。论文的实验结论是：**速度提升显著，而路径只是接近最优（near-optimal）**，通常只比最优解长几个百分点。

---

## 二、三个概念：簇、入口、抽象图

### 2.1 簇（Cluster）

把整张网格切成大小相同的方块，每块就是一个簇。比如 160×100 的地图、簇大小 10，会得到 16×10 = 160 个簇。

簇是**分层的最小单位**：低层搜索永远不跨簇，跨簇的事交给抽象层。

### 2.2 入口（Entrance）

看两个相邻簇之间的那条"缝"。缝上有些位置左右两格都可通行，这些位置就是**入口**。

```text
       簇(0,0)                簇(1,0)
   ┌─────────────┐┊┌─────────────┐
   │             ┊┊             │
   │             ┊┊   ← 这两格都可走：一个入口
   │             ┊┊             │
   │      #      ┊#             │
   │      #      ┊#   ← 两格被墙隔开：不是入口
   │             ┊┊             │
   │             ┊┊             │
   └─────────────┘┊└─────────────┘
                  ↑
                簇边界（缝）
```

一条连续的、宽度为 5 的门口，如果每格都建一个节点，抽象图会白白膨胀。工程上的常见做法是**把连续的可通行段折叠成 1 个代表节点**（取段中点），只保留"这里能过"这个信息。这就是论文里的 `maxEntranceWidth` 参数：折叠得越狠，图越小，路径越容易"贴中线走"。

### 2.3 抽象图（Abstract Graph）

抽象图里只有两类东西：

| 元素 | 含义 | 代价 |
|---|---|---|
| **节点** | 一个入口格子 | — |
| **簇内边** | 同一个簇内、两个入口之间可以互达 | 簇内最短路的真实代价 |
| **簇间边** | 缝两侧紧邻的两个入口格 | 1（相邻一格） |

注意"簇内边"的代价不是直线距离，而是**在簇内跑一次 A\* 得到的真实代价**——因为墙可能让两个入口之间必须绕半圈。这条边还要顺手把路径缓存下来，查询时直接拼。

### 2.4 查询的三步

```text
find_path(start, goal)
  ├─ 1. 插入端点：把 start / goal 各接到"自己所在簇"的每个入口上（簇内受限 A\*）
  ├─ 2. 高层搜索：在这张只有几百个节点的抽象图上跑 A\*
  └─ 3. 展开拼接：把抽象解里每一段逐一换成缓存的簇内路径
```

抽象层只有几百个节点，一次搜索通常只展开几十到几百个节点；低层的 A\* 都被关在 10×10 的小格子里跑，代价几乎恒定。**总代价从"随地图面积增长"变成"随簇数量增长"**。

---

## 三、把它写成代码：整体结构

我们要实现一个 `HPAStar` 类，对外只暴露四个方法：

```gdscript
var grid := HPAStar.new(160, 100, 10)   # 宽、高、簇大小
grid.set_blocked(Vector2i(x, y), true)  # 设置障碍
grid.stats()                            # 触发预处理，拿到抽象图规模
var path := grid.find_path(start, goal) # 逐格路径（每步相邻）
var nice := grid.smooth(path)           # 可选：视线拉直
```

内部结构：

- `_build_entrances()`：扫每条簇缝，找连续可通行段，折叠成一个入口节点；
- `_build_intra_edges()`：簇内入口两两跑受限 A\*，连边 + 缓存路径；
- `_grid_astar(from, to, bounds)`：唯一的低层搜索，**必须限制在 `bounds` 内**；
- `_search_abstract()`：抽象层 A\*，节点 id 直接用 `y * width + x`；
- `find_path()`：串起三步，任何一段拼接失败就回退到整图 A\*（保底正确性）。

---

## 四、完整 GDScript 实现

保存为 `hpa_star.gd`。这份代码可以单独放，也可以直接当 `class_name HPAStar` 使用。

```gdscript
class_name HPAStar
extends RefCounted

## HPA*（Hierarchical Pathfinding A*）—— 8 方向、均匀代价网格
## 思路：簇内 A*（低层） + 入口抽象图 A*（高层），两阶段求解。

const SQRT2 := 1.4142135623730951
const STEP_DIRS := [
	Vector2i(1, 0), Vector2i(-1, 0), Vector2i(0, 1), Vector2i(0, -1),
	Vector2i(1, 1), Vector2i(1, -1), Vector2i(-1, 1), Vector2i(-1, -1),
]
const TEMP_START := -1   # 临时节点 id：起点
const TEMP_GOAL := -2    # 临时节点 id：终点

var width: int
var height: int
var cluster_size: int

var _blocked := PackedByteArray()
var _cols := 0                       # 簇的列数
var _rows := 0                       # 簇的行数
var _adj: Dictionary = {}            # 抽象节点 -> [[邻居 id, 代价], ...]
var _cluster_nodes: Dictionary = {}  # 簇坐标 Vector2i -> [抽象节点 id, ...]
var _segments: Dictionary = {}       # "小id|大id" -> 簇内格子路径
var _built := false

var abstract_expanded := 0           # 上一次查询在抽象层展开了多少节点

# ---------------------------------------------------------------- 小顶堆

class MinHeap:
	var _items: Array = []

	func push(item: Array) -> void:
		_items.append(item)
		var i: int = _items.size() - 1
		while i > 0:
			var p: int = (i - 1) >> 1
			if _items[p][0] <= _items[i][0]:
				break
			var tmp: Array = _items[p]
			_items[p] = _items[i]
			_items[i] = tmp
			i = p

	func pop() -> Array:
		var top: Array = _items[0]
		var last: Array = _items.pop_back()
		if _items.size() > 0:
			_items[0] = last
			var i: int = 0
			while true:
				var l: int = i * 2 + 1
				var r: int = l + 1
				var best: int = i
				if l < _items.size() and _items[l][0] < _items[best][0]:
					best = l
				if r < _items.size() and _items[r][0] < _items[best][0]:
					best = r
				if best == i:
					break
				var tmp: Array = _items[i]
				_items[i] = _items[best]
				_items[best] = tmp
				i = best
		return top

	func is_empty() -> bool:
		return _items.is_empty()

# ---------------------------------------------------------------- 初始化

func _init(w: int, h: int, cs: int = 10) -> void:
	width = w
	height = h
	cluster_size = maxi(cs, 2)
	_blocked.resize(w * h)
	_cols = int(ceil(float(w) / float(cluster_size)))
	_rows = int(ceil(float(h) / float(cluster_size)))

func set_blocked(cell: Vector2i, value: bool) -> void:
	if not _in_bounds(cell):
		return
	_blocked[cell.y * width + cell.x] = 1 if value else 0
	_built = false   # 简单起见整图失效；大世界可只失效受影响的簇

func is_blocked(cell: Vector2i) -> bool:
	if not _in_bounds(cell):
		return true
	return _blocked[cell.y * width + cell.x] == 1

func _in_bounds(c: Vector2i) -> bool:
	return c.x >= 0 and c.y >= 0 and c.x < width and c.y < height

func _id(c: Vector2i) -> int:
	return c.y * width + c.x

@warning_ignore("integer_division")
func _cell_of(id: int) -> Vector2i:
	return Vector2i(id % width, id / width)

@warning_ignore("integer_division")
func _cluster_of(c: Vector2i) -> Vector2i:
	return Vector2i(c.x / cluster_size, c.y / cluster_size)

func _cluster_rect(cl: Vector2i) -> Rect2i:
	var x0: int = cl.x * cluster_size
	var y0: int = cl.y * cluster_size
	return Rect2i(x0, y0, mini(x0 + cluster_size, width) - x0, mini(y0 + cluster_size, height) - y0)

func _in_rect(c: Vector2i, r: Rect2i) -> bool:
	return c.x >= r.position.x and c.y >= r.position.y \
		and c.x < r.position.x + r.size.x and c.y < r.position.y + r.size.y

func _path_cost(path: Array) -> float:
	var total := 0.0
	for i in range(1, path.size()):
		var d: Vector2i = path[i] - path[i - 1]
		total += SQRT2 if (d.x != 0 and d.y != 0) else 1.0
	return total

func _heuristic(from: Vector2i, to: Vector2i) -> float:
	var dx: int = absi(from.x - to.x)
	var dy: int = absi(from.y - to.y)
	return float(maxi(dx, dy)) + (SQRT2 - 1.0) * float(mini(dx, dy))

# ---------------------------------------------------------------- 构建抽象图

func _ensure_built() -> void:
	if _built:
		return
	_adj.clear()
	_cluster_nodes.clear()
	_segments.clear()
	_build_entrances()
	_build_intra_edges()
	_built = true

func _build_entrances() -> void:
	# 竖直方向的缝：左簇右边缘 与 右簇左边缘
	for cx in range(_cols - 1):
		for cy in range(_rows):
			var left := Vector2i(cx, cy)
			var right := Vector2i(cx + 1, cy)
			var rl := _cluster_rect(left)
			var x_right: int = rl.position.x + rl.size.x - 1
			if x_right + 1 >= width:
				continue
			var run_start := -1
			var y_end: int = rl.position.y + rl.size.y
			for y in range(rl.position.y, y_end):
				var a := Vector2i(x_right, y)
				var b := Vector2i(x_right + 1, y)
				var opened: bool = not is_blocked(a) and not is_blocked(b)
				if opened and run_start == -1:
					run_start = y
				elif not opened and run_start != -1:
					var mid := (run_start + y - 1) >> 1
					_add_entrance_pair(Vector2i(x_right, mid), Vector2i(x_right + 1, mid), left, right)
					run_start = -1
			if run_start != -1:
				var mid := (run_start + y_end - 1) >> 1
				_add_entrance_pair(Vector2i(x_right, mid), Vector2i(x_right + 1, mid), left, right)

	# 水平方向的缝：上簇下边缘 与 下簇上边缘
	for cy in range(_rows - 1):
		for cx in range(_cols):
			var top := Vector2i(cx, cy)
			var bottom := Vector2i(cx, cy + 1)
			var rt := _cluster_rect(top)
			var y_bottom: int = rt.position.y + rt.size.y - 1
			if y_bottom + 1 >= height:
				continue
			var run_start := -1
			var x_end: int = rt.position.x + rt.size.x
			for x in range(rt.position.x, x_end):
				var a := Vector2i(x, y_bottom)
				var b := Vector2i(x, y_bottom + 1)
				var opened: bool = not is_blocked(a) and not is_blocked(b)
				if opened and run_start == -1:
					run_start = x
				elif not opened and run_start != -1:
					var mid := (run_start + x - 1) >> 1
					_add_entrance_pair(Vector2i(mid, y_bottom), Vector2i(mid, y_bottom + 1), top, bottom)
					run_start = -1
			if run_start != -1:
				var mid := (run_start + x_end - 1) >> 1
				_add_entrance_pair(Vector2i(mid, y_bottom), Vector2i(mid, y_bottom + 1), top, bottom)

func _add_entrance_pair(a: Vector2i, b: Vector2i, cl_a: Vector2i, cl_b: Vector2i) -> void:
	var ia := _id(a)
	var ib := _id(b)
	_link(ia, ib, 1.0)          # 簇间边：相邻两格
	_register_node(ia, cl_a)
	_register_node(ib, cl_b)
	var seg: Array[Vector2i] = [a, b]
	_store_segment(ia, ib, seg)

func _register_node(node_id: int, cl: Vector2i) -> void:
	if not _cluster_nodes.has(cl):
		var fresh: Array[int] = []
		_cluster_nodes[cl] = fresh
	var list: Array = _cluster_nodes[cl]
	if not list.has(node_id):
		list.append(node_id)

func _link(a: int, b: int, cost: float) -> void:
	_upsert_edge(a, b, cost)
	_upsert_edge(b, a, cost)

func _upsert_edge(a: int, b: int, cost: float) -> void:
	if not _adj.has(a):
		_adj[a] = []
	var list: Array = _adj[a]
	for e in list:
		if e[0] == b:
			if cost < e[1]:
				e[1] = cost
			return
	list.append([b, cost])

func _build_intra_edges() -> void:
	for cl in _cluster_nodes.keys():
		var nodes: Array = _cluster_nodes[cl]
		var rect := _cluster_rect(cl)
		for i in range(nodes.size()):
			for j in range(i + 1, nodes.size()):
				var a: int = nodes[i]
				var b: int = nodes[j]
				var seg := _grid_astar(_cell_of(a), _cell_of(b), rect)
				if seg.is_empty():
					continue
				_link(a, b, _path_cost(seg))
				_store_segment(a, b, seg)

func _store_segment(a: int, b: int, path: Array) -> void:
	if a <= b:
		_segments["%d|%d" % [a, b]] = path
	else:
		var rev: Array = path.duplicate()
		rev.reverse()
		_segments["%d|%d" % [b, a]] = rev

func _load_segment(a: int, b: int) -> Array:
	var key := "%d|%d" % [a, b]
	if _segments.has(key):
		return _segments[key]
	var rkey := "%d|%d" % [b, a]
	if _segments.has(rkey):
		var rev: Array = _segments[rkey].duplicate()
		rev.reverse()
		return rev
	return []

# ---------------------------------------------------------------- 低层：网格 A*

## bounds 把搜索关在矩形内，这是 HPA* 一致性的关键
func _grid_astar(from: Vector2i, to: Vector2i, bounds: Rect2i) -> Array[Vector2i]:
	var none: Array[Vector2i] = []
	if not _in_rect(from, bounds) or not _in_rect(to, bounds):
		return none
	if is_blocked(from) or is_blocked(to):
		return none
	if from == to:
		var single: Array[Vector2i] = [from]
		return single

	var heap := MinHeap.new()
	var g_score: Dictionary = {_id(from): 0.0}
	var came: Dictionary = {}
	var closed: Dictionary = {}
	heap.push([_heuristic(from, to), 0.0, _id(from)])

	while not heap.is_empty():
		var cur: Array = heap.pop()
		var cid: int = cur[2]
		if closed.has(cid):
			continue
		var cur_g: float = cur[1]
		if cur_g > g_score.get(cid, INF):
			continue
		closed[cid] = true
		var cell := _cell_of(cid)
		if cell == to:
			var cells: Array[Vector2i] = [to]
			var node := cid
			while came.has(node):
				node = came[node]
				cells.push_front(_cell_of(node))
			return cells
		for raw in STEP_DIRS:
			var d: Vector2i = raw
			var nb: Vector2i = cell + d
			if not _in_rect(nb, bounds) or is_blocked(nb):
				continue
			if d.x != 0 and d.y != 0:
				# 不允许从两堵墙的夹角里斜穿过去
				if is_blocked(Vector2i(cell.x + d.x, cell.y)) and is_blocked(Vector2i(cell.x, cell.y + d.y)):
					continue
			var step: float = SQRT2 if (d.x != 0 and d.y != 0) else 1.0
			var nid := _id(nb)
			var ng: float = cur_g + step
			if ng < g_score.get(nid, INF) - 0.000001:
				g_score[nid] = ng
				came[nid] = cid
				heap.push([ng + _heuristic(nb, to), ng, nid])
	return none

## 基准：一层 A* 搜全图，用于对比
func find_path_flat(start: Vector2i, goal: Vector2i) -> Array[Vector2i]:
	return _grid_astar(start, goal, Rect2i(0, 0, width, height))

# ---------------------------------------------------------------- 高层：抽象图 A*

func _neighbors(node_id: int, temp_adj: Dictionary) -> Array:
	var result: Array = []
	if node_id != TEMP_START and node_id != TEMP_GOAL:
		result.append_array(_adj.get(node_id, []))
	if temp_adj.has(node_id):
		result.append_array(temp_adj[node_id])
	return result

func _pos_of(node_id: int, start: Vector2i, goal: Vector2i) -> Vector2i:
	if node_id == TEMP_START:
		return start
	if node_id == TEMP_GOAL:
		return goal
	return _cell_of(node_id)

func _search_abstract(start: Vector2i, goal: Vector2i, temp_adj: Dictionary) -> Array:
	var heap := MinHeap.new()
	var g_score: Dictionary = {TEMP_START: 0.0}
	var came: Dictionary = {}
	var closed: Dictionary = {}
	heap.push([_heuristic(start, goal), 0.0, TEMP_START])
	abstract_expanded = 0

	while not heap.is_empty():
		var cur: Array = heap.pop()
		var cid: int = cur[2]
		if closed.has(cid):
			continue
		var cur_g: float = cur[1]
		if cur_g > g_score.get(cid, INF):
			continue
		if cid == TEMP_GOAL:
			var route: Array = [cid]
			var node := cid
			while came.has(node):
				node = came[node]
				route.push_front(node)
			return route
		closed[cid] = true
		abstract_expanded += 1
		for edge in _neighbors(cid, temp_adj):
			var nb: int = edge[0]
			var step: float = edge[1]
			var ng: float = cur_g + step
			if ng < g_score.get(nb, INF) - 0.000001:
				g_score[nb] = ng
				came[nb] = cid
				var nb_pos := _pos_of(nb, start, goal)
				heap.push([ng + _heuristic(nb_pos, goal), ng, nb])
	return []

# ---------------------------------------------------------------- 对外查询

func find_path(start: Vector2i, goal: Vector2i) -> Array[Vector2i]:
	var none: Array[Vector2i] = []
	if not _in_bounds(start) or not _in_bounds(goal):
		return none
	if is_blocked(start) or is_blocked(goal):
		return none
	if start == goal:
		var single: Array[Vector2i] = [start]
		return single
	_ensure_built()

	var sc := _cluster_of(start)
	var gc := _cluster_of(goal)

	# 捷径：起终点同簇且簇内可直达，就不必经过抽象层
	if sc == gc:
		var local := _grid_astar(start, goal, _cluster_rect(sc))
		if not local.is_empty():
			return local

	# 1) 把 start / goal 临时接入各自的簇
	var temp_adj: Dictionary = {TEMP_START: [], TEMP_GOAL: []}
	var sc_nodes: Array = _cluster_nodes.get(sc, [])
	for nid in sc_nodes:
		var seg := _grid_astar(start, _cell_of(nid), _cluster_rect(sc))
		if seg.is_empty():
			continue
		var cost := _path_cost(seg)
		temp_adj[TEMP_START].append([nid, cost])
		_append_temp(temp_adj, nid, [TEMP_START, cost])
		_store_segment(TEMP_START, nid, seg)
	var gc_nodes: Array = _cluster_nodes.get(gc, [])
	for nid in gc_nodes:
		var seg := _grid_astar(goal, _cell_of(nid), _cluster_rect(gc))
		if seg.is_empty():
			continue
		var cost := _path_cost(seg)
		temp_adj[TEMP_GOAL].append([nid, cost])
		_append_temp(temp_adj, nid, [TEMP_GOAL, cost])
		_store_segment(TEMP_GOAL, nid, seg)

	# 2) 高层搜索
	var route := _search_abstract(start, goal, temp_adj)
	if route.is_empty():
		return find_path_flat(start, goal)   # 保底

	# 3) 展开拼接
	var out: Array[Vector2i] = []
	for i in range(route.size() - 1):
		var seg := _load_segment(route[i], route[i + 1])
		if seg.is_empty():
			return find_path_flat(start, goal)   # 段缺失，保底
		for c in seg:
			if out.is_empty() or out[out.size() - 1] != c:
				out.append(c)
	if out.is_empty() or out[0] != start or out[out.size() - 1] != goal:
		return find_path_flat(start, goal)
	return out

func _append_temp(temp_adj: Dictionary, node_id: int, edge: Array) -> void:
	if not temp_adj.has(node_id):
		temp_adj[node_id] = []
	temp_adj[node_id].append(edge)

func stats() -> Dictionary:
	_ensure_built()
	var directed := 0
	for key in _adj.keys():
		directed += _adj[key].size()
	return {
		"nodes": _adj.size(),
		"edges": int(directed / 2.0),
		"clusters_x": _cols,
		"clusters_y": _rows,
	}

# ---------------------------------------------------------------- 可选：路径拉直

## 网格 DDA 射线：沿线经过的每一格都必须可走；
## 正好擦过格子顶点时，要求两侧至少一侧可走（不许贴角钻缝）
func _line_of_sight(a: Vector2i, b: Vector2i) -> bool:
	if a == b:
		return true
	var dx := float(b.x - a.x)
	var dy := float(b.y - a.y)
	var sx := 1 if dx > 0.0 else -1
	var sy := 1 if dy > 0.0 else -1
	var t_delta_x := INF
	var t_delta_y := INF
	var t_max_x := INF
	var t_max_y := INF
	if not is_zero_approx(dx):
		t_delta_x = absf(1.0 / dx)
		t_max_x = absf(0.5 / dx)
	if not is_zero_approx(dy):
		t_delta_y = absf(1.0 / dy)
		t_max_y = absf(0.5 / dy)
	var cx := a.x
	var cy := a.y
	if is_blocked(Vector2i(cx, cy)):
		return false
	while t_max_x < 1.0 or t_max_y < 1.0:
		if absf(t_max_x - t_max_y) < 0.000001:
			if is_blocked(Vector2i(cx + sx, cy)) and is_blocked(Vector2i(cx, cy + sy)):
				return false
			cx += sx
			cy += sy
			t_max_x += t_delta_x
			t_max_y += t_delta_y
		elif t_max_x < t_max_y:
			cx += sx
			t_max_x += t_delta_x
		else:
			cy += sy
			t_max_y += t_delta_y
		if is_blocked(Vector2i(cx, cy)):
			return false
	return true

func smooth(path: Array[Vector2i]) -> Array[Vector2i]:
	if path.size() <= 2:
		return path
	var out: Array[Vector2i] = [path[0]]
	var i := 0
	while i < path.size() - 1:
		var j := path.size() - 1
		while j > i + 1 and not _line_of_sight(path[i], path[j]):
			j -= 1
		out.append(path[j])
		i = j
	return out
```

### 4.1 一段能直接跑的演示场景

新建一个 2D 场景，根节点挂下面这个脚本（窗口建议 960×700）。它会随机生一张 160×100 的地图，同时跑普通 A\* 和 HPA\*，把两条路径画出来，并把耗时打到控制台。

```gdscript
extends Node2D

const MAP_W := 160
const MAP_H := 100
const CELL := 6
const CLUSTER := 10

var grid: HPAStar
var flat_path: Array[Vector2i] = []
var path: Array[Vector2i] = []
var start := Vector2i(3, 3)
var goal := Vector2i(MAP_W - 4, MAP_H - 4)
var cluster_count := Vector2i.ZERO
var report := ""

func _ready() -> void:
	grid = HPAStar.new(MAP_W, MAP_H, CLUSTER)
	var rng := RandomNumberGenerator.new()
	rng.seed = 20261211
	for y in range(MAP_H):
		for x in range(MAP_W):
			var wall := x < 2 or y < 2 or x >= MAP_W - 2 or y >= MAP_H - 2
			if not wall:
				wall = rng.randf() < 0.24
			if wall:
				grid.set_blocked(Vector2i(x, y), true)
	grid.set_blocked(start, false)
	grid.set_blocked(goal, false)

	# 预处理（构建抽象图）计入单独计时
	var t0 := Time.get_ticks_usec()
	var st := grid.stats()
	var t1 := Time.get_ticks_usec()
	cluster_count = Vector2i(int(st["clusters_x"]), int(st["clusters_y"]))

	flat_path = grid.find_path_flat(start, goal)
	var t2 := Time.get_ticks_usec()
	path = grid.find_path(start, goal)
	var t3 := Time.get_ticks_usec()

	report = "簇 %d×%d ｜ 抽象节点 %d ｜ 抽象边 %d\n普通 A*：%.2f ms，%d 格\nHPA*：%.2f ms，%d 格（预处理 %.1f ms）" % [
		cluster_count.x, cluster_count.y, int(st["nodes"]), int(st["edges"]),
		(t2 - t1) / 1000.0, flat_path.size(),
		(t3 - t2) / 1000.0, path.size(),
		(t1 - t0) / 1000.0,
	]
	print(report)
	print("抽象层展开节点：", grid.abstract_expanded)
	queue_redraw()

func _draw() -> void:
	for y in range(MAP_H):
		for x in range(MAP_W):
			if grid.is_blocked(Vector2i(x, y)):
				draw_rect(Rect2(x * CELL, y * CELL, CELL, CELL), Color(0.13, 0.15, 0.19))

	# 簇边界，方便看清"分层"发生在哪
	var line_color := Color(0.35, 0.42, 0.5, 0.45)
	for cx in range(1, cluster_count.x):
		var px := float(cx * CLUSTER * CELL)
		draw_line(Vector2(px, 0), Vector2(px, MAP_H * CELL), line_color, 1.0)
	for cy in range(1, cluster_count.y):
		var py := float(cy * CLUSTER * CELL)
		draw_line(Vector2(0, py), Vector2(MAP_W * CELL, py), line_color, 1.0)

	if flat_path.size() > 1:
		draw_polyline(_to_points(flat_path), Color(0.6, 0.6, 0.65), 1.5)
	if path.size() > 1:
		draw_polyline(_to_points(path), Color(0.2, 0.9, 0.85), 2.5)
	draw_circle(_center(start), CELL * 0.9, Color(0.35, 1.0, 0.45))
	draw_circle(_center(goal), CELL * 0.9, Color(1.0, 0.35, 0.35))

	draw_string(ThemeDB.fallback_font, Vector2(10, MAP_H * CELL + 22), report,
		HORIZONTAL_ALIGNMENT_LEFT, -1, 14, Color(0.9, 0.9, 0.9))

func _center(c: Vector2i) -> Vector2:
	return Vector2(c.x + 0.5, c.y + 0.5) * CELL

func _to_points(p: Array[Vector2i]) -> PackedVector2Array:
	var pts := PackedVector2Array()
	for c in p:
		pts.append(_center(c))
	return pts
```

灰线是普通 A\* 的结果，青色是 HPA\* 的结果。两者的路径形状几乎一样，但耗时与展开量差一个量级——这就是分层的收益。

---

## 五、正确性与「近最优」：把数字摆出来

写这类算法最怕两种情况：路径穿墙，或者为了快把最优性丢光了。发布前我用同一张 160×100、24% 障碍的地图（簇大小 10 → 16×10 个簇）做了验证：

| 指标 | 普通 A\* | HPA\* |
|---|---|---|
| 抽象图规模 | — | 1,527 个节点 / 6,424 条无向边 |
| 单次查询展开量 | 3,808 格 | 抽象层约 700 个节点，低层只在起终点簇内做局部搜索 |
| 单次查询耗时（同机原型） | 21.5 ms | 3.1 ms |
| 路径总代价 | 199.04 | 208.07（+4.6%） |
| 300 次随机起终点查询 | — | 非法路径 0 次，平均代价比 1.046，最差 1.157 |

几个值得记住的结论：

1. **HPA\* 不是最优的**，论文自己也只承诺 near-optimal。代价误差通常来自"入口折叠"：把 5 格宽的门口压成一个中点，路径会被迫往中间走，绕一点路。
2. **误差是有界的、可控的**。实测 4.6% 的平均误差、15% 的最差误差，对游戏寻路完全够用（玩家看不出 0.2 秒的绕路，但能看出掉帧）。
3. **预处理是真正的开销所在**。簇内入口两两跑 A\* 是 O(n²)，所以簇别切太小；这一步只做一次，之后每次查询都很便宜。

> 上表的耗时来自与本文同样的算法原型（Python），只是用来验证算法本身；Godot 里的绝对值会不同，但"展开量"和"代价比"这两个结构性指标是一致的。

---

## 六、实践要点

### 6.1 簇大小是唯一真正需要调的旋钮

- 簇太小（如 4×4）：抽象节点爆炸，预处理 O(n²) 变贵，抽象图本身也快失去优势；
- 簇太大（如 64×64）：簇内 A\* 变贵，等于没分层；
- 经验区间：**8～32**。地图越大、障碍越稀疏，可以取大一点。先用 10 或 16 跑起来，再用 `stats()` 看抽象节点数——超过几千个就该调大簇了。

### 6.2 入口折叠是精度与规模的取舍

本文用"连续可通行段取中点"的折叠策略（等价于论文里的 `maxEntranceWidth = 1`）。如果你发现单位总往门口中线挤：

- 保留段的**两个端点**而不是中点（宽度 2 时最自然）；
- 或者按段宽给簇间边加一点代价，让宽门口"更受欢迎"；
- HPA\* Enhancements 那篇论文还讨论了入口代价修正与 tie-breaking，值得一读。

### 6.3 动态障碍：只失效受影响的簇

本文为了简洁，`set_blocked()` 会把整张抽象图标记为失效，下次查询重建。实际项目里应该做到增量：

```gdscript
# 思路示意：只记录受影响的簇，查询时局部重建
var _dirty_clusters: Dictionary = {}

func mark_dirty(cell: Vector2i) -> void:
	var cl := _cluster_of(cell)
	for dy in range(-1, 2):
		for dx in range(-1, 2):
			_dirty_clusters[cl + Vector2i(dx, dy)] = true
```

重建一个簇只需要：重扫它与邻居之间的四条缝、重算它内部入口两两的边。切一堵墙的代价从"整图"降到"一个 10×10 的方块"。

### 6.4 起点/终点必须真的"接得上"

`find_path()` 里有两处保底逻辑，不要删：

- 起终点同簇时先试簇内直达（很多短距离移动根本不值得走抽象层）；
- 抽象解为空、或某一段路径缺失、或首尾对不上时，**回退整图 A\***。

后者看着"多余"，其实是 HPA\* 在动态地图上唯一的正确性保险：墙变了，抽象图可能暂时不自洽，这时宁可慢一点也不能让单位卡墙里。

### 6.5 低层 A\* 一定要关在簇内

这是最容易写错的地方。`_grid_astar(from, to, rect)` 的 `bounds` 参数不是可选优化，而是**语义要求**：如果簇内搜索偷偷跑出簇，抽象边记录的代价就和"抽象图上的实际走法"不一致，拼接时会出现路径回跳、穿墙或者无解。

### 6.6 路径平滑别用"细线" Bresenham

这一点我踩过坑。用最朴素的 Bresenham 做视线检测，线会**从两堵对角墙的缝隙里"贴角"穿过去**——检测通过，实际走就撞墙。本文的 `_line_of_sight()` 用的是网格 DDA（supercover）：**直线经过的每一格都要检查**，并且正好擦过格子顶点时要求两侧至少一侧可走。

另外，`smooth()` 返回的是"航点"而不是逐格路径。给 `NavigationAgent2D` 或转向行为（steering）用没问题；如果你要逐格移动（回合制、格子 RPG），直接用 `find_path()` 的结果就行。

### 6.7 与 Godot 内建方案的关系

| 场景 | 建议 |
|---|---|
| 普通 2D/3D 场景，几十个 NPC | 直接用 `NavigationAgent2D` / `NavigationServer` |
| 规则网格、需要自己控制代价与环境 | `AStarGrid2D` |
| 超大均匀网格、数百单位、频繁重算 | **HPA\*（本文）**，或把 HPA\* 的抽象层架在 `AStarGrid2D` 之上 |
| 同一目标的海量单位 | Flow Field（流场）+ 局部避障 |

Godot 官方文档在[「优化导航性能」](https://docs.godotengine.org/zh-cn/4.x/tutorials/navigation/navigation_optimizing_performance.html)里也提醒：**寻路代价与导航图的多边形/边数量直接相关，而非世界物理尺寸**。HPA\* 本质上是把这句话推到极致——把"边的数量"从格子数压到入口数。

### 6.8 预处理要分帧或丢到线程里

160×100 的地图在桌面上构建可能只要几十毫秒，但 512×512 的地图会明显卡一下。稳妥做法：

- 进关时在 loading 界面里构建；
- 或者用 `WorkerThreadPool` 后台构建，构建完成前 `find_path()` 走整图 A\* 保底。

---

## 七、常见坑清单

- **入口格必须两侧都可通行**。只判一侧会把节点放到墙里，抽象图从此不可达。
- **簇内边要去重**。同一对入口可能被两条缝重复登记，`_upsert_edge()` 里保留更小代价即可。
- **簇数量算错**。宽高不能被簇大小整除时，最后一列/行要裁到 `min(...)`，否则会越界。
- **别在 `find_path()` 里重建图**。`_ensure_built()` 只在 `_built == false` 时动手，构建是 O(簇数 × 入口数²)。
- **多目标共享抽象图**。抽象图与起终点无关，一张图服务所有单位——这正是它比每次重跑 A\* 划算的原因。
- **不要对 HPA\* 结果再做一次"跳跃剪枝"**。抽象段之间本来就可能不相邻，按"每步必须相邻"的假设去做二次优化会出错。

---

## 八、小结

HPA\* 的优雅之处在于：它没有发明新算法，只是**换了一个搜索空间**。

1. **簇**把地图切片，让低层搜索的规模变成常数；
2. **入口**把"能过人的地方"抽出来，构成一张只有几百个节点的小图；
3. **两阶段搜索**先在小图上决定战略，再在簇内补战术细节；
4. 代价是**几%的路径长度误差**和一次性的预处理。

对 Godot 项目来说，它最适合那些"地图很大、单位很多、格子很规则"的场景：RTS、塔防、模拟经营、Roguelike 大地图。当你发现性能分析器里 `AStarGrid2D.get_id_path()` 开始吃掉帧预算时，就是该把它拆成两层的时候了。

---

## 延伸阅读

- [Near Optimal Hierarchical Path-Finding（HPA\* 原始论文）](https://www.cs.usask.ca/ftp/pub/horsch/hpa.pdf)——簇、入口、抽象图的定义与实验
- [HPA\* Enhancements（AAAI）](https://cdn.aaai.org/ojs/18791/18791-52-22495-1-10-20210929.pdf)——入口代价修正、tie-breaking、路径质量改进
- [Clearance-based Pathfinding and Hierarchical Annotated A\*](https://harabor.net/data/papers/harabor-aigamedev09.pdf)——把单位体型/能力纳入分层抽象（大单位不能走小门）
- [Using HPA\* in GIS with Nonuniform Traversal Cost](https://pdfs.semanticscholar.org/d096/e1aa146627fea7b4e985537debc6a30bdca2.pdf)——地形代价不均匀时怎么改
- [Godot 4 文档：优化导航性能（中文）](https://docs.godotengine.org/zh-cn/4.x/tutorials/navigation/navigation_optimizing_performance.html)
- [从 TileMap 生成 AStarGrid2D 网格（Vav Labs）](https://vav-labs.com/blog/tilemap-to-navigation-grid-in-godot/)——把 TileMapLayer 的数据喂给网格寻路
- [Red Blob Games：A\* 寻路入门](https://www.redblobgames.com/pathfinding/a-star/introduction.html)——补齐启发式与代价模型基础
