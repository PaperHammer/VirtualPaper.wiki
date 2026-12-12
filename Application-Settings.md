# Application settings

[English](Application-Settings) | [简体中文](Application-Settings.zh.CN)

## Language and appearance

Choose a language in **Settings → General**. Interface text changes immediately. Supported languages are Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, French, Spanish, Brazilian Portuguese and Russian.

You can also choose the interface theme and backdrop. On a fresh installation, the installer language initializes the app language; upgrades keep your saved choice.

## Animations and hardware acceleration

Both switches are under **Settings → General**. Language selection is below automatic startup.

| Setting | Effect |
| --- | --- |
| Interface animations | Controls supported navigation, card and control animations; takes effect immediately and follows the Windows animation setting |
| Hardware acceleration | Allows supported main-interface features to use the GPU; takes effect the next time the main interface starts |

Hardware acceleration covers supported main-interface WebView2 and drawing work. It does not change the separate wallpaper players or screen saver into the same rendering mode. Hardware acceleration can improve speed or responsiveness; it does not by itself improve model output quality.

Supported enhancement tasks expose a **Use GPU** option only when main-interface hardware acceleration is enabled. Style transfer itself and depth estimation retain their existing CPU-preferred behavior. Enhancement can fall back to the CPU if GPU processing is unavailable. See [AI features](AI-Features).

## Storage and backups

**Storage path** shows the library location. Use its folder action to view it or change the location through the setting; ordinary and built-in libraries move together. [Wallpaper library](Wallpaper-Library) explains migration and built-in updates.

Changing the library path does not move every application preference. Keep the libraries, editable project folders and application configuration backed up separately. The standard EXE data directory is `%LOCALAPPDATA%\VirtualPaper`; MSIX installations can use package-isolated storage.

## Privacy & permissions

The dedicated settings tab shows current states and management actions for location, wallpaper input, foreground-application rules, startup, local AI acknowledgement and system audio. It refreshes when returning to the application. EXE startup registration shows whether an entry exists; Windows Startup apps determines whether that entry is enabled.

Wallpaper input can be off, mouse-only or mouse-and-keyboard, with a separate option for pointer movement outside the desktop. This controls forwarding to interactive wallpapers; screen-saver activity detection stays active while the app runs. Web wallpaper browser permissions remain separate.

System audio is off by default and requires explicit consent. It uses system playback audio, not the microphone, and does not save or upload raw audio. Consent remains enabled across launches until withdrawn here. [Music response and spectrum setup](Music-Reactive-Effects).

## Privacy, AI processing and rights

The application includes offline privacy, AI-processing/rights and copyright notices in all ten interface languages. Read them from the settings/about links; no browser connection is required to read the packaged text. The first AI operation asks for acknowledgement of the AI notice.

Image inference runs locally. Web wallpapers can still access online content, and update checks or missing-runtime installation can use the network. AI processing does not provide additional permission or copyright in the input or result.

[Privacy policy](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/doc/legal/en-US/README.md#privacy-policy) · [AI processing and rights](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/doc/legal/en-US/README.md#ai-processing-and-rights) · [Copyright and licenses](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/doc/legal/en-US/README.md#copyright-and-licenses)
