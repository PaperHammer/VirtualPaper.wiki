# 支持的文件类型

[English](Supported-File-Types) | [简体中文](Supported-File-Types.zh.CN)

## 壁纸库素材

| 类型 | 扩展名 |
| --- | --- |
| 静态图片 | `.jpg`、`.jpeg`、`.bmp`、`.png`、`.svg`、`.webp` |
| 动图 | `.gif`、`.apng` |
| 视频 | `.mp4`、`.webm` |
| Web 壁纸包 | 包含有效 Web 工程的 `.zip`、`.rar`、`.7z` |

导入时会同时检查文件内容与扩展名，修改后缀不能把不支持的文件转换为受支持格式。视频能否正常播放还取决于 WebView2 和系统编解码器。

多文件或目录导入会跳过不支持的文件，并继续处理其余内容。完成后汇总导入数量与问题；点击不支持文件的路径可在资源管理器中定位。详见[壁纸库](Wallpaper-Library.zh.CN)。

## 可编辑工程

| 格式 | 用途 |
| --- | --- |
| `.vpd` | 保留图层的图像工程 |
| `.vpw` | Web 工程清单；需要与工程目录及素材一起保留 |

在创作工作区或资源管理器中通过“使用 VirtualPaper 打开”打开工程。工程文件与用于壁纸库导入的 Web 压缩包用途不同。

图像编辑器可导出 PNG、BMP、JPEG、JPEG XR；Web 工程导出为壁纸包后再导入壁纸库，详见 [Web 交互型壁纸](Web-Interactive-Wallpaper.zh.CN)。

## 视频增强输入

实验性视频增强支持 `.mp4`、`.m4v`、`.mov`、`.mkv`、`.avi`、`.wmv`、`.asf`、`.3gp`、`.3g2`。在支持的编码／容器范围内，输出保留源容器及原有额外轨道。WebM 仍可作为壁纸播放，但不作为视频增强输入。增强接受受支持的 8-bit SDR 素材，拒绝 HDR／高位深输入。

部分增强输出可以保存或用关联播放器打开，但不能导入壁纸库。尺寸／FPS 选项及预览、对比的区别见 [AI 功能](AI-Features.zh.CN)。

## AI 输入与 3D 壁纸

风格迁移、图像增强支持 `.jpg`、`.jpeg`、`.png`、`.bmp`、`.webp`。SVG 可用于壁纸播放，但不作为 AI 输入格式。

图片支持相应运行方式时，可选择普通或基于深度图的视差。深度视差使用 Depth Anything V2 在本地生成深度图，并在可用时复用缓存。详见 [AI 功能](AI-Features.zh.CN)。

实现参考：[文件验证与扩展名映射](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/src/VirtualPaper.Common/Utils/Files/FileFilter.cs)。
