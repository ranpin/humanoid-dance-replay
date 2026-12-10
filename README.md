# humanoid-dance-replay

把一段**春晚群舞视频**（9 位舞者、39 秒）变成 **9 台宇树 Unitree G1 机器人**的齐舞动作，Mac 上可交互 3D 演示。方法是**运动学回放**：从视频估出人体姿态，映射到机器人关节，再逐帧「摆」出来（提线木偶式，画面忠实但不考虑物理平衡）。复刻自 [Datawhale `every-embodied` 教程](https://github.com/datawhalechina/every-embodied/blob/main/07-%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%93%8D%E4%BD%9C%E3%80%81%E8%BF%90%E5%8A%A8%E6%8E%A7%E5%88%B6/Locomotion/01%E6%98%A5%E6%99%9A%E8%88%9E%E8%B9%88%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A4%8D%E5%88%BB.md)，核心算法来自上游，本仓做可复现工程化。

> 🎬 **在线 Demo**：<https://ranpin.github.io/humanoid-dance-replay/> —— 「人类原舞 vs 9 台 G1」逐帧对齐双视频对照。
>
> 🔗 **物理版续作**：[humanoid-dance-sim](https://github.com/ranpin/humanoid-dance-sim) —— 同一支视频，让机器人「自己平衡着真跳」（物理仿真，可落地真机）。

## 核心结果

| 项 | 结果 |
|---|---|
| 输入 | dance_1.mp4（春晚群舞，39s / 1180 帧 @30fps / 检出 9 位舞者）|
| 产出 | 9 台 G1 关节角序列全部跑通（PromptHMR 提姿态 → GMR 重定向 29 DoF）|
| 推理 | Kaggle GPU（P100）全流程 ~90–100 分钟 |
| 演示 | Mac 本地 viser 交互 3D，纯 CPU、轻依赖，`run_demo.sh` 一条命令启动 |

管线五阶段（重推理在 Kaggle GPU、3D 演示在 Mac CPU）：

```
视频 → PromptHMR(SMPL-X 人体姿态) → GMR 重定向(G1 29-DoF) → 机器人动作 → viser 交互式 3D
```

## 文档导航

| 文档 | 内容 |
|---|---|
| [01-任务与方案](docs/01-任务与方案.md) | 任务、运动学回放原理（大白话）、五阶段管线、与物理版的区别 |
| [02-复现指南](docs/02-复现指南.md) | Kaggle GPU 推理 + Mac viser 演示完整命令 |
| [03-工程踩坑与边界](docs/03-工程踩坑与边界.md) | vendor 基线、权重路径、Pipeline/Mac 踩坑、诚实边界 |

## 目录结构

```
humanoid-dance-replay/
├── video2robot/                  # vendored from datawhalechina/every-embodied
│   ├── scripts/                  # 管线脚本（用途一览见 scripts/README.md）
│   │   ├── extract_pose.py       # ① 视频 → PromptHMR 提 SMPL-X 姿态
│   │   ├── convert_to_robot.py   # ② SMPL-X → GMR 重定向 G1 关节角
│   │   └── ...                   # run_pipeline / visualize / 上游工具
│   ├── third_party/              # GMR@069b4fd + PromptHMR@4f8915c（冻结+patch，assets 裁到 unitree_g1）
│   ├── run_demo.sh               # Mac 交互式演示启动脚本（本仓新增）
│   └── data/                     # 仅占位（运行时自建，产物不入仓）
├── kaggle/                       # Kaggle GPU kernel（本仓核心）
│   ├── main.py                   # 18 步全流程：env → weights → extract_pose → convert_to_robot
│   └── kernel-metadata.json      # GPU + Internet 元数据
├── docs/                         # 01-任务与方案 / 02-复现指南 / 03-工程踩坑与边界 + demo 页（index.html）
└── LICENSE                       # MIT
```

## 进展与计划

- [x] 春晚群舞视频 → 9 台 G1 重定向全片跑通（Kaggle GPU）
- [x] Mac viser 交互 3D + 在线 demo 页
- [x] 可复现工程化（vendor 冻结 + Kaggle kernel + patch）
- [ ] 泛化到任意舞蹈视频（不限春晚）
- [ ] 真机 G1 部署（需硬件）

## 许可与致谢

MIT——见 [`LICENSE`](LICENSE)。

- Datawhale [`every-embodied`](https://github.com/datawhalechina/every-embodied) — 教程源文档
- [`taeyoun811/PromptHMR`](https://github.com/taeyoun811/PromptHMR) — SMPL-X 人体姿态提取
- [`taeyoun811/GMR`](https://github.com/taeyoun811/GMR) — 通用动作重定向
- HF [`Datawhale/spring-festival-wushu-robot-replication-model`](https://huggingface.co/Datawhale/spring-festival-wushu-robot-replication-model) — 权重 + cp311 wheels（含春晚舞蹈视频 `dance_1.mp4`）