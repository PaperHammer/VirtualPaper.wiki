# Frequently asked questions

[English](FAQ) | [简体中文](FAQ.zh.CN)

## Installation and startup

**Which Windows and .NET versions are required?**

Windows 10 version 2004/build 19041 or newer, including Windows 11, on x64. EXE setup installs missing x64 .NET 10 Desktop and ASP.NET Core 10 runtimes; MSIX includes .NET. WebView2 is also required. See [Installation](Installation).

**The application does not start. What should I report?**

Check the installed channel, runtime prerequisites and WebView2. For the standard EXE installation, logs are under `%LOCALAPPDATA%\VirtualPaper\logs` (Core and UI subfolders); MSIX storage can be package-isolated. Report the application version/channel, Windows version, reproduction steps and relevant logs through [Issues](https://github.com/PaperHammer/VirtualPaper/issues/new?template=bug_report.yml). Review logs before sharing personal paths or other private information.

**Are the Store and EXE editions different?**

They are both free, have the same features, and are updated in sync. Installation/runtime packaging and update delivery differ. Choose the channel you prefer; see [Installation](Installation).

## Library and backups

**Why is the library empty or missing a wallpaper?**

Clear search, type/tag filters and favorites-only filtering. Confirm the storage path exists and that import completed. A failed or unsupported file does not mean the rest of a batch failed. Click reported unsupported paths to locate those files.

**Does VirtualPaper automatically back up everything?**

No. Back up both ordinary and built-in wallpaper libraries, editable project directories and application configuration. Favorites, custom tags and presets also use application-level storage. Changing Storage path migrates the two libraries, not every preference. See [Application settings](Application-Settings).

**Can I use one wallpaper on every monitor?**

Yes: use Duplicate, or Expand to span one wallpaper across the desktop. See [Wallpaper settings](Wallpaper-Settings).

## AI and performance

**Are AI images uploaded?**

Image inference runs locally. Web wallpaper content, updates and dependency installation may still use the network. AI processing does not grant extra rights in source material or results. [AI features](AI-Features).

**Why is there no GPU checkbox, or why did a task use the CPU?**

Enable hardware acceleration in General settings, then restart the main interface. Only supported enhancement stages expose the option; style transfer itself and depth estimation keep CPU-preferred processing. GPU failures can also fall back to CPU. Acceleration primarily changes performance, not the model's artistic quality.

**Can I close after an AI task finishes?**

Save the result to a file or add it to the library first. A temporary result or a dismissed warning is not a saved result. Temporary data can be cleaned on the next launch.

**Will pausing wallpapers remove all performance impact?**

Playback rules can reduce resource use. Actual impact still depends on wallpaper complexity, display count, codecs and hardware; zero impact is not guaranteed.

## Screen saver

**Why has the screen saver not started?**

Enable it, choose a usable desktop/library/group source and a display, and set the waiting time. Only desktop source requires a corresponding desktop wallpaper. Input, fullscreen/presentation activity, app exclusions and session/display availability can postpone it. [Screen saver](Screen-Saver).

## Music and video enhancement

**Why is the spectrum invisible?**

Allow system audio capture, enable the spectrum and play audible system sound. Silence produces no active spectrum. Check intensity, size, position and device status; see [music-reactive effects](Music-Reactive-Effects).

**Why is video Quality Restore slow even at the original size?**

It still enhances frames with a model before returning to the original dimensions. Try Fast processing or a shorter clip. For interpolation without super resolution, select 1× and a higher FPS. Video enhancement is experimental; source material, output dimensions and hardware determine time and quality.
