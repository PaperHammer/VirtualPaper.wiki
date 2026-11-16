# 应用设置

[English](Application-Settings) | [简体中文](Application-Settings.zh.CN)

## 语言与外观

在 **设置 → 常规** 中选择语言，界面文案会即时切换。支持简体中文、繁体中文、英语、日语、韩语、德语、法语、西班牙语、巴西葡萄牙语和俄语。

也可调整主题和背景材质。全新安装的首次语言来自安装器选择，升级保留应用中已保存的语言。

## 动画与硬件加速

两个开关均位于 **设置 → 常规** 的自动启动设置下方。

| 设置 | 作用 |
| --- | --- |
| 界面动画 | 控制受支持的导航、卡片和控件动画；即时生效，并遵循 Windows 动画设置 |
| 硬件加速 | 允许主界面中受支持的功能使用 GPU；下次启动主界面时生效 |

硬件加速作用于主界面中受支持的 WebView2 和绘图流程，不会把独立壁纸播放器、屏保一并切换到相同渲染模式。它主要改善速度或响应，并不会单独提高模型的输出质量。

启用主界面硬件加速后，受支持的图像增强任务才会显示“使用 GPU”。风格迁移本身和深度估计继续使用原有的 CPU 优先流程；增强阶段在 GPU 不可用时可回退到 CPU。详见 [AI 功能](AI-Features.zh.CN)。

## 存储与备份

“存储路径”显示壁纸库位置，可使用文件夹操作查看位置，或通过该设置迁移。普通壁纸库与内置壁纸库会一起迁移，迁移和内置项更新规则见[壁纸库](Wallpaper-Library.zh.CN)。

修改壁纸库位置不会迁移全部应用设置。请分别备份壁纸库、可编辑工程和应用配置。普通 EXE 版本的数据目录为 `%LOCALAPPDATA%\VirtualPaper`；MSIX 安装可能使用包隔离存储。

## 隐私、AI 处理与相关权利

应用内置十种界面语言的离线隐私政策、AI 处理与权利说明、版权信息，可从设置／关于中的相应入口阅读，无需联网打开文档。首次执行 AI 操作时会要求确认 AI 使用说明。

图像推理在本地完成，但 Web 壁纸仍可能访问在线内容，更新检查和运行时补装也可能联网。AI 处理不会为输入素材或输出结果额外赋予使用许可或著作权。

[隐私政策](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/legal/zh-CN/README.md#privacy-policy) · [AI 处理与权利](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/legal/zh-CN/README.md#ai-processing-and-rights) · [版权与许可证](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/legal/zh-CN/README.md#copyright-and-licenses)
