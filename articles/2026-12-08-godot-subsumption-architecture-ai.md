# Godot 4 包容架构（Subsumption Architecture）实战：用分层行为与抑制信号做涌现式敌人 AI

- **日期**：2026-12-08
- **主题**：Subsumption Architecture / 包容架构 / 分层行为 / 行为抑制 / 行为禁止 / 反应式 AI / 涌现行为
- **引擎**：Godot 4.x（GDScript）
- **来源**：
  - [A Robust Layered Control System For A Mobile Robot — Rodney A. Brooks, 1986](https://www.robolabo.etsit.upm.es/asignaturas/lari/papers/Brooks86RobustLayeredControl.pdf)
  - [6.189 Lecture 10: Arbitration / Behavior-Based AI — MIT CSAIL](https://courses.csail.mit.edu/6.189/fall2005/pub/lectures/Releases/2005_10_12_lecture10_arbitrationv4_6up.pdf)
  - [Video Game AI — University of Alaska Anchorage](https://cse.uaa.alaska.edu/~afkjm/cs405/handouts/videogameAI.pdf)
  - [Robot Architectures: Reactive Systems — Brown CS148](https://cs.brown.edu/people/tdean/courses/cs148/02/architectures.html)

## 一、为什么还要学一个 1986 年的老架构？

行为树、状态机、GOAP、Utility AI 都有自己的“大脑”：它们维护一个世界状态，评估条件，选择或规划动作。**包容架构（Subsumption Architecture）** 走的是完全相反的路子——它几乎不维护世界模型，而是让一组**独立、并行的行为层**直接依据传感器数据产生动作，再用一套很简单的**优先级仲裁**决定谁说了算。

Rodney Brooks 在 1986 年的论文里提出这套架构，用来控制移动机器人。它的核心主张是：

> 智能不需要一个中心化的世界模型，也不需要先感知、再建模、最后规划。把简单行为一层层叠加起来，系统自然会长出更复杂的能力。

这话听起来很学术，但对游戏 AI 非常实用：

- 敌人不需要知道“我在巡逻还是追击”，只需要每帧回答“我现在最该做什么”；
- 每一层都很小、很好写、很好测；
- 新加一种行为，只需要插一层，不用改旧逻辑；
- 低层行为永远在兜底，所以 AI 不会因为高层出错而“发呆”。

本文会在 Godot 4 里实现一个完整的 2D 敌人：**眩晕 > 避障 > 攻击 > 追击 > 漫游** 五层包容结构。所有行为并行计算，由仲裁器选出当前生效的一层。

## 二、核心概念拆解

### 1. 层级 = 能力等级（Levels of Competence）

Brooks 的构建方式非常工程化：

1. 先写一个能完成最低级能力的完整系统（比如“别撞墙”），彻底调通；
2. 在这个系统之上再加一层，实现更高一级能力（比如“朝目标走”）；
3. 新层可以读取低层的传感器数据，也可以**抑制**低层的输出；
4. 永远不破坏已经调通的低层。

所以每一层不是“状态”，而是**一种能力**。层数越多，整体能力越强，但每一层本身还是简单行为。

### 2. 抑制（Suppress）与禁止（Inhibit）

这是包容架构最容易被忽略、也最值得学的部分。Brooks 在底层用“线”连接行为模块，并在线上放了两种仲裁器：

- **Suppressor（抑制器）**：高层把自己的输出**替换**掉低层的输出。比如“攻击”层接管移动，让敌人停下来开火。
- **Inhibitor（禁止器）**：高层**切断**低层的信号，但自己不提供替代动作。比如“眩晕”层直接切断运动输出，敌人自然刹停。

两者在代码里往往只差一个分支，但语义不同：

| 仲裁方式 | 低层输出 | 高层是否提供新动作 | 典型场景 |
|---|---|---|---|
| Suppress（抑制） | 被替换 | 是 | 攻击时停下、避障时改道 |
| Inhibit（禁止） | 被切断 | 否 | 眩晕、冻结、剧情锁操作 |

原始实现还带有时间常数，让抑制信号不是瞬间跳变，而是平滑接管。游戏里可以用插值或加速度来近似。

### 3. 优先级：生存 > 战斗 > 日常

Brooks 的层是“能力递增”的，但游戏 AI 更常按**生存优先级**排序：

```text
优先级高
  ┌──────────────────────────────┐
  │ 100  Stun    眩晕：禁止移动    │  ← 最高优先，切断一切
  │  90  Avoid   避障：别撞墙      │  ← 生存兜底
  │  80  Attack  攻击：停下开火    │
  │  60  Chase   追击：朝玩家移动  │
  │  20  Wander  漫游：随机走动    │  ← 永远可用，保证不站桩
  └──────────────────────────────┘
优先级低
```

每帧从高到低询问每一层“你现在激活吗”，**第一个激活的层获胜**。这就是最朴素的包容仲裁。

### 4. 它和 FSM / 行为树 / Utility AI 的区别

| 架构 | 核心机制 | 优点 | 代价 |
|---|---|---|---|
| FSM | 状态 + 转换条件 | 直观、可控 | 状态爆炸、转换连线难维护 |
| 行为树 | 树形组合 + tick | 模块化、可复用 | 需要设计树结构，调试成本高 |
| Utility AI | 给所有行为打分 | 决策连续、易调参 | 需要设计评分函数 |
| **包容架构** | **并行行为 + 优先级仲裁** | **极简、鲁棒、涌现感强** | **难以同时融合多个行为** |

包容架构不擅长“边追边躲”这种需要**混合**的动作。它的强项是：行为之间是**互斥接管**关系，且低层必须永远可靠。典型的例子是“巡逻中听到枪声 → 追击 → 进入攻击距离停下开火 → 被击中眩晕 → 恢复后继续”。这条链用包容架构写出来非常短。

## 三、实战：五层包容敌人

目标：做一个 2D 敌人，具备漫游、发现玩家后追击、进入距离后停下攻击、撞墙前自动避障、被眩晕时停住的能力。行为之间没有显式状态转换，全部由仲裁器每帧决定。

### 场景结构

最小可运行结构如下（也可以全部用代码生成，见代码 2）：

```text
Enemy (CharacterBody2D + subsumption_enemy.gd)
├── CollisionShape2D      CircleShape2D，半径 14
├── ColorRect             28×28，纯色占位
├── ForwardRay (RayCast2D) target_position = (46, 0)
├── LeftRay    (RayCast2D) target_position = (38, -16)
└── RightRay   (RayCast2D) target_position = (38, 16)
```

三个射线都开启 `enabled`，碰撞遮罩包含墙体所在的物理层。敌人自身会朝移动方向旋转，所以射线只需在局部坐标里朝前摆放。

### 代码 1：`subsumption_enemy.gd` —— 行为层 + 仲裁器

```gdscript
extends CharacterBody2D
class_name SubsumptionEnemy

signal attacked(direction: Vector2)

@export var speed: float = 160.0
@export var detect_radius: float = 260.0
@export var attack_range: float = 46.0
@export var attack_cooldown: float = 0.8
@export var wander_radius: float = 220.0

@onready var forward_ray: RayCast2D = $ForwardRay
@onready var left_ray: RayCast2D = $LeftRay
@onready var right_ray: RayCast2D = $RightRay

var player: Node2D = null
var home: Vector2 = Vector2.ZERO
var stun_time: float = 0.0

var _layers: Array = []
var _attack_timer: float = 0.0
var _facing: Vector2 = Vector2.RIGHT


func _ready() -> void:
	home = global_position
	_layers = [
		StunLayer.new(),
		AvoidLayer.new(),
		AttackLayer.new(),
		ChaseLayer.new(),
		WanderLayer.new(),
	]
	# 高优先级在前：仲裁时第一个激活的层获胜
	_layers.sort_custom(func(a, b): return a.priority > b.priority)


func rays() -> Array:
	return [forward_ray, left_ray, right_ray]


func _physics_process(delta: float) -> void:
	if _attack_timer > 0.0:
		_attack_timer -= delta
	if stun_time > 0.0:
		stun_time = maxf(0.0, stun_time - delta)

	if player == null or not is_instance_valid(player):
		player = get_tree().get_first_node_in_group("player")

	var cmd := _arbitrate(delta)

	if cmd.get("mode", "") == "suppress":
		velocity = cmd.get("velocity", Vector2.ZERO)
	else:
		# inhibit 或无人接管：切断动力，平滑刹停
		velocity = velocity.move_toward(Vector2.ZERO, speed * 6.0 * delta)

	move_and_slide()

	var face: Vector2 = cmd.get("facing", Vector2.ZERO)
	if face.length_squared() > 0.001:
		_facing = face.normalized()
		rotation = lerp_angle(rotation, _facing.angle(), 10.0 * delta)


## 从高优先级到低优先级，返回第一个激活层的行为指令。
func _arbitrate(delta: float) -> Dictionary:
	for layer in _layers:
		var cmd: Dictionary = layer.evaluate(self, delta)
		if cmd.get("active", false):
			return cmd
	return {"active": false}


func try_attack(direction: Vector2) -> void:
	if _attack_timer > 0.0:
		return
	_attack_timer = attack_cooldown
	attacked.emit(direction)


# ---------------------------------------------------------------- 行为层

## 所有行为层的基类：只负责“我现在是否激活，以及我要输出什么”。
class Layer:
	var priority: int
	var layer_name: String

	func _init(p: int, n: String) -> void:
		priority = p
		layer_name = n

	func evaluate(_agent, _delta: float) -> Dictionary:
		return {"active": false}


## 100：眩晕。只禁止低层输出，不提供新动作。
class StunLayer extends Layer:
	func _init() -> void:
		super(100, "Stun")

	func evaluate(agent, _delta: float) -> Dictionary:
		if agent.stun_time <= 0.0:
			return {"active": false}
		return {"active": true, "mode": "inhibit", "velocity": Vector2.ZERO}


## 90：避障。读取三根射线，沿碰撞法线推开，并加一点切向分量避免正对墙抖动。
class AvoidLayer extends Layer:
	func _init() -> void:
		super(90, "Avoid")

	func evaluate(agent, _delta: float) -> Dictionary:
		var push := Vector2.ZERO
		var danger := 0.0

		for ray in agent.rays():
			ray.force_raycast_update()
			if not ray.is_colliding():
				continue
			var reach: float = ray.target_position.length()
			var dist: float = ray.global_position.distance_to(ray.get_collision_point())
			var closeness: float = 1.0 - clampf(dist / reach, 0.0, 1.0)
			push += ray.get_collision_normal() * (0.4 + closeness)
			danger = maxf(danger, closeness)

		if danger <= 0.05:
			return {"active": false}

		var dir := push.normalized()
		if dir == Vector2.ZERO:
			dir = -agent._facing

		# 纯法线只能“顶回去”，加切向分量才能沿着墙滑走
		var tangent := Vector2(-dir.y, dir.x)
		if agent._facing.dot(tangent) < 0.0:
			tangent = -tangent
		dir = (dir + tangent * 0.6).normalized()

		return {
			"active": true,
			"mode": "suppress",
			"velocity": dir * agent.speed,
			"facing": dir,
		}


## 80：攻击。进入攻击距离后接管移动，停下并开火。
class AttackLayer extends Layer:
	func _init() -> void:
		super(80, "Attack")

	func evaluate(agent, _delta: float) -> Dictionary:
		if agent.player == null:
			return {"active": false}

		var to: Vector2 = agent.player.global_position - agent.global_position
		if to.length() > agent.attack_range:
			return {"active": false}

		var dir := to.normalized()
		agent.try_attack(dir)
		return {
			"active": true,
			"mode": "suppress",
			"velocity": Vector2.ZERO,
			"facing": dir,
		}


## 60：追击。玩家进入侦测半径后朝其移动。
class ChaseLayer extends Layer:
	func _init() -> void:
		super(60, "Chase")

	func evaluate(agent, _delta: float) -> Dictionary:
		if agent.player == null:
			return {"active": false}

		var to: Vector2 = agent.player.global_position - agent.global_position
		if to.length() > agent.detect_radius:
			return {"active": false}

		return {
			"active": true,
			"mode": "suppress",
			"velocity": to.normalized() * agent.speed,
			"facing": to,
		}


## 20：漫游。永远激活，作为兜底行为；离开出生点太远时往回拐。
class WanderLayer extends Layer:
	var _dir: Vector2 = Vector2.RIGHT

	func _init() -> void:
		super(20, "Wander")

	func evaluate(agent, delta: float) -> Dictionary:
		# 随机游走：每帧转一点点，方向连续而不是乱跳
		_dir = _dir.rotated(randf_range(-1.2, 1.2) * delta)

		var to_home: Vector2 = agent.home - agent.global_position
		if to_home.length() > agent.wander_radius:
			_dir = _dir.lerp(to_home.normalized(), 0.35).normalized()

		return {
			"active": true,
			"mode": "suppress",
			"velocity": _dir * agent.speed * 0.45,
			"facing": _dir,
		}
```

几个关键点：

- 每个 `evaluate()` 都只回答两个问题：**是否激活**、**输出什么**。层与层之间不直接调用，也不共享状态。
- `StunLayer` 返回 `inhibit`，仲裁器只切断动力，让 `move_toward` 负责平滑减速；`AttackLayer` 返回 `suppress`，用 `Vector2.ZERO` 直接接管速度。
- 避障层优先级 90，高于追击。也就是说，**追得再急也得先绕墙**。这正是包容架构“低层兜底”的体现。
- `WanderLayer` 永远激活，因此敌人不会出现“所有层都不激活、原地发呆”的空档。

### 代码 2：`main.gd` —— 一键生成可运行 Demo

把下面的脚本挂在一个空的 `Node2D` 上即可运行。它会用代码生成四面墙、一根内墙、一个静止的玩家和一个敌人。

```gdscript
extends Node2D


func _ready() -> void:
	# 外墙
	_make_wall(Vector2(0, -200), Vector2(1000, 40))
	_make_wall(Vector2(0, 200), Vector2(1000, 40))
	_make_wall(Vector2(-500, 0), Vector2(40, 400))
	_make_wall(Vector2(500, 0), Vector2(40, 400))
	# 内墙：挡住直线追击，逼敌人绕行
	_make_wall(Vector2(0, 0), Vector2(40, 220))

	_make_player(Vector2(-260, 0))
	var enemy := _make_enemy(Vector2(260, 0))
	enemy.attacked.connect(_on_enemy_attacked)

	var cam := Camera2D.new()
	add_child(cam)
	cam.make_current()


func _physics_process(_delta: float) -> void:
	# 演示眩晕：按空格让所有敌人眩晕 1 秒
	if Input.is_action_just_pressed("ui_accept"):
		for node in get_tree().get_nodes_in_group("enemies"):
			node.stun_time = 1.0


func _make_wall(center: Vector2, size: Vector2) -> void:
	var body := StaticBody2D.new()
	body.position = center

	var shape := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = size
	shape.shape = rect
	body.add_child(shape)

	var visual := ColorRect.new()
	visual.size = size
	visual.position = -size / 2.0
	visual.color = Color(0.22, 0.24, 0.3)
	body.add_child(visual)

	add_child(body)


func _make_player(pos: Vector2) -> void:
	var body := CharacterBody2D.new()
	body.position = pos

	var shape := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 14.0
	shape.shape = circle
	body.add_child(shape)

	var visual := ColorRect.new()
	visual.size = Vector2(28, 28)
	visual.position = Vector2(-14, -14)
	visual.color = Color(0.2, 0.8, 1.0)
	body.add_child(visual)

	add_child(body)
	body.add_to_group("player")


func _make_enemy(pos: Vector2) -> SubsumptionEnemy:
	var enemy := SubsumptionEnemy.new()
	enemy.position = pos

	var shape := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 14.0
	shape.shape = circle
	enemy.add_child(shape)

	var visual := ColorRect.new()
	visual.size = Vector2(28, 28)
	visual.position = Vector2(-14, -14)
	visual.color = Color(0.95, 0.35, 0.35)
	enemy.add_child(visual)

	# 代码创建三根射线，名称必须与脚本里的 $ForwardRay 等一致
	for ray_name in ["ForwardRay", "LeftRay", "RightRay"]:
		var ray := RayCast2D.new()
		ray.name = ray_name
		ray.enabled = true
		enemy.add_child(ray)

	enemy.get_node("ForwardRay").target_position = Vector2(46, 0)
	enemy.get_node("LeftRay").target_position = Vector2(38, -16)
	enemy.get_node("RightRay").target_position = Vector2(38, 16)

	add_child(enemy)
	enemy.add_to_group("enemies")
	return enemy


func _on_enemy_attacked(direction: Vector2) -> void:
	print("enemy fires toward ", direction)
```

运行后可以看到完整的行为切换过程：

1. 敌人先在出生点附近随机漫游；
2. 玩家进入 260 像素侦测半径后，追击层接管，敌人朝玩家直冲；
3. 撞上内墙时，避障层优先级更高，敌人沿墙滑行绕开；
4. 进入 46 像素攻击距离后，攻击层接管，敌人停下并每 0.8 秒触发一次 `attacked`；
5. 按空格把 `stun_time` 设为 1 秒，眩晕层用 `inhibit` 切断移动，敌人平滑刹停，之后自动恢复。

整个过程中，**没有任何一行“从巡逻切换到追击”的状态转换代码**。行为切换完全由每帧的优先级仲裁涌现出来。

## 四、实践要点

1. **先调低层，再加高层**。包容架构的可靠性来自“每一层单独可验证”。先把避障调稳，再追加追击；否则出问题时你无法判断是感知、仲裁还是避障的锅。
2. **优先级按“失败代价”排，而不是按“行为高级程度”排**。撞墙的代价高于打不到玩家，所以避障在攻击之上；眩晕是外部强制状态，所以最高。这个顺序一旦确定，行为冲突就基本消失了。
3. **明确每一层是 suppress 还是 inhibit**。需要提供替代动作的用 suppress（攻击停下、避障改道）；只需要“冻结”的用 inhibit（眩晕、过场、对话锁操作）。混用会让减速手感变得难以解释。
4. **保持层内少状态**。本文只有 `WanderLayer` 保存了一个方向向量。层内状态越多，越接近状态机，也就越难推理。需要复杂记忆时，考虑把记忆放进黑板，而不是散落在各层。
5. **仲裁结果要可观测**。开发期把获胜层的 `layer_name` 打在敌人头顶，或者在 `_arbitrate()` 里记录最近 10 帧的获胜层。包容架构的 bug 多半是“某层意外一直激活”，可视化能立刻定位。
6. **射线数量要克制**。三根射线已经能覆盖大部分 2D 避障；每帧对大量敌人调用 `force_raycast_update()` 会有成本。敌人多时，可以用时间切片降低避障层的更新频率，或改用 `NavigationAgent2D` 的避障。
7. **纯包容不擅长动作混合**。“边追边躲”在严格的优先级仲裁下会变成“要么追、要么躲”。如果需要平滑混合，可以在仲裁之后再加一层加权融合，或者直接换用 Context Steering / 局部避障方案。
8. **感知要加视线判断**。本文的追击层只看距离，隔墙也会追。正式项目应在 `ChaseLayer` 里加一次 `RayCast2D` 视线检测，或复用已有的感知系统，避免敌人隔墙“透视”。

## 五、延伸阅读

- [A Robust Layered Control System For A Mobile Robot（Brooks, 1986）](https://www.robolabo.etsit.upm.es/asignaturas/lari/papers/Brooks86RobustLayeredControl.pdf)：包容架构的原始论文，包含 Suppressor / Inhibitor 与分层能力的完整定义。
- [MIT 6.189 Lecture 10: Arbitration](https://courses.csail.mit.edu/6.189/fall2005/pub/lectures/Releases/2005_10_12_lecture10_arbitrationv4_6up.pdf)：用 Augmented Finite State Machine 描述行为层，并讲解仲裁网络怎么连线。
- [Video Game AI（UAA CS405）](https://cse.uaa.alaska.edu/~afkjm/cs405/handouts/videogameAI.pdf)：把包容架构放进游戏 AI 语境，给出“巡逻 / 攻击 / 补给 / 生存”四层示例。
- [Robot Architectures: Reactive Systems（Brown CS148）](https://cs.brown.edu/people/tdean/courses/cs148/02/architectures.html)：从反应式系统角度解释“高层如何抑制低层输入”，适合和本文的代码对照阅读。
- [Godot Docs — RayCast2D](https://docs.godotengine.org/en/stable/classes/class_raycast2d.html)：本文避障层用到的射线 API，包括 `force_raycast_update()` 与碰撞法线。
