# RestfulToolkit 配置系统

## 优先级

RestfulToolkit 按以下顺序解析每个配置项，先命中者生效：

1. **VS Code 设置**（`restfulToolkit.*`，仅显式写入的值生效）
2. **项目配置文件** `.restful-toolkit.json`
3. **内置默认值**（`src/config/ScanConfig.ts` 的 `DEFAULT_CONFIG`，也是 `package.json` 中默认值的来源）

`maxResults`、`baseUrl`、`copyNameFormat` 等标量设置按当前资源所属的工作区文件夹解析；多根工作区中 `scanPaths` / `excludePaths` 按每个根目录独立合成，互不合并。

## 配置方式

### VS Code 设置

按 `Ctrl+,` 打开设置并搜索 `restfulToolkit`，或编辑 `settings.json`：

```json
{
  "restfulToolkit.scanPaths": [
    "**/src/main/java/**/*.java",
    "**/src/main/kotlin/**/*.kt"
  ],
  "restfulToolkit.excludePaths": [
    "**/src/test/**",
    "**/target/**",
    "**/build/**",
    "**/.gradle/**",
    "**/node_modules/**"
  ],
  "restfulToolkit.maxResults": 100
}
```

| 设置 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `restfulToolkit.scanPaths` | `array` | `["**/src/main/java/**/*.java", "**/src/main/kotlin/**/*.kt"]` | 需要扫描的文件 glob 模式 |
| `restfulToolkit.excludePaths` | `array` | `["**/src/test/**", "**/target/**", "**/build/**", "**/.gradle/**", "**/node_modules/**"]` | 排除的 glob 模式，按文件所属工作区的相对路径匹配 |
| `restfulToolkit.maxResults` | `number` | `100` | 搜索结果上限，限制在 1–1000 |
| `restfulToolkit.copyNameFormat` | `string` | 未设置 | 复制参数时强制使用 `camelCase` 或 `snake_case`；未设置时按参数名自动推断 |
| `restfulToolkit.baseUrl` | `string` | `""` | 生成 URL / cURL 使用的 Base URL；留空时自动检测 |

### 项目配置文件

运行命令 `RestfulToolkit: 创建项目配置文件`，会在工作区根目录生成 `.restful-toolkit.json`；多根工作区会让你选择目标文件夹。也可以手动创建：

```json
{
  "scanPaths": [
    "**/src/main/java/**/*.java",
    "**/src/main/kotlin/**/*.kt"
  ],
  "excludePaths": [
    "**/src/test/**",
    "**/target/**",
    "**/build/**",
    "**/.gradle/**",
    "**/node_modules/**"
  ],
  "maxResults": 100,
  "baseUrl": "http://localhost:8080/api",
  "copyNameFormat": "snake_case"
}
```

- 字段与 VS Code 设置同名，不需要 `restfulToolkit.` 前缀，五个字段全部受支持。
- 文件可提交到 Git，供团队共享。
- 只从工作区文件夹根目录读取：`project-root/.restful-toolkit.json` 有效，`project-root/submodule/.restful-toolkit.json` 不会被该根加载。
- 创建、修改或删除 `.restful-toolkit.json` 会自动重载配置并刷新端点；配置解析会校验字段类型并忽略未知字段。

## 默认配置

`src/config/ScanConfig.ts` 的 `DEFAULT_CONFIG` 是默认值的唯一来源，支持单模块、多模块 Maven/Gradle 与多层嵌套项目。`excludePaths` 使用相对所属工作区的路径匹配，因此 `module/build/**` 与 `**/build/**` 都可以用于多模块项目。

## Base URL 解析顺序

1. `restfulToolkit.baseUrl` VS Code 设置
2. 当前资源所属工作区文件夹的 `.restful-toolkit.json`
3. Spring 配置文件：`application.yml`、`application.properties`、`bootstrap.yml` 及 profile 专用文件（遵守 `spring.profiles.active`，多模块项目优先就近子模块，只读取顶层 `server:` 配置）
4. 默认值 `http://localhost:8080`

自动检测结果只保存在当前会话内存中，相关 Spring 配置文件变化时失效并重新读取。

## 配置生效方式

- **修改 VS Code 设置**：立即重载。仅扫描范围（`scanPaths` / `excludePaths`）变化会触发重扫，其他设置在下一次操作时生效。
- **修改 `.restful-toolkit.json`**：自动重载并刷新端点。
- **需要手动重建索引**：运行 `RestfulToolkit: 刷新端点（增量/全量）`，按需选择增量或全量。

## 调试

打开输出面板（`Ctrl+Shift+U` 或命令 `View: Toggle Output`），选择 **RestfulToolkit** 通道，日志会包含当前生效的 `scanPaths`、扫描模式与汇总统计。

## 相关文档

- [README_CN.md](../README_CN.md) — 扩展使用指南
- [CHANGELOG.md](../CHANGELOG.md) — 版本更新历史
- [TESTING_GUIDE.md](TESTING_GUIDE.md) — 测试指南
