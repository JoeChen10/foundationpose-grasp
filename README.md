# FoundationPose-Grasp

基于 **FoundationPose + LangSAM** 的开放词汇 6DoF 物体感知与机械臂自主抓取系统。

输入自然语言指令（如 "pick up the red cup"），系统自动完成物体定位、6DoF 位姿估计、抓取规划和机械臂执行的完整闭环。

## 核心模块

- **感知**：LangSAM (Grounding DINO + SAM) + FoundationPose (CVPR 2024)
- **规划**：Contact-GraspNet + MoveIt2
- **执行**：ROS2 Humble

## 详细文档

见 [PROJECT.md](PROJECT.md)，包含完整技术方案、系统架构、实施阶段和进展记录。

## 环境要求

- GPU: RTX 40 系列 (16GB+ VRAM)
- CUDA: 12.1+
- OS: Ubuntu 22.04
- ROS: ROS2 Humble
