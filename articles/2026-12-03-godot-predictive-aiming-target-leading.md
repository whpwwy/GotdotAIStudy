# Godot 4 AI 预判射击实战：用弹道解算让敌人打中移动目标

> 日期：2026-12-03
> 系列：Godot AI 编程 · 每日一篇
> 关键词：预判射击、目标提前量、弹道解算、Projectile Prediction、Target Leading、拦截点、二次方程、移动目标瞄准、Aiming AI
> 适用版本：Godot 4.3+（2D / 3D 通用，代码示例为 GDScript）

## 来源链接

- Howling Moon Software：*Leading a target*
  <https://howlingmoonsoftware.com/leading-a-target/>
- Gamasutra：*Predictive Aim Mathematics for AI Targeting*
  <https://gamasutra.eu/programming/predictive-aim-mathematics-for-ai-targeting>
- Godot Asset Library：*Ballistic Solutions (GDScript, C#)*
  <https://godotengine.org/asset-library/asset/3010>

---

## 一、瞄准当前位置，永远打不中

先看一个几乎所有 3D/2D 射击游戏都会遇到的场景：弓箭手站在 (0, 0)，玩家沿 x 轴以 100 px/s 横向奔跑，当前位于 (300, 0)。弓箭手朝**玩家当前位置**射出一支 500 px/s 的箭：

```text
箭飞行 300 px 需要 0.6 s
这 0.6 s 里玩家已经横向移动了 100 × 0.6 = 60 px
箭到达时，玩家在 (300, 60)，箭从 y = 0 掠过 —— 落空
```

目标越快、距离越远、弹速越慢，误差越大。新手常见的两种"补救"都不对：

- **加粗碰撞体 / 加判定范围**：治标不治本，远处目标照样打不中，近处又显得"空气命中"。
- **每帧调整箭的方向去追目标**：导弹可以这么做，但箭、子弹、炮弹是**直线飞行**的，飞行途中不能转向，改方向等于作弊。

正确做法是在**开火的那一刻**就算好：目标会在未来哪个位置、经过多少秒后到达那里，然后朝那个**拦截点**射击。这就是预判射击（predictive aiming / target leading）。

---

## 二、核心概念：把"追目标"变成一个二次方程

### 2.1 符号定义

在开火瞬间建立相对坐标系，全部用**相对量**计算：

| 符号 | 含义 |
|---|---|
| `r` | 目标相对射手的位移：`target_pos - shooter_pos` |
| `v` | 目标速度（假设匀速直线运动） |
| `s` | 弹丸速度（标量，恒定） |
| `t` | 从开火到命中的飞行时间（未知数） |

要求命中，就要满足"弹丸走过的距离 = 弹丸速度 × 时间"，同时"弹丸到达的点 = 目标未来位置"：

```text
目标未来位置：P(t) = r + v · t
弹丸飞行距离：|P(t)| = s · t
```

两边平方，消掉根号：

```text
|r + v·t|² = s²·t²
r·r + 2(r·v)t + (v·v)t² = s²·t²
(v·v − s²)·t² + 2(r·v)·t + r·r = 0
```

这就是一个标准的一元二次方程 `a·t² + b·t + c = 0`：

```text
a = v·v − s²
b = 2 · (r·v)
c = r·r
```

用求根公式解出 `t`，取**最小的正根**，再代回 `P = r + v·t` 得到拦截点。

### 2.2 三种情况的几何直觉

| 情况 | 判别式 / 系数 | 含义 |
|---|---|---|
| 弹速 > 目标速度（`a < 0`） | 必有正根 | 总能追上，通常有唯一正根 |
| 弹速 = 目标速度（`a = 0`） | 退化为一次方程 | 只能打"迎面/侧向"目标，`t = −c / b` |
| 弹速 < 目标速度（`a > 0`） | 可能无解 | 目标正在逃离时追不上，应放弃开火 |

这里有一个非常实用的工程结论：**当 `a > 0` 且没有正根时，不是代码写错了，而是物理上打不到**。AI 应该识别这种情况并放弃射击、改为追击或换武器，而不是硬射。

### 2.3 数值验证

用第一幕的数字验算：`r = (300, 0)`，`v = (0, 100)`，`s = 500`。

```text
a = 10000 − 250000 = −240000
b = 2 × (300×0 + 0×100) = 0
c = 90000
t = √(b² − 4ac) / (2|a|) = √(4 × 240000 × 90000) / 480000 ≈ 0.6124 s
拦截点 = (300, 0) + (0, 100) × 0.6124 = (300, 61.24)
验证：|(300, 61.24)| ≈ 306.2，而 500 × 0.6124 ≈ 306.2 ✓
```

---

## 三、可运行代码：弓箭手 + 预判箭矢

下面三个脚本可以直接放进一个 2D 场景运行。场景结构：

```text
Main (Node2D)
├── Player (CharacterBody2D, group = "player")
│   ├── CollisionShape2D
│   └── Sprite2D
└── Archer (Node2D)
    ├── Sprite2D
    └── Muzzle (Marker2D, position = (24, 0))
```

玩家用方向键移动，`CharacterBody2D.velocity` 就是目标的真实速度。

### 3.1 解算器：`predictive_aim.gd`

把纯数学独立出来，方便单测和复用（3D 只需把 `Vector2` 换成 `Vector3`，公式一字不改）。

```gdscript
class_name PredictiveAim
extends RefCounted

## 最大预判时间：目标飞得太远时放弃，避免射出"永远飞不到"的箭
const MAX_LEAD_TIME := 3.0
## a 接近 0 时按一次方程处理，避免除零
const EPS := 0.000001

## 返回 {valid, time, point}
## valid 为 false 表示当前速度/距离组合下物理上打不中
static func solve(
		shooter_pos: Vector2,
		target_pos: Vector2,
		target_vel: Vector2,
		projectile_speed: float
) -> Dictionary:
	if projectile_speed <= 0.0:
		return {"valid": false}

	var r := target_pos - shooter_pos
	var a := target_vel.length_squared() - projectile_speed * projectile_speed
	var b := 2.0 * r.dot(target_vel)
	var c := r.length_squared()

	var t := -1.0

	if absf(a) < EPS:
		# 弹速与目标速度相同（或目标静止），退化为一次方程 b·t + c = 0
		if absf(b) < EPS:
			return {"valid": false}
		t = -c / b
	else:
		var disc := b * b - 4.0 * a * c
		if disc < 0.0:
			return {"valid": false}
		var sq := sqrt(disc)
		var t1 := (-b - sq) / (2.0 * a)
		var t2 := (-b + sq) / (2.0 * a)
		# 取最小的正根
		if t1 > 0.0 and t2 > 0.0:
			t = minf(t1, t2)
		elif t1 > 0.0:
			t = t1
		elif t2 > 0.0:
			t = t2
		else:
			return {"valid": false}

	if t <= 0.0 or t > MAX_LEAD_TIME:
		return {"valid": false}

	var point := target_pos + target_vel * t
	return {"valid": true, "time": t, "point": point}
```

### 3.2 弓箭手：`archer.gd`

```gdscript
extends Node2D

@export var arrow_scene: PackedScene
@export var projectile_speed: float = 500.0
@export var fire_interval: float = 1.2
## 瞄准误差（度），0 表示百发百中；用来做难度分级
@export var aim_spread_deg: float = 0.0

@onready var _muzzle: Marker2D = $Muzzle

var _cooldown := 0.0
var _solution: Dictionary = {"valid": false}

func _physics_process(delta: float) -> void:
	_cooldown = maxf(_cooldown - delta, 0.0)

	var target := get_tree().get_first_node_in_group("player") as CharacterBody2D
	if target == null:
		return

	# 每帧用目标最新速度重新解算，保证移动后依然准确
	_solution = PredictiveAim.solve(
		_muzzle.global_position,
		target.global_position,
		target.velocity,
		projectile_speed
	)
	queue_redraw()

	if _solution.valid and _cooldown <= 0.0:
		_shoot(_solution.point)
		_cooldown = fire_interval

func _shoot(aim_point: Vector2) -> void:
	var spread := deg_to_rad(aim_spread_deg)
	if spread > 0.0:
		var dist := _muzzle.global_position.distance_to(aim_point)
		var dir := (_muzzle.global_position.direction_to(aim_point))
		dir = dir.rotated(randf_range(-spread, spread))
		aim_point = _muzzle.global_position + dir * dist

	var arrow := arrow_scene.instantiate()
	get_tree().current_scene.add_child(arrow)
	arrow.setup(_muzzle.global_position, aim_point, projectile_speed)

## 调试可视化：橙色线 = 预判射线，圆点 = 拦截点，灰线 = 目标当前速度
func _draw() -> void:
	if not _solution.valid:
		return
	var p: Vector2 = _solution.point
	draw_line(global_position, p, Color(1.0, 0.55, 0.1, 0.8), 2.0)
	draw_circle(p, 6.0, Color(1.0, 0.55, 0.1))
```

### 3.3 箭矢：`arrow.gd`

箭矢保持开火时算好的方向直线飞行，到达拦截点仍没命中就消失（说明目标中途变速，属于正常现象）。

```gdscript
extends Area2D

var _speed := 500.0
var _direction := Vector2.RIGHT
var _aim_point := Vector2.ZERO

func _ready() -> void:
	body_entered.connect(_on_body_entered)
	area_entered.connect(_on_area_entered)

## 必须在 add_child 之后调用
func setup(from: Vector2, to: Vector2, speed: float) -> void:
	global_position = from
	_speed = speed
	_aim_point = to
	_direction = (to - from).normalized()
	rotation = _direction.angle()

func _physics_process(delta: float) -> void:
	global_position += _direction * _speed * delta
	if global_position.distance_to(_aim_point) < 6.0:
		queue_free()

func _on_body_entered(body: Node2D) -> void:
	if body.is_in_group("player"):
		print("命中！")
		queue_free()

func _on_area_entered(_area: Area2D) -> void:
	queue_free()
```

### 3.4 玩家：`player.gd`（最小实现，用于验证）

```gdscript
extends CharacterBody2D

@export var move_speed: float = 100.0

func _physics_process(_delta: float) -> void:
	var input := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	velocity = input * move_speed
	move_and_slide()
```

运行后把玩家放在弓箭手右下方横向奔跑，应该能看到橙色拦截点始终落在玩家**前方**；玩家保持匀速时箭矢必定命中。

---

## 四、从能命中到像"有智商"：五个实践要点

### 4.1 目标速度要平滑，别用瞬时速度

玩家的 `velocity` 在撞墙、被击退、急转弯那一帧会剧烈跳变，直接代入方程会让 AI 疯狂抽搐。建议用指数平滑：

```gdscript
var smoothed_vel := smoothed_vel.lerp(target.velocity, 1.0 - exp(-8.0 * delta))
```

`exp(-k·dt)` 的写法与帧率无关，比固定 `lerp(..., 0.1)` 更稳。

### 4.2 给瞄准加"反应时间"，而不是瞬间开火

人类和像人的 AI 都不是雷达。让 AI 每帧解算，但只在**解算连续稳定**一段时间后才扣扳机：

```gdscript
if _solution.valid and _aim_timer > 0.15 and _cooldown <= 0.0:
	_shoot(_solution.point)
```

再配合 `aim_spread_deg` 随难度增减（简单 8°、普通 3°、困难 0°），比直接调弹速更自然。

### 4.3 无解时要有明确行为

`solve()` 返回 `valid = false` 说明"打不中"。此时不要让敌人空放箭，而是切换策略：追击、拉开距离、换范围武器，或者继续移动等更好的射击窗口。这正是把解算器做成**纯函数**的好处——上层 AI（行为树/GOAP/Utility）可以根据 `valid` 做决策。

### 4.4 抛射物带重力时，别硬套直线公式

上面的解算假设弹丸**匀速直线**。如果箭有重力下坠，直线拦截点会偏低。两种常见处理：

1. **低成本**：把 `projectile_speed` 乘以 0.9 左右的系数补偿下坠，再用固定仰角修正；
2. **高精度**：用迭代法——先用直线解得到初值 `t`，按重力算出实际落点，再用落点作为新目标重解，迭代 5～10 次即可收敛。

真正需要精确抛物线时，应该用弹道解算库（例如来源中的 *Ballistic Solutions*），而不是继续给二次方程打补丁。

### 4.5 3D 完全同构

把 `Vector2` 换成 `Vector3`、`dot` / `length_squared` 不变，代码可以原样复用。唯一要注意的是 3D 里目标可能在高处，`MAX_LEAD_TIME` 和射程限制要按关卡尺度重新标定。

### 4.6 性能几乎为零成本

一次解算只有十几次浮点运算，没有遍历、没有射线检测。哪怕同屏 200 个远程敌人每帧都算，也远低于一次物理查询的开销。真正昂贵的是箭矢实体和碰撞，预判本身可以忽略。

---

## 五、常见坑清单

| 现象 | 原因 | 修正 |
|---|---|---|
| 箭总是慢半拍 | 用 `target.position` 而不是 `target.global_position` | 统一用全局坐标 |
| 近距离命中、远距离全空 | 弹速设置过小且用了固定提前量 | 改用本节方程，按实际弹速解 |
| 目标背对逃跑时疯狂空射 | 未处理无正根 | 检查 `valid`，无解则换策略 |
| 箭在目标身边绕圈 | 给箭加了"追踪"逻辑 | 直线弹丸不要中途转向 |
| AI 瞄准抖动 | 目标速度未平滑 | 指数平滑速度 + 开火稳定窗口 |
| 拦截点飘到地图外 | 未限制预判时间 | 用 `MAX_LEAD_TIME` 与射程双重裁剪 |

---

## 六、延伸阅读

- *Leading a target* —— 从几何直觉推导拦截方程，并讨论多解与不可命中的情况：
  <https://howlingmoonsoftware.com/leading-a-target/>
- *Predictive Aim Mathematics for AI Targeting* —— 给出判别式与 `cos(theta)` 形式的等价推导：
  <https://gamasutra.eu/programming/predictive-aim-mathematics-for-ai-targeting>
- *Ballistic Solutions (GDScript, C#)* —— Godot 社区现成的弹道解算插件，支持重力、拦截时间与发射向量：
  <https://godotengine.org/asset-library/asset/3010>

---

## 七、小结

预判射击的本质只有一句话：**把"目标在哪"换成"目标将在哪"**，而这个"将在哪"由一个一元二次方程精确给出。实现上只需要一个几十行的纯函数解算器，加上平滑速度、反应延迟、无解兜底这三个工程细节，就能让远程敌人从"人体描边"变成"有威胁的对手"。

下一篇可以继续往这个方向走：把预判射击接进行为树/Utility 决策，或研究带重力的真实弹道解算与掩体射击。
