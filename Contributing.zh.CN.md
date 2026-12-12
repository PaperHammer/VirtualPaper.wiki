# 参与贡献

[English](Contributing) | [简体中文](Contributing.zh.CN)

## 编译当前源码

应用面向 Windows 10 Build 19041 及以上。开发环境应使用 Visual Studio 2026 支持的 Windows 版本，安装 .NET 桌面与 Windows App SDK／WinUI 工具，以及正式版 .NET 10 SDK。根目录 `global.json` 定义 SDK 选择规则。打开 `src/VirtualPaper.sln`，通过 Visual Studio MSBuild 保持解决方案中的项目／平台映射：

```powershell
msbuild src/VirtualPaper.sln /t:Build /p:Configuration=Release '/p:Platform=Any CPU' /restore /m
```

Windows SDK、WebView2 和打包前提见[开发指南](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/doc/development-guide.md)。正常运行从 Core 项目启动，Core 管理托盘和服务，再启动独立 WinUI 进程。

| 范围 | 项目 |
| --- | --- |
| Core 与独立进程 | `VirtualPaper`、`VirtualPaper.UI`、`VirtualPaper.PlayerWeb`、`VirtualPaper.ScreenSaver` |
| 壁纸库与设置 | `VirtualPaper.WpSettingsPanel`、`VirtualPaper.AppSettingsPanel` |
| 创作工作区 | `VirtualPaper.EditPanel`、`StaticImg`、`WebBackdrop`、`Workloads.Entry` |
| AI | `VirtualPaper.IntelligentPanel`、`VirtualPaper.ML` |
| 公共基础设施 | `VirtualPaper.Common`、`VirtualPaper.Models`、`VirtualPaper.UIComponent`、`VirtualPaper.Grpc.*` |

## 测试

完整 Release 解决方案构建后，可运行单项项目测试：

```powershell
pwsh -NoProfile -File test/Run-ProjectTests.ps1 -JobId test-core
pwsh -NoProfile -File test/Run-ProjectTests.ps1 -JobId test-ui-logic
pwsh -NoProfile -File .github/scripts/validate-test-workflow.ps1
```

完整验收在干净的 Windows 测试环境中，以管理员 PowerShell 运行 `test/Run-Tests.ps1`，包含契约、Release 重构建、九组已登记项目任务（包括独立屏保测试和发布产物检查）、EXE 打包、安装冒烟和独立真实 UI。完整 MSIX 验收使用 `test/Run-MsixTests.ps1`。安装验收会修改真实安装文件，真实 UI 需要解锁桌面并可能占用前台；单项测试不能代替完整验收。运行前阅读[测试说明](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/test/README.zh-CN.md)及[测试 skill](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/.agents/skills/testing/SKILL.md)。

## 多语言

源文案只维护在 `localization/Strings/<locale>/Resources.resw`，支持语种元数据维护在 `localization/LanguageCatalog.json`。UI／Core／Common、安装器和 MSIX 的生成结果位于 `obj`，不要修改生成文件。详见[本地化指南](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/localization/README.md)。

## PR 与手动 CI

功能／修复 PR 提交到 `dev`，发布使用 `dev → main`。较大改动请先讨论范围，并补充相应回归。标题使用 `feat:`、`fix:`、`refactor:`、`docs:`、`test:` 等简洁前缀。

Pre-merge Check 与 Pre-release 均为手动流程。**Run workflow** 的分支选择决定流水线定义，PR 编号另外决定被测试的合并快照。应选择包含当前 .NET 10 脚本的分支，避免使用仍检查 .NET 8 路径的旧分支。Rerun 保留原流水线版本，需要改变定义时应重新发起运行。

`dev → main` 必须具有且仅有一个 `version:*` 标签，Pre-release 中的商店流程由 `channel:msstore` 选择。完整发布规则、安装验收门禁与草稿行为见[工作流说明](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/.github/workflows/README.zh-CN.md)。不要提交构建输出、`TestResults`、已部署的插件副本或下载的模型权重。

本次 Wiki 同步以源码提交 [`07d4e151`](https://github.com/PaperHammer/VirtualPaper/commit/07d4e1519fb9f4c03e0292286876f29d4c4d0875) 为核对基线。
