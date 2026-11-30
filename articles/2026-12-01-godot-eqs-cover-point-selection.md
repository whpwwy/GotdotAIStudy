# Godot 4 环境查询系统（EQS）实战：让敌人自己算出最佳掩体站位

- **日期**：2026-12-01（Asia/Shanghai）
- **适用版本**：Godot 4.x（GDScript，无需插件、素材或外部服务）
- **难度**：进阶
- **主题关键词**：EQS、环境查询系统、Environment Query System、Generator 生成器、Test 评分、候选点采样、掩体点选择、归一化、加权评分
- **来源链接**：
  - [cite:1] [Godot Asset Library：Godot Environment Query Orchestrator (GEQO)](https://godotengine.org/asset-library/asset/5046)
  - [cite:2] [Unreal Engine 文档：Environment Query System Overview](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-overview-in-unreal-engine)
  - [cite:3] [Unreal Engine 文档：Environment Query System Quick Start](https://dev.epicgames.com/documentation/en-us/unreal-engine/environment-query-system-quick-start)
  - [cite:4] [Godot Q&A：How to detect cover places at 3D scenes?](https://godotengine.org/qa/75796/how-to-detect-cover-places-at-3d-scenes)

> **与历史文章的边界**：本文不重复寻路（NavigationAgent）、流场、影响图、效用 AI、感知视野或行为树控制流。它解决的是另一个问题：**候选位置怎么生成、怎么打分、怎么选出“站哪儿最好”**。影响图是对整张网格持续累积的战场热力图；EQS 则是为某一次决策临时生成离散候选点并排序。感知系统回答“我看得见什么”，EQS 回答“我该站到哪儿”。

---

## 一、为什么需要环境查询系统

战斗里的敌人经常面对同一个问题：

> 我正被玩家压制，应该躲到哪一块掩体后面？

最直觉的写法是遍历场景里所有 `Cover` 标记，算一下距离，选最近的。但“最近的掩体”往往不是“最好的掩体”：

- 掩体可能只挡住了玩家的一半视野，敌人一探头就会中弹；
- 掩体可能离玩家太近，被冲脸时没有反应时间；
- 掩体可能在敌人身后，跑过去要横穿整片开阔地；
- 多个敌人可能同时选中同一个掩体，挤成一团。

正确的判断需要同时考虑**多个维度**：是否遮挡、离威胁多远、离自己多远、是否在墙里、是否可达。如果把这些条件直接写成一串 `if`，代码会迅速变成难以维护的“意大利面”。

EQS（Environment Query System，环境查询系统）把这个过程抽象成三个可组合的部分：

```text
一次 Query = Context（相对谁问） + Generator（候选点从哪来） + Tests（怎么打分）
```

这套思路最早在 Unreal Engine 中被系统化：EQS 通过生成器（Generator）产出候选 Item，再用一系列测试（Test）对 Item 做过滤与评分，最后返回最适合当前问题的那一个。[cite:2][cite:3] Godot 没有内置 EQS，但用几十行 GDScript 就能实现同样的结构；社区也有现成的节点化实现，例如 GEQO（Godot Environment Query Orchestrator），它用 GDExtension 提供生成器与测试节点。[cite:1]

本文会从零实现一个**可直接运行**的 2D 版本：敌人围绕玩家（威胁点）环形采样候选位置，评估掩体质量、自身距离与理想交战距离，挑出最高分的点并走过去。所有评分项都会在屏幕上用颜色画出来，方便你观察“AI 到底在想什么”。

---

## 二、核心概念

### 2.1 Context：查询的相对坐标系

同一个位置，对不同的参照物意义完全不同。掩体是否有效，取决于**威胁在哪个方向**。所以 EQS 把参与查询的对象显式拆成 Context：

- **Querier**：谁在问？本文里是敌人自己，它的当前位置参与“距离自己多远”的打分。
- **Threat / Target**：相对谁评估？本文里是玩家，射线的起点、环形采样的圆心都来自它。

把 Context 显式化之后，同一套查询可以复用：把 Threat 换成“最后已知的玩家位置”，敌人在丢失目标后依然能找到合理掩体。

### 2.2 Generator：候选点从哪里来

Generator 决定搜索空间。常见有四类：

| 生成器 | 做法 | 适用场景 |
|---|---|---|
| 环形采样 | 以威胁点为圆心，按若干半径与角度撒点 | 掩体、包抄位、射击位 |
| 网格采样 | 在区域内按固定间距铺点 | 区域巡逻、阵地选择 |
| 手工标记 | 读取 `cover_points` 分组里的节点 | 关卡设计师可控的掩体 |
| 导航网格随机点 | 从 NavigationServer 取可达随机点 | 大范围游荡、撤退点 |

本文实现环形采样，因为它的成本可控、可视化直观，而且天然符合“围绕威胁找位置”的战斗语义。注意：**生成器与测试是解耦的**——把环形换成分组标记，后面的评分代码一行都不用改。

### 2.3 Test：过滤与评分

Test 分两种职责：

1. **过滤（Filter）**：不合格直接淘汰，例如候选点落在墙里、不可达、超出射程。
2. **评分（Score）**：把某个维度映射到 `0..1`，再按权重相加。

过滤型测试适合处理“绝对不能接受”的情况；评分型测试适合处理“越怎样越好”的偏好。把所有条件都做成评分会导致 AI 偶尔接受明显荒谬的位置（比如墙里的点因为其他项分数高而胜出），所以要先过滤、后评分。

### 2.4 为什么必须归一化

掩体遮挡率是 `0..1`，距离是几十到几百像素，两者直接相加时，距离项会彻底压过遮挡项。EQS 的标准做法是：**每个 Test 输出统一归一化到 `0..1`，再乘权重求和**。

```text
score(item) = Σ wᵢ · normalize(testᵢ(item))
```

本文用两种归一化函数：

```text
线性衰减（越小越好）：
  norm(x) = 1 - clamp((x - min) / (max - min), 0, 1)

区间带（越接近理想值越好）：
  norm(x) = clamp(1 - |x - ideal| / tolerance, 0, 1)
```

区间带特别适合“交战距离”这种既不能太近、也不能太远的指标：太近会被冲脸，太远打不中。它比“越近越好”的单调函数更符合战斗设计。

### 2.5 权重与选择

归一化之后，权重才有可比性。本文示例使用：

- 掩体质量 `0.5`：活着最重要；
- 离自己的距离 `0.2`：别为了完美掩体跑半张地图；
- 理想交战距离 `0.3`：保持能打能撤的区间。

评分完成后，简单地取 Top-1 即可。工程上建议再加两个小机制：

- **滞回（hysteresis）**：新点必须比当前点高出一定阈值才切换，避免在两个几乎等分的点之间来回抖动；
- **查询间隔**：不需要每帧查询，`0.5s` 一次足够，也能顺带省性能。

### 2.6 EQS 在 AI 架构中的位置

EQS 不替代行为树或状态机，而是给它们提供“数据”。典型组合是：

```text
行为树节点：FindCover → 调用 EQS → 得到最佳点 → MoveTo(最佳点)
```

行为树负责“什么时候找掩体”，EQS 负责“掩体在哪”。这也是把它做成独立查询函数、而不是塞进状态机内部的原因。

---

## 三、可运行示例

### 3.1 场景搭建

新建一个 2D 场景，结构如下：

```text
Main (Node2D)
├── Walls (StaticBody2D)          # collision_layer = 1
│   ├── CollisionShape2D          # 若干矩形，摆成迷宫/矮墙
│   └── ...（可复制多个）
├── Player (CharacterBody2D)      # collision_layer = 2，加入分组 "player"
│   └── CollisionShape2D
└── Enemy (CharacterBody2D)       # collision_layer = 2，collision_mask = 1
    ├── CollisionShape2D          # CircleShape2D，半径 12
    └── enemy_cover_eqs.gd        # 挂本文脚本
```

关键设置：

- **墙体放在物理层 1**，敌人脚本用 `cover_mask = 1` 做射线检测，不会误把玩家当成掩体。
- **敌人的 `collision_mask` 设为 1**，它只会被墙挡住，不会把玩家顶飞；玩家只提供威胁坐标。
- 玩家可以是 `CharacterBody2D`，也可以是任何带位置的 `Node2D`（记得加入 `player` 分组）。

运行时用方向键或鼠标移动玩家，观察敌人如何换位，以及屏幕上候选点的颜色变化。

### 3.2 完整脚本

将下面代码保存为 `enemy_cover_eqs.gd`，挂到 `Enemy` 节点：

```gdscript
extends CharacterBody2D
## EQS 示例：环形生成候选点 → 过滤 → 多维度评分 → 选择最佳掩体点。

@export_group("查询设置")
@export var move_speed: float = 160.0        # 移动到最佳点的速度
@export var query_interval: float = 0.5      # 每隔多久重新查询一次
@export var ring_count: int = 3              # 环形层数
@export var points_per_ring: int = 16        # 每层采样点数
@export var min_radius: float = 90.0         # 距威胁最近半径
@export var max_radius: float = 260.0        # 距威胁最远半径
@export var cover_mask: int = 1              # 墙体所在的物理层
@export var debug_draw: bool = true
@export var verbose: bool = true

@export_group("评分权重")
@export var weight_cover: float = 0.5
@export var weight_self_distance: float = 0.2
@export var weight_threat_band: float = 0.3

@export_group("测试参数")
@export var self_distance_tolerance: float = 260.0   # 超过这个距离，自身距离项记 0 分
@export var preferred_threat_distance: float = 220.0 # 理想交战距离
@export var threat_distance_tolerance: float = 180.0 # 偏离理想值的容忍范围

const RAY_OFFSETS: Array[Vector2] = [
	Vector2(0, 0),
	Vector2(0, -14),
	Vector2(0, 14),
]

var _player: Node2D
var _best_point := Vector2.ZERO
var _current_score := -1.0
var _has_point := false
var _time_left := 0.0
var _debug_items: Array[Dictionary] = []
var _last_report := ""


func _ready() -> void:
	_player = get_tree().get_first_node_in_group("player") as Node2D
	if _player == null:
		push_warning("场景中缺少 group=player 的节点，EQS 已停用")
		set_physics_process(false)


func _physics_process(delta: float) -> void:
	_time_left -= delta
	if _time_left <= 0.0:
		_time_left = query_interval
		_run_query()

	if _has_point:
		var offset := _best_point - global_position
		if offset.length() > 8.0:
			velocity = offset.normalized() * move_speed
		else:
			velocity = Vector2.ZERO
	else:
		velocity = Vector2.ZERO

	move_and_slide()

	if debug_draw:
		queue_redraw()


# ---------------------------------------------------------------- 查询主体

func _run_query() -> void:
	if _player == null:
		return

	var space := get_world_2d().direct_space_state
	var threat := _player.global_position
	var items: Array[Dictionary] = []

	for ring in ring_count:
		var t := 0.0 if ring_count <= 1 else float(ring) / float(ring_count - 1)
		var radius := lerpf(min_radius, max_radius, t)
		for i in points_per_ring:
			var angle := TAU * float(i) / float(points_per_ring)
			var point := threat + Vector2.RIGHT.rotated(angle) * radius
			if _is_inside_wall(space, point):
				continue  # 过滤型测试：点落在墙里，直接淘汰
			items.append(_score_point(point, threat, space))

	_debug_items = items

	if items.is_empty():
		_has_point = false
		return

	items.sort_custom(func(a: Dictionary, b: Dictionary) -> bool:
		return a["score"] > b["score"]
	)

	var best: Dictionary = items[0]
	# 滞回：只有明显更好才换点，避免左右摇摆
	if not _has_point or best["score"] > _current_score + 0.03:
		_best_point = best["position"]
		_current_score = best["score"]
		_has_point = true

	_print_report(items)


func _score_point(point: Vector2, threat: Vector2, space: PhysicsDirectSpaceState2D) -> Dictionary:
	var cover := _cover_ratio(space, threat, point)
	var distance_self := global_position.distance_to(point)
	var distance_threat := threat.distance_to(point)

	# 各测试统一归一化到 0..1
	var cover_norm := cover
	var self_norm := _linear_score(distance_self, 0.0, self_distance_tolerance, true)
	var threat_norm := _band_score(distance_threat, preferred_threat_distance, threat_distance_tolerance)

	var total := (
		cover_norm * weight_cover
		+ self_norm * weight_self_distance
		+ threat_norm * weight_threat_band
	)

	return {
		"position": point,
		"score": total,
		"cover": cover_norm,
		"self_distance": self_norm,
		"threat_band": threat_norm,
	}


# ---------------------------------------------------------------- 具体测试

## 掩体测试：从威胁点向候选点打三条射线（中、上、下），统计被挡比例。
func _cover_ratio(space: PhysicsDirectSpaceState2D, threat: Vector2, point: Vector2) -> float:
	var blocked := 0
	for offset in RAY_OFFSETS:
		var params := PhysicsRayQueryParameters2D.create(threat, point + offset, cover_mask)
		var hit := space.intersect_ray(params)
		if not hit.is_empty():
			blocked += 1
	return float(blocked) / float(RAY_OFFSETS.size())


## 过滤测试：候选点是否与墙体重叠。
func _is_inside_wall(space: PhysicsDirectSpaceState2D, point: Vector2) -> bool:
	var params := PhysicsPointQueryParameters2D.new()
	params.position = point
	params.collision_mask = cover_mask
	params.collide_with_areas = false
	params.collide_with_bodies = true
	return not space.intersect_point(params, 1).is_empty()


func _linear_score(value: float, min_value: float, max_value: float, prefer_low: bool) -> float:
	var span := maxf(max_value - min_value, 0.001)
	var t := clampf((value - min_value) / span, 0.0, 1.0)
	return 1.0 - t if prefer_low else t


func _band_score(value: float, ideal: float, tolerance: float) -> float:
	if tolerance <= 0.0:
		return 1.0 if is_equal_approx(value, ideal) else 0.0
	return clampf(1.0 - absf(value - ideal) / tolerance, 0.0, 1.0)


# ---------------------------------------------------------------- 调试

func _print_report(items: Array[Dictionary]) -> void:
	if not verbose:
		return
	var parts: Array[String] = []
	for i in mini(3, items.size()):
		var item: Dictionary = items[i]
		parts.append(
			"%s score=%.2f cover=%.2f self=%.2f band=%.2f" % [
				item["position"], item["score"],
				item["cover"], item["self_distance"], item["threat_band"],
			]
		)
	var report := " | ".join(parts)
	if report != _last_report:
		_last_report = report
		print("[EQS] ", report)


func _draw() -> void:
	for item in _debug_items:
		var local_point := to_local(item["position"] as Vector2)
		var s: float = item["score"]
		draw_circle(local_point, 4.0, Color(1.0 - s, s, 0.2, 0.45))

	if _has_point:
		var best_local := to_local(_best_point)
		draw_circle(best_local, 7.0, Color(0.2, 0.9, 1.0, 0.9))
		draw_line(Vector2.ZERO, best_local, Color(0.2, 0.9, 1.0, 0.35), 2.0)
```

> 说明：`move_speed` 已做成导出变量，方便在检查器里调节；`_debug_items` 在每次查询后整体替换，`_draw()` 只负责把最近一次查询结果画出来。

### 3.3 你会看到什么

运行后，敌人周围（更准确地说，是玩家周围）会出现一圈圈半透明小点：

- **红色点**：综合分低，通常是没有掩体、离得太远或距离不合适的位置；
- **黄绿色点**：中等偏上；
- **青色大点**：当前选中的最佳点，并有一条线指向它。

控制台会输出 Top-3 的评分分解，例如：

```text
[EQS] (312, 208) score=0.86 cover=1.00 self=0.74 band=0.83 | ...
```

当玩家移动时，最佳点会重新计算。你会直观看到：敌人不会贴着玩家站，也不会跑到地图另一头，而是倾向于“有遮挡、距离适中、离自己不远”的位置——这正是三个测试项共同作用的结果。

### 3.4 换一个生成器：使用关卡标记的掩体点

如果关卡里已经手工摆了掩体点，只需替换候选点来源，评分代码完全不动：

```gdscript
func _generate_from_markers() -> Array[Vector2]:
	var points: Array[Vector2] = []
	for node in get_tree().get_nodes_in_group("cover_points"):
		if node is Node2D:
			points.append((node as Node2D).global_position)
	return points
```

然后把 `_run_query()` 中双层 `for` 循环替换为：

```gdscript
for point in _generate_from_markers():
	if _is_inside_wall(space, point):
		continue
	items.append(_score_point(point, threat, space))
```

这就是 EQS 的可组合性：**生成器决定“可选集合”，测试决定“好坏标准”**，两者互不耦合。

### 3.5 接到行为树/状态机里

把查询结果包装成一个普通函数，外部只关心“有没有找到”和“点在哪”：

```gdscript
func query_best_cover() -> Variant:
	_run_query()
	return _best_point if _has_point else null
```

行为树里的 `FindCover` 叶子节点调用它，成功则进入 `MoveTo`，失败则回退到“原地警戒”。EQS 本身不持有 AI 状态，因此不会和行为树/状态机的生命周期打架。

---

## 四、实践要点与常见坑

### 4.1 先过滤，再评分

墙里的点、不可达的点不应该靠“其他项分数低”被自然淘汰，因为它们可能因为掩体分满分而偶然胜出。示例用 `intersect_point` 做硬过滤；如果你的关卡有导航网格，还应加一条可达性测试（用 `NavigationServer2D.map_get_path` 或 `AStarGrid2D` 判断），否则敌人可能选中一个“完美但过不去”的位置。

### 4.2 单条射线判断掩体太乐观

只从威胁点向候选点中心打一条射线，会把“只挡住胸口、露出脑袋”的位置算作满分掩体。示例用三条平行射线（中、上、下）采样遮挡比例，成本只增加两倍，但结果稳健得多。3D 版本同理：把 `PhysicsRayQueryParameters2D` 换成 `PhysicsRayQueryParameters3D`，偏移改为 `Vector3(0, 0.3, 0)` 之类的肩高/头高采样。

### 4.3 距离项用区间带，不要用“越近越好”

“越近越好”会让敌人贴脸，失去反应时间；“越远越好”会让敌人永远不接战。区间带把设计意图（理想交战距离 ± 容忍范围）直接编码进评分函数，调参时只需要改两个数字。

### 4.4 权重不是随便填的

推荐流程：

1. 先把所有权重设为 0，只保留一个测试项，观察它的分数分布是否合理；
2. 逐项叠加，确认每一项都能在画面上产生符合直觉的差异；
3. 最后再调权重比例。权重是“偏好”，不是“物理定律”，必须能解释清楚。

### 4.5 抖动与性能

- **抖动**：两个候选点分数相近时，敌人会在它们之间反复横跳。示例用 `+0.03` 的滞回阈值解决；还可以对目标点做插值、或限制换点频率。
- **性能**：`3 层 × 16 点 × 3 条射线 = 144` 次射线检测，每 0.5 秒一次，对单个敌人完全可接受。但如果有 200 个敌人同时查询，仍应做预算控制：降低远处敌人的查询频率、减少采样点、或把查询结果缓存到 Blackboard 共享。上一篇文章的“时间切片与 AI LOD”正好可以叠加在这里，但本文不重复展开。
- **调试开销**：`_draw()` 和 `print()` 只在开发期开启，发布时关掉 `debug_draw` 与 `verbose`。

### 4.6 EQS vs. 影响图 vs. 效用 AI

三者容易混淆，边界如下：

| 系统 | 评估对象 | 更新方式 | 典型问题 |
|---|---|---|---|
| EQS | 离散候选**位置** | 决策时临时查询 | 躲哪块掩体？去哪个狙击点？ |
| 影响图 | 整张网格的**区域态势** | 持续累积、逐帧衰减 | 哪片区域危险？该往哪推进？ |
| 效用 AI | 离散**行动/技能** | 决策时评分 | 现在该射击、换弹还是撤退？ |
| 行为树 | **控制流** | 持续运行 | 任务如何组织与中断？ |

一句话：EQS 选“地点”，效用 AI 选“动作”，影响图描述“局势”，行为树管“流程”。它们可以同时存在，各司其职。

### 4.7 3D 项目怎么迁移

示例是 2D，但结构与 3D 完全一致：

- `Vector2` → `Vector3`，环形采样改为球面/半球采样或在地面高度上铺点；
- `PhysicsRayQueryParameters2D` → `PhysicsRayQueryParameters3D`；
- `intersect_point` 仍可用，但通常改用 `PhysicsShapeQueryParameters3D` 做角色胶囊重叠检测；
- 掩体判定要考虑高度差，最好从“威胁眼睛高度”向“候选点蹲姿/站姿高度”分别打射线。

---

## 五、延伸阅读

- [Godot Environment Query Orchestrator (GEQO)](https://godotengine.org/asset-library/asset/5046)：Godot 4.5+ 的节点化 EQS 实现，可直接对比其生成器/测试设计。[cite:1]
- [Unreal Engine：Environment Query System Overview](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-overview-in-unreal-engine)：EQS 的 Context/Generator/Test 模型与官方术语来源。[cite:2]
- [Unreal Engine：Environment Query System Quick Start](https://dev.epicgames.com/documentation/en-us/unreal-engine/environment-query-system-quick-start)：以“找掩体、找补给”为例的完整流程。[cite:3]
- [Godot Q&A：How to detect cover places at 3D scenes?](https://godotengine.org/qa/75796/how-to-detect-cover-places-at-3d-scenes)：用射线判断掩体与可见性的社区讨论。[cite:4]
- [Godot 官方文档：PhysicsDirectSpaceState2D](https://docs.godotengine.org/en/stable/classes/class_physicsdirectspacestate2d.html)：`intersect_ray`、`intersect_point` 的参数与返回值。
- [Godot 官方文档：PhysicsRayQueryParameters2D](https://docs.godotengine.org/en/stable/classes/class_physicsrayqueryparameters2d.html)：射线查询参数对象，便于对照 3D 版本迁移。

---

*本文示例已在 Godot 4.x 的 GDScript 语法下编写，复制脚本并按 3.1 节搭建场景即可运行。若你的项目使用 3D，请参考 4.7 节替换向量与查询参数类型。*
