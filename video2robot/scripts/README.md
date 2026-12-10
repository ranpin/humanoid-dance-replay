# scripts · 脚本一览

vendored 自 Datawhale every-embodied 的 video2robot 管线脚本。核心两步（① 提姿态 ② 重定向）+ 上游附带工具。

| 脚本 | 用途 | 本仓是否用 |
|---|---|---|
| `extract_pose.py` | ① 视频 → PromptHMR 提取 SMPL-X 人体姿态（内部调 `run_pipeline.py`）| ✅ 核心 |
| `convert_to_robot.py` | ② SMPL-X → GMR 重定向到 G1 机器人关节角（29 DoF）| ✅ 核心 |
| `run_pipeline.py` | PromptHMR 完整管线（检测/追踪/SLAM/姿态/世界坐标），被 extract_pose 调用 | ✅ 核心 |
| `visualize.py` | viser 可视化人体姿态 / 机器人动作（Mac 演示底层）| ✅ 演示 |
| `generate_video.py` | 上游 AI 视频生成工具（Seedance / Veo / Sora）| ⬜ 未用 |
| `pkl_to_jsonl.py` | 上游 pkl → jsonl 格式转换 | ⬜ 未用 |

> 重推理在 Kaggle GPU 跑（见 `../../kaggle/main.py` 18 步全流程）；Mac 交互演示由 `../run_demo.sh` 启动（纯 CPU viser）。