# Web 交互型壁纸

[English](Web-Interactive-Wallpaper) | [简体中文](Web-Interactive-Wallpaper.zh.CN)

## 新建与编辑工程

在创作工作区新建 Web 工程，内置模板提供可交互的流光示例与基础目录结构。可在代码编辑器中修改 HTML、CSS、JavaScript，通过文件树整理素材，并查看实时预览；Markdown 和图片提供对应的预览视图。

保存 **`.vpw`** 时，应一并保留整个工程目录。`.vpw` 是记录文件及其角色的版本化清单，并不是包含全部素材的压缩包。

工程级“另存为”会把项目复制到源目录之外的空目录中，包括编辑器中尚未保存的文本，然后切换到副本。需要同时保留两版时请保留原工程。文件树里的“另存为”仅针对单个文件。

## 导出与导入壁纸

从工程导出壁纸包，再通过壁纸库导入，支持 `.zip`、`.rar`、`.7z`。手工制作时，压缩包根目录应包含 `project.json`、它引用的 HTML 入口和素材：

```text
my-wallpaper.zip
├── project.json
├── index.html
├── preview.jpg
└── assets/
```

```json
{
  "title": "我的壁纸",
  "description": "可交互的风景。",
  "authors": "作者名称",
  "tags": "web;交互;风景",
  "file": "index.html",
  "preview": "preview.jpg"
}
```

`file` 和 `preview` 使用相对工程路径，引用的入口文件必须存在。该元数据格式中的作者、标签列表用分号分隔。分发素材前请确认已获得相应使用许可。

## 交互、效果与联网

壁纸在 WebView2 中通过 VirtualPaper 播放器壳加载。光标到达内嵌页面时，可使用普通网页指针事件进行交互；可参考内置模板的实际鼠标交互写法。播放器壳管理其支持的播放、缩放和通用效果，但不代表任意浏览器应用作为壁纸时都完全等价。

离线壁纸应优先使用相对路径引用本地素材。网页仍可发起网络请求，本地工程不代表自动离线或可信，请仅导入可信来源的包。相关说明见[隐私政策](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/legal/zh-CN/README.md#privacy-policy)。

在资源管理器中打开 `.vpw` 时，会在必要时启动 Core 并在编辑器中打开工程；已打开的工程会切换到原标签页。

开发参考：[WebBackdrop 说明](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/webbackdrop.md) · [内置模板](https://github.com/PaperHammer/VirtualPaper/tree/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/WebBackdrop/Assets/templates/v1)。
