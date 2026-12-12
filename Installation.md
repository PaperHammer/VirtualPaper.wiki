# Installation and upgrades

[English](Installation) | [简体中文](Installation.zh.CN)

## Requirements

| Item | Requirement |
| --- | --- |
| Windows | Windows 10 version 2004, build 19041 (`10.0.19041.0`), or later; Windows 11 |
| Architecture | x64 |
| EXE dependencies | x64 .NET 10 Desktop Runtime and ASP.NET Core 10 Runtime; detected and installed by setup when missing |
| MSIX dependencies | .NET 10 is included in the package |
| Web playback and previews | Microsoft Edge WebView2 Runtime |

The .NET SDK is for development; users do not need to install it. An existing .NET 8 installation does not replace the required .NET 10 runtimes.

## Choose a download

The **Microsoft Store and EXE editions are both free, have the same features, and are updated in sync**. Choose the installation method you prefer:

- [Microsoft Store](https://apps.microsoft.com/detail/9PNNND6CC1J0): install and receive updates through the Store; .NET is packaged with the app.
- [EXE installer](https://github.com/PaperHammer/VirtualPaper/releases/latest): install using setup, which checks missing runtime prerequisites.

The packaging/update delivery differs; there is no separate set of paid or Store-only product features.

## EXE installation

1. Download the installer from [Releases](https://github.com/PaperHammer/VirtualPaper/releases/latest).
2. Run setup. Allow it to install missing runtime prerequisites; this can require a network connection.
3. Select the installer language and finish setup.
4. Open VirtualPaper from the Start menu or desktop shortcut, then [add a wallpaper](Wallpaper-Library).

On a fresh profile, the installer language initializes the application language. Upgrades preserve a previously saved application language. Change it later in [Settings → General](Application-Settings).

## Upgrading

Run the newer EXE installer over the existing installation. Missing .NET 10 runtimes are also installed during upgrades. Existing .NET 8 runtimes are not removed. User settings and library data are retained; back them up before a major upgrade.

MSIX packages include their .NET runtime; Store installations receive updates through Microsoft Store. Use the intended update channel for your installation. EXE-to-MSIX data migration is not described as an automatic upgrade.

## Project files and uninstalling

`.vpd` and `.vpw` projects can be opened with VirtualPaper from Explorer. If a project is already open, the application switches to its tab. A `.vpw` file must stay with its referenced project assets.

Uninstall through **Windows Settings → Apps**. The EXE uninstaller asks whether to delete user configuration information; read that choice before confirming. Keep your wallpaper libraries and editable project folders backed up separately.
