# Screen saver

[English](Screen-Saver) | [简体中文](Screen-Saver.zh.CN)

## Set up

1. Apply a wallpaper to the primary monitor and keep the VirtualPaper Core/tray process running.
2. Open Screen saver settings, enable it and choose the waiting time.
3. Choose the available overlay effect, such as bubbles, if desired.
4. Decide whether dismissing it should lock Windows.

The main-interface hardware-acceleration switch does not control this separate screen-saver process. This feature is managed by VirtualPaper; it does not register a Windows `.scr` screen saver or use the Windows screen-saver selection dialog.

## Activation and dismissal

Keyboard and mouse input reset the idle timer. At the end of the waiting time, Core requires a primary-monitor wallpaper and checks Windows notification state and the foreground-application exclusion list. Fullscreen, presentation, busy or not-present states can prevent activation; a matching excluded process restarts the wait.

Input while the screen saver is running requests its normal exit. When lock-on-dismissal is enabled, that stop request also calls Windows locking. Leave the option disabled if you do not want dismissal to lock the session.

## How it is organized

| Component | Responsibility |
| --- | --- |
| Core `ScrControl` | Idle timer, raw-input events, launch/stop decisions and cleanup |
| `VirtualPaper.ScreenSaver.exe` | Independent fullscreen WPF/WebView2 playback and optional overlay |
| Standard input/output messages | Request closure and report wallpaper load completion |
| Windows Job Object | Tie the player's process lifetime to Core |

`StartAsync` waits for pending plugin updates and starts the configured `DispatcherTimer` when enabled. Raw-input event handlers reset the timer. After pre-launch checks pass, Core launches the player using the primary wallpaper and runtime type. The player loads the shared Web player page and reports readiness; exit handling clears process state and restarts timing when appropriate.

The two processes do not share process memory. This separation does not guarantee zero system-resource impact or instant response under all conditions.

## Troubleshooting

- Confirm the feature is enabled and the primary monitor has a wallpaper.
- Check the exclusion list and foreground/fullscreen/presentation state.
- Input, including unintended pointer movement, restarts the waiting time.
- Check Core/player logs if playback fails. Stop VirtualPaper completely if you want its screen-saver management to stop as well.

Source: [Core control](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/VirtualPaper/Cores/ScreenSaver/ScrControl.cs) · [screen-saver player](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/VirtualPaper.ScreenSaver/MainWindow.xaml.cs).
