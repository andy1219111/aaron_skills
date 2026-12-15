# Pencil 绘制踩坑与写法（MCP 工具 · 双轨兼容）

> 使用 `mcp__pencil__*` 工具绘制时的关键约束。这些坑一旦踩中会出白图/空图/错位，必须规避。
> **两代 API 并存**：`.pen` 桌面端已从「Pencil 2.0.3（老版）」升级为「pen.dev（新版）」，函数名/工具名/文档结构都变了。**先判版本、再选写法**（见 §0.1）。本文双轨并行：**新 = pen.dev（主路）**，**老 = Pencil 2.0.3 及之前（兼容）**。
> 最后校准：2026-12-15（pen.dev 新工具集双轨重写；DBE 全产品原型收尾，§2.7 澄清 + §2.9~§2.13）。
> 前次校准：2026-12-14（PG-10 首页仪表盘 v0.5 全 MCP 重做）。
> 再前：2026-12-06（D-42 弹窗实战，§2.5 复制帧 ID 重复、§2.6 导出失败判级）。

## 0. 🔴 先判版本 · 双轨 API 对照

### 0.1 怎么判用哪套（开工第一件事）

调一次 `mcp__pencil__get_app_state`（新版才有）或 `mcp__pencil__get_editor_state`（老版才有）：

- **有 `get_app_state`（返回打开的文档 uri 列表）→ pen.dev 新版** → 走「新」列，改画布用 `execute`。
- **只有 `get_editor_state`（活跃编辑器单文档）→ Pencil 老版 2.0.3 及之前** → 走「老」列，改画布用 `batch_design`。
- 两者都连不上 → 进程/桥问题，按 §2.6、并见 SKILL.md「环境预检」。

### 0.2 工具与函数对照

| 做什么 | pen.dev 新版（主路） | Pencil 老版（兼容） |
|---|---|---|
| 拿打开文档 | `get_app_state()` → `{uri}` | `get_editor_state()` |
| 改画布 | `execute(uri, input)` | `batch_design(filePath, operations)` |
| 读 schema/文档 | `read_skill()` 读 `pen-schema.md`/`execute.md` | `get_editor_state({include_schema:true})` 返回 |
| 插入节点 | `Insert(parent, nodeData)` | `I(parent, props)` |
| 复制节点 | `Copy(path, parent, nodeData)` | `C(path, parent, props)` |
| 更新属性 | `Update(path, data)` | `U(path, props)` |
| 移动/删除/替换 | `Move` / `Delete` / `Replace` | `M` / `D` / `R` |
| 查布局/裁切 | `Get(id, visit)` + `ctx.problems`/`ctx.bounds` | `snapshot_layout(id)` |
| 截图/导出 | `TakeScreenshot` / `Export`（execute 内） | `export_nodes` / `get_screenshot` |
| **写盘保存** | **`save(uri)` 显式工具** | 无显式保存，靠 autosave（见 §2.9 注意） |
| 文档根 | 根是 **pages**：`Pages()` 取激活页，`Insert(document,{type:"page"...})` 建页 | 根下是**顶层 frame** |
| 建新页 | `Insert(document,{type:"page",name:"..."})` | 无 page 概念 |
| 找空位 | `FindEmptySpace(pageId,{width,height,direction,padding})` → `{x,y,parentId}` | `find_empty_space_on_canvas` |
| 图标 | 节点 `icon`（`library`/`icon`） | `icon_font`（`iconFontFamily`/`iconFontName`） |
| 描边宽 | `strokeWidth` | `stroke.thickness` |

> 两代都支持：`Insert/Copy/Update/Move/Delete/Replace` 这套**函数名在新版生效**；老版用单字母简写 `I/C/U/M/D/R`。**函数语义一致**——节点树、flex 布局、`fill_container`、`textGrowth`、`viewBox` 等规则两版通用（下文 §2~§9 与 API 无关的坑**两版都适用**）。

### 0.3 pen.dev 新版独有的几点（写新版时必看）

- **`execute` 是一次性 JS 片段**：可写 `for`/`const`/模板串，但**变量不跨 `execute` 调用**（要持久用「无 `let/const` 赋值」如 `pageId=Pages().find(p=>p.isActive).id`）。出错**整批回滚**；报错后**用 `edits` + `editId` 修补**，别重发整段。
- **函数集**：除上表外还有 `Pages()`、`Selection()`、`Get`、`GetVariables`/`SetVariables`、`Print`、`TakeScreenshot`、`Export`、`ReadAsset`/`WriteAsset`/`EditAsset`、`Generate`。
- **`Print(...)`** 把值打进本次 execute 响应——**这是新版的"读"手段**（替代了 `snapshot_layout` 的逐层查看，比如 `Get(id,(n,c)=>Print(n.name,c.bounds.width,c.problems))`）。
- **`ctx.problems`** 是 `"partially clipped"|"fully clipped"`——新版查裁切的新写法。
- **节点必填 `name`**：`Insert` 返回 name→id 映射；别给 frame 和它的 text 起同名。
- **`Get` 读节点**：`Get(id,{depth})` 读子树；`Get(id, visit)` 遍历；无 visit 的全文档读被禁止（会 Dump 整个文档）。
- **`script`/`shader`/`Generate`** 是 pen.dev 新能力（AI 出图、SVG、脚本绘图、shader 材质），老版没有——按需用，别过度。
- **`save(uri)`**：新版显式保存。昨天「autosave 不可靠」那个坑，在新版用 `save` 一次性解决（§2.9 有说明）。

> **正文约定**：§2~§9 里历史案例保留旧简写 `I()/C()/U()` 等；**实操按你判定的版本套 §0.2 对应列**。与 API 无关的规则（gap 数、裁切、id 定位、copy 语义）对两版同样生效。

## 1. 前置与可用性判定

- **先判版本**（§0.1）：有 `get_app_state` 即 pen.dev 新版 → `read_skill()` 读 `pen-schema.md`/`execute.md`，用 `execute`；只有 `get_editor_state` → 老版 Pencil，用 `batch_design`。
- 画板统一用一个 `.pen`，按页开新帧。放新帧前用 `FindEmptySpace`（新）或 `find_empty_space_on_canvas`（老）找空位，避免叠在已有帧上。
- **可用性以工具实测为准**（`get_app_state` / `get_editor_state` 能不能返回），不要用 `list_installed_plugins` 判断——Pencil 可能不在该列表里但工具完全可用，据此回退会白画一遍。

## 2. 父节点引用铁律（最重要，白图的头号原因 · 两版通用）

> **新版 pen.dev**：`execute` 是一次性 JS 片段，**局部变量不跨调用**——`Insert` 返回的临时变量名下一批就失效，跨批挂子节点必须用**真实 node id 字符串**（首次 `Insert` 返回的 id，或 `Get` 查回）。
> **老版 Pencil**：binding 名（`I()` 的返回值）只在同一个 `batch_design` 调用内有效，下批用 binding 名当父节点会把节点挂到 document 顶层成游离帧。

- **跨调用挂子节点时，父节点必须用「真实存在的 frame/node ID」，不能用上一批插入返回的临时名（老版 binding 名 / 新版局部变量名）。**
  - （老版）binding 名只在**同一个** `batch_design` 调用内有效。下一次调用里写 `I("binding名", …)`，Pencil 找不到父节点，会把节点挂到 **document 顶层**成游离节点。
  - 表现（老版）：`snapshot_layout` 里这些帧出现在画布 `x:0,y:0`，与根帧（如 `x:4291,y:0`）完全脱离；`batch_get(根帧)` 显示根帧**没有 children**。
- **修复**：新版 `Move("游离帧ID","根帧ID",index)` / 老版 `M("游离帧ID","根帧ID",index)` 搬回根帧，按顺序排 index（顶栏 0、body 1）。
- **正确做法**：第一批建根帧拿到**真实 ID**（从返回的 name/binding→id 映射读出，或 `Get`/`snapshot_layout` 查），**后续批次全用这个 ID 字符串作父节点**（新版可用无 `let/const` 赋值持久化，但更稳的是直接写死拿到的 id）。

## 2.5 【最高频事故】复制帧导致全站节点 ID 重复

**`C()` 复制一个顶层帧 = 复制它内部的全部子节点，包括它内嵌的整页。**

于是同一个「逻辑节点」在画布上存在 N 份。典型场景：把主页面帧复制一份改成弹窗帧，弹窗帧里那个"背景页面"和主页面的节点**名字完全一样、内容完全一样**，只有 ID 不同。

### 事故实录（2026-12-06，浪费 20 分钟）

D-42 弹窗帧 `TMbgs` 是从 PG-25 主页面 `cMvdI` 复制来的。要改「表格第 5 行」的按钮：

| 哪一份 | 完整路径 | 是否目标 |
|---|---|---|
| 主页面真表格 | `cMvdI / 24vCf / GehNd / o7MMU / dcOdQ / **f0Y0Q**` | ✅ |
| 弹窗下垫着的背景页 | `TMbgs / 6x6dA / v4DGZ / QGsSB / HltNd / **Uqsw0**` | ❌ 被遮罩盖着 |

按"第 5 行"去猜，命中了 `Uqsw0`。改完导出**整帧看不出变化**，又误以为是导出缓存，来回试了十几个回合。

### 铁律

**禁止凭「第几行 / 什么名字」直接猜 ID 去改（新版 `Update`/老版 `U()`）。**

两种正确定位方式：

**方式 A · 从页面帧根节点往下逐层查**
```
（老版）snapshot_layout(parentId=页面帧ID, maxDepth=2) → 找到 body 的 ID → 逐层走到目标行
（新版）Get(页面帧ID, (n,c)=>Print(n.name, n.id)) 遍历找到目标节点的 id
```
多花几次调用，但一定对。

**方式 B · 直接读 `.pen` 的 JSON（更快）**

`.pen` 是**纯 JSON**（首字节 `{\n`），可以直接解析后搜内容，一次列出全部同名节点的完整路径：
```python
import json
d = json.load(open('xxx.pen', encoding='utf-8'))
def walk(n, path=()):
    yield path, n
    for c in n.get('children') or []:
        yield from walk(c, path + (n.get('id'),))
for top in d['children']:
    for path, n in walk(top):
        if n.get('type') == 'text' and n.get('content') == '要搜的文字':
            print(path, n.get('id'))
```
实测这一次搜出 **6 处**同名文本，分布在 `V7372` / `XICh6`（旧副本）、`cMvdI`（真）、`TMbgs` / `tPm9X` / `g7y95`（弹窗各帧）——比在画布上一个个点快十倍。

### 改完怎么判断有没有改对（三步，必须按顺序）

1. **单节点导出**那个元素 → 内容对不对？对 → 数据层没问题，进第 2 步
2. **整帧导出** → 目标帧里有没有变？
3. **单节点对、整帧没变 = 改错了节点，不是缓存。**

> 这条判断顺序能省大量时间。先单节点导一次，就能把"缓存问题"和"改错节点"分开——两者的处理方式完全相反。

## 2.6 导出失败的判级（别自己硬试）

### 先分清三种失败

| 报错 | 含义 |
|---|---|
| `Failed to export an image` | 渲染失败 |
| `Aborted(). Build with -sASSERTIONS` | 渲染进程崩 |
| `Unable to encode the image during export` | 编码失败 |

### 判级：是节点问题，还是应用状态问题？

**关键判据：拿一个「本来就该能导出」的节点试。**

- 单节点（如 520×56 的头部、944×72 的行）**能导** → 节点属性没问题
- 整帧 / 大尺寸节点**导不出** → 大概率是尺寸相关的渲染问题
- **连历史帧（上一轮还能导的）也导不出** → **确定是渲染进程状态问题，不是本次新增节点的错**

### 处置：最多试 2 次就停手，请用户重启 Pencil

2026-12-06 实测：导出连续失败十几次，试过换输出目录、`scale` 1/2、jpeg/webp、按 header/body/footer 分块导、触发重绘——**全部无效**。用户重启 Pencil 应用后**立刻恢复**。

```
✅ 正确：失败 → 单节点试一次判级 → 判定是应用状态 → 请用户重启
❌ 错误：失败 → 换目录 → 换 scale → 换格式 → 分块导 → 试十几次（白耗 20 分钟）
```

### 整段掉线的形态

```
failed to connect to running Pencil app: desktop after 3 retries:
WebSocket not connected to app: desktop
```

此时所有工具 **全部**连不上（老版 `get_editor_state`/`snapshot_layout`/`batch_design`；新版 `get_app_state`/`execute`/`save`）。检查办法：`tasklist | grep -i pencil` / `Get-Process Pen` 看进程在不在、`netstat` 看有没有监听端口。进程在但没端口 = 应用侧 MCP 服务没起来，**只能重启应用，助手侧无解**。新版（pen.dev）首次启动可能有多进程（`Pen` 主窗口 + 若干子进程），重启要确保连后台进程一起退干净再开。

## 2.7 `I()` / `Insert()` 渲染能力（已实测澄清，勿再当"不渲染"处理）

**结论（2026-12-15 实测确认）**：`Insert()`（旧称 `I()`）在**空白新文档里从零建带 flex 布局的帧，能正常渲染**。实测：新建空文档 → `Insert(document, {layout:"vertical", width:400, height:200, ...})` 建整帧 + 子卡片 → 导出 PNG **非空白率 99%**（header/卡片/背景全部渲染）。

**历史"`I()` 不渲染"现象（2026-12-14 PG-35 阶段）今天无法复现**，大概率是当时旧版 Pencil 的偶发 bug 或某个特殊属性触发，不是 `Insert()` 本身的固有问题。**不必再把它当坑规避**——正常画就是了。

**真正要警惕的，是这次实测同时发现的 API 升级**（见 §0）：

- 旧简写 `I()/C()/U()/M()/D()/R()` → 新函数 `Insert()/Copy()/Update()/Move()/Delete()/Replace()`
- `batch_design` 参数 `operations` → `input`
- schema `2.10` → `2.14`；`icon_font` 节点 → `icon` 节点

> 旧简写在新版是否仍兼容未确认（中途连接断开），以**新函数名**为准写 skill 示例最稳。

### 连带坑（`Copy()` 复制时的两条，仍然有效）

- `Copy()` 一个带 `enabled:false` 的节点（如已隐藏的下拉箭头、已禁用的容器），会把**整块**复制成不可见 → 复制后必须 `Update(..., {enabled:true})`，或用 `Replace()` 整体替换。
- `Copy(节点, 另一个父)` **跨父级**复制时，可能生成 `type:"ref"` 而不是副本（表现为侧栏里多一个 `ref` 节点）。**同父级内复制最稳**：要挪到别处，先在原父级 `Copy()`，再 `Move()` 移过去。

## 2.8 整帧复制的副作用：侧栏会丢项并错序（2026-12-14）

`C(整帧, document)` 复制后，**侧栏常丢 1~2 项、分组标题丢失、「首个菜单项」被挤到末尾**。复制完必须：

1. `batch_get(新帧侧栏)` 核对**项数与顺序**；
2. 缺分组标题 → 从同侧栏 `C()` 一个已有标题节点，`M()` 插回 index 1；
3. 缺菜单项 → 从另一帧的相同菜单项 `C()`（跨帧复制会退化成 `ref`，需再 `C()` 一次到同父级内）；
4. 最后用几何核对或整页导出**核一遍再交付**（老版 `snapshot_layout`；新版 `Get`+`ctx.problems`），不要相信"复制过来应该没问题"。

## 2.9 磁盘落盘延迟 / `save`（老版坑，新版已解）

> **pen.dev 新版（主路）**：有显式 **`save(uri)`** 工具，收尾直接调它把内存态写进磁盘——本节问题在新版不存在。
> **老版 Pencil 2.0.3（兼容）**：无显式 save，autosave 不可靠，按下面处理。

**老版现象**：`batch_design` 只改 Pencil **内存**，磁盘 `.pen` 文件**不会立即更新**——autosave 有延迟（几秒到几十秒，甚至迟迟不触发）。

**后果**：改完直接读磁盘 JSON，看到的是**旧内容**，误以为"改动丢了/没生效"，甚至用脚本重写磁盘把内存态覆盖回退。

**老版正确做法**：
1. **判断以 `snapshot_layout` 为准**（读的是内存真实态），不要读磁盘 JSON 去验证刚做的改动。
2. `ls` 的 mtime、直接 `json.load` 磁盘文件，都只能证明"落盘到哪一版"，不能证明"当前内存是什么"。
3. 要确认磁盘落盘，就 `sleep 几秒` 后重查，或干脆请用户在 Pencil 里 `Ctrl+S`（唯一可靠落盘）。
4. **老版 MCP 无显式 save 工具**，autosave 时机不受助手控制——收尾交付时提醒用户存盘。

## 2.10 `open_document` 同路径复用内存实例（仅老版）

- 仅老版 `open_document` 有这坑：对**同一路径**再 `open_document`，Pencil 返回的是**内存里的旧实例**，磁盘上的改动不会体现；有时甚至返回"文档为空"（顶掉当前内存）。
- **换一个从来没打开过的新文件名**才能强制重新加载磁盘内容。
- 教训：不要靠反复 open 同一路径来"刷新"，也不要 `open_document` 去验证脚本改的磁盘——那是上个会话/脚本产物的验证手段，本会话画的内容走 `snapshot_layout`。
- **pen.dev 新版**没有 `open_document`：文档用 `file://uri` 定位、`get_app_state` 列出——不存在"同路径复用内存实例"这回事。

## 2.11 尺寸与属性的硬限制（两版一致，写错即整批回滚）

| 错误写法 | 正确写法 |
|---|---|
| `width:"fill_container"` 写成 `width:"#fill_container"` | 去掉 `#`，就写 `"fill_container"` |
| `width:"82%"`（百分比） | 不支持百分比；进度条填充用**固定像素**或 `fill_container` + 外层定宽 |
| `ellipse` 加 `cornerRadius` | ellipse 无 cornerRadius 属性，直接删（会报 `unexpected property`） |
| `text` 写 `padding` | text 不支持 padding（见 §5） |

> 任一条写错，`batch_design`（老）/ `execute`（新）都**整批回滚**并带 `Invalid properties` 报错。报错信息里就有"哪个字段非法"，按提示改即可，别整批靠猜。新版 `execute` 报错后**用 `edits` + `editId` 修补**，别重发整段。

## 2.12 矢量曲线 / 面积图（path 节点）

Pencil 支持 `type:"path"` 节点，`geometry` 放 SVG path 字符串，可画折线图与面积图（PG-10 首页的 CPU/内存曲线就是用它画的，不用矩形柱拼）。

- **折线**：`geometry` 为 `M x0 y0 L x1 y1 L ...`（连续采样点），`stroke:{thickness, cap:"round", join:"round"}` 上色。
- **面积图**：同一 path 串**闭合到图表底部**——`... L lastX baselineY L 0 baselineY Z`，再 `fill` 上浅色。折线叠加在同坐标轴、面积之上。
- **坐标归一**：geometry 的坐标是 path 节点自己的 viewBox，最终会被拉伸到节点 width/height。计算采样点时先按目标容器宽高算出 `y = height − height×值/100`，再整体平移到 `ymin=0`；面积图的 `baselineY = height − ymin`。
- **位置**：path 节点的 `x/y` 相对父容器（父若 `layout:none` 则必须显式给 x/y，否则贴左上角）。
- **折线图（非面积）可点下钻**是伪需求：path 一片，点不到具体采样点——实时指示曲线就别做交互。

## 2.13 几何自算的 gap 陷阱（横向整栏挤出的高频根因）

横向一栏「N 个块 + (N−1) 条分隔竖线」共 `2N−1` 个子项，**gap 数 = 子项数 − 1 = `2N−2` 个**，不是 `N−1` 个——每个块左右都有 gap，竖线也占一个子项位。

- 例：4 块 + 3 条竖线 = 7 个子项 = **6 个 gap**，不是 3 个。按 3 个算，整栏宽会多出 `gap×3`，把最后一列挤出卡片（`partially/fully clipped`）。
- 这类错单看截图不出来，必须**手算「块宽之和 + 竖线宽之和 + gap×(子项数−1)」≤ 可用宽**，再叠加几何复算（新版 `Get`+`ctx.bounds`；老版 `snapshot_layout`）。
- 高度同理：`padding上下 + 行高×N + gap×(N−1)`，容器定高小于它必 clipped。


## 3. 节点操作写法（两版函数语义一致，名字见 §0.2）

- **插入**：新版 `Insert(parentId, nodeData)` / 老版 `I(parentId, props)`。**可用、正常渲染**（PG-10 整页从零搭、12-15 空文档实测均确认，详见 §2.7）。
- **复制**：新版 `Copy(源, 目标父, nodeData)` / 老版 `C(源, 目标父, props)`。`descendants` 用被复制节点内部的**相对路径**（如 `"子ID/孙ID"`）覆盖文本。
  - ⚠️ descendants **只改文字，不改 fill**。状态徽标这类「底色+文字」要一起改的，复制后仍需 `Update`/`U` 单独改底色（实测踩到：从"已加密"模板复制出"待加密"行，文字变了但底色还是深蓝）。
  - 复制后子节点拿到新 ID，**不要再用旧 ID 引用**。
- **更新/移动/删除/替换**：`Update`/`Move`/`Delete`/`Replace`（老版 `U`/`M`/`D`/`R`）。
- **读节点（pen.dev 新版专用）**：`Get(id,{depth})` 读子树、`Get(id, (n,c)=>Print(n.name, c.bounds.width))` 遍历打印、`c.problems` 查裁切。老版对应 `batch_get` / `snapshot_layout`。

## 4. 高度与布局

- 根帧高度给**确定值**；`fit_content` 在多层嵌套里会塌成 0。
- 根帧 `layout:"vertical"` 下，直接子节点（顶栏/body）**别用 `fill_container`**，给明确数值（body = 根高 − 顶栏高），否则子节点高塌成 0 渲染黑屏。
- 容器 frame 必须显式设 `layout`（如 body 设 `layout:"horizontal"`），否则内部多栏无法 flex 排列。
- 根帧设 `fill` 背景色（如 `#F5F7FA`），否则导出可能黑底。
- 出现"不在 flexbox 布局里"的告警时，先确认父容器 layout 是否真生效，多数是误报，以导出 PNG 为准。
- ⚠️ **改容器 layout 方向前，先确认子节点有没有绝对坐标兜底**。把横向 flex 容器（子元素靠 flex 流排、无显式 x/y）直接改成 `layout:"vertical"`，所有子元素位置会**整体错乱**且难恢复；改回去 `layout:"horizontal"` 才能复原。要换方向，稳妥做法是整块重建，而不是就地翻 layout。
- ⚠️ **同一容器内反复 `C()`/`M()`/`D()` 会产生错序**：`C()` 复制行时若目标父里已有 `M()` 移过的节点，新行可能继承错误坐标。同一容器要大改，**整卡删除重建、逐行手写 `I()`** 比反复修补更干净。

## 5. 两个必踩的属性限制

- **`text` 节点不支持 `padding`**。需要文字内距时：用外层 `frame` 包住并设 padding，或改用父容器的 `gap` / `alignItems`。写 `text` 的 `padding` 会报错中断整批操作。
- **`fill` / `stroke` 不能用 `null` 清除**。要清除必须用 `R(path, {…})` 重建节点（重建时直接不给这两个属性）。

## 6. 字体与图标

- 字体：`Microsoft YaHei` / `Consolas` 无效；中文用 `Noto Sans SC`，数字/IP 用 `JetBrains Mono`。
- lucide 图标名**按已验证清单取**：
  - 已验证可用：`circle-check`（非 `check-circle`）、`circle-alert`、`list`、`search`、`chevron-down`、`chevron-right`、`alert-triangle`、`unlock`、`circle`
  - **可能不存在**：`clock`、`table`、`lock`（建完必查渲染，缺则换 `circle` / `list` / `unlock` 等近似名）
- 图标建完必须导出看一眼，名字错会静默不渲染（不报错），只看 JSON 查不出来。

## 7. 验证与对齐

> 工具名双轨：**新版 pen.dev** → `TakeScreenshot` / `Export` / `Get`+`ctx.problems`；**老版 Pencil** → `get_screenshot` / `export_nodes` / `snapshot_layout`。规则一致。

- （老版）`get_screenshot` 有缓存，会返回 "Image unchanged"（改了还返旧图）——**不可作准**。
- **用 `export_nodes`（老） / `Export`（新）出 PNG 再看**才准。同 nodeId + 同目录也会缓存，**换输出目录**绕开。
- 半透明填充（遮罩/透明度）渲染不可靠，以导出 PNG 为准。
- **对齐比坐标，不靠肉眼**。新版用 `Get(id,(n,c)=>Print(n.name,c.bounds.width))` 读 `ctx.bounds`；老版用 `snapshot_layout`。肉眼判断"错位"经常是错觉，也经常漏掉真错位。
- **必查 `partially clipped`**：新版查 `ctx.problems`（`"partially clipped"|"fully clipped"`）；老版查 `snapshot_layout` 的 `problems`。文字被裁 1px 肉眼几乎看不出，但确实裁了。原因通常是容器宽 < 图标 + gap + 文字实宽，把容器加宽 2~4px 即可。

## 8. 表格批量生成

- 先建一行「模板行」（含目标状态的底色/徽标），再用 `Copy`（老 `C()`）+ descendants 覆盖文本批量生成**同状态**的行。
- **不同状态必须各建一个模板行再复制**，别从"已加密"模板复制后只改文字——徽标底色、完整性颜色会跟着错。
- 复制后要改底色，先读回复制后的**新 ID 路径**（新版 `Get(copiedId)`；老版 `batch_get`），再 `Update`/`U` 修正。

## 9. 复用既有页面的外围框架（风格统一的关键）

顶栏、侧栏菜单是**产品级一致件**，自绘必然与已有页走样。正确做法是复制：

1. 找同产品已完成的页面帧，读出顶栏与侧栏的真实 ID（新版 `Get` 遍历；老版 `batch_get`）。
2. `Copy(源ID, 目标父ID, {width, height})`（老 `C(...)`）复制进新帧。
3. `Move(复制件ID, 父ID, index)`（老 `M(...)`）调序（顶栏 index 0；侧栏在 body 内 index 0）。
4. **切换菜单选中态**：
   - 新选中项：`fill:#333765` + 左橙条（`stroke:{align:"inside",fill:"#F48521",thickness:{left:3}}`）+ 图标橙 + 文字白/500。
   - 原选中项：用 `Replace`（老 `R()`）重建为非选中态（`fill/stroke` 不能置 null）。
5. 改面包屑文字为当前页名。

> 复制时高度要按目标帧算（如 body 高 = 根高 − 顶栏高），别沿用源页高度，否则底部内容被拉伸挤压。
