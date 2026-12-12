# Screen saver

[English](Screen-Saver) | [简体中文](Screen-Saver.zh.CN)

## Select a source and displays

Keep the VirtualPaper Core/tray process running, then open Screen saver settings. Choose **desktop wallpaper**, **library wallpaper** or a **slideshow group** as the source. A library or group source does not require a wallpaper already running on the primary monitor. Select all displays or a particular display, then set the idle waiting time and enable the feature.

The screen saver is managed by VirtualPaper, not registered as a Windows `.scr` entry. The main-interface rendering switch does not turn this independent process into the same rendering mode.

## Preview and extra information

**Preview** starts the selected setup without waiting for idle time. Only one screen-saver session is active at once; preview and normal activation share its lifecycle. Preview exit does not lock Windows.

Use the shared wallpaper effects and, where enabled, [music response/spectrum](Music-Reactive-Effects). A group source advances through enabled group members. Saved wallpaper runtime settings are reused where applicable.

Extra information includes clock, date and wallpaper title. Clock/date and title have separate positions. Choose common time/date formats, text size and opacity, and optionally let the text float on screen. Preview your choice before leaving the settings page.

## Activation and dismissal

Mouse and keyboard activity update the idle baseline. Small pointer jitter is filtered while slow movement can still accumulate into activity. Detection remains active while the app runs even if wallpaper input forwarding is off or mouse-only.

Fullscreen/presentation activity and foreground apps on the exclusion list can suppress normal activation. Screen off, suspension, lock and unavailable session states stop or prevent screen-saver playback. After availability returns, normal idle waiting resumes; this is not a request to lock the session again.

Input dismisses a running screen saver. **Lock on dismissal** applies to normal playback; leave it off if you do not want that input exit to lock Windows. Preview and environment-driven stops do not lock the session.

## Troubleshooting

- Check the selected source, enabled group members and available display.
- For desktop source, apply a usable desktop wallpaper; library/group sources are independent alternatives.
- Check idle duration, app exclusions, fullscreen state and session/display availability.
- If playback fails, review Core/player logs. Fully exit Core to stop its screen-saver management.

The separate player is attached to Core's lifetime job and is released on exit. Process isolation does not guarantee zero resource use or instantaneous cancellation.
