# Godot 4 模糊逻辑 AI 实战：用隶属度与规则库让敌人做出「连续」决策

- **日期**：2026-12-04
- **引擎版本**：Godot 4.x（GDScript）
- **主题关键词**：模糊逻辑、Fuzzy Logic、隶属函数、隶属度、模糊化、模糊推理、去模糊化、语言变量
- **来源链接**：
  - [How Spreadsheets Power Civilian AI in Watch Dogs 2（Gamasutra）](https://www.gamasutra.com/design/how-spreadsheets-power-civilian-ai-in-watch-dogs-2)
  - [DM842 Computer Game Programming: AI Lecture 7 — Decision Making（SDU）](https://www.imada.sdu.dk/u/rolf/Edu/DM842/E17/lec7.pdf)
  - [A Hybrid Fuzzy ANN System for Agent Adaptation in a First Person Shooter（Wiley）](https://onlinelibrary.wiley.com/doi/full/10.1155/2008/432365)
  - [Implementation of Fuzzy Logic Algorithm to Improve NPC Decision-Making in 2D Adventure Games](https://mail.ioinformatic.org/index.php/JAIEA/article/download/1175/843/3303)
  - [走进「程度」——模糊逻辑（博客园）](https://www.cnblogs.com/OwlCat/p/19368545)

---

## 一、为什么敌人总是「非黑即白」

用状态机写敌人 AI 时，我们常写下这样的阈值：

```gdscript
if distance < 200.0:
    state = "chase"
else:
    state = "patrol"
```

问题在于：距离从 200.1 变成 199.9 的瞬间，敌人会从「巡逻」突然切到「追击」，行为生硬；而当生命值、距离、威胁度等多个因素同时参与决策时，硬编码的 `if/else` 会迅速膨胀成一棵难以维护的判断树。

**模糊逻辑（Fuzzy Logic）** 提供了另一种思路：不再问「距离算不算近」这种非真即假的问题，而是问「距离有多近」。它把精确数值转换成 0～1 之间的**隶属度（Degree of Membership）**，再通过一组自然语言式的规则做推理，最终得到一个平滑、可解释的决策结果。

这套方法在商业游戏中并不罕见。例如《看门狗 2》的平民 AI 就用类似模糊逻辑的「反应矩阵」来权衡性格、事件与情境，让 NPC 的反应呈现连续过渡，而不是机械跳变。

---

## 二、核心概念：五个关键词

### 1. 模糊集合与隶属度

经典集合中，一个元素要么属于集合，要么不属于。模糊集合允许「部分属于」：

- `distance = 150` 对「近」的隶属度可能是 `0.6`；
- 对「中」的隶属度可能是 `0.4`；
- 对「远」的隶属度可能是 `0.0`。

这些值由**隶属函数**计算，常见形状有三角形、梯形和肩形（S 形）。

### 2. 语言变量

把输入组织成人类可读的变量，例如：

- 距离：`近 / 中 / 远`
- 生命值：`低 / 中 / 高`

每个语言变量由若干模糊集合组成。

### 3. 模糊化（Fuzzification）

把精确输入（如 `distance = 150.0`）送入隶属函数，得到各模糊集合的隶属度。这一步是「精确值 → 模糊值」。

### 4. 模糊推理（Inference）

用规则连接输入与输出，例如：

> 如果 生命值高 且 距离近，则 攻击。

「且」通常用 `min` 实现，「或」用 `max` 实现。每条规则的触发强度等于其前提条件隶属度的最小值。

### 5. 去模糊化（Defuzzification）

把模糊结果还原成游戏可用的精确值。常见方法：

- **加权平均 / 单点法（Sugeno）**：`Σ(规则强度 × 输出常数) / Σ规则强度`，实现简单、性能好；
- **质心法（Centroid）**：对输出隶属函数做面积积分，结果更平滑，但计算量更大；
- **最大平均值（MoM）**：取隶属度最大处的平均值。

本文采用「动作取最大强度 + 速度做加权平均」的混合方案：动作是离散的，但移动速度是连续的，敌人不会在状态切换时突然变速。

---

## 三、输入、输出与规则表设计

### 输入

| 语言变量 | 取值范围 | 模糊集合 |
|---|---|---|
| 距离 `distance` | 0 ～ 520 px | 近 / 中 / 远 |
| 生命值比例 `health_ratio` | 0 ～ 1 | 低 / 中 / 高 |

### 输出

| 动作 | 含义 | 速度常数 |
|---|---|---|
| `attack` | 站定攻击 | 0 |
| `chase` | 追击玩家 | 120 ～ 150 |
| `retreat` | 远离玩家 | 150 ～ 160 |
| `patrol` | 无目标游荡 | 80 ～ 90 |

### 规则库

| 生命值 | 距离 | 动作 | 速度 |
|---|---|---|---|
| 高 | 近 | attack | 0 |
| 高 | 中 | chase | 130 |
| 高 | 远 | chase | 150 |
| 中 | 近 | attack | 0 |
| 中 | 中 | chase | 120 |
| 中 | 远 | chase | 140 |
| 低 | 近 | retreat | 160 |
| 低 | 中 | retreat | 150 |
| 低 | 远 | patrol | 80 |

规则表本身就是最好的设计文档：策划可以直接读懂「为什么残血时敌人会跑」，程序也不需要再写一堆嵌套分支。

---

## 四、完整可运行代码

将下面的脚本保存为 `fuzzy_enemy.gd`，挂在一个 `CharacterBody2D` 上即可运行。代码不依赖任何美术资源，调试图形由 `_draw()` 绘制。

```gdscript
extends CharacterBody2D

## 模糊逻辑敌人：
## 输入「距离」与「生命值比例」，输出离散动作 + 连续移动速度。

@export var player_path: NodePath
@export var max_health: float = 100.0
@export var chase_speed: float = 120.0
@export var retreat_speed: float = 160.0
@export var attack_range: float = 140.0
@export var sight_range: float = 520.0

const RULES := [
	{"health": "high",   "distance": "near", "action": &"attack",  "speed": 0.0},
	{"health": "high",   "distance": "mid",  "action": &"chase",   "speed": 130.0},
	{"health": "high",   "distance": "far",  "action": &"chase",   "speed": 150.0},
	{"health": "medium", "distance": "near", "action": &"attack",  "speed": 0.0},
	{"health": "medium", "distance": "mid",  "action": &"chase",   "speed": 120.0},
	{"health": "medium", "distance": "far",  "action": &"chase",   "speed": 140.0},
	{"health": "low",    "distance": "near", "action": &"retreat", "speed": 160.0},
	{"health": "low",    "distance": "mid",  "action": &"retreat", "speed": 150.0},
	{"health": "low",    "distance": "far",  "action": &"patrol",  "speed": 80.0},
]

var health: float = max_health
var player: Node2D
var current_action: StringName = &"patrol"
var current_speed: float = 0.0
var _wander_time: float = 0.0


func _ready() -> void:
	health = max_health
	if not player_path.is_empty():
		player = get_node_or_null(player_path)
	if player == null:
		player = get_tree().get_first_node_in_group("player")


func _physics_process(delta: float) -> void:
	_wander_time += delta
	if player == null:
		return

	var to_player: Vector2 = player.global_position - global_position
	var distance: float = to_player.length()
	var health_ratio: float = clampf(health / max_health, 0.0, 1.0)

	var decision: Dictionary = _decide(distance, health_ratio)
	current_action = decision["action"]
	current_speed = decision["speed"]

	var dir := Vector2.ZERO
	match current_action:
		&"chase":
			dir = to_player.normalized()
		&"attack":
			dir = Vector2.ZERO          # 站定输出；可换成绕圈走位
		&"retreat":
			dir = -to_player.normalized()
		_:
			# 巡逻：用一个廉价的参数化游荡方向，避免引入额外随机状态
			dir = Vector2(cos(_wander_time), sin(_wander_time * 0.7)).normalized()

	velocity = dir * current_speed
	move_and_slide()
	queue_redraw()


## ---------------- 1. 隶属函数 ----------------

## 三角形：a 与 c 处为 0，b 处为 1
static func tri(x: float, a: float, b: float, c: float) -> float:
	if x <= a or x >= c:
		return 0.0
	if x < b:
		return (x - a) / maxf(b - a, 0.0001)
	return (c - x) / maxf(c - b, 0.0001)


## 左肩：x <= a 时为 1，线性下降到 b 处为 0
static func shoulder_down(x: float, a: float, b: float) -> float:
	if x <= a:
		return 1.0
	if x >= b:
		return 0.0
	return (b - x) / maxf(b - a, 0.0001)


## 右肩：x <= a 时为 0，线性上升到 b 处为 1
static func shoulder_up(x: float, a: float, b: float) -> float:
	if x <= a:
		return 0.0
	if x >= b:
		return 1.0
	return (x - a) / maxf(b - a, 0.0001)


## ---------------- 2. 模糊化 ----------------

func _fuzzify_distance(d: float) -> Dictionary:
	return {
		"near": shoulder_down(d, 80.0, 200.0),
		"mid": tri(d, 140.0, 280.0, 420.0),
		"far": shoulder_up(d, 340.0, 520.0),
	}


func _fuzzify_health(h: float) -> Dictionary:
	return {
		"low": shoulder_down(h, 0.20, 0.45),
		"medium": tri(h, 0.30, 0.55, 0.80),
		"high": shoulder_up(h, 0.60, 0.85),
	}


## ---------------- 3. 推理 + 去模糊化 ----------------

func _decide(distance: float, health_ratio: float) -> Dictionary:
	# 超出视野：直接巡逻，避免「隔墙追击」
	if distance > sight_range:
		return {"action": &"patrol", "speed": 85.0}

	var d_fuzzy := _fuzzify_distance(distance)
	var h_fuzzy := _fuzzify_health(health_ratio)

	var action_scores := {}
	var speed_sum := 0.0
	var weight_sum := 0.0

	for rule in RULES:
		# 前提用 AND 连接，取最小值作为规则强度
		var strength: float = minf(h_fuzzy[rule["health"]], d_fuzzy[rule["distance"]])
		if strength <= 0.0:
			continue

		var act: StringName = rule["action"]
		var prev: float = action_scores.get(act, 0.0)
		action_scores[act] = maxf(prev, strength)

		speed_sum += float(rule["speed"]) * strength
		weight_sum += strength

	if action_scores.is_empty():
		return {"action": &"patrol", "speed": 85.0}

	# 动作：取规则强度最大的那个（单点去模糊化）
	var best_action: StringName = &"patrol"
	var best_score: float = -1.0
	for act in action_scores:
		if action_scores[act] > best_score:
			best_score = action_scores[act]
			best_action = act

	# 「攻击」必须真的进入攻击距离，否则退化为追击
	if best_action == &"attack" and distance > attack_range:
		best_action = &"chase"

	# 速度：所有触发规则做加权平均，保证连续过渡
	var speed: float = 0.0
	if weight_sum > 0.0:
		speed = speed_sum / weight_sum

	return {"action": best_action, "speed": speed}


## ---------------- 4. 调试与测试 ----------------

func take_damage(amount: float) -> void:
	health = maxf(health - amount, 0.0)


func _unhandled_input(event: InputEvent) -> void:
	# 演示用：按空格模拟受伤，观察行为从 attack/chase 平滑转向 retreat
	if event.is_action_pressed("ui_accept"):
		take_damage(25.0)


func _draw() -> void:
	var color := Color(0.3, 0.9, 0.4)
	match current_action:
		&"chase":
			color = Color(1.0, 0.7, 0.2)
		&"attack":
			color = Color(1.0, 0.3, 0.3)
		&"retreat":
			color = Color(0.3, 0.6, 1.0)

	draw_arc(Vector2.ZERO, sight_range, 0.0, TAU, 64, Color(1, 1, 1, 0.10), 1.0)
	draw_arc(Vector2.ZERO, attack_range, 0.0, TAU, 48, Color(1, 1, 1, 0.25), 1.0)
	draw_circle(Vector2.ZERO, 16.0, color)
```

再准备一个极简的玩家脚本 `demo_player.gd`，用于验证追击与逃跑：

```gdscript
extends Node2D

@export var speed: float = 220.0


func _process(delta: float) -> void:
	var dir := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	position += dir * speed * delta
	queue_redraw()


func _draw() -> void:
	draw_circle(Vector2.ZERO, 14.0, Color(0.4, 0.8, 1.0))
```

### 场景搭建步骤

1. 新建场景，根节点用 `Node2D`，命名为 `Main`。
2. 添加一个 `CharacterBody2D` 命名为 `Enemy`，挂上 `fuzzy_enemy.gd`；在它下面加一个 `CollisionShape2D`，形状选 `CircleShape2D`，半径约 16。
3. 添加一个 `Node2D` 命名为 `Player`，挂上 `demo_player.gd`，并加入 **`player` 组**（或在 Enemy 的 `player_path` 里直接指向它）。
4. 运行场景：方向键移动玩家，观察敌人颜色与半径圈的变化；按空格给敌人扣血，它会从红色攻击态逐渐转为蓝色逃跑态。
5. 若想看到真实的「连续速度」，可在 `_physics_process` 中打印 `current_speed`，移动时数值会随距离和血量平滑变化，而不是在几个档位之间硬切。

---

## 五、实践要点

### 1. 隶属函数是「参数」，不要写死在逻辑里

本文把三角形、肩形函数拆成独立静态方法，规则表用常量数组描述。实际项目中建议把曲线区间和规则表移到 `Resource` 或 JSON 配置中，让策划可以直接调参，而不必改代码。Godot 的 `Curve` 资源也适合让美术绘制非线性的隶属曲线。

### 2. 动作离散、数值连续，是最实用的组合

纯 Mamdani 质心法虽然平滑，但要为每个输出定义完整的模糊集合，代码量和性能开销都更高。多数游戏只需要：

- 用最大强度选一个动作（`attack / chase / retreat / patrol`）；
- 用加权平均算一个连续参数（速度、转向角、开火间隔、警戒等级）。

这样既保留了模糊逻辑的平滑性，又能直接接到现有的状态机或行为树上。

### 3. 模糊逻辑不是 Utility AI 的替代品

Utility AI 用「考量项 × 响应曲线」给每个行为打分，强调多目标权衡；模糊逻辑更像「用语言规则描述局部行为」，擅长处理输入本身带模糊语义的场景（远近、危险程度、士气）。两者可以叠加：用模糊逻辑输出「紧迫度」，再交给 Utility AI 作为考量项。

### 4. 规则重叠要可控

模糊规则天然允许重叠，这是平滑的来源，也是调试的难点。建议：

- 每个输入的语言变量保持 3 个集合左右，规则数量控制在 10～20 条；
- 用可视化调试圈把当前动作、速度和关键隶属度画出来；
- 对规则强度做日志采样，确认没有「两条规则同时接近 1」的意外情况。

### 5. 注意去模糊化的边界

加权平均要求分母不为 0。当所有规则强度都为 0（例如超出视野）时，必须提供默认行为；本文用「超出 `sight_range` 直接巡逻」来兜底，避免敌人朝一个不可见目标直线移动。

### 6. 性能足够轻量

一次决策只做几次浮点运算和十几次字典查找，开销远小于寻路。即便上百个敌人每帧调用也问题不大；如果单位更多，可以结合时间切片，把模糊决策降到每秒 5～10 次。

---

## 六、延伸阅读

- [Fuzzy Logic Artificial Intelligence for Interactive Media and Games（WPI 课程讲义）](https://web.cs.wpi.edu/~rich/courses/imgd4100-b14/lectures/K-Fuzzy.pdf)：从《Raven》的武器选择讲起，系统介绍模糊集合、规则推理与去模糊化。
- [Fuzzy Logic in racing game AI（GameDev.net 讨论）](https://gamedev.net/forums/topic/41593-fuzzy-logic-in-racing-game-ai/)：用距离与夹角两路输入控制油门和转向的经典案例。
- [Godot `Curve` 类文档](https://docs.godotengine.org/en/stable/classes/class_curve.html)：用曲线资源表达非线性隶属函数。
- [Godot `Math` 全局函数文档](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html)：`clampf`、`minf`、`maxf` 等常用数值工具。
- [How Spreadsheets Power Civilian AI in Watch Dogs 2](https://www.gamasutra.com/design/how-spreadsheets-power-civilian-ai-in-watch-dogs-2)：工业界如何用表格化的模糊规则驱动大量平民 NPC。

---

模糊逻辑的价值不在于「更聪明」，而在于**把人类对「近、远、危险、健康」的直觉，变成可调、可解释、连续变化的代码**。当你发现敌人总在阈值附近抖动，或者策划说「他应该看起来在犹豫」时，不妨试试给状态机加一层模糊推理。
