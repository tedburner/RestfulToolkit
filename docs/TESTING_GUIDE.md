# RestfulToolkit 测试指南

测试分三层：Mocha 单元测试、批量验证脚本、VS Code 扩展宿主手动测试。前两层不需要启动 VS Code，第三层覆盖 QuickPick、剪贴板、文件监听等真实交互。

## 1. 单元测试（Mocha）

```bash
npm test
```

`npm test` 会先执行 `tsc` 编译与 ESLint（`pretest`），再用 `src/test/scripts/mock-vscode.js` 提供的 VS Code API mock 运行 `src/test/**/*.test.ts` 下全部用例，不需要扩展宿主。测试数量以命令输出为准。

`src/test/` 下共 25 个测试套件：

| 领域 | 测试文件 |
|------|----------|
| 解析器 | `parsers/SpringMvcParser.test.ts`、`parsers/JaxRsParser.test.ts`、`parsers/AnnotationParser.test.ts` |
| 参数与 DTO 提取 | `extractor/ParameterExtractor.test.ts`、`extractor/SpringParameterParser.test.ts`、`extractor/JaxRsParameterParser.test.ts`、`extractor/DtoFieldExtractor.test.ts`、`extractor/FormatConverter.test.ts`、`extractor/NameTransformer.test.ts`、`extractor/UrlGenerator.test.ts`、`extractor/CurlConverter.test.ts` |
| 缓存与扫描 | `cache/EndpointCache.test.ts`、`cache/ScanStateManager.test.ts`、`scanner/FileScanner.test.ts` |
| 配置与工具 | `config/ConfigManager.test.ts`、`utils/BaseUrlResolver.test.ts`、`utils/FileWatcher.test.ts`、`utils/TextProcessor.test.ts` |
| 命令与 UI | `commands/CopyEndpointParametersCommand.test.ts`、`commands/CopyUrlCurlCommand.test.ts`、`commands/JsonToClassCommand.test.ts`、`ui/SearchUI.test.ts`、`extension.test.ts` |
| JSON 转 DTO | `generator/JsonClassGenerator.test.ts`、`generator/JsonTypeMapper.test.ts` |

说明：

- 测试入口为 `src/test/runTest.ts`，使用 TDD 风格 Mocha 界面。
- `FileScanner.test.ts` 提供 `stubScanEnvironment` 共享夹具（布置候选文件、内容/元数据与扫描配置，`teardown` 统一回滚），新增扫描用例应复用。

## 2. 批量验证脚本

位置：`src/test/scripts/`。运行前先 `npm run compile`。

```bash
node src/test/scripts/test-sample.js
node src/test/scripts/test-all-files.js
node src/test/scripts/test-parameter-copy.js
node src/test/scripts/test-copy-url-curl.js
node src/test/scripts/test-json-to-class.js
npm run test:curl-semantic
npm run test:dto-compile
```

| 脚本 | 覆盖范围 |
|------|----------|
| `test-sample.js` | `test-sample/` 样例工作区（44 个端点）的解析、参数提取、DTO 展开、cURL、Base URL 与 JSON 转 DTO 全链路 |
| `test-all-files.js` | 53 个端点识别、行号准确性、多路径拆分、Kotlin 支持与框架分布 |
| `test-parameter-copy.js` | Spring/JAX-RS 参数解析、DTO 提取、格式转换与文件完整性 |
| `test-copy-url-curl.js` | URL 生成、cURL 转换、Base URL 解析与 Header 端到端 |
| `test-json-to-class.js` | 命名转换、类型推断、Java/Kotlin 生成与边界情况 |
| `test-curl-semantic.js` | 用真实 `curl` 进程把生成的命令发送到本地 HTTP 接收端，核对实际收到的方法、查询参数、Content-Type、JSON/urlencoded 正文、multipart 分段与 Shell 转义往返；缺少 `curl` 时报告 SKIP 并以 0 退出 |
| `test-dto-compile.js` | JSON 生成 DTO 的结构断言（保留字/重名字段、符号与非 ASCII key 回退、嵌套类命名、按需导入）；`javac` / `kotlinc` 可用时额外做真实编译 |

共享设施：

- `mock-vscode.js` — Node 脚本使用的最小 VS Code API mock，由脚本自动加载
- `lib/dist-check.js` — 批量脚本前置检查：`dist` 落后于 `src` 生产源码时拒绝运行并提示先 `npm run compile`（`SKIP_DIST_CHECK=1` 可跳过）
- `lib/copy-info-fixture.js` — 与 Mocha 侧一致的 `makeCopyInfo` 夹具

各脚本的通过数以运行时输出为准，不在文档中维护固定数字。

## 3. VS Code 扩展宿主手动测试

### 启动扩展开发宿主

1. `npm install && npm run compile`
2. 在 VS Code 中打开本仓库，按 `F5` 启动扩展开发宿主
3. 在宿主窗口中打开 `test-sample/` 或任意 Java/Kotlin 项目

### 测试 1：扫描与搜索

- 扩展激活后状态栏显示扫描进度，输出面板 **RestfulToolkit** 通道打印汇总日志
- 用 `Ctrl+Alt+N` / `Ctrl+\`（macOS 为 `Cmd+Alt+N` / `Cmd+\`）或命令面板 `RestfulToolkit: Search REST Endpoints` 打开 QuickPick
- 搜索 `users`、`post`、`post create`、`dtc` 等关键词，检查匹配与排序
- 首次索引期间打开搜索，应展示已发现的端点与 busy 状态；索引结束后按当前查询刷新
- 结果条目不超过 `restfulToolkit.maxResults`

### 测试 2：跳转与复制

- 选择结果后打开文件，光标定位到声明端点的注解行
- 在 Java/Kotlin 编辑器中右键 Controller 方法，分别执行：
  - `复制接口参数`：选择 URL Params / JSON Body / Form Data / x-www-form-urlencoded，检查剪贴板内容与 DTO 展开
  - `复制完整 URL`：检查 Base URL 与路径拼接
  - `复制为 cURL 命令`：把命令粘贴到终端执行，或导入 Postman/Bruno 验证
- 在资源管理器右键文件夹执行 `从 JSON 生成 DTO 类`，检查 Java、Kotlin 与 Lombok 选项，并验证 Esc 可取消

### 测试 3：实时更新与刷新

- 在 Controller 中新增、修改、删除方法并保存，搜索结果随之更新；删除文件内最后一个端点后旧结果不再残留
- 运行 `刷新端点（增量/全量）`，分别验证增量与全量模式
- 运行 `创建项目配置文件`，修改 `.restful-toolkit.json` 后配置自动重载
- 删除 `active` profile 对应的 Spring 配置文件后，Base URL 应回退到其他配置或默认值

### 测试 4：打包安装

```bash
vsce package
code --install-extension kiturone.restful-toolkit-<version>.vsix
```

卸载：`code --uninstall-extension kiturone.restful-toolkit`。

## 4. 常见问题

| 现象 | 排查方向 |
|------|----------|
| 扩展未激活 | 确认打开了 Java/Kotlin 文件或工作区包含 `*.java` / `*.kt`，然后执行 `Developer: Reload Window` |
| 扫描不到端点 | 检查 `scanPaths` 与 `excludePaths`，确认注解在支持列表内，查看 RestfulToolkit 输出通道，执行全量刷新 |
| 搜索结果不完整 | 确认文件在扫描范围内、注解写法受支持；无路径的 Spring mapping 会继承类路径或使用 `/` |
| 复制命令不可见 | 复制命令只注册在 Java/Kotlin 编辑器右键菜单；确认当前编辑器语言正确且光标位于 Controller 方法内 |
| 跳转行号不符 | 端点跳转到声明它的注解行；嵌套类请确认注解归属正确 |
| DTO 字段未展开 | DTO 类必须在工作区内并被 Controller 文件 import |

更多配置说明见 [CONFIG_SYSTEM.md](CONFIG_SYSTEM.md)，扫描机制见 [INCREMENTAL_SCAN.md](INCREMENTAL_SCAN.md)。
