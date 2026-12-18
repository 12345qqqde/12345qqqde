# Shijie Qu | 屈士杰

**Undergraduate researcher in robotic mechanisms and embodied manipulation: lightweight robotic arms, underactuated grippers, multi-arm collaborative platforms, and physically verifiable visuotactile and control systems.**

Shenzhen Technology University · Data Science and Big Data Technology · Tsien Excellence Engineering Program (TEEP, Tsinghua University, via Shenzhen X-Institute) | Chinese / English / Japanese

[Academic Homepage](https://12345qqqde.github.io/) | [GitHub Repositories](https://github.com/12345qqqde?tab=repositories) | [Selected Work](https://github.com/12345qqqde/a-home-for-robots) | [Arm Project](https://github.com/12345qqqde/el05-ros2-six-axis-arm) | [Email](mailto:qushijie644@gmail.com)

## About

I am an undergraduate at Shenzhen Technology University studying Data Science and Big Data Technology, and participate in the Tsien Excellence Engineering Program (TEEP) through Shenzhen X-Institute. My undergraduate work has stayed close to robot hardware: from underactuated grippers and dexterous hands, to lightweight robotic arms and multi-arm collaborative platforms, and more recently to foot force sensing and local LLM systems.

I care about systems that can be built, tested, and reproduced: how a mechanism is designed, what evidence the experiments leave behind, what a failure reveals, and how the next version improves. I would rather keep reviewable files, parameters, prototype records, and known limitations than a polished claim. Work in progress, competition preparation, and completed verifiable results are written separately.

## What I Am Working On

The main line is **lightweight robotic arms and multi-arm collaborative manipulation platforms**, using the ratio of end-effector payload to total arm mass as the primary metric, and connecting configuration design, mass allocation, and physical validation in one chain.

- **Arm engineering**: six-axis arm configuration and mass allocation, URDF/RViz description, forward and inverse kinematics and workspace analysis, CAN servo and host integration. The public repository also documents current limitations (active axis count, joint limits, recalibration, current limiting, and watchdog).
- **Metrics and conventions**: align the denominator, numerator, test pose, and constraints before re-weighing, re-testing, and reporting numbers; simulation values, measured values, and material specifications are kept separate.
- **Engineering records**: design, simulation, debugging, and testing written as verifiable versions and evidence, with open items marked as open.
- **Foot force sensing and low-noise gait (early-stage)**: specification review and topic scoping for force-acoustic proxies with a PaXini foot multi-dimensional tactile sensor; the bench tool runs on synthetic data, not yet on hardware.
- **Offline knowledge-base consistency checker (competition prep)**: for the Build on SGLang hackathon, an offline, read-only, human-approved consistency checker for the Obsidian vault; the design is set, the event has not started.
- **Recent project**: *[A Home for Robots](https://github.com/12345qqqde/a-home-for-robots)* (DDC 2026 hackathon, published December 2026), completed as **team leader** — connecting heterogeneous robot bodies to one compute and information stack so they can borrow capabilities from one another; the repository contains three independently runnable subprojects with startup and reproduction instructions.

## Research Focus

- Underactuated robotic grippers based on Scott, Scott-Russell, parallelogram, and tendon-driven mechanisms
- Thin-object manipulation, constrained-space grasping, scooping, pinching, lifting, and enveloping actions
- Lightweight robotic arms, dexterous manipulation platforms, multi-arm collaborative operation, and physical validation
- GelSight-based visuotactile perception, object reconstruction, control verification, and URDF / ROS / RViz / MuJoCo workflows
- Foot force feedback and low-noise humanoid gait: sensor specification review, force-acoustic proxies, plantar distribution, and center of mass
- Local LLM systems and knowledge-base engineering: self-hosted SGLang offline inference, structured-output constraints, and consistency diagnosis of multi-agent writes
- Multi-agent reinforcement learning, distributed training, and RAG-based application systems

## Selected Work

> Completed and verifiable results only; work in progress and competition preparation are listed above.

### Publications (First Author)

- Shijie Qu, Wenzeng Zhang, Che Zhang. *[A Watt-Linkage Gripper with Passive Contact Folding and Envelope-Bounded Endpoints](https://github.com/12345qqqde/personal-archive/blob/master/04-publications-and-competitions/ICMEE-2026-Watt-Linkage-Gripper.pdf)*. ICMEE 2026, accepted (preprint).
- Shijie Qu, Wenzeng Zhang. *[A Novel Robot Gripper with Scott Linkage for Scooping and Self-Adaptive Grasp](https://doi.org/10.23919/ICCAS66577.2025.11301297)*. ICCAS 2025.
- Shijie Qu, Wenzeng Zhang, Che Zhang. *[The TPL-Lambda Gripper: A Tendon-Driven Manipulator for Combined Pinching and Lifting Based on the Scott Linkage](https://doi.org/10.1109/RAAI67517.2025.11423389)*. RAAI 2025.
- Shijie Qu, Wenzeng Zhang, Che Zhang. *[A Novel Underactuated Robot Gripper With Scott-Russell Linkages for Adaptive Grasp in Environmental Constraints](https://doi.org/10.1109/ROBIO66223.2025.11377469)*. ROBIO 2025.
- Shijie Qu, Wenzeng Zhang. *[A Novel Robot Gripper with Scott Linkage for Scooping and Self-Adaptive Grasp in Environmental Constraints](https://doi.org/10.1109/ICIA64617.2025.11277636)*. ICIA 2025.

### Mechanisms and Platforms

- **Gamma series grippers**: adaptive scooping, pinching, and enveloping of thin desktop objects
- **TPL / LTO series grippers**: pinching, lifting, and post-grasp extraction in industrial constrained spaces
- **StowWatt foldable gripper**: Watt parallel linkage with passive contact folding, single-actuator opening and closing, torsion-spring return, and mechanical limits bounding the folding endpoint (ICMEE 2026)
- **Six-axis-arm-to-single-finger six-DOF dexterous-hand validation platform**: GelSight-based visuotactile reconstruction
- **Multimodal embodied dexterous-hand project**: mechanical design, electronic control, and project coordination

### Competitions and Projects

- ASME Student Mechanism and Robot Design Competition 2025, Gold Medal, 1st Place Internationally, Team Leader
- Provincial-level undergraduate innovation project lead: multimodal embodied dexterous-hand design and autonomous operation research

## Skills

| Area | Content |
| --- | --- |
| Programming | Python, C/C++, MATLAB, Java |
| Robotics and mechanics | SolidWorks, mechanism and configuration design, underactuated grippers, electronic control, robotic arm design, inverse kinematics |
| Perception and measurement | foot multi-dimensional tactile sensors, force-acoustic bench analysis, GelSight visuotactile perception and object reconstruction |
| Simulation and systems | URDF, ROS 2 / RViz, MuJoCo, Linux, Docker, Anaconda, VS Code |
| AI systems | multi-agent reinforcement learning, Ray distributed training, RAG applications, YOLO, DeerFlow, RAGFlow; SGLang offline inference and structured output |
| Languages | Chinese, English, Japanese |

## Public Repositories

- [A Home for Robots](https://github.com/12345qqqde/a-home-for-robots) (DDC 2026 hackathon, team leader): heterogeneous bodies on unified compute, three subprojects, reproduction and dependency notes
- [EL05 Six-Axis Arm ROS 2 Project](https://github.com/12345qqqde/el05-ros2-six-axis-arm) (archived integration, see repository CREDITS): URDF/RViz, forward and inverse kinematics, RobStride motor CAN control, host package, known limitations
- [Four-Finger Dexterous Hand](https://github.com/12345qqqde/multi-finger-dexterous-hand): CAD models, URDF, kinematic analysis, ROS 2 description, Isaac Sim integration
- [Personal Archive](https://github.com/12345qqqde/personal-archive): robotics projects, experience, papers and competition records (including the ICMEE 2026 preprint)
- [Academic Homepage Source](https://github.com/12345qqqde/12345qqqde.github.io) and [RobStride CAN Control Project](https://github.com/12345qqqde/el05-ros2-motor-control)

## Contact

Academic Homepage: https://12345qqqde.github.io/ | Public Email: qushijie644@gmail.com

---

# 中文简介

**机器人机构与具身操作方向的本科研究者：做轻量化机械臂、欠驱动夹爪与多臂协同平台，也做能被实物验证的视触觉与控制系统。**

深圳技术大学 · 数据科学与大数据技术 · 清华大学钱学森卓越工程师计划（TEEP，经深圳零一学院）｜中文 / English / 日本語

[学术主页](https://12345qqqde.github.io/) · [GitHub 仓库](https://github.com/12345qqqde?tab=repositories) · [代表作品](https://github.com/12345qqqde/a-home-for-robots) · [机械臂工程](https://github.com/12345qqqde/el05-ros2-six-axis-arm) · [联系](mailto:qushijie644@gmail.com)

## 关于我

我是屈士杰，深圳技术大学数据科学与大数据技术专业本科生，通过深圳零一学院参与清华大学钱学森卓越工程师计划（TEEP）。本科阶段一直围着机器人本体打转：从欠驱动夹爪、灵巧手，走到轻量化机械臂与多臂协同平台，再往足底力觉感知和本地大模型系统延伸。

我更关心能被实际制作、测试和复现的系统——结构如何设计，实验留下什么证据，失败暴露了什么问题，下一版如何改进。比起一个漂亮的说法，更愿意留下可回看的文件、参数、样机记录和已知限制。在研的、备赛的、已完成可核对的，我会分开写。

## 现在在做什么

主线是**轻量化机械臂与多臂协同操作平台**，以末端有效负载与整机质量之比为主要指标，把构型设计、质量分配和样机验证接到同一条链上。

- **机械臂工程**：六轴臂的构型与质量分配、URDF/RViz 描述、正逆运动学与工作空间分析、CAN 伺服与上位机集成；公开工程里也如实记着当前限制（主动轴数量、关节限位、需重新标定、电流限幅与看门狗）。
- **指标与口径**：先统一分母、分子、测试姿态与约束，再复称、复测、报数；仿真值、实测值和材料表述分开，不混用。
- **工程记录**：把设计—仿真—调试—实测写成可核对的版本与证据，未闭环的项标成未闭环。
- **足底力觉与低噪声步态（前期研究）**：用帕西尼足底多维触觉传感器做规格核对与力—声代理量的选题论证，台架工具已在合成数据上跑通，尚未上真机。
- **SGLang 离线知识库诊断器（备赛）**：面向 Build on SGLang 黑客松，做离线、只读、人审才写回的 Obsidian 库一致性诊断器；方案已定案，尚未开赛。
- **近期项目**：2026 年 12 月公开的 DDC 2026 黑客松作品《[一群机器人，一个家](https://github.com/12345qqqde/a-home-for-robots)》，作为**队长**带队完成——把三台异构本体接到同一套算力和同一套信息上，让它们互相借能力；仓库含三个可独立运行的子项目、启动说明与复现步骤。

## 研究方向

- 基于 Scott、Scott-Russell、平行四边形与腱绳驱动机构的欠驱动夹爪
- 轻薄物体抓取、受限空间操作，以及铲取、捏取、抬升、包络等具体动作
- 轻量化机械臂、灵巧操作平台、多机械臂协同操作与实体样机验证
- GelSight 视触觉感知、物体重构与控制验证；URDF、ROS/RViz、MuJoCo 工作流
- 足底力觉闭环与低噪声人形步态：传感器规格核对、力—声代理量、足底分布与重心
- 本地大模型系统与知识库工程：自建 SGLang 离线推理、结构化输出约束、多 agent 写入的一致性诊断
- 多智能体强化学习、分布式训练与 RAG 应用系统

## 代表性成果

> 以下是已完成并可核对的部分；在研与备赛方向见上方，不混入本节。

### 论文（第一作者）

- [*A Watt-Linkage Gripper with Passive Contact Folding and Envelope-Bounded Endpoints*](https://github.com/12345qqqde/personal-archive/blob/master/04-publications-and-competitions/ICMEE-2026-Watt-Linkage-Gripper.pdf) · ICMEE 2026（已录用，预印本）
- [A Novel Robot Gripper with Scott Linkage for Scooping and Self-Adaptive Grasp](https://doi.org/10.23919/ICCAS66577.2025.11301297) · ICCAS 2025
- [The TPL-Lambda Gripper: A Tendon-Driven Manipulator for Combined Pinching and Lifting Based on the Scott Linkage](https://doi.org/10.1109/RAAI67517.2025.11423389) · RAAI 2025
- [A Novel Underactuated Robot Gripper With Scott-Russell Linkages for Adaptive Grasp in Environmental Constraints](https://doi.org/10.1109/ROBIO66223.2025.11377469) · ROBIO 2025
- [A Novel Robot Gripper with Scott Linkage for Scooping and Self-Adaptive Grasp in Environmental Constraints](https://doi.org/10.1109/ICIA64617.2025.11277636) · ICIA 2025

### 机构与平台

- **Gamma 系列夹爪**：桌面轻薄物体的自适应铲取、捏取与包络抓取
- **TPL / LTO 系列夹爪**：工业受限空间里的捏取、抬升与抓取后脱离
- **StowWatt 可折叠夹爪**：瓦特平行连杆加接触被动折叠，单驱动器开合、扭簧复位，机械限位界定折叠终点（ICMEE 2026）
- **六轴臂转单指六自由度灵巧手验证平台**：集成 GelSight 做视触觉重构
- **多模态具身灵巧手项目**：机械设计、电子控制与项目协调

### 竞赛与项目

- ASME 学生机构与机器人设计竞赛 2025 金奖、国际第一名，任队长
- 省级本科创新项目负责人：多模态具身灵巧手设计与自主操作研究

## 技术能力

| 方向 | 内容 |
| --- | --- |
| 编程 | Python、C/C++、MATLAB、Java |
| 机构与机器人 | SolidWorks、机构与构型设计、欠驱动夹爪、电控集成、机械臂设计、逆运动学 |
| 感知与测量 | 足底多维触觉传感器、力—声台架分析、GelSight 视触觉感知与物体重构 |
| 仿真与系统 | URDF、ROS 2 / RViz、MuJoCo、Linux、Docker、Anaconda、VS Code |
| AI 系统 | 多智能体强化学习、Ray 分布式训练、RAG 应用、YOLO、DeerFlow、RAGFlow；SGLang 离线推理与结构化输出 |
| 语言 | 中文、英语、日语 |

## 公开工程与可核对入口

- [一群机器人，一个家](https://github.com/12345qqqde/a-home-for-robots)（DDC 2026 黑客松作品，队长）：异构本体统一算力、三个子项目、复现与依赖说明
- [EL05 六轴机械臂 ROS 2 工程](https://github.com/12345qqqde/el05-ros2-six-axis-arm)（整理归档，代码来源见仓库 CREDITS）：URDF/RViz、正逆运动学、RobStride 电机 CAN 控制、上位机集成包、已知限制
- [四指灵巧手](https://github.com/12345qqqde/multi-finger-dexterous-hand)：CAD 模型、URDF、运动学分析、ROS 2 描述与 Isaac Sim 集成
- [个人归档](https://github.com/12345qqqde/personal-archive)：机器人项目、经历、论文与竞赛记录（含 ICMEE 2026 预印本）
- [学术主页源码](https://github.com/12345qqqde/12345qqqde.github.io) 与 [RobStride CAN 控制相关工程](https://github.com/12345qqqde/el05-ros2-motor-control)

## 联系

学术主页：https://12345qqqde.github.io/ ｜ 公开邮箱：qushijie644@gmail.com
