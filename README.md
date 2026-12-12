# embodied-demos

具身智能视觉动作策略（VLA / 模仿学习）真机推理实验录像页（GitHub Pages）。

在线查看：<https://zhaobig38-lgtm.github.io/embodied-demos/>

本仓库仅存放端到端策略推理视频（H.264 MP4）：

1. `videos/piper_pi05_folding.mp4`：Piper 双臂（14-DoF）$\pi_{0.5}$ 衣物折叠真机部署（`TrueVJP_RTCProcessor` + 105Hz 保单调三次 Hermite 样条插值），配套代码见 [pi05-piper-rtc-deploy](https://github.com/zhaobig38-lgtm/pi05-piper-rtc-deploy)。
2. `videos/so101_lerobot_inference.mp4`：校级大创 SO101 机械臂（树莓派 5 + LeRobot ACT 50,000 步）纯视觉“取块—放块”自主推理。

---

*注：嵌入式底层运动控制竞赛项目（STM32H723 轮腿机器人 LQR + VMC，传统模型控制）独立存放于 [stm32h7-wheel-leg-robot](https://github.com/zhaobig38-lgtm/stm32h7-wheel-leg-robot)（[实机演示页](https://zhaobig38-lgtm.github.io/stm32h7-wheel-leg-robot/)）。*
