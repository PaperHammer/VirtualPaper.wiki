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

## Video enhancement inputs

Experimental video enhancement accepts `.mp4`, `.m4v`, `.mov`, `.mkv`, `.avi`, `.wmv`, `.asf`, `.3gp` and `.3g2`. Outputs keep the source container and original extra tracks within supported codec/container limits. WebM remains a wallpaper playback format, but is not accepted by video enhancement. Enhancement accepts supported 8-bit SDR material; HDR/high-bit-depth inputs are rejected.

Some enhanced outputs cannot be imported into the library even though they can be saved and played in their associated player. See [AI features](AI-Features) for size/FPS options and the distinction between Preview and Compare.

## AI inputs and 3D wallpapers

Style transfer and image enhancement accept `.jpg`, `.jpeg`, `.png`, `.bmp` and `.webp`. SVG is supported for wallpaper playback but is not an AI input format.

When available for an image, choose regular or depth-based parallax. Depth-based parallax generates a local depth map using Depth Anything V2 and reuses cached depth data when possible. See [AI features](AI-Features).

Implementation: [file validation and extension mapping](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/src/VirtualPaper.Common/Utils/Files/FileFilter.cs).
