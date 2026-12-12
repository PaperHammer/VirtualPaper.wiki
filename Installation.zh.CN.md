# 安装与升级

[English](Installation) | [简体中文](Installation.zh.CN)

## 系统要求

| 项目 | 要求 |
| --- | --- |
| Windows | Windows 10 2004、Build 19041（`10.0.19041.0`）及以上，或 Windows 11 |
| 架构 | x64 |
| EXE 依赖 | x64 .NET 10 Desktop Runtime 和 ASP.NET Core 10 Runtime；安装器检测缺失项并补装 |
| MSIX 依赖 | 包内自带 .NET 10 |
| Web 播放与预览 | Microsoft Edge WebView2 Runtime |

普通用户无需安装开发用的 .NET SDK。电脑中已有的 .NET 8 不能代替新版需要的 .NET 10 运行时。

## 选择下载方式

**Microsoft Store 与 EXE 版本均免费、功能一致、同步更新**，按偏好选择即可：

- [Microsoft Store](https://apps.microsoft.com/detail/9PNNND6CC1J0)：通过商店安装和更新，包内自带 .NET。
- [EXE 安装器](https://github.com/PaperHammer/VirtualPaper/releases/latest)：通过安装程序安装，并检测补装缺失运行时。

不同的是打包和更新分发方式，不存在单独收费或商店独占的产品功能。

## EXE 安装

1. 从[发行页面](https://github.com/PaperHammer/VirtualPaper/releases/latest)下载安装程序。
2. 运行安装器，允许补装缺少的运行时；下载依赖时需要联网。
3. 选择安装语言并完成安装。
4. 从开始菜单或桌面快捷方式启动 VirtualPaper，然后[添加壁纸](Wallpaper-Library.zh.CN)。

全新配置首次启动时，会使用安装器选择的语言；升级保留应用已保存的语言。之后可在[设置 → 常规](Application-Settings.zh.CN)中切换。

## 升级

使用新版 EXE 安装器覆盖安装即可。升级时同样检测并补装缺少的 .NET 10 运行时，不会卸载已有的 .NET 8。设置和壁纸库数据会保留；重要数据建议在大版本更新前备份。

MSIX 包自带 .NET 运行时，通过商店安装的版本由 Microsoft Store 更新。请沿用对应安装渠道；EXE 与 MSIX 之间的数据迁移不属于自动覆盖升级。

## 工程文件与卸载

可在资源管理器中使用 VirtualPaper 打开 `.vpd` 和 `.vpw`。已打开的工程会切换到对应标签页。`.vpw` 必须与其引用的工程素材一起保留。

通过 **Windows 设置 → 应用** 卸载。EXE 卸载器会询问是否删除用户配置信息，请根据需要选择；壁纸库和可编辑工程文件夹仍应单独备份。
