# Godot 4 多智能体任务协商实战：用 Contract Net Protocol 让 NPC 自主竞标与协作

- **日期**：2026-12-10
- **主题**：多智能体系统 / Contract Net Protocol / 合同网协议 / 动态任务分配 / 招标与投标 / 协商式 AI
- **引擎**：Godot 4.x（GDScript）
- **来源**：
  - [Reid G. Smith — The Contract Net Protocol（1980 原始论文）](https://www.cs.ucf.edu/~lboloni/Teaching/EEL6788_2008/papers/The_Contract_Net_Protocol_Dec-1980.pdf)
  - [FIPA Contract Net Interaction Protocol Specification](http://fipa.org/specs/fipa00029/XC00029G.pdf)
  - [ACM — A Genetic Programming-based Framework for Semi-automated Multi-agent Systems Engineering](https://dl.acm.org/doi/full/10.1145/3584731)
  - [Godot 4 — SceneTree 类参考](https://docs.godotengine.org/en/stable/classes/class_scenetree.html)

## 一、为什么任务分配也需要“协商”

假设一个基地里有搬运工、维修工和侦察兵，场景中不断出现货物、损坏设备与未知区域。最简单的写法是由一个总控脚本遍历 NPC，再把每个任务直接塞给离它最近的人。这种方式能运行，但总控必须知道所有人的位置、能力、工作状态与估价规则；增加一种 NPC，往往就要修改总控。

**Contract Net Protocol（CNP，合同网协议）**把问题改成一场小型招标：任务发布者只描述“要做什么”，合适的 NPC 自己决定“能否做、代价是多少”，发布者再从报价中选择承包商。Smith 在 1980 年的原始论文中将其描述为分布式问题求解者之间的高层通信与控制协议，任务通过协商而非固定层级进行分配。[cite:1]

它特别适合以下游戏情形：

- 后勤 NPC 根据距离、能力与工作速度主动领取任务；
- 队伍成员动态决定谁去救援、谁守点、谁拾取补给；
- 无人机群在部分单位离线后重新分配侦察区域；
- 一个智能体把大任务拆分，再向其他智能体转包子任务。

CNP 不是“更聪明的寻路”，也不是让 LLM 自由聊天。它是一套明确的**交互协议**：谁发布公告、谁报价、报价何时失效、谁获得合同、执行完如何回报，都有确定的消息边界。

## 二、核心概念：角色、消息与本地估价

### 1. Manager 与 Contractor 是临时角色

合同网中的节点可以扮演两类角色：

| 角色 | 职责 | 本文对应对象 |
|---|---|---|
| Manager（管理者） | 发布任务、收集投标、授标、接收结果 | `ContractNetDemo` 根节点 |
| Contractor（承包商） | 判断资格、计算报价、执行合同、报告完成 | `ContractWorker` NPC |

角色不是永久身份。同一个 NPC 可以在修理设备时是 Contractor，在发现自己缺少零件时成为 Manager，再向其他人发布“送零件”的子任务。原始协议明确允许节点在不同合同中动态承担不同角色。[cite:1]

这也意味着本文虽然用一个根节点演示 Manager，但协议本身并不要求整个游戏永远只有一个中央管理者。

### 2. 一轮协商包含哪些消息

FIPA 的合同网交互协议在经典模式上补充了拒绝与确认等通信动作。[cite:2] 把完整流程映射到游戏代码，可得到下表：

| 阶段 | 消息 | 内容 | 本文实现 |
|---|---|---|---|
| 1 | CFP / Task Announcement | 任务类型、位置、资格、截止时间 | `announce_task()` 组播任务字典 |
| 2 | Proposal / Bid | 承包商身份与本地成本 | `receive_bid()` 收集报价 |
| 3 | Accept / Reject Proposal | 接受一个报价，拒绝其余报价 | `on_contract_awarded()` / `on_contract_rejected()` |
| 4 | Confirm / Refuse | 承包商再次检查状态，决定是否接合同 | 授标函数返回 `bool` |
| 5 | Inform / Failure | 报告完成或失败 | `report_result()` |

一次典型交互如下：

```text
Manager                         空闲且合格的 NPC
   │  TASK ANNOUNCEMENT（位置、技能、工作量） │
   ├─────────────────────────────────────────>│
   │                                          │ 本地计算成本
   │  BID（contract_id、worker、cost）          │
   │<─────────────────────────────────────────┤
   │  AWARD                                   │
   ├─────────────────────────────────────────>│
   │                                          │ 移动、执行
   │  INFORM（done）                           │
   │<─────────────────────────────────────────┤
```

**合同编号 `contract_id` 非常重要**。多个招标可以同时进行，迟到报价、重复消息和过期授标都必须依靠编号识别，不能只靠“当前任务”判断。

### 3. 报价是本地知识，不是全局真相

本文用“预计完成时间”作为报价：

```text
cost = 路程时间 + 作业时间
     = distance / move_speed + effort / work_rate
```

Manager 不需要知道 NPC 的速度公式、内部工具损耗或私人日程。它只接收最终成本；NPC 则可以随时更换自己的估价方法，例如加入电量、危险程度、当前队列长度或对任务类型的偏好。

这种“各自评估，再相互选择”的结构是协商式任务分配的核心。相关多智能体研究也强调，投标可能具有约束力，因此承包商在投标有效期内需要预留资源；招标到期后，约束才可以解除。[cite:3]

本文示例采用一个便于观察的约束：**同一 NPC 同时最多保留一个待处理报价，并且忙时不投新标**。这样能避免同一单位在并行招标中重复承诺。更复杂的项目可以允许它比较多个公告，再只投最想做的一个。

### 4. CNP 与已有 AI 架构并不冲突

| 技术 | 负责的问题 | 与 CNP 的分工 |
|---|---|---|
| FSM / 行为树 | 单个 NPC 接下来怎么行动 | 执行已经赢得的合同 |
| GOAP / HTN | 如何生成行动步骤 | 把子任务交给其他智能体 |
| Utility AI | 单个行为值不值得做 | 可作为投标估价函数 |
| 匈牙利算法 | 一批已知任务如何全局指派 | CNP 更适合在线、逐个出现、信息分散的任务 |
| 寻路 / 局部避障 | 如何到达目的地 | 提供路程估计并负责实际移动 |

单次招标选最低报价，并不保证整批任务达到全局最优。它换来的是低耦合、在线响应与局部故障后的可恢复性。若任务一批同时到达、成本矩阵完整且全局最优更重要，仍应使用批处理指派算法。

## 三、可运行示例：四类 NPC 参与任务竞标

示例不依赖美术资源。左键发布“搬运”任务，右键发布“维修”任务；两名搬运工与两名维修工会检查资格，合格且空闲者报价，Manager 在短暂投标窗口后选择预计完成时间最低的人。

场景只需要一个根节点：

```text
ContractNetDemo (Node2D + contract_net_demo.gd)
```

把下面两个脚本保存到项目根目录，即 `res://contract_worker.gd` 与 `res://contract_net_demo.gd`。NPC、任务标记和日志 UI 都由代码生成。

### 代码 1：`contract_worker.gd` —— 投标与履约

```gdscript
extends CharacterBody2D
class_name ContractWorker

@export var display_name := "Worker"
@export var skill: StringName = &"haul"
@export var move_speed := 130.0
@export var work_rate := 1.0
@export var body_color := Color("65b5ff")

var active_task: Dictionary = {}
var active_manager: Node
var active_contract_id := -1

var _pending_contract_id := -1
var _work_remaining := -1.0


func _ready() -> void:
	add_to_group(&"contract_workers")

	var label := Label.new()
	label.text = display_name
	label.position = Vector2(-38.0, -42.0)
	label.add_theme_font_size_override("font_size", 14)
	add_child(label)
	queue_redraw()


## 收到任务公告：先检查资格与本地承诺，再提交预计完成时间。
func on_task_announced(
	manager: Node,
	contract_id: int,
	task: Dictionary
) -> void:
	if not active_task.is_empty() or _pending_contract_id != -1:
		return
	if skill != StringName(task["skill"]):
		return

	var destination: Vector2 = task["position"]
	var travel_time := global_position.distance_to(destination) / maxf(move_speed, 1.0)
	var work_time := float(task["effort"]) / maxf(work_rate, 0.01)
	var cost := travel_time + work_time

	# 报价具有约束力：在授标或拒标到来前，不再向别的任务报价。
	_pending_contract_id = contract_id
	manager.call("receive_bid", contract_id, self, cost)
	queue_redraw()


## 授标时再次检查状态。返回 false 就等于 REFUSE，Manager 可尝试下一家。
func on_contract_awarded(
	manager: Node,
	contract_id: int,
	task: Dictionary
) -> bool:
	if not active_task.is_empty() or _pending_contract_id != contract_id:
		return false

	_pending_contract_id = -1
	active_manager = manager
	active_contract_id = contract_id
	active_task = task.duplicate(true)
	_work_remaining = -1.0
	queue_redraw()
	return true


## 未中标时释放本次报价占用的承诺。
func on_contract_rejected(contract_id: int) -> void:
	if _pending_contract_id == contract_id:
		_pending_contract_id = -1
		queue_redraw()


func _physics_process(delta: float) -> void:
	if active_task.is_empty():
		velocity = Vector2.ZERO
		return

	var destination: Vector2 = active_task["position"]
	var offset := destination - global_position
	if offset.length() > 8.0:
		velocity = offset.normalized() * move_speed
		move_and_slide()
		return

	velocity = Vector2.ZERO
	move_and_slide()

	# 到达后才开始计时；作业时间与投标时使用的公式一致。
	if _work_remaining < 0.0:
		_work_remaining = float(active_task["effort"]) / maxf(work_rate, 0.01)

	_work_remaining -= delta
	if _work_remaining > 0.0:
		return

	var manager := active_manager
	var finished_id := active_contract_id
	active_task.clear()
	active_manager = null
	active_contract_id = -1
	_work_remaining = -1.0
	queue_redraw()

	if is_instance_valid(manager):
		manager.call("report_result", finished_id, self, true)


func _draw() -> void:
	var color := body_color
	if not active_task.is_empty():
		# 执行合同：实心亮色 + 外环。
		draw_circle(Vector2.ZERO, 13.0, color.lightened(0.20))
		draw_arc(Vector2.ZERO, 19.0, 0.0, TAU, 32, Color.WHITE, 2.0, true)
	elif _pending_contract_id != -1:
		# 已报价、等待结果：暗色 + 黄色外环。
		draw_circle(Vector2.ZERO, 13.0, color.darkened(0.20))
		draw_arc(Vector2.ZERO, 19.0, 0.0, TAU, 32, Color.YELLOW, 2.0, true)
	else:
		draw_circle(Vector2.ZERO, 13.0, color)

	draw_circle(Vector2.ZERO, 4.0, Color.WHITE)
```

这里最容易被忽略的是 `on_contract_awarded()` 的第二次检查。报价发出到授标到达之间存在时间差，NPC 可能被玩家打断、被摧毁，或在扩展版本中已经接受别的合同。因此“发过报价”不等于“无条件必须执行”，Manager 也必须处理拒标并尝试后续报价。

### 代码 2：`contract_net_demo.gd` —— 招标、授标与结果回收

```gdscript
extends Node2D

const WorkerScript = preload("res://contract_worker.gd")

@export var bid_window := 0.8

var _next_contract_id := 0
var _auctions: Dictionary = {}
var _active_contracts: Dictionary = {}
var _markers: Dictionary = {}
var _log_lines: Array[String] = []
var _log_label: Label


func _ready() -> void:
	_build_hud()

	_spawn_worker("搬运-A", Vector2(180, 180), &"haul", 145.0, 1.2, Color("65b5ff"))
	_spawn_worker("搬运-B", Vector2(250, 470), &"haul", 115.0, 1.8, Color("78dcca"))
	_spawn_worker("维修-A", Vector2(880, 180), &"repair", 130.0, 1.0, Color("ff9f68"))
	_spawn_worker("维修-B", Vector2(920, 480), &"repair", 105.0, 1.7, Color("e888d8"))

	# 自动生成第一个任务；之后可用鼠标继续发布。
	announce_task(Vector2(640, 300), &"haul", 3.0)


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton and event.pressed:
		if event.button_index == MOUSE_BUTTON_LEFT:
			announce_task(get_global_mouse_position(), &"haul", 3.0)
		elif event.button_index == MOUSE_BUTTON_RIGHT:
			announce_task(get_global_mouse_position(), &"repair", 4.0)


func _spawn_worker(
	worker_name: String,
	at: Vector2,
	worker_skill: StringName,
	speed: float,
	rate: float,
	color: Color
) -> void:
	var worker := WorkerScript.new()
	worker.display_name = worker_name
	worker.position = at
	worker.skill = worker_skill
	worker.move_speed = speed
	worker.work_rate = rate
	worker.body_color = color
	add_child(worker)


## Manager 发布 CFP。函数会在投标窗口结束后自动恢复并开标。
func announce_task(
	world_position: Vector2,
	required_skill: StringName,
	effort: float = 3.0
) -> void:
	_next_contract_id += 1
	var contract_id := _next_contract_id
	var task := {
		"position": world_position,
		"skill": required_skill,
		"effort": effort,
	}
	_auctions[contract_id] = {
		"task": task,
		"bids": [],
	}

	var marker := Polygon2D.new()
	marker.polygon = PackedVector2Array([
		Vector2(0, -16), Vector2(16, 0),
		Vector2(0, 16), Vector2(-16, 0),
	])
	marker.color = Color("ffd166") if required_skill == &"haul" else Color("ff8fa3")
	marker.position = world_position
	add_child(marker)
	_markers[contract_id] = marker

	_log("#%d 发布 %s 任务，等待 %.1f 秒" % [
		contract_id, required_skill, bid_window
	])

	# SceneTree.call_group 会立即调用组内节点的同名方法。[cite:4]
	get_tree().call_group(
		&"contract_workers",
		&"on_task_announced",
		self,
		contract_id,
		task
	)

	await get_tree().create_timer(bid_window).timeout
	_close_auction(contract_id)


## 只接收仍在投标窗口内的报价，过期消息直接忽略。
func receive_bid(contract_id: int, worker: ContractWorker, cost: float) -> void:
	if not _auctions.has(contract_id):
		return

	_auctions[contract_id]["bids"].append({
		"worker": worker,
		"cost": cost,
	})
	_log("#%d 收到 %s 报价：%.2f 秒" % [contract_id, worker.display_name, cost])


func _close_auction(contract_id: int) -> void:
	var auction: Dictionary = _auctions.get(contract_id, {})
	if auction.is_empty():
		return
	_auctions.erase(contract_id)

	var bids: Array = auction["bids"]
	if bids.is_empty():
		_log("#%d 流标：没有合格且空闲的 NPC" % contract_id)
		_remove_marker(contract_id)
		return

	# 最低预计完成时间优先；成本相同时保留原有报价顺序。
	bids.sort_custom(func(a: Dictionary, b: Dictionary) -> bool:
		return float(a["cost"]) < float(b["cost"])
	)

	var task: Dictionary = auction["task"]
	var awarded := false

	# 若首选承包商拒标或已经失效，依次尝试后面的报价。
	for bid in bids:
		var worker: ContractWorker = bid["worker"]
		if not is_instance_valid(worker):
			continue

		if not awarded and worker.on_contract_awarded(self, contract_id, task):
			awarded = true
			_active_contracts[contract_id] = {
				"worker": worker,
				"task": task,
			}
			_log("#%d 授标给 %s（成本 %.2f）" % [
				contract_id, worker.display_name, float(bid["cost"])
			])
			continue

		worker.on_contract_rejected(contract_id)

	if not awarded:
		_log("#%d 所有投标者都无法履约" % contract_id)
		_remove_marker(contract_id)


func report_result(
	contract_id: int,
	worker: ContractWorker,
	success: bool
) -> void:
	if not _active_contracts.has(contract_id):
		return

	_active_contracts.erase(contract_id)
	_remove_marker(contract_id)
	_log("#%d %s：%s" % [
		contract_id,
		worker.display_name,
		"完成，合同关闭" if success else "失败，可重新招标",
	])


func _remove_marker(contract_id: int) -> void:
	if not _markers.has(contract_id):
		return
	var marker: Node = _markers[contract_id]
	if is_instance_valid(marker):
		marker.queue_free()
	_markers.erase(contract_id)


func _build_hud() -> void:
	var layer := CanvasLayer.new()
	add_child(layer)

	var help := Label.new()
	help.text = "Contract Net Demo\n左键：发布搬运任务    右键：发布维修任务\n黄色环：已报价    白色环：执行中"
	help.position = Vector2(16, 14)
	help.add_theme_font_size_override("font_size", 16)
	layer.add_child(help)

	_log_label = Label.new()
	_log_label.position = Vector2(16, 92)
	_log_label.add_theme_font_size_override("font_size", 14)
	layer.add_child(_log_label)


func _log(message: String) -> void:
	print(message)
	_log_lines.append(message)
	if _log_lines.size() > 9:
		_log_lines.pop_front()
	if is_instance_valid(_log_label):
		_log_label.text = "\n".join(_log_lines)
```

### 运行后观察什么

启动场景后，两个搬运工会针对第一个任务报价，维修工因为技能不符而保持沉默。中标者移动到菱形标记处，停留一段时间完成作业，随后标记消失并输出完成日志。

连续点击可以快速看到协议的另一面：正在执行或已经保留报价的 NPC 不会继续投标；若所有合格 NPC 都忙，任务会流标。这不是错误，而是系统诚实地反映了当前资源不足。正式项目可以在流标后延迟重试，或者允许任务进入公告队列。

## 四、实践要点：把演示升级成可靠系统

### 1. 给所有阶段设置生命周期

示例已经为报价设置 `bid_window`，并为迟到报价做了丢弃处理。实际项目还应补充：

- **执行超时**：NPC 卡住或路径不可达时，由 Manager 收回合同；
- **心跳与离线检测**：单位被摧毁后立即重招标，而不是永久等待；
- **取消与终止**：任务目标消失时，通知承包商停止并释放资源；
- **结果去重**：同一合同只接受一次完成回报，避免重复发奖励。

异步多智能体协议必须考虑崩溃与失联；容错 ACL 的相关研究同样把“对方失效后如何继续”视为协议的一部分，而不是事后补丁。[cite:5]

### 2. 报价要能解释、能调参

不要一开始就堆叠十几项权重。先让成本由少量可观察项组成，再记录投标与真实完成时间：

```text
预计成本 = 移动时间 + 作业时间 + 队列等待 + 风险溢价
```

如果中标者经常超时，问题可能不在协商协议，而在移动估计没有使用真实路径长度。本文用直线距离只是为了突出协议；接入导航系统后，可以用实际路径长度替换它。

### 3. 防止重复承诺与消息竞态

至少保留三种状态：`IDLE`、`BID_PENDING`、`EXECUTING`，并让所有消息携带 `contract_id`。并行招标时还要决定报价策略：

- 单报价预留：实现简单，但可能错过更好的任务；
- 多公告比较：等临近截止再只投一个，更接近原始协议中的灵活策略；
- 多合同排队：吞吐更高，但必须把排队时间计入报价；
- 可撤销报价：灵活，但必须引入撤销与确认消息，不能假装报价从未存在。

### 4. 控制广播成本

`SceneTree.call_group()` 适合小规模同场景 NPC 的清晰演示。官方文档指出，组调用会立即作用于所选节点；若大量节点同时执行昂贵方法，可能造成卡顿。[cite:4]

规模变大后，可以按技能、区域或距离先筛选接收者，再分批处理公告；不要把“每个 NPC 都重新跑完整规划器”放在广播回调里。原始 CNP 也支持有限广播与点对点消息，以减少不必要的处理。[cite:1]

### 5. 不要把 CNP 当成全局最优求解器

每次独立选择最低报价，可能产生“近的人先拿了不适合长期做的任务”这类结果。如果业务需要全局优化，可以采用多任务组合拍卖、周期性重分配，或把 CNP 当作发现可用承包商的入口，再由规划器做整体安排。协议负责协商，不自动解决所有优化问题。

## 五、小结

合同网协议把“谁应该做任务”拆成三个低耦合决策：Manager 描述任务，Contractor 用本地信息报价，双方通过授标与确认形成合同。本文用 Godot 4 的组调用、计时器和 GDScript 字典实现了完整闭环，并保留了拒标、流标与迟到报价处理。

从这个示例继续扩展时，最有价值的方向不是增加更多 if 分支，而是明确消息语义与承诺边界：报价有效期多久、何时允许取消、执行失败如何重试、多个任务如何并行协商。只要这些边界清晰，CNP 就能与状态机、行为树、GOAP、Utility AI 和导航系统自然组合。

## Sources / 延伸阅读

- [cite:1] [Reid G. Smith — The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver](https://www.cs.ucf.edu/~lboloni/Teaching/EEL6788_2008/papers/The_Contract_Net_Protocol_Dec-1980.pdf)：原始论文，重点阅读任务公告、投标、授标与动态角色。
- [cite:2] [FIPA Contract Net Interaction Protocol Specification](http://fipa.org/specs/fipa00029/XC00029G.pdf)：标准化的 CFP、propose、accept、reject、confirm 与 inform 交互。
- [cite:3] [ACM — A Genetic Programming-based Framework for Semi-automated Multi-agent Systems Engineering](https://dl.acm.org/doi/full/10.1145/3584731)：第 2.2 节讨论合同网、绑定报价与到期时间。
- [cite:4] [Godot 4 — SceneTree 类参考](https://docs.godotengine.org/en/stable/classes/class_scenetree.html)：`call_group`、`get_nodes_in_group`、延迟组调用与计时器相关接口。
- [cite:5] [An ACL for Specifying Fault-Tolerant Protocols](https://www.tandfonline.com/doi/full/10.1080/08839510701252643)：理解异步多智能体交互中的失败、超时与恢复问题。
