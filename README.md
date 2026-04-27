# ahbot-VLA

**项目主页**：<!-- TODO: 替换成 ahbot 项目站 --> [https://ahbot.example.com](https://ahbot.example.com)
**作者主页**：<!-- TODO: 替换成你的个人主页 --> [https://your-name.example.com](https://your-name.example.com)

[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](./LICENSE)
[![Phase](https://img.shields.io/badge/phase-P1.5-orange)](./docs/CURRENT_PHASE.md)
[![LLM](https://img.shields.io/badge/LLM-qwen--turbo-brightgreen)](https://help.aliyun.com/zh/dashscope/)
[![Nav](https://img.shields.io/badge/Nav-OmniVLA-purple)](https://omnivla-nav.github.io/)
[![Detect](https://img.shields.io/badge/Detect-YOLO--World%20v2-red)](https://github.com/AILab-CVC/YOLO-World)
[![Agent](https://img.shields.io/badge/Agent-OpenClaw-yellow)](https://openclaw.ai/)

---

## 演示视频

<p align="center">
  <a href="https://www.bilibili.com/video/BV1HnDrBmEyC/">
    <img src="img/image.png" alt="超低成本做一台具身智能底盘，测试 VLA 导航" width="720" />
  </a>
</p>


> 一台 Android 手机 + ESP32 底盘 + AutoDL GPU，完整跑通"语音 → 视觉感知 → VLA 导航"端到端链路。视频里展示了 ahbot 当前 P1.5 阶段的实测效果。

<!--
TODO: 把 B 站视频封面截图保存到 docs/images/demo-cover.jpg：
1. 打开 https://www.bilibili.com/video/BV1HnDrBmEyC/
2. 右键视频封面 → 另存为 → docs/images/demo-cover.jpg（建议宽度 1280px 以上）
3. git add docs/images/demo-cover.jpg && git commit
封面图放好之前，上面的 <img> 在 GitHub 上会显示一个"图片缺失"的占位框，但跳转链接是工作的。
-->

---

## 这是什么

![alt text](img/架构图.png)

`ahbot` 把四类成熟开源模块**粘合**成一台能听懂中文的导航机器人：

| 角色 | 用什么 | 解决什么 |
|---|---|---|
| 大脑（决策） | [OpenClaw](https://openclaw.ai/) + qwen-turbo | 听用户说什么、调用工具、自然语言回复 |
| 视觉导航 | [OmniVLA](https://omnivla-nav.github.io/) | image / language / GPS goal → v / ω |
| 视觉感知 | [YOLO-World v2](https://github.com/AILab-CVC/YOLO-World) | 开放词表物体检测（"水瓶"、"红色椅子"） |
| 实时控制 | Android + ESP32 | WebRTC 拉视频 + BLE 50/100Hz PID |

整个系统通过一组**强边界**把这些模块组织在一起：LLM 不进控制环、Bridge 不调 LLM、Plugin 不写业务逻辑、ESP32 不联网。详细原则见 [`AGENTS.md`](./AGENTS.md)。

### 一句话演示

```
用户：去最近那把椅子
   ↓
OpenClaw：好的，去最近的椅子
   ↓ ahbot_set_goal_from_object(object="chair", position_hint="closest")
   ↓ ahbot_nav_start(goal_kind="goal_image", goal_image_id=...)
   ↓
机器人：自动检测 → 选最大 bbox → 切目标图 → OmniVLA 导航 → 到达
```

### 三种导航模式

| Goal kind | 用法 | 例子 |
|---|---|---|
| `language` | 给 OmniVLA 一句英文 | "Move to chair" |
| `gps_route` | 已知 GPS 路点 | route_id + waypoints |
| `goal_image` | 给一张目标图 | 通常由 `set_goal_from_object` 自动生成 |

---

## 系统架构

### 部署拓扑

```mermaid
flowchart TB
  classDef ali   fill:#FFF4E5,stroke:#E67E22,color:#333
  classDef adl   fill:#E8F1FB,stroke:#2E86DE,color:#333
  classDef phone fill:#F4E8FB,stroke:#8E44AD,color:#333
  classDef robot fill:#E8F8EE,stroke:#27AE60,color:#333
  classDef user  fill:#ECEFF1,stroke:#546E7A,color:#333
  classDef ext   fill:#FFF8E1,stroke:#F1C40F,color:#333

  USR(["用户"]):::user
  FS(["飞书 / 微信"]):::ext

  subgraph ALI ["阿里云 ECS · 同机 127.0.0.1"]
    OC["OpenClaw Gateway · qwen-turbo"]:::ali
    PG["ahbot-plugin · TS"]:::ali
    BR["ahbot-bridge · Python"]:::ali
    EG["ahbot-edge · Go"]:::ali
    TURN["coturn · TURN/STUN"]:::ali
  end

  subgraph ADL ["AutoDL GPU · 同机不同 conda env"]
    OM["OmniVLA Worker · 视觉导航"]:::adl
    YO["YOLO-World v2 · 开放词表检测"]:::adl
  end

  APP["Android vehicle_app"]:::phone
  ESP["ESP32 chassis_ble_ctrl"]:::robot

  USR --> FS
  FS  -->|channel adapter| OC
  OC  -->|tool call| PG
  PG  -->|HTTP| BR
  BR  -->|HTTP| EG
  EG  <-->|reverse gRPC| OM
  EG  <-->|reverse gRPC| YO
  EG  <-->|WebRTC| APP
  APP -->|BLE GATT| ESP
  TURN -. NAT 穿透 .- APP
```

### 协议矩阵

| 边 | 协议 | 频率 | 用途 |
|---|---|---|---|
| 用户 ↔ OpenClaw | 飞书 webhook（已接入） | 对话级 | 自然语言交互 |
| OpenClaw → plugin | 进程内 tool call | 秒级 | 调 5+ 个工具 |
| plugin → Bridge | HTTP 127.0.0.1 | 秒级 | 透传参数 |
| Bridge → Edge | HTTP 127.0.0.1 | 秒级 | 控制面命令 |
| Edge ↔ Worker | reverse gRPC | 1–5 Hz | 推理（worker 主动出站） |
| Edge ↔ App | WebRTC + DataChannel | 30 fps + 事件 | 视频流 + 控制信令 |
| App → ESP32 | BLE GATT | 50 Hz | v / ω 实时控制 |

---


## 路线图

```mermaid
timeline
    title ahbot 阶段路线
    P1   : 语音导航闭环 : 5 个 tool · 4 个层 · 一句话启动 / 停止 / 查状态
    P1.5 : 加视觉感知 (当前) : YOLO-World v2 · 开放词表 · 同义词 · 时间聚合 · 空间提示
    P2   : 空间记忆 : CLIP-based · 跨帧检索 · "上次那个地方"
    P3+  : 长任务 / 多机器人 : 待评估
```

详见 [`docs/ROADMAP.md`](./docs/ROADMAP.md)。

## 参考与启发

ahbot 在设计阶段研读过四个走"让大模型当机器人主脑"路线的兄弟项目。它们提供了非常有价值的设计样本，但都验证了同一件事：**让 OpenClaw 看图后自主拆解多步任务，目前还达不到生产可用**。

| 项目 | 出品方 | 核心设想 | ahbot 借鉴 | 未沿用的原因 |
|---|---|---|---|---|
| [ABot-Claw](https://github.com/amap-cvlab/ABot-Claw) | 高德 AMAP CV Lab | OpenClaw + VLAC (Vision-Language-Action-Critic) loop，多模态记忆驱动 multi-agent | 工程分层：robot / service / openclaw 三段切分 | VLAC 闭环未达稳定生产；ahbot 取消 critic / mission-orchestrator |
| [Tidybot-Universe](https://github.com/TidyBot-Services/Tidybot-Universe) | Tidybot Services | Composable skill 库 + Claude Code 驱动 pick/place/clean 任务链 | "skill 化"思想，用于 OpenClaw workspace 的 SKILL.md 体系 | 多步技能链对幻觉敏感；ahbot 收敛到单 tool round-trip |
| [RoboClaw](https://github.com/MINT-SJTU/RoboClaw) | SJTU MINT Lab | 沿 OpenClaw 路线的开源 embodied 助手（CLI + Mobile） | 极薄 plugin + 命令行驱动的开发体验 | 早期阶段，端到端未跑通；ahbot 限定 P1 范围更死 |
| [dimos](https://github.com/dimensionalOS/dimos) | dimensionalOS | The Agentive Operating System for Physical Space，CLI + MCP + Blueprints | CLIP-based 空间记忆思路（保留到 P2） | 系统较重，超出 P1 单兵作战的工程预算 |

详细的借鉴点：

- [ABot-Claw](https://github.com/amap-cvlab/ABot-Claw) — 高德 AMAP CV Lab 出品。提出 VLAC (Vision-Language-Action-Critic) 闭环 + 多模态记忆驱动的 multi-agent embodied 框架。
- [Tidybot-Universe](https://github.com/TidyBot-Services/Tidybot-Universe) — Tidybot Services 出品。提倡把机器人能力拆成 composable skill 库，用 Claude Code 驱动 pick / place / clean 任务链。
- [RoboClaw](https://github.com/MINT-SJTU/RoboClaw) — SJTU MINT Lab 出品。沿 OpenClaw 路线的开源 embodied intelligence assistant，覆盖 CLI 与 Mobile 入口。
- [dimos](https://github.com/dimensionalOS/dimos) — dimensionalOS 出品。定位 "The Agentive Operating System for Physical Space"，提供 CLI + MCP + Blueprints + CLIP 空间记忆等基础设施。

---

## Vibe Coding 指南

> 本项目的代码 100% 由 AI 协作产出（主力：`claude-opus-4.7`、`gpt-5.4-codex`、`composer-2`，辅以人类 reviewer 把关方向）。仓库里所有规则、SKILL、DECISION 都是为"AI + 人类"双驾驶架构设计的。
>
> 如果你打算用 Cursor / Claude Code / Codex / Aider 等工具继续开发本项目，下面的指令请直接读完再动手。

给 AI 协作者的硬规则如下：

1. [`AGENTS.md`](./AGENTS.md) — 项目根规则。**§3 强制边界**和 **§4 性能契约**违反一条，就别提 PR
2. [`docs/CURRENT_PHASE.md`](./docs/CURRENT_PHASE.md) — 确认你想做的事在当前阶段范围内（P1.5 = 语音导航 + YOLO 视觉感知）
3. [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — 八层分层和职责
4. [`docs/DECISIONS.md`](./docs/DECISIONS.md) — 历史已决议过的方向。**不要重新发明已经否决的方案**
5. 改哪一层就读哪一层的局部规则：
   - 改 Bridge / plugin → [`docs/BRIDGE_API_V1.md`](./docs/BRIDGE_API_V1.md)
   - 改 OpenClaw 行为 → [`integrations/openclaw/workspace/AGENTS.md`](./integrations/openclaw/workspace/AGENTS.md) + [`docs/SKILL_AUTHORING.md`](./docs/SKILL_AUTHORING.md)
   - 改部署脚本 → `docs/deployment/{alicloud,autodl}.md`

---

## License

[Apache License 2.0](./LICENSE)

## 鸣谢

### 直接依赖

- [OmniVLA](https://omnivla-nav.github.io/) — Hirose, Glossop, Shah, Levine. *OmniVLA: An Omni-Modal Vision-Language-Action Model for Robot Navigation*. ICRA 2026. [arXiv:2509.19480](https://arxiv.org/abs/2509.19480)
- [YOLO-World](https://github.com/AILab-CVC/YOLO-World) — 开放词表目标检测
- [OpenClaw](https://openclaw.ai/) — Personal AI assistant，Agent runtime 灵感来源
- 阿里云 / 百炼 — qwen-turbo LLM
- AutoDL — GPU 算力

