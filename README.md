# aaron_skills

WorkBuddy Agent Skills 集合：把研发、产品与文档工作中反复用到的流程，固化成可被智能体直接调用的标准化技能包。

<div align="center">

![平台](https://img.shields.io/badge/平台-WorkBuddy-blue)
![技能数](https://img.shields.io/badge/skills-5-green)
![版本](https://img.shields.io/badge/version-TODO-lightgrey)
![许可证](https://img.shields.io/badge/license-see%20per%20skill-orange)

</div>

> 📷 截图位（待补充）：建议将核心用法截图存放于 `docs/images/`，并在此处用相对路径引用（示例：`![核心用法](docs/images/overview.png)`）。当前工作空间无此目录，故只留占位，不插入死链。

---

## 目录

- [项目简介](#项目简介)
- [核心功能](#核心功能)
- [环境要求](#环境要求)
- [安装步骤](#安装步骤)
- [运行与构建命令](#运行与构建命令)
- [基本用法](#基本用法)
- [目录结构](#目录结构)
- [配置说明](#配置说明)
- [注意事项](#注意事项)
- [FAQ](#faq)
- [贡献](#贡献)
- [许可证与时效](#许可证与时效)

---

## 项目简介

本仓库是 Aaron 的 WorkBuddy 技能集（`aaron_skills`），面向**研发负责人、产品与架构师**，把"技术文档编写、项目产品介绍、技术开发合同认定改写、在线课程自动学习、产品界面原型绘制"等高重复度工作封装为 **Agent Skill**——每个技能以 `SKILL.md` 为核心，附带脚本、参考规范或资源模板，由智能体按既定流程驱动执行。

它不是可编译的软件工程，而是**提示词流程 + 轻量脚本**的知识资产集合，共同纪律是：**内容可追溯、信息不编造、关键节点需人工确认**。

## 核心功能

| 技能目录 | 定位 | 主要产出 / 能力 |
|---|---|---|
| `writing-tech-docs` | 标准化技术文档编写 | 8 阶段串行流程，从会议纪要、需求矩阵、标书等多源素材产出 PRD / SRS / 概要设计 / 详细设计；含置信度标记、交叉核对、需求追溯、图表草图预审。自带完整 README |
| `project-intro-writer` | 项目产品介绍撰写 | 三段式中性产品介绍 `readme.md` + 「待补充事项与资料来源」配套文件；附带目录扫描与 Office 文本提取脚本 |
| `tech-contract-recognition-rewrite` | 技术开发合同认定改写 | 将偏开发视角的合同/方案改写为成果导向、可通过技术合同认定的文本，核心是第一条四款（目标、内容、方法和路线、指标参数） |
| `kylinos-kyca-course-learner` | 麒麟 KYCA 课程自动学习 | 通过 chrome-devtools MCP 驱动已登录浏览器，自动推进 `inst.kylinos.cn` 任务课程；PDF 滚到底触发完成、视频 1x 真实时间播放并续播、习题逐题解析后询问是否代答 |
| `prototype-design` | 产品界面原型绘制 | 逐页绘制高保真 UI 原型 / 线框图 / 交互稿；"先定全貌 → 选页 → 先写方案确认后再画"三步工作流 + 控件唯一实例/拷贝复用铁律；Pencil（pen.dev 新版 / 老版双轨）为主、HTML 单文件回退；产出 PNG 位图 + `.pen`/`.html` 源 + 页面方案 |

## 环境要求

| 依赖 | 要求 | 用途 |
|---|---|---|
| WorkBuddy（Agent Skills 运行环境） | [版本待补充] | 加载并触发全部技能 |
| Python 3.x | [最低版本待补充] | 运行 `project-intro-writer` 的两个脚本 |
| Python 标准库 | 内置 | `scan_project.py` / `extract_office.py` 的 docx/pptx/xlsx/drawio 解析（zipfile + 正则，零第三方依赖） |
| PyMuPDF（`pymupdf`） | 可选 | `extract_office.py` 解析 PDF 时优先使用，缺失时脚本会提示安装 |
| chrome-devtools MCP 连接器 | 需已连接并授权 | 仅 `kylinos-kyca-course-learner` 需要，用于驱动浏览器 |
| Chrome 浏览器（目标站点处于登录态） | 用户自行打开并登录 | 仅课程自动学习技能需要 |
| Pencil MCP 工具（`mcp__pencil__*`） | 可选；pen.dev 新版为主路，Pencil 2.0.3 老版兼容 | 仅 `prototype-design` 需要，用于绘制并导出 `.pen` 原型；实测不通则回退 HTML |
| 现代浏览器 | 用于查看 HTML 原型 | 仅 `prototype-design` 回退路径需要 |

> 说明：上表中标注 `[待补充]` 的版本号在工作空间内无据可查，请使用前确认并替换。

## 安装步骤

这些技能是 WorkBuddy 技能包，无需编译；安装即"放到 WorkBuddy 的技能加载路径"。目标路径需按你的实际配置替换：

```bash
# 1) 获取仓库
git clone https://github.com/andy1219111/aaron_skills.git
cd aaron_skills

# 2) 按需将单个技能目录复制到 WorkBuddy 技能加载目录
#    用户级：~/.workbuddy/skills/    ｜ 项目级：<工作区>/.workbuddy/skills/
cp -r writing-tech-docs [WorkBuddy技能加载目录]/

# 3) 若使用课程自动学习技能，先在 WorkBuddy 中连接 chrome-devtools 连接器；
#    若使用项目介绍技能，确认本机有 Python 3：
python --version
```

> 仓库地址已按当前 `origin` 补实（HTTPS 形式；亦可使用 `git@github.com:andy1219111/aaron_skills.git`）。仅 WorkBuddy 技能加载目录为占位符，请以你的实际配置替换。

## 运行与构建命令

**无构建步骤**：本仓库不含源码编译或打包流程。所谓"运行"有两种方式——在 WorkBuddy 中触发技能，或直接调用随附脚本。

直接调用脚本（位于 `project-intro-writer/scripts/`）：

```bash
# 扫描项目资料目录：输出结构树 + 关键文件分档清单
python scan_project.py <项目目录> [--depth N] [--no-tree]

# 提取文档纯文本：单个或批量
python extract_office.py <文件> [--max-chars N] [--slides N]
python extract_office.py <文件1> <文件2> ...
```

参数说明（`scan_project.py`）：

| 参数 | 含义 | 默认值 |
|---|---|---|
| `<项目目录>` | 待扫描的资料目录路径 | 必填 |
| `--depth N` | 结构树展开深度 | [待确认] |
| `--no-tree` | 不输出结构树 | 关闭 |

参数说明（`extract_office.py`）：

| 参数 | 含义 | 默认值 |
|---|---|---|
| `<文件>` | 一个或多个待提取文件 | 必填 |
| `--max-chars N` | 单文件输出最大字符数 | [待确认] |
| `--slides N` | 最多提取的幻灯片页数 | [待确认] |

## 基本用法

在 WorkBuddy 中通过技能引用或自然语言触发（示例）：

```
@skill:"writing-tech-docs"     用会议纪要和 SQL 写一份需求规格说明书
@skill:"project-intro-writer"  为 <项目资料目录> 写一份产品介绍
@skill:"tech-contract-recognition-rewrite"  按认定要求改写这份技术开发合同第一条
@skill:"kylinos-kyca-course-learner"  帮我推进这个课程任务：<taskCourse 链接>
@skill:"prototype-design"  按这个页面清单逐页画出原型：<页面清单/要素框架>
```

各技能的能力边界与触发词，以对应 `SKILL.md` 头部的 `description` 字段为准。

## 目录结构

```text
aaron_skills/
├── README.md                                  # 本文件（仓库总览）
├── writing-tech-docs/
│   ├── SKILL.md                               # 8 阶段文档编写方法论（英文）
│   └── README.md                              # 该技能独立说明（含徽章、目录、版本日志）
├── project-intro-writer/
│   ├── SKILL.md                               # 三段式产品介绍撰写流程
│   ├── scripts/
│   │   ├── scan_project.py                    # 项目资料目录扫描与分档
│   │   └── extract_office.py                  # docx/pptx/xlsx/pdf/drawio 文本提取
│   ├── references/
│   │   ├── evidence-playbook.md               # 各类证据源定位与读取要点
│   │   └── writing-guide.md                   # 撰写细则与措辞纪律
│   └── assets/
│       ├── readme-template.md                 # 产品介绍正文模板
│       └── pending-info-template.md           # 待补充事项与资料来源模板
├── tech-contract-recognition-rewrite/
│   ├── SKILL.md                               # 技术合同认定改写流程
│   └── references/
│       ├── checklist.md                       # 交稿前自检清单
│       └── formulas.md                        # 句式模板库与措辞转换表
├── kylinos-kyca-course-learner/
│   ├── SKILL.md                               # 课程自动学习主流程
│   └── references/
│       ├── pdf_scroll.js                      # PDF 滚到末页触发完成的页面内脚本
│       └── video_runner.js                    # 视频 1x 播放 + 重置续播运行器
└── prototype-design/
    ├── SKILL.md                               # 原型绘制三步工作流 + 四条铁律
    ├── assets/
    │   └── template-企业后台风.html           # 默认风格模板（HTML 回退路径）
    └── references/
        ├── 控件注册表-模板与用法.md           # 控件唯一实例/拷贝复用的注册表机制
        ├── 组件规格与状态映射.md              # 像素级规格、状态色映射、列宽算法
        └── pencil-踩坑与写法.md               # Pencil 新版/老版双轨 API 对照与踩坑
```

## 配置说明

技能行为由各目录 `SKILL.md` 顶部的 YAML frontmatter 配置，已观察到的字段：

| 字段 | 含义 | 示例 |
|---|---|---|
| `name` | 技能标识，通常与目录名一致 | `writing-tech-docs` |
| `description` | 触发条件与用途说明，决定何时被调用 | 见各 `SKILL.md` 头部 |
| `license` | 该技能许可证 | `kylinos-kyca-course-learner` 标注 `MIT` |
| `agent_created` | 是否为智能体创建 | `true` |
| `allowed-tools` / `disable` | 工具白名单 / 是否禁用 | 见 `kylinos-kyca-course-learner` |

脚本侧无独立配置文件，全部通过命令行参数控制（见"运行与构建命令"）。`writing-tech-docs` 自带 `README.md`，其版本日志与贡献说明以该文件为准。

## 注意事项

- **真实性纪律**：`project-intro-writer` 与 `writing-tech-docs` 要求每个结论可溯源到原始素材；信息缺失一律标 `[TODO]` / `[待补充]`，严禁编造。
- **人工确认节点**：`writing-tech-docs` 的素材盘点、模板选择、大纲、图表草图需用户确认；`project-intro-writer` 一次只处理一个项目；`tech-contract-recognition-rewrite` 逐款改写、一次一款。
- **课程自动学习的硬约束**：浏览器必须由用户自行打开并登录；视频须 1x 真实时间播放（倍速会因服务端封顶导致进度不足）；习题默认由用户自行作答，仅在用户明确同意后才代为勾选提交。
- **合规与边界**：`kylinos-kyca-course-learner` 仅用于你本人有权限访问的课程，请遵守平台使用条款。
- **原型绘制的硬约束**：`prototype-design` 必须先写页面方案、用户确认后才可动画布；同类页面（新增/编辑、列表/空态等）要成对通盘改；同名字段跨页同规格；控件全站只定义一次、后续只拷贝。Pencil 可用性以工具实测为准（先试 `get_app_state`，再试 `get_editor_state`），不可用才回退 HTML 并明示。
- **编码说明**：原根目录 `README.md` 为 UTF-16 单行星号标题（`# aaron_skills`），本文件以 UTF-8 重写。
- **占位符**：文中 `[待补充]`、`[待确认]`、`[WorkBuddy技能加载目录]` 等均为未能从工作空间确认的信息，使用前请替换，不要当作事实（仓库地址已按 `origin` 补实）。

## FAQ

**Q1：这些是可以直接运行的软件吗？**
A：不是。它们是 WorkBuddy Agent Skill（提示词流程 + 轻量脚本），需在 WorkBuddy 中触发；只有 `project-intro-writer/scripts/` 下的两个 Python 脚本可独立命令行调用。

**Q2：课程自动学习为什么不能用倍速刷视频？**
A：服务端按"累计墙钟 × 约 1.25"封顶记录播放进度，倍速会让内容播得太快、墙钟太短，进度反而不足（技能文档实测 3x 只记到 37%），需 1x 重看。

**Q3：`extract_office.py` 报缺少模块？**
A：核心解析零依赖；仅处理 PDF 时优先用 PyMuPDF，缺失时执行 `pip install pymupdf` 即可。

**Q4：许可证怎么看？**
A：按技能分别看 `SKILL.md` 的 `license` 字段：`kylinos-kyca-course-learner` 标注 MIT，`writing-tech-docs` 的 README 声明 MIT；其余技能头部未标注，根目录无 LICENSE 文件——统一口径 [待补充]。

**Q5：画原型一定要装 Pencil 吗？**
A：不一定。`prototype-design` 绘制前会实测 Pencil 工具连通性：可用则走 Pencil（pen.dev 新版主路 / 2.0.3 老版兼容）导出 PNG + `.pen`；实测不通则回退 HTML 单文件方案，并向你明示。不要用插件列表判断可用性，以实测为准。

## 贡献

欢迎提交 Issue / PR 完善技能流程、补充模板与修正踩坑记录：https://github.com/andy1219111/aaron_skills/issues 。当前仓库无 `CONTRIBUTING.md`（贡献规范 [待补充]）。提交时请保持"可追溯、不虚构、流程有序"的核心原则。

## 许可证与时效

各技能许可证见上文 FAQ 与各自 `SKILL.md`；仓库级统一许可证 [待补充]。

> 最近更新：2026-12-15（新增 `prototype-design` 技能，依当前工作空间内容更新）。
