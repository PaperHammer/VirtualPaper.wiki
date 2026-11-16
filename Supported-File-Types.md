# Supported file types

[English](Supported-File-Types) | [简体中文](Supported-File-Types.zh.CN)

## Wallpaper library

| Content | Extensions |
| --- | --- |
| Still images | `.jpg`, `.jpeg`, `.bmp`, `.png`, `.svg`, `.webp` |
| Animated images | `.gif`, `.apng` |
| Video | `.mp4`, `.webm` |
| Web wallpaper packages | `.zip`, `.rar`, `.7z` containing a supported Web project |

The importer checks file contents as well as extensions. Renaming an unsupported file does not convert it. Video playback also depends on WebView2 and the system's available codecs.

Multi-file and folder imports skip unsupported files and continue with the other inputs. Afterward, the summary reports imported items and problems. Click an unsupported file's path to locate it in Explorer. See [Wallpaper library](Wallpaper-Library).

## Editable projects

| Format | Purpose |
| --- | --- |
| `.vpd` | Layered image project |
| `.vpw` | Web project manifest; keep the project directory and assets together |

Open these in the creation workspace or through **Open with VirtualPaper** in Explorer. They are editable projects, not interchangeable with Web wallpaper import archives.

The image editor exports PNG, BMP, JPEG and JPEG XR. Export a Web project as a wallpaper package for library import; see [Web interactive wallpaper](Web-Interactive-Wallpaper).

## AI inputs and 3D wallpapers

Style transfer and image enhancement accept `.jpg`, `.jpeg`, `.png`, `.bmp` and `.webp`. SVG is supported for wallpaper playback but is not an AI input format.

When available for an image, choose regular or depth-based parallax. Depth-based parallax generates a local depth map using Depth Anything V2 and reuses cached depth data when possible. See [AI features](AI-Features).

Implementation: [file validation and extension mapping](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/VirtualPaper.Common/Utils/Files/FileFilter.cs).
