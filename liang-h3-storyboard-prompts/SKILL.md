---
name: liang-h3-storyboard-prompts
description: 把已确认的中文短剧剧本与视觉设定拆成 MiniMax H3（海螺）参考生视频的 H3-UNIT 分镜和可整体复制的提示词，覆盖 H3 全部模式（base / first_frame / first_last_frame / reference 六段），以参考生视频为主；支持文戏、高动态武戏、动作迁移（换人复原）、人物设定图四条分支，分镜成稿保持中英文对照格式，动作迁移走扁平结构。用户点名 H3、参考生、六段式、多主体参考、站位锁、口型纪律、武戏高动态、动作迁移、换人复原、100% 复原动作、照这条视频的动作重演、定妆照/四视图或"把这场戏拆成 H3 分镜"时使用；普通分镜走 $short-drama-storyboard，不生成媒体。
license: MIT
---

# H3 参考生视频分镜提示词

把剧本事实、视觉设定与真实参考图编排成可提交给 MiniMax H3 的生成单元。
骨架沿用 `$short-drama-h3-storyboard`：`H3-UNIT-...` 是一份独立 job，内部含一个或多个
`[Shot N]`，最终交付**可整体复制的 H3 正文 + 逐段中文对照**。

参考生视频（`reference` 六段）是主路径；三段模式（base / first_frame /
first_last_frame）与人物设定图（定妆照 / 四视图）作为配套能力同时维护。

## 先选分支

| 用户说 | 分支 | 读哪个文件 |
|---|---|---|
| 分镜 / 镜头 / 对话 / 文戏 / 默认 | **文戏参考生** | [references/h3-reference-guide.md](references/h3-reference-guide.md)，全程走六段 |
| **高动态** / 打斗 / 武戏 / 动作戏 | **武戏参考生** | [references/mode-action.md](references/mode-action.md)，六段壳＋中文动作＋镜头纪律 |
| **动作迁移** / 换人复原 / 照这条视频的动作重演 / `动作迁移 B00·B20·B50·B70·B100` | **动作迁移** | [references/mode-motion-transfer.md](references/mode-motion-transfer.md)，**扁平结构、不写 `[Shot N]`、不写秒数、正文不描述动作** |
| **人物提示词** / 定妆照 / 四视图 | **人物模式** | [references/mode-character.md](references/mode-character.md)，产出是上游参考图 |
| 指定了目标视频模型为 H3 但只有起始帧 / 首尾帧 | 三段模式 | [references/base-modes.md](references/base-modes.md) |

**武戏与动作迁移都带"动作"二字，判定只看一条：用户手上有没有一条要照抄的源视频。**
有 → 动作迁移（动作全归 `<Video 1>`，正文一个字不写编排）；没有、动作由我按剧本设计 → 武戏。
混用会写出既不复述动作、又自编一套拍链的四不像。

人物模式在整条链的上游：定妆照/四视图出片后直接成为分镜的 `<Picture N>`/`<Subject N>`，
少写一项识别特征，分镜里"保持参考图五官"就少一个抓手。

## 使用边界

> **动作迁移分支走自己的规矩**：扁平块序、单一中文正文块（不要求英文/中文双块）、
> 不写 `[Shot N]`、不写秒数、正文不描述动作、背景按 B00/B20/B50/B70/B100 从**真实源视频**填槽
> （**档号＝改动量，从小到大 B00 < B20 < B50 < B70 < B100；相似度＝100 − 档号**，即 100/80/50/30/0%；
> **B00 正文禁写任何百分比与精确材质词**，B20 起才自报相似度）。
> 下面「使用边界～交付格式～自检清单」里关于六段、双块、`[Shot N]` 排版、4–15 秒与结构校验的条目
> **只约束分镜三条分支**，不适用于动作迁移；动作迁移的门禁与清单见
> [references/mode-motion-transfer.md](references/mode-motion-transfer.md)。
> 唯一两边共用的硬边界：仅针对 `minimax-h3`、不生成媒体、不改写剧情与台词。

- 仅针对 `minimax-h3`（海螺）。项目档案已写 `target_video_model: minimax-h3` 或本轮点名才使用。
- 不生成图片、视频或配音；不凭文件名声称图片存在；不改写剧情、人物身份或台词。
- 对白必须逐字来自《剧本.md》、已接受分镜、用户明确提供的文本，或快线中用户已选定的
  方向台词；除此之外需要新台词先回写作阶段（入口见「入口分流」）。
- H3 单元时长 4–15 秒（整数）。上游写了 16 秒或更长时拆单元，不硬塞。
- 参考生（六段）是最常见也最容易写错的模式：H3 的首/尾帧输入与参考输入**互斥**，
  "起始帧 + 角色图 + 场景图 + 站位图"整组统一走 `reference`，起始帧也以 `reference_image`
  送入，不要拆成 `first_frame` 加 `reference_image` 两套。
- 不覆盖通用《分镜.md》；默认输出 `剧集/<EP>/H3分镜.md`。

## 入口分流

- **有剧本（默认路）**：剧本、视觉设定、参考图齐备 → 直接走下面的参数确认卡，台词逐字来自《剧本.md》。
- **无剧本快线**：用户点名要 AI 设计剧情（单幕短片、广告段、概念片，"先给我几个剧情选择"
  "帮我设计一段台词"），且项目里没有对应剧本 → **先出《剧情方向选项卡》然后停**：

  ```markdown
  ## 剧情方向选项卡
  - 人物 / 空间 / 已有参考图：
  - 方向 A（一段话）：冲突点 · 结尾钩子 · 台词量估计（按约 4.1 字/秒折秒）
  - 方向 B（一段话）：…
  - 方向 C（一段话）：…（2~3 个即可，风格互斥）
  - 待用户决定：选哪个方向、要不要调
  ```

  用户选定后，**该方向的大纲与台词即视为本轮台词来源**（等同"用户明确提供的文本"），
  确认卡「台词来源」栏写 `快线生成 · 用户已选方向 <X>`，再走现行流程。
  快线只多这一个停点，其余门禁、成稿顺序、校验纪律与默认路完全一致；
  台词一旦选定，后续修订同样只认用户点名的改动，AI 不静默改词。
- 快线产物是单幕提示词，**不冒充剧本、不回写成《剧本.md》**；这条戏之后要扩成集，
  把选定方向交回 `$liang-drama-prompts` 正经写剧本，h3 不代写剧本事实。
- 两条路都不接受"边写边编台词"：没到台词来源确认，六段正文里不出现任何台词。

## 硬门禁（参数确认卡）

调用后先读取现有事实（`short-drama.json`、目标场次《剧本.md》《视觉设定.md》、
已有《分镜.md》《图片提示词.md》、项目内当前可读的参考图），只输出
《H3 分镜参数确认卡》然后**停止**。确认前不写最终文件、不调生成、"继续"不算确认。

确认卡至少包含：

```markdown
## H3 分镜参数确认卡
- 项目 / 剧集 / 场次：
- 目标模型：minimax-h3
- 输出文件：
- 原生时长约束：每个 H3-UNIT 4–15 秒（整数）
- 拟拆生成单元：
- 每个单元的 H3 模式：reference / first_frame / first_last_frame / base
- 参考图槽位与顺序（REF/PLAN）：
- 主体映射：<Subject N> ↔ 角色 / 视觉设定 / <Picture N>
- 声线映射：角色 ↔ <Subject N> ↔ Sx（含固定音色）
- 音频素材（有真实参考音频才写）：<IMG-ID/文件名> ↔ <Subject N>（每单元 ≤3 段，各 2–15 秒、合计 ≤15 秒）
- 空间锁：屏幕左右、朝向、轴线、出入口、禁止镜像
- 台词来源：剧本场景 ID 与逐字文本（快线写 `快线生成 · 用户已选方向 <X>`）
- 对白容量：各镜可发声字数 ÷ 约 4.1 字/秒（中文小样本参考值）
- 多镜容器门槛：成员时长之和 4–15 秒；有无逐切起始帧（无则用文字站位锁）
- 容器切分：按剧情断点分组（剧情优先），容器累计 4–15 秒（时长兜底）
- 镜头边界类型：组内跳切省略 / 容器间承接式硬切 / 换场（逐边界）
- 待创作者决定：只列真正影响成稿的选择
```

确认后再按"单元元数据 → 逐镜表 → H3 可复制正文（英文）→ 逐段中文对照"的顺序成稿。

**两个小节标题是硬结构，一个都不许省**：每个单元的代码块前必须有
`### H3 提示词（…）` 与 `### 中文对照` 两行标题。下游工作台靠这两个标题定位正文块，
漏写会让整单元的提示词在界面上显示「缺正文」——代码块本身写再好也没用。

## 生成单元结构

```markdown
## H3-UNIT-EP001-007A · 青儿催归
- 时长：11 秒
- 模式：reference
- 来源：SC-EP001-007
- 参考图：REF-...（顺序：1）· ...（用途：身份；控制：...；不得控制：...）
- 主体映射：<Subject 1> = 师娘 = <Picture 1> = S1
- 参考音色：IMG-CHAR-SHIANG-01=师娘音色.mp3（有绑定才写；对应正文 <Audio 1>，每单元 ≤3 段）
- 声线映射：师娘 = <Subject 1> = S1 = <固定音色与说话方式>
- 空间锁：...
- 口型纪律：...
- 状态链：... → ... → ...
- 声音：...
- 镜头边界：紧接 / 跳切省略 / 换场（每刀一个类型）

### SHOT-EP001-007A-01 · ...
- 职责：
- 起点：
- 唯一动作：
- 终点：
- 景别 / 机位 / 运镜：
- 声音 / 对白：

### H3 提示词（reference：六段；base / first_frame / first_last_frame：三段）

```text
subject_definitions:
<Subject 1> is 【角色】 in <Picture 1>, with 【脸型骨相 + 五官 + 识别特征 + 服装各层】.
<Audio 1> is the voice-timbre reference for <Subject 1> (S1), male voice, follow its tone and speaking rhythm.

<Subject 2> is the 【餐厅/客厅/办公室】 environment in <Picture 2>, featuring 【布局、家具、光、色】.

summary: [reference generation] 【一到三句可见状态变化】

retention_analysis:
<Subject 1> (appears in [Shot 1]–[Shot N]): fully_preserved - 【保留什么】.
<Audio 1> (S1): reference - follow vocal timbre and pace, do not copy the original audio recording.

detailed_description: The target video uses a 【风格基调：色调 + 光质 + 质感】.

[Shot 1] ... <Subject 1> (S1) says: <d>[Chinese]逐字台词</d>

[Shot 2] At 00:03.500, ...

overall_soundscape: ...

non_diegetic_music: N/A
```

台词非中文时换语言标签即可（粤语 `<d>[Cantonese]好耐有見。</d>`、英语 `<d>[English]…</d>`），
标签内仍是逐字台词，不翻译。

六段是一条提示词、一次整体提交：`retention_analysis` 引用的 `<Subject N>`
在 `subject_definitions` 里定义，`<Picture N>` 按本单元参考图顺序编号——
拆开提交后面几段就没有指代对象了。

**标签行只准住在英文 H3 块里。** `<Subject N> is ...` / `<Subject N> 是 ...` /
`<Picture N> ...` 这类标签行，只能出现在 `### H3 提示词` 下面的英文 ```text 块中
`subject_definitions` 段落内。单元元数据列表（`- 主体映射：` 之外）、文件头、
分镜表、中文对照块里都不许另起一行写标签定义——写成行内引用可以
（`- 主体映射：<Subject 1> = 母亲 = <Picture 1> = S1`），独立成行的标签定义
只会被当成正文粘进错误位置，是"英文块里混进中文主体定义"这类事故的源头。
这一条靠人工过（校验器不查代码块外的游离标签行，别指望它兜底）。

## 参考图怎么分工

沿用项目 `用途` 封闭集合：`身份 / 造型状态 / 地理 / 构图 / 尺度 / 效果 / 起始帧 / 结束帧 / 风格`。
"站位参考帧 / 轴线参考帧 / 站位图"归入 `用途：构图`，在 `控制` 里写死
屏幕左右、朝向、轴线、入口方向、禁止镜像（`do not mirror <Picture N>`）。

- `身份`：脸型、发型剪影、体型、比例、固定服装 → 图不决定站位。
- `造型状态`：服装层叠、妆容、损污、配饰状态。
- `地理`：场景布局、固定家具、光源方向、色彩。
- `构图`：起始框取景、屏幕方向、站位、轴线、禁止镜像。
- `起始帧`：本单元第一格构图姿态；一镜最多一张。
- `结束帧`：已接受终态，必须与起始帧同时出现（本套件不用 L2VA 尾帧推断开场）。

每张参考图只承担它在 `用途` 和 `控制` 里声明的事。角色图不决定站位，场景图不决定脸，
**图归属铁律（一张图只能属于一个主体）。** `<Picture 1>` 是"第 1 张挂图"，不是"第 1 个角色"。
`<Subject N>` 与 `<Picture N>` 是两套独立编号：

- 图归属由 `- 主体映射：` 写死：`<Subject 2> = 女儿 = <Picture 1> = S2` 表示
  `<Picture 1>` 是女儿的图，**只有女儿**能在定义行里写 `in <Picture 1>`。
- **画外角色不定义**：本单元不入画、不发声的角色，整条不写 `<Subject N>`、不占编号、不写音色，
  也不写任何兜底句（`defined by this description only` / `never borrow a face from <Picture 1>`
  这类一律删掉）。模型只追踪画面里真实存在的主体，多定义一个人反而会把他画进画面或借走别人的脸。
- **入画但无参考图的角色：纯文字定义**——照常占 `<Subject N>`、照常写音色与台词，
  定义行用完整文字描述（年龄段、脸型、发式、服装逐项），不写 `in <Picture N>`，
  也不加兜底句；文字要够到能跨镜认出同一个人的颗粒度（对齐《视觉设定.md》条目）。
- `<Picture N>` 的角色行必须点名归属：`<Picture 1> defines the identity, face and costume of
  <Subject 2> only`，不写"这张图定义身份"这种无主句。
- **环境也用 Subject 标记**（官方写法，模型认）：`<Subject 2> is the dining-room environment in
  <Picture 2>, featuring …`；中文 `<Subject 2> 是 <Picture 2> 中的餐厅环境：…`。
  不要写成孤立的 `<Picture 2> anchors the environment:` 行。只有 `用途：地理` 的图能当环境。
- 因此"身份图是 `<Picture 1>`、环境图是 `<Picture 2>`"完全正常：不要为了编号好看把场景图排到 1，
  也不要因为"母亲是 Subject 1"就以为她是 `Picture 1`。
- **每单元重编号（默认做法）**：`<Subject 1>` = `<Picture 1>` = 本单元入画的那个角色；
  `<Subject 2>` = `<Picture 2>` = 环境。同一场里 A 单元女儿是 S1、B 单元母亲也是 S1 完全合法——
  每个单元是独立 job，两套编号各自从 1 起。文件头不要写"主体编号跨单元固定"。

站位图不决定人物身份。素材编号按同类素材**在本单元「输入参考图」里**的 `顺序` 递增：
第 1 张图是 `<Picture 1>`，视频、音频各自从 1 数起（每个单元/job 各自从 1 起，
多镜容器合法重编号的前提）；编号必须和挂图顺序一致，
**正文引用的最大 `<Picture N>` 不得超过本单元实际挂图张数**——道具、服装、状态变化
没单独挂参考图就纯文字写（`a dark hard-shell suitcase, handle extended`），
绝不编 `<Picture 5>` 这种指向不存在挂图的编号（H3 收到越界引用不报错，只会自由发挥）。
两套编号不一致时模型会收到矛盾说明而接口不报错。

## H3 正文规则（reference 六段为主）

- `subject_definitions`：每个条目独立一行，标签打头（官方写法）：
  `<Subject 1>` 独立成行，定义行写 `<Subject 1> is the ... in <Picture 2>, with ...`，
  逐字抄视觉设定里的脸型/五官/识别特征/服装各层；图只用于定义某个 Subject 时
  在定义行内引用（`in <Picture 2>`），不另起独立行；
  图本身锚场景/站位/成品帧/关键帧才单独成行
  （`<Picture 1> is the opening composition of this shot` /
  `anchors the environment` / `is the previous shot's frame`）。不写动作。
- `summary`：一到三句写本单元的可见状态变化，不写抽象情绪结论；
  **首行官方任务类型前缀**（常用 `[reference generation]`；关键帧当首/尾帧用
  `keyframe completion`，续接上一段实际视频 `video continuation`，多关系 ` + ` 拼接）；
  前缀后只用已定义标签，不引入新标签。
- `retention_analysis`：逐条写标签、出现镜次、保留强度（`fully_preserved /
  partially_preserved / attribute_transfer / weak_reference`；音频
  `fully_copy / partially_copy / reference / weak_reference`）。站位图必须写明
  屏幕布置、轴线、禁止镜像被保留。
- `detailed_description`：逐镜 `[Shot 1]`、`[Shot 2]` 顺序切镜，**默认不写 `At` 时间点**
  （要写就 `[Shot 2] At 00:03.500` 且严格递增、落在单元时长内；写了才校验，不写不算错）；
  各刀秒数只登记在单元元数据的「镜头构成」与分镜表里；台词跟说话人可见动作同放一个事件；
  逐字对白只写一次在 `<d>[语言标签]…</d>` 内（`[Chinese]` / `[Cantonese]` / `[English]` 等，
  按台词实际语言选），语言标签外不另写口语特征。
- **镜头分段排版（强制）**：`[Shot N]` 必须独立成段，放在每个镜头描述段落的开头（标签后直接写该刀内容），
  中文块的 `分镜正文` 和中文分镜表也必须每镜另起一段。不得把下一刀粘在上一刀的句尾或半句话之后；
  不得把 `[Shot 2]` 放在 `Mouth discipline`、台词、继镜说明等句子的中间；**`detailed_description:`
  字段行也不与 `[Shot 1]` 挤同一行**——字段行行尾只带风格基调句，`[Shot 1]` 空一行另起段
  （`detailed_description: [Shot 1] …` 同行＝返工）。风格基调单列在 `[Shot 1]` 之前。
- **段间空行（强制，中英文块同规）**：每条 `<Subject N>` / `<Picture N>` 定义行、每个 `[Shot N]`
  段、以及内容跟标题同行的字段（`summary:` / `overall_soundscape:` …）之间**一律空一行**——整块
  提示词按段呼吸，投喂前肉眼可核段落边界，H3 按行首字段名认段、空行不伤解析。
  **标题独占一行的字段（`subject_definitions:` / `retention_analysis:`）：标题行紧贴它的第一条内容、
  中间不空行**（标题与首条之间空一行＝返工）；从第二条内容起各条之间才空一行。
  **另两个例外（紧贴上一行、不空行）**：① `<Audio k> is the voice-timbre reference for …` 行
  紧贴它所锚的 `<Subject N>` 定义行（同一主体的两截，空行会拆成两个东西）；
  ② `retention_analysis:` 字段行**不与前缀挤同一行**——行尾只写冒号，第一条保留条目紧贴下一行起
  （`retention_analysis: <Subject 1> …` 同行＝返工；标题与首条之间空行也＝返工），其下各保留条目之间空一行、
  `<Audio k> (Sx): reference - …` 行紧贴它对应的 Subject 条目行。
- `overall_soundscape`：只汇总环境声、物理音效、非语言人声；不重复对白。
- `non_diegetic_music`：无非画内配乐写 `N/A`，不留空让模型补乐。
- 把"无字幕、无水印、禁换位、禁手脸融合"等约束**折进对应段落**，不另开 H3 不认识的
  字段；只保留针对本镜真实风险的约束，不堆通用负面词。

### 参考音频（`<Audio N>`）——有真实音频文件时的音色锚

上游（资产确认台）给某个入画主体绑了参考音频文件时（消息里的「本集已绑参考音色」表、
或单元元数据「- 参考音色：IMG-…=文件名」有它），**用原生 `<Audio N>` 标签锁音色**，
两处各写一行，别漏 retention：

```text
<Audio 1> is the voice-timbre reference for <Subject 1> (S1), male voice, follow its tone and speaking rhythm.
<Audio 1> (S1): reference - follow vocal timbre and pace, do not copy the original audio recording.
```

- 第 1 行写在 `subject_definitions` 里、**紧贴**被锚 Subject 定义行的下一行（同一主体的两截，
  中间不空行）；第 2 行写在 `retention_analysis` 里、**紧贴**该 Subject 的保留条目行下一行。
- `male voice` / `female voice` 按音频实际性别写；听不出或不确定就**整段省略性别**，
  写成 `…for <Subject N> (Sx), follow its tone and speaking rhythm.`，不猜。
- 编号：`<Audio N>` 与 `<Video N>` / `<Picture N>` **各自从 1 数、互不配对**，每单元独立从 1 起。
- **每单元最多 3 段参考音频**（H3 `reference_audio` 上限），每段 2–15 秒、合计 ≤15 秒。
  绑定超过 3 个时：先主讲人 / 本单元发声主体，再按音频时长短的优先；被砍掉的主体整条不写
  `<Audio>`（退回内联声音锁或只留 `stays silent`），并在单元元数据「- 参考音色：」里照登全部绑定，
  让创作者知道谁被槽位挤掉——**不要为第 4 个偷偷复用前面的 `<Audio k>` 编号**。
- **与内联声音锁的优先级**：某主体有参考音频时，音色由 `<Audio N>` 锚住，`subject_definitions` 里
  就**不再写** `always uses one fixed voice: … Do not change.` 那串内联音色（写了会和音频参考打架）；
  只在该主体本场有特殊说话状态时，于 `<Audio N>` 行句尾补 `- now 【本场状态】`。
  **没有参考音频文件的主体**才用内联 `always uses one fixed voice:` 写死文字音色。
- **入画但不说话、且绑了音频的角色**：照写 `<Audio N>`（锚的是音色，不等于让他开口），
  同时保留 `<Subject N> (SN) stays silent in this scene and does not speak at all.` 声明——
  嘴型纪律与音色锚是两回事，互不冲突。画外不入画的角色仍整条不定义、不写音频。

文戏的逐镜写法、嘴型纪律（单人镜覆盖法）、声音锁两截、成品帧续拍、接戏三类型、
不可能动作三拍结构、Forbidden 三层，全部见
[references/h3-reference-guide.md](references/h3-reference-guide.md)。

## 对白、时长与多镜容器

- 先估完整发声时间再定单元时长；H3 中文小样本约 4.1 个可发声字/秒，
  放不下就延长或拆镜，不靠加快语速塞台词。
- 一个单元推荐只装一个主要动作。多镜容器（一次生成装多 `[Shot N]`）资格：
  成员时长之和落在 4–15 秒，`<Picture N>` 按容器清单重编号，容器内刀号从 `[Shot 1]` 起重新数；
  每一刀都有已接受起始关键帧时最好，没有就用 `Locked blocking (do not mirror)` 文字锁替代
  （写清屏幕左右、身体朝向、轴线、道具状态），不强制逐切关键帧。
- **容器切分两条规则，剧情优先、时长兜底：**
  1. **剧情优先**：先按剧情断点分组——同一轮问答、同一条动作因果链（问→答、说→起身、
     提议→识破）留在同一个容器内；剧情转折点（坐→站、防守→反攻、追问→被道破）就是容器边界。
     例：母亲安抚（2 刀）+ 女儿被激起身（1 刀）是同一因果链，装一组；
     女儿起身后的反攻另起一组。
  2. **时长兜底**：每刀按内容实际需要定时长（说话刀 = 可发声字数 ÷ 约 4.1 + 呼吸余量，
     反应刀 2–3 秒），容器累计必须 4–15 秒；超 15 秒必须切，不足 4 秒必须并。
     两者冲突时**先服从剧情断点**，再在断点内调每刀秒数，不为了凑时长把一条因果链劈开。
- **容器间承接式硬切**：相邻容器的边界默认写成承接式硬切，不是跳切省略。
  后一组第 1 刀直接沿用前一组最后一刀的姿态与道具状态，不重新交代、不重复起势；
  在该刀正文末尾写一句承接声明
  （`Continuity: this unit opens on the exact pose the previous unit ended on - ...; do not restage ...`
  中文块对应「承接：本组第 1 刀直接接上一组结束时的姿态——…；不重新起势、不重复交代。」），
  并在单元元数据「镜头边界」里写清接的是什么。组内各刀之间仍是跳切省略。
- 台词与口型同轨不是模型保证：生成后仍核听逐字文本、停顿、尾音和口型落点。

## 交付格式（中英文对照，缺一不可）

每次交付按顺序：

1. **中文标题 + 一句设定**（如「汉服石阶对峙」）
2. **关键处理说明**——最容易拍坏的点、用什么手法绕过去了（给用户复核判断用，不能省）
3. **分镜表**：镜头 / 景别 / 内容，一镜一行，中文
4. **英文 H3 正文代码块**（` ```text `，可直接整段复制投喂 H3）
5. **逐段中文对照代码块**（另起一个 ` ```text ` 块，紧跟在英文块下面）——
   六段/三段一段不落、顺序相同、逐句翻译；台词 `<d>[语言]…</d>` 是原语言逐字文本
   （中文、粤语都一样），原样保留不翻译

**双块铁律（每个 H3-UNIT 两个块，不合并、不交叉）：**

- 英文块只放英文 H3 正文；中文块只放中文对照。中文混进英文块会污染提示词解析，
  英文混进中文块会让"整段复制中文给创作者看"失效。
- 两块的段落顺序、字段名逐条对应（`subject_definitions` ↔ **主体定义：**，
  `summary` ↔ **概要：**，依次类推），块内不再加标题、不加小标题。
- **英文块允许的两处中文，只有这两处：**
  1. 台词行 `<d>[语言]…</d>`——必须原样保留逐字台词（中文台词标 `[Chinese]`，粤语标
     `[Cantonese]`，依此类推），这是 H3 的台词格式，不是中文污染，不要翻译、不要删、不要改。
  2. 服装/材质的中文名括注，如 `oatmeal fine-knit cardigan (燕麦色细针织开衫)`——
     与视觉设定的服装中文名对齐，保留。
  除这两处外，英文块里出现任何中文（中文标签、中文句子、中文段落）都算污染，必须删。
  典型事故：把中文 `<Subject N> 是 …` 定义行插进英文块，英文块整段投喂会被干扰。
- 中文块用 ` ```text ` 而不是 ` ```markdown `，避免对照里的 `-`、`|`、`<d>` 被渲染成列表或表格。
- 结构校验器同时兼容两种排法（对照在块外或块内），`validate_h3_storyboard.py`
  只要求 `### 中文对照` 出现在 `### H3 提示词` 之后。

## 自检清单（交付前逐条过）

- [ ] 每单元有唯一状态链、4–15 秒整数时长、明确模式、完整六段（或三段）正文
- [ ] 每个单元都有 `### H3 提示词` 与 `### 中文对照` 两行小节标题（漏写＝下游显示「缺正文」）
- [ ] 代码块外没有任何独立成行的 `<Subject N>` / `<Picture N>` 标签定义（文件头、单元元数据、分镜表都不许）
- [ ] 每个 `<Subject N>`、`<Picture N>`、`Sx` 都有唯一定义且跨单元一致；编号与挂图 `顺序` 一致，
  **正文引用的最大 `<Picture N>` ≤ 本单元实际挂图张数**（道具没挂图就纯文字写，不编越界编号）
- [ ] 一张图只属于一个主体；**入画无图角色写成纯文字定义**（不挂 `in <Picture N>`、不加兜底句），
  画外角色整条不定义；场景锚只给 `用途：地理` 的图
- [ ] 每张参考图有 `顺序`、中文名、`用途`、`控制`、`不得控制`
- [ ] 分镜表里每句台词都在某 `[Shot N]` 里以 `<d>[语言]…</d>`（按台词实际语言）落地
- [ ] 每句台词有单人镜覆盖（或过肩虚化/双人单实焦兜底），该镜有 Mouth discipline 行
- [ ] 无台词镜写了 `Mouths closed, both still.` 或等价的嘴部状态
- [ ] 不说话且**无参考音频**的角色的音色一个字没写，且写了 `stays silent` 声明；
  绑了参考音频的入画角色即使不说话也写 `<Audio N>` 锚音色（并保留 `stays silent`）
- [ ] 有绑定音频文件的入画主体都在 `subject_definitions` 有 `<Audio k> is the voice-timbre
  reference for <Subject N> (Sx)…` 行、`retention_analysis` 有对应 `<Audio k> (Sx): reference - …` 行；
  每单元 ≤3 段、编号各自从 1 起、有 Audio 的主体不再写内联 `always uses one fixed voice`
- [ ] 屏幕左右、身体朝向、轴线、身高差、道具摆位、待机角色状态在每镜重述
- [ ] 每个镜头边界都定了类型：组内 紧接（承接三件套）/ 跳切省略；容器间 承接式硬切（写明接的姿态与道具状态）；换场
- [ ] 容器切分同时过两道：剧情断点没被劈开（同一因果链在一组内），容器累计 4–15 秒
- [ ] 多镜容器内刀号从 `[Shot 1]` 起重新数，全局镜号写在小标题里对应
- [ ] 每个 `[Shot N]` 均独立成段、位于段首；英文与中文块均无嵌在句中的镜号；每刀在中文分镜表单独一行
- [ ] 两个代码块内字段行、每条标签定义行、各 `[Shot N]` 段之间均有空行（中英文块同规）
- [ ] 正文各刀没写 `At` 时间点（或写了且严格递增），秒数只在「镜头构成」与分镜表里
- [ ] 不可能动作走三拍结构；位移后保持原屏幕侧
- [ ] 无 BGM 时 `non_diegetic_music: N/A`；有 BGM 时写清切断点
- [ ] 每个单元两个代码块：英文正文块 + 中文对照块，各自可整段复制，块内不混语言
- [ ] 中文对照块紧跟英文块，段落顺序与字段名逐条对应、逐句翻译
- [ ] 结构校验只跑过一次且通过（`python scripts/validate_h3_storyboard.py <成稿路径>`）

修订时保留未受影响的 `H3-UNIT-...` 和 `SHOT-...` ID；拆分、合并或改参考图后，
明确哪些下游 job 需要重新生成。

**交付节奏（防拖慢）：** 读事实 →（无剧本快线先弹剧情方向卡停一次）→ 弹确认卡停 → 一次写成稿 → 跑一次校验 → 交付。
中途不要边写边跑脚本，不要为某个单元单独建测试稿，也不要顺手"优化"校验器。

**校验只跑一次，不迭代。** 成稿写完跑一次 `python scripts/validate_h3_storyboard.py <成稿路径>`：

- Windows 用 `python`，不要用 `python3`（`python3` 常是 Microsoft Store 占位别名，会报错或弹商店）。
  用系统已装的解释器，不要去找 ComfyUI、其他软件自带的 python 当运行时。
- 有报错就按报错改**成稿**一轮，再跑一次确认；两次仍不过，把剩余问题写进交付说明交创作者判断，
  不要继续循环。
- **不要改 `scripts/validate_h3_storyboard.py` 去迁就成稿**，也不要为验证校验器另造反例文件
  （`_neg*.md`、`_test_*.md`、`tmp_*.py`）。校验器是尺子，不是交付物。
- 交付前把临时脚本和测试稿删干净。

## 按需知识

- 六段全字段、模式映射、逐镜手法、接戏、中英对照译法，以及**视频内单物体替换**
  （换鞋/换包/换道具）写法：[H3 参考生全模式指南](references/h3-reference-guide.md)
- **动作迁移**（`<Video 1>` 换人复原，扁平结构 + 背景五档 + 失效处方）：
  [references/mode-motion-transfer.md](references/mode-motion-transfer.md)
  ＋ 可复制空模板 [assets/h3-motion-transfer-template.md](assets/h3-motion-transfer-template.md)
  ＋ 已填实例（一份精简正文 + B00/B20/B50/B70/B100 五档 `<Subject 2>` 对照）
  [assets/h3-motion-transfer-example.md](assets/h3-motion-transfer-example.md)——**只学句式，不抄场景与服装**
- 英文标准词表（景别、运镜、文戏机位角度、动作、嘴型、接戏固定句）：写英文正文选词时查
  [references/phrasebook.md](references/phrasebook.md)——只从表里取词，同义替换会让模型对同一动作产生不同理解
- 三段模式（base / first_frame / first_last_frame）：[references/base-modes.md](references/base-modes.md)
- 高动态武戏（12 拍三段式、镜头纪律、无胜负收尾）：[references/mode-action.md](references/mode-action.md)
- 人物模式（定妆照七段、四视图、量化精度、识别特征）：[references/mode-character.md](references/mode-character.md)
- 可复制空模板：[H3 参考生模板](assets/h3-reference-template.md)
- 结构检查（只跑一次）：`python scripts/validate_h3_storyboard.py <成稿路径>`
