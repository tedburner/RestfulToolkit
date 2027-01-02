# Changelog

All notable changes to RestfulToolkit are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Downloadable builds for each version are available on the [Releases](https://github.com/tedburner/RestfulToolkit/releases) page.

## [Unreleased]

### Planned

- Micronaut and Quarkus support, Spring Boot Actuator integration
- HTTP request execution inside VS Code, Services tree view
- Inherited routes, `@Configuration`-class route registration, cross-session index persistence

## [0.0.11] - 2026-11-23

### Added

- Cross-platform GitHub Actions CI workflow (`ubuntu-latest` and `windows-latest`) running unit tests, the production bundle build, and all verification scripts; the release workflow now also runs the JSON-to-DTO verification script

### Fixed

- Lexical sanitization now supports Java text blocks and Kotlin raw triple-quoted strings, so embedded quotes, apostrophes, URLs, and braces no longer corrupt class or method boundaries
- Copy commands locate direct member methods and full multi-line annotations structurally, covering cursors placed on `return`/`throw`/`new` inside methods, array return types such as `byte[]`, validation annotations (`@RequestBody @Valid`, `@NotBlank`), `@RequestParam(name = "...")`, arrays, varargs, and multi-argument generics
- DTO expansion supports Java `record` components and multi-attribute `@JsonProperty`, skips `static`, `transient`, and `@JsonIgnore` members, and honors `excludePaths` written as brace groups
- Base URL detection ignores nested `server:` blocks such as `management.server.port`, strips unquoted inline `#` comments, honors `spring.profiles.active`, prefers the nearest module in multi-module workspaces, and removes boundary double slashes from generated URLs and cURL commands
- JSON-to-DTO generation produces valid fallback identifiers for symbol, underscore, and non-ASCII JSON keys while keeping `@JsonProperty`, omits unused `java.util.List` imports, and cancels immediately when Escape is pressed on the Lombok prompt
- Path keys are normalized case-insensitively on Windows across caches, scan state, project configs, and watcher exclusions; `Copy Endpoint Parameters` honors an explicit `restfulToolkit.copyNameFormat` setting and shows format icons with a recommended badge; `Create Project Config File` supports multi-root folder selection and reports when the file already exists

### Changed

- Framework pre-filtering now skips the unused Spring or JAX-RS parser on single-framework classes
- Search reads `maxResults` silently so keystrokes no longer flood the log, and DTO/config-directory lookups run concurrently

<details>
<summary>中文</summary>

### 新增

- 跨平台 GitHub Actions CI 工作流（`ubuntu-latest` 与 `windows-latest`），自动执行单元测试、生产构建与全部验证脚本；发布工作流补充 JSON 转 DTO 验证

### 修复

- 词法净化支持 Java 文本块与 Kotlin 原生三引号字符串，内部引号、撇号、URL 与花括号不再破坏类或方法边界
- 复制命令改为结构化定位直接成员方法与完整多行注解，支持光标位于方法体内 `return`/`throw`/`new`、`byte[]` 返回类型、校验注解（`@RequestBody @Valid`、`@NotBlank`）、`@RequestParam(name = "...")`、数组、可变参数与多参数泛型
- DTO 展开支持 Java `record` 组件与多属性 `@JsonProperty`，剔除 `static`、`transient` 与 `@JsonIgnore` 成员，并支持花括号分组的 `excludePaths`
- Base URL 检测忽略 `management.server.port` 等嵌套 `server:` 配置，剥离未加引号的行尾 `#` 注释，支持 `spring.profiles.active`，多模块项目优先就近子模块，并消除 URL/cURL 边界双斜杠
- JSON 转 DTO 为纯符号、纯下划线与非 ASCII key 生成合法回退标识符并保留 `@JsonProperty`，无集合字段时省略 `java.util.List` 导入，Lombok 选择框按 Esc 立即取消
- Windows 下缓存、扫描状态、项目配置与 watcher 排除规则统一使用大小写不敏感的路径键；`Copy Endpoint Parameters` 接入显式 `restfulToolkit.copyNameFormat` 配置并展示格式图标与推荐标记；创建项目配置支持多根文件夹选择与已存在提示

### 变更

- 类块级框架预筛选在单框架类上跳过无关解析器
- 搜索静默读取 `maxResults`，避免按键日志刷屏；DTO 与配置目录扫描改为并发执行

</details>

## [0.0.10] - 2026-11-06

### Added

- Reusable local sample workspace and verification script covering Spring, JAX-RS, Kotlin, and endpoint copy scenarios
- GitHub Actions release workflow that packages stable tags, publishes through Marketplace Trusted Publishing, and attaches the VSIX to a GitHub Release
- Regression coverage for all review findings (copy extraction, JAX-RS boundaries, deletion races, cURL semantics, multi-path mappings, generator legality) plus platform-independent config and watcher tests

### Fixed

- Copy commands locate methods through structured parameter ranges, so annotated parameters such as `@RequestParam("q")` no longer break extraction and Kotlin `name: Type` parameters report their real type
- JAX-RS scanning works at the direct-member level and skips method bodies, eliminating phantom endpoints while supporting interface/abstract methods, multi-line `@Path` annotations, Kotlin explicit and nullable return types, and generic type parameters; skipped members no longer leak annotations to the next method
- Deleting a file can no longer be overridden by an in-flight scan, and incremental scans reconcile indexed files against discovery results to recover from missed delete events
- cURL emits multipart bodies with `-F`, treats Spring `@RequestParam` as form fields for form content types while keeping other query parameters in the URL, and matches upload types by full identifier so lookalikes such as `ResourceWrapper` no longer get file placeholders
- Spring class-level multi-path mappings expand to every path combination, and parentheses inside path strings no longer break annotation extraction
- Single-file cache updates patch indexes incrementally again, keeping the watcher save path responsive in large workspaces
- Empty per-folder scan scopes preserve indexed endpoints, reconciliation also drops cached files whose scan records are gone, and a queued config reload still runs after a failed active reload
- JSON-to-DTO generation avoids reserved keywords and duplicate field or nested class names, and Kotlin output uses nullable types for null or empty-array values

### Changed

- Watcher and workspace scans wait for each other and share bounded concurrency with per-file merging; extension shutdown drains the shared queue and pending debounce timers
- Multi-root workspaces compose scan paths and exclusions per folder for discovery and watchers; concurrent config reloads are merged and only scan-scope changes trigger a full refresh
- Workspace scans commit parsed files in batches so each scan round rebuilds the endpoint array once; the search QuickPick reads only bounded results
- Copy URL skips DTO expansion and parameter copy expands DTOs only after a format is chosen; cURL expands DTO fields only for JSON bodies
- Concurrent Base URL requests for the same cache version share one in-flight discovery

<details>
<summary>中文</summary>

### 新增

- 可重复使用的本地样例工作区与验证脚本，覆盖 Spring、JAX-RS、Kotlin 与端点复制场景
- GitHub Actions 发布工作流：为稳定版标签打包、通过 Marketplace 可信发布上传，并把 VSIX 附件添加到 GitHub Release
- 覆盖全部审查结论的回归测试（复制提取、JAX-RS 边界、删除竞态、cURL 语义、多路径映射、生成器合法性）及平台无关的配置与监听测试

### 修复

- 复制命令结构化定位参数区，`@RequestParam("q")` 等带注解参数不再导致提取失败，Kotlin `name: Type` 参数返回真实类型
- JAX-RS 扫描限定在类型直接成员层级并跳过方法体，消除方法体调用产生的幻影端点；支持接口/抽象方法、跨行 `@Path`、Kotlin 显式/可空返回类型与泛型类型参数；被跳过成员的注解不再泄漏给下一个方法
- 删除事件通过文件版本令牌阻止在途扫描写回旧端点；增量扫描将已索引文件与发现结果对账，自愈漏掉的删除事件
- cURL 使用 `-F` 发送 multipart 正文；Spring 表单内容类型下 `@RequestParam` 作为表单字段，其余查询参数保留在 URL；上传类型按完整标识符识别，`ResourceWrapper` 等相似名称不再生成文件占位
- Spring 类级多路径映射展开为全部路径组合；路径字符串内的括号不再破坏注解提取
- 单文件缓存更新恢复增量修补，大仓库下 watcher 保存保持响应
- 空的单根扫描范围保留已索引端点；对账清理扫描记录已丢失的缓存文件；当前配置重载失败后仍执行排队的重载请求
- JSON 转 DTO 规避保留字、重名字段与重复嵌套类名；Kotlin 对 null 与空数组输出可空类型

### 变更

- watcher 扫描与工作区扫描相互等待、共用有界并发并按文件合并事件；扩展停用等待共享队列与未触发的防抖定时器
- 多根工作区按根目录分别合成扫描与排除模式；并发配置重载合并执行，仅扫描范围变化触发全量刷新
- 工作区扫描按批提交结果，一轮扫描只重建一次端点数组；搜索首屏只读取有界结果
- 复制 URL 跳过 DTO 展开；参数复制在选定格式后才展开 DTO，取消不再产生多余 I/O；cURL 仅在 JSON 正文时展开 DTO
- 相同缓存版本下的并发 Base URL 请求共用一次在途发现

</details>

## [0.0.9] - 2026-09-23

### Added

- Regression coverage for pathless routes, shared copy metadata, failed scans, workspace-scoped configuration, and sibling DTO expansion

### Fixed

- Spring mappings without a method path inherit the class path or resolve to `/`, and copy commands share route metadata parsing with workspace indexing, including package-private Java and Kotlin methods
- Parse failures preserve the last successful endpoint snapshot, while a successful parse with empty results still removes stale endpoints
- Copy and search settings resolve from the workspace folder of the resource; changing `.restful-toolkit.json` reloads settings and refreshes endpoints
- DTOs repeated in sibling fields expand independently while cycles stay bounded to the active branch
- VSIX packaging excludes the local `.kapibala` history directory

<details>
<summary>中文</summary>

### 新增

- 为无路径映射、复制路由一致性、扫描失败、工作区配置与 DTO 兄弟字段展开补充回归测试

### 修复

- Spring 方法映射未声明路径时继承类级路径或解析为 `/`；端点复制与工作区索引共用路由解析，支持 package-private Java 与 Kotlin 方法
- 解析失败保留最近一次成功端点快照；解析成功但结果为空时仍清理旧端点
- 复制与搜索配置按资源所属工作区文件夹解析；修改 `.restful-toolkit.json` 自动重载配置并刷新端点
- 相同类型的 DTO 兄弟字段分别展开，同时把循环引用限制在当前递归分支
- VSIX 打包排除本地 `.kapibala` 历史目录

</details>

## [0.0.8] - 2026-08-12

### Added

- Regression coverage for activation ordering, empty endpoint replacement, scan prefiltering and exclusions, heap scaling, QuickPick limits, and workspace-scoped Base URL invalidation
- Local regression test for README Marketplace installs badge updates

### Fixed

- Spring and JAX-RS class paths are scoped to type declarations; nested controllers keep endpoint ownership and absolute navigation lines, and long method declarations no longer depend on fixed character windows
- Workspace and watcher scans share post-scan `mtime + size` state recording, and deleting a file removes both its endpoints and its scan record
- File scans validate `mtime + size` before and after parsing and commit cache and state only when metadata stays stable, so stale endpoints are never marked current
- Watched files replace their complete endpoint set, so removing the last endpoint no longer leaves stale search results
- Queued refreshes survive scan failures; shutdown drains config reloads and any active scan; status bar timers cannot cross runs; asynchronous Base URL invalidation cannot restore stale state
- JAX-RS methods with identical annotation blocks keep their own source lines, and watcher exclusions support workspace-relative patterns such as `module/build/**`
- Copy Full URL and Copy as cURL use the first source-declared path when a Spring mapping declares multiple paths instead of falling back to the class path
- The Marketplace stats updater reports the README badge before/after value and fails when the installs badge is missing

### Changed

- Base URL discovery uses only the asynchronous VS Code filesystem path, and its configuration watcher is limited to `application`/`bootstrap` files under `main/resources`
- Commands register before background indexing; search stays available while indexing with bounded QuickPick results and refreshes the current query when indexing completes
- Workspace scanning combines include discovery, skips files without supported REST annotations, honors watcher exclusions, and emits aggregate logs
- Endpoint top-K search uses a stable bounded heap; Base URL discovery uses event-invalidated process-local caching; multi-token scoring is streamed and repeated tokens are canonicalized without changing matching, ranking, or limits
- Internal scan cleanup, Base URL config merging, and extension reload orchestration were consolidated without changing observable behavior
- Marketplace stats workflow uses Node.js 24-compatible GitHub Actions
- VSIX prepublish runs the production Webpack build and packages only the runtime bundle instead of TypeScript output and test artifacts

<details>
<summary>中文</summary>

### 新增

- 激活顺序、空端点替换、扫描预筛选与排除、堆伸缩性、QuickPick 上限及工作区级 Base URL 失效回归测试
- README Marketplace 安装量徽章更新的本地回归测试

### 修复

- Spring 与 JAX-RS 类级路径限定在类型声明前；嵌套 Controller 保持端点归属与绝对行号，长方法声明不再依赖固定字符窗口
- 工作区与 watcher 扫描统一记录扫描后的 `mtime + size`，删除文件同步清理端点与扫描记录
- 文件解析前后校验 `mtime + size`，元数据稳定时才提交缓存与状态，避免旧端点被标记为最新
- 受监听文件整体替换端点集合，删除最后一个端点后不再残留陈旧结果
- 扫描失败不丢失排队刷新；停用等待配置重载与当前扫描；状态栏定时器不跨轮生效；异步 Base URL 失效不恢复陈旧状态
- 相同 JAX-RS 注解块保留各自源码行号；watcher 排除规则支持 `module/build/**` 等工作区相对模式
- Spring mapping 声明多个路径时，复制 URL/cURL 使用源码中第一个声明路径，不再错误退回类级路径
- Marketplace 统计更新脚本输出徽章前后值，并在安装量徽章缺失时失败

### 变更

- Base URL 发现只使用 VS Code 异步文件系统，配置 watcher 收窄到 `main/resources` 下的 `application`/`bootstrap` 文件
- 扩展先注册命令再后台索引；索引期间可搜索当前结果，完成后按当前查询刷新 QuickPick
- 工作区扫描合并 include 查询、跳过无 REST 注解文件、应用 watcher 排除并输出汇总日志
- 端点 top-K 搜索改用稳定有界堆；Base URL 发现使用事件失效的进程内缓存；多词评分改为流式聚合与重复 token 规范化，匹配、排序与上限保持不变
- 合并扫描清理、Base URL 配置合并与扩展重载编排的重复内部流程，外部行为不变
- Marketplace 统计工作流改用兼容 Node.js 24 的 GitHub Actions
- VSIX 预发布改为执行 Webpack 生产构建，只打包运行时 bundle

</details>

## [0.0.7] - 2026-06-15

### Added

- Regression coverage for scan deduplication and concurrency, Spring mapping source-order parsing, repeated DTO extraction, Base URL cache invalidation, and endpoint search precomputation; completed the optimization backlog

### Fixed

- Endpoint search acronym ranking uses the original camelCase text, and `npm test` runs reliably with the VS Code API mock
- Endpoint cache results are isolated from caller mutation, and Base URL cache invalidation handles same-size config rewrites with unchanged mtime

### Changed

- Workspace scanning, Spring MVC parsing, endpoint search, DTO field extraction, and Base URL detection were optimized with bounded work and process-local caches
- Cleaned up config creation, search QuickPick icons, text sanitization, parser internals, and JSON-to-DTO logging

<details>
<summary>中文</summary>

### 新增

- 扫描去重与并发、Spring mapping 源码顺序解析、重复 DTO 提取、Base URL 缓存失效与端点搜索预计算回归测试；完成优化任务清单

### 修复

- 端点搜索缩写排序使用原始 camelCase 文本；`npm test` 通过 VS Code API mock 稳定运行
- 端点缓存结果与调用方修改隔离；Base URL 缓存失效覆盖同大小且 mtime 未变的配置重写

### 变更

- 通过有界计算与进程内缓存优化工作区扫描、Spring MVC 解析、端点搜索、DTO 字段提取与 Base URL 检测
- 清理配置创建、搜索图标、文本净化、解析器内部逻辑与 JSON 转 DTO 日志等实现细节

</details>

## [0.0.6] - 2026-06-02

### Added

- Multi-word search with AND semantics: `post create` filters by HTTP method, then ranks path matches first
- camelCase acronym search (`dtc` matches `DataTransferController`) and camelCase word-boundary matching
- Path-priority sorting: path matches always rank above method and class matches
- Node-based mock for VS Code APIs so validation scripts can run outside the Extension Host
- Complete i18n for user-facing strings (search, refresh, scan, Lombok prompt)

### Fixed

- TypeScript compile failure caused by a missing `TextProcessor` import in parameter extraction
- Spring path parsing no longer drops class-level paths when `method` precedes `value`/`path`, and no longer treats `produces`/`consumes` strings as endpoint paths
- JAX-RS parser matches method signatures on sanitized text, ignoring signatures inside comments
- Search queries containing regex metacharacters no longer crash endpoint search
- JSON-to-DTO generation escapes `@JsonProperty` keys and confirms before overwriting an existing file
- Project config parsing validates field types and filters prototype-pollution keys
- Search input is debounced and refreshes live cache data when the query is cleared
- File watchers rebuild after `restfulToolkit` configuration changes
- Base URL YAML parsing no longer treats a management `context-path` as the server context path
- Fully qualified Spring/JAX-RS REST annotations are recognized
- `@RequestMapping(method = {GET, POST})` and statically imported HTTP methods are parsed
- Class-level Spring `@RequestMapping` detection handles interfaces and long annotation gaps without creating duplicate method endpoints

### Changed

- `maxResults` is clamped to 1–1000 and search filters are applied by `EndpointCache`
- Project configuration reloads across multi-root workspaces and workspace folder changes
- Extension shutdown resets runtime singletons for cleaner hot reloads and test isolation
- Internal cleanup of the endpoint cache, form body builders, and unused test helpers

<details>
<summary>中文</summary>

### 新增

- 多词搜索 AND 语义：`post create` 先过滤 HTTP 方法，再按路径匹配优先排序
- camelCase 缩写搜索（`dtc` 匹配 `DataTransferController`）与 camelCase 单词边界匹配
- 路径优先排序：路径匹配始终排在方法与类名匹配之前
- VS Code API 的 Node 模拟层，使验证脚本可脱离 Extension Host 运行
- 用户可见文案完整国际化（搜索、刷新、扫描、Lombok 选择）

### 修复

- 参数提取缺少 `TextProcessor` 导入导致的 TypeScript 编译失败
- Spring 路径解析在 `method` 位于 `value`/`path` 之前时不再丢失类级路径，不再把 `produces`/`consumes` 当作路径
- JAX-RS 解析器在净化文本上匹配方法签名，忽略注释中的伪签名
- 搜索查询含正则元字符时不再崩溃
- JSON 转 DTO 转义 `@JsonProperty` key，并在覆盖同名文件前确认
- 项目配置解析校验字段类型并过滤原型污染键
- 搜索输入增加防抖，清空查询时使用实时缓存数据
- `restfulToolkit` 配置变化后重建文件监视器
- Base URL 的 YAML 解析不再把 management `context-path` 当作服务端 context path
- 支持全限定名 Spring/JAX-RS REST 注解
- 支持 `@RequestMapping(method = {GET, POST})` 与静态导入的 HTTP 方法
- 类级 Spring `@RequestMapping` 检测支持接口与长注解间隔，不再产生重复方法端点

### 变更

- `maxResults` 限制为 1–1000，搜索过滤器由 `EndpointCache` 应用
- 项目配置在多根工作区与工作区文件夹变化时重新加载
- 扩展停用时重置运行时单例，改善热重载与测试隔离
- 清理端点缓存、表单正文构建与未使用的测试辅助方法

</details>

## [0.0.5] - 2026-05-19

### Added

- Concurrent file scanning with 15 workers and a throttled progress bar
- `TextProcessor` utility for code sanitization, line-index precomputation, and O(log N) line lookup
- Lombok option for JSON-to-DTO generation (`@Data` or generated getters/setters)

### Changed

- Parsers match braces on sanitized text, eliminating false matches from strings and comments
- Line number calculation moved from O(N) to O(log N) binary search
- Synchronous `fs` I/O replaced with asynchronous `vscode.workspace.fs` APIs
- Search ranking improved: exact word matches rank higher, and the built-in QuickPick fuzzy filter was removed
- Endpoint cache stores a flat array with a size counter for O(1) access; `EndpointCache.search` accepts `maxResults`

<details>
<summary>中文</summary>

### 新增

- 默认 15 并发的文件扫描与节流进度条
- `TextProcessor` 工具：代码净化、行索引预计算与 O(log N) 行号查找
- JSON 转 DTO 的 Lombok 选项（`@Data` 或生成 getter/setter）

### 变更

- 解析器在净化文本上匹配花括号，消除字符串与注释干扰
- 行号计算由 O(N) 改为 O(log N) 二分查找
- 同步 `fs` I/O 替换为异步 `vscode.workspace.fs` API
- 搜索排序改进：完整单词匹配优先，移除 QuickPick 内置模糊过滤
- 端点缓存使用扁平数组与大小计数实现 O(1) 访问；`EndpointCache.search` 接受 `maxResults`

</details>

## [0.0.4] - 2026-04-29

### Added

- Copy Full URL (base URL + path + query parameters)
- Copy as cURL, ready to import into Postman, Bruno, or Insomnia
- `restfulToolkit.baseUrl` setting with auto-detection from `application.yml` / `application.properties`
- `@RequestHeader` and `@HeaderParam` support
- Class-level path concatenation for copy commands

### Fixed

- Method declaration detection after the closing brace of the previous method
- Parenthesis depth tracking in method signature extraction
- Spring Cloud config file priority (`application` → `bootstrap` → `application-{profile}`)

<details>
<summary>中文</summary>

### 新增

- 复制完整 URL（Base URL + 路径 + 查询参数）
- 复制为 cURL 命令，可直接导入 Postman、Bruno 或 Insomnia
- `restfulToolkit.baseUrl` 配置项，并支持从 `application.yml` / `application.properties` 自动检测
- 支持 `@RequestHeader` 与 `@HeaderParam`
- 复制命令拼接类级路径

### 修复

- 前一个方法闭合花括号后的方法声明定位
- 方法签名提取的括号深度跟踪
- Spring Cloud 配置文件优先级（`application` → `bootstrap` → `application-{profile}`）

</details>

## [0.0.3] - 2026-04-27

### Added

- Copy endpoint parameters in multiple formats: URL Params, JSON Body, Form Data, x-www-form-urlencoded
- Nested DTO expansion up to 3 levels with `@JsonProperty`, `@JsonAlias`, and `@JSONField` support
- Automatic format selection by HTTP method and parameter type
- Naming-style auto-detection and toggle (`camelCase` / `snake_case`)
- 75 batch tests covering Spring/JAX-RS parsing, DTO extraction, and format conversion

### Fixed

- Generic collection types (`List<T>`) failing to resolve nested DTO fields
- Unhandled promise rejection in the debounced scan callback

<details>
<summary>中文</summary>

### 新增

- 多种格式复制接口参数：URL Params、JSON Body、Form Data、x-www-form-urlencoded
- 最多 3 层的嵌套 DTO 展开，支持 `@JsonProperty`、`@JsonAlias` 与 `@JSONField`
- 按 HTTP 方法与参数类型自动选择输出格式
- 命名风格自动检测与切换（`camelCase` / `snake_case`）
- 75 个批量测试，覆盖 Spring/JAX-RS 解析、DTO 提取与格式转换

### 修复

- 泛型集合（`List<T>`）无法解析嵌套 DTO 字段
- 防抖扫描回调中的未处理 Promise 拒绝

</details>

## [0.0.2] - 2026-04-20

### Added

- Multi-annotation support: non-REST annotations no longer block detection
- Automated test suite with 49 endpoint validations and 100% line accuracy

### Fixed

- Endpoint navigation jumps to the annotation line instead of the method definition line
- Duplicate slash in class/method path concatenation
- JAX-RS endpoint navigation jumps to the HTTP method annotation line

<details>
<summary>中文</summary>

### 新增

- 多注解支持：非 REST 注解不再阻塞端点检测
- 49 个端点的自动化测试，行号准确性 100%

### 修复

- 端点跳转定位到注解行而非方法定义行
- 类路径与方法路径拼接出现重复斜杠
- JAX-RS 端点跳转定位到 HTTP 方法注解行

</details>

## [0.0.1] - 2026-04-19

### Added

- Initial release: Spring MVC / JAX-RS endpoint scanning, fuzzy search, and precise line-number navigation
- Java and Kotlin support with configurable scan paths and exclusion patterns

<details>
<summary>中文</summary>

### 新增

- 初始版本：Spring MVC / JAX-RS 端点扫描、模糊搜索与精确行号跳转
- 支持 Java 与 Kotlin，可配置扫描路径与排除模式

</details>
