# Web interactive wallpapers

[English](Web-Interactive-Wallpaper) | [简体中文](Web-Interactive-Wallpaper.zh.CN)

## Create and edit a project

Create a Web project in the creation workspace. The built-in template supplies an interactive flowing-light example and the project structure. Edit HTML, CSS and JavaScript in the code editor, organize assets in the file tree and use live preview. Markdown and images have their own preview views.

Save the **`.vpw`** project with its entire directory. A `.vpw` file is a versioned manifest listing the project's files and their roles; it is not an archive containing every asset.

**Save As** creates a copy in an empty directory outside the source project, includes unsaved editor text and switches the workspace to that copy. Keep the source project if you want both versions. File-tree Save As applies to an individual file instead of copying the whole project.

## Export and import a wallpaper

Export the project as a wallpaper package, then import it through the library. Supported archives are `.zip`, `.rar` and `.7z`. For a manually prepared package, put `project.json`, the referenced HTML entry and assets at the archive root:

```text
my-wallpaper.zip
├── project.json
├── index.html
├── preview.jpg
└── assets/
```

```json
{
  "title": "My wallpaper",
  "description": "An interactive landscape.",
  "authors": "Your name",
  "tags": "web;interactive;landscape",
  "file": "index.html",
  "preview": "preview.jpg"
}
```

Use project-relative paths for `file` and `preview`. The referenced entry must exist. Author and tag lists use semicolons in this metadata format. Include files with the rights needed for distribution.

## Interaction, effects and network use

The wallpaper runs in WebView2 inside VirtualPaper's player shell. Ordinary page pointer events can be used for interaction while the pointer reaches the embedded page. The built-in template is the reference for working mouse interaction. The player shell manages its supported playback controls, scaling and shared effects; this is not a promise that any browser-only application will behave identically as a wallpaper.

Prefer relative local assets for offline wallpapers. Web pages can still make network requests; a local project is not automatically offline or trusted. Only import packages you trust. See [privacy information](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/legal/en-US/README.md#privacy-policy).

Opening `.vpw` through Explorer starts Core when needed and opens the project in the editor. If already open, its existing tab is activated.

Developer references: [WebBackdrop guide](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/webbackdrop.md) · [built-in template](https://github.com/PaperHammer/VirtualPaper/tree/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/WebBackdrop/Assets/templates/v1).
