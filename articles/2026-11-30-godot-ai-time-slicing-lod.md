# Godot 4 大规模 AI 性能优化：用时间切片与 AI LOD 稳住帧率

- **日期**：2026-11-30（Asia/Shanghai）
- **适用版本**：Godot 4.x（GDScript，无需插件、素材或外部服务）
- **难度**：进阶
- **主题关键词**：AI 性能优化、时间切片、Time Slicing、AI LOD、分帧更新、帧预算、轮转调度、`Time.get_ticks_usec`
- **来源链接**：
  - [cite:1] [Godot 官方文档：CPU optimization](https://docs.godotengine.org/en/stable/tutorials/performance/cpu_optimization.html)
  - [cite:2] [Godot 官方文档：Time 类参考](https://docs.godotengine.org/en/stable/classes/class_time.html)
  - [cite:3] [Ben Sunshine-Hill：Phenomenal AI Level-of-Detail Control with the LOD Trader](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter14_Phenomenal_AI_Level-of-Detail_Control_with_the_LOD_Trader.pdf)
  - [cite:4] [Brian Tan & Gabriel Wong：Effective Load Management Technique for AI Characters in Games](https://f227910a-c23b-4b5b-b3bc-5126ddbf962a.filesusr.com/ugd/c13584_ddfcf8ae25e14cb99f3d52d9a3289ebf.pdf)

> 与历史文章的边界：本文不设计新的寻路、群体转向、编队或决策算法，而是研究**大量已有 AI 如何在有限 CPU 时间内运行**。核心是一个集中式调度器：用时间切片限制每帧 AI 工作量，再用 AI LOD 降低远处角色的决策频率与决策质量。

---

## 一、AI 数量增加后，问题往往不只是“单个算法太慢”

假设有 900 个 NPC，每个 NPC 都在自己的 `_process()` 中完成感知、选目标、评分和转向。即使单次决策只有很短的时间，把所有决策叠加到同一帧，也可能形成明显的 CPU 峰值。

可以先写一个用于定位问题的近似式：

```text
每帧 AI 成本 ≈ 本帧参与决策的 NPC 数 × 单次决策成本 + 调度与移动成本
```

这个式子指出了两个不同的优化入口：

1. **减少本帧做决策的数量**：把昂贵工作分散到后续帧，即时间切片；
2. **降低部分 NPC 的决策成本或频率**：近处精细、远处粗略，即 AI LOD。

Godot 官方 CPU 优化文档首先强调的不是某个“最快 API”，而是**测量瓶颈**：使用分析器找到真正消耗时间的函数，再针对瓶颈优化。[cite:1] 因此，本文示例也会显示每帧实际决策数和调度耗时，而不是把“看起来流畅”当作优化完成的证据。

## 二、核心概念

### 2.1 把连续移动与离散决策分开

很多 AI 可以拆成两部分：

- **便宜的连续部分**：根据已有速度移动、播放动画、插值朝向；
- **较贵的离散部分**：重新感知、选择目标、规划路径、评估行动。

如果目标每秒重新选择 4 次，不代表角色只能每秒移动 4 次。角色仍然可以在每个渲染帧按 `delta` 移动，只是沿用最近一次决策得到的速度或目标。

本文示例正是这样处理：`integrate()` 每帧更新所有角色的位置，`think()` 只由调度器按预算调用。这样，降低思考频率不会让远处 NPC 的移动自动变成低频跳动。

### 2.2 时间切片：给每帧 AI 工作设置软预算

时间切片的基本流程是：

1. 用 `Time.get_ticks_usec()` 读取当前微秒计数；
2. 根据预算算出本帧截止时间；
3. 从上次游标的位置继续遍历 NPC；
4. 每完成一个工作单元就检查时间；
5. 到达预算后保存游标，下一帧继续。

`Time.get_ticks_usec()` 返回引擎启动以来经过的微秒数，适合测量这种相对时间间隔，不应被当作日期或墙上时钟使用。[cite:2]

这里的预算是**软上限**，不是硬实时保证。GDScript 的一次普通函数调用不能在执行到一半时被调度器抢占，所以总耗时应理解为：

```text
实际耗时 ≈ 已检查/已完成的任务 + 当前最后一个任务的超额部分
```

如果单次 `think()` 本身就要 20 ms，那么把预算设成 1 ms 也没有用。此时应先拆分单次任务或优化其内部算法。

### 2.3 AI LOD：降低“思考细节”，而不只是降低模型面数

图形 LOD 会根据距离切换模型细节；AI LOD 则根据角色对当前玩法的重要性，调整感知、决策或模拟质量。《Game AI Pro》的 LOD Trader 一章把 AI LOD 描述为一个资源分配问题：不同角色可以获得不同细节等级，而这些选择会影响整体 AI 成本。[cite:3]

本文使用一个容易观察的三级示例：

| 等级 | 示例距离 | 决策间隔 | 示例行为 |
|---|---:|---:|---|
| `FULL` | 220 像素以内 | 0.10 秒 | 追踪时预测玩家短时间后的位置 |
| `REDUCED` | 220～520 像素 | 0.25 秒 | 直接追踪，不做预测 |
| `BACKGROUND` | 520 像素以外 | 1.00 秒 | 低速、粗粒度漫游 |

这些数值只是演示参数，不是通用标准。真正的分级依据还可以包含：是否可见、是否正在战斗、是否靠近任务目标、是否被玩家注视，以及角色对剧情的重要性。

Tan 与 Wong 的负载管理研究也把 AI LOD 与任务调度联系起来：调度器根据角色重要性和当前 CPU 负载调整更新周期，同时控制每帧时间预算。[cite:4] 这提示我们，时间切片与 AI LOD 最好协同设计，而不是写成两套互不知情的系统。

### 2.4 为什么既需要游标，又需要“下次思考时间”

只有“每帧处理前 20 个 NPC”会造成明显的不公平：如果每帧都从头开始，列表后面的 NPC 永远得不到更新。本文用 `cursor` 保存轮转位置，保证工作从上次停止处继续。

只有轮转还不够。若远处 NPC 每秒只需思考一次，却仍每次都执行完整决策，AI LOD 就没有节省多少成本。因此，每个角色还有 `next_think_usec`：

- 尚未到时间：只做一次便宜的检查，跳过；
- 已到时间：执行决策，并按 LOD 设置下一次到期时间；
- 从远处突然变成近处高优先级：立即清除等待时间，避免最坏还要等一秒才响应。

## 三、单文件可运行示例

### 3.1 运行方法

1. 新建 Godot 4 项目，创建根节点为 `Node2D` 的场景；
2. 新建 `ai_scheduler_demo.gd`，粘贴下方完整代码并挂到根节点；
3. 按 F6 运行当前场景。程序会生成 900 个纯数据 NPC 和一个自动移动的玩家标记；
4. 按 **Space** 依次切换三种模式：每帧全量更新、仅时间切片、时间切片 + AI LOD；
5. 按 **↑ / ↓** 调整每帧 AI 预算。观察左上角的本帧耗时、实际决策次数和 NPC 颜色变化。

NPC 颜色对应 LOD：红色为 `FULL`，橙色为 `REDUCED`，蓝色为 `BACKGROUND`。HUD 中的耗时只用于观察当前示例，不是跨设备性能结论；正式发布前仍应使用 Godot Profiler 测量目标平台。

### 3.2 完整 GDScript

```gdscript
extends Node2D
## Godot 4.x：时间切片 + AI LOD 单文件演示。
## Space：切换模式；Up/Down：调整每帧 AI 软预算。

enum Mode { NAIVE, TIME_SLICED, TIME_SLICED_LOD }
enum Tier { FULL, REDUCED, BACKGROUND }

const AGENT_COUNT := 900
const THINK_INTERVAL_SECONDS := [0.10, 0.25, 1.00]
const TIER_COLORS := [
	Color(1.0, 0.30, 0.25),
	Color(1.0, 0.72, 0.20),
	Color(0.25, 0.62, 1.0),
]
const MODE_NAMES := [
	"Naive: every agent thinks every frame",
	"Time slicing: round-robin within budget",
	"Time slicing + AI LOD: due times and quality tiers",
]


class Agent:
	extends RefCounted

	const CHASE_RADIUS_SQUARED := 260.0 * 260.0

	var position := Vector2.ZERO
	var velocity := Vector2.ZERO
	var wander_target := Vector2.ZERO
	var tier: int = Tier.BACKGROUND
	var next_think_usec := 0

	func integrate(delta: float, bounds: Rect2) -> void:
		# 连续移动每帧执行，不因思考降频而停顿。
		position += velocity * delta
		position.x = wrapf(position.x, bounds.position.x, bounds.end.x)
		position.y = wrapf(position.y, bounds.position.y, bounds.end.y)

	func think(
		player_position: Vector2,
		player_velocity: Vector2,
		new_tier: int,
		bounds: Rect2,
		rng: RandomNumberGenerator
	) -> void:
		if position.distance_squared_to(wander_target) < 20.0 * 20.0:
			wander_target = Vector2(
				rng.randf_range(0.0, bounds.size.x),
				rng.randf_range(0.0, bounds.size.y)
			)

		var target := wander_target
		var speed := 28.0
		var to_player := player_position - position

		if to_player.length_squared() < CHASE_RADIUS_SQUARED:
			target = player_position
			speed = 72.0
			if new_tier == Tier.FULL:
				# 只有最高细节等级做短时预测；限制速度避免首帧异常放大。
				target += player_velocity.limit_length(240.0) * 0.25
		elif new_tier == Tier.BACKGROUND:
			speed = 16.0

		velocity = (target - position).normalized() * speed


var agents: Array = []
var rng := RandomNumberGenerator.new()
var world_bounds := Rect2()
var player_position := Vector2.ZERO
var player_velocity := Vector2.ZERO
var elapsed := 0.0

var mode: int = Mode.TIME_SLICED_LOD
var budget_ms := 1.50
var cursor := 0
var decisions_this_frame := 0
var ai_time_usec := 0


func _ready() -> void:
	rng.seed = 20261130 # 固定种子，便于重复比较三种模式。
	world_bounds = Rect2(Vector2.ZERO, get_viewport_rect().size)
	player_position = world_bounds.get_center()

	for i in AGENT_COUNT:
		var agent := Agent.new()
		agent.position = Vector2(
			rng.randf_range(0.0, world_bounds.size.x),
			rng.randf_range(0.0, world_bounds.size.y)
		)
		agent.wander_target = agent.position
		agents.append(agent)


func _process(delta: float) -> void:
	elapsed += delta
	var previous_player := player_position
	player_position = world_bounds.get_center() + Vector2(
		cos(elapsed * 0.65) * world_bounds.size.x * 0.28,
		sin(elapsed * 0.90) * world_bounds.size.y * 0.30
	)
	player_velocity = (player_position - previous_player) / maxf(delta, 0.0001)

	# 沿用旧速度做便宜的连续积分；随后按模式更新部分决策。
	for agent in agents:
		agent.integrate(delta, world_bounds)

	decisions_this_frame = 0
	var started := Time.get_ticks_usec()
	match mode:
		Mode.NAIVE:
			_run_naive()
		Mode.TIME_SLICED:
			_run_sliced(false)
		Mode.TIME_SLICED_LOD:
			_run_sliced(true)
	ai_time_usec = Time.get_ticks_usec() - started

	queue_redraw()


func _run_naive() -> void:
	# 对照组：所有 NPC 每帧都做完整决策，不查预算或到期时间。
	for agent in agents:
		agent.tier = Tier.FULL
		agent.think(player_position, player_velocity, Tier.FULL, world_bounds, rng)
		decisions_this_frame += 1


func _run_sliced(use_lod: bool) -> void:
	var started := Time.get_ticks_usec()
	var budget_usec := maxi(1, int(budget_ms * 1000.0))
	var inspected := 0

	while inspected < agents.size():
		# 至少检查一个工作单元；预算只能在任务之间执行，因此是软上限。
		if inspected > 0 and Time.get_ticks_usec() - started >= budget_usec:
			break

		var agent: Agent = agents[cursor]
		cursor = (cursor + 1) % agents.size()
		inspected += 1

		var new_tier: int = _select_tier(agent.position) if use_lod else Tier.FULL

		# 数字越小，细节和紧急程度越高；升级时立即允许重新思考。
		if use_lod and new_tier < agent.tier:
			agent.next_think_usec = 0
		agent.tier = new_tier

		var now := Time.get_ticks_usec()
		if use_lod and now < agent.next_think_usec:
			continue

		agent.think(
			player_position,
			player_velocity,
			new_tier,
			world_bounds,
			rng
		)
		var interval: float = THINK_INTERVAL_SECONDS[new_tier] if use_lod else 0.0
		agent.next_think_usec = now + int(interval * 1_000_000.0)
		decisions_this_frame += 1


func _select_tier(agent_position: Vector2) -> int:
	var distance_squared := agent_position.distance_squared_to(player_position)
	if distance_squared < 220.0 * 220.0:
		return Tier.FULL
	if distance_squared < 520.0 * 520.0:
		return Tier.REDUCED
	return Tier.BACKGROUND


func _unhandled_input(event: InputEvent) -> void:
	if not (event is InputEventKey) or not event.pressed or event.echo:
		return

	match event.keycode:
		KEY_SPACE:
			mode = (mode + 1) % Mode.size()
		KEY_UP:
			budget_ms = minf(4.0, budget_ms + 0.25)
		KEY_DOWN:
			budget_ms = maxf(0.25, budget_ms - 0.25)


func _draw() -> void:
	for agent in agents:
		var radius := 3.0 if agent.tier == Tier.FULL else 2.0
		draw_circle(agent.position, radius, TIER_COLORS[agent.tier])

	draw_circle(player_position, 8.0, Color.WHITE)
	draw_rect(Rect2(8.0, 8.0, 690.0, 72.0), Color(0.02, 0.03, 0.05, 0.88))

	var font := ThemeDB.fallback_font
	draw_string(font, Vector2(16.0, 28.0), MODE_NAMES[mode])
	draw_string(
		font,
		Vector2(16.0, 49.0),
		"AI: %.3f ms | budget: %.2f ms | decisions: %d/%d" % [
			ai_time_usec / 1000.0,
			budget_ms,
			decisions_this_frame,
			agents.size(),
		]
	)
	draw_string(
		font,
		Vector2(16.0, 70.0),
		"Space: cycle mode | Up/Down: budget | red/full, orange/reduced, blue/background"
	)
```

## 四、如何阅读实验结果

### 4.1 不要只比较平均决策总数

每帧全量模式固定执行 900 次决策。时间切片模式的决策数会随单次成本与预算变化；加入 AI LOD 后，一部分 NPC 虽被游标检查，却因为尚未到期而跳过，所以实际 `think()` 次数通常会进一步下降。

但要注意：**决策次数减少并不自动等于帧率提升**。如果主要瓶颈在绘制 900 个圆、物理碰撞或其他系统，缩短 `think()` 时间也无法解决整个问题。应先通过 Profiler 确认 AI 脚本确实是瓶颈。[cite:1]

### 4.2 同时观察峰值、响应时间和行为正确性

至少记录以下指标：

- AI 调度耗时的平均值与高位帧峰值；
- 每帧检查的 NPC 数与真正执行决策的 NPC 数；
- 不同 LOD 的最长等待时间；
- 玩家突然接近时，NPC 是否立即恢复高优先级；
- 是否出现目标长期不更新、路径过期或攻击判定延迟。

示例的“立即升级”只处理空间距离导致的变化。实际项目还应让受伤、被攻击、进入玩家视野等关键事件主动唤醒 NPC，而不是等轮转游标自然到达。

## 五、实践要点与常见误区

### 5.1 先限制单次任务，再谈帧预算

预算检查发生在两次任务之间，所以每个工作单元都应当足够小。一次完整的全图 A*、一次遍历全部 NPC 的感知查询，都可能轻易超出预算。可以把大型任务拆成“开始、处理一小批、保存状态、下一帧继续”几个阶段，或者先优化空间查询与缓存。

### 5.2 不要给数百个 NPC 各建一个高频 Timer

大量独立 Timer 只能决定“何时到期”，不能统一限制“本帧总共花多少时间”。集中式调度器可以同时管理优先级、轮转、公平性与预算；少量真正独立于负载的游戏事件则仍可使用 Timer 或信号。

### 5.3 游戏公平性逻辑不应跟着 LOD 降级

以下逻辑通常不应因为 NPC 很远或本帧预算不足而被任意跳过：

- 已发生伤害、死亡、掉落等事务性结果；
- 联机同步所需的关键状态；
- 会改变任务成败的计时与条件；
- 玩家已经明显观察到的攻击前摇和命中承诺。

AI LOD 更适合降低“重新感知、重新选目标、重新规划”的成本，而不是改变既定规则来偷偷优待或惩罚玩家。

### 5.4 物理查询要放在合适的处理阶段

本例只做向量运算，所以在 `_process()` 中调度即可。若 `think()` 会直接查询物理空间或发射射线，应根据项目把调度放入 `_physics_process()`，或把请求排队后由物理阶段统一执行。不要简单复制本例后，在任意时机混用需要物理同步的查询。

### 5.5 给 LOD 边界加入滞回

示例直接用 220 和 520 像素分级，便于阅读。真实项目中，NPC 在阈值附近来回移动时可能频繁切换等级。可以设置不同的进入与离开距离，例如“进入 210 像素才升级，离开 240 像素才降级”，并记录切换次数，避免 LOD 自身制造额外抖动。

### 5.6 把自适应预算当作后续优化，而不是第一步

可以根据最近帧耗时动态增减 AI 预算，但调节回路本身也可能振荡。先用固定预算建立可重复的基线，确认 profiler 数据、LOD 正确性和最坏任务成本后，再考虑根据帧压力调整预算。论文中的弹性调度提供了理论方向，并不意味着所有项目都需要完整的动态控制系统。[cite:4]

## 六、可以继续扩展的方向

1. **优先级队列**：战斗 NPC 先于纯背景 NPC，但仍需保留轮转或老化机制，避免低优先级永久饥饿；
2. **分阶段任务**：把路径搜索、感知批处理等任务做成可恢复的小型状态机；
3. **更多 LOD 维度**：除距离外加入可见性、剧情重要性和玩家注意力；
4. **空间索引**：先减少感知查询的候选数量，再用时间切片控制剩余成本；
5. **分平台预算**：桌面端、移动端与主机分别测量，不复用未经验证的毫秒数。

## 七、小结

大规模 AI 优化不是简单地“让所有 NPC 少更新”。更可靠的结构是：

- 每帧保留便宜的连续移动；
- 用轮转游标与软时间预算分散离散决策；
- 用 AI LOD 控制不同角色的思考频率和质量；
- 对关键事件立即唤醒，保证响应与游戏规则正确；
- 用 Profiler、帧峰值和行为测试共同验证结果。

时间切片解决“本帧做多少”，AI LOD 解决“每个角色值得做多少”。两者结合，才能在规模、响应速度与表现质量之间进行可测量的权衡。

## 延伸阅读

- [Godot：CPU optimization——先定位瓶颈，再优化脚本](https://docs.godotengine.org/en/stable/tutorials/performance/cpu_optimization.html)
- [Godot：Time 类参考——`get_ticks_usec()` 等时间 API](https://docs.godotengine.org/en/stable/classes/class_time.html#class-time-method-get-ticks-usec)
- [Game AI Pro：Phenomenal AI Level-of-Detail Control with the LOD Trader](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter14_Phenomenal_AI_Level-of-Detail_Control_with_the_LOD_Trader.pdf)
- [Effective Load Management Technique for AI Characters in Games](https://f227910a-c23b-4b5b-b3bc-5126ddbf962a.filesusr.com/ugd/c13584_ddfcf8ae25e14cb99f3d52d9a3289ebf.pdf)
