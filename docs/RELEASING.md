# 发布流程

`.github/workflows/publish.yml` 使用 GitHub Actions 与 Marketplace Trusted Publishing 发布稳定版。Open VSX 渠道可选，目前尚未接入。

## 一次性配置

### Marketplace（已配置）

在 [Marketplace 发布者管理页](https://marketplace.visualstudio.com/manage/publishers/kiturone) 的 Trusted Publishing 中创建策略：仓库所有者 `tedburner`，仓库 `RestfulToolkit`，工作流文件 `publish.yml`，不设置 Environment。策略允许该工作流代表 `kiturone` 发布扩展，需使用具备发布者管理权限的账户配置。工作流使用 OIDC，不需要 `VSCE_PAT`。

### Open VSX（可选，尚未接入）

Open VSX 与 Marketplace 是两条独立渠道，同一个 `.vsix` 需要分别发布；Cursor、Windsurf、VSCodium 等编辑器只从 Open VSX 安装扩展。

1. 用 GitHub 账号登录 [open-vsx.org](https://open-vsx.org/)，并在账号设置中关联 Eclipse 账号、签署 Eclipse Foundation Open VSX Publisher Agreement（不签署无法发布）。
2. 确认命名空间 `kiturone` 归属当前账号（首次发布时创建）。
3. 在 open-vsx.org 用户设置中生成 Access Token，将其保存为 GitHub 仓库 Secret `OVSX_TOKEN`。
4. 在 `publish.yml` 的 Marketplace 发布步骤之后增加 Open VSX 步骤，或手动发布：

   ```bash
   npx ovsx publish <path-to-vsix> -p %OVSX_TOKEN%
   ```

   使用 GitHub Action 时可采用 `HaaLeo/publish-vscode-extension`，`registryUrl` 设为 `https://open-vsx.org`，`pat` 传入 `OVSX_TOKEN`。建议复用同一个 VSIX 产物，不要重新打包。

> Marketplace 安装量徽章只统计 Marketplace 的安装，Open VSX 的下载量在 open-vsx.org 的扩展页面单独查看。

## 发布新版本

1. 更新 `package.json`、`package-lock.json` 的版本，整理 `CHANGELOG.md`，同步 README 版本徽章及 [DOCUMENTATION_MANIFEST.md](DOCUMENTATION_MANIFEST.md) 中的版本引用并提交。
2. 在 GitHub Actions 手动运行 **Publish VS Code extension**，检查测试和 VSIX 产物；手动运行不会发布。
3. 为已提交版本创建并推送稳定版 tag，例如 `git tag v0.0.10`、`git push origin v0.0.10`。tag 必须严格等于 `v` 加 `package.json` 的三段版本号。
4. 工作流通过测试后打包一次，将相同 VSIX 发布到 Marketplace，再创建 GitHub Release 并附加该文件。检查 Actions、[Marketplace](https://marketplace.visualstudio.com/items?itemName=kiturone.restful-toolkit) 和 GitHub Release 的结果。
5. 如已接入 Open VSX，用同一份 VSIX 发布并核对 [Open VSX 页面](https://open-vsx.org/extension/kiturone/restful-toolkit)。

推送 tag 会触发实际发布，只对准备公开的提交创建 tag。若 Marketplace 已成功而 GitHub Release 步骤失败，应从该次 Actions 的 `extension-vsix` 产物手动补建 Release 和上传附件；不要重新推送版本或假定 Marketplace 发布可以回滚。若 Marketplace 发布结果不确定，先检查 Marketplace 版本，再决定如何处理。
