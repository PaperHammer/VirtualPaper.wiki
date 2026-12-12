# Contributing

[English](Contributing) | [简体中文](Contributing.zh.CN)

## Build the current source

The application targets Windows 10 build 19041 or newer. For development, use Visual Studio 2026 on a Windows version supported by that IDE, with .NET desktop and Windows App SDK/WinUI tools and a stable .NET 10 SDK. The root `global.json` selects the SDK policy. Open `src/VirtualPaper.sln`; use Visual Studio MSBuild so the solution's project/platform mappings are honored:

```powershell
msbuild src/VirtualPaper.sln /t:Build /p:Configuration=Release '/p:Platform=Any CPU' /restore /m
```

See the [development guide](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/doc/development-guide.md) for Windows SDK, WebView2 and packaging prerequisites. Start the Core project for normal application use; Core owns the tray/services and launches the separate WinUI process.

| Area | Projects |
| --- | --- |
| Core and processes | `VirtualPaper`, `VirtualPaper.UI`, `VirtualPaper.PlayerWeb`, `VirtualPaper.ScreenSaver` |
| Library and settings | `VirtualPaper.WpSettingsPanel`, `VirtualPaper.AppSettingsPanel` |
| Creation workspace | `VirtualPaper.EditPanel`, `StaticImg`, `WebBackdrop`, `Workloads.Entry` |
| AI | `VirtualPaper.IntelligentPanel`, `VirtualPaper.ML` |
| Shared infrastructure | `VirtualPaper.Common`, `VirtualPaper.Models`, `VirtualPaper.UIComponent`, `VirtualPaper.Grpc.*` |

## Tests

After a full Release solution build, run a focused project job:

```powershell
pwsh -NoProfile -File test/Run-ProjectTests.ps1 -JobId test-core
pwsh -NoProfile -File test/Run-ProjectTests.ps1 -JobId test-ui-logic
pwsh -NoProfile -File .github/scripts/validate-test-workflow.ps1
```

Full acceptance uses `test/Run-Tests.ps1` in elevated PowerShell on a clean Windows test installation. It includes contracts, a Release rebuild, nine registered project jobs, including screen saver and release-artifact checks, EXE packaging, installed smoke and independent real UI acceptance. `test/Run-MsixTests.ps1` owns complete MSIX acceptance. Installer tests change actual installed files; real UI needs an unlocked desktop and can occupy the foreground. Focused tests do not replace full acceptance. Read the [testing guide](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/test/README.md) and [testing skill](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/.agents/skills/testing/SKILL.md) before running these paths.

## Translations

Edit only `localization/Strings/<locale>/Resources.resw` and `localization/LanguageCatalog.json` for source text and supported-language metadata. Generated UI/Core/Common, installer and MSIX outputs remain under `obj`; do not edit generated files. See the [localization guide](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/localization/README.md).

## Pull requests and manual CI

Open feature/fix PRs against `dev`; releases use `dev → main`. Discuss significant scope first and include appropriate regression coverage. Use concise titles such as `feat:`, `fix:`, `refactor:`, `docs:` or `test:`.

Pre-merge Check and Pre-release are manual. **Run workflow** selects the branch containing the workflow definition; the PR number separately selects the tested merge snapshot. Select a workflow branch that includes the current .NET 10 scripts, rather than an old branch with .NET 8 output paths. A rerun keeps the original workflow revision; create a new run when that definition must change.

`dev → main` requires exactly one `version:*` label. `channel:msstore` selects Store handling in Pre-release. Follow the [workflow guide](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/.github/workflows/README.md) for all release rules, package gates and draft behavior. Do not commit build outputs, `TestResults`, installed plugin copies or downloaded model weights.

This Wiki synchronization was checked against source commit [`07d4e151`](https://github.com/PaperHammer/VirtualPaper/commit/07d4e1519fb9f4c03e0292286876f29d4c4d0875).
