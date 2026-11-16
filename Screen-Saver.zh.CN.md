# 屏保

[English](Screen-Saver) | [简体中文](Screen-Saver.zh.CN)

## 设置方法

1. 先为主显示器设置壁纸，并保持 VirtualPaper 的 Core／托盘后台运行。
2. 打开屏保设置，启用屏保并选择等待时间。
3. 根据需要选择气泡等可用叠加效果。
4. 选择退出屏保时是否锁定 Windows。

主界面的硬件加速开关不控制这个独立屏保进程。该功能由 VirtualPaper 自行管理，不会注册 Windows `.scr` 屏保，也不使用系统的屏保选择对话框。

## 启动与退出

键盘、鼠标输入会重置空闲计时。等待结束后，Core 检查主显示器是否有壁纸、Windows 通知状态及前台应用排除名单。全屏、演示、忙碌或用户不在场等状态可能阻止启动；命中排除进程后也会重新等待。

屏保运行期间发生输入时，会请求正常退出。启用退出锁定后，停止请求同时触发 Windows 锁定；不希望退出时锁定会话，请关闭该选项。

## 实现结构

| 组件 | 职责 |
| --- | --- |
| Core 的 `ScrControl` | 空闲计时、原始输入事件、启动／停止决策和清理 |
| `VirtualPaper.ScreenSaver.exe` | 独立的全屏 WPF／WebView2 播放及可选叠加效果 |
| 标准输入／输出消息 | 请求关闭及报告壁纸加载完成 |
| Windows 作业对象 | 将播放器进程生命周期关联到 Core |

`StartAsync` 等待进行中的插件更新，在屏保启用时启动指定间隔的 `DispatcherTimer`。原始输入事件处理器重置计时。通过启动前检查后，Core 将主显示器的壁纸路径与运行类型交给播放器；播放器加载共用的 Web 播放页面并报告就绪，退出处理会清理状态并在适当时重新计时。

两个进程不共享进程内存，但这种分离不代表完全没有系统资源消耗，也不保证所有情况下都即时响应。

## 故障排查

- 确认已启用屏保，且主显示器已设置壁纸。
- 检查排除名单、前台应用和全屏／演示状态。
- 包括意外鼠标移动在内的输入，都会重新开始等待。
- 播放失败时查看 Core／播放器日志；如需停止 VirtualPaper 的屏保管理，应完整退出应用后台。

源码：[Core 控制逻辑](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/VirtualPaper/Cores/ScreenSaver/ScrControl.cs) · [屏保播放器](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/VirtualPaper.ScreenSaver/MainWindow.xaml.cs)。
