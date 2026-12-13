# 碧蓝航线数据记录

一个用于记录碧蓝航线舰船练级状态的小型 Web 应用。当前实现使用“模块化 Python 应用 + 标准库 + SQLite”，不依赖前端构建工具，便于部署和继续二次开发。

## 技术架构

### 运行形态

```text
浏览器前端
    ↓ HTTP / JSON
Python 标准库 HTTP Server
    ↓
业务规则层（Wiki 同步、CSV 导入、推荐排序）
    ↓
SQLite 数据库
```

- 后端框架：Python `http.server.ThreadingHTTPServer`，由 `blhx/web/server.py` 内的 `TrackerHandler` 统一处理路由。
- 数据库：SQLite，默认位于 `DATA_DIR/blhx-training.sqlite3`；推荐配置保存在 `DATA_DIR/config.json`。
- 前端：位于 `blhx/web/page.html` 的 HTML/CSS/JavaScript 页面，没有 Node.js 构建流程；站点图标为 `blhx/web/static/icon.png`，通过 `/icon.png` 提供。
- 外部数据源：碧蓝航线 Wiki 后端接口（MediaWiki revisions API 与 Semantic MediaWiki ask API）。
- CSV：通过标准库 `csv` 读写 UTF-8（带 BOM）`.csv`，Excel 与常见表格软件均可直接打开，没有引入额外依赖。
- 部署：单容器 Docker 部署，宿主机 `./data` 目录挂载到容器 `/data`。

### 项目结构

```text
.
├── app.py                     # 服务启动入口
├── bump_version.sh            # 本地版本号升级脚本
├── blhx/
│   ├── __init__.py
│   ├── core/                  # 通用基础设施
│   │   ├── constants.py       # 常量、排序规则与路径配置
│   │   ├── state.py           # 同步与导入任务状态
│   │   └── utils.py           # 时间与通用工具
│   ├── storage/               # 持久化层
│   │   ├── db.py              # SQLite 连接与表结构初始化
│   │   ├── config.py          # data/config.json 配置读写
│   │   └── history.py         # 操作历史记录与查询
│   ├── domain/                # 业务领域层
│   │   ├── tech.py            # 加成属性与舰种解析
│   │   ├── ships.py           # 舰船 CRUD、筛选与状态更新
│   │   ├── armaments.py       # 兵装 CRUD、筛选、状态与兵装推荐
│   │   └── recommendations.py # 单目标与按舰种分组推荐
│   ├── datasource/            # 外部数据源
│   │   └── wiki.py            # Wiki 抓取、解析与同步
│   ├── transfer/              # 数据导入导出
│   │   └── csv_io.py          # CSV 读写、导入任务与模板
│   ├── web/                   # Web 层
│   │   ├── server.py          # HTTP 路由与服务入口
│   │   ├── page.py            # 前端页面加载
│   │   ├── page.html          # 前端页面（推荐页面 / 练级列表 / 兵装列表 Tab）
│   │   └── static/icon.png    # 站点图标
├── tests/
│   ├── support.py             # 测试数据目录隔离
│   └── test_app.py            # Wiki 解析、CSV 读写、筛选与导入测试
├── Dockerfile                 # Python 3.12-slim-bookworm 镜像
├── VERSION                    # 应用与镜像版本号（<major>.<minor>.<patch>）
├── docker-compose.yml         # 拉取 Docker Hub 预构建镜像的部署配置
├── .github/workflows/         # GitHub Actions 自动构建与镜像推送
├── README.md
├── .dockerignore
└── .gitignore
```

### 数据模型

#### `ships`

| 字段 | 说明 |
| --- | --- |
| `id` | 自增主键 |
| `name` | 舰船名称，唯一；Wiki 同步时取 Wiki 页面 URL 解码后的名称 |
| `ship_type` | 舰种，取值见下方“舰种顺序”；风帆M、风帆S、风帆V 统一归一为 `风帆` |
| `rarity` | 稀有度，例如海上传奇、决战方案、普通、稀有、精锐、超稀有、最高方案 |
| `release_date` | 实装日期，格式 `YYYY-MM-DD` |
| `needs_training` | 是否需要练级；Wiki 同步时根据是否有加成属性自动写入 |
| `is_idling` | 是否已挂机；同步后为空，CSV 导入后写入 `0/1` |
| `is_trained` | 是否已练级完成；同步后为空，CSV 导入后写入 `0/1` |
| `wiki_url` | 舰船 Wiki 页面地址 |
| `tags` | 自定义标签，`/` 分隔（如 `小船`）；同步时按 `CUSTOM_SHIP_TAG_RULES` 写入，与舰种正交 |
| `created_at` / `updated_at` | UTC 时间戳 |

#### `tech_points`

| 字段 | 说明 |
| --- | --- |
| `id` | 自增主键 |
| `ship_id` | 关联 `ships.id` |
| `stage` | 加成阶段：解锁图鉴、达到120级 |
| `attribute` | 原始加成描述，例如 `战巡/战列/航战 耐久` |
| `bonus_ship_type` | 加成舰种，多个值用 `/` 分隔，例如 `战巡/战列/航战` |
| `bonus_attribute` | 加成属性，例如 `耐久`；用于“加成属性”精确筛选 |
| `points` | 保留字段，当前不再用于展示和筛选，固定为 `0` |

一艘舰船可以有多条 `tech_points` 记录。若某舰船没有任何有效加成属性，同步时会将 `needs_training` 写为 `否`；否则写为 `是`。`bonus_ship_type` 与 `bonus_attribute` 由 `attribute` 解析写入，是“加成舰种”“加成属性”筛选的依据。表结构只在建库时创建一次，不做旧库迁移：表结构不匹配时启动会直接报错，请删库后重新同步。

#### `armaments`

兵装数据，来源于 Wiki「特殊兵装」页面的「已实装角色一览」。

| 字段 | 说明 |
| --- | --- |
| `id` | 自增主键 |
| `ship_id` | 关联 `ships.id`，唯一，一艘舰船最多一条兵装 |
| `release_date` | 兵装实装日期，格式 `YYYY-MM-DD`；联动兵装为空 |
| `is_collab` | 是否联动兵装：`0` 常规、`1` 联动 |
| `collab_group` | 联动批次名，例如 `尼尔联动`；常规兵装为空 |
| `collab_order` | 联动兵装在 Wiki 列表中的先后顺序，从 1 开始；常规兵装为 0 |
| `is_built` | 是否已打造；同步后为空，页面标记或清除后写入 `0/1` |
| `is_enhanced` | 是否已强化；同步后为空，页面标记或清除后写入 `0/1` |
| `created_at` / `updated_at` | UTC 时间戳 |

兵装状态与其他业务数据一样保持“空 = 未记录”的语义，`NULL` 与 `0` 都会命中“未打造/未强化”筛选。同步只覆盖 Wiki 字段（日期、是否联动、联动批次与顺序），不会重置已标记的打造/强化状态。删除舰船会级联删除对应兵装；“清空数据”会同时清空该表。

#### `operation_logs`

记录状态更新、删除、清空和 CSV 导入等操作。`created_at` 使用带毫秒精度的 UTC 时间戳。单舰删除会通过外键级联删除关联 `tech_points`；“清空数据”会清空 `ships`、`tech_points`、`operation_logs`、`sqlite_sequence` 以及 `DATA_DIR/config.json`。

## 开发环境

- 推荐 Python：3.11 或更高版本；容器运行时使用 Python 3.12-slim。
- 第三方 Python 包：无。
- 数据库：Python 内置 `sqlite3`。
- 本地启动：

  ```bash
  python app.py
  ```

  默认访问 `http://localhost:8000`。

- 运行测试：

  ```bash
  python -m unittest discover -s tests
  ```

### 环境变量

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DATA_DIR` | `./data` | 正式数据目录（数据库与推荐配置） |
| `HOST` | `0.0.0.0` | HTTP 服务监听地址 |
| `PORT` | `8000` | HTTP 服务端口 |
| `WIKI_BASE_URL` | `https://wiki.biligame.com` | Wiki 站点地址 |
| `WIKI_REQUEST_INTERVAL` | `0.12` | 相邻 Wiki 请求之间的等待秒数 |
| `WIKI_CONCURRENCY` | `4` | 单舰 Wiki 页面并发请求数 |
| `WIKI_RETRY_COUNT` | `4` | Wiki 请求失败后的最大尝试次数 |
| `WIKI_RETRY_DELAY` | `1.5` | Wiki 请求重试的基础等待秒数，实际按指数退避 |
| `LOG_LEVEL` | `INFO` | 日志级别，例如 `INFO`、`WARNING`、`ERROR` |
| `USER_AGENT` | `BLHX-Training-Tracker/1.0` | 请求 Wiki 时的 UA |

配置文件 `DATA_DIR/config.json` 结构：

```json
{
  "next_ship_types": ["驱逐", "正航"],
  "target_limits": {
    "驱逐": {"is_idling": 1, "is_trained": 2}
  },
  "manual_targets": {
    "驱逐": {"is_trained": [580, 581]}
  }
}
```

推荐目标以**加成舰种**（`tech_points.bonus_ship_type`）为单位配置，例如 `驱逐`、`正航`、`轻航`。注意这里不是舰船自身的 `ships.ship_type`（航母）：加成舰种在 Wiki 数据里已拆成正航 / 轻航，推荐也按这个口径。

`next_ship_types` 的可配范围是**全部 15 个加成舰种 + 5 个标签位置目标**（`RECOMMEND_TARGET_ORDER`）：

- 展示顺序固定，见下方“推荐目标的固定顺序”（配置芯片与推荐表格共用同一顺序）。
- 自定义标签（`小船`、`联动`）在推荐里按前后排拆成位置目标：`小船前排`、`小船后排`、`联动前排`、`联动后排`、`联动潜艇`，固定排在全部舰种之后，按 `RECOMMEND_TAG_TARGET_ORDER` 的顺序。

`target_limits` 是每个目标的挂机/练级目标数量上限（1–10）；`manual_targets` 保存手动录入的舰娘 ID，数量不超过对应上限。

#### 推荐目标的固定顺序

推荐舰种配置芯片与推荐表格行都按同一个固定顺序展示（`RECOMMEND_SHIP_TYPE_DISPLAY_ORDER` + `recommend_target_sort_key()`）：

```text
战列 > 战巡 > 正航 > 轻航 > 航战 > 重炮 > 超巡 > 重巡 > 轻巡 > 驱逐
     > 其他（按名称拼音排序）
     > 小船前排 > 小船后排 > 联动前排 > 联动后排 > 联动潜艇
```

“其他”指未列入前 10 位的加成舰种（当前为潜艇、潜母、维修、运输、风帆），按 `SHIP_TYPE_PINYIN` 的拼音排序。标签位置目标固定排在最后。

注意这套顺序与筛选项「加成舰种」的 `BONUS_SHIP_TYPE_ORDER` 刻意分开：后者只决定筛选按钮顺序，两处不要合并。配置落盘时也按本顺序规范化（`save_next_ship_types()`）。

数据库路径由 `DATA_DIR` 派生为：

```text
DATA_DIR/blhx-training.sqlite3
```

它不是独立的环境变量。

## 功能细节

### 1. Wiki 数据同步

数据来源：

- MediaWiki revisions API：按舰娘标题读取 `{{舰娘图鉴}}` 原始模板内容。
- Semantic MediaWiki ask API：按舰娘分类分页查询名称、编号和实装日期。

同步逻辑：

1. 通过 `action=ask` 请求常规、联动、方案和 META 舰娘分类，并按实装日期升序分页读取。
2. 使用接口返回的页面标题作为数据库中的 `name`，避免假名或页面显示名影响主数据。
3. 如果数据库中已存在同名舰船，直接跳过。
4. 对新舰船以 `WIKI_CONCURRENCY` 个线程并发请求 `action=query` 的 revision wikitext；全局仍按 `WIKI_REQUEST_INTERVAL` 控制请求节奏。
5. 解析舰种、稀有度，以及解锁图鉴和达到120级对应的加成属性。
6. 将舰船与多条加成记录写入 SQLite。
7. `is_idling`、`is_trained` 初始为空，留给 CSV 导入或后续功能更新。

加成属性解析自以下 Wiki 字段：

- `解锁图鉴属性加成`
- `达到120级属性加成`

突破至满星加成不解析。

风帆M、风帆S、风帆V 在解析与入库时统一归一为 `风帆`。

同步结束时还会重算全部舰船的标签：联动标签的成员来自 Wiki [分类:联动舰娘](https://wiki.biligame.com/blhx/分类:联动舰娘)，通过 `categorymembers` 接口抓取后写入 `ships.tags`，详见下方“自定义标签”。

同步是异步执行的，前端通过 `/api/sync/status` 轮询进度，并在弹窗中实时展示总进度、新增、跳过和错误数量。从发起请求到同步结束、页面数据刷新完成，页面始终被全屏 loading 遮罩锁定；首次发起和再次同步时都会重置进度并立即显示转圈提示。

少量同步复用上述抓取和解析流程。点击“少量同步”后输入一个或多个舰娘名称；同步前会通过 Wiki 后端接口精确匹配名称，因此也支持数据库中尚不存在的舰娘。匹配成功后只同步这些舰娘，并覆盖对应的 Wiki 字段和加成记录。

### 1.1 兵装数据解析

兵装数据来自 <https://wiki.biligame.com/blhx/特殊兵装>，只解析「已实装角色一览」到「联动兵装为活动赠送」之间的列表：

- 每个 `<li>` 是一批兵装。行首显示具体日期的是常规兵装，日期取行首链接的**显示文本**；显示「XX联动」的是活动赠送的联动兵装。
- 每艘舰船由同一页面内的两个 `<a>` 组成。第二个 `<a>` 的 `span.AF` 是兵装页显示名（可能是假名，例如「简·布罗伊」），`title` 属性始终是舰船原始名称（「让·巴尔」）。因此直接取 `title`，不需要逐舰请求舰娘页面。
- 有日期的行即使带「特别活动赠送」备注（如 `特装型布里MKIII`）仍按常规兵装处理，日期取页面显示日期。
- 联动没有具体实装日期，`release_date` 留空，用 `collab_group` 记录批次、`collab_order` 记录在 Wiki 列表中的先后顺序。
- 兵装页面里出现的舰船如果不在舰船库中（例如舰船本身缺少实装日期而未入库），只记录一条警告日志并在同步消息里说明数量，不当作同步失败。

全量同步会在舰船同步完成后抓取并写入全部兵装；少量同步只更新所选舰娘对应的兵装。兵装抓取失败不会让整次同步报错，错误会写入同步弹窗的错误列表。

### 2. CSV 批量导入

导入模板列：

| 列名 | 可填值 |
| --- | --- |
| 舰船名称 | 需要与数据库中的 `name` 完全一致 |
| 是否已挂机 | `是` / `否` |
| 是否已练级完成 | `是` / `否` |

处理规则：

- 按舰船名称精确匹配数据库记录。
- 未匹配到的记录跳过，并在结果表中标注“未匹配到数据跳过”。
- 状态列只接受 `是` 或 `否`，其他值跳过。
- 与全量同步一致，导入在后台任务中执行，页面通过进度弹窗轮询展示已处理、跳过和错误数量。
- 导入完成后从 `/api/import/result` 下载 `.csv` 结果文件，包含原值、处理状态和处理说明。
- 导入中重复上传会被拒绝；完成前结果文件不可下载。
- 服务端不会把导入文件或结果文件永久写入磁盘，结果保存在进程内状态中并通过 HTTP 响应下载。
- 导入完成后页面会先下载结果文件，再整页刷新，避免前端残留筛选状态或缓存数据造成显示遗漏。
- 从上传 CSV、后台处理到下载触发后的页面刷新，持续显示全屏进度遮罩；上传或查询进度失败时显示错误并解除遮罩。

模板下载接口：

```text
GET /api/template
```

导入接口：

```text
POST /api/import          # 上传 CSV，校验通过后启动后台导入
GET  /api/import/status   # 导入进度（与同步进度字段一致）
GET  /api/import/result   # 下载导入结果 CSV
```

### 3. 推荐下一个目标

推荐接口：

```text
GET /api/next?mode=idle&ship_types=驱逐
GET /api/next?mode=train&ship_types=正航
GET /api/next?mode=train&ship_types=驱逐&ship_types=重巡
GET /api/config
POST /api/config
GET /api/next-options
GET /api/next-group?ship_types=驱逐&ship_types=重巡
GET /api/operations?limit=200
```

`ship_types` 传加成舰种，可重复传多个。风帆 M/S/V 等别名会归一为同一加成舰种。

| 接口 | 无候选时的行为 |
| --- | --- |
| `GET /api/next` | 返回 `{"ship": null}` |
| `GET /api/next-group` | 返回 200，没有目标项的行被过滤；全部为空时返回空 `rows` |

`GET /api/next-options` 返回全部推荐目标（`ship_types`，15 个加成舰种 + 2 个标签），每项含 `ship_type`、`is_tag`、`has_priority_table`、`priority`（该舰种的属性优先级表，标签为空）以及当前挂机/练级候选数量，顺序即 `RECOMMEND_TARGET_ORDER`。

推荐舰种配置与舰船现状解绑：

- 可选舰种只取决于舰种是否合法，不要求当前存在可练级舰娘。空库也可以先把舰种配置好。
- 暂时没有候选的舰种照常展示，按钮计数显示 `挂机0 / 练级0`。
- 配置会持久保留；后续同步或导入出现新的可练级舰船后，推荐页面按既有配置自动出现对应目标，无需重新配置。
- 舰种全部练级完成后配置同样保留，等待下一批舰船。
- 保存配置只校验舰种合法性，非法舰种仍会以“舰种不存在”拒绝；`GET /api/next` 的“舰种不存在或已无可练级舰娘”语义保持不变。

页面展示可选舰种，点选即自动保存、取消选择即自动移除对应的推荐配置，并在右下角弹出“推荐舰种已更新”通知，不再需要点“确认推荐”。

推荐舰种按固定顺序展示：战列、战巡、航母、轻航、重巡、轻巡、驱逐，其余舰种按名称拼音排序。推荐目标表格中，挂机与练级都没有目标项的舰种不展示空行；舰种按钮本身仍然展示，便于查看计数和调整目标数量。

每个舰种单独占一行，挂机目标与练级目标各自维护一个数量上限（1–10，默认 1），可用 `+` / `-` 调整。每个目标位支持手动录入舰娘：录入列表从表格数据中按舰种筛选，并支持关键字模糊查询，已录入项会打勾，再次点击即取消录入；录入数量不能超过上限。手动录入优先占用名额，剩余名额由自动推荐按加成舰种优先级、稀有度、名称补齐。推荐结果中的“挂机完成”“练级完成”按钮可直接更新状态，并自动刷新舰船表格、候选数量与推荐结果。在推荐结果或舰船表格中标记“练级”时，如果舰娘尚未挂机，系统会同时自动标记为已挂机完成。

#### 兵装推荐

工具中的兵装只有「是否联动」一个类型维度，不足以像舰种那样做配置，因此兵装推荐不做类型选择，直接在推荐页面固定列出两行，且**常规兵装优先（在上），联动兵装在后**：

```text
GET /api/armament-next-group?mode=both
```

- 每行分“打造目标”和“强化目标”，与舰种推荐的交互一致：展示 `已选 / 上限`、`+` / `-` 调整上限（1–10）、`录入` 打开候选弹窗、手动录入优先占位、剩余名额自动补齐。
- 自动补齐排序：`海上传奇 > 决战方案 > 最高方案`，这三个之外的稀有度（普通、稀有、精锐、超稀有）不做高低区分，一律按实装日期升序；联动兵装没有实装日期，按 Wiki 列表顺序。名称只用于日期相同时兜底。
- 兵装推荐的稀有度规则与舰船推荐不同：舰船推荐仍是完整七级稀有度优先级，兵装推荐见 `ARMAMENT_RARITY_PRIORITY`，不要复用 `RARITY_PRIORITY_ORDER`。
- 推荐结果中的“打造完成”“强化完成”按钮可直接更新兵装状态，并自动刷新兵装列表与推荐结果。
- 兵装推荐的舰船名称与舰船推荐、两个列表一致，点击可在新窗口打开该舰船的 Wiki 页面。
- 手动录入保存在 `data/config.json` 的 `armament_manual_targets`，数量上限保存在 `armament_target_limits`，分组固定为 `collab` 与 `normal`。
- 兵装标记完成或删除后会自动从手动录入中移除，释放名额。
- 两组都没有目标时（例如尚未同步兵装）整行不展示；都没有可推荐内容时展示空态提示。
- 展示顺序由 `ARMAMENT_RECOMMEND_GROUP_ORDER`（常规、联动）控制，与筛选项顺序 `ARMAMENT_GROUP_ORDER`（联动、常规）刻意分开，不要合并成同一个常量。

`mode` 含义：

| 模式 | 筛选条件 |
| --- | --- |
| `idle` | `needs_training = 是` 且 `is_idling = 否` |
| `train` | `needs_training = 是`、`is_trained = 否` 且 `is_idling = 是` |

推荐以**加成舰种**为单位逐行展示（如「驱逐」「正航」各一行），行顺序即上文「推荐目标的固定顺序」：战列 > 战巡 > 正航 > 轻航 > 航战 > 重炮 > 超巡 > 重巡 > 轻巡 > 驱逐 > 其他（按名称）> 标签位置目标（小船前排/后排、联动前排/后排/潜艇）。

**加成舰种行内候选顺序**：

1. 该舰在该加成舰种下的属性优先级：取它命中的加成属性里在 `TECH_PRIORITY_BY_TYPE` 中排最前的一项（`ship_tech_priority_score()`）。
2. 稀有度优先级。
3. 舰船名称。

候选只取真正提供该加成舰种的舰船：`tech_points.bonus_ship_type` 按 `/` 拆分后包含该舰种即可。

**同一艘船在一次推荐结果里只出现一次**：行按上面的固定顺序依次处理，被排在前面的目标推荐过的舰船，后续目标不再推荐它。例如「奇尔沙治」的 `bonus_ship_type` 是 `战巡/战列/航战`，同时配置了战列、战巡、航战后，它只出现在最靠前的「战列」行；战巡与航战行如果没有其他候选，会因此被整行过滤掉（与“没有目标项的行不展示”同一条规则）。

- 挂机与练级各自独立去重：两者候选集本身互斥（挂机要求未挂机、练级要求已挂机），所以一条船不会因为同时出现在两列而被误吞。
- 手动录入同样受顺序约束：如果手动录入的舰船已经被更靠前的目标推荐，它不会在后一行重复展示，而是计入该行的「录入不可用，已按自动推荐补齐」提示，名额由自动推荐补齐。想让某艘船归到靠后的目标，请取消它前面目标的手动录入，或不要配置更靠前的目标。
- 每行的「待挂机 / 待练级」计数仍是该目标自己的待办总数（与舰种配置芯片一致），不做跨目标去重，因此可能大于该行实际推荐出的人数。

#### 标签推荐

`小船`、`联动` 在推荐里按前后排拆分后作为推荐目标，与加成舰种并列展示，但排在全部舰种之后（`RECOMMEND_TAG_TARGETS`）：

| 推荐目标 | 标签 | 位置 | 命中舰种 |
| --- | --- | --- | --- |
| `小船前排` | `小船` | 前排 | 驱逐、轻巡、重巡、超巡 |
| `小船后排` | `小船` | 后排 | 其余舰种（排除前排与潜艇） |
| `联动前排` | `联动` | 前排 | 驱逐、轻巡、重巡、超巡 |
| `联动后排` | `联动` | 后排 | 其余舰种（排除前排与潜艇） |
| `联动潜艇` | `联动` | 潜艇 | 潜艇、潜母 |

舰种筛选项仍保留整体标签（`小船`、`联动`），不拆分；拆分的只是推荐目标。

它们与加成舰种行的关键差异：

- **不附加“需要练级 = 是”**：标签船普遍没有科技点（`needs_training = 0`），带上该条件结果恒为空。舰种行要求“需要练级 = 是”，标签位置行不要求。
- **匹配用 `ships.tags` + 位置舰种**：标签按 `instr('/' || tags || '/', '/标签/') > 0` 精确匹配，再按 `ships.ship_type` 过滤位置。前排取 `FRONT_ROW_SHIP_TYPES`，潜艇取 `SUBMARINE_SHIP_TYPES`，后排用排除法（既不是前排也不是潜艇），新增舰种不会被漏掉。
- **行内排序不同**：标签船没有加成属性，因此没有属性优先级可用，改为 **稀有度优先级 > 实装日期（升序，空日期排最后）> 名称**。
- **行标记**：接口返回的 `is_tag` 为 `true` 时表示标签行，`tag` / `position` 给出所属标签与位置，前端会额外标注“标签 · 位置”徽标。
- **旧配置兼容**：`next_ship_types` 里残留的整标签目标（`小船`、`联动`）读入时由 `expand_recommend_target()` 展开成位置目标，`target_limits` 与 `manual_targets` 的旧条目也一并带到新目标，不会被丢弃。

稀有度优先级从高到低：

```text
海上传奇 > 决战方案 > 普通 > 稀有 > 精锐 > 超稀有 > 最高方案
```

该顺序只用于推荐排序；筛选按钮的展示顺序见下文“筛选项顺序”。

加成舰种优先级：

| 加成舰种 | 优先级从高到低 |
| --- | --- |
| 战列 | 装填 > 命中 > 炮击 > 防空 > 耐久 > 其他 |
| 正航 | 装填 > 命中 > 航空 > 防空 > 其他 |
| 轻航 | 装填 > 命中 > 航空 > 防空 > 其他 |
| 重巡 | 机动 > 炮击 > 装填 > 命中 > 雷击 > 防空 > 耐久 > 其他 |
| 轻巡 | 机动 > 炮击 > 命中 > 装填 > 雷击 > 防空 > 耐久 > 其他 |
| 驱逐 | 机动 > 炮击 > 装填 > 雷击 > 命中 > 其他 |
| 潜艇 | 雷击 > 其他 |

没有独立表的加成舰种（战巡、超巡、重炮、潜母、维修、运输、风帆、航战）统一走 `DEFAULT_TECH_PRIORITY`，它们仍可作为科技点行被配置与推荐，只是组内顺序退化为默认优先级。

#### 自定义标签

标签（`ships.tags`）与舰种正交：一艘舰船可以同时有自己的原舰种和多个标签，因此标签筛选与舰种筛选互不影响，同一艘小船既能被“航母”筛到，也能被“小船”筛到。

| 标签 | 来源 | 判定规则 |
| --- | --- | --- |
| `小船` | 本地规则型（`CUSTOM_SHIP_TAG_RULES`） | 没有科技点（`needs_training = 0`）且名称以“小”开头 |
| `联动` | 名称集合型（`CATEGORY_SHIP_TAGS`） | 出现在 Wiki [分类:联动舰娘](https://wiki.biligame.com/blhx/分类:联动舰娘) 中 |

标签有两种来源，最终都落到同一个 `ships.tags` 列：

- **本地规则型**：用 SQL 从舰船自身字段判定，规则登记在 `CUSTOM_SHIP_TAG_RULES`。
- **名称集合型**：成员无法用本地字段表达，由同步流程从 Wiki 分类抓取后传入。联动用 MediaWiki 的 `categorymembers` 接口按标题取成员（`fetch_collab_ship_names()`），比解析分类页 HTML 稳定，且支持超过 500 条的分页续取。

**规则负责“写”，`tags` 列负责“读”**：`refresh_ship_tags()` 只在同步时计算并写入 `ships.tags`；筛选、推荐计数与候选一律匹配 `tags` 列，不会用规则现算。

- **同步写入**：`insert_ship()` 写入舰船后调用 `refresh_ship_tags()`，按规则算出标签并落库。全量同步结束时会重算全部舰船的标签（同时抓取联动分类），少量同步只刷新本次涉及的舰船。
- **联动分类抓取失败**：只记入同步错误列表，不让整次同步失败，其它标签照常写入。未提供名称集合时联动标签按不命中处理。
- **多标签共存**：一艘舰船可同时命中多个标签，`tags` 用 `/` 拼接，例如既是小船又是联动的舰船写成 `小船/联动`。
- **未同步时筛不到**：存量库升级后 `tags` 为空，此时按标签筛选为空、推荐计数为 0，跑一次全量同步即可补齐。舰种筛选不依赖标签，始终可用。这样标签与“同步产出的数据”语义一致，也适用于未来依赖 Wiki 抓取、无法用本地字段推导的标签。
- **匹配方式**：`ships.tags` 按 `/` 分隔，筛选用 `instr('/' || tags || '/', '/标签/') > 0` 做成员精确匹配，不会因子串误命中。
- **筛选与配置**：标签并入“舰种”筛选项，排在常规舰种之后；推荐里则按前后排拆成位置目标后配置（见上文“标签推荐”）。
- **展示**：练级列表的舰种列显示为 `原舰种（标签1、标签2）`。

### 4. 页面 Tab 分区

页面顶部有三个 Tab，用于区分不同用途的数据：

| Tab | 内容 | 状态 |
| --- | --- | --- |
| 推荐页面 | 推荐舰种配置、推荐目标与兵装推荐 | 已实现，默认选中 |
| 练级列表 | 舰船名称搜索、筛选项、舰船表格与状态操作 | 已实现 |
| 兵装列表 | 兵装名称搜索、筛选项、兵装表格与状态操作 | 已实现 |

交互约定：

- 默认进入“推荐页面”；切换 Tab 时用地址栏 hash（`#training`、`#equipment`）记住当前位置，刷新后回到同一分区，推荐页面不写 hash。
- Tab 支持键盘操作：`←` / `→` 循环切换，`Home` / `End` 跳到首尾，切换后焦点跟随当前 Tab。
- Tab 切换只切换展示，不重新请求数据；面板内容在页面初始化时统一加载。
- 全站提示条（`#message`）位于“练级列表”内；当错误发生时当前不在该 Tab，会同时以右下角 toast 提示，避免错误信息不可见。
- 三个面板互斥展示：推荐配置、舰船推荐与兵装推荐只在推荐页面出现，舰船筛选与表格只在练级列表出现，兵装筛选与表格只在兵装列表出现。
- 移动端（`max-width:820px`）适配：三个 Tab 等分展示，可用宽度不足时横向滚动而不换行；`hover` 样式仅对支持悬停的设备生效，避免触屏点选后样式粘连；切换 Tab 会自动回到页面顶部，避免长列表滚动到底后切到短面板看到空白；容器左右使用 `env(safe-area-inset-left/right)`，适配刘海屏横屏。

### 4.1 兵装列表

兵装列表的筛选维度只有「是否联动」一个类型维度，因此不提供类型选择，直接用分组筛选：

| 筛选项 | 取值 |
| --- | --- |
| 舰种 | 与练级列表同源，来自 `SHIP_TYPE_ORDER` |
| 稀有度 | 与练级列表同源，来自 `RARITY_FILTER_ORDER` |
| 是否联动 | 全部 / 是（联动）/ 否（常规） |
| 已打造 | 全部 / 是 / 否，并展示未打造数量 |
| 已强化 | 全部 / 是 / 否，并展示未强化数量 |
| 完成状态 | 全部 / 未完成（打造与强化至少一项未完成） |

表格列固定为“舰船名称、舰种、稀有度、是否联动、分类、实装日期、是否已打造、是否已强化、操作”。常规兵装按实装日期倒序（最新的在前），联动兵装没有日期，按 Wiki 列表顺序排在最后；分类列对联动兵装额外展示批次名。联动兵装的实装日期列显示 `—`。舰船名称与练级列表一致，点击在新窗口打开对应舰船的 Wiki 页面，地址取 `ships.wiki_url`，接口 `GET /api/armaments` 的每条记录附带 `wiki_url` 字段。

操作列顺序固定为“打造完成”“强化完成”“清除数据”“删除”：

- 标记为强化完成时自动联动标记为打造完成；取消强化不会回退打造状态。
- “清除数据”把 `is_built` 与 `is_enhanced` 一并恢复为 `NULL` 并写入操作历史。
- “删除”只删除该条兵装，舰船记录保留；“清空数据”会连同兵装一起清空。

兵装状态查询接口：

```text
GET /api/armaments
```

支持的查询参数：

| 参数 | 说明 |
| --- | --- |
| `name` | 舰船名称模糊查询 |
| `ship_type` | 舰种精确匹配 |
| `rarity` | 稀有度精确匹配 |
| `group` | `collab`（联动）/ `normal`（常规），兵装唯一的类型筛选入口 |
| `is_built` | `是` / `否` |
| `is_enhanced` | `是` / `否` |
| `pending` | `是` 时只返回“未完成”兵装（打造与强化至少一项未完成，`NULL` 与 `0` 都命中），其他取值视为不筛选 |

接口返回的每条兵装除名称、舰种、稀有度与打造/强化状态外，还附带所关联舰船的 `ship_id` 与 `wiki_url`（与舰船表同源，用于名称链接跳转 Wiki）。

### 5. 查询与筛选

查询接口：

```text
GET /api/ships
```

支持的查询参数：

| 参数 | 说明 |
| --- | --- |
| `name` | 舰船名称模糊查询 |
| `ship_types` | 舰种精确匹配，可重复传多个；风帆M/S/V 均视为 `风帆` |
| `rarity` | 稀有度精确匹配 |
| `bonus_ship_type` | 加成舰种精确匹配，按 `bonus_ship_type` 中的任一项命中 |
| `bonus_attribute` | 加成属性精确匹配，按 `bonus_attribute` 命中 |
| `needs_training` | `是` / `否` |
| `is_idling` | `是` / `否` |
| `is_trained` | `是` / `否` |

接口返回：

```json
{
  "ships": [
    {
      "id": 1,
      "name": "武藏",
      "ship_type": "战列",
      "rarity": "海上传奇",
      "bonus_ship_types": ["战巡", "战列", "航战"],
      "release_date": "2023-08-17",
      "needs_training": true,
      "is_idling": null,
      "is_trained": null,
      "wiki_url": "https://wiki.biligame.com/blhx/%E6%AD%A6%E8%97%8F",
      "tech_points": [
        {
          "stage": "解锁图鉴",
          "attribute": "战巡/战列/航战 耐久",
          "bonus_ship_type": "战巡/战列/航战",
          "bonus_attribute": "耐久",
          "points": 0
        }
      ]
    }
  ]
}
```

## HTTP 接口一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/` | Web 页面 |
| `GET` | `/api/ships` | 查询舰船列表 |
| `GET` | `/api/filter-options` | 获取各筛选项及其固定顺序 |
| `GET` | `/api/config` | 读取推荐舰种、数量上限与手动录入配置 |
| `POST` | `/api/config` | 保存推荐舰种配置 |
| `POST` | `/api/target-limit` | 保存某舰种挂机/练级目标数量上限（1–10） |
| `POST` | `/api/manual-target` | 录入/取消某舰种某模式的手动目标舰娘 |
| `GET` | `/api/next` | 获取下一个挂机或练级目标 |
| `GET` | `/api/next-options` | 获取可配置的推荐舰种及候选数量 |
| `GET` | `/api/next-group` | 按舰种分别获取挂机与练级推荐 |
| `GET` | `/api/armaments` | 查询兵装列表与未处理数量 |
| `GET` | `/api/armament-next-group` | 分别获取打造与强化推荐（常规在前、联动在后） |
| `POST` | `/api/armament/status` | 更新单件兵装的已打造或已强化状态 |
| `POST` | `/api/armament/clear-status` | 清除单件兵装的打造与强化状态 |
| `POST` | `/api/armament/delete` | 删除单件兵装 |
| `POST` | `/api/armament-target-limit` | 保存某兵装分组打造/强化目标数量上限（1–10） |
| `POST` | `/api/armament-manual-target` | 录入/取消某兵装分组某状态的手动目标兵装 |
| `GET` | `/api/operations` | 查询操作历史 |
| `POST` | `/api/sync` | 启动 Wiki 同步 |
| `GET` | `/api/sync/status` | 查询同步进度 |
| `GET` | `/api/template` | 下载 CSV 导入模板 |
| `POST` | `/api/import` | 上传 CSV 并启动后台导入 |
| `GET` | `/api/import/status` | 查询导入进度 |
| `GET` | `/api/import/result` | 下载导入结果 CSV |
| `POST` | `/api/ship/status` | 更新单舰已挂机或已练级状态 |
| `POST` | `/api/ship/clear-status` | 清除单舰已挂机与已练级状态 |
| `POST` | `/api/ship/delete` | 删除单舰及其加成记录 |
| `POST` | `/api/ships/clear` | 清空全部业务数据与配置 |

Web 页面筛选：

- 舰种、稀有度、加成舰种、加成属性和三个状态筛选均为平铺按钮，点选后立即重新查询。
- 舰种筛选项在常规舰种之后追加自定义标签（`小船`、`联动`），标签与舰种正交，筛标签不会影响原有舰种筛选。
- 筛选项末尾（“已练级”之后）为“完成状态”，可选“全部”与“未完成”，默认选中“未完成”；“未完成”筛选未挂机或未练级的舰船（两项都已完成才算完成），与“已挂机”“已练级”筛选按 AND 组合。
- 各筛选项顺序固定由后端 `/api/filter-options` 下发，前端不再按数据排序。
- 舰种与加成属性同时筛选时按 AND 组合；若要按“某舰船提供的加成面向哪个舰种”筛选，请使用“加成舰种”。
- 推荐目标点选即保存、取消即删除，配置保存在 `data/config.json` 的 `next_ship_types`；可选项是 15 个加成舰种 + 5 个标签位置目标（小船前排/后排、联动前排/后排/潜艇）。舰种筛选项里的 `小船`、`联动` 仍为整体标签，不受推荐拆分影响。
- 每个推荐目标的挂机/练级目标数量保存在 `target_limits`，手动录入舰娘保存在 `manual_targets`，键都是推荐目标（加成舰种或标签位置目标）。标签位置目标的手动录入只列出标签命中且位置相符的舰船。
- 推荐结果按舰种逐行展示挂机与练级目标，并提供“挂机完成”“练级完成”快捷按钮；操作后自动刷新表格与推荐数据。
- 推荐表格的类型列展示该行当前的待办数量：舰种行显示“待挂机 / 待练级”，兵装行显示“待打造 / 待强化”。舰种行的计数与舰种徽标同源（需要练级且未练级，其中未挂机计入待挂机、已挂机计入待练级），兵装行与兵装推荐分组徽标同源。
- 页面顶部提供“操作历史”弹窗，记录状态更新、删除、清空和 CSV 导入等操作内容与毫秒级时间点。
- 舰船名称在练级列表、推荐页面（舰船与兵装两处）和兵装列表中都是可点击的 Wiki 链接，点击后在新窗口打开对应舰船页面；地址统一取 `ships.wiki_url`，由前端 `wikiLink()` 渲染，地址缺失时退回纯文本。
- 舰船名称输入后自动模糊查询。
- 页面默认选中“需要练级 = 是”与“完成状态 = 未完成”，“已挂机”“已练级”默认为全部。
- 舰种里选中自定义标签（`小船`、`联动`）时，“需要练级”会自动回到“全部”：标签与是否需要练级正交，小船本身就是无科技点，若保留“是”会把结果滤空。
- “已挂机”“已练级”筛选行在筛选项之后显示当前其他筛选条件下未挂机、未练级的舰船数量，统计时忽略本字段自身的筛选；`/api/ships` 的 `status_counts` 同时返回 `pending`（未完成数量）。
- 兵装列表的“已打造”“已强化”同样在筛选项之后显示未打造、未强化数量，`/api/armaments` 的 `status_counts` 也返回 `pending`；“未完成”筛选未打造或未强化的兵装（两项都已完成才算完成），与“已打造”“已强化”筛选按 AND 组合。
- 列表默认按实装日期倒序排列（最新的在前，没有实装日期的排在最后；同日按名称）。该顺序只作用于练级列表与兵装列表的筛选表格，推荐表格的行内推荐顺序不受影响。
- 兵装列表默认选中“完成状态 = 未完成”，并按“常规在前（实装日期倒序）、联动在后（Wiki 列表顺序）”排列；兵装列表与舰船列表各自维护筛选状态。
- 页面顶部提供“少量同步”按钮，点击后可输入一个或多个舰娘名称启动同步。
- 页面顶部提供“全量同步”按钮，点击后需要通过网页内弹窗二次确认才会发起同步。
- 页面顶部提供“清空数据”按钮；确认后清空全部舰船、加成记录、兵装数据、操作历史、推荐舰种配置、兵装推荐配置和数据库自增序列，同步进行中会拒绝清空。
- 表格操作列按钮顺序固定为“挂机完成”“练级完成”“清除数据”“删除”，前两个按钮与推荐区的文案一致，仅在对应状态未完成时显示；“清除数据”仅在存在挂机或练级状态时出现，点击后把两项状态一起恢复为未记录；删除前会通过网页内弹窗二次确认。
- 全量同步、少量同步、CSV 导入、标记完成、清除状态、删除、清空数据、推荐舰种保存、目标数量调整及手动录入/取消等写操作均显示全屏 loading，并阻止背景鼠标与键盘操作。普通写操作在请求及关联数据刷新完成后解除遮罩；失败也会解除并显示错误。多个请求重叠时，必须全部完成后才恢复页面交互。
- 页面兼容手机与平板访问：窄屏（≤820px）下舰船列表与推荐目标改为带字段名的卡片式布局，工具栏双列排列，按钮与表单项放大到触控尺寸，弹窗可滚动并使用系统安全区留白；更宽屏幕的舰船表格在自身区域内横向滚动，不影响整页布局。

`POST /api/sync` 请求体：

全量同步：

```json
{}
```

少量同步：

```json
{
  "ship_names": ["武藏", "古鹰"]
}
```

`POST /api/ship/status` 请求体：

```json
{
  "id": 1,
  "field": "is_idling",
  "value": true
}
```

`POST /api/ship/delete` 请求体：

```json
{
  "id": 1
}
```

## Docker 部署

首次部署时拉取 Docker Hub 上的预构建镜像并启动：

```bash
docker compose pull
docker compose up -d
```

停止：

```bash
docker compose down
```

查看日志：

```bash
docker compose logs -f
```

数据持久化目录：

```text
./data -> /data
```

SQLite 文件位于：

```text
./data/blhx-training.sqlite3
```

确认容器内运行的版本：

```bash
docker compose exec blhx-training python -c "from blhx.core.version import APP_VERSION; print(APP_VERSION)"
curl -s http://localhost:8000/api/version
```

### 版本、自动构建与 GitHub Release

版本号唯一来源是仓库根目录的 `VERSION` 文件，格式为 `<major>.<minor>.<patch>`，由本地手动修改；工作流不修改、不提交 `VERSION`。应用通过 `/api/version` 和页面标题下方的 `v<版本>` 展示该值，容器启动时的 `Server` 响应头也使用它。

发版步骤：

1. 本地升级版本号，用内置脚本交互选择大版本或小版本：

```bash
./bump_version.sh
```

脚本会展示当前版本与升级后的版本，确认后只修改 `VERSION`，不会自动提交；也可以直接指定类型或跳过确认：

```bash
./bump_version.sh minor      # 小版本：1.0.1 -> 1.1.0
./bump_version.sh major      # 大版本：1.0.1 -> 2.0.0
./bump_version.sh patch -y   # 修订版本：1.0.1 -> 1.0.2，不询问
```

脚本只依赖 `bash`，大版本会归零 minor 与 patch，小版本会归零 patch；`VERSION` 格式不合法时直接报错且不改动文件。

2. 提交并推送到 `main`。
3. GitHub Actions 读取 `VERSION` 构建 `linux/amd64,linux/arm64` 多架构镜像，推送 `akise/azur-lane-level-trace:latest` 与 `akise/azur-lane-level-trace:<VERSION>` 两个标签。
4. 同时创建 Git 标签 `v<VERSION>` 与同名 GitHub Release；发布说明列出上一版本标签以来的每个提交，包含短 hash、GitHub 提交链接和完整 commit message（多行正文一并附上）。

发布说明由 `.github/scripts/generate_release_notes.sh` 生成，本地可预览：

```bash
REPOSITORY=akiakise/AzurLaneLevelTrace VERSION=1.0.1 TAG=v1.0.1 \
  OUTPUT=/tmp/release-notes.md ./.github/scripts/generate_release_notes.sh
```

工作流文件为 `.github/workflows/docker-publish.yml`。若 `v<VERSION>` 的 Release 已存在，说明本次推送没有改版本，工作流会自动跳过，不会覆盖已有镜像和 Release；需要重新发布同一版本时，在 Actions 页面手动触发 `workflow_dispatch` 并勾选 `force`。

镜像标签只保留 `<VERSION>` 与 `latest`，不再推送 sha 标签。版本号不合法的推送会直接失败，不会产出镜像。

首次使用前，在 Docker Hub 创建公开仓库 `azur-lane-level-trace`，并在 GitHub 仓库的 `Settings > Secrets and variables > Actions` 中添加：

- `DOCKERHUB_USERNAME`：Docker Hub 用户名 `akise`。
- `DOCKERHUB_TOKEN`：Docker Hub 账号设置中创建的 Access Token，权限选择 `Read & Write`。

GitHub Release 使用工作流内置的 `GITHUB_TOKEN`，需要仓库 `Settings > Actions > General > Workflow permissions` 允许读写，工作流已声明 `contents: write`。

私有 Docker Hub 仓库需要先在服务器登录：

```bash
docker login -u akise
```

后续更新只需重新拉取并重建容器：

```bash
docker compose pull
docker compose up -d
```

`./data` 仍然挂载到容器 `/data`，更新镜像不会影响 SQLite 数据。如果希望服务器全自动更新，可以再部署 Watchtower 定时执行上述拉取动作；默认不启用，便于在更新前自行确认。

### 筛选项顺序

| 筛选项 | 顺序 |
| --- | --- |
| 舰种 | 驱逐、轻巡、重巡、超巡、战巡、战列、航母、轻航、重炮、维修、航战、潜艇、潜母、运输、风帆、小船、联动 |
| 稀有度 | 普通、稀有、精锐、超稀有、海上传奇、最高方案、决战方案 |
| 加成舰种 | 驱逐、轻巡、重巡、超巡、战巡、战列、正航、轻航、重炮、维修、航战、潜艇、潜母、运输、风帆 |
| 加成属性 | 耐久、炮击、雷击、防空、航空、装填、机动、命中、反潜 |
| 完成状态 | 全部、未完成 |
| 兵装是否联动 | 全部、是（联动）、否（常规） |

兵装推荐行顺序：常规兵装、联动兵装（`ARMAMENT_RECOMMEND_GROUP_ORDER`，与上表筛选项顺序无关）。

兵装推荐组内顺序：`海上传奇 > 决战方案 > 最高方案`，其余稀有度按实装日期升序。

## 本地开发注意事项

- 当前应用没有 `requirements.txt`，因为只使用 Python 标准库。
- 测试必须使用 `tests/support.py` 的 `isolated_app_data()` 隔离数据目录，禁止读写正式 `data/` 目录。
- 修改 Wiki 解析逻辑时，优先补充或调整 `tests/test_app.py` 中的样例数据。
- 修改 CSV 逻辑时，注意保持模板列名完全一致；文件使用 UTF-8 BOM 编码；导入只接受 UTF-8（含 BOM），其他编码直接报错。
- SQLite 文件和运行数据目录不要提交到 Git。
- `.gitignore` 已覆盖 Python 缓存、虚拟环境、测试缓存、SQLite 数据、日志和常见本地产物。
