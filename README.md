# tech-design

> An AI Agent Skill for **first-principles technical solution design** and **review-ready RFC / technical design document authoring**.  
> 一个让 AI Agent **先想透方案、讲清取舍，再写出高质量技术方案文档** 的跨领域方法论与文档撰写 Skill。

---

## 为什么不只是一个“文档模板”？

直接把 10 章长模板丢给 Agent，通常会触发 6 类典型失效：**跳过读代码凭空编架构、为填空而写正确废话、捏造数据指标、编造草人备选方案、只画 Happy Path 回避故障与混部、没对齐约束就洋洋洒洒输出几千字**。

`tech-design` 将**工程设计思维方法论**与**渐进式披露（Progressive Disclosure）文档蓝本**合二为一，规约 Agent 像资深架构师一样工作：

- **双模式一体**：
  - **模式 A｜方案讨论与论证**：头脑风暴与架构推演阶段，**不拉取文档模板**，以「白板口吻」聚焦核心两难、问题抽象与取舍论证，输出清晰直白的方案简报。
  - **模式 B｜正式方案撰写**：复用模式 A 作为前半程，走**稳健模式大纲门禁**——`M / L` 级先给 1 屏「方案骨架 + 核心权衡」等你确认，再落盘完整中文 Markdown（默认优先写入仓库 `docs/` 目录）并做对抗式自检。
- **跨领域通用（不止后端）**：
  - 抽象出 **7 类本质问题原型**（状态与真相源、边界耦合与演化、吞吐延迟与资源、编排与长时任务、非确定性与安全边界、存量演进与迁移、信息流交互与可观测），帮 Agent 从本质问题映射解法谱系。
  - 配备 **5 大按需挂载的领域检查透镜**（后端分布式 / 前端客户端 / AI Agent / 数据管线 / 平台 SDK 与基础设施）。
- **强论证、白板口吻与跨模型排版硬规约**：
  - 强制排序 **Top 3 核心约束**，强制包含 **Option 0（保持现状 / 最小增量改动）**、**单向门/双向门**与**反转条件（Falsifier）**，内部推演清晰但对外一律用自然白板人话表述，绝不外露生硬八股标签。
  - 严格区分**已验证事实**（附代码路径或一手链接）与 **`[假设]` / `[待实测]` / `[TBD]`**，不编造指标、人名与排期。
  - **契约精确、内部实现留白，去重不砍细节**：全篇零跨章重复抄写，不贴内部私有实现代码，同时 100% 保留不变量、边界异常、兼容契约与回滚步骤。
  - **跨模型可读性硬规约**：开篇 2 句大白话建立直觉、正文不内联整段 JSON、单段 ≤ 3–4 行、多要点拆粗体锚点短列表、表格 ≤ 5 列，并在阶段 5 通过「白板口述测试」强制重写晦涩句。
  - **先写正文，最后回写 `§0 TL;DR`**；交付前按 6 维对抗清单逐条自检。

---

## 目录结构（渐进式披露架构）

`SKILL.md` 保持极简高信噪比，只放双模式路由、工作流门禁与工程/写作铁律；方法论与 3 级蓝本按分支下沉到 `references/` 按需读取，避免稀释 Agent 注意力：

```text
tech-design/
├── SKILL.md                      # 主控入口：双模式路由、三级定档、5阶段工作流、跨模型写作与排版铁律
└── references/
    ├── problem-patterns.md       # 7类跨领域「本质问题原型 → 解法谱系 → 权衡轴」
    ├── domain-lenses.md          # 5大领域检查透镜（后端 / 前端 / AI Agent / 数据 / 平台SDK）
    ├── blueprint-mini.md         # S 级 1-Pager 精简中文方案蓝本
    ├── blueprint-standard.md     # M 级紧凑 7 章标准中文方案蓝本（保核心细节、去空壳重复）
    ├── blueprint-full.md         # L 级去重优化版完整中文 RFC 蓝本（0–10章）
    └── review-rubric.md          # 交付前 6 维对抗式自检清单（含行文风格与抽象层级审计）
```

---

## 安装方式

### 方式 1：通过 Skills CLI 安装（推荐）

```bash
npx skills add yuefanxiao/tech-design
```

### 方式 2：克隆并软链到本地全局 Skill 目录

兼容 Antigravity、Claude Code、Codex 等遵循 Agent Skills 规范的工具：

```bash
git clone https://github.com/yuefanxiao/tech-design.git ~/open-source/tech-design

# 全局生效（Antigravity / 通用 ~/.agents/skills）
ln -s ~/open-source/tech-design ~/.agents/skills/tech-design

# 如使用 Claude Code，也可链接到 ~/.claude/skills/
# ln -s ~/open-source/tech-design ~/.claude/skills/tech-design
```

---

## 使用示例

### 场景 1｜先讨论方案思路与选型（触发模式 A）

> “我们要给这个项目加一个多步骤 Agent 异步任务调度能力，先帮我梳理下问题本质和可选方案，分析下推荐方案的优势和代价。”

Agent 会先查当前仓库现状 → 识别驱动力与问题原型 → 给出含 `Option 0` 的因果论证简报，和你迭代收敛，不急着输出长篇模板文档。

### 场景 2｜直接撰写正式技术方案（触发模式 B · 稳健模式）

> “帮我写一份把订单核心表迁移到新存储引擎的技术方案文档。”

Agent 会先读代码与表结构 → 判定为 `L（完整 RFC）` → 先输出 1 屏「大纲 + 核心选型/不变量/风险」等你确认 → 确认后按 `blueprint-full.md` 撰写完整文档并保存到 `docs/` → 自动跑完 `review-rubric.md` 自检后交付。

---

## 工作流一览

```mermaid
flowchart TD
    Start["提出技术问题 / 方案需求"] --> P1["阶段 1: 定界、分级(S/M/L)与 Top 3 驱动力对齐"]
    P1 --> P2["阶段 2: 一手源实证调研（代码/配置/官方文档）"]
    P2 --> P3["阶段 3: 抽象问题原型 + 领域透镜<br/>Option 0 对比 + 四步因果论证"]
    P3 --> Mode{"当前模式"}
    Mode -->|"模式 A: 讨论方案"| Brief["输出方案论证简报，迭代收敛"]
    Brief -->|"用户要求落盘"| Gate
    Mode -->|"模式 B: 写方案文档"| Gate["稳健门禁（M/L 级）：输出 1 屏骨架与核心权衡待确认"]
    Gate -->|"确认通过"| P4["阶段 4: 加载对应蓝本撰写正文，最后回写 §0 TL;DR"]
    P4 --> P5["阶段 5: 按 review-rubric.md 对抗式自检并修复后交付"]
```

---

## License

[MIT](./LICENSE)
