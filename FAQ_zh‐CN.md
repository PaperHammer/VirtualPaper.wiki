# 常见问题

## 基本

**Q：系统要求是什么？**  
Windows 10（build 19041）及以上，安装 .NET 8.0。

**Q：VirtualPaper 会影响系统性能吗？**  
全屏应用处于前台时，VirtualPaper 会自动暂停壁纸播放，因此不会影响游戏和视频性能。

**Q：壁纸会有备份吗？**  
壁纸文件及其效果配置存储在 **设置 → 壁纸目录** 所配置的文件夹下。备份该文件夹即可保留你的壁纸库。

---

## 壁纸

**Q：壁纸不显示，该检查什么？**
- 确认文件格式在[支持列表](Supported-File-Types)中。
- 检查文件路径是否包含不支持的字符。
- 尝试从壁纸库重新应用壁纸。

**Q：能否在所有显示器上使用同一张壁纸？**  
可以——在壁纸设置中将排列模式设为 **Duplicate（复制）**。

**Q：如何制作 Web 交互型壁纸？**  
详见 [Web 交互型壁纸](Web-Interactive-Wallpaper)中有关包结构的要求。

---

## AI 功能

**Q：AI 处理需要网络连接吗？**  
不需要。所有 AI 模型均在本地运行。

---

## 故障排除

**Q：VirtualPaper 启动时崩溃。**
1. 确认已安装 .NET 8.0。
2. 检查 `%AppData%\VirtualPaper\logs\` 下的日志文件以获取详细信息。
3. [提交 Bug 报告](https://github.com/PaperHammer/VirtualPaper/issues/new?template=bug_report.yml)并附上日志。

**Q：屏保未激活。**
- 确认设置中 **IsScreenSaverOn** 已启用。
- 检查前台是否正在运行白名单内的进程。
