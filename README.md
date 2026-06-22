<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:16213e,100:0f3460&text=Roopesh%20Vinodh%20Kumar%20Lal&fontColor=e0e0e0&height=120&section=header&fontSize=28&fontAlignY=65"/>
</p>

<p align="center">
  <a href="mailto:roopesh0831@gmail.com"><img src="https://img.shields.io/badge/Email-roopesh0831@gmail.com-blue?style=flat-square&logo=gmail"/></a>
  <a href="https://linkedin.com/in/roopeshvkumar"><img src="https://img.shields.io/badge/LinkedIn-roopeshvkumar-0077B5?style=flat-square&logo=linkedin"/></a>
  <a href="https://github.com/roopeshvkl"><img src="https://img.shields.io/badge/GitHub-roopeshvkl-181717?style=flat-square&logo=github"/></a>
</p>

---

```
roopesh@machine:~$ whoami
Robotics Software Engineer — full autonomy stacks, edge compute, and field deployment.
4+ years production distributed systems (Zoho) → MS Robotics (UB) → funded research on autonomous excavators.
Published: IEEE SIMPAR 2025 · ICRA Workshop on Field Robotics 2025.

roopesh@machine:~$ whereis roopesh
South Florida, USA

roopesh@machine:~$ ls -l education/
drwxr-xr-x  MS_Robotics        SUNY_Buffalo    2023–2025
drwxr-xr-x  BEng_Electronics   Anna_University  2015–2019

roopesh@machine:~$ cat current_focus.txt
→ Building full autonomy stacks on real vehicles with hard real-world constraints
→ Sensor fusion · SLAM · Motion planning · Edge ML inference · CAN/J1939 control
→ Sim-to-real validation on physical platforms
```

---

## What I Build

I work at the intersection of **robotics systems engineering** and **production software** — autonomy stacks that have to work in the field, not just in simulation.

At the [DRONES Lab (UB)](https://github.com/roopeshvkl), I led development of **TERA** — a full autonomy stack for an autonomous excavator funded by **Moog Inc. Construction**, running on NVIDIA Jetson Orin with ROS2. Before that, I spent four years at **Zoho** building distributed monitoring infrastructure at 500K+ endpoint scale. That combination — production systems discipline applied to hard robotics problems — is what I bring.

---

## Featured Project — TERA

**Terrain Excavation Robot Autonomy** · *Moog Inc. Construction / DRONES Lab, UB*

> Full autonomy stack for a physical excavator — perception, state estimation, planning, control, and sim-to-real validation. Published at IEEE SIMPAR 2025.

| Component | Approach |
|---|---|
| **Localization** | FAST-LIO2 LiDAR-Inertial SLAM + RTK-GNSS + GTSAM factor graph |
| **State Estimation** | EKF multi-sensor fusion (IMU · hydraulic pressure · GNSS) |
| **Motion Planning** | OMPL/RRT* with trajectory optimization + safety constraints |
| **Control** | Pure Pursuit + PID hydraulic control via CAN/J1939 |
| **Edge Inference** | TensorRT INT8 on Jetson Orin AGX — sub-20ms latency |
| **Policy Learning** | PPO + SAC in Unity3D/AGX Dynamics under domain randomization |
| **Sim-to-Real** | Zero-shot transfer · **1.37m RMSE** on physical excavator |

**Stack:** ROS2 · C++ · Python · NVIDIA Jetson Orin · Unity3D · AGX Dynamics · GTSAM · OMPL · TensorRT · ONNX · Foxglove

---

## Other Projects

**LiDAR-Camera Calibration via SAM**
Automated extrinsic calibration pipeline using Segment Anything Model (ViT-based) for feature extraction. Projected 2D segmentation masks onto 3D point clouds; minimized reprojection error via Levenberg-Marquardt optimization.

**Open-Vocabulary Image Segmentation with Diffusion Models**
Zero-shot segmentation using Stable Diffusion cross-attention maps + CLIP text embeddings. Outperformed Mask R-CNN and DeepLab on parameter efficiency.

**Custom Linux Kernel I2C Driver**
Real-time embedded sensor ingestion in C — DMA-mapped buffers, mmap zero-copy IPC, interrupt-driven workqueues, slab cache memory management.

**Robot Navigation in Dynamic Environments**
RVO2-based multi-agent collision avoidance + RL policy benchmarking (DQN-PER, DDPG, A2C) in PyTorch. 51% success rate under high obstacle density.

---

## Skills

**Robotics & Autonomy**
`ROS2` `ROS1` `SLAM` `FAST-LIO2` `GTSAM` `EKF` `OMPL` `MoveIt` `PCL` `CAN/J1939` `Probabilistic Robotics` `Multi-Sensor Fusion` `Motion Planning`

**Edge ML & Inference**
`TensorRT` `ONNX` `PyTorch` `OpenCV` `Vision Transformer (ViT)` `Reinforcement Learning` `Behavioral Cloning`

**Systems & Infrastructure**
`C++ (17/20)` `Python` `Rust` `Linux` `RTOS` `CUDA` `Docker` `CMake` `Git` `AWS`

**Simulation**
`Unity3D` `AGX Dynamics` `Gazebo` `MATLAB/Simulink` `Foxglove`

**Distributed Systems (Production)**
`Distributed Monitoring` `Stream Processing` `mTLS / TLS 1.3` `MySQL` `CI/CD` `Microservices`

---

## Publications

📄 **TERA: A Simulation Environment for Terrain Excavation Robot Autonomy**
Roopesh Vinodh Kumar Lal et al. — *IEEE SIMPAR 2025*

📄 **EARTH: Excavation Autonomy with Resilient Traversability and Handling**
Y. Turkar, S. Sreedharan, C. Aluckal, I. Malhotra, R. V. K. Lal et al. — *IEEE ICRA Workshop on Field Robotics 2025*

---

## Experience Timeline

```
2024–2025   Research Assistant · DRONES Lab, SUNY Buffalo
            Full autonomy stack for autonomous excavator · Moog Inc. funded

2025        Graduate Teaching Assistant · SUNY Buffalo
            ROS2/Gazebo · Visual odometry · Bayesian filtering · RRT · PID

2019–2023   Member Technical Staff · Zoho Corporation
            Distributed monitoring infrastructure · 500K+ endpoints · C++ · AWS

2023–2025   MS Robotics · University at Buffalo
2015–2019   BEng Electronics · Anna University
```

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f3460,50:16213e,100:1a1a2e&height=80&section=footer"/>
</p>
