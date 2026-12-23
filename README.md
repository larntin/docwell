# docwell v2.0

> A drop-in Markdown ruleset that keeps AI-assisted projects' knowledge **single-source, discoverable, and non-rotting** — now with three tailored presets for **Small**, **Platform**, and **Game** projects.
>
> 一套可直接粘进 `AGENTS.md` / `CLAUDE.md` 的文档归一化规约 —— 用同一套核心防腐原则，覆盖**小型项目、大型/平台项目、游戏型项目**三种规格。

## Why

AI 协作的项目有三个反复出现的病：

1. **知识散写** —— AI 随手在 `notes.md` / `plan.md` / `readme2.md` 里留东西，同主题在多处并存并逐渐矛盾。
2. **无法发现** —— 即使文档写好了，新 session 不知道去哪查，每次都重新推导。
3. **静默腐烂** —— 代码改了，文档没同步，最后比没文档更误导人。

docwell 的核心就一句话：**唯一权威 + 可被发现 + 过时必处理**，并用**产物按寿命分层**堵住“过程稿污染正式文档”和“大体积素材/引擎缓存污染仓库”两类痛点。

## 三种项目规格选型指南

| 规格 | 模板文件 | 适用场景 | `<docs>/` 组织方式 | 特有治理规则 |
|---|---|---|---|---|
| **小型项目** | [`presets/small.md`](./presets/small.md)（同 [`docwell.md`](./docwell.md)） | 工具、单服务应用、原型验证、小中型单仓 | 扁平 `000_index.md` + `NNN_*.md` | 最轻零目录开销、三层产物模型 |
| **大型 / 平台项目** | [`presets/platform.md`](./presets/platform.md) | 多模块平台、SaaS、AI 平台、长期协作系统 | 分层 `00~09` 总纲 + `adr/` + `design/` + `tasks/WPxxxx/{README.md, T-WPxxxx-nnn-*.md}` + `backlog.md` + `runbooks/` | ADR 只增不改、专题工作包（≤30 卡封包互链 + 路径隔离原子卡）与单卡施工计划（`superpowers/plans`）清晰分工、仓库级项目技能约定 |
| **游戏型项目** | [`presets/game.md`](./presets/game.md) | Godot / Cocos Creator / Unity / 小游戏 | 扁平 `000_index.md` + `NNN_*.md`（兼容主策划表 `.xlsx` 与过渡草图 `.html`） | 四区模型（拆分 `.art/` 艺术中转与 `.tmp/`）、**Godot `.gdignore` 防扫描 + `*.uid`/`*.import` 成对入库**、Cocos `*.meta` 成对入库、策划表一数唯一家、方案确定期 `superseded` 历史总纲归档 |

## Quickstart

1. 按上表选一份最贴合项目的规格文件，整段粘进项目根 `AGENTS.md`（若同时使用 Claude Code，根 `CLAUDE.md` 写单行 `@AGENTS.md` 保持单源）。
2. **只改第 5 节（登记清单）**：登记知识根目录、实际启用的目录/工作区与外部维护路径。
3. 把对应的忽略项加入项目 `.gitignore`：
   - **通用必加**：`.tmp/`、`.superpowers/`
   - **游戏项目必加**：`.art/`（未定稿美术/音频/骨骼中转区）、`*.blend1`；Godot 加 `.godot/`（并在扫描树内非资产目录放空文件 `.gdignore`，**切勿忽略 `*.uid` 和 `*.import`**）；Cocos 加 `library/`、`temp/`、`local/`、`profiles/`、`build/`（**切勿忽略 `*.meta`**）。
4. 按所选规格建立索引入口（小型/游戏建 `docs/000_index.md`；大型/平台建 `docs/00-项目概述.md` 与各启用子目录的 `README.md`）。
5. 提交。后续所有 AI session 会自动按第 1 节起手检索、按第 6 节收尾自检。

## 核心模型：产物分层与边界

| 层 | 落点 | 判定 | 典型 |
|---|---|---|---|
| **1. durable** | `docs/`（以及游戏正式运行时 `assets/`） | 任务结束后仍长期有效，未来 session 反复查阅 | 总纲、ADR、模块设计、工作包验收台账、排错手册 |
| **2. working** | 第 5 节**已登记**的工作区 | 由 skill/workflow 托管的阶段性产物 | `superpowers/{specs,plans,notes}/`、`.superpowers/`（gitignore）、游戏 3D 源工程 `models/` |
| **3A. ephemeral（游戏艺术中转）** | `.art/`（必 gitignore，不进引擎扫描） | 未定稿/原始美术、音乐、音效、骨骼源工程 | `.art/{refs,concepts,raw_sprites,rigs,audio,branding}/` |
| **3B. ephemeral（通用临时产物）** | `.tmp/`（必 gitignore） | 本 session 消化完即扔 | grep 缓存、临时脚本、截图录屏、子代理草稿 |

**关于大型项目 `docs/tasks/WPxxxx/` 任务卡包与 `superpowers/plans/` 的关系**：
- `docs/tasks/WPxxxx/` 是**第 1 层持久任务卡包**：`WPxxxx/README.md` 统筹一期里程碑或长期专题（Phase 分层依赖图、允许修改路径表、交付短 SHA 索引，单包上限 ≤30 卡，满额封包并双向互链），`T-WPxxxx-nnn-<简述>.md` 定义单张卡的契约边界、允许修改路径、验收标准、验证命令与最终执行记录，不写函数签名和逐行步骤；未拆卡待办与延后 Minor 统一落 `docs/tasks/backlog.md`；
- `superpowers/plans/` 是**第 2 层单卡施工详图**：开工某一张具体卡片（`T-WPxxxx-nnn`）时，精确到文件路径、接口签名、TDD 失败测试与 RED→GREEN 步骤；该卡完工后把结果与短 SHA 回填至对应卡片与 `WPxxxx/README.md`。两者上下游互补、零重复。

## 五条容易被低估的防腐规则

- **索引强制同步** —— 新增/删除/改名文档，同一次改动内必更索引（扁平 `000_index.md` 或分层子目录 `README.md`）。
- **编号永不重排** —— 撞号时后来者顺延。重排会让所有外部引用集体失效。
- **只写代码里读不出来的东西** —— 函数签名、目录树、依赖清单一律不写进 `docs/`。
- **一文一事** —— 一篇文档只讲清一件事；提到别处已讲清的内容，写一句话加相对链接，不复述。
- **过程代码不进 `docs/`** —— 实现草稿、代码样例、伪代码留在第 2 层工作区；`docs/` 只用文字、表格、图讲结构、边界与理由（仅外部协议、踩坑最小复现、运维命令三类允许 ≤15 行脱敏片段）。

## 文件结构

```text
docwell/
├── README.md            # 本文（选型指南与快速上手）
├── docwell.md           # 默认入口（等价于 presets/small.md，向后兼容）
├── presets/
│   ├── small.md         # 小型项目规格（扁平索引版）
│   ├── platform.md      # 大型 / 平台项目规格（分层 ADR + Design + WP Tasks 版）
│   └── game.md          # 游戏型项目规格（.art/ 隔离 + Godot .gdignore/.uid + 策划表分工版）
└── LICENSE
```

## License

MIT
