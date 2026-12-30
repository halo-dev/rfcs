# RFC: 自定义内容集合（Content Collection）

| **概述** | 在 Halo 核心的 `content.halo.run/v1alpha1` 下引入 `ContentCollection` 与 `CollectionEntry` 两个内置 `Extension`，提供站点原生、强类型、可索引查询的结构化内容持久化能力。主题无需依赖外部插件即可声明与消费番剧、装备库、书单、作品集等专属数据；数据归属站点资产不随主题锁定；同时以统一元数据自省和查询契约承接未来的可视化页面与外部数据源同步。 |
| --- | --- |
| **已创建** | 2026 年 12 月 28 日 |
| **状态** | In-Review |
| **所有者** | `@LIlGG` |
| **贡献者** | `@LIlGG` |
| **相关 Issue** | [halo-dev/rfcs#26](https://github.com/halo-dev/rfcs/issues/26)、[halo-dev/rfcs#5](https://github.com/halo-dev/rfcs/issues/5) |

---

## 目标和非目标

### 目标

1. **建立平台原生结构化内容层**：通过 `ContentCollection`（模型定义）与 `CollectionEntry`（内容条目），支持站点与主题零插件管理任意自定义结构化内容，具备分页、筛选、排序、关键词搜索、独立详情页与评论能力。
2. **数据与主题彻底解耦**：模型与条目属于站点内容资产；切换主题、重置主题配置、卸载主题均不删除数据，允许不同主题共享同一集合。
3. **兼容现有核心架构**：复用 `extensions` 表、`DefaultIndexEngine` / `IndexSnapshot`、RBAC 权限模型、`CommentSubject`、附件转存服务及 Halo 2.26+ 主题 `ui-plugin`，零数据库表结构迁移。
4. **原生支持插件生态协作与未来可视化页面**：提供标准数据模型与 `source`/`externalKey` 幂等写入契约，支撑自动同步、垂直内容翻译等轻量插件与外部自动化；同时将数据层与渲染路由层解耦，以强类型字段自省支撑可视化页面的动态数据绑定。

### 非目标

1. **不引入动态建表或多表 Join 查询**：继续基于 `extensions` 表与内存索引运行。
2. **不在核心内置第三方平台爬虫或服务端触发器**：豆瓣、Bilibili、Bangumi 等具体抓取逻辑由外部脚本或轻量同步插件承担。
3. **不包含主题插件依赖自动安装机制**：主题声明并联动安装插件由独立提案解决。
4. **不支持嵌套对象数组字段的深度索引**：字段保持扁平结构，复杂关联业务仍由专用插件实现。
5. **不改造 `DefaultIndicesManager` 的 `Class<? extends Extension>` 键模型**：通过两个固定 `Extension` 与索引投影落地。

---

## 背景和动机

### 现状问题

Halo 2.x 内置内容模型（`Post`、`SinglePage`、`Category`、`Tag`）面向文章与页面。当主题需要承载垂直结构化内容（如装备库、追番记录、书单、作品集、产品案例）时，现有三种做法均存在根本缺陷：

1. **配套插件模式**：主题必须引导用户另行安装插件，启用门槛高；纯结构化展示场景被迫开发与维护完整 Java 插件，研发成本过重。
2. **主题 `settings.yaml`（`ConfigMap`）模式**：
   - 数据强绑定单个主题，换主题不可见，点击“重置主题配置”直接清空用户内容；
   - `ThemeFinderImpl.themeWithConfig` 在渲染任意页面时全量反序列化 `ConfigMap`，大列表拖慢全站性能；
   - 整包存储缺少单条实体 ID，无法分页、索引筛选、生成详情页或挂载 `<halo:comment>`；
   - Halo 已收紧通用 `ConfigMap` 权限至超管专用（见 #10477），无法面向内容编辑角色授权。
3. **借壳 `Post` / `SinglePage` + `AnnotationSetting` 模式**：污染文章流、RSS、站点统计与搜索；注解仅为字符串键值，无强类型校验与原生索引。

随着 Halo 2.26.0 支持主题通过 `ui-plugin/dist/` 提供 Console / UC 界面扩展，主题已经具备自定义后台 UI 的能力，当前唯一缺失的是安全、标准、可查询的持久化内容底座。

### 术语定义

- **`ContentCollection`**：描述一类结构化内容的元模型资源，定义字段结构、索引策略、访问边界、默认视图与逻辑路由。
- **`CollectionEntry`**：归属于指定 `ContentCollection` 的单条独立持久化记录。
- **索引投影（Index Projection）**：由写路径与 Reconciler 从 `spec.data` 提取并写入 `CollectionEntry.status` 的受管字段，用于对接静态 `IndexEngine`。
- **非破坏性同步（Additive-Only Sync）**：主题激活同步集合定义时，仅创建不存在的集合或追加兼容的新字段，严禁覆写用户已有配置或删除数据。

---

## 设计

### 1. 总体架构与职责分层

```mermaid
flowchart TB
    subgraph DataLayer["内容数据层（Halo 核心）"]
        SyncService["ThemeCollectionSyncService - 主题非破坏性同步"]
        ExtClient["ReactiveExtensionClient + ExtensionValidator"]
        Reconciler["ContentCollectionReconciler - 投影重建与状态维护"]
        IndexEngine["DefaultIndexEngine - 固定 Scheme + 投影索引"]
        QueryService["CollectionQueryService - 统一查询与元数据自省"]
        CommentSub["CollectionEntryCommentSubject - 评论主体"]
    end

    subgraph PresentationLayer["表现与路由层（可插拔消费端）"]
        ThemeRender["传统主题 - CollectionFinder + 默认 CollectionRoute"]
        VisualBuilder["未来可视化页面 - 动态数据绑定 + 动态模板路由"]
    end

    subgraph IngestionLayer["数据写入与后台管理"]
        DefaultUI["Console 通用内容集合管理"]
        ThemeUi["主题 ui-plugin 定制视图与半自动填表"]
        ExternalSync["外部自动化 / 轻量同步插件 - 幂等 Upsert API"]
    end

    DefaultUI --> ExtClient
    ThemeUi --> ExtClient
    ExternalSync --> ExtClient
    SyncService --> ExtClient
    ExtClient --> IndexEngine
    ExtClient --> Reconciler
    ExtClient --> CommentSub
    IndexEngine --> QueryService
    QueryService --> ThemeRender
    QueryService --> VisualBuilder
    QueryService --> DefaultUI
    QueryService --> ThemeUi
```

**明确分层边界**：

- `ContentCollection` 与 `CollectionEntry` 仅承载数据模型、校验、索引与查询，**不耦合具体前台渲染引擎（不存储 Thymeleaf 模板文件名）**；
- 传统主题与未来可视化页面作为平级消费端，共同依赖 `CollectionQueryService`、字段自省接口与同一套 VO 结构。

---

### 2. 核心资源模型（`content.halo.run/v1alpha1`）

定型在 `content.halo.run/v1alpha1` 下静态注册两个新 `Extension`（Halo RBAC 按 `apiGroups + resources` 细粒度匹配，放在 `content.halo.run` 既与 `Post`/`SinglePage` 语义统一，又保持完全独立的权限控制）。

#### 2.1 `ContentCollection`

- **GVK**：`group = "content.halo.run"`, `version = "v1alpha1"`, `kind = "ContentCollection"`, `plural = "contentcollections"`, `singular = "contentcollection"`
- **`metadata.name` 规范**：匹配 `^[a-z][a-z0-9-]{1,62}$`，全局唯一且创建后不可变更。

```yaml
apiVersion: content.halo.run/v1alpha1
kind: ContentCollection
metadata:
  name: equipment
spec:
  displayName: "装备库"
  description: "个人日常使用的数码与摄影装备"
  icon: "lucide:laptop"
  # 权限与能力开关（均默认 false，显式开启生效）
  publicRead: true
  allowComment: true
  searchable: false
  # Console 展示偏好
  display:
    defaultView: table        # list | table | gallery，默认 list
    cardAspect: landscape     # landscape | poster，仅 gallery 视图生效，默认 landscape
    pinToSidebar: false       # 是否固定到主侧边栏“内容”分组，默认 false
  # 强类型字段定义列表
  fields:
    - name: brand
      label: "品牌"
      type: text
      required: true
      filterable: true
      searchable: true
      showInTable: true
      validation:
        maxLength: 64
    - name: category
      label: "分类"
      type: select
      required: true
      filterable: true
      showInTable: true
      options:
        - label: "数码"
          value: "digital"
        - label: "摄影"
          value: "camera"
        - label: "外设"
          value: "peripheral"
    - name: price
      label: "购入价格"
      type: number
      showInTable: true
      validation:
        min: 0
    - name: purchaseDate
      label: "购入日期"
      type: date
      showInTable: true
    - name: buyUrl
      label: "参考链接"
      type: url
    - name: review
      label: "使用体验"
      type: richtext
  # 业务排序字段（必须指向 fields 中 type 为 number / date / text / select 的字段）
  defaultSortField: price
  # 逻辑路由声明（仅定义路径语义，不绑定具体渲染模板文件名）
  route:
    enabled: true
    prefix: "/equipment"
status:
  entryCount: 12
  fieldSignature: "sha256:..." # filterable/searchable/defaultSortField 签名，变更时触发索引投影重建
  referencedByThemes:
    - theme-sakura
  conditions:
    - type: Ready
      status: "True"
```

#### 2.2 `CollectionEntry`

- **GVK**：`group = "content.halo.run"`, `version = "v1alpha1"`, `kind = "CollectionEntry"`, `plural = "collectionentries"`, `singular = "collectionentry"`
- **设计约束**：将 `title`、`cover`、`summary`、`status`、`priority`、`publishTime`、`tags` 提升为强类型顶层字段，杜绝依赖字段名启发式猜测展示标题或封面；`richtext` 字段直接存储经安全清洗的 HTML 字符串，不接入 `Snapshot` 多版本补丁链。

```yaml
apiVersion: content.halo.run/v1alpha1
kind: CollectionEntry
metadata:
  name: entry-sony-a7m4
spec:
  collectionName: equipment      # 必填，所属 ContentCollection metadata.name，创建后不可变
  slug: sony-a7m4                # 必填，集合内唯一；创建时留空由服务端按 title 自动生成
  title: "Sony A7M4"             # 必填，最长 256 字符
  cover: "/upload/a7m4.jpg"      # 可选，附件 URI 或合法 URL
  summary: "主力全画幅微单"         # 可选，纯文本摘要，最长 512 字符
  status: PUBLISHED              # 必填：DRAFT | PUBLISHED | ARCHIVED，默认 DRAFT
  priority: 10                   # 必填，整数，默认 0，值越大越靠前
  publishTime: "2026-10-01T00:00:00Z" # 状态首次变为 PUBLISHED 时自动填充当前时间
  source: "manual"               # 必填，默认 "manual"；外部同步写入如 "sync:bangumi"
  externalKey: null              # 可选，集合内唯一外部键（如 "bgm:400602"），用于幂等 Upsert
  tags:
    - "全画幅"
    - "常用"
  data:
    brand: "Sony"
    category: "camera"
    price: 14999
    purchaseDate: "2025-06-18"
    buyUrl: "https://example.com/a7m4"
    review: "<p>对焦非常稳定……</p>"
status:
  permalink: "/equipment/sony-a7m4"
  # 以下为服务端受管索引投影，外部请求写入时由服务端强制覆盖重算
  filterTokens:
    - "brand=sony"
    - "category=camera"
  searchText: "sony a7m4 主力全画幅微单 sony"
  sortNumber: 14999.0
  sortDate: null
  sortText: null
```

---

### 3. 强类型字段系统与演进兼容性

采用强类型 `FieldDefinition` 作为唯一字段模型，同时驱动服务端校验、索引投影、Console FormKit 渲染与未来可视化页面的类型安全属性绑定。

#### 3.1 首批支持的 11 种字段类型

| `type` | JSON 值类型 | 支持 `filterable` | 支持 `searchable` | 支持 `defaultSortField` | Console 默认控件 | 可视化绑定类别 |
| --- | --- | :---: | :---: | :---: | --- | --- |
| `text` | `string` | 是 | 是 | 是 (`sortText`) | 单行文本输入 | 文本 |
| `textarea` | `string` | 否 | 是 | 否 | 多行文本输入 | 文本 |
| `richtext` | `string` (消毒 HTML) | 否 | 否 | 否 | Halo 默认富文本编辑器 | 富文本 |
| `number` | `number` (`Double`) | 否 | 否 | 是 (`sortNumber`) | 数字输入 | 数值 |
| `boolean` | `boolean` | 是 | 否 | 否 | 开关（Switch） | 布尔条件 |
| `select` | `string` | 是 | 是 | 是 (`sortText`) | 下拉单选框 | 文本 / 筛选枚举 |
| `multiSelect` | `string[]` | 是 | 否 | 否 | 多选标签框 | 标签列表 / 筛选枚举 |
| `date` | `string` (ISO-8601) | 否 | 否 | 是 (`sortDate`) | 日期时间选择器 | 日期 |
| `url` | `string` | 否 | 否 | 否 | URL 输入框 | 链接 |
| `attachment` | `string` (URI) | 否 | 否 | 否 | Halo 附件选择器 | 图片 / 媒体 |
| `reference` | `string` (目标 `name`) | 是 | 否 | 否 | 资源选择器 | 关联内容 |

- `reference` 必须声明 `referenceTarget`（枚举值：`content.halo.run/Post`、`content.halo.run/SinglePage` 或 `collection:<collectionName>`），仅存储目标 `metadata.name`，不执行跨实体级联删除。
- 字段 `name` 必须匹配 `^[a-z][a-zA-Z0-9_-]{0,63}$`，且禁止使用保留字（`name`、`slug`、`title`、`cover`、`summary`、`status`、`priority`、`publishTime`、`tags`、`source`、`externalKey`）。

#### 3.2 集合字段变更兼容性规则（`ContentCollectionValidator` 强制执行）

当集合下已存在任意 `CollectionEntry`（`entryCount > 0`）时，更新 `ContentCollection.spec.fields` 遵循以下硬性规则：

| 变更操作 | 行为与约束 |
| --- | --- |
| 新增非必填字段 | **允许**，立即生效 |
| 新增必填字段 | **仅在提供合法 `defaultValue` 时允许**，否则返回 `422`；读取历史条目时自动以 `defaultValue` 补齐 |
| 修改字段 `label` / `description` / `showInTable` / `options` 增项 | **允许** |
| 修改字段 `type`（如 `text` -> `number`） | **拒绝**，返回 `422` |
| 修改字段 `filterable` / `searchable` / `defaultSortField` | **允许**，更新 `status.fieldSignature` 并由 `ContentCollectionReconciler` 后台异步重建该集合所有条目的索引投影 |
| 删除已有字段 | **允许**；历史条目 `spec.data` 中的旧键**不执行全表重写删除**，在读写响应时自动忽略未声明字段，防止大集合卡顿与误删恢复困难 |

#### 3.3 默认配额上限（防滥用与内存保护，支持配置覆写）

以下为默认安全护栏配额，均支持通过 Halo 服务端配置项（`halo.content-collection.limits.*`）按站点规模灵活调大或收紧：

| 配额项 | 默认上限 | 配置项 | 超限响应 |
| --- | --- | --- | --- |
| 单集合自定义字段总数 | `200` | `halo.content-collection.limits.max-fields` | `422 Unprocessable Entity` |
| 单集合 `filterable: true` 字段数 | `30` | `halo.content-collection.limits.max-filterable-fields` | `422 Unprocessable Entity` |
| 单集合 `searchable: true` 字段数 | `30` | `halo.content-collection.limits.max-searchable-fields` | `422 Unprocessable Entity` |
| 单条目 `spec.data` 序列化体积 | `2 MiB` | `halo.content-collection.limits.max-entry-data-size` | `422 Unprocessable Entity` |
| 单条目 `status.searchText` 投影长度 | `8192` 字符 | `halo.content-collection.limits.max-search-text-length` | 超出自动截断 |

---

### 4. 存储、索引与 `IndexKeyCodec` 扩展

#### 4.1 扩展 `IndexKeyCodec` 支持 `Double`

在 `run.halo.app.extension.index.IndexKeyCodec` 中新增 `Double.class` 的编解码支持（拒绝 `NaN` 与 `Infinity`），使 `status.sortNumber` 可原生支持任意整数与小数排序（如价格 `14999.5`、评分 `9.6`），无需引入定点数缩放技巧。

#### 4.2 静态注册索引（`SchemeInitializer`）

为 `ContentCollection` 注册：`spec.publicRead`、`spec.route.enabled`、`spec.route.prefix`（非空唯一索引）。

为 `CollectionEntry` 注册以下固定索引（完全兼容 `IndexSnapshot` 指纹）：

| 索引名 | 类型 | 键类型 | 索引取值与用途 |
| --- | --- | --- | --- |
| `spec.collectionName` | `SingleValueIndex` | `String` | 集合隔离（所有查询强制附加） |
| `collectionSlug` | `SingleValueIndex` (`unique=true`) | `String` | `collectionName + "/" + slug` |
| `collectionExternalKey` | `SingleValueIndex` (`unique=true`, `nullable=true`) | `String` | `collectionName + "/" + externalKey`（仅非空建索引） |
| `spec.title` | `SingleValueIndex` | `String` | 标题排序与检索 |
| `spec.status` | `SingleValueIndex` | `EntryStatus` | `DRAFT` / `PUBLISHED` / `ARCHIVED` 过滤 |
| `spec.priority` | `SingleValueIndex` | `Integer` | 置顶与权重排序 |
| `spec.publishTime` | `SingleValueIndex` | `Instant` | 发布时间排序与区间筛选 |
| `spec.tags` | `MultiValueIndex` | `String` | 标签筛选 |
| `status.filterTokens` | `MultiValueIndex` | `String` | 归一化 `"field=value"`（小写化），支持多字段 `eq` / `in` 组合筛选 |
| `status.searchText` | `SingleValueIndex` | `String` | `title + summary + searchable 字段` 小写拼接（默认截断 8192 字符），走 `stringContains` |
| `status.sortNumber` | `SingleValueIndex` | `Double` | 映射 `number` 型 `defaultSortField` |
| `status.sortDate` | `SingleValueIndex` | `Instant` | 映射 `date` 型 `defaultSortField` |
| `status.sortText` | `SingleValueIndex` | `String` | 映射 `text`/`select` 型 `defaultSortField` |

#### 4.3 写入校验与投影计算链路

- **写入校验**：实现 `CollectionEntryValidator`（注册为 `ExtensionValidator`），在 `JSONExtensionConverter.convertTo` 阶段强制校验：所属集合存在、`collectionName` 未篡改、`spec.data` 符合 `FieldDefinition` 类型与约束、`url` 仅允许 `http`/`https`/相对路径、`richtext` 经过 HTML 安全清洗。
- **投影同步**：写入入口（Console API 与 Service）在持久化前同步重算 `status.filterTokens`、`status.searchText`、`status.sort*` 与 `status.permalink`，保证写入立即可查；`ContentCollectionReconciler` 监听 `ContentCollection` 的 `status.fieldSignature` 变化，按每批 `200` 条异步重建受影响条目的投影。

---

### 5. 主题声明与非破坏性同步规范

#### 5.1 主题包目录约定

主题在根目录新增独立子目录 `collections/` 存放集合声明文件（每文件可包含一个或多个 `ContentCollection` YAML）：

```text
theme-root/
├── theme.yaml
├── settings.yaml
├── collections/
│   ├── equipment.yaml
│   └── bangumi.yaml
├── templates/
│   ├── collection_equipment.html
│   └── collection_equipment_entry.html
└── ui-plugin/
    └── dist/
```

使用独立 `collections/` 子目录而非根目录，既对旧版本 Halo 保持完全向前兼容（`ThemeUtils.loadThemeResources` 仅扫描根目录一层），又彻底绕开 `ThemeReconciler.reloadThemeExtensions` 的覆盖更新与卸载删除逻辑。

#### 5.2 同步时机与确定性合并算法

1. **安装主题（未激活）**：仅解析校验 `collections/*.yaml` 语法，在 `Theme.status.collections` 中生成预览诊断（`PENDING` / `READY` / `CONFLICT`），**不向站点写入任何 `ContentCollection`**。
2. **激活主题**：
   - Console 激活弹窗展示该主题声明的集合清单及动作预览（新建 / 追加字段 / 存在冲突），管理员确认后执行激活并触发 `ThemeCollectionSyncService.sync(themeName)`；
   - 通过 API 直接激活主题时，自动执行非破坏性同步；
   - 存在字段冲突时**不阻断主题激活**，仅跳过冲突集合的写入并在 `Theme.status.collections` 中记录 `CONFLICT` 详情。
3. **同名集合合并规则**：
   - **站点无同名集合**：直接创建 `ContentCollection`，向 `status.referencedByThemes` 追加该主题名；
   - **站点已有同名集合**：
     - 保留站点已有的 `displayName`、`description`、`publicRead`、`allowComment`、`route` 与 `display` 配置，**严禁覆写用户设置**；
     - 逐字段按 `name` 比对：
       - 同名且 `type` 一致：保留站点现有字段配置；若为 `select`/`multiSelect`，自动并入主题新增的 `options` 选项；
       - 站点缺失的字段：自动追加至集合；若该集合已有条目且新字段声明了 `required: true` 但无 `defaultValue`，合并时**自动降级为 `required: false`** 并在诊断中提示，确保不破坏既有数据；
       - 同名但 `type` 不一致：标记该集合为 `CONFLICT`（记录冲突字段名、站点类型、主题期望类型），**拒绝修改集合定义**。
4. **切换与卸载主题**：仅从 `ContentCollection.status.referencedByThemes` 中移除该主题名，**绝对不删除任何 `ContentCollection` 与 `CollectionEntry`**。

---

### 6. API 契约、前台渲染与路由解耦

#### 6.1 统一查询服务（`CollectionQueryService`）

所有读路径——包括服务端 `CollectionFinder`、Public REST API、Console 列表接口以及未来可视化画布设计态预览——全部统一委托 `CollectionQueryService` 执行，返回一致的 VO 结构（`ContentCollectionVo`、`CollectionEntryVo`、`FacetCountVo`）。

#### 6.2 HTTP API 定义

1. **Extension 原生 API**：
   - `/apis/content.halo.run/v1alpha1/contentcollections`
   - `/apis/content.halo.run/v1alpha1/collectionentries`
2. **Console 管理与同步 API**（前缀 `/apis/api.console.halo.run/v1alpha1`）：
   - `GET /collections`：分页列出集合，返回元数据、`FieldDefinition`（作为统一数据源自省协议）、`entryCount` 与引用主题。
   - `GET /collections/{name}`：获取单个集合完整自省定义。
   - `GET /collections/{name}/entries`：支持参数 `page`、`size`、`keyword`、`status`、`tag`、`sort`（支持 `priority`、`publishTime`、`creationTimestamp`、`title`、`defaultSort`）以及 `filter.<field>=<v1,v2>`。
   - `POST /collections/{name}/entries` / `PUT /collections/{name}/entries/{entryName}`：创建或更新条目，自动补齐 `slug`、校验字段、同步投影。
   - `PUT /collections/{name}/entries/by-external-key/{externalKey}`：幂等 Upsert 接口（支持 PAT 鉴权）：
     - 请求体包含 `mergeStrategy`（`patch` | `replace`，默认 `patch`）与 `entry` 载荷；
     - `patch` 模式下仅更新请求中显式传入的非空顶层字段与 `data` 键，保留已存在条目的其他人工字段（如手写 `review`、`tags`、`priority`）；
     - 首次写入返回 `201 Created`，更新既有条目返回 `200 OK`。
   - `POST /themes/{themeName}/collections/sync`：手动触发指定主题的集合同步并返回每集合的同步结果。
   - `GET /collections/{name}/export` / `POST /collections/{name}/import`（Phase 3）：JSON 备份导出与导入。
3. **Public 只读 API**（前缀 `/apis/api.content.halo.run/v1alpha1`，匿名可访问，强制守卫 `publicRead == true && status == PUBLISHED`）：
   - `GET /collections/{name}`：返回集合公开元数据与字段选项（不暴露 `publicRead == false` 集合，直接返回 `404`）。
   - `GET /collections/{name}/entries`：公开分页查询，支持 `includeRichText=false`（默认列表裁剪 `richtext` 字段以减小响应体积）。
   - `GET /collections/{name}/entries/{slug}`：返回单条完整公开详情。
   - `GET /collections/{name}/facets/{field}`：返回指定 `filterable` 字段下各取值的已发布条目计数。

#### 6.3 内置 Finder API（`@Finder("collectionFinder")`）

在 `theme/finders` 注册 `CollectionFinder`，自动强制 `publicRead == true && status == PUBLISHED` 守卫：

```java
public interface CollectionFinder {
    Mono<ContentCollectionVo> get(String collectionName);

    Mono<ListResult<CollectionEntryVo>> list(String collectionName, Map<String, Object> params);

    Mono<CollectionEntryVo> getEntry(String collectionName, String slug);

    Mono<List<FacetCountVo>> facets(String collectionName, String fieldName);
}
```

#### 6.4 路由解耦与渲染优先级（Phase 2）

`ContentCollection.spec.route` 仅声明逻辑路径（`enabled` + `prefix`），具体渲染由可插拔路由层承担：

1. **传统主题默认适配器（`CollectionRoute`）**：参照 `SinglePageRoute` 实现 `Reconciler + RouterFunction`，当 `publicRead == true && route.enabled == true` 时暴露：
   - 列表页：`GET /{prefix}` 与 `GET /{prefix}/page/{page}`，按约定依次解析模板：`collection_{name}` -> `collection`；
   - 详情页：`GET /{prefix}/{slug}`，按约定依次解析模板：`collection_{name}_entry` -> `collection_entry`。
2. **面向未来可视化页面的接管边界**：
   - 当可视化页面系统为某 `collectionName` 发布了动态列表页或动态详情模板时，可视化页面路由优先级高于默认 `CollectionRoute`，`CollectionRoute` 对已接管的路由自动让位，确保同一 URL 仅由单一渲染方处理；
   - 页面级一次性静态区块（首页 Hero、单次活动页）由可视化页面自身管理，持续增长的重复性结构化内容由 `ContentCollection` 承载。
3. **路由冲突保护与菜单绑定**：
   - `route.prefix` 校验拒绝系统保留前缀（`/console`、`/uc`、`/apis`、`/api`、`/themes`、`/plugins`、`/login`、`/logout`、`/signup`、`/upload`、`/assets`、`/actuator`）；
   - 若与已发布 `SinglePage` 或其他集合前缀冲突，在 `ContentCollection.status.conditions` 中写入 `RouteConflict`（`status: False`），拒绝覆盖已有页面；
   - 扩展 `MenuItem` 系统路由绑定，允许菜单直接绑定到 `ContentCollection`，前缀变更时自动同步链接。

#### 6.5 外部数据源接入与生态集成

- **四层渐进摄入**：
  1. **手工录入**：直接使用 Console 通用表单；
  2. **半自动搜刮**：主题通过 Halo 2.26 `ui-plugin` 检索开放 API（如 Bangumi / TMDB / OpenLibrary）自动回填表单；
  3. **外部自动化推送**：GitHub Actions / n8n / 浏览器扩展使用细粒度 PAT 调用幂等 Upsert API 写入；
  4. **轻量生态插件**：数据同步插件（如 Bilibili / 豆瓣 RSS）只需定时拉取外部接口并写入标准集合，通过 `collection:sync:provider` 扩展点挂载到集合工具栏；多语言/翻译插件可直接基于强类型 `FieldDefinition` 对 `text`、`textarea`、`richtext` 等文本字段执行垂直内容翻译与多语言管理，无需为主题私有数据结构做单独适配。
- **防盗链封面转存**：同步写入与表单远程图片录入直接复用 Halo 现有 `AttachmentService` 的远程下载转存能力，沉淀至站点附件策略。
- **评论与搜索**：
  - 内置 `CollectionEntryCommentSubject implements CommentSubject<CollectionEntry>`，开启 `allowComment` 后模板直接挂载 `<halo:comment group="content.halo.run" kind="CollectionEntry" th:attr="name=${entry.metadata.name}" />`；
  - 开启 `publicRead && searchable` 后同步接入 Halo 全站搜索索引（Phase 3）。

---

### 7. Console UI 交互规范

定型为 **“单入口收口 + 可选置顶 + 多视图切换 + 编辑/建模分离”** 的原生融合架构：

1. **侧边栏策略**：
   - 站点无任何 `ContentCollection` 时，主侧边栏不显示集合菜单，保持零打扰；
   - 存在集合时，在「内容」分组下展示唯一默认入口「内容集合」；若某集合开启 `spec.display.pinToSidebar: true`，则额外将该集合快捷平铺至「内容」分组下。
2. **集合工作区与三视图切换**：
   - 遵循 Halo 现有 `VPageShell + VPageHeader + VSegmentedControl + VCard` 视觉规范；
   - 顶部状态分段切换（全部 / 已发布 / 草稿），工具栏提供关键词搜索、动态 `filterable` 筛选器、排序以及右上角 **视图切换器（列表 / 紧凑表格 / 视觉卡片）**，默认按集合 `spec.display.defaultView` 初始化；
   - 工具栏预留「导入 / 同步」动作入口（扩展点 `collection:sync:provider`）。
3. **编辑与建模分离**：
   - 点击条目右侧滑出编辑抽屉（或由主题 `ui-plugin` 通过 `collection:entry:view:create` 接管），顶部固定基础字段（标题、封面、摘要、状态、别名、标签），下方按 `FieldDefinition` 顺序自动渲染 FormKit 表单；
   - 集合结构配置（增删字段、公开/评论开关、路由前缀、侧边栏置顶、导出备份）统一收口于次级「字段与访问设置」页，仅对具备 `role-template-manage-collections` 权限的管理员可见。
4. **主题详情页诊断**：在 `ThemeCapabilitiesCard.vue` 增加「内容集合」能力摘要，展示主题声明的集合清单与 `READY` / `PENDING` / `CONFLICT` 状态。

---

## 依赖项

- **内部核心模块**：
  - `api`：`ContentCollection`、`CollectionEntry`、`FieldDefinition`、`ThemeStatus.CollectionDiagnostic`、`CollectionFinder`。
  - `application/extension`：`SchemeInitializer`、`ExtensionValidator`、`IndexKeyCodec`（新增 `Double` 支持）。
  - `application/content`：`CollectionQueryService`、`ContentCollectionReconciler`、`CollectionEntryCommentSubject`、`AttachmentService`。
  - `application/theme`：`ThemeCollectionSyncService`、`ThemeServiceImpl`、`CollectionRoute`、`MenuItem` 路由绑定。
  - `application/security`：`role-template-collection.yaml` 与公开接口放行规则。
  - `ui`：内容集合管理模块、`FieldDefinition -> FormKit` 渲染适配器、`ThemeCapabilitiesCard.vue`、API Client 重新生成。
- **外部依赖**：无新增数据库迁移，无新增第三方服务端依赖。

---

## 考虑的替代方案 / 现有技术

| 替代方案 | 不采纳原因 |
| --- | --- |
| **继续复用主题 `settings.yaml`（`ConfigMap`）** | 强绑定单主题且重置配置会清空内容；每次前台渲染全量解析 `ConfigMap` 拖慢整站；无独立实体 ID、分页、筛选、详情页与评论能力；`ConfigMap` 权限已收紧至超管专用 |
| **支持主题动态注册无 Java 类 `Scheme`（CRD）** | 需重写 `DefaultIndicesManager` 与 `ReactiveExtensionClient` 的 `Class` 索引键机制；卸载主题后 Scheme 消失会导致既有数据不可读且 RBAC 难以治理 |
| **直接用裸 FormKit JSON Schema 作为字段模型** | FormKit AST 混杂布局与条件表达式，服务端无法做强类型校验与索引投影，也无法作为未来可视化页面的类型安全属性绑定协议 |
| **数值排序采用定点数缩放存 `Long`** | 存在精度硬编码与大数溢出风险；直接扩展 `IndexKeyCodec` 支持 `Double` 改动仅十余行，语义彻底干净 |
| **条目富文本接入 `Snapshot` 版本体系** | 引入三快照与补丁重建的巨大复杂度，超出结构化条目的轻量定位 |
| **主题直接内嵌插件 JAR** | 破坏主题不含任意 JVM 字节码的安全边界；切换或卸载主题时产生难以治理的生命周期与版本冲突 |
| **在 `ContentCollection` 中绑定 Thymeleaf 模板文件名** | 会将集合数据模型与特定模板引擎强耦合，阻碍未来可视化页面统一接管集合动态路由 |

---

## 操作

- **升级与兼容**：完全复用 `extensions` 表，无数据库迁移步骤；现有主题与插件无需任何修改。
- **备份与恢复**：作为标准 `Extension` 自动纳入 Halo 全站备份与恢复；Phase 3 补充单集合 JSON 导入导出。
- **孤儿集合管理**：卸载主题后集合保留在「内容集合」管理页，管理员可基于 `referencedByThemes` 引用状态自主决定保留、导出或手动删除。

---

## 安全 / 隐私 / 合规

### 1. RBAC 权限模板（`role-template-collection.yaml`）

明确拆分“模型管理”与“内容录入”两级角色模板（均支持通过现有角色聚合机制挂载）：

```yaml
apiVersion: v1alpha1
kind: Role
metadata:
  name: role-template-manage-collections
  labels:
    halo.run/role-template: "true"
    rbac.authorization.halo.run/aggregate-to-super-role: "true"
rules:
  - apiGroups: ["content.halo.run"]
    resources: ["contentcollections"]
    verbs: ["create", "update", "patch", "delete", "get", "list"]
  - apiGroups: ["api.console.halo.run"]
    resources: ["collections"]
    verbs: ["get", "list", "create", "update", "delete"]
---
apiVersion: v1alpha1
kind: Role
metadata:
  name: role-template-manage-collection-entries
  labels:
    halo.run/role-template: "true"
rules:
  - apiGroups: ["content.halo.run"]
    resources: ["collectionentries"]
    verbs: ["create", "update", "patch", "delete", "get", "list"]
  - apiGroups: ["api.console.halo.run"]
    resources: ["collections/entries"]
    verbs: ["get", "list", "create", "update", "delete"]
---
apiVersion: v1alpha1
kind: Role
metadata:
  name: role-template-view-collection-entries
  labels:
    halo.run/role-template: "true"
rules:
  - apiGroups: ["content.halo.run"]
    resources: ["contentcollections", "collectionentries"]
    verbs: ["get", "list"]
```

### 2. 数据安全防线

1. **默认私有**：`publicRead` 默认为 `false`；公开 API 与 `collectionFinder` 强制校验 `publicRead == true && entry.status == PUBLISHED`，私有集合一律返回 `404`。
2. **输入消毒与协议校验**：`richtext` 写入时由服务端做 HTML 安全消毒；`url` 字段拒绝 `javascript:`、`data:` 等危险协议。
3. **路由劫持防护**：`route.prefix` 严格匹配系统保留路径黑名单，并禁止覆盖已有已发布单页。
4. **主题声明沙箱**：主题 `collections/*.yaml` 仅允许解析 `kind: ContentCollection` 资源，忽略或拒绝其他任意 Kind，且永不执行破坏性覆盖。

---

## 风险

| 风险项 | 影响 | 缓解策略 |
| --- | --- | --- |
| **多主题同名集合字段类型冲突** | 不同主题对同名集合的同名字段定义类型不一致 | 采用确定性非破坏性合并，冲突时拒绝写入并在 `Theme.status.collections` 与 `ThemeCapabilitiesCard` 显式诊断；Phase 3 通过主题逻辑槽位映射彻底化解 |
| **大集合内存索引开销** | `DefaultIndexEngine` 为全内存索引，超大文本或超高条目量可能推高 JVM 堆占用 | 施加可配置的默认保护配额（`spec.data` 默认 `2 MiB`、`searchText` 默认截断 `8192` 字符、单集合字段数默认 `200`），明确文档适用规模定位（千至万级条目） |
| **自定义字段多维范围查询受限** | `MultiValueIndex` 不支持范围查询，首期不支持多自定义数值字段组合范围筛选 | 覆盖高频的等值/多选筛选、关键词检索与 `defaultSortField` 排序；超复杂检索场景由专用插件承载 |
| **功能膨胀为重型无头 CMS** | 引入审批流、复杂嵌套表、触发器导致维护成本失控 | 严格执行“非目标”边界，保持字段扁平精简，复杂业务逻辑交由插件体系 |

---

## 时间线

| 阶段 | 明确交付范围 | 验收标准 |
| --- | --- | --- |
| **Phase 1：数据底座与 MVP 闭环** | `ContentCollection` / `CollectionEntry` 模型与静态索引、`IndexKeyCodec` 扩展支持 `Double`、`ExtensionValidator`、`role-template-collection.yaml`、`ThemeCollectionSyncService`（`collections/*.yaml` 非破坏性同步与激活确认）、`CollectionQueryService`、`collectionFinder`、Public & Console API、Console 通用三视图管理与抽屉表单 | 主题配合现有自定义单页模板即可零插件交付装备库、书单、手动番剧，换主题与卸载主题数据 100% 保留 |
| **Phase 2：路由、同步与体验闭环** | `CollectionRoute` 默认路由适配器与冲突诊断、`MenuItem` 集合路由绑定、`CollectionEntryCommentSubject` 评论接入、幂等 Upsert API（`by-external-key` + `patch` 局部字段保护）、`collection:entry:view:create` 与 `collection:sync:provider` UI 扩展点、`ThemeCapabilitiesCard` 集合状态摘要 | 消除手动建单页/配菜单步骤，完整支持详情页、评论、主题定制后台视图及外部脚本/轻量同步插件自动更新 |
| **Phase 3：生态互通与便携性** | 单集合 JSON 导入/导出、主题逻辑槽位与字段别名映射、全站搜索接入、社区常用集合字段参考规范（`equipment` / `bangumi` / `book` / `project`） | 支持跨主题无缝复用不同命名的既有集合，生态同步插件可直接按标准规范生产数据 |

---

## 修订

1. 2026 年 12 月 28 日：起草初版 RFC（WIP）。
2. 2026 年 12 月 29 日：补充面向可视化页面的架构分层解耦与外部数据源同步契约。
3. 2026 年 12 月 29 日：收敛全部开放选型为唯一明确的可落地技术方案（定型资源 GVK、`IndexKeyCodec` 支持 `Double`、字段变更兼容性矩阵、硬性配额、确定性合并算法、RBAC YAML、API 契约与 Console UI 规范），状态推进至 `In-Review`。
4. 2026 年 12 月 30 日：上调默认配额上限并支持通过服务端配置项覆写；补充所有者 `@LIlGG`、关联 Issue `#26` 以及多语言翻译插件对接标准数据层场景。
