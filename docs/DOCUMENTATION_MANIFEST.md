# RestfulToolkit 文档索引

本文件是仓库文档的入口与维护规则。新增、移动或删除文档时，请同步更新这里。

## 对外文档（随扩展发布或在 Marketplace / GitHub 展示）

| 文档 | 说明 |
|------|------|
| [README.md](../README.md) | 英文主文档（Marketplace 详情页内容） |
| [README_CN.md](../README_CN.md) | 中文主文档，与英文版逐节对齐 |
| [CHANGELOG.md](../CHANGELOG.md) | 用户可读的版本变更日志；英文为主，中文折叠在 `<details>` 中 |
| [package.nls.json](../package.nls.json) / [package.nls.zh-cn.json](../package.nls.zh-cn.json) | 命令标题与配置项描述的中英文本地化 |

## 内部文档

| 文档 | 说明 |
|------|------|
| [RELEASING.md](RELEASING.md) | 发布流程：Marketplace 可信发布，以及可选的 Open VSX 发布 |
| [TESTING_GUIDE.md](TESTING_GUIDE.md) | 测试分层、命令与扩展宿主手动测试步骤 |
| [CONFIG_SYSTEM.md](CONFIG_SYSTEM.md) | 配置优先级、配置项与项目配置文件说明 |
| [INCREMENTAL_SCAN.md](INCREMENTAL_SCAN.md) | 纯内存扫描状态、增量刷新与 watcher 协作机制 |
| [CODE_AUDIT_2026-06-01.md](archive/CODE_AUDIT_2026-06-01.md) | 归档：2026-06-01 全面代码审查（已处置） |
| [CODE_REVIEW_2026-07-29.md](archive/CODE_REVIEW_2026-07-29.md) | 归档：2026-07-29 解析器/扫描/Base URL 审查（已处置） |
| [LOGIC_PERFORMANCE_REVIEW_2026-10-25.md](archive/LOGIC_PERFORMANCE_REVIEW_2026-10-25.md) | 归档：2026-10-25 逻辑与性能审查（已处置） |
| [OPTIMIZATION_PLAN.md](archive/OPTIMIZATION_PLAN.md) | 归档：截至 2026-07-29 的优化任务清单（已完成） |
| [superpowers/plans](superpowers/plans) / [superpowers/specs](superpowers/specs) | 2026 年功能实现计划与设计规格（参数复制、JSON 转 DTO、v0.0.8 发布准备） |
| [AGENTS.md](../AGENTS.md) / [CLAUDE.md](../CLAUDE.md) | Agent 开发指导（AGENTS.md 为唯一维护源，CLAUDE.md 只是指向它的入口） |
| [openspec/](../openspec) | OpenSpec 规范与变更记录 |

## 测试夹具与脚本

| 位置 | 用途 |
|------|------|
| `src/test/` | 25 个 Mocha 单元测试套件，`npm test` 运行 |
| `src/test/scripts/` | 7 个批量验证脚本，以及 `mock-vscode.js` 与 `lib/` 共享前置检查 |
| `test-sample/` | 当前主样例工作区（44 个预期端点），供 `test-sample.js` 与手动宿主测试使用 |
| `test-project/` | 早期综合样例项目，保留用于历史兼容检查 |

## 维护规则

- **对外文档不写内部实现细节**：内存缓存、版本令牌、并发上限、堆结构等属于 CHANGELOG 或内部文档；README 只写用户可观察的行为。
- **中英文同步**：README.md 与 README_CN.md 结构逐节对齐；CHANGELOG 只保留一份英文正文，中文放在折叠块中。
- **不写死易漂移的测试数字**：测试数量与脚本通过数以实际命令输出为准，文档只描述覆盖范围。
- **历史文档进 `docs/archive/`**：审查报告、优化清单完成后移入归档并保留顶部状态说明，不再作为当前事实来源。
- **发布时同步**：`package.json` / `package-lock.json` 版本、CHANGELOG、README 版本徽章，以及本索引中的版本引用。
- **图片资源**：`docs/screenshot.png` 为旧版界面截图，当前未被 README 引用；重新截取当前界面后再替换并嵌入两份 README。
