# AGENTS.md - CIS I Assignment 4

本文件是 A4 的共同规则；CLAUDE.md 只引用本文件。A3 分支及其目录完整保留，不把 A3 专属指标或算法套入 A4。

## 1. 范围与依据
- 分支 `assignment4`，从 assignment3 的 b1817d8 创建，包含课程 main 1cd6d42 的 A4 模板。默认只修改 assignments/assignment4/；不改 A1/A2/A3 或根目录。
- 权威题目：`docs/2026_assignment_4.pdf`。接口、实现行为与评分检查分别查本地 README、src、notebook、tests。两者有差异要列来源，不能混写或擅自修正题目。
- 目标：自主协调 approach，随后 cooperative admittance control；遵守关节行程/速度/加速度、结构避碰与邻近速度限制，停在 D 结构前 0.2 mm 内且静止；输出位姿及结构距离时间轨迹。
- 先理论后设计实现；本次 setup 不实现控制器、不生成结果、不预先承诺达标。
- 先读本作业 `docs/course_reference.md` 第 7 节的 A3 蒸馏；摘要不足且当前问题确需时，才按第 7.8 节查 A3 对应文件。不自动通读 A3 或加载其 AGENTS，不继承 A3 TRE、ICP、采样、服务器、参数或 runtime 要求。

## 2. 表达与第一性原理
- 回答中文；除本规则外，文件、报告、日志、代码和注释英文。先结论后必要推导。
- 定义、记号、假设在首次需要时引入；就近给关键关系，减少回看，不只给公式编号。
- 指代数学量附已有符号；优先公式、具体向量/矩阵和前后对照，避免大段文字和自造名词。对话独立公式用 $$...$$。
- 沿用题目 F_RW、F_WT、F_RT、J_RW、J_RT、q、Delta q、zeta、kappa。明确变换方向、表达坐标系、向量顺序和单位。
- F 的旋转/平移块记 R/p、上下标对应 F，不用数字分块索引。hat 仅预测，obs 观测，est 估计，* 真值；不要为使用这些标记而无必要地扩展题目记号。
- 每个优化问题先说明输入、未知量、目标和约束的物理来源，推导到矩阵形式，再对应 solver 输入输出。
- 不掩盖离散时间、线性化和有限步长影响；说明何时近似，以及后续验证如何检查其影响。

## 3. 本次重点：design、workflow diagram、pseudocode
- 必须重视设计理由，不能只列方程/代码。解释 approach 的共同进度与时间规律；kappa 曲线和组合方法、邻近安全速度；居中/姿态偏好与避碰约束的关系；权重、阈值和失败/停止策略。未给数值写 not specified，自选值给理由与验证。
- 报告明确区分三种图：端到端 workflow/data flow、关键函数调用、模块依赖。参考 `docs/diagram_references/README.md`，不能只放没有数据和分支的方框串。
- 端到端 workflow 至少覆盖初始化、approach、停止及 phase 切换、cooperative 循环、日志与评估；展示采样/状态更新、求解、发命令和停止/失败分支。尚未实现的步骤只能标为 proposed，不假装已有函数或已验证行为。
- 函数调用图使用真实文件/函数名、区分 provided 与 student、箭头标关键输入输出；模块依赖图箭头明确是 import/dependency，不能和控制/数据流混用。
- 三种视图都要表达清楚；可以合并图或用清晰文字补充，是否分三张以可读性决定。这是用户强调的报告标准，不声称 PDF 硬性要求三张图。
- 关键过程给可复现 pseudocode：输入/单位/坐标系、输出、初始化、循环更新、判断/停止条件、solver failure、命令发出及时间推进。给出足够实现细节，不逐行抄代码、不复述平凡库函数。
- 题目和模板已经给出的外层循环，与自己设计的内部函数要区分。数学公式、伪代码、图、代码、实验必须一致；最终同步修改，不留下旧函数名/符号。
- 图与伪代码应在解释对应过程时出现；不提前引入未定义符号，不把全部解释推到后文。

## 4. 实现与验证边界
- 保留课程提供 simulation/、tools/、评估与函数接口；优先只实现 src/student/ 的 TODO。provided 外层循环不随意改，必要改动先查清原因并说明。
- 保留全仓库：A4 显式导入 A2 nominal robot 和 root data_types。不是使用 A2 ImprovedKinematics，更不能套 A2 标定参数。
- body Jacobian 的增量顺序为 [alpha; epsilon]，wrench 为 [tau; phi]。所有转换均从帧关系推导并检查，不能抄有歧义的讲义矩阵。
- Delta q 是关节增量；SendCommand 接收速度。区分 Delta q、qdot、dt，检查量纲与动作更新次数；程序时间轨迹来自实际模拟步骤。
- 不把 SendCommand 的 clipping 当作满足设计约束的证明；记录 rc 与实际 q/qdot，并检查 stopping/deceleration 过程。
- solver 失败不能无依据地假定零速度命令可立即静止；停止/回退策略必须结合当前状态、加速度约束和离散执行验证。
- 独立验证 Jacobian、wrench、SDF/梯度转换、运动边界、增益、插值及完整两阶段。覆盖零转动、边界关节、结构邻近、退化/不可行与停止情况。
- 使用题目值、代码澄清、自选参数时标明来源。tests/evaluation 的数值容差不是题目新要求，不反向调低标准。
- 函数 docstring 含用途、输入类型/shape/单位、输出；单一职责、清晰命名、不重复计算。结果必须来自真实运行，不捏造测试或图表。

## 5. 文档、资料与操作
- 文件索引与团队入口见 `docs/workspace_guide.md`；先查 `docs/course_reference.md` 的当前主题，不整篇重读历史材料。
- 回答问题默认不修改文件；已授权任务持续完成。源文未写细节可查本地实际相关代码并注明出处。
- 报告只写问题、方法、推导、假设、结果，不写问答记录。公式引用原始讲义/题目，原创推导标清起点；A3 参考图不是 A4 公式依据。
- AI 说明保持简短但真实：工具、实质用途、关键 prompts/预期输入输出和检查方式；不逐条记录 pull/commit 等机械操作。按 A4 p.6 明确说明 virtual-fixture formulation、kappa 设计及理由，不能以 AI 输出替代解释。
- 开始工作检查分支与改动并 git pull --ff-only；无 upstream 时说明并 fetch，不误拉别的分支。与队友并行修改前确认文件范围。
- 允许的文件修改记到 docs/progress_log.md Pending。commit/push 只在用户要求时做，只暂存 A4。按已有流程合并 Pending 到 TBD commit 块，推送后以独立 log: fill hash for <hash> commit 补号并推送；仅精确替换本次 TBD。
- LaTeX 实际开始编写时保留 subfiles 结构；修改后编译并检查渲染和 Overfull；build/ 不提交。不复用其他作业签名或实验数据。

## 6. Progress
- [x] Setup: branch from A3, A4 handout, diagram reference photos, rules and source guide.
- [ ] Read A4 and resolve source discrepancies.
- [ ] Notation and mathematical formulation.
- [ ] Controller design, diagrams and pseudocode.
- [ ] Implementation and independent/component tests.
- [ ] End-to-end validation and report.

### Current phase commits
- 742a7f7 | 2026-12-10 | Setup: initialize Assignment 4 references and design guidance
- fba63b2 | 2026-12-10 | docs: distill Assignment 3 lessons for Assignment 4
