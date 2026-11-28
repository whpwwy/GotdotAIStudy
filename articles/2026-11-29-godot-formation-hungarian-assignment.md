# Godot 4 编队 AI 实战：用匈牙利算法为单位分配不冲突的队形槽位

- **日期**：2026-11-29（Asia/Shanghai）
- **适用版本**：Godot 4.x（GDScript，无需插件、素材或外部服务）
- **难度**：进阶
- **主题关键词**：Formation、编队 AI、Slot Assignment、槽位分配、Hungarian Algorithm、匈牙利算法、代价矩阵、最优指派、切换惩罚
- **来源链接**：
  - [cite:1] [Vav Labs：Formation Movement in Godot — Stable Slots, Release, and Reformation](https://vav-labs.com/blog/formation-movement-in-godot/)
  - [cite:2] [Dave C. Pottinger：Implementing Coordinated Movement](https://www.gamehistory.com/programming/implementing-coordinated-movement)
  - [cite:3] [H. W. Kuhn：The Hungarian Method for the Assignment Problem](https://onlinelibrary.wiley.com/doi/abs/10.1002/nav.3800020109)
  - [cite:4] [CP-Algorithms：Hungarian Algorithm](https://cp-algorithms.com/graph/hungarian-algorithm.html)
  - [cite:5] [Godot 官方文档：Transform2D](https://docs.godotengine.org/en/stable/classes/class_transform2d.html)

> 与历史文章的边界：Boids 通过分离、对齐、凝聚产生无固定座位的群体运动；流场解决许多单位如何共享方向场；影响图为空间赋予战术权重。本文研究的是另一个问题：**已知若干单位与若干编队位置，怎样建立一对一映射，让总移动代价最小，并避免队形变化时无意义地互换位置。**

---

## 一、为什么“所有单位追同一个目标”不是编队

假设玩家框选六名士兵，命令他们移动到空地。如果把同一个鼠标坐标直接写给六名士兵，它们会挤向同一点；即使另外添加碰撞或分离力，也只能得到一团单位，而不是横队、纵队或楔形队。

编队系统至少要回答三个问题：

1. **队形在哪里、朝哪边？**——由共享的虚拟锚点与朝向描述；
2. **每个位置在哪里？**——把槽位的局部坐标变换到世界坐标；
3. **谁去哪个位置？**——建立单位到槽位的一对一分配。

前两项只决定几何形状，第三项才是本文的 AI 指派问题。Vav Labs 的编队实践也把虚拟锚点、槽位映射和成员移动拆成不同职责，并强调映射不应在每帧无条件重建。[cite:1]

### 编队不等于 Boids

| 对比项 | Boids / Flocking | 编队槽位分配 |
|---|---|---|
| 是否有固定位置身份 | 通常没有 | 有，每个槽位可被单独标识 |
| 群体形态来源 | 局部规则涌现 | 设计者给定局部坐标 |
| 主要计算 | 邻居查询与力的合成 | 坐标变换与全局指派 |
| 是否要求一对一目标 | 不要求 | 必须避免两个单位占用同一槽位 |
| 常见组合方式 | 可负责局部避让与自然运动 | 负责共享命令、角色位置与重组 |

两者可以组合，但不能互相替代。分离力不会自动决定“医疗兵应该在左后方”，匈牙利算法也不会替单位完成避障。

## 二、用虚拟锚点描述队形

### 2.1 锚点不是队长

本文把队形表示为：

```text
Formation = 锚点位置 anchor + 朝向 facing + 局部槽位数组 slots
```

锚点是一个纯数据参考点，不必对应某个真实单位。这样即使队长死亡，队形坐标系也不会突然消失；槽位身份也不会因为某个实体被移除而改变。[cite:1]

局部槽位采用下面的约定：

- 局部 `x` 正方向是队形前方；
- 局部 `y` 方向是队形侧向；
- 横队沿局部 `y` 排开；
- 纵队沿局部 `x` 向后排开；
- 楔形队同时具有前后与左右偏移。

### 2.2 从局部坐标得到世界槽位

对局部槽位 `s`，先按锚点朝向旋转，再平移到锚点位置：

```text
world_slot = anchor + rotation(facing.angle()) × s
```

Godot 的 `Transform2D(rotation, position)` 正好可以组合二维旋转和平移；用变换乘以一个 `Vector2`，即可得到变换后的点。[cite:5] 本文示例中的核心代码只有一行：

```gdscript
return Transform2D(facing.angle(), anchor) * slots[slot_index]
```

旋转队形时，所有槽位会绕锚点转动，但**单位到槽位编号的映射保持不变**。这意味着左翼单位仍然属于左翼，不会因为锚点转向就被系统随机换到右翼。

## 三、把分派写成最小代价问题

### 3.1 贪心选择为什么可能不够

让每名单位各自寻找最近槽位，会产生两个单位选中同一位置的情况。按固定顺序依次占用“当前最近的空闲槽位”虽然能保证一对一，却不保证整体代价最小。

例如两名单位 `A、B` 面对两个槽位 `S0、S1`，距离平方矩阵如下：

| 代价 | S0 | S1 |
|---|---:|---:|
| A | 100 | 144 |
| B | 90 | 400 |

若 `A` 先行动，它会拿走近似较近的 `S0`，随后 `B` 只能去 `S1`，总代价是 `500`。但交换后总代价为 `144 + 90 = 234`。局部看起来合理的第一步，可能导致更差的全局结果。

### 3.2 代价矩阵与完美匹配

把单位放在矩阵行上、槽位列上，元素 `C[i][j]` 表示单位 `i` 去槽位 `j` 的代价。目标是在每行恰好选一个元素、每列也恰好选一个元素，并让总和最小：

```text
minimize  Σ C[i][assignment[i]]
约束：assignment 是槽位编号的一个排列
```

这就是标准指派问题。Kuhn 在 1955 年发表的匈牙利方法用于求解这一问题；常见的势函数与增广路实现可在 `O(n³)` 时间完成方阵分派，而穷举所有排列需要检查 `n!` 种方案。[cite:3][cite:4]

本文使用下面的基础代价：

```text
C[i][j] = distance_squared(unit[i].position, world_slot[j])
```

距离平方省去开方，并且会让特别长的移动受到更明显惩罚。它只是一个可替换的设计选择：如果游戏更重视最迟到位的单位，也可以把预计移动时间、角色兼容性、危险区域代价或槽位优先级加入矩阵。

> 匈牙利算法优化的是你提供的矩阵，不会自动理解地图。只用直线距离时，它并不知道两名单位的实际路径是否交叉，也不知道槽位是否在墙内。

### 3.3 用切换惩罚保持角色稳定

如果每帧都按当前最短距离重新求最优解，两名单位靠近时可能不断交换槽位，出现来回折返。编队更合适的做法是：**只在明确事件发生时重算，并给换槽增加成本。**[cite:1]

本文在新命令或队形布局变化时重算，矩阵使用：

```text
C[i][j] = 距离平方
        + 0                    （保留原槽位，或尚未分配）
        + SWITCH_PENALTY       （改投另一个槽位）
```

这样，“有切换”并不禁止优化，而是要求新方案省下足够多的移动成本才值得交换。正常移动、锚点旋转期间不调用分配器，映射自然稳定。

## 四、完整可运行示例

### 4.1 运行方法

1. 新建 Godot 4 项目，创建一个根节点为 `Node2D` 的主场景；
2. 新建 `formation_assignment_demo.gd`，粘贴下方完整代码并挂到根节点；
3. 按 F5 运行。程序启动时会先断言一个小矩阵的匈牙利算法结果；
4. **鼠标左键**下达新目的地命令，并按当前位置重新做一次带切换惩罚的全局分配；
5. **鼠标右键**只改变队形朝向，不重新分配，可观察槽位编号保持稳定；
6. **1 / 2 / 3** 分别切换横队、纵队和楔形队；只有布局改变时才重建槽位并重算映射；
7. 圆点是单位，空心圆是槽位，二者数字相同即为一组。顶部会显示当前布局与本次矩阵总代价。

示例专注于“锚点—槽位—指派”三层，使用空旷场景与直线运动，不伪装成完整的导航或碰撞系统。

### 4.2 完整 GDScript

```gdscript
extends Node2D
## Godot 4.x：虚拟锚点 + 编队槽位 + 匈牙利算法最优指派。
## 左键：新命令；右键：只旋转；1/2/3：横队/纵队/楔形队。

const UNIT_COUNT := 6
const UNIT_SPEED := 155.0
const ANCHOR_SPEED := 90.0
const SLOT_GAP := 48.0
const SWITCH_PENALTY := 18000.0
const INF := 1.0e20

enum Layout { LINE, COLUMN, WEDGE }
const LAYOUT_NAMES := ["LINE", "COLUMN", "WEDGE"]

var layout: int = Layout.WEDGE
var anchor := Vector2(300.0, 330.0)
var destination := anchor
var facing := Vector2.RIGHT
var slots: Array[Vector2] = []
var units: Array[Dictionary] = []
var assignment: Array[int] = []
var assigned_cost := 0.0
var last_event := "Initial optimal assignment"


func _ready() -> void:
	_test_hungarian()
	var rng := RandomNumberGenerator.new()
	rng.seed = 20261129

	for i in UNIT_COUNT:
		var offset := Vector2.from_angle(rng.randf_range(0.0, TAU))
		offset *= rng.randf_range(90.0, 160.0)
		units.append({
			"pos": anchor + offset,
			"color": Color.from_hsv(float(i) / UNIT_COUNT, 0.62, 0.96),
		})

	assignment.resize(UNIT_COUNT)
	assignment.fill(-1)
	_rebuild_slots()
	_reassign("Initial order")


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton and event.pressed:
		if event.button_index == MOUSE_BUTTON_LEFT:
			destination = get_global_mouse_position()
			_reassign("New destination")
		elif event.button_index == MOUSE_BUTTON_RIGHT:
			var direction := get_global_mouse_position() - anchor
			if direction.length_squared() > 1.0:
				facing = direction.normalized()
				last_event = "Rotated only; slot IDs preserved"
		get_viewport().set_input_as_handled()
		return

	if not (event is InputEventKey and event.pressed and not event.echo):
		return

	var next_layout := layout
	match event.keycode:
		KEY_1:
			next_layout = Layout.LINE
		KEY_2:
			next_layout = Layout.COLUMN
		KEY_3:
			next_layout = Layout.WEDGE

	if next_layout != layout:
		layout = next_layout
		_rebuild_slots()
		_reassign("Layout changed")
		get_viewport().set_input_as_handled()


func _physics_process(delta: float) -> void:
	if anchor.distance_squared_to(destination) > 1.0:
		facing = anchor.direction_to(destination)
		anchor = anchor.move_toward(destination, ANCHOR_SPEED * delta)

	# 槽位可以随锚点连续移动，但 assignment 不会在这里重算。
	for i in units.size():
		var target := _slot_world(assignment[i])
		var current: Vector2 = units[i]["pos"]
		units[i]["pos"] = current.move_toward(target, UNIT_SPEED * delta)

	queue_redraw()


func _rebuild_slots() -> void:
	slots.clear()
	var middle := float(UNIT_COUNT - 1) * 0.5

	for i in UNIT_COUNT:
		match layout:
			Layout.LINE:
				# 局部 x 朝前，因此横队沿局部 y 展开。
				slots.append(Vector2(0.0, (float(i) - middle) * SLOT_GAP))
			Layout.COLUMN:
				# 从锚点向队形后方排列。
				slots.append(Vector2(-float(i) * SLOT_GAP, 0.0))
			Layout.WEDGE:
				if i == 0:
					slots.append(Vector2(SLOT_GAP * 0.6, 0.0))
				else:
					var rank := int(ceil(float(i) * 0.5))
					var side := -1.0 if i % 2 == 1 else 1.0
					slots.append(Vector2(
						SLOT_GAP * (0.6 - float(rank)),
						side * float(rank) * SLOT_GAP * 0.85
					))


func _slot_world(slot_index: int) -> Vector2:
	# Transform2D 同时完成局部旋转与锚点平移。
	return Transform2D(facing.angle(), anchor) * slots[slot_index]


func _reassign(reason: String) -> void:
	var cost: Array = []
	for i in units.size():
		var row: Array[float] = []
		for j in slots.size():
			var unit_position: Vector2 = units[i]["pos"]
			var value := unit_position.distance_squared_to(_slot_world(j))
			if assignment[i] != -1 and assignment[i] != j:
				value += SWITCH_PENALTY
			row.append(value)
		cost.append(row)

	assignment = hungarian(cost)
	assigned_cost = 0.0
	for i in assignment.size():
		assigned_cost += cost[i][assignment[i]]

	last_event = "%s; reassigned once" % reason
	print("%s -> %s, matrix cost %.1f" % [reason, assignment, assigned_cost])


# 方阵最小代价指派。返回 result[unit_index] = slot_index。
# 1 下标的势函数实现参考 CP-Algorithms 所列 O(n^3) 形式。[cite:4]
func hungarian(cost: Array) -> Array[int]:
	var n := cost.size()
	var result: Array[int] = []
	if n == 0:
		return result

	var u: Array[float] = []
	var v: Array[float] = []
	var p: Array[int] = []
	var way: Array[int] = []
	u.resize(n + 1)
	v.resize(n + 1)
	p.resize(n + 1)
	way.resize(n + 1)
	u.fill(0.0)
	v.fill(0.0)
	p.fill(0)
	way.fill(0)

	for i in range(1, n + 1):
		p[0] = i
		var j0 := 0
		var minv: Array[float] = []
		var used: Array[bool] = []
		minv.resize(n + 1)
		used.resize(n + 1)
		minv.fill(INF)
		used.fill(false)

		while true:
			used[j0] = true
			var i0: int = p[j0]
			var delta := INF
			var j1 := 0

			for j in range(1, n + 1):
				if used[j]:
					continue
				var cur: float = cost[i0 - 1][j - 1] - u[i0] - v[j]
				if cur < minv[j]:
					minv[j] = cur
					way[j] = j0
				if minv[j] < delta:
					delta = minv[j]
					j1 = j

			for j in range(n + 1):
				if used[j]:
					u[p[j]] += delta
					v[j] -= delta
				elif j > 0:
					minv[j] -= delta

			j0 = j1
			if p[j0] == 0:
				break

		# 沿增广路翻转匹配，p[j] 最终保存列 j 对应的行。
		while true:
			var previous_j: int = way[j0]
			p[j0] = p[previous_j]
			j0 = previous_j
			if j0 == 0:
				break

	result.resize(n)
	result.fill(-1)
	for j in range(1, n + 1):
		if p[j] > 0:
			result[p[j] - 1] = j - 1
	return result


func _test_hungarian() -> void:
	var matrix := [
		[4.0, 1.0, 3.0],
		[2.0, 0.0, 5.0],
		[3.0, 2.0, 2.0],
	]
	var answer := hungarian(matrix)
	assert(answer[0] == 1 and answer[1] == 0 and answer[2] == 2)
	var minimum: float = matrix[0][answer[0]] + matrix[1][answer[1]] + matrix[2][answer[2]]
	assert(is_equal_approx(minimum, 5.0))
	print("Hungarian self-test passed; minimum cost = ", minimum)


func _draw() -> void:
	draw_rect(Rect2(Vector2.ZERO, Vector2(1152, 648)), Color("111827"))
	draw_line(anchor, destination, Color(0.45, 0.65, 0.85, 0.45), 2.0, true)
	draw_circle(anchor, 7.0, Color("f8fafc"))
	draw_line(anchor, anchor + facing * 42.0, Color("f8fafc"), 3.0, true)

	for j in slots.size():
		var target := _slot_world(j)
		draw_circle(target, 10.0, Color(0.75, 0.85, 1.0, 0.16))
		draw_arc(target, 12.0, 0.0, TAU, 28, Color("93c5fd"), 2.0, true)
		draw_string(
			ThemeDB.fallback_font, target + Vector2(-4.0, 5.0), str(j),
			HORIZONTAL_ALIGNMENT_LEFT, -1, 14, Color("dbeafe")
		)

	for i in units.size():
		var unit_position: Vector2 = units[i]["pos"]
		var color: Color = units[i]["color"]
		var target := _slot_world(assignment[i])
		draw_line(unit_position, target, Color(1.0, 1.0, 1.0, 0.10), 1.0, true)
		draw_circle(unit_position, 13.0, color)
		draw_string(
			ThemeDB.fallback_font, unit_position + Vector2(-4.0, 5.0), str(i),
			HORIZONTAL_ALIGNMENT_LEFT, -1, 14, Color("111827")
		)

	draw_string(
		ThemeDB.fallback_font, Vector2(24, 34),
		"Formation: %s   Cost: %.0f" % [LAYOUT_NAMES[layout], assigned_cost],
		HORIZONTAL_ALIGNMENT_LEFT, -1, 22, Color("f8fafc")
	)
	draw_string(
		ThemeDB.fallback_font, Vector2(24, 62), last_event,
		HORIZONTAL_ALIGNMENT_LEFT, -1, 16, Color("fbbf24")
	)
	draw_string(
		ThemeDB.fallback_font, Vector2(24, 620),
		"LMB: order + assign   RMB: rotate only   1/2/3: line / column / wedge",
		HORIZONTAL_ALIGNMENT_LEFT, -1, 16, Color("cbd5e1")
	)
```

### 4.3 代码导读

- **`slots` 与 `assignment` 是两种数据**：前者保存几何位置，后者保存 `单位下标 → 槽位下标`。改变锚点位置或朝向只改变世界槽位，不会改写分配关系。
- **横队、纵队、楔形队共享同一个分配器**：布局只负责生成局部坐标；匈牙利函数不需要知道队形名称。
- **`p[j]` 与返回值的方向不同**：算法内部的 `p[j]` 表示“列 `j` 匹配哪一行”，最后转换成更适合游戏逻辑读取的 `result[i] = j`。
- **`used`、`minv`、`way` 每次处理一行时重建**：它们分别记录当前交错树中的已用列、列的最小约化代价和增广路前驱。[cite:4]
- **切换惩罚进入矩阵，而不是事后修改结果**：这样优化器会比较“保留旧槽位的总收益”和“交换后的总收益”，避免先求得一个方案再人工修坏最优性。
- **重分配不在 `_physics_process()` 中调用**：物理帧只移动锚点和单位。新命令、布局改变才是演示中的重分配事件。
- **右键用于验证稳定性**：它只修改 `facing`，你可以看到世界槽位旋转，而每个单位仍连接原编号槽位。

## 五、如何接入真实游戏

### 5.1 把直线距离换成可解释的代价

实际项目可以扩展矩阵，而不是急着更换算法：

```text
总代价 = 路径长度
       + 预计到位时间 × 时间权重
       + 穿过危险区域的代价
       + 槽位切换惩罚
       + 角色不匹配惩罚
```

需要注意量纲。路径长度、秒数和危险评分不能直接随意相加，应先归一化或明确设计权重。医疗兵只能进入医疗槽这类硬约束，不应仅加一个很小的罚款；可以在生成矩阵前排除不兼容组合，或用足够大的禁止代价并检查结果合法性。

### 5.2 只在声明的事件上重算

合理的重分配事件包括：

- 新编队命令；
- 横队、纵队等布局改变；
- 单位死亡、加入或被移除；
- 必需槽位验证失败；
- 设计师明确要求重组。

不建议把“每帧位置变化”本身视为重分配事件。移动中的槽位会持续更新世界坐标，如果每帧重跑最优分配，即使算法很快，也可能产生角色抖动。稳定映射与逐帧运动应当分离。[cite:1]

### 5.3 先分配，再验证槽位可达性

矩阵中的直线距离不代表可通行路径。接入导航系统时，应保存“请求的槽位坐标”和“实际可达终点”，检查误差是否在容差内；如果关键槽位落在墙内、导航区域外或隔离区域，应明确报告失败，而不是让部分单位悄悄去错误位置。[cite:1]

对于小队，可采用以下顺序：

```text
生成请求槽位
    ↓
检查槽位与路径可行性
    ↓
用验证后的代价建立矩阵
    ↓
匈牙利算法一对一分配
    ↓
成员执行各自移动与局部避障
```

若某个槽位不可达，可以重选局部几何、替换代价并重新求解，或宣布本次队形命令无法完整执行。不要简单把不可达代价设成一个任意小数。

### 5.4 窄路通行时允许暂时解散

Pottinger 对协同移动的讨论把单位、群组和编队分开处理，并描述了形成、已成型与解散等状态；编队不只是若干坐标，还需要自己的状态管理。[cite:2]

楔形队无法穿过只容一人的门时，一个实用方案是：

```text
FORMING → MOVING_FORMED → RELEASED → REFORMING → MOVING_FORMED
```

- `RELEASED` 保留队伍成员与逻辑槽位身份，但暂时不要求空间形状；
- 成员依次穿过窄路；
- 到开阔区域后进入 `REFORMING`；
- 到位条件满足后再恢复整体编队移动。

这与“删除队伍、让每个单位永久独立行动”不同。逻辑关系可以保留，空间约束可以暂时放松。[cite:1][cite:2]

### 5.5 编队移动速度也是设计问题

协同移动不只是分配坐标。队伍可能要求同速、共享路线，甚至同时抵达；这时通常需要让前位单位等待后位单位，或者以慢速成员确定整体节奏。[cite:2]

不要无条件给落后单位很高的速度补偿。速度慢可能是重甲单位的重要平衡属性，随意加速会破坏战斗设计。更稳妥的做法是区分：

- 长途行军时允许有限追赶；
- 战斗状态下尊重单位速度上限；
- 到位判定同时检查位置误差、速度与稳定帧数；
- 必需成员掉队时暂停锚点，而不是让队形无限拉长。

## 六、实践要点与常见误区

1. **先画槽位，再调分配**：若槽位几何本身错误，最优算法也只会精确地优化错误目标。
2. **保证映射是一对一**：调试时同时检查“每个单位恰好一个槽位”和“每个槽位至多一个单位”。
3. **不要每帧重分配**：把映射稳定与槽位连续移动分开；切换惩罚也不能替代事件节流。
4. **区分矩阵成本与实际体验成本**：距离平方最小不等于没有路径交叉，也不等于同时到达。
5. **统一数组下标约定**：本文算法内部使用 `1...n`，矩阵与最终返回值使用 `0...n-1`；这是移植匈牙利实现时最常见的错误来源之一。
6. **用已知小矩阵做自检**：保留 `_test_hungarian()`，修改势函数、矩阵顺序或切换惩罚后先运行断言。
7. **处理空队伍与人数变化**：本文生成与单位数相等的槽位；真实项目在成员变化后应重建匹配规模，不能让旧下标越界。
8. **保留确定性日志**：记录命令编号、布局、代价矩阵、旧映射和新映射，才能解释一次交换究竟由哪项代价触发。
9. **避开浮点平局的不确定性**：完全相同的代价可能有多个最优解；若回放要求严格一致，应固定单位与槽位顺序，并为平局制定确定性规则。
10. **明确系统边界**：本示例不包含寻路、物理碰撞、局部避障和窄门调度；这些应接在槽位分配之后实现。

## 七、复杂度与扩展方向

`n` 名单位对应 `n` 个槽位时，穷举排列为 `O(n!)`，本文实现的匈牙利算法为 `O(n³)`，矩阵本身占用 `O(n²)` 空间。[cite:4] 对常见几人至几十人小队，事件触发的求解通常比算法本身更值得关注的是：什么时候更新、矩阵如何构造、槽位是否可达。

单位数量继续增长时，可以考虑：

- 先按兵种或小组拆分，再在组内分配；
- 只为发生变化的成员局部重算，但要明确这不再保证全局最优；
- 缓存路径代价，避免每次命令重复查询；
- 将编队层级化，先分配小组位置，再分配组内槽位；
- 若目标本身要求避免路径交叉，把分配与路径规划联合建模，而不是声称单独的距离矩阵已经解决碰撞问题。

## 八、小结

一个清晰的编队 AI 可以压缩成三层：**虚拟锚点定义共享参考系，局部槽位定义队形几何，匈牙利算法根据代价矩阵建立一对一映射。** 再通过事件触发与切换惩罚保持稳定，单位就不会因为每帧的微小位置变化不断交换职责。

真正接入游戏时，还要把最优指派与导航、局部避障、窄路释放和速度协调组合起来。算法负责“谁去哪里”，其余系统负责“如何安全、自然并符合设计地到达”。

## 九、延伸阅读

- [cite:1] [Formation Movement in Godot — Stable Slots, Release, and Reformation](https://vav-labs.com/blog/formation-movement-in-godot/) —— 虚拟锚点、稳定槽位、目标验证、释放与重组的 Godot 实践。
- [cite:2] [Implementing Coordinated Movement](https://www.gamehistory.com/programming/implementing-coordinated-movement) —— 从 RTS 协同移动角度理解群组、编队状态、速度与到位协调。
- [cite:3] [The Hungarian Method for the Assignment Problem](https://onlinelibrary.wiley.com/doi/abs/10.1002/nav.3800020109) —— Kuhn 1955 年原始论文条目与摘要。
- [cite:4] [Hungarian Algorithm — CP-Algorithms](https://cp-algorithms.com/graph/hungarian-algorithm.html) —— 指派问题定义、势函数解释与 `O(n³)` 实现。
- [cite:5] [Godot Transform2D 类参考](https://docs.godotengine.org/en/stable/classes/class_transform2d.html) —— 二维旋转、平移、向量变换与运算符的 API 参考。

## 来源

- [cite:1] [Vav Labs：Formation Movement in Godot](https://vav-labs.com/blog/formation-movement-in-godot/)
- [cite:2] [Dave C. Pottinger：Implementing Coordinated Movement](https://www.gamehistory.com/programming/implementing-coordinated-movement)
- [cite:3] [H. W. Kuhn：The Hungarian Method for the Assignment Problem](https://onlinelibrary.wiley.com/doi/abs/10.1002/nav.3800020109)
- [cite:4] [CP-Algorithms：Hungarian Algorithm](https://cp-algorithms.com/graph/hungarian-algorithm.html)
- [cite:5] [Godot Engine：Transform2D](https://docs.godotengine.org/en/stable/classes/class_transform2d.html)
