# Godot 4 情绪 AI 实战：用 OCC 评估理论与 PAD 三维情绪给 NPC 装上脾气

- **日期**：2026-12-09
- **主题**：情绪 AI / 情感计算 / OCC 评估理论 / PAD 三维情绪 / 人格模型 / 情绪衰减 / Affective Computing
- **引擎**：Godot 4.x（GDScript）
- **来源**：
  - [GDC Vault — Driving Emotionally Expressive NPC Animations and Behaviors with a Designer Friendly Pipeline](https://gdcvault.com/play/1027231/AI-Summit-Driving-Emotionally-Expressive)
  - [FAtiMA Toolkit: Toward an Accessible Tool for the Development of Socio-emotional Agents（ACM）](https://dl.acm.org/doi/fullHtml/10.1145/3510822)
  - [Emotional models para NPCs: OCC, PAD y cómo aplicarlos](https://spotdoggames.com/tutoriales/emotional-models-occ-pad/)
  - [NPCs as People, Too: The Extreme AI Personality Engine（arXiv）](https://arxiv.org/pdf/1609.04879v1)
  - [PAD Emotional State Scale（Pleasure–Arousal–Dominance）](https://en.arabpsychology.com/scales/pad-emotional-state-scale/)

## 一、为什么情绪值得进 AI 决策

前面几十篇文章里，敌人已经会感知、会寻路、会规划、会打分、会学习。但它们有一个共同点：**内心是平的**。被玩家打了一枪和闲逛时的心情一样；同伴倒下时照样匀速巡逻；同一个 NPC 夸它十次和骂它十次，行为没有任何区别。

这种“情绪恒定”的 AI 不是不能玩，而是缺少一层非常便宜的**表现力与可预测性**：

- 玩家能读懂 NPC 的“态度”，从而调整策略（激怒它 / 安抚它）；
- 同样的输入会产生不同的输出，行为不再是机械的查表；
- 数值上不需要重做决策系统，只需要在原有评分上加一层**情绪调制**。

Square Enix 的 AI 工程师在 GDC 演讲里把这套管线拆得很清楚：**emotion（情绪）、mood（心情）、personality（人格）和 liking/disliking（好恶）** 是四层不同时间尺度的状态，情绪不只驱动表情动画，还会顺着 AI 管线影响**决策**。

本文用 Godot 4 从零实现一个可运行的情绪层：OCC 评估理论负责“情绪从哪来”，PAD 三维空间负责“情绪长什么样”，人格参数负责“同一个人会不会被同一件事激怒”，最后把心情映射成攻击 / 逃跑 / 好奇三类行为倾向。

## 二、核心概念拆解

### 1. 三个时间尺度：emotion、mood、personality

这是整套系统最重要的分层，也是新手最容易写乱的地方：

| 层级 | 时间尺度 | 数据形态 | 例子 |
|---|---|---|---|
| Emotion（情绪） | 秒级，快速衰减 | 若干条带强度的离散情绪 | 被击中 → 愤怒 0.8，2 秒后剩 0.3 |
| Mood（心情） | 分钟级，缓慢漂移 | 一个连续三维向量 | 连续被打 → 心情落在“恐惧”区域 |
| Personality（人格） | 恒定 | 一组 0~1 的稳定参数 | 神经质高的人更容易被负面事件影响 |

如果只做一个“愤怒值”，它既当情绪又当人格，就会出现两个问题：一是数值不会回落，NPC 一辈子记仇；二是所有 NPC 对同一事件的反应完全一样，毫无个体差异。

所以本文的数据结构是：

```text
Personality（固定） -> 决定 appraisal 增益与衰减速度
        ↓
Emotion 集合（短命） -> 每条情绪带 PAD 偏移与衰减率
        ↓
Mood（平滑后的 PAD 向量） -> 派生出攻击性 / 恐惧 / 好奇心
        ↓
行为参数（速度、阈值、目标选择）
```

### 2. OCC：用“评估”解释情绪从哪来

OCC 模型由 Ortony、Clore 和 Collins 在 1988 年提出，是游戏与虚拟角色领域最常用的**认知评估（appraisal）** 情绪模型。它的核心不是“人有哪些情绪”，而是：

> 情绪来自主体对事件、行为主体和对象的**评估**，评估依据是目标（goals）、标准（standards）和态度（attitudes）。

OCC 定义了 22 种情绪类型，例如：

- 对**事件**的评估：Joy（目标达成）、Distress（目标受挫）、Hope、Fear、Satisfaction、Relief；
- 对**行为主体**的评估：Pride（自己的行为值得称赞）、Shame、Admiration、Reproach、Anger、Gratitude；
- 对**对象**的评估：Love、Hate、Liking、Disliking。

落到代码里，我们不需要 22 种全上，只需要一张**事件 → 情绪 → PAD 偏移**的映射表。比如：

| 游戏事件 | OCC 解读 | 近似情绪 | 方向 |
|---|---|---|---|
| 完成目标 | 目标达成 | Joy / Satisfaction | 愉悦↑ |
| 被玩家攻击 | 他人的可责备行为 | Anger + Fear | 愉悦↓ 唤醒↑ |
| 看到强敌 | 不利事件的预期 | Fear | 愉悦↓ 唤醒↑ 支配↓ |
| 队友倒下 | 不利事件 + 关联主体 | Distress | 愉悦↓ |
| 被夸奖 | 自己的行为被认可 | Pride | 愉悦↑ 支配↑ |
| 被辱骂 | 他人的可责备行为 | Anger | 愉悦↓ 唤醒↑ 支配↑ |

FAtiMA 这类开源社会情绪智能体框架就是按 OCC 组织“当前活跃情绪集合”的，每条情绪是一个带类型、强度、目标和衰减的元组。本文的 `emotions` 字典就是它的极简版。

### 3. PAD：把情绪放进连续三维空间

离散情绪（愤怒、恐惧、快乐）适合做动画标签，但不适合做**连续决策**。PAD 模型（Mehrabian & Russell, 1974）把情绪放进三个正交维度：

- **P — Pleasure（愉悦度）**：从极度不快到极度愉悦；
- **A — Arousal（唤醒度）**：从昏昏欲睡到高度兴奋；
- **D — Dominance（支配感）**：从被压制、失控到掌控局面。

每个维度取 `-1 ~ 1`，于是任何情绪都是空间中的一个点：

```text
        A 高唤醒
            │
   恐惧 ●   │   ● 愤怒
            │
────────────┼──────────── P 愉悦
            │
   悲伤 ●   │   ● 快乐
            │
        A 低唤醒
```

关键洞察是：**愤怒和恐惧在 P、A 上很像（都不快、都兴奋），差别主要在 D（支配感）**。愤怒是“我打得过你”，恐惧是“我打不过你”。这条规律直接决定了本文的行为选择：同样是负面情绪，D 为正就冲上去，D 为负就逃跑。

而 mood 就是当前所有活跃情绪在 PAD 空间里的加权和，再叠加人格基线，并用指数平滑慢慢漂移。

### 4. 情绪如何影响决策：调制，而不是接管

一个常见误区是“情绪直接控制行为”：愤怒 → 播放攻击动画。这样写出来的 AI 在情绪边界会疯狂抖动，而且情绪系统会和状态机 / 行为树打架。

正确做法是让情绪输出**倾向值（tendency）**，再由倾向值去调制已有决策：

```gdscript
攻击性 = f(愉悦, 唤醒, 支配)   # 负愉悦 + 高唤醒 + 高支配 → 愤怒
恐惧   = f(愉悦, 唤醒, 支配)   # 负愉悦 + 高唤醒 + 低支配 → 恐惧
好奇心 = f(愉悦, 唤醒, 人格开放性)
```

这三个值可以：

- 直接用于三选一的行为仲裁（本文做法，最好演示）；
- 作为 Utility AI 的乘数，比如 `attack_score *= 0.6 + aggression`；
- 作为行为树条件节点的阈值，比如“只有在恐惧 < 0.5 时才允许追击”；
- 作为动画 / 对话 / 音效的选择依据。

情绪层是**横向的调制器**，不替代纵向的决策架构。

### 5. 和其它 AI 架构的关系

| 架构 | 负责 | 情绪层的插入点 |
|---|---|---|
| FSM | 状态与转换 | 用情绪阈值做转换条件，注意加迟滞避免抖动 |
| 行为树 | 条件与组合 | 在 Condition 节点里读情绪倾向 |
| Utility AI | 给行为打分 | 把情绪作为评分乘数或偏置项 |
| GOAP / HTN | 规划 | 用情绪改造成本或目标优先级 |
| LLM 对话 | 文本生成 | 把 PAD 数值与心情标签写进 system prompt |

## 三、实战：一个有脾气的 2D 生物

目标：一个会自己漫游的 2D 生物。鼠标控制的蓝色三角代表玩家。生物受惊会逃跑，被激怒会冲上来，心情好时会悠闲乱逛；左上角实时显示它的 PAD、心情标签与三类倾向，右下角按钮可以手动触发 OCC 事件。

### 场景结构

```text
EmotionDemo (Node2D + emotion_demo.gd)
├── Player (Node2D, group "player")      # 跟随鼠标的三角标记
└── Creature (CharacterBody2D + emotion_creature.gd)
    ├── CollisionShape2D (CircleShape2D)
    └── Polygon2D                        # 圆形身体
```

整个演示不需要任何美术资源，场景可以完全由代码生成，所以直接新建一个空场景、把 `emotion_demo.gd` 挂到根 `Node2D` 上就能运行。

### 代码 1：`emotion_model.gd` —— OCC 评估 + PAD 心情 + 人格

```gdscript
extends RefCounted
class_name EmotionModel

signal mood_changed(mood_label: String, pad: Vector3)

## OCC 事件 → PAD 偏移（-1..1）与基础衰减率。
## 数值不需要"心理学正确"，关键是方向正确、可被策划调。
const OCC_EVENTS := {
	&"goal_achieved": {"pad": Vector3(0.55, 0.25, 0.35), "decay": 0.45},
	&"goal_failed": {"pad": Vector3(-0.50, 0.15, -0.35), "decay": 0.35},
	&"praised": {"pad": Vector3(0.60, 0.30, 0.45), "decay": 0.50},
	&"insulted": {"pad": Vector3(-0.50, 0.45, 0.20), "decay": 0.30},
	&"hurt": {"pad": Vector3(-0.60, 0.60, -0.10), "decay": 0.30},
	&"threat_seen": {"pad": Vector3(-0.55, 0.70, -0.50), "decay": 0.35},
	&"ally_hurt": {"pad": Vector3(-0.50, 0.50, 0.10), "decay": 0.30},
	&"helped": {"pad": Vector3(0.60, 0.10, -0.10), "decay": 0.30},
	&"discovery": {"pad": Vector3(0.40, 0.55, 0.20), "decay": 0.55},
}

## 用于把连续 PAD 映射成可读心情标签的 8 个原型点。
const MOOD_PROTOTYPES := {
	"兴奋": Vector3(0.70, 0.80, 0.50),
	"快乐": Vector3(0.70, 0.30, 0.40),
	"平静": Vector3(0.25, -0.35, 0.30),
	"愤怒": Vector3(-0.60, 0.70, 0.60),
	"恐惧": Vector3(-0.70, 0.75, -0.60),
	"悲伤": Vector3(-0.65, -0.40, -0.50),
	"无聊": Vector3(-0.15, -0.60, -0.10),
	"警觉": Vector3(-0.05, 0.55, 0.10),
}

var personality: Dictionary
var emotions: Dictionary = {}      # StringName -> 强度 0..1.5
var mood: Vector3 = Vector3.ZERO   # 平滑后的 PAD
var baseline: Vector3 = Vector3.ZERO


func _init(custom_personality: Dictionary = {}) -> void:
	personality = {
		"openness": 0.5,
		"conscientiousness": 0.5,
		"extraversion": 0.5,
		"agreeableness": 0.5,
		"neuroticism": 0.5,
	}
	personality.merge(custom_personality, true)
	# 人格决定"心情的静止点"：外向的人默认更愉悦，开放的人默认更兴奋
	baseline = Vector3(
		0.30 * (float(personality["extraversion"]) - 0.5),
		0.20 * (float(personality["openness"]) - 0.5),
		0.25 * (float(personality["conscientiousness"]) - 0.5),
	)
	mood = baseline


## 对一次游戏事件做 OCC 评估，把情绪写进活跃集合。
func appraise(event: StringName, weight: float = 1.0) -> void:
	if not OCC_EVENTS.has(event):
		push_warning("未知的 OCC 事件: %s" % event)
		return
	var delta: Vector3 = OCC_EVENTS[event]["pad"]
	var intensity: float = clampf(weight * _gain(event, delta), 0.0, 1.5)
	emotions[event] = clampf(float(emotions.get(event, 0.0)) + intensity, 0.0, 1.5)


## 人格对同一事件的放大 / 缩小系数。
func _gain(event: StringName, delta: Vector3) -> float:
	var g: float
	if delta.x < 0.0:
		g = 0.60 + 0.90 * float(personality["neuroticism"])
		if event == &"hurt" or event == &"insulted":
			# 高宜人性的人更不容易被激怒
			g *= 1.25 - 0.50 * float(personality["agreeableness"])
	else:
		g = 0.60 + 0.90 * float(personality["extraversion"])
	return g


## 每帧推进：情绪衰减 → 重算目标心情 → 指数平滑。
func update(delta: float) -> void:
	var previous := mood

	for key in emotions.keys():
		var spec: Dictionary = OCC_EVENTS[key]
		# 尽责性高的人"消化"得快，情绪回落更迅速
		var speed: float = float(spec["decay"]) * (0.70 + 0.60 * float(personality["conscientiousness"]))
		emotions[key] = maxf(0.0, float(emotions[key]) - speed * delta)
		if float(emotions[key]) <= 0.005:
			emotions.erase(key)

	var target := baseline
	for key in emotions.keys():
		var pad: Vector3 = OCC_EVENTS[key]["pad"]
		target += pad * float(emotions[key]) * 0.55
	target = Vector3(
		clampf(target.x, -1.0, 1.0),
		clampf(target.y, -1.0, 1.0),
		clampf(target.z, -1.0, 1.0),
	)

	# 心情不会瞬间跳变：3.0 越大越"情绪化"，越小越"稳定"
	mood = mood.lerp(target, 1.0 - exp(-3.0 * delta))

	if mood.distance_to(previous) > 0.02:
		mood_changed.emit(mood_label(), mood)


## 找 PAD 空间里最近的情绪原型，作为可读标签。
func mood_label() -> String:
	var best := "平静"
	var best_distance := INF
	for key in MOOD_PROTOTYPES.keys():
		var prototype: Vector3 = MOOD_PROTOTYPES[key]
		var distance := mood.distance_squared_to(prototype)
		if distance < best_distance:
			best_distance = distance
			best = key
	return best


## 三个派生倾向：情绪层真正的输出。

func aggression() -> float:
	# 愤怒 = 愉悦低 + 唤醒高 + 支配高
	return clampf(0.45 + 0.70 * mood.y + 0.55 * mood.z - 0.60 * mood.x, 0.0, 1.0)


func fear() -> float:
	# 恐惧 = 愉悦低 + 唤醒高 + 支配低
	return clampf(0.45 + 0.75 * mood.y - 0.65 * mood.z - 0.65 * mood.x, 0.0, 1.0)


func curiosity() -> float:
	return clampf(
		0.30 + 0.45 * mood.y + 0.45 * mood.x + 0.35 * float(personality["openness"]),
		0.0, 1.0
	)
```

三个函数就把 PAD 空间切成了可用的行为参数：中性心情下 `aggression ≈ 0.45`、`fear ≈ 0.45`，都低于行动阈值，所以生物默认只是闲逛。

### 代码 2：`emotion_creature.gd` —— 情绪驱动的行为选择

```gdscript
extends CharacterBody2D
class_name EmotionalCreature

signal barked(text: String)

@export var max_speed: float = 150.0
@export var notice_radius: float = 260.0
@export var personal_space: float = 78.0
@export var bark_interval: float = 4.0
@export var personality_override: Dictionary = {}

var model: EmotionModel
var player: Node2D

var _wander_dir := Vector2.RIGHT
var _wander_timer := 0.0
var _bark_timer := 0.0
var _goal_timer := 0.0
var _seen_player := false

const BARKS := {
	"愤怒": ["别逼我动手！", "你完了！"],
	"恐惧": ["别、别过来！", "我打不过你的……"],
	"兴奋": ["来啊！", "今天打得过瘾！"],
	"快乐": ["嘿，心情不错。", "一起走走？"],
	"悲伤": ["……算了。", "我不想说话。"],
	"警觉": ["谁在那儿？", "我盯着你呢。"],
	"平静": ["……", "有事吗？"],
	"无聊": ["好无聊啊。", "今天又没架打。"],
}


func _ready() -> void:
	model = EmotionModel.new(personality_override)
	model.mood_changed.connect(_on_mood_changed)


func _physics_process(delta: float) -> void:
	if player == null or not is_instance_valid(player):
		player = get_tree().get_first_node_in_group("player")

	model.update(delta)
	_bark_timer = maxf(0.0, _bark_timer - delta)
	_goal_timer = maxf(0.0, _goal_timer - delta)

	var desired := _decide(delta)
	velocity = velocity.move_toward(desired, max_speed * 5.0 * delta)
	move_and_slide()


## 情绪 → 行为：恐惧优先逃跑，愤怒优先追击，其余闲逛。
func _decide(delta: float) -> Vector2:
	if player == null:
		return _wander(delta)

	var offset := player.global_position - global_position
	var distance := offset.length()
	if distance < 0.01:
		return Vector2.ZERO
	var direction := offset / distance

	if distance > notice_radius:
		_seen_player = false
		return _wander(delta)

	if not _seen_player:
		_seen_player = true
		# 第一次看见玩家：评估为"潜在威胁"，而不是直接进入战斗
		model.appraise(&"threat_seen", 0.5)

	var fear := model.fear()
	var anger := model.aggression()

	if fear > 0.52 and fear > anger:
		return -direction * max_speed * (0.75 + fear)

	if anger > 0.55:
		if distance > personal_space:
			return direction * max_speed * (0.55 + anger)
		# 贴脸成功：评估为一次小目标达成，但要限频，避免情绪刷满
		if _goal_timer <= 0.0:
			_goal_timer = 2.5
			model.appraise(&"goal_achieved", 0.35)
		return -direction * max_speed * 0.35

	return _wander(delta)


func _wander(delta: float) -> Vector2:
	_wander_timer -= delta
	if _wander_timer <= 0.0:
		_wander_timer = randf_range(0.8, 2.0)
		_wander_dir = Vector2.RIGHT.rotated(randf() * TAU)
	var pace := 0.35 * (0.8 + model.curiosity() * 0.4)
	return _wander_dir * max_speed * pace


func _on_mood_changed(label: String, _pad: Vector3) -> void:
	# 心情变更时说一说，但限频，避免每帧刷屏
	if _bark_timer > 0.0:
		return
	_bark_timer = bark_interval
	var lines: Array = BARKS.get(label, ["……"])
	barked.emit(lines.pick_random())
```

注意 `_decide()` 里没有任何 `change_state("chase")` 之类的调用。行为切换是**每帧根据情绪倾向重新取舍**的结果，情绪就是那个“取舍函数”。

### 代码 3：`emotion_demo.gd` —— 可运行的最小演示

```gdscript
extends Node2D

var player: Node2D
var creature: EmotionalCreature
var hud: Label
var bark_label: Label


func _ready() -> void:
	var view := get_viewport_rect().size

	player = _make_player(view * 0.5 + Vector2(-260, 0))
	add_child(player)

	creature = EmotionalCreature.new()
	# 一个"神经质高、宜人性低、外向一般"的暴脾气
	creature.personality_override = {
		"neuroticism": 0.72,
		"agreeableness": 0.35,
		"extraversion": 0.45,
		"openness": 0.60,
		"conscientiousness": 0.40,
	}
	creature.position = view * 0.5 + Vector2(260, 0)
	creature.barked.connect(_on_barked)

	var shape := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 14.0
	shape.shape = circle
	creature.add_child(shape)

	var body := Polygon2D.new()
	body.polygon = _circle_points(16.0, 18)
	body.color = Color(0.95, 0.55, 0.35)
	creature.add_child(body)

	add_child(creature)
	_build_hud()


func _process(delta: float) -> void:
	# 玩家标记跟随鼠标，方便把生物"逼"到墙角
	player.global_position = player.global_position.move_toward(
		get_global_mouse_position(), 240.0 * delta
	)

	var m := creature.model
	hud.text = "P %+.2f   A %+.2f   D %+.2f\n心情：%s\n攻击 %.2f ｜ 恐惧 %.2f ｜ 好奇 %.2f" % [
		m.mood.x, m.mood.y, m.mood.z, m.mood_label(),
		m.aggression(), m.fear(), m.curiosity(),
	]


func _make_player(pos: Vector2) -> Node2D:
	var node := Node2D.new()
	node.name = "Player"
	node.position = pos
	node.add_to_group("player")

	var triangle := Polygon2D.new()
	triangle.polygon = PackedVector2Array([
		Vector2(0, -14), Vector2(12, 10), Vector2(-12, 10),
	])
	triangle.color = Color(0.35, 0.75, 1.0)
	node.add_child(triangle)
	return node


func _circle_points(radius: float, segments: int) -> PackedVector2Array:
	var points := PackedVector2Array()
	for i in segments:
		points.append(Vector2.RIGHT.rotated(TAU * i / segments) * radius)
	return points


func _build_hud() -> void:
	var layer := CanvasLayer.new()
	add_child(layer)

	hud = Label.new()
	hud.position = Vector2(16, 12)
	hud.add_theme_font_size_override("font_size", 16)
	layer.add_child(hud)

	bark_label = Label.new()
	bark_label.position = Vector2(16, 110)
	bark_label.add_theme_font_size_override("font_size", 20)
	bark_label.modulate = Color(1.0, 0.85, 0.4)
	layer.add_child(bark_label)

	var panel := VBoxContainer.new()
	panel.position = Vector2(16, 160)
	panel.custom_minimum_size = Vector2(180, 0)
	layer.add_child(panel)

	var buttons := [
		["被夸奖", &"praised"],
		["被辱骂", &"insulted"],
		["被攻击", &"hurt"],
		["队友倒下", &"ally_hurt"],
		["发现宝箱", &"discovery"],
		["任务完成", &"goal_achieved"],
	]
	for item in buttons:
		var button := Button.new()
		button.text = str(item[0])
		var event: StringName = item[1]
		button.pressed.connect(_press_event.bind(event))
		panel.add_child(button)


func _press_event(event: StringName) -> void:
	creature.model.appraise(event, 1.0)


func _on_barked(text: String) -> void:
	bark_label.text = "「%s」" % text
	bark_label.modulate.a = 1.0
	var tween := create_tween()
	tween.tween_interval(2.5)
	tween.tween_property(bark_label, "modulate:a", 0.0, 0.6)
```

### 运行后可以观察到的现象

1. 开局心情是“平静”，生物随机漫游，偶尔说一句“有事吗？”；
2. 把鼠标（玩家）靠近到 260 像素内，第一次触发 `threat_seen`，心情滑向“警觉”，它会冒出一句“谁在那儿？”；
3. 连续点两次“被攻击”，恐惧与愤怒同时升高；由于支配感 D 是负的，`fear` 压过 `aggression`，生物朝反方向逃跑；
4. 点“被辱骂”，D 变正，`aggression` 反超，生物转身冲过来，贴脸后又评估出一次“小目标达成”，慢慢降温；
5. 打开 HUD 观察：每次事件后 PAD 都会先跳一下，再用两三秒平滑回落，不会瞬间归零——这就是情绪与心情的时间差；
6. 什么都不按，半分钟后所有 `emotions` 清空，`mood` 回到人格基线，生物重新开始闲逛。

## 四、实践要点

1. **情绪不是状态，是参数**。不要把 “Angry” 写成状态机状态，否则行为树和情绪层会互相打架。本文的输出是 `aggression / fear / curiosity` 三个连续值，交给谁用都行。
2. **三个时间尺度必须分开存**。`emotions` 秒级衰减、`mood` 分钟级漂移、`personality` 恒定。混在一起写，最后一定会变成“记仇一辈子”或“毫无个性”的二选一。
3. **OCC 映射表要做成数据**。本文用 `const` 字典是为了单文件可运行；正式项目应换成 `Resource` 或 JSON，让策划直接调 PAD 偏移和衰减率，程序不再参与数值调优。
4. **衰减用“减法”，心情用“平滑”**。情绪强度线性回落到 0，心情用 `lerp` 追目标值，两条曲线职责不同：前者决定“这次情绪持续多久”，后者决定“心情变化有多黏”。
5. **行为切换要加迟滞**。本文用 `fear > 0.52` 与 `aggression > 0.55` 两个不同的阈值，避免两个倾向接近时每帧来回抖。更严谨的做法是给每个行为一个进入阈值和一个退出阈值。
6. **PAD 的方向比数值重要**。愤怒与恐惧的区别只在 D 的符号；如果你把 `fear()` 里的 `-0.65 * mood.z` 写成 `+`，两种情绪就会完全分不开。调参前先画一遍二维投影。
7. **情绪要可观测**。HUD 上的 PAD 数值和三个倾向是开发期最有用的调试工具。上线后可以关掉，但排查“NPC 行为诡异”时，先看情绪，往往比看行为树快。
8. **和 LLM 对话结合时，别让模型自由发挥情绪**。把 `mood_label()` 和 PAD 数值作为事实写进 system prompt（例如“你现在心情：恐惧 P=-0.6 A=0.7 D=-0.5，请用简短、退缩的语气说话”），情绪数值由游戏逻辑掌握，模型只负责措辞。
9. **性能上非常便宜**。每帧只是几十次浮点运算和一次字典遍历，几十上百个 NPC 都不构成瓶颈；真正要小心的是 `mood_changed` 信号驱动的 UI / 对话请求，记得限频（本文用 `bark_interval`）。
10. **人格不是越多维越好**。大五人格（OCEAN）已经足够产生可感知的个体差异；像 Extreme AI 那样细到 30 个 facet，需要配套的行为树和内容量才撑得起来，否则只是参数表上的一串数字。

## 五、延伸阅读

- [GDC Vault — Driving Emotionally Expressive NPC Animations and Behaviors with a Designer Friendly Pipeline](https://gdcvault.com/play/1027231/AI-Summit-Driving-Emotionally-Expressive)：Square Enix 的情绪管线实践，把 emotion / mood / personality / liking 四层拆开，并说明情绪如何一路影响动画与决策。
- [FAtiMA Toolkit（ACM）](https://dl.acm.org/doi/fullHtml/10.1145/3510822)：完整的 OCC 社会情绪智能体框架，包含 22 类情绪、情绪衰减和社交关系，适合对照本文的极简实现阅读。
- [Emotional models para NPCs: OCC, PAD y cómo aplicarlos](https://spotdoggames.com/tutoriales/emotional-models-occ-pad/)：把 OCC 的离散分类与 PAD 的连续空间放在一起讲，并给出两者互补使用的工程建议。
- [NPCs as People, Too: The Extreme AI Personality Engine（arXiv）](https://arxiv.org/pdf/1609.04879v1)：基于大五人格 30 个 facet 的人格引擎，演示如何让人格真正影响行为树的选择。
- [PAD Emotional State Scale](https://en.arabpsychology.com/scales/pad-emotional-state-scale/)：PAD 三维量表的经典操作化定义（18 组双极形容词、9 点量表），理解三个维度的语义边界。
- [Godot Docs — Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html)：本文演示里用来让对话气泡淡出的动画 API，配合 `CanvasLayer` 做 HUD 很方便。
