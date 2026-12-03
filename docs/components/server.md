# 服务端

本文说明记忆服务的职责、工具划分、`start_session` 的返回结构、对话标记取得方式以及服务端保证的确定性规则。记忆服务由 MCP 服务端实现，是模型读写个人长期记忆的唯一接口；记忆的语义与更新机制见[记忆](../design/memory.md)，数据仓库的目录与文件规范见[数据仓库](data-repo.md)。

本文界定各工具的职责与契约边界；具体参数结构、返回字段、错误码与工具说明文本属于工具详细规格，在实现前写入 `server/SPEC.md`。

## 职责

服务端聚焦于纯文本记忆仓库的管理，不托管外部学习材料文件，承担三类确定性工作：
- **存取**：读写数据仓库中的设定页面（`settings/`）、状态页面（`state/`）与学习记录（`records/`）。
- **确定性计算与索引**：记录条目写入时间与对话标记，解析页面双链，生成包含按需设定摘要与掌握状态页面清单的索引，依据页面 git 内容变更历史（排除重命名与双链改写提交）计算页面时间信息，校验并发版本，提供上次状态写入提交（`write_page` / `edit_page`）后新增的学习记录与人工修改页面提示。
- **规则校验与仓库同步**：强制执行下文的写入规则；检测并自动收录数据仓库受管目录未提交的人工改动，工具写入立即生成本地 git 提交，配置了 git 远端时在读取前拉取、写入后在后台异步拉取合并并推送。

服务端不解析页面的教学含义，也不在工具返回中夹带面向模型的行为指令。工具返回仅包含两类信息：
- 原样提供的记忆文本内容（保留其原有的来源与语义）；
- 系统确定性元数据（当前时间、页面时间信息、新增记录列表、人工编辑页面清单与版本标识）。

服务端不维护与特定对话绑定的内存状态，各工具的行为仅取决于调用参数与数据仓库的当前内容。

## 工具

记忆服务提供 11 个工具，按操作意图分为五组。工具说明只陈述接口用途、参数和返回格式，不写入教学要求。

| 分组 | 工具 | 用途 | 主要参数 | 返回 |
|---|---|---|---|---|
| 加载 | `start_session` | 加载开始或继续辅导所需的记忆与索引概况；不修改记忆正文语义内容，可重复调用 | `project`、`conversation`（均可选） | 见下文“`start_session` 的返回” |
| 学习记录 | `add_record_entry` | 向当日学习记录追加一条事件、观察或决定变更 | `text`、`project`（可选）、`conversation`（可选） | 写入的时间与对话标记 |
| 读取 | `read_pages` | 按数据仓库相对路径读取一个或多个设定页（`settings/<路径>`）、状态页（`state/<类别>/<名称>`）或单日学习记录（`records/YYYY-MM-DD`）的全文 | `names` | 全文内容；设定页与状态页返回当前版本标识，状态页一并返回页面时间信息（记录文件无版本与时间字段） |
| 读取 | `list_pages` | 按类别、项目或时间排序列出状态页面的索引信息 | `category`、`project`、`sort`（均可选） | 状态页面相对路径（`state/<类别>/<名称>`）、摘要、`status`（项目状态页）与时间信息列表 |
| 读取 | `search_memory` | 在设定、状态页面和学习记录中检索或按条件筛选 | `query`（可选）、`category`（可选）、`project`（可选）、日期范围（可选） | 命中的页面或记录条目片段、相对路径及日期 |
| 读取 | `get_related_pages` | 获取与指定状态页或设定页通过双链相互关联的页面及相关记录 | `name`（`state/<类别>/<名称>` 或 `settings/<路径>`）、`depth`（可选） | 关联页面的相对路径、摘要与时间信息（仅状态页含时间信息）；包含目标页面双链或名称的学习记录片段 |
| 学习状态 | `write_page` | 新建学习状态页面，或整页重写已有状态页面 | `name`（`state/projects/<项目>`、`state/mastery/<名称>` 或 `state/traits/<名称>`）、`content`、`summary`、`base_version`（重写时必填） | 新版本标识；版本不匹配时拒绝写入并返回最新内容 |
| 学习状态 | `edit_page` | 对已有学习状态页面作局部替换修改 | `name`（`state/<类别>/<名称>`）、`edits`、`base_version`、`summary`（可选） | 同上 |
| 学习状态 | `move_page` | 在 `state/mastery/` 与 `state/traits/` 内重命名或移动状态页面，并同步改写仓库内所有指向它的双链（不支持移动或重命名 `state/projects/<项目>`） | `name`、`new_name`、`base_version` | 新版本标识及受影响并完成更新的页面与记录文件清单 |
| 学习状态 | `remove_page` | 删除 `state/mastery/` 或 `state/traits/` 状态页面；合并页面时指定 `redirect_to`，将原有双链改写为指向目标状态页 | `name`、`base_version`、`redirect_to`（可选） | 受影响并完成更新的文件清单 |
| 学习者设定 | `update_settings` | 新建、修改、重命名或删除跨项目学习者设定页面 | `page`（`settings/<路径>`，如 `settings/general`、`settings/workflows/<名称>`；兼容省略 `settings/` 前缀）、操作项（`content` + `summary`、`edits`、`new_page` 或 `remove`；`settings/general` 为固定保留入口，不可删除或重命名）、`base_version`（修改、重命名或删除已有页面时必填）、`confirmation` | 新版本标识或变更结果；版本不匹配时拒绝操作并返回最新内容 |

补充说明：
- **全仓库统一相对路径寻址**：所有页面与记录读取、状态修改及设定更新工具统一使用相对于数据仓库根目录的路径标识（去掉 `.md` 后缀），如 `settings/general`、`settings/workflows/笔记与归档规范`、`state/projects/cs336`、`state/mastery/缩放点积注意力`、`records/2026-11-20`（`update_settings` 对省略 `settings/` 前缀的调用自动补齐兼容；`project` 过滤参数传学习项目标识符如 `cs336`）。`state/` 的三个子目录各自独立校验文件名唯一，解除项目状态页与同名掌握状态页的命名冲突，同时省去 `write_page` 的独立类别参数。
- **新建项目无单独工具**：首次调用 `write_page` 创建 `state/projects/<项目>` 即完成学习项目建档（项目暂停或结项通过更新该页 frontmatter 的 `status` 字段与页内小结完成，不移动或删除文件）；学习材料由客户端通过本地文件工具或云端连接器直接读取，服务端不创建或扫描外部材料目录。
- **记录读取、条件筛选与间隔排序**：`read_pages` 支持按已知日期读取单日完整记录；`search_memory` 在不传 `query` 时支持按 `project` 与日期区间筛选记录条目（详细规格中设定默认返回条数上限），供跨多日阶段梳理使用。`list_pages` 支持按最近更新日期升序或降序排列，便于查看间隔较久未曾更新的状态页面。

## `start_session` 的返回

`start_session` 不修改记忆正文语义内容、不持久化会话状态，在对话开始学习、中途确定或切换学习项目、或间隔较长时间后续接对话时调用（底层仅在受管目录存在本地未提交人工改动时先行收录提交，并在配置远端时执行拉取）。返回内容由七部分组成：

1. **当前时间**：取自服务端配置时区的系统时钟。
2. **学习者设定**：`settings/general` 全文及版本标识；**`settings/` 下其余所有按需设定页（根级单页或 `workflows/`、`templates/` 等一级子目录页面）统一返回相对路径标识（`settings/<路径>`）与单行 `summary`**。
3. **项目状态**：指定了 `project` 时返回 `state/projects/<学习项目>` 全文（含 `status`）、版本标识与页面时间信息；未指定时返回所有学习项目的相对路径（`state/projects/<项目>`）、`status` 生命周期状态、摘要与最近更新日期。
4. **学习特征与掌握状态目录**：
   - `state/traits/` 下学习特征页面的全文、版本标识与页面时间信息（特征通过合并修订维持在一两页精炼规模）；
   - 与当前项目直接关联的掌握状态页面（由当前项目状态页中指向 `state/mastery/*` 的双链解析得出；指向 `settings/*` 或其他 `state/projects/*` 的双链不自动展开，由模型按需读取），返回其相对路径（`state/mastery/<名称>`）、`summary` 摘要与三项时间信息；
   - **其余全部掌握状态页面的轻量名称清单（含相对路径标识 `state/mastery/<名称>` 与最近更新日期，不含摘要与全文）**。提供全量名称清单使模型在进入新项目时即可看见过往积累的全部概念与能力页面，按需调用 `read_pages` 查阅详情，并沿用既有准确路径与名称建立双链，防止同义页面重复创建。
5. **最近的学习记录**：最近一个有记录日期中的条目（指定 `project` 时默认过滤该项目及无项目归属的通用条目）。
6. **近期变动提示**：
   - **上次状态写入后新增的学习记录**：服务端比对 `records/` 条目时间与 `state/` 最近一次由 `write_page` 或 `edit_page` 产生的提交时间，客观列出晚于该基准时间的记录条目（排除 `move_page`、`remove_page` 及人工直接编辑提交对基准时间的干扰）；
   - **学习者直接编辑过的页面**：最近一次页面写入提交（`write_page`、`edit_page`、`move_page`、`remove_page`、`update_settings`，排除仅追加记录的 `add_record_entry`）之后由学习者在本地直接修改过的页面相对路径（含本次 `start_session` 刚收录的人工改动；若人工编辑导致个别页面 frontmatter 格式异常，读取索引时降级容错并在元数据中提示）。
7. **对话标记**：请求上下文中无客户端自带会话标识时，若调用参数传入了 `conversation` 则原样沿用，否则新生成一个 6 位短标记返回。

## 对话标记的取得

`add_record_entry` 写入记录时，按以下优先级确定条目上的 6 位对话标记：
1. 客户端请求元数据中自带会话标识（如 ChatGPT 的 `_meta["openai/session"]`、Codex 的 `_meta.sessionId`）时，取该标识计算出的 6 位固定摘要；
2. 工具参数 `conversation` 非空时（由本地客户端钩子自动注入客户端会话 ID，或由模型传入 `start_session` 发放的短标记），若为长标识则取 6 位摘要，若已为 6 位短标记则直接使用；
3. 两者均无时，以 `-` 占位，记录正常写入。

服务端不持久化存储已发放的短标记，也不校验其归属，`start_session` 不产生会话状态副作用；`add_record_entry` 在返回结果中回显本次使用的标记，降低长对话中丢失参数的概率。这一设计与 MCP 协议（2026-07-28 版移除协议层会话绑定、改由应用层显式传递关联参数）保持一致。

## 服务端保证的规则

以下不变量由服务端代码直接保证，不依赖模型自律：

| 规则 | 服务端保证方式 |
|---|---|
| 学习记录只追加 | 不提供删除或覆写记录条目的工具；`add_record_entry` 仅在当日文件末尾追加；调用 `move_page` 或带 `redirect_to` 的 `remove_page` 时仅同步替换页面与记录中的目标双链（更新目标路径；原 `\|显示名` 与旧页面名称相同时同步更新为新页面名称，自定义显示文字保留） |
| 设定修改必附确认依据与入口保护 | 设定内容的语义修改仅通过 `update_settings` 执行（`settings/general.md` 为固定保留入口，不可删除、重命名或被其他页面覆盖；`move_page` 或带 `redirect_to` 的 `remove_page` 仅同步替换设定页中指向目标状态页的双链路径，不改变设定语义）；`update_settings` 强制检查 `confirmation` 非空，并将其写入 git commit 消息供核查 |
| 并发写入不静默覆盖 | 新建设定页或状态页，以及重命名或移动页面（`move_page`、`update_settings` 的 `new_page`）时，若所属目录内目标名称（不区分大小写）已存在则拒绝执行；重写、局部编辑、重命名或删除已有 `state/` 页面（`write_page`、`edit_page`、`move_page`、`remove_page`），以及修改、重命名或删除已有 `settings/` 页面，均必须传入读取时获得的 `base_version`，版本不一致时拒绝操作并返回磁盘最新内容与新版本号 |
| 页面 frontmatter 校验 | 新建、重写或局部编辑设定页与状态页时，校验最终页面的 `summary` 存在、单行且不超过 200 字符；对 `state/projects/<项目>` 页面，同时校验可选的 `status` 字段取值属于 `active`、`paused`、`completed`（缺省按 `active` 处理）。对本地编辑器人工修改导致 frontmatter 异常的既有文件，自动提交与读取索引时作降级容错并提示异常，不阻塞会话加载 |
| 跨进程锁、人工修改收录与异步推送 | 仓库同步与写操作通过基于数据仓库的跨进程文件锁串行执行（覆盖未提交改动收录、版本校验、文件落盘提交与后台远端拉取合并，支持远程单进程并发及本地多客户端 `stdio` 子进程安全共用同一数据仓库）；执行远端拉取或工具写入前，若检测到数据仓库受管目录（`settings/`、`state/`、`records/`）存在未提交的本地文件改动，先行自动生成带人工编辑标记（`manual`）的本地 `git commit`（若在写工具调用前触发，当次工具返回元数据中即附带本次收录的人工修改页面路径）；工具写操作落盘后立即完成本地 `git commit` 并返回工具结果；配置了 git 远端时，`start_session` 前执行拉取，写操作后在后台异步执行拉取合并与 `git push`（记录合并保留双方追加条目，状态页冲突或推送失败暂存并在下一次工具返回中说明） |
| 页面时间排除机械改写提交 | 记录条目时间取自服务端时钟；各状态页面的首次创建日期、最近更新日期和累计更新天数由服务端从文件 git 提交历史（启用 `--follow`）中统计内容变更提交得出，**排除 `move_page`、`remove_page` 的重命名与双链改写提交**（保留 `write_page`、`edit_page` 及带 `manual` 标记的人工编辑提交），也不因读取工具调用而改变 |
| 提供状态写入后的新增记录 | `start_session` 通过比对 `records/` 条目时间与 `state/` 最近一次由 `write_page` 或 `edit_page` 产生的提交时间，列出晚于该基准时间的记录作为近期变动线索（`move_page`、`remove_page` 与 `manual` 提交不推进该比较基准） |
| 目录内命名唯一、重命名边界与路径隔离 | 校验 `settings/`（允许根级单页或最多一级子目录）内相对路径不区分大小写唯一，校验 `state/projects/`、`state/mastery/`、`state/traits/` 各自单层子目录内文件名不区分大小写唯一（`move_page` 与 `remove_page` 仅作用于 `state/mastery/` 与 `state/traits/`，项目状态页 `state/projects/<项目>` 使用稳定标识符并通过 `status` 字段管理生命周期）；校验拒绝路径穿越字符及 Windows 保留设备名（如 `CON`、`PRN`、`AUX`、`NUL`、`COM1`–`COM9`、`LPT1`–`LPT9`，不区分大小写，命中时返回跨平台命名错误提示）；服务端所有文件访问严格限制在配置的数据仓库目录内 |
| 格式版本一致 | 启动时校验数据仓库根目录的 `FORMAT_VERSION`（基础版为 `2`），不匹配时拒绝启动并提示迁移 |
| 工具结果不夹带行为指令 | 返回结果仅含原始记忆文本与确定性系统元数据 |

多副本同步冲突处理：当本地与远端同时使用并通过 git 远端同步时，若两端在同一天向同一个 `records/YYYY-MM-DD.md` 追加了记录，拉取合并策略保留双方的追加条目并按时间排列。

## 典型调用时序

下图展示一次常规辅导中的工具调用关系。日常多轮交流中无需每轮调用写入工具；学习者作出明确决定时当场记录，局部观察过程完成或进入阶段停顿时一并追加记录与更新状态页，远端推送在后台异步完成。

```mermaid
sequenceDiagram
    participant L as 学习者
    participant M as 模型
    participant S as 记忆服务
    participant D as 数据仓库（本地 git）
    participant R as 远端 git（可选）
    L->>M: 提出问题或继续项目
    M->>S: start_session
    opt 受管目录有本地未提交改动
        S->>D: 自动收录生成 manual 提交
    end
    opt 配置了远端
        S->>R: 拉取最新提交
    end
    S->>D: 读取通用设定、按需设定摘要、项目状态、特征、关联摘要、全量页面名及近期记录
    S-->>M: 返回记忆与系统元数据
    loop 辅导推进过程
        L->>M: 讨论、分析或反馈结果
        opt 需要查阅已有概念详情或按需设定页
            M->>S: read_pages
            S->>D: 读取页面全文与 git 时间信息
            S-->>M: 返回全文与版本号
        end
        opt 出现明确决定或局部观察过程完成
            M->>S: add_record_entry / update_settings
            S->>D: 串行写入并本地 commit
            S-->>M: 立即返回结果
            S-)R: 后台异步 push（若配置远端）
        end
    end
    Note over M,S: 阶段停顿：子主题完成、方向切换或准备离开
    M->>S: read_pages（尚未取得版本号的待改状态页）
    M->>S: add_record_entry + edit_page / write_page
    S->>D: 校验 base_version，写入并本地 commit
    S-->>M: 返回新版本号
    S-)R: 后台异步 push（若配置远端）
```

## 与 v1 工具的对应关系

| v1 工具 | 基础版的调整 |
|---|---|
| `start_session` | 重写返回结构：指引迁入技能正文；新增按需设定摘要目录、掌握状态全量名称清单、排除机械改写提交的页面时间信息，以及最近一次 `write_page` / `edit_page` 之后新增的记录列表；移除材料目录扫描 |
| `list_sources`、`read_source`、`fetch_materials` | 取消，材料文件托管与按章拆分从记忆服务端剥离，改由客户端本地文件工具、云盘/Git 连接器及入库预处理承担 |
| `write_log`、`read_logs`、`search_logs` | 由 `add_record_entry`、`read_pages`（支持 `records/YYYY-MM-DD`）与 `search_memory`（支持按项目与日期区间筛选）取代 |
| `update_progress`、`read_progress`、`write_concepts` | 合并为通用的状态页面读写与重命名工具（`write_page`、`edit_page`、`move_page`、`remove_page`） |
| `read_standard` | 取消，记忆格式说明改为技能下的按需参考文件 `references/memory-format.md` |
