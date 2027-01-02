# RestfulToolkit

[![VS Code Extension](https://img.shields.io/badge/VS%20Code-Extension-blue.svg)](https://code.visualstudio.com/)
[![Version](https://img.shields.io/badge/version-0.0.11-green.svg)](https://github.com/tedburner/RestfulToolkit)
[![Installs](https://img.shields.io/badge/installs-558-blue.svg)](https://marketplace.visualstudio.com/items?itemName=kiturone.restful-toolkit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[English](README.md) | **中文**

RestfulToolkit 把 IntelliJ IDEA 里的 REST 端点工作流带到了 VS Code。它为你 Java/Kotlin 的 Spring MVC、Spring Boot 和 JAX-RS Controller 中声明的每个端点建立索引，让你可以搜索端点并直接跳到源码、复制参数，或者生成拿来就能发送的 URL / cURL 命令——全程不需要启动应用，也不用离开编辑器。

所有处理都在本地针对源码完成，不需要运行服务器、注解处理器或任何构建步骤。

## 功能亮点

| 能力 | 说明 |
|------|------|
| 端点搜索 | 按 URL 路径、Controller 类名、方法名、HTTP 方法、camelCase 缩写或多个关键词查找端点；首次索引尚未完成时也可以立即搜索。 |
| 源码跳转 | 从搜索结果直接跳到声明该端点的注解所在行。 |
| 请求参数 | 把端点参数复制为 URL 查询参数、JSON 请求体、表单数据或 `x-www-form-urlencoded` 请求体。 |
| DTO 字段展开 | 自动展开 `@RequestBody` / `@ModelAttribute` DTO（含 Java `record`），最多 3 层，并跳过 `static`、`transient` 与 `@JsonIgnore` 成员。 |
| 完整 URL | 结合正确的 Base URL、context path 和查询参数占位符生成完整 URL。 |
| cURL 命令 | 生成包含 HTTP 方法、请求头、查询参数和请求体的 `curl` 命令，可直接导入 Postman、Bruno 或 Insomnia。 |
| Base URL 自动检测 | 自动从 Spring 配置（`application.yml`、`application.properties`、profile 文件及多模块结构）中读取主机与端口。 |
| JSON 转 DTO | 从选中文本或剪贴板 JSON 生成 Java / Kotlin DTO 类。 |
| 实时更新 | 保存 Controller 或 DTO 后，受影响的端点会自动刷新。 |

## 支持的项目

### 框架

- Spring MVC / Spring Boot
- JAX-RS（`javax.ws.rs` 或 `jakarta.ws.rs`）

### 文件类型

- Java（`*.java`）
- Kotlin（`*.kt`）

### 端点注解

| 框架 | 支持的注解 |
|------|------------|
| Spring | `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping` |
| JAX-RS | `@Path`, `@GET`, `@POST`, `@PUT`, `@DELETE`, `@PATCH` |

声明多个路径的注解（如 `@GetMapping({"/users", "/list"})`）会被索引为多个独立端点。

## 环境要求

- VS Code 1.74 或更高版本
- 包含 Java 或 Kotlin 源码文件的工作区

## 安装

在 Visual Studio Marketplace 安装：

1. 使用 `Ctrl+Shift+X` 打开扩展视图。
2. 搜索 **RestfulToolkit**，确认发布者为 **kiturone**，或直接打开：<https://marketplace.visualstudio.com/items?itemName=kiturone.restful-toolkit>。
3. 点击 **Install**。

> Marketplace 中存在多个名称相近的 REST 扩展，请认准发布者 `kiturone`。

从源码运行：

```bash
git clone https://github.com/tedburner/RestfulToolkit.git
cd RestfulToolkit
npm install
npm run compile
```

然后在 VS Code 中按 `F5` 启动扩展开发宿主。

## 使用方式

### 搜索端点

通过命令面板或快捷键打开：

- 命令面板：`RestfulToolkit: 搜索 REST 端点`
- Windows/Linux：`Ctrl+Alt+N` 或 `Ctrl+\`
- macOS：`Cmd+Alt+N` 或 `Cmd+\`

搜索支持：

- 路径片段：`users`
- HTTP 方法：`post`
- 多个关键词：`post create`
- camelCase 缩写：`dtc` 匹配 `DataTransferController`

工作区还在建立索引时也可以随时打开搜索：已发现的端点会立即展示，索引完成后结果自动刷新。展示数量由 `restfulToolkit.maxResults` 控制。

### 复制端点参数

在 Java 或 Kotlin 编辑器中右键点击 Controller 方法（或把光标放在方法内），选择 `RestfulToolkit: 复制接口参数`。

支持的参数注解：

| 框架 | 注解 |
|------|------|
| Spring | `@RequestParam`, `@PathVariable`, `@RequestBody`, `@RequestPart`, `@ModelAttribute`, `@RequestHeader` |
| JAX-RS | `@PathParam`, `@QueryParam`, `@FormParam`, `@HeaderParam` |

可选格式：

- URL Params
- JSON Body
- Form Data
- x-www-form-urlencoded

当工作区中能解析到 DTO 类时，`@RequestBody` 和 `@ModelAttribute` 参数（含 Java `record` 组件）会自动展开为字段，并跳过 `static`、`transient` 与 `@JsonIgnore` 成员；同时支持校验注解（如 `@Valid`、`@NotBlank`）、`@RequestParam(name = "...")`、数组、可变参数与多参数泛型。未设置 `restfulToolkit.copyNameFormat` 时，命名风格按参数名自动推断。

### 复制完整 URL

在 Java 或 Kotlin 编辑器中右键点击端点方法，选择 `RestfulToolkit: 复制完整 URL`。

如果 Spring mapping 同时声明了多个路径，复制命令使用源码中第一个声明的路径；搜索仍会把每个声明路径列为独立端点。

输出示例：

```text
http://localhost:8080/api/users/{id}?keyword=
```

Base URL 解析顺序：

1. `restfulToolkit.baseUrl` VS Code 设置
2. 当前资源所属工作区根目录下的 `.restful-toolkit.json`
3. Spring 配置文件，例如 `application.yml`、`application.properties`、`bootstrap.yml` 和 profile 专用文件（支持 `spring.profiles.active`，多模块项目优先匹配最近的模块）
4. 默认回退值 `http://localhost:8080`

自动检测出的值只在当前会话的内存中缓存，并在相关 Spring 配置文件被创建、修改或删除时刷新。多根工作区会按当前文件所属的文件夹读取 Base URL 和 `maxResults`。

### 复制为 cURL

在 Java 或 Kotlin 编辑器中右键点击端点方法，选择 `RestfulToolkit: 复制为 cURL 命令`。

输出示例：

```bash
curl -X POST 'http://localhost:8080/api/users' -H 'Content-Type: application/json' -d '{"name": "", "email": ""}'
```

命令会按需包含 HTTP 方法、完整 URL、请求头和请求体。对于 Spring 表单请求，`@RequestParam` 字段默认放入表单正文，因为仅凭该注解无法区分表单字段与 URL 查询参数。

### 从 JSON 生成 DTO 类

在资源管理器中右键点击文件夹，选择 `RestfulToolkit: 从 JSON 生成 DTO 类`。

生成器从当前选区或剪贴板读取 JSON，支持：

- 输出 Java 或 Kotlin
- 嵌套对象和数组
- 用 `@JsonProperty` 保留原始 JSON key
- Java DTO 可选 Lombok 模式（`@Data`）

### 刷新端点

运行 `RestfulToolkit: 刷新端点（增量/全量）` 并选择模式：

- **增量**：只重新扫描上次扫描后发生变化的文件，日常使用选这个。
- **全量**：重新扫描所有匹配文件。修改 `scanPaths` 后，或发现结果不完整时使用。

### 创建项目配置文件

运行 `RestfulToolkit: 创建项目配置文件`，在工作区根目录生成 `.restful-toolkit.json`。多根工作区会让你选择放到哪个文件夹。

## 配置

RestfulToolkit 按以下优先级读取配置：

1. VS Code 工作区设置
2. 工作区根目录下的 `.restful-toolkit.json`
3. 内置默认值

| VS Code 设置 | 类型 | 默认值 | 说明 |
|--------------|------|--------|------|
| `restfulToolkit.scanPaths` | `array` | `["**/src/main/java/**/*.java", "**/src/main/kotlin/**/*.kt"]` | 需要扫描的文件 glob 模式。 |
| `restfulToolkit.excludePaths` | `array` | `["**/src/test/**", "**/target/**", "**/build/**", "**/.gradle/**", "**/node_modules/**"]` | 需要跳过的 glob 模式。按所属工作区的相对路径匹配，因此 `module/build/**` 同样有效。 |
| `restfulToolkit.maxResults` | `number` | `100` | 最大搜索结果数，限制在 1–1000。 |
| `restfulToolkit.copyNameFormat` | `string` | 未设置 | 强制指定复制参数的命名风格：`camelCase` 或 `snake_case`；未设置时按参数名自动推断。 |
| `restfulToolkit.baseUrl` | `string` | `""` | 生成 URL 和 cURL 命令使用的 Base URL；留空时从 Spring 配置自动检测。 |

`.restful-toolkit.json` 接受同名配置项（去掉 `restfulToolkit.` 前缀），同样支持 `baseUrl` 和 `copyNameFormat`：

```json
{
  "scanPaths": [
    "**/src/main/java/**/*.java",
    "**/src/main/kotlin/**/*.kt"
  ],
  "excludePaths": [
    "**/src/test/**",
    "**/target/**",
    "**/build/**"
  ],
  "maxResults": 100
}
```

修改 `.restful-toolkit.json` 会自动重新加载配置并刷新端点。多根工作区中每个文件夹使用各自的 `.restful-toolkit.json`。

## 已知限制

- 无法检测从父类继承的端点。
- 无法解析 `${api.path}` 这类路由占位符。
- 无法检测通过 `@Configuration` 类注册的路由。
- 对 Kotlin 字符串模板仅提供有限支持。
- 无法检测 Kotlin 表达式函数体（`fun e() = service()`）声明的端点。
- 无法检测返回类型含嵌套泛型的 JAX-RS 方法（如 `Map<String, List<String>>`）；单层泛型不受影响。
- 不会评估 `@ConditionalOnProperty` 等条件注解。

检测范围针对通过注解声明的 Controller 方法。通过编程方式或自定义组合注解注册路由的项目，结果可能不完整。

## 故障排查

| 问题 | 建议 |
|------|------|
| 没有找到端点 | 检查 `restfulToolkit.scanPaths`（或 `.restful-toolkit.json` 中的 `scanPaths`），然后执行一次**全量**刷新。 |
| 生成的 URL 主机或端口不正确 | 设置 `restfulToolkit.baseUrl`，或检查 `application.yml` / `application.properties`。 |
| DTO 字段没有展开 | 确认 DTO 类在工作区内，并且被 Controller 文件 import。 |
| 搜索结果看起来过期 | 执行一次**全量**刷新。 |
| 需要诊断信息 | 打开输出面板（Output），选择 **RestfulToolkit** 输出通道。 |

## 开发

发布流程详见 [docs/RELEASING.md](docs/RELEASING.md)。

```bash
npm install
npm run compile
npm test
npm run build
```

额外验证脚本：

```bash
npm run test:marketplace-stats
npm run test:curl-semantic
npm run test:dto-compile
node src/test/scripts/test-sample.js
node src/test/scripts/test-parameter-copy.js
node src/test/scripts/test-copy-url-curl.js
node src/test/scripts/test-all-files.js
node src/test/scripts/test-json-to-class.js
```

## 路线图

- 支持 Micronaut 和 Quarkus
- 集成 Spring Boot Actuator
- 在 VS Code 内执行 HTTP 请求
- Services 树视图
- 继承路由与 `@Configuration` 类路由
- 跨会话索引持久化

## 反馈

欢迎在 [GitHub Issues](https://github.com/tedburner/RestfulToolkit/issues) 提交问题、Bug 报告和功能建议。

## 许可证

MIT。详见 [LICENSE](LICENSE)。
