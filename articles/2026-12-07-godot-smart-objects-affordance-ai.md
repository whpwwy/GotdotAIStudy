# Godot 4 智能物件（Smart Objects）实战：让场景里的物件自己教 NPC 怎么用

- **日期**：2026-12-07
- **主题**：Smart Objects / 智能物件 / Affordance / 需求驱动 AI / 槽位预约
- **引擎**：Godot 4.x（GDScript）
- **来源**：
  - [Designing NPCs with Smart Objects and Smart Environment — Toño Game Consultants](https://tonogameconsultants.com/smart-objects-smart-envioroment/)
  - [Using Behavior Objects to Manage Complexity in Virtual Worlds — arXiv:1508.00377](https://arxiv.org/abs/1508.00377)
  - [GARP: Real-Time Generative Agents on Local Hardware in a Game Engine — arXiv:2611.11064](https://arxiv.org/html/2611.11064v1)

## 一、为什么要把知识放进物件里？

写 NPC 行为时最常见的一种膨胀方式是：**所有逻辑都堆在 Agent 身上**。

```text
NPC 脚本：
  if 附近有床 and 累了: 去睡觉
  if 附近有椅子 and 累了: 坐下休息
  if 附近有冰箱 and 饿了: 拿食物
  if 附近有微波炉 and 有冷冻食品: 加热
  ...
```

每加一种可交互物件，就要回头改 NPC 的代码；每加一种 NPC，又要重新理解所有物件的用法。逻辑耦合、难维护，而且策划无法独立配置内容。

**Smart Objects（智能物件）** 反过来做：**物件自己携带交互规则**，Agent 只负责提出需求、查询候选、执行流程。

一个 Smart Object 通常声明三件事：

1. **需求/前置条件**：它能满足哪种需求（Rest、Hunger、Work…），需要什么条件；
2. **交互槽位**：NPC 应该站在哪里、朝向哪里；
3. **结果与耗时**：交互多久、产生什么效果、冷却多久。

这样 NPC 的代码可以长期不变，新增一张床、一把椅子、一台咖啡机，只是往场景里多放一个数据配置，而不是改 AI 大脑。这个思路在《模拟人生》里被大规模使用，也是 Unreal 的 Smart Objects、以及学术界的 Behavior Objects 的核心思想。

> 一句话概括：**不是让 NPC 学会所有东西，而是让世界告诉 NPC「你能对我做什么」。**

## 二、核心概念拆解

### 1. Affordance：物件提供“可做的事”

Affordance（可供性）描述的是“一个物件允许什么交互”。床提供 `sleep`，餐桌提供 `eat`，门提供 `open/breach`。

NPC 决策时不再问“我该干什么”，而是问：

```text
我当前最强烈的需求是什么？
世界上有哪些物件能满足这个需求？
哪个最划算（收益 / 距离 / 是否被占用）？
```

### 2. 槽位（Slot）：把“怎么用”也交给物件

一个物件常常能被多个 NPC 同时使用，比如长桌、双人床、掩体。物件应该自己定义若干 **交互槽位**：

- 槽位是相对物件的位置与朝向；
- NPC 预约一个空槽位，走到位再开始交互；
- 交互期间槽位被占用，别人不能抢。

这一步非常关键：它把“站位”这种空间知识从 NPC 的寻路代码里剥离出来，也让多个 NPC 自然共享同一个物件。

### 3. 预约与冷却：避免“一窝蜂”

如果只按“需求强度”选物件，十个饿了的 NPC 会同时冲向同一张餐桌。需要两条约束：

- **预约（Reservation）**：选中物件时立即占住一个槽位，其他 Agent 查询时看到剩余槽位减少；
- **冷却（Cooldown）**：一次交互结束后，物件短暂不可用，避免刚起身就被下一个人立刻占用，也能制造自然的节奏。

### 4. 它和 GOAP / Utility AI 是什么关系？

- **Utility AI** 解决“在多个行动里按分数选一个”；
- **GOAP / HTN** 解决“为了目标排列一串行动”；
- **Smart Objects** 解决“行动的知识放在哪里”。

三者是互补的：Smart Object 暴露的 `requirements + effects` 可以直接变成 GOAP 的 action；它的 `affordance_score` 可以作为 Utility 的一个输入项。本文用最轻量的“需求 × 收益 / 距离”评分来驱动选择，重点放在物件自描述与槽位预约这套架构上。

## 三、实战：一个会自己找床/找饭的小镇

目标：场景里放 2 张床（各 2 个槽位）、1 张餐桌（3 个槽位），再放 4 个 NPC。NPC 的 `rest` 或 `hunger` 需求会随时间上涨，涨到一定程度就自己去找对应物件、预约槽位、走过去、交互、释放槽位。

### 场景结构

最小可运行结构如下（不需要美术资源，全部用代码生成）：

```text
Demo (Node2D, main.gd)
├── SmartObject × 3   (Area2D + smart_object.gd)
│   ├── ColorRect      视觉
│   ├── Label          名称
│   └── Marker2D × N   交互槽位
└── SmartNPC × 4      (CharacterBody2D + npc.gd)
    ├── CollisionShape2D
    ├── ColorRect
    └── Label
```

### 代码 1：`smart_object.gd` —— 物件自带规则与槽位

```gdscript
extends Area2D
class_name SmartObject

signal slot_released(obj: SmartObject)

@export var display_name: String = "Bed"
@export var satisfies: StringName = &"rest"   # 能满足哪种需求
@export var affordance_score: float = 1.0     # 基础收益权重
@export var interaction_time: float = 2.5     # 交互耗时（秒）
@export var cooldown: float = 5.0             # 用完后的冷却（秒）

var _slots: Array[Marker2D] = []
var _owners: Array[int] = []                  # -1 表示空闲，否则是 agent id
var _cooldown_left: float = 0.0


func _ready() -> void:
	add_to_group("smart_objects")
	# 把子节点里的 Marker2D 当作交互槽位
	for child in get_children():
		if child is Marker2D:
			_slots.append(child)
			_owners.append(-1)


func _process(delta: float) -> void:
	if _cooldown_left > 0.0:
		_cooldown_left = maxf(0.0, _cooldown_left - delta)


func can_satisfy(need: StringName) -> bool:
	return need == satisfies


func is_available() -> bool:
	return _cooldown_left <= 0.0 and _free_slot_index() != -1


## 预约一个槽位：成功返回槽位的全局坐标，失败返回物件自身坐标。
func reserve_slot(agent_id: int) -> Vector2:
	var index := _free_slot_index()
	if index == -1:
		return global_position
	_owners[index] = agent_id
	return _slots[index].global_position


## 交互完成或放弃时调用，释放槽位并进入冷却。
func release_slot(agent_id: int) -> void:
	for i in _owners.size():
		if _owners[i] == agent_id:
			_owners[i] = -1
			_cooldown_left = cooldown
			slot_released.emit(self)
			return


func _free_slot_index() -> int:
	for i in _owners.size():
		if _owners[i] == -1:
			return i
	return -1


## 便捷工厂：代码生成一个带槽位和可视化的智能物件。
static func create(obj_name: String, need: StringName, pos: Vector2, slot_count: int) -> SmartObject:
	var obj := SmartObject.new()
	obj.display_name = obj_name
	obj.satisfies = need
	obj.position = pos

	var body := ColorRect.new()
	body.size = Vector2(80, 50)
	body.position = -body.size / 2.0
	body.color = Color(0.25, 0.55, 0.95) if need == &"rest" else Color(0.95, 0.6, 0.2)
	obj.add_child(body)

	var label := Label.new()
	label.text = obj_name
	label.position = Vector2(-36, -70)
	obj.add_child(label)

	for s in slot_count:
		var marker := Marker2D.new()
		var angle := TAU * float(s) / float(slot_count)
		marker.position = Vector2(cos(angle), sin(angle)) * 72.0
		obj.add_child(marker)

	return obj
```

要点：`_ready()` 自动把 `Marker2D` 收集成槽位，所以策划只要在物件下面摆几个 Marker，就能定义“能站几个人、站哪”。

### 代码 2：`npc.gd` —— 需求驱动的 Agent

```gdscript
extends CharacterBody2D
class_name SmartNPC

@export var move_speed: float = 170.0
@export var need_rise_per_sec: float = 0.07
@export var interact_need: StringName = &"rest"

var needs := {&"rest": 0.0, &"hunger": 0.0}
var _state: String = "idle"
var _target: SmartObject = null
var _slot_position: Vector2
var _agent_id: int = 0
var _move_timeout: float = 0.0
var _interact_left: float = 0.0

@onready var _label: Label = $Label


func _ready() -> void:
	_agent_id = get_instance_id()
	add_to_group("npcs")


func _physics_process(delta: float) -> void:
	_tick_needs(delta)

	match _state:
		"idle":
			_choose_object()
		"moving":
			_move_to_target(delta)
		"interacting":
			_tick_interaction(delta)

	_update_label()


func _tick_needs(delta: float) -> void:
	for key in needs.keys():
		needs[key] = minf(1.0, needs[key] + need_rise_per_sec * delta)


## 在全部智能物件里选“收益 / 代价”最高、且还有空槽位的一个。
func _choose_object() -> void:
	var urgency: float = needs.get(interact_need, 0.0)
	if urgency < 0.35:
		return

	var best: SmartObject = null
	var best_score: float = 0.0

	for node in get_tree().get_nodes_in_group("smart_objects"):
		var obj := node as SmartObject
		if obj == null or not obj.can_satisfy(interact_need) or not obj.is_available():
			continue

		var dist := global_position.distance_to(obj.global_position)
		# 收益越高越想去，距离越远越不想去；300 是距离的半衰尺度
		var score := urgency * obj.affordance_score / (1.0 + dist / 300.0)
		if score > best_score:
			best_score = score
			best = obj

	if best == null:
		return

	# 关键：先预约槽位，再去寻路，避免两个 NPC 抢同一个位置
	_target = best
	_slot_position = best.reserve_slot(_agent_id)
	_move_timeout = 6.0
	_state = "moving"


func _move_to_target(delta: float) -> void:
	if _target == null:
		_state = "idle"
		return

	_move_timeout -= delta
	if _move_timeout <= 0.0:
		_abort()   # 卡住就释放槽位，避免“占着茅坑不拉屎”
		return

	var to_slot := _slot_position - global_position
	if to_slot.length() < 8.0:
		velocity = Vector2.ZERO
		_interact_left = _target.interaction_time
		_state = "interacting"
		return

	velocity = to_slot.normalized() * move_speed
	move_and_slide()


func _tick_interaction(delta: float) -> void:
	velocity = Vector2.ZERO
	_interact_left -= delta
	if _interact_left > 0.0:
		return

	needs[interact_need] = 0.0
	_target.release_slot(_agent_id)
	_target = null
	_state = "idle"


func _abort() -> void:
	if _target != null:
		_target.release_slot(_agent_id)
		_target = null
	_state = "idle"


func _update_label() -> void:
	if _label != null:
		_label.text = "%s\n%s %.2f" % [_state, interact_need, needs.get(interact_need, 0.0)]


## 便捷工厂：代码生成一个带碰撞与标签的 NPC。
static func create(pos: Vector2) -> SmartNPC:
	var npc := SmartNPC.new()
	npc.position = pos

	var shape := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 14.0
	shape.shape = circle
	npc.add_child(shape)

	var body := ColorRect.new()
	body.size = Vector2(28, 28)
	body.position = Vector2(-14, -14)
	body.color = Color(0.9, 0.3, 0.3)
	npc.add_child(body)

	var label := Label.new()
	label.name = "Label"
	label.position = Vector2(-40, 20)
	label.add_theme_font_size_override("font_size", 11)
	npc.add_child(label)

	return npc
```

### 代码 3：`main.gd` —— 一键生成可运行 Demo

把下面脚本挂在一个空的 `Node2D` 根节点上，直接运行即可：

```gdscript
extends Node2D


func _ready() -> void:
	# 2 张床（rest），各 2 个槽位；1 张餐桌（hunger），3 个槽位
	add_child(SmartObject.create("Bed A", &"rest", Vector2(220, 220), 2))
	add_child(SmartObject.create("Bed B", &"rest", Vector2(760, 220), 2))
	add_child(SmartObject.create("Table", &"hunger", Vector2(490, 520), 3))

	# 交替分配需求，让场景里有人睡觉、有人吃饭
	var plan: Array[StringName] = [&"rest", &"hunger", &"rest", &"hunger"]
	for i in plan.size():
		var npc := SmartNPC.create(Vector2(140 + i * 200, 660))
		npc.interact_need = plan[i]
		npc.needs[plan[i]] = randf_range(0.3, 0.6)
		add_child(npc)

	var cam := Camera2D.new()
	cam.position = Vector2(490, 440)
	add_child(cam)
	cam.make_current()
```

运行后会看到：红色小方块各自走向床或餐桌，在槽位附近停下，交互后需求清零，然后物件的槽位被释放并进入冷却。把床的 `affordance_score` 调高或把餐桌移到更远，选择结果会立刻改变——这就是数据驱动的意义。

如果你已经有 `NavigationRegion2D`，只需把 `_move_to_target()` 里的直线移动换成 `NavigationAgent2D`：

```gdscript
nav_agent.target_position = _slot_position
velocity = (nav_agent.get_next_path_position() - global_position).normalized() * move_speed
move_and_slide()
```

“选物件 + 预约槽位”的逻辑完全不用改。

## 四、实践要点

1. **物件只描述“我能提供什么”，不描述“谁该来”**。NPC 的偏好、需求权重应放在 Agent 或全局配置里，否则物件会反向依赖具体 NPC，失去复用性。
2. **预约时机要早**。在决定目标的那一刻就占槽位，而不是走到跟前才占；否则最后一段路会出现“撞车”和来回抖动。
3. **一定要有释放路径**。交互完成、超时、死亡、场景切换都要 `release_slot()`，最好用 `slot_released` 信号或统一的状态退出函数兜底。
4. **冷却按物件还是按槽位，取决于玩法**。本文用物件级冷却（实现简单）；如果双人床希望两人互不影响，应改成每个槽位独立冷却。
5. **评分函数保持简单、可调**。`urgency × score / (1 + dist / scale)` 足够撑起原型；需要更细的决策时，再把距离、路径长度、物件质量、拥挤度拆成独立 Consideration，交给 Utility AI。
6. **中文 Label 需要字体**。示例里的物件名用英文是为了避免默认字体缺少中文字形；正式项目请挂载包含 CJK 的 `FontFile`。
7. **让策划可视化编辑**。把 `SmartObject` 做成场景、槽位用 `Marker2D` 摆放，比在代码里写死坐标更符合这套架构的初衷。进一步可以把 `satisfies`、`interaction_time` 等抽成自定义 `Resource`，让同一类物件共享配置。

## 五、延伸阅读

- [Designing NPCs with Smart Objects and Smart Environment](https://tonogameconsultants.com/smart-objects-smart-envioroment/)：从《模拟人生》《F.E.A.R.》到门破战术，讲 Smart Objects 与 Smart Environment 的分工。
- [Using Behavior Objects to Manage Complexity in Virtual Worlds (arXiv:1508.00377)](https://arxiv.org/abs/1508.00377)：把 Smart Object 扩展为 Behavior Objects，讨论大型开放世界里如何封装行为、控制脚本复杂度。
- [GARP: Real-Time Generative Agents on Local Hardware in a Game Engine (arXiv:2611.11064)](https://arxiv.org/html/2611.11064v1)：在游戏引擎中用 affordance filtering 从大量可交互物中筛出候选，与本文的评分思路一致。
- [Godot Docs — Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)：把物件配置抽成自定义 Resource 的官方参考。
- [Godot Docs — Groups](https://docs.godotengine.org/en/stable/tutorials/scripting/groups.html)：本文用 `get_nodes_in_group("smart_objects")` 做全局查询，这里是对应的机制说明。
