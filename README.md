# Godot AI 学习文章

每天自动生成一篇 **Godot AI 编程** 学习文章，并归档到本仓库。

- 文章目录：[`articles/`](articles/)
- 去重索引：[`INDEX.md`](INDEX.md)
- 自动化脚本：[`scripts/godot_ai_daily.py`](scripts/godot_ai_daily.py)

选题覆盖方向：行为树 / 状态机、寻路（NavigationAgent）、群体行为（Boids、Flocking）、
程序化生成（PCG）、强化学习 / 机器学习插件、LLM 与生成式 AI 集成、敌人 AI 等。
每次选题都会与历史文章做关键词、来源 URL、核心内容三重去重。

## 文章统计

- 累计文章：**32** 篇
- 最新更新：**2026-12-12**
- 文章文件数：**32** 个

## 最新文章

| 日期 | 标题 | 主题关键词 | 文件 |
|---|---|---|---|
| 2026-12-12 | Godot 4 任意角度寻路实战：用 Theta* 把锯齿网格路径拉成直线 | Theta*, Any-Angle Pathfinding, 任意角度寻路, 视线检查 Line of Sight, supercover 超覆盖遍历, 路径平滑, 路径拉直, 八方向 A* | articles/2026-12-12-godot-theta-star-any-angle-pathfinding.md |
| 2026-12-11 | Godot 4 HPA* 分层寻路实战：用「簇 + 入口」抽象图给大世界网格寻路提速 | HPA*, 分层寻路, Hierarchical Pathfinding, 抽象图, 簇 cluster, 入口 entrance, 大世界网格寻路, 两阶段搜索 | articles/2026-12-11-godot-hpa-star-hierarchical-pathfinding.md |
| 2026-12-10 | Godot 4 多智能体任务协商实战：用 Contract Net Protocol 让 NPC 自主竞标与协作 | 多智能体系统, Contract Net Protocol, CNP, 合同网协议, 任务协商, 动态任务分配, 招标竞标, Manager, Contractor | articles/2026-12-10-godot-contract-net-task-allocation.md |
| 2026-12-09 | Godot 4 情绪 AI 实战：用 OCC 评估理论与 PAD 三维情绪给 NPC 装上脾气 | 情绪AI, 情感计算, Affective Computing, OCC 评估理论, PAD 三维情绪, 人格模型 Big Five, 情绪衰减, 心情 mood, 行为调制 | articles/2026-12-09-godot-emotion-occ-pad-ai.md |
| 2026-12-08 | Godot 4 包容架构（Subsumption Architecture）实战：用分层行为与抑制信号做涌现式敌人 AI | 包容架构, Subsumption Architecture, 分层行为, 行为抑制, 行为禁止, 反应式 AI, 涌现行为, 优先级仲裁 | articles/2026-12-08-godot-subsumption-architecture-ai.md |
| 2026-12-07 | Godot 4 智能物件（Smart Objects）实战：让场景里的物件自己教 NPC 怎么用 | Smart Objects, 智能物件, Affordance, 可交互物件, 需求驱动 AI, 槽位预约, Slot Reservation, 数据驱动 AI, 环境智能, NPC 交互 | articles/2026-12-07-godot-smart-objects-affordance-ai.md |
| 2026-12-06 | Godot 4 Jump Point Search 实战：用跳点搜索把网格寻路提速 | Jump Point Search, JPS, 跳跃点搜索, 跳点, 强制邻居, 路径对称, 网格寻路, GDScript A* | articles/2026-12-06-godot-jump-point-search.md |
| 2026-12-05 | Godot 4 Context Steering 实战：用兴趣 / 危险方向图让敌人丝滑避障 | context steering, 上下文转向, interest map, danger map, 方向槽, 避障, RayCast2D, 死锁避免, 转向行为 | articles/2026-12-05-godot-context-steering.md |
| 2026-12-04 | Godot 4 模糊逻辑 AI 实战：用隶属度与规则库让敌人做出「连续」决策 | 模糊逻辑, Fuzzy Logic, 隶属函数, 隶属度, 模糊化, 模糊推理, 去模糊化, 语言变量 | articles/2026-12-04-godot-fuzzy-logic-ai.md |
| 2026-12-03 | Godot 4 AI 预判射击实战：用弹道解算让敌人打中移动目标 | 预判射击, 目标提前量, 弹道解算, Projectile Prediction, Target Leading, 拦截点, 二次方程, 移动目标瞄准, Aiming AI | articles/2026-12-03-godot-predictive-aiming-target-leading.md |
| 2026-12-02 | Godot 4 局部避障实战：用 RVO2 / ORCA 让 NPC 群体互不穿模 | 局部避障, Local Avoidance, RVO2, ORCA, 速度障碍, 互惠避障, NavigationObstacle2D, avoidance_layers, 人群模拟 | articles/2026-12-02-godot-local-avoidance-rvo2-orca.md |
| 2026-12-01 | Godot 4 环境查询系统（EQS）实战：让敌人自己算出最佳掩体站位 | EQS, 环境查询系统, Environment Query System, Generator 生成器, Test 评分, 候选点采样, 掩体点选择, 归一化, 加权评分 | articles/2026-12-01-godot-eqs-cover-point-selection.md |
| 2026-11-30 | Godot 4 大规模 AI 性能优化：用时间切片与 AI LOD 稳住帧率 | AI 性能优化, 时间切片, Time Slicing, AI LOD, 分帧更新, 帧预算, 轮转调度, Time.get_ticks_usec | articles/2026-11-30-godot-ai-time-slicing-lod.md |
| 2026-11-29 | Godot 4 编队 AI 实战：用匈牙利算法为单位分配不冲突的队形槽位 | Formation, 编队 AI, Slot Assignment, 槽位分配, Hungarian Algorithm, 匈牙利算法, 代价矩阵, 最优指派, 切换惩罚 | articles/2026-11-29-godot-formation-hungarian-assignment.md |
| 2026-11-28 | Godot 4 AI Director 实战：用玩家强度与动态难度做出张弛节奏 | AI Director, 动态难度调整, DDA, 玩家强度, 节奏控制, Build Up, Peak Fade, Relax, 主动式调整 | articles/2026-11-28-godot-ai-director-dynamic-difficulty.md |
| 2026-11-27 | Godot 4 对抗搜索实战：用 Negamax 与 Alpha-Beta 剪枝打造四子棋 AI | Minimax, Negamax, Alpha-Beta Pruning, 对抗搜索, 极大极小, 四子棋, Connect Four, 着法排序, 深度限制 | articles/2026-11-27-godot-negamax-alpha-beta-connect-four.md |
| 2026-11-26 | Godot 4 机器学习插件实战：把训练好的神经网络装进游戏做实时推理 | 机器学习插件, 神经网络推理, ONNX Runtime, ncnn, GDScript MLP, 前向传播, 模型部署 | articles/2026-11-26-godot-ml-plugin-neural-inference.md |
| 2026-11-25 | Godot 4 流场寻路（Flow Field Pathfinding）实战：让上千个单位共享同一条路 | Flow Field, 流场寻路, Integration Field, Dijkstra Map, 向量场, RTS, 群体寻路, Pathfinding | articles/2026-11-25-godot-flow-field-pathfinding.md |
| 2026-11-24 | Godot 4 分层任务网络实战：用 HTN 让敌人自己拆解行动序列 | HTN, 分层任务网络, Hierarchical Task Network, compound task, primitive task, method, 任务分解, 回滚 rollback | articles/2026-11-24-godot-htn-hierarchical-task-network.md |
| 2026-11-23 | Godot 4 蒙特卡洛树搜索实战：用 MCTS 打造会思考的井字棋对手 | 蒙特卡洛树搜索, Monte Carlo Tree Search, MCTS, UCT, UCB1, 随机模拟, 选择扩展回传, 回合制 AI, 井字棋 | articles/2026-11-23-godot-mcts-tic-tac-toe.md |
| 2026-11-22 | Godot 4 遗传算法实战：用选择、交叉与变异进化敌人 AI | 遗传算法, Genetic Algorithm, 进化计算, 适应度函数, 锦标赛选择, 均匀交叉, 高斯变异, 精英保留 | articles/2026-11-22-godot-genetic-algorithm-enemy-ai.md |
| 2026-11-21 | Godot 4 影响图（Influence Map）实战：给网格装上战术危险感 | Influence Map, 影响图, 战术 AI, 危险场, 空间推理, AStarGrid2D, 影响传播, 权重寻路 | articles/2026-11-21-godot-influence-maps-tactical-ai.md |
| 2026-11-20 | Godot 4 敌人感知系统实战：视野锥、视线遮挡与听觉怀疑度 | AI 感知系统, Perception System, 视野锥, FOV, 点积视角判定, 视线遮挡, RayCast3D, 听觉感知, 怀疑度, suspicion | articles/2026-11-20-godot-enemy-perception-fov.md |
| 2026-11-19 | Godot 4 PCG 实战：用 Wave Function Collapse 与噪声生成程序化地牢 | PCG, 程序化生成, Wave Function Collapse, WFC, 约束传播, 熵最小化, FastNoiseLite, 种子随机, TileMapLayer, 程序化地牢 | articles/2026-11-19-godot-pcg-wfc-procedural-generation.md |
| 2026-11-18 | Godot 4 强化学习入门：用 Q-Learning 训练一个会自己学追人的敌人 | 强化学习, Reinforcement Learning, Q-Learning, Q表, Bellman方程, epsilon-greedy, 奖励函数, 马尔可夫决策过程 | articles/2026-11-18-godot-q-learning-reinforcement.md |
| 2026-11-17 | Godot 4 Utility AI 实战：用效用评分与响应曲线让敌人自己权衡行动 | Utility AI, 效用AI, 考量项, Consideration, 响应曲线, Response Curve, 补偿因子, 行为评分, 决策惯性 | articles/2026-11-17-godot-utility-ai.md |
| 2026-11-16 | Godot 4 GOAP 实战：让敌人自己「想」出行动序列 | GOAP, Goal-Oriented Action Planning, STRIPS, 目标导向行动规划, 行动规划, 前置条件, 世界状态, 重规划, A*规划 | articles/2026-11-16-godot-goap-ai-planner.md |
| 2026-11-15 | Godot 4 接入大语言模型：用 HTTPRequest 打造有记忆的 NPC 对话 | LLM, 大语言模型, HTTPRequest, NPC 对话, 生成式 AI, OpenAI API, 上下文记忆, Chat Completions | articles/2026-11-15-godot-llm-npc-dialogue.md |
| 2026-11-14 | Godot AI 有限状态机：用 enter/exit 与历史状态实现可中断 AI | finite state machine, state machine, FSM, 有限状态机, enter/exit, 状态转换, 中断恢复 | articles/2026-11-14-godot-interruptible-fsm.md |
| 2026-11-13 | Godot 群体行为 AI：用 Boids（鸟群算法）实现鸟群/鱼群模拟 | boids, flocking, 群体行为, separation, alignment, cohesion, steering, 转向力, 人工生命 | [articles/2026-11-13-godot-boids-flocking.md](articles/2026-11-13-godot-boids-flocking.md) |
| 2026-11-13 | Godot 2D 寻路 AI：用 NavigationAgent2D 实现路径跟随与点击移动 | NavigationAgent2D, NavigationRegion2D, NavigationPolygon, 2D寻路, 路径跟随, target_position | articles/2026-11-13-godot-navigationagent2d-pathfinding.md |
| 2026-11-06 | 用行为树（Behavior Tree）设计 Godot AI：从原理到实战 | behavior tree, 行为树, Sequence, Selector, Leaf, Blackboard, 敌人AI | [articles/2026-11-06-godot-behavior-tree-ai.md](articles/2026-11-06-godot-behavior-tree-ai.md) |

## 自动化说明

每日定时任务执行 `scripts/godot_ai_daily.py`：

1. `prepare` —— 校验凭证、同步仓库、输出去重所需的历史索引；
2. 选题去重 —— 关键词、来源 URL、核心内容三重比对，重复则换方向重新检索；
3. `publish` —— 归档文章到 `articles/YYYY-MM-DD-slug.md`、追加 `INDEX.md`、**重建本 README**、提交并推送到 `main`。

> 本 README 由脚本根据 `INDEX.md` 自动生成，请勿手动编辑。
