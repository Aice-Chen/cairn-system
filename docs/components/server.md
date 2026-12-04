# 服务端

本文说明记忆服务的职责、“5 读 + 1 写”6 工具接口体系、`start_session` 的全局概览返回结构、基于会话游标的未读并发保护与外部变更感知机制，以及服务端保证的确定性规则。记忆服务由 MCP 服务端实现，是模型读写个人长期记忆的唯一接口；记忆的语义与更新机制见[记忆](../design/memory.md)，数据仓库的目录与文件规范见[数据仓库](data-repo.md)，通道分配与五类开启场景见[插件](plugin.md#信息的通道分配与五类开启场景)。

本文界定各工具的职责与系统契约边界；具体的 JSON Schema 参数定义、返回字段名与错误格式在实现前写入 `server/SPEC.md`。

## 职责

服务端聚焦于纯文本记忆仓库的管理，不托管外部学习材料文件，承担三类确定性工作：
- **存取与原子事务**：读写数据仓库中的学习者设定（`settings/`）、学习状态（`state/`）、学习项目（`projects/`）与学习记录（`records/`），将记录追加与多页面读写移删收敛为单次原子事务落盘。
- **确定性计算与图谱索引**：记录条目写入时间并拼装项目标准双链，解析全库五类目录双链关系，生成包含按需设定、未结项项目与活跃掌握状态摘要的开场索引，依据页面 git 内容变更历史（排除机械改写提交）统计最近更新日期（`updated_at`）。
- **会话游标保护与仓库同步**：在本地非 Git 跟踪的游标缓存中记录活跃会话的提交基线与已读页面哈希，统一拦截未读或并发覆写并返回增量外部变更（`external_updates`）；检测并自动收录受管目录未提交的人为修改，在单一活跃服务端模型下执行读取前拉取、写入后本地提交与后台加锁异步推送。

服务端不解析页面的教学含义，也不在工具返回中夹带面向模型的行为指令。工具返回仅包含两类信息：
- 原样提供的记忆文本内容（保留其原有的来源与语义）；
- 确定性系统元数据与自解释校验反馈（当前时间、页面 `updated_at`、会话游标 `session`、`external_updates`、引用扫描结果，以及违规或冲突时附带的合法规则说明与目标页面最新全文）。

## 工具

记忆服务提供 **6 个工具**，按读写性质分为 **5 个只读工具**（统一标注 MCP `readOnlyHint=true`，客户端免确认静默执行，支持并行调用）与 **1 个唯一原子写入工具**（`update_memory`）。工具说明只陈述接口用途、参数和返回语义，不写入教学要求或低频禁用字符枚举。

| 类别 | 工具 | 用途 | 主要参数 | 返回概要 |
|---|---|---|---|---|
| 上下文加载<br/>（只读） | `start_session` | 会话开始或上下文重置后加载全局记忆概览并签发/刷新游标 | `preload`（可选，页面路径数组）、`session`（可选） | 见下文“`start_session` 的参数与返回” |
| 目录与记录概览<br/>（只读） | `list_memory` | 浏览全库或指定目录的页面索引，或查看学习记录日期分布 | `category`（`settings` / `projects` / `mastery` / `traits` / `records`，可选）、`status`（项目状态筛选，可选）、`sort`（可选）、`limit`（可选）、`session`（可选） | 列页面时返回相对路径、`summary`、`status`（项目页）与 `updated_at`；列 `records` 时返回有记录的日期、每日条数与涉及项目；传入 `session` 时按需附带 `external_updates` |
| 全文读取<br/>（只读） | `read_memory` | 批量读取一个或多个页面或单日/多日学习记录的当前全文 | `paths`（页面路径或 `records/YYYY-MM-DD` 数组）、`session`（可选） | 各目标路径全文（页面一并返回 `updated_at`，不附带出入链摘要）；个别路径未命中时不中断其余文件读取并返回相近路径候选；传入 `session` 时登记已读哈希并按需附带 `external_updates` |
| 检索与条件筛选<br/>（只读） | `search_memory` | 跨全库或指定目录执行全文检索，或按项目与日期区间筛选记录 | `query`（可选）、`categories`（可选）、`project`（可选）、`start_date`（可选）、`end_date`（可选）、`session`（可选） | 命中的页面片段（附带页面顶部 `summary`、相对路径与 `updated_at`）或记录条目（含日期与路径）；传入 `session` 时按需附带 `external_updates` |
| 双链图谱关联<br/>（只读） | `get_related` | 查询指定页面的一跳双向双链关系与关联学习记录 | `path`（页面相对路径）、`session`（可选） | 目标页面引用的一跳出链页面摘要、引用目标页面的一跳入链页面摘要，以及包含目标页面双链的 `records/` 条目；传入 `session` 时按需附带 `external_updates` |
| 原子写入与整理<br/>（唯一写入口） | `update_memory` | 在单次文件锁内原子执行页面读写移删与学习记录追加 | `session`（必填）、`operations`（页面操作数组，可选）、`records`（`{text, project?}` 数组，可选） | 已提交的操作结果摘要，以及按需附带的 `external_updates`、`unresolved_links`、`unlinked_mentions`、`affected_references`；校验失败时整批拒绝并返回具体原因或冲突页最新全文 |

补充说明：
- **全仓库统一相对路径寻址**：所有工具统一使用相对于数据仓库根目录、去掉 `.md` 后缀的路径标识（如 `settings/general`、`settings/workflows/笔记与归档规范`、`projects/cs336`、`state/mastery/缩放点积注意力`、`records/2026-11-20`；记录归属与筛选的 `project` 参数传项目文件名如 `cs336`）。
- **新建项目与日常阶段更新共用同一事务入口**：显式立项或阶段收敛立项时，通过一次 `update_memory` 同时执行 `write("projects/<项目>")` 与追加立项 `records`；日常阶段停顿时，单次调用一并追加记录并更新涉及的项目页与状态页，避免网页端多次授权弹窗与半途失败导致的状态分裂。

### `update_memory` 的内部操作与原子事务机制

1. **四类页面操作（`operations`）**：覆盖 `settings/*`、`projects/*`、`state/mastery/*`、`state/traits/*` 全部页面：
   - `write`：新建页面或整页重写已有页面（传入 `path`、`content`、`summary` 及项目页可选的 `status`）；整页重写已有页面时，服务端自动保留原文件中未被显式覆盖的其他 YAML 自定义属性（如 Obsidian 的 `tags`、`aliases`），若 `content` 开头误带 `--- ... ---` 块则自动剥离合并；
   - `edit`：对已有页面作局部修改（传入 `path`、可选多处非重叠正文替换 `edits: [{old_text, new_text}]`，以及可选更新的 `summary` 或项目 `status`）；
   - `move`：在允许范围内重命名或移动已有页面（传入 `path`、`new_path`；支持在 `state/mastery/` 与 `state/traits/` 内部或两者之间移动、对 `projects/<项目>` 更名、或在 `settings/` 内移动按需设定页，不支持跨 `settings/`、`projects/`、`state/` 顶层目录互移）；
   - `remove`：删除已有页面（传入 `path` 及合并页面时可选的 `redirect_to` 目标路径）。
2. **执行顺序与全成全败预演**：同一事务在跨进程锁内先于内存完成全量合法性与版本预演，任一环节校验未通过则整批拒绝落盘（含 `records` 不写入，避免重试时重复追加记录）。预演与落盘严格按**“依次按调用方给定顺序执行 `operations[]` $\rightarrow$ 追加 `records[]` 条目 $\rightarrow$ 执行全库双链替换、残留扫描与未解析双链检查”**推进，同批次新建项目页后追加该项目记录可直接通过存在性校验。
3. **取消模型自填确认参数与保留入口硬保护**：不设由模型自行填写的 `confirmation` 字符串参数；`settings/` 与项目页“目标与约定”统一由提示词规则（仅经学习者提出或确认后修改）、同批次 `records/` 留痕与 Git 提交历史保障。服务端保留唯一入口硬保护：固定根文件 `settings/general` 允许通过 `write` / `edit` 修改内容，禁止执行 `move` 或 `remove`。
4. **服务端自动生成提交说明与三类提交前缀拆分**：无需模型传入提交信息，服务端按提交性质自动使用三类前缀：
   - `update:`：模型通过 `update_memory` 产生的实质内容变更（`write`、`edit`、`records`）；
   - `manual:`：服务端自动收录的本地未提交人为修改；
   - `mechanical:`：`move`、`remove` 触发的文件重命名/删除及全库双链同步替换。当单次 `update_memory` 同时包含内容变更（`write` / `edit` / `records`）与机械改写（`move` / `remove` 及其引发的他页双链替换）时，服务端在同一锁事务内自动拆分为紧邻的两条本地 Git 提交（`update:` 提交与 `mechanical:` 提交），防止他页因纯双链路径替换而被误刷新 `updated_at`。

## `start_session` 的参数与返回

`start_session(preload?: string[], session?: string)` 取消前置单一焦点 `project` 参数：常规会话直接无参调用，仅在工作区本地说明或网页 Project 指令已明确指定固定页面路径（如 `["projects/cs336"]`）时传入 `preload` 合并首跳读取（`preload` 仅读取指定路径自身全文，不隐式级联展开项目页所关联 `state/mastery/*` 页面的全文；若指定路径尚未建立，仅将该路径标为未找到，不中断 `start_session`）。返回内容固定由五部分组成：

1. **当前时间与学习者设定**：服务端配置时区的当前系统时间；`settings/general` 全文；其余所有按需 `settings/*` 页面的相对路径、单行 `summary` 与 `updated_at`。
2. **全部未结项项目的概览目录**：按 `updated_at` 倒序返回所有 `status` 为 `active` 与 `paused`（缺省按 `active` 处理）项目的相对路径（`projects/<项目>`）、`status`、`summary` 与 `updated_at`（自动排除 `completed` 已结项项目；需查阅历史结项项目时通过 `list_memory` 筛选）。
3. **学习特征全文与活跃掌握状态摘要目录**：
   - `state/traits/` 下全部学习特征页面的全文与 `updated_at`；
   - 按 `updated_at` 倒序返回最近活跃的前 $K$ 页（如 80 页）`state/mastery/*` 的相对路径、`summary` 与 `updated_at`（超出上限的更早期页面降级为仅返回相对路径与 `updated_at`）。开场直接提供活跃概念 `summary` 使模型在第一轮即可依据既有能力边界调节讲解起点，并沿用准确路径建立双链。
4. **跨项目的近期学习记录流**：按时间倒序返回全库跨日期最近 $N$ 条（如 20 条）记录条目（每条附带完整日期时间 `YYYY-MM-DD HH:MM`），不再按单日文件切片或按单项目裁剪，也不再单独计算“未整理新增记录”与“全局人工修改页面提示”。
5. **会话游标与可选 `preload` 全文**：签发或刷新的短标识 `session`，以及 `preload` 中命中页面的全文与 `updated_at`。

## 会话游标、未读并发保护与外部变更感知

服务端通过本地临时游标缓存（`.git/cairn-sessions.json`，置于 `.git/` 内不纳入 Git 版本控制，在跨进程文件锁内读写并按 LRU 控制容量上限）管理活跃会话状态，全面移除工具参数与返回值中的逐页 `base_version`：

1. **游标结构与已读全文登记**：每个 `session` 记录 `{last_seen_commit, read_versions: {path -> blob_sha}, updated_at}`。`start_session` 仅将本次**实际返回全文**的页面（`settings/general`、`state/traits/*` 及 `preload` 中命中的页面）记入 `read_versions`（仅返回 `summary` 的页面不视为已读全文）；后续每次调用 `read_memory`（携带 `session`）或触发写入冲突返回全文时，自动将对应页面的当前文件哈希写入 `session.read_versions`。
2. **`update_memory` 统一的未读与并发保护**：
   - `update_memory` 强制要求传入 `session`；
   - 对磁盘上已存在的页面执行 **`write`（覆写）、`edit`、`move`、`remove`** 四类操作时，统一校验目标 `path` 存在于当前 `session.read_versions` 且记录哈希与当前磁盘文件哈希一致；
   - 若目标页在当前会话尚未读过全文，或读取后已被外部（本地编辑器或其他窗口）修改：服务端拒绝本次事务落盘，在返回结果中直接附带目标页面的最新全文，并同步更新 `session.read_versions[path]` 为最新哈希，模型核对整合后下一轮可直接提交，无需补调 `read_memory`；
   - `update_memory` 提交成功后，服务端同步刷新当前 `session.read_versions`（`write` / `edit` 更新为新哈希，`move` 将键迁移至 `new_path` 并更新哈希，`remove` 删除对应键，同批次因双链机械替换而改变哈希的已读页面一并同步新哈希），并将 `last_seen_commit` 推进至最新 `HEAD`；
   - **游标缺失安全降级**：因备份恢复或容量淘汰导致查无旧 `session` 时，读取操作自动以当前 `HEAD` 重建游标；`update_memory` 若仅包含新建不存在页面或追加 `records` 则重建游标并放行，若包含对磁盘已有页面的操作则因 `read_versions` 为空自然触发未读保护并返回当前全文供核对，不发生静默覆盖。
3. **全库 `external_updates` 增量通知**：携带 `session` 调用任一工具时，服务端先完成受管目录未提交人为改动的 `manual:` 收录，在执行当次写入前比对 `last_seen_commit..HEAD` 之间的全库变更，返回变更页面的 `{path, change_type, summary, updated_at}`（自动剔除当次 `read_memory` 正在返回全文的页面）及外部新追加的 `records/` 条目（若长期闲置导致变更超出阈值，折叠为计数摘要并提示可重调 `start_session` 刷新基线），操作完成后推进 `last_seen_commit`。

## 服务端保证的规则

以下不变量由服务端代码直接保证，不依赖模型自律：

| 规则 | 服务端保证方式 |
|---|---|
| 学习记录只追加与头部规范化 | 不提供删除或覆写记录条目的工具接口；`update_memory` 的 `records` 仅在当日文件末尾追加（自动剥离 `text` 前导冒号，传入 `project` 时强校验 `projects/<project>.md` 存在并拼装 `[[projects/<项目>\|<项目>]]: `）；`manual:` 提交前自动将改动过的 `records/*.md` 行首全角定界冒号规范化为半角 `": "`；`move` 或带 `redirect_to` 的 `remove` 仅机械替换记录中的目标双链，不改动记录语义 |
| 保留入口硬保护 | `settings/general.md` 为固定常驻入口，服务端强制拦截对其执行 `move` 或 `remove`，以及任何重命名目标覆盖该文件的操作 |
| 未读与并发修改不静默覆盖 | 新建或移动页面时若目标目录内同名文件（不区分大小写）已存在则拒绝并返回已有页面全文；对磁盘已有页面的 `write`、`edit`、`move`、`remove` 统一强制校验 `session.read_versions` 哈希一致，未读或外部已改时整批拒绝并直接返回最新全文同时更新 `read_versions` |
| 页面 frontmatter 结构化校验与透传 | 新建、重写或编辑页面时校验最终 `summary` 存在、单行且不超过 200 字符，校验 `projects/<项目>` 可选 `status` 属于 `active`、`paused`、`completed`；自动剥离合并 `content` 头部误带的 `---` 块，并原样保留原文件中未被覆盖的自定义 YAML 属性；对人为编辑导致 frontmatter 异常的既有文件读取索引时降级容错并提示异常 |
| 全库引用自动维护与项目断链拦截 | 执行 `move` 或带 `redirect_to` 的 `remove`（`redirect_to` 须指向存在页面）时，自动替换全库四类目录中的标准双链（含 `#锚点` 与 `records/` 头部项目双链；默认显示名同步更新，自定义显示名保留），并扫描页面正文返回残留的非双链旧名纯文本行（`unlinked_mentions`）；无 `redirect_to` 直接删除时返回包含被删页双链或名称的受影响行（`affected_references`）；若 `records/` 中已存在归属某项目的历史记录，拒绝无 `redirect_to` 直接删除该 `projects/<项目>`（提示改设 `status: completed` 或指定合并目标） |
| 分层双链存在性校验 | 结构化引用槽位（`records[].project`、`remove.redirect_to`）目标不存在时直接报错拦截；页面与记录正文中的双链正常落盘，扫描尚不存在的目标文件路径并在返回元数据中附带非阻断的 `unresolved_links` 列表 |
| 单一活跃服务端锁、人工收录与异步推送 | 仓库同步与读写在跨进程文件锁内串行执行；拉取或执行工具前检测到受管目录（`settings/`、`projects/`、`state/`、`records/`）存在未提交改动时自动生成 `manual:` 本地提交；`update_memory` 本地提交后立即返回；配置 git 远端时读取前执行 `git pull --rebase`（遇非快进冲突执行 `git rebase --abort` 并在元数据中提示人工处理），写入后后台加锁异步执行 `git push` |
| 页面 `updated_at` 排除机械改写提交 | 各页面的 `updated_at` 从文件 git 提交历史（启用 `--follow`）中统计 `update:` 与 `manual:` 提交得出，排除 `mechanical:` 重命名与双链改写提交（单事务混装内容写入与移动删除时自动拆分为紧邻的 `update:` 与 `mechanical:` 两条提交） |
| 目录内命名唯一、合法字符与路径隔离 | 校验 `settings/`（根级单页或最多一级子目录，子目录自动建删）内相对路径不区分大小写唯一，校验 `projects/`、`state/mastery/`、`state/traits/` 各自单层目录内文件名不区分大小写唯一（禁止跨 `settings/`、`projects/`、`state/` 顶层目录移动）；拦截路径穿越、控制字符、特殊字符 `/ \ : * ? " < > \| # ^ [ ]`、反引号 `` ` `` 及不区分大小写的 Windows 保留设备名并返回具体报错说明；所有文件访问严格限制在数据仓库目录内 |
| 格式版本一致与返回纯度 | 启动时校验根目录 `FORMAT_VERSION`（基础版为 `2`），不匹配时拒绝启动并提示迁移；工具返回仅含原始记忆文本、确定性元数据与违规说明，不夹带教学行为指令 |

## 典型调用时序

下图展示一次常规辅导中的工具调用关系。5 个只读工具免确认静默执行；日常多轮交流中无需频繁写入，明确决定当场记录，局部观察过程完成或进入阶段停顿时通过单次 `update_memory` 原子完成记录追加与多页面更新，远端推送在后台异步完成。

```mermaid
sequenceDiagram
    participant L as 学习者
    participant M as 模型
    participant S as 记忆服务
    participant D as 数据仓库（本地 git + .git 游标）
    participant R as 远端 git（可选）
    L->>M: 提出问题或继续项目
    M->>S: start_session(preload?)
    opt 受管目录有本地未提交改动
        S->>D: 规范化记录冒号并生成 manual: 提交
    end
    opt 配置了远端
        S->>R: git pull --rebase 拉取最新提交
    end
    S->>D: 读取通用设定、未结项项目与活跃掌握摘要、特征全文、近期记录，登记 session 游标
    S-->>M: 返回全局基线概览、preload 全文与 session
    loop 辅导推进过程
        L->>M: 讨论、分析或反馈结果
        opt 需读取特定项目、概念详情或按需设定页（静默只读）
            M->>S: read_memory(paths, session)
            S->>D: 读取全文并登记 session.read_versions
            S-->>M: 返回全文、updated_at 与期间 external_updates
        end
        opt 出现明确决定或局部观察过程完成
            M->>S: update_memory(session, operations?, records?)
            S->>D: 校验 read_versions，原子写入并生成 update:（及 mechanical:）提交，刷新游标
            S-->>M: 立即返回结果（含 unresolved_links 等元数据）
            S-)R: 后台加锁异步 git push（若配置远端）
        end
    end
    Note over M,S: 阶段停顿：子主题完成、方向切换或准备离开
    opt 待编辑已有页面尚未在当前 session 读取全文
        M->>S: read_memory(paths, session)
        S-->>M: 返回全文并登记 read_versions
    end
    M->>S: update_memory(session, operations, records)
    S->>D: 内存全量预演校验，单次事务写入本地 commit 并刷新游标
    S-->>M: 返回提交摘要与引用检查元数据
    S-)R: 后台加锁异步 git push（若配置远端）
```

## 与 v1 工具的对应关系

| v1 工具 | 基础版的调整 |
|---|---|
| `start_session` | 重写为无焦点项目偏置的全局概览加载（`start_session(preload?, session?)`）：指引迁入技能正文；默认返回全部未结项项目摘要、前 $K$ 页活跃掌握状态 `summary`、跨日期最近 $N$ 条记录及 `session` 游标；移除材料目录扫描 |
| `list_sources`、`read_source`、`fetch_materials` | 取消，材料文件托管与按章拆分从记忆服务端剥离，改由客户端本地文件工具、云盘/Git 连接器及入库预处理承担 |
| `write_log`、`read_logs`、`search_logs` | 读取与检索归入只读工具 `list_memory`（支持查看记录日期分布）、`read_memory`（支持 `records/YYYY-MM-DD`）与 `search_memory`（支持按项目与日期区间筛选）；记录追加并入原子写工具 `update_memory` 的 `records` 参数 |
| `update_progress`、`read_progress`、`write_concepts` | 读取与关联查询归入 `list_memory`、`read_memory`、`get_related`；全库页面（`settings/`、`projects/`、`state/`）的新建、重写、局部编辑、移动改名与删除合并统一收敛为唯一原子事务工具 `update_memory`（由服务端 `session.read_versions` 替代手动版本传参） |
| `read_standard` | 取消，记忆格式说明改为技能下的按需参考文件 `references/memory-format.md` |
