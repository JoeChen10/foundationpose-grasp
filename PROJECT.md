# FoundationPose-Grasp 项目文档

> 基于 FoundationPose + LangSAM 的开放词汇 6DoF 物体感知与机械臂自主抓取系统

---

## 项目目标

构建一套从**语言描述→物体感知→抓取规划→机械臂执行**的完整闭环系统，覆盖以下核心能力：

1. **零样本 6DoF 位姿估计**：无需重新训练，对新物体直接估计 6DoF 位姿并实时跟踪
2. **语言驱动分割**：输入文字描述（如 "red cup"）自动定位物体，无需手动标注 mask
3. **6DoF 抓取规划**：基于点云输入生成抓取候选集，选取最优可达抓取点
4. **运动规划执行**：IK 求解 + 碰撞检测，完成机械臂抓取动作

---

## 技术栈

| 模块 | 工具 | 说明 |
|---|---|---|
| 语言驱动分割 | LangSAM (Grounding DINO + SAM) | 文字 → BBox → Mask，首帧初始化 |
| 6DoF 位姿估计 | FoundationPose (CVPR 2024) | model-based / model-free 双模式 |
| 抓取规划 | Contact-GraspNet (PyTorch) | 点云输入，输出 6DoF 抓取候选集 |
| 运动规划 | MoveIt2 + ROS2 Humble | IK 求解 + 碰撞检测 |
| 仿真环境 | Isaac Sim / Gazebo | 无真实机器人时使用 |
| 点云处理 | Open3D | RGBD → 点云转换与可视化 |
| 深度相机 | Intel RealSense D435 | 可选，有硬件时使用 |

---

## 系统架构

```
用户语言输入："pick up the red cup"
         │
         ▼
┌─────────────────────────────────────────────────────┐
│                    感知层                            │
│                                                     │
│  RGB-D相机 ──→ LangSAM ──────────────────────────┐  │
│  (RealSense      文字 → BBox → Mask              │  │
│   D435/仿真)                                     │  │
│                                                  ▼  │
│              FoundationPose  ←── 首帧 Mask 初始化   │
│              6DoF 位姿估计 + 实时跟踪               │
│              输出: R (3×3), t (3,) + 置信度         │
└───────────────────────┬─────────────────────────────┘
                        │ 物体位姿 + 点云
                        ▼
┌─────────────────────────────────────────────────────┐
│                    规划层                            │
│                                                     │
│  Contact-GraspNet ─→ 候选抓取位姿集合 (按 score 排序)│
│                          │                          │
│                          ▼                          │
│              MoveIt2 碰撞检测 + IK 求解              │
│              选最优可达抓取点                        │
└───────────────────────┬─────────────────────────────┘
                        │ 关节轨迹
                        ▼
┌─────────────────────────────────────────────────────┐
│                    执行层                            │
│   ROS2 机械臂控制 (Franka / UR5 / 仿真)              │
└─────────────────────────────────────────────────────┘
```

---

## 目录结构

```
foundationpose-grasp/
├── perception/
│   ├── lang_sam_wrapper.py        # LangSAM 封装
│   ├── foundationpose_tracker.py  # 位姿跟踪封装
│   └── pointcloud_utils.py        # RGBD → 点云工具
├── planning/
│   ├── grasp_planner.py           # Contact-GraspNet 封装
│   └── moveit_interface.py        # MoveIt2 IK + 规划
├── experiments/
│   ├── eval_pose.py               # 位姿精度评估
│   └── eval_grasp.py              # 抓取成功率评估
├── configs/
│   └── pipeline.yaml              # 参数配置
├── scripts/
│   └── run_demo.py                # 完整 pipeline 入口
├── docs/
│   └── images/                    # 文档图片
├── PROJECT.md                     # 本文档
└── README.md
```

---

## 评估指标

### 位姿估计

| 指标 | 含义 | 目标值 |
|---|---|---|
| ADD-S (AUC) | 位姿整体精度（YCB-Video 基准） | > 80% |
| 位置误差 | 平移估计误差 | < 1 cm |
| 角度误差 | 旋转估计误差 | < 5° |
| 跟踪帧率 | 实时跟踪速度 | > 15 FPS |

### 抓取执行

| 指标 | 含义 | 目标值 |
|---|---|---|
| 抓取成功率 | 成功拿起物体 / 总尝试次数 | > 80% |
| 规划成功率 | MoveIt2 成功找到无碰撞路径 | > 90% |

---

## 参考资源

| 资源 | 链接 |
|---|---|
| FoundationPose 官方 | https://github.com/NVlabs/FoundationPose |
| FoundationPose + LangSAM 教程 | https://www.jeremiahcoholich.com/post/foundationpose/ |
| FoundationPoseROS (SAM2+ROS2) | https://github.com/IRVLUTD/FoundationPoseROS |
| Contact-GraspNet PyTorch | https://github.com/elchun/contact_graspnet_pytorch |
| GraspGen (ICRA 2026 最新) | https://github.com/NVlabs/GraspGen |
| Any6D (CVPR 2025 最新) | https://github.com/taeyeopl/Any6D |
| LangSAM | https://github.com/luca-medeiros/lang-segment-anything |

---

## 进展日志

### 阶段规划

| 阶段 | 内容 | 周期 | 状态 |
|---|---|---|---|
| 阶段一 | FoundationPose 环境搭建 + 官方 demo 复现 | 第 1-2 周 | 🔲 待开始 |
| 阶段二 | LangSAM 集成，实现语言驱动分割初始化 | 第 3 周 | 🔲 待开始 |
| 阶段三 | 自定义物体测试（5 类物体，model-free 模式） | 第 4-5 周 | 🔲 待开始 |
| 阶段四 | Contact-GraspNet 集成，完成抓取规划模块 | 第 6-8 周 | 🔲 待开始 |
| 阶段五 | 仿真闭环验证 + 对比实验（GraspGen / Any6D） | 第 9-11 周 | 🔲 待开始 |
| 阶段六 | 可选：开放词汇扩展 + 遮挡鲁棒性测试 | 第 12 周 | 🔲 待开始 |

---

### 更新记录

#### 2026-04-17

- 项目立项，完成技术选型
- 创建 GitHub 仓库，初始化项目结构
- 技术栈确定：FoundationPose + LangSAM + Contact-GraspNet + MoveIt2

---

## 已知问题 / 注意事项

- RTX 40 系列（sm_89）需使用专用 Docker 镜像：`shingarey/foundationpose_custom_cuda121:latest`，官方默认镜像会报 `Unsupported gpu architecture 'compute_89'` 错误
- AnyGrasp SDK 需申请 license，**已改用 Contact-GraspNet PyTorch 版本**（完全开源）
- FoundationPose model-free 模式需要约 16 张参考 RGBD 图，可用手机 + 任意 RGB-D App 采集
- LangSAM 首次运行会自动下载约 2.5GB 模型权重
