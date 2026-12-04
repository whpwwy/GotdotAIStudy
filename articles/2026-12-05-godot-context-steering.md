# Godot 4 Context Steering 实战：用兴趣 / 危险方向图让敌人丝滑避障

> 日期：2026-12-05（Asia/Shanghai）
> 主题：Context Steering（上下文转向）—— 用方向槽、兴趣图与危险图取代“转向力求和”，从根源上避免经典转向行为的死锁与抖动。
>
> 来源：
> - [Generalizations of Steering: A Modular Design（COG 2022）](https://adockhorn.github.io/files/papers/2022__COG__Generalizations_of_Steering___A_Modular_Design.pdf)
> - [Godot 论坛：Context-Based Steering in 3D（含可运行 GDScript）](https://godotforums.randommomentania.com/d/29683-how-do-i-implement-context-based-steering-ai-in-3d/2)
> - [Multi-Objective Optimization and Decision-Making in Context Steering（COG 2021）](http://www.tnt.uni-hannover.de/papers/data/1612/_2021__COG__Multi_Objective_Optimization_and_Decision_Making_in_Context_Steering.pdf)

---

## 1. 为什么经典 Steering 会“卡住”

在 Godot 里做敌人移动，最常见的套路是把若干个**转向行为（Steering Behavior）**的力加起来：

```text
最终方向 = 归一化( seek(目标) + flee(威胁) + separation(邻居) + ... )
```

这种“力求和”简单直接，但有一个经典顽疾：**死锁（deadlock）**。

- 当 `seek` 指向前方、`avoid` 指向左方、`separation` 指向右方时，三个力可能**相互抵消**，敌人原地颤抖却不前进；
- 或者所有力叠加后指向“几何上最优但语义上最差”的方向——比如直直撞向墙，因为没有哪一个行为“看到”全局。

2015 年，Andrew Fray 在 *Game AI Pro 2* 的 **《Context Steering: Behavior-Driven Steering at the Macro Scale》** 一章中提出了一个想法：不要让每个行为只输出“我想往哪走”这一个向量，而是让每个行为对**每一个可能的方向**打分，再把这些分数汇总决策。这就是 **Context Steering（上下文转向）**。

它不是某一种具体行为，而是一套**聚合框架**：把“方向选择”从“向量相加”升级为“方向槽评分”，从而天然避免抵消型死锁。

---

## 2. 核心概念：三个图 + 一组方向槽

Context Steering 的全部思想可以用三个词概括：

### 2.1 方向槽（Direction Slots）

把敌人周围的全圆（或半圆）均匀切成 N 份，每份对应一个**方向槽**，槽里存一个单位方向向量。N 通常取 8 / 16 / 32：

```text
槽 0 → 0°      槽 1 → 22.5°      槽 2 → 45°   ...   槽 15 → 337.5°
```

N 越大越精细，但每帧的射线成本也越高。16 是 2D 游戏的常用甜点值。

### 2.2 兴趣图（Interest Map）

长度为 N 的数组，`interest[i]` 表示“往槽 i 的方向走，对达成当前目标有多大帮助”，取值 `[0, 1]`。

最基础的兴趣来自 **seek**：计算每个槽方向与“指向目标”方向的点积，越对齐分数越高：

```text
interest[i] = max(0, dot(slot_dir[i], (target - self).normalized()))
```

点积为负（槽方向背离目标）时直接截断为 0——不鼓励往反方向走。

### 2.3 危险图（Danger Map）

同样是长度为 N 的数组，`danger[i]` 表示“往槽 i 的方向走有多危险”，取值 `[0, 1]`。

最常见的危险来自**障碍碰撞**：朝每个槽方向打一条射线，命中则根据距离衰减打分——越近越危险：

```text
danger[i] = clamp(1 - hit_distance / look_ahead, 0, 1)
```

### 2.4 上下文（Context）

“上下文”指的就是 **interest + danger 这两张图合在一起**所描述的局部环境。决策时不再看单一向量，而是逐槽对比两张图：

1. 危险槽的兴趣被**抑制**（甚至清零）；
2. 被抑制的兴趣**转移到对面的槽**（把敌人“推”向反方向）；
3. 在剩余兴趣里选最高分的槽，或对附近槽做加权平均，得到最终方向。

这一步就是 Context Steering 比“力求和”聪明的地方：它**显式知道哪个方向有墙**，并主动绕开，而不是等力互相抵消完才被动偏移。

---

## 3. 算法流程（一图流）

```text
每帧 _physics_process:
  1. 生成 N 个方向槽（本地坐标，按当前朝向旋转到世界坐标）
  2. _set_interest(): 用目标方向给每个槽打分 → interest[]
  3. _set_danger():   朝每个槽打射线，按距离衰减 → danger[]
  4. _choose_direction():
        - 对每个危险槽：interest[i] = 0，把 interest 加到对面槽
        - 取 interest 最大的槽（或附近加权平均）→ 最终方向
  5. 对最终方向做 lerp 平滑 → 移动 + 朝向
```

---

## 4. 完整可运行 GDScript（Godot 4 / 2D）

下面是一个可直接挂在 `CharacterBody2D` 上的 2D 实现。场景里准备好带 `CollisionShape2D` 的墙体（放在任意物理层），给 `target` 赋一个 `Node2D` 即可看到效果：绿线是兴趣、红线是危险。

```gdscript
extends CharacterBody2D

## Context Steering 2D 演示（Godot 4.x）
@export var target: Node2D              # 追逐目标
@export var num_slots: int = 16          # 方向槽数量（建议 8~32）
@export var look_ahead: float = 140.0    # 射线探测距离（像素）
@export var max_speed: float = 200.0     # 最大移动速度
@export var smooth: float = 6.0          # 方向平滑系数（越大转向越猛）
@export var obstacle_mask: int = 0xFFFFFFFF  # 射线碰撞层（只打墙）

var _local_dirs: Array[Vector2] = []     # 本地方向槽（不随旋转变化，用于 _draw）
var interest: Array[float] = []
var danger: Array[float] = []
var _last_dir: Vector2 = Vector2.RIGHT   # 上一帧方向，用于平滑与兜底

func _ready() -> void:
    interest.resize(num_slots)
    danger.resize(num_slots)
    # 预先把全圆切成 N 个槽，存本地坐标（0° = +X）
    for i in num_slots:
        var a := TAU * float(i) / float(num_slots)
        _local_dirs.append(Vector2(cos(a), sin(a)))

# 把本地槽方向旋转到当前朝向，得到世界方向
func _world_dir(i: int) -> Vector2:
    return _local_dirs[i].rotated(rotation)

func _physics_process(delta: float) -> void:
    _set_interest()
    _set_danger()
    var desired := _choose_direction()

    # 平滑，避免高频抖动；clamp 保证不同帧率下行为一致
    var t := clamp(smooth * delta, 0.0, 1.0)
    _last_dir = _last_dir.lerp(desired, t)
    if _last_dir.length() > 0.001:
        _last_dir = _last_dir.normalized()
        velocity = _last_dir * max_speed
        look_at(global_position + _last_dir)
        move_and_slide()
    else:
        velocity = Vector2.ZERO
    queue_redraw()

# ---------- 兴趣图 ----------
func _set_interest() -> void:
    interest.fill(0.0)
    if target == null:
        return
    var to_target := target.global_position - global_position
    if to_target.length() < 1.0:
        return  # 已经到目标，兴趣全 0
    var desired := to_target.normalized()
    for i in num_slots:
        # 点积越大 = 该槽越朝向目标；负值（背离）截断为 0
        interest[i] = max(0.0, _world_dir(i).dot(desired))

# ---------- 危险图 ----------
func _set_danger() -> void:
    danger.fill(0.0)
    var space := get_world_2d().direct_space_state
    for i in num_slots:
        var to := global_position + _world_dir(i) * look_ahead
        var query := PhysicsRayQueryParameters2D.create(global_position, to)
        query.exclude = [get_rid()]        # 忽略自己
        query.collision_mask = obstacle_mask
        var hit := space.intersect_ray(query)
        if hit:
            var dist := global_position.distance_to(hit.position)
            # 越近越危险，归一化到 [0,1]
            danger[i] = clamp(1.0 - dist / look_ahead, 0.0, 1.0)

# ---------- 决策 ----------
func _choose_direction() -> Vector2:
    # 1) 危险槽的兴趣清零，并把该兴趣“推”到对面槽
    for i in num_slots:
        if danger[i] > 0.001:
            interest[i] = 0.0
            var opposite := (i + num_slots / 2) % num_slots
            interest[opposite] += danger[i] * 0.5

    # 2) 找兴趣最高的槽
    var best := -1
    var best_val := -1.0
    for i in num_slots:
        if interest[i] > best_val:
            best_val = interest[i]
            best = i
    if best < 0 or best_val <= 0.001:
        return _last_dir  # 没有好方向，保持上一帧（避免原地乱转）

    # 3) 对所有正兴趣的槽做加权平均，得到连续平滑的方向
    var sum := Vector2.ZERO
    var total := 0.0
    for i in num_slots:
        if interest[i] > 0.0:
            sum += _world_dir(i) * interest[i]
            total += interest[i]
    if total > 0.0:
        return (sum / total).normalized()
    return _world_dir(best)

# ---------- 调试可视化 ----------
func _draw() -> void:
    for i in num_slots:
        var d := _local_dirs[i]
        # 绿线：兴趣强度
        draw_line(Vector2.ZERO, d * (30.0 + interest[i] * 60.0),
                  Color(0.2, 1.0, 0.3, 0.9), 2.0)
        # 红线：危险强度
        if danger[i] > 0.001:
            draw_line(Vector2.ZERO, d * (12.0 + danger[i] * look_ahead),
                      Color(1.0, 0.2, 0.2, 0.9), 3.0)
```

### 4.1 关键细节解读

- **本地槽 + 旋转**：`_local_dirs` 只在 `_ready` 算一次，每帧用 `.rotated(rotation)` 转到世界坐标，这样 `_draw` 可以直接用本地坐标画线，不会双重旋转。
- **危险转移到对面槽**：这是 Fray 原文的精髓——墙在前方，就把前进的兴趣“弹”到后方，敌人会主动倒车 / 转向，而不是顶着墙抖。
- **加权平均而非取最大槽**：直接取 `argmax` 会导致方向在相邻槽间跳变（抖动）；对正兴趣槽加权平均能得到连续方向，移动更丝滑。
- **`_last_dir` 兜底**：当所有兴趣都被危险清零（比如被墙围死），返回上一帧方向，避免角色突然停住或乱转。

---

## 5. 实践要点与调参

### 5.1 射线数量与性能
- `num_slots = 16` 在 2D 里通常足够；如果敌人多（>50），可降到 8，或对远处敌人做 **AI LOD**（远处敌人不每帧更新 danger 图）。
- 射线是 `direct_space_state.intersect_ray` 同步查询，单帧 N 条。可结合本系列 [AI 时间切片 / AI LOD](2026-12-01-godot-eqs-cover-point-selection.md) 的思路分帧更新。

### 5.2 与 NavigationAgent2D 配合（推荐做法）
Context Steering 擅长**局部避障**，但不擅长全局寻路（它看不到远处的墙）。生产环境的标准组合是：

1. 用 `NavigationAgent2D` 算出全局路径；
2. 取路径上的**下一个路点**作为 Context Steering 的 `target`；
3. Context Steering 负责在两个路点之间绕开动态障碍。

```gdscript
# 伪代码：把导航路点喂给 context steering
func _on_path_ready() -> void:
    var path := navigation_agent.get_current_navigation_path()
    target_position = path[min(navigation_agent.get_current_path_index() + 1, path.size() - 1)]
```

这样既保留了导航的全局最优，又获得了局部动态避障的丝滑感。

### 5.3 调参速查

| 参数 | 作用 | 调大 | 调小 |
|---|---|---|---|
| `num_slots` | 方向分辨率 | 更精细、避障更圆润 | 更省性能，但可能钻不过窄缝 |
| `look_ahead` | 危险探测距离 | 更早开始绕（反应远） | 更贴近障碍才躲 |
| `smooth` | 方向平滑 | 转向更猛、更跟手 | 转向更缓、惯性大 |
| `max_speed` | 移动速度 | 冲得快 | 稳 |

### 5.4 3D 扩展
把 `Vector2` 换成 `Vector3`、`direct_space_state` 换成 3D 的、`_draw` 换成 `MeshInstance3D` 调试线即可。方向槽只需在 XZ 平面分布（绕 Y 轴旋转），不需要半球采样——论坛帖子里的 3D 版就是这么做的。

### 5.5 避坑
- **射线打不到薄墙**：用 `intersect_ray` 对很薄的碰撞体可能漏检，必要时对 `obstacle_mask` 只勾选障碍层，并给墙体足够厚的 `CollisionShape2D`。
- **目标在身后时兴趣全 0**：`interest[i] = max(0, dot(...))` 会把身后方向清零，敌人会先转向再前进——这通常是期望行为；如果希望能倒车，可保留负兴趣并在 `_choose_direction` 里处理。
- **不要忘了 `queue_redraw()`**：否则调试线不更新。

---

## 6. 它和本系列其他技术的区别

| 技术 | 解决的问题 | 与 Context Steering 的关系 |
|---|---|---|
| [Boids / Flocking](2026-11-13-godot-boids-flocking.md) | 群体聚合（分离/对齐/内聚） | 行为级力求和，Context Steering 是其**聚合层升级** |
| [Flow Field 寻路](2026-12-02-godot-local-avoidance-rvo2-orca.md) | 全局共享向量场 | 给大群体规划；Context Steering 做**个体局部反应** |
| [RVO2 / ORCA 局部避障](2026-12-02-godot-local-avoidance-rvo2-orca.md) | 速度障碍法避障 | 更严格的数学避障；Context Steering 更灵活、易加行为 |
| [Influence Map 影响图](2026-11-21-godot-influence-maps-tactical-ai.md) | 全局网格危险传播 | 世界空间网格；Context Steering 是**以自身为中心的径向采样** |
| [Fuzzy Logic 模糊逻辑](2026-12-04-godot-fuzzy-logic-ai.md) | 连续决策 | 正交：可把模糊推理的输出作为某行为的 interest 权重 |

一句话：**Flow Field / NavigationAgent 管“走哪条路”，Context Steering 管“这一步具体往哪迈”**。

---

## 7. 延伸阅读

- **Fray, A. (2015).** *Context Steering: Behavior-Driven Steering at the Macro Scale.* In *Game AI Pro 2*. —— 方法的原始出处，必读。
- [Generalizations of Steering: A Modular Design（COG 2022）](https://adockhorn.github.io/files/papers/2022__COG__Generalizations_of_Steering___A_Modular_Design.pdf) —— 把 Context Steering 抽象成可插拔模块（聚合函数、Dempster-Shafer 等），适合想做框架的读者。
- [Multi-Objective Optimization and Decision-Making in Context Steering（COG 2021）](http://www.tnt.uni-hannover.de/papers/data/1612/_2021__COG__Multi_Objective_Optimization_and_Decision_Making_in_Context_Steering.pdf) —— 讨论多目标（避障 + 省油 + 赶时间）下的评分权衡。
- [AI for Games 课程讲义：Steering Behaviors & Context Steering（Charles University）](https://ksvi.mff.cuni.cz/~dingle/2024-5/ai_games/lecture_2.pdf) —— 含 interest / danger map 的直观图示。
- [Unreal Engine 技术博客：用 Context Steering 让 AI 驾驶载具](https://www.unrealengine.com/en-US/tech-blog/getting-ai-to-control-giant-speeding-cars-with-lasers-and-machine-guns-using-unreal-engine) —— 3A 竞速游戏中的真实落地案例（载具高速避障）。
- [Godot 论坛讨论串（3D 实现，含完整 GDScript）](https://godotforums.randommomentania.com/d/29683-how-do-i-implement-context-based-steering-ai-in-3d/2) —— 本文 2D 代码的思路来源，可对照改写 3D 版。

---

*本文由每日 Godot AI 学习任务自动生成，归档于 `whpwwy/GotdotAIStudy`。*
