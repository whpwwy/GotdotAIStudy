# Godot 4 局部避障实战：用 RVO2 / ORCA 让 NPC 群体互不穿模

> 日期：2026-12-02
> 系列：Godot AI 编程 · 每日一篇
> 关键词：局部避障、Local Avoidance、RVO2、ORCA、速度障碍、Reciprocal、NavigationObstacle2D、avoidance_layers、人群模拟
> 适用版本：Godot 4.3+（Navigation 避障 API 自 4.0 起可用，本文以 stable 文档为准）

## 来源链接

- ORCA 官方项目页（UNC）：*Optimal Reciprocal Collision Avoidance*
  <https://gamma.cs.unc.edu/ORCA/>
- Godot 官方文档：*Using NavigationObstacles*
  <https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationobstacles.html>
- Godot 类参考：*NavigationObstacle2D*
  <https://docs.godotengine.org/en/stable/classes/class_navigationobstacle2d.html>
- RVO2 Library（ORCA 的开源 C++ 实现）
  <https://gamma.cs.unc.edu/RVO2/>

---

## 一、路径算对了，人还是撞在一起

假设你做了一个 2D 商店场景：20 个顾客各自从门口前往不同的货架。你用 `NavigationRegion2D` 烘焙了导航网格，每个顾客挂一个 `NavigationAgent2D`，`target_position` 都设成货架前的点。运行之后，每个人都走对了路线，但一到货架区就挤成一团：互相重叠、原地抖动，偶尔还会卡死在同伴身上。

这不是寻路算错了，而是**寻路回答的问题太粗**。导航网格给出的路径只保证"沿着这条路走，不会穿墙"，它完全不知道同一时刻还有别人在走。两个顾客迎面相遇时，双方拿到的路径都是合法的，可两条路径在同一格空间相交，于是身体就叠在一起了。

很多人的第一反应是打开物理碰撞，让 `CharacterBody2D` 互相推挤。物理引擎确实能阻止重叠，但它是"撞上之后再修正"的接触求解：20 个角色挤在窄口时会不断互相弹开，产生抖动、卡死、甚至把角色挤出导航网格。物理碰撞适合处理"墙体"这种静态硬约束，不适合处理"一群人互相让路"这种需要**提前预测**的软约束。

于是我们需要第二层：**局部避障（local avoidance）**。它不改变全局路线，只回答一个更细的问题：

> 在接下来不到一秒的时间里，我应该用哪个速度，才能既朝着路径点前进，又不与附近的移动对象相撞？

---

## 二、三层分工：全局路径、局部避障、物理移动

把角色的移动拆成三层，每一层只做一件事：

| 层 | 负责的问题 | 典型实现 | 输出 |
|---|---|---|---|
| 全局寻路 | 从 A 到 B 依次经过哪些位置 | NavigationRegion2D + NavigationAgent2D | 路径点序列 |
| 局部避障 | 接下来这一帧该用哪个速度 | RVO2 / ORCA（Godot 内置） | 安全速度 `safe_velocity` |
| 物理移动 | 这个速度能不能真的走过去 | `CharacterBody2D.move_and_slide()` | 实际位移、贴墙滑动 |

对应的数据流是：

```text
每帧：目标点
      ↓
NavigationAgent2D.get_next_path_position()   → 下一个路径点
      ↓
期望速度 = 朝向路径点 × 移动速度
      ↓
NavigationAgent2D.velocity = 期望速度
      ↓
避障模拟（RVO2）在物理帧之前算出安全速度
      ↓
velocity_computed(safe_velocity) 信号
      ↓
velocity = safe_velocity
move_and_slide()
```

这里有一个非常关键的认知：在 Godot 里，**避障系统不移动节点，也不修改寻路路径**。它只是一个"速度过滤器"：你把想走的速度交给它，它把考虑过邻居之后的安全速度回传给你。节点怎么走，仍然由你的脚本决定。[cite:1]

还有一点容易忽略：避障运行在一个**独立的抽象空间**里。它眼里只有圆（2D）或球（3D），既不知道导航网格，也不知道物理碰撞体。所以墙角、墙体仍然要靠物理碰撞或导航网格；避障只负责角色与角色、角色与动态障碍之间的让行。

---

## 三、从速度障碍到 ORCA：避障到底在算什么

### 3.1 速度障碍（Velocity Obstacle）

设 A、B 两个圆形代理，半径分别为 `rA`、`rB`，位置为 `pA`、`pB`，速度为 `vA`、`vB`。定义：

```text
相对位置 p = pB - pA
相对速度 v = vA - vB
合并半径 R = rA + rB
预测时界 τ（多少秒内考虑碰撞）
```

如果在未来 `[0, τ]` 内存在某个时刻 `t` 满足

```text
|p + t·v| < R
```

就说明按当前相对速度会撞上。把所有"会导致碰撞"的相对速度 `v` 收集起来，它们在速度空间里构成一个**以 p 为顶点、半角为 asin(R/|p|)、在 τ 处截断的圆锥**，这就是速度障碍 VO（Velocity Obstacle）。[cite:2]

直观理解：速度空间里，锥内的点都是"危险速度"，锥外的点都是"安全速度"。避障要做的，就是从锥外挑一个最接近期望速度的值。

### 3.2 RVO：一人让一半

如果 A、B 都用 VO 各自独立避让，双方都认为"我要躲开对方的全部运动"，结果往往是一起转向同一侧，或者互相过度避让导致抖动。RVO（Reciprocal Velocity Obstacle）的改进是：**把避让责任对半分**。

RVO 把 VO 的顶点从 `p` 平移半个相对速度的位置，等价于假设对方也愿意承担一半的避让。这样两个人会自然地各走一侧，形成"擦肩而过"的效果。Godot 文档里提到的那句"代理会假设彼此走合理的通过侧"，说的就是这一层假设。[cite:1]

### 3.3 ORCA：把圆锥变成半平面

ORCA（Optimal Reciprocal Collision Avoidance）进一步把问题变成可高效求解的形式。对每个邻居，先算出"要离开 VO 至少需要调整多少"：

```text
u = VO 边界上离期望相对速度最近的点 - 期望相对速度
```

然后构造一个**半平面约束**：其法线 `n` 指向安全一侧，边界经过 `v_pref + u/2`（一半责任）。于是每个邻居给出一条线性约束：

```text
(v - (v_pref + 0.5·u)) · n ≥ 0
```

所有邻居合起来就是一组半平面，代理在这些半平面的交集里，找离自己期望速度最近的速度：

```text
minimize   |v - v_pref|
subject to (v - (v_pref + 0.5·u_i)) · n_i ≥ 0   for each neighbor i
```

这是一个低维线性规划（2D 速度空间只有两个未知数），求解代价很低，而且结果速度是连续变化的，所以运动看起来平滑。ORCA 的原论文正是用它把上千个代理的避障压到了毫秒级。[cite:2]

Godot 内置的避障就是这一类基于 RVO/ORCA 的互惠避障实现。你不需要自己写线性规划，但理解上面三个概念，才能明白参数为什么那样调、失败时该往哪里查。

### 3.4 Godot 实现的边界

内置避障有明确的能力边界，知道这些能省掉大量调试时间：

- **只认圆/球**：2D 代理就是平面上的圆，3D 是球；不认胶囊、矩形和网格形状。
- **2D 避障是一个平面**：3D 场景启用 2D 避障时，会忽略 y 轴，只按高度过滤上下层的对象；真正的三维避障要显式切换。
- **不参与寻路**：避障不会让代理绕过一堵墙。墙必须进导航网格或物理碰撞。
- **依赖"合理通过侧"假设**：完全对称的正面相撞、速度恰好相反这类"实验室场景"反而容易失败，因为双方无法分配通过侧。真实游戏里加一点初始偏移即可缓解。
- **需要目标点**：即使只想要避障，也必须给代理设置 `target_position`，否则回传的安全速度永远是零向量。

---

## 四、Godot 内置避障的关键参数

`NavigationAgent2D` / `NavigationAgent3D` 上有一组与避障直接相关的属性：

| 参数 | 作用 | 调参建议 |
|---|---|---|
| `avoidance_enabled` | 是否参与避障 | 需要避障的代理和障碍都要打开 |
| `radius` | 代理的避障半径，代表"身体"而非"开始躲的距离" | 略大于或等于碰撞体半径 |
| `neighbor_distance` | 搜索邻居的半径 | 约为 2~3 倍代理直径；越小越省性能 |
| `max_neighbors` | 最多考虑多少个邻居 | 6~12 足够；过小会漏掉避让对象 |
| `time_horizon_agents` | 对其他代理的预测时间（秒） | 0.8~2.0；越大越早让行，也越容易减速 |
| `time_horizon_obstacles` | 对避障障碍的预测时间（秒） | 0.5~1.0；移动障碍可略大 |
| `max_speed` | 避障计算允许的最大速度 | 不低于代理实际最高速度，否则安全速度可能失效 |
| `avoidance_layers` | 自己属于哪些避障层 | 用位掩码区分阵营/类别 |
| `avoidance_mask` | 会避让哪些层的对象 | 与对方的 `avoidance_layers` 至少有一位相交 |
| `avoidance_priority` | 避让优先级（0~1） | 高优先级代理忽略低优先级代理，适合主角、Boss |
| `velocity` | 输入给避障的期望速度 | **每个物理帧都要设置** |
| `velocity_computed` | 输出安全速度的信号 | 必须连接，并在回调里移动父节点 |

要让避障真正工作，下面六个条件缺一不可：

1. `avoidance_enabled = true`，并且相邻代理也都启用了避障；
2. 连接 `velocity_computed` 信号；
3. 在每个物理帧设置 `navigation_agent.velocity`；
4. 代理设置了有效的 `target_position`；
5. 所有代理在同一个导航地图（同一个 `World2D` / `World3D`）上；
6. `avoidance_layers` 与对方的 `avoidance_mask` 有交集。

另外两个最常见的错误：一是在 `_physics_process()` 里用期望速度直接 `move_and_slide()`，导致安全速度被绕过；二是在信号回调里再次设置 `target_position` 或调用可能触发重算的方法，造成递归和抖动。

---

## 五、完整可运行示例

下面做一个"20 个顾客交叉穿行"的最小演示：所有人从圆环一侧出发，目标是对面，必然在中间相遇。不开避障时会重叠成一团，开启避障后会自动分流行走。

### 5.1 场景结构

```text
Main (Node2D)                     ← 挂 crowd_demo.gd
├─ NavigationRegion2D             ← 画好可行走多边形并 Bake
├─ MovingBlocker (Node2D)         ← 挂 moving_blocker.gd
│   └─ NavigationObstacle2D
└─ CrowdAgent.tscn（实例 ×N）
    ├─ CollisionShape2D (CircleShape2D, 半径 14)
    ├─ Polygon2D 或 Sprite2D
    └─ NavigationAgent2D
```

搭建步骤：

1. 新建 2D 场景，添加 `NavigationRegion2D`，用导航多边形工具画出可行走区域（比如一间大厅），点击 **Bake NavigationPolygon**。
2. 新建 `CrowdAgent.tscn`，根节点用 `CharacterBody2D`，按上面的结构添加子节点，根节点挂 `crowd_agent.gd`。
3. 给 `CrowdAgent` 的 `CollisionShape2D` 设置圆形碰撞体，半径与避障半径一致。
4. 建议把代理的物理碰撞层设置为"只和墙碰撞"：代理层设为 2、掩码设为 1，墙体层为 1。这样代理之间由避障协调，墙体仍由物理引擎兜底，能显著减少挤压抖动。
5. 在 `Main` 上挂 `crowd_demo.gd`，把 `CrowdAgent.tscn` 拖进 `agent_scene`。
6. 运行后左键点击可行走区域，所有顾客会改去同一个新目标。

### 5.2 `crowd_agent.gd`

```gdscript
# crowd_agent.gd —— 挂在 CrowdAgent.tscn 的根节点 CharacterBody2D 上
extends CharacterBody2D

@export var movement_speed: float = 90.0
@export var body_radius: float = 14.0

@onready var navigation_agent: NavigationAgent2D = $NavigationAgent2D

func _ready() -> void:
	# —— 全局寻路参数 ——
	navigation_agent.path_desired_distance = 8.0
	navigation_agent.target_desired_distance = 12.0

	# —— 局部避障参数 ——
	navigation_agent.avoidance_enabled = true
	navigation_agent.radius = body_radius
	navigation_agent.neighbor_distance = 120.0
	navigation_agent.max_neighbors = 8
	navigation_agent.time_horizon_agents = 1.0
	navigation_agent.time_horizon_obstacles = 0.8
	navigation_agent.max_speed = movement_speed * 1.1
	navigation_agent.avoidance_layers = 1
	navigation_agent.avoidance_mask = 1
	navigation_agent.avoidance_priority = 0.5

	# 避障结果通过信号回传；必须连接，否则代理不会收到安全速度。
	navigation_agent.velocity_computed.connect(_on_velocity_computed)

	# 等导航地图完成首次同步后再设置目标点。
	_initialise.call_deferred()

func _initialise() -> void:
	await get_tree().physics_frame
	# 目标点至少要和当前位置相同，否则安全速度会一直是零向量。
	navigation_agent.target_position = global_position

func set_target(point: Vector2) -> void:
	navigation_agent.target_position = point

func _physics_process(_delta: float) -> void:
	if navigation_agent.is_navigation_finished():
		velocity = Vector2.ZERO
		move_and_slide()
		return

	var next_path_position := navigation_agent.get_next_path_position()
	var desired_velocity := global_position.direction_to(next_path_position) * movement_speed

	if navigation_agent.avoidance_enabled:
		# 把"我想怎么走"交给避障系统，本帧的移动留给信号回调。
		navigation_agent.velocity = desired_velocity
	else:
		_on_velocity_computed(desired_velocity)

func _on_velocity_computed(safe_velocity: Vector2) -> void:
	# 这里拿到的已经是避让过邻居与障碍的速度，直接用于移动。
	velocity = safe_velocity
	move_and_slide()
```

### 5.3 `crowd_demo.gd`

```gdscript
# crowd_demo.gd —— 挂在 Main (Node2D) 上
extends Node2D

@export var agent_scene: PackedScene
@export var agent_count: int = 20
@export var spawn_radius: float = 260.0

func _ready() -> void:
	# 等导航地图完成首次同步，避免目标点被判为不可达。
	await get_tree().physics_frame
	for index in agent_count:
		_spawn_agent(index)

func _spawn_agent(index: int) -> void:
	var angle := TAU * float(index) / float(agent_count)
	var spawn_point := Vector2(cos(angle), sin(angle)) * spawn_radius

	var agent := agent_scene.instantiate()
	add_child(agent)
	agent.global_position = _closest_point(spawn_point)
	# 目标放在圆环对面，所有人必然在中心相遇。
	agent.set_target(_closest_point(-spawn_point * 0.85))
	agent.add_to_group("agents")

func _unhandled_input(event: InputEvent) -> void:
	if not (event is InputEventMouseButton):
		return
	var mouse_event := event as InputEventMouseButton
	if mouse_event.button_index == MOUSE_BUTTON_LEFT and mouse_event.pressed:
		var target := _closest_point(get_global_mouse_position())
		for agent in get_tree().get_nodes_in_group("agents"):
			agent.set_target(target)

func _closest_point(point: Vector2) -> Vector2:
	# 把任意点吸附到导航地图上，避免生成不可达目标。
	return NavigationServer2D.map_get_closest_point(get_world_2d().navigation_map, point)
```

### 5.4 `moving_blocker.gd`

动态障碍用来演示"会动的推车"。注意：`NavigationObstacle2D` 的静态多边形（`vertices`）不能每帧移动重建，**动态障碍应使用 `radius` + `velocity`**。

```gdscript
# moving_blocker.gd —— 挂在 MovingBlocker (Node2D) 上
extends Node2D

@export var orbit_radius: float = 180.0
@export var angular_speed: float = 0.8
@export var obstacle_radius: float = 30.0

@onready var obstacle: NavigationObstacle2D = $NavigationObstacle2D

var _center: Vector2
var _angle: float = 0.0

func _ready() -> void:
	_center = global_position
	obstacle.avoidance_enabled = true
	obstacle.radius = obstacle_radius
	obstacle.avoidance_layers = 1

func _physics_process(delta: float) -> void:
	_angle += angular_speed * delta
	var next_position := _center + Vector2(cos(_angle), sin(_angle)) * orbit_radius
	# 先写入下一帧的位移速度，代理才能预测这个障碍要往哪走。
	obstacle.velocity = (next_position - global_position) / max(delta, 0.0001)
	global_position = next_position
```

到这里，你已经得到一个"全局寻路 + 局部避障 + 动态障碍"的可运行闭环。代理会沿路径前进，在相遇时各自侧身，绕过移动推车后再回到路径上。

---

## 六、调试：把"会不会撞"算给眼睛看

避障出问题时，光看角色乱走很难定位。可以在代理脚本里加一个教学用的速度障碍检测，把"当前相对速度是否会在 τ 秒内碰撞"算出来，用 `_draw()` 画线或改变颜色。

```gdscript
# 判断相对速度 rel_vel 是否会在 tau 秒内导致两圆相交
func will_collide(rel_pos: Vector2, rel_vel: Vector2, combined_radius: float, tau: float) -> bool:
	var speed_sq := rel_vel.length_squared()
	if speed_sq < 0.0001:
		return rel_pos.length() < combined_radius

	# 最近接近时刻（把射线投影到相对位置上）
	var t := -rel_pos.dot(rel_vel) / speed_sq
	t = clamp(t, 0.0, tau)
	return (rel_pos + rel_vel * t).length() < combined_radius
```

用法示例：遍历周围代理，计算 `rel_pos = other.position - position`、`rel_vel = velocity - other.velocity`，把会撞的邻居画成红色，不会撞的画成绿色。比盯着数字猜参数直观得多。

如果只想快速看一眼碰撞关系，也可以打开 `NavigationAgent2D` 的 `debug_enabled`，Godot 会在调试构建中可视化避障代理。

---

## 七、调参：让避障"像人"而不是"像机器人"

| 现象 | 可能原因 | 调整方向 |
|---|---|---|
| 所有人贴在一起、轻微重叠 | `radius` 小于实际身体 | 把 `radius` 调到与碰撞体一致或略大 |
| 提前很远就开始绕大圈 | `time_horizon_agents` 过大 | 降到 0.8~1.2 秒 |
| 到了窄口才急刹 | 预测时界太小或 `max_neighbors` 太小 | 适当增大时界与邻居数 |
| 一群人互相推挤、抖动 | 同时开启了代理间物理碰撞 | 代理之间交给避障，物理只挡墙 |
| 总有人直接穿过别人 | 对方没开避障、层级不匹配或不在同一地图 | 检查 `avoidance_enabled`、layer/mask、地图 |
| 安全速度一直是零 | 没有 `target_position`、没连信号或速度没每帧写入 | 逐条核对第四章的六个条件 |
| 高层代理被低层挡住 | 没设置优先级 | 给主角/Boss 更高的 `avoidance_priority` |

几条经验：

1. **`radius` 是身体，不是社交距离**。想让代理早点让路，调大 `time_horizon_*`，而不是盲目调大 `radius`。
2. **`max_speed` 必须覆盖真实速度**。如果父节点跑得比它快，避障算出的安全速度就不可信。
3. **优先级只适合少量特殊单位**。大量代理互相忽略会让优先级失去意义。
4. **窄门和走廊不要指望避障解决**。避障是软约束，狭窄空间需要配合物理碰撞、单向通行规则或寻路层的动态代价。
5. **避障层不要每帧改**。频繁改层会让代理之间的关系不断重置，产生抖动；需要临时失效时优先考虑优先级或目标点。

---

## 八、和已有 AI 系统怎么组合

局部避障不是一套完整的 AI，它只负责"怎么走"。把决策层接进来之后，结构会很清晰：

```text
行为树 / 状态机 / 效用 AI  →  决定"去哪里"（target_position）
              ↓
       寻路 / 流场 / 编队槽位  →  决定"大致沿哪条路"
              ↓
           RVO2 / ORCA       →  决定"这一帧用哪个速度"
              ↓
      CharacterBody2D 物理   →  决定"实际位移与贴墙"
```

- **状态机/行为树**：追击时把 `target_position` 设为玩家位置；逃跑时设为安全点。避障完全不用改。
- **流场寻路**：大规模单位共享目标时，流场负责全局方向，RVO 负责个体之间的让行，两者天然互补。
- **编队系统**：匈牙利算法决定"谁去哪个槽位"，RVO 负责成员在途中不互相穿模。
- **感知系统**：看见队友挡路时，可以通过提高优先级、临时改目标点来配合避障，而不是关掉避障硬挤。
- **AI LOD**：远处的代理可以降低更新频率甚至关闭避障；近处保留完整避障，是性价比很高的优化。

---

## 九、实践清单

- [ ] 先确认全局路径正确，再开避障；避障不能修复错误的导航网格。
- [ ] 代理与障碍都启用 `avoidance_enabled`，并连接 `velocity_computed`。
- [ ] 每个物理帧写入 `navigation_agent.velocity`，在回调里用 `safe_velocity` 移动。
- [ ] 设置有效的 `target_position`，否则安全速度恒为零。
- [ ] `radius` 与碰撞体半径一致，`max_speed` 不低于实际速度。
- [ ] 用 `avoidance_layers` / `avoidance_mask` 管理阵营，用 `avoidance_priority` 管理主角。
- [ ] 代理之间的物理碰撞尽量关闭，墙体碰撞保留。
- [ ] 动态障碍用 `radius` + `velocity`，静态多边形障碍不要每帧移动。
- [ ] 先调 `time_horizon`，再调 `neighbor_distance`，最后才动 `radius`。
- [ ] 用 `will_collide()` 或 `debug_enabled` 可视化验证，不要盲调。

局部避障的价值在于：它把"一群人如何自然地互相让路"从物理碰撞的暴力求解，变成了速度空间里的一次轻量优化。理解 VO → RVO → ORCA 这条演进线，你就不仅能调好 Godot 的参数，也能在需要时自己实现或替换一套避障逻辑。

---

## 延伸阅读

- Jur van den Berg 等：*Optimal Reciprocal Collision Avoidance*（ORCA 项目主页与论文）
  <https://gamma.cs.unc.edu/ORCA/>
- RVO2 Library：ORCA 的开源 C++ 实现，2D/3D 示例齐全
  <https://gamma.cs.unc.edu/RVO2/>
- Godot 官方文档：*Using NavigationObstacles*（静态/动态障碍、层级与烘焙）
  <https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationobstacles.html>
- Godot 类参考：*NavigationObstacle2D*
  <https://docs.godotengine.org/en/stable/classes/class_navigationobstacle2d.html>
- Godot 类参考：*NavigationObstacle3D*
  <https://docs.godotengine.org/en/stable/classes/class_navigationobstacle3d.html>
- Godot 类参考：*NavigationAgent2D*（`velocity_computed`、避障属性与调试选项）
  <https://docs.godotengine.org/en/stable/classes/class_navigationagent2d.html>
