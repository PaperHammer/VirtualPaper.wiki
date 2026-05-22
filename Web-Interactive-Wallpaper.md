VirtualPaper supports interactive web wallpapers packaged as `.zip`, `.rar`, or `.7z` archives.

---

## Package Structure

The archive must contain a `project.json` at its root, plus an HTML entry file and any assets:

```
my-wallpaper.zip
├── project.json        ← required, VP manifest
├── index.html          ← HTML entry (path set in project.json)
├── preview.jpg         ← thumbnail shown in the library (path set in project.json)
├── style.css
├── main.js
└── assets/
    └── ...
```

### `project.json`

This file is **required**. Import will fail if it is missing or if the entry file it references does not exist.

```json
{
  "title":       "My Wallpaper",
  "description": "A short description.",
  "authors":     "Your Name",
  "tags":        "nature;abstract;dark",
  "file":        "index.html",
  "preview":     "preview.jpg"
}
```

| Field | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `title` | No | filename | Displayed in the wallpaper library. |
| `description` | No | `""` | Shown in the detail panel. |
| `authors` | No | `""` | Author name(s). |
| `tags` | No | `""` | Semicolon-separated tags used for filtering. |
| `file` | **Yes** | `index.html` | Relative path to the HTML entry file. |
| `preview` | No | `preview.jpg` | Relative path to the thumbnail image. If missing, the library shows a placeholder. |

---

## How the Player Renders Your Page

After the archive is extracted, `VirtualPaper.PlayerWeb.exe` loads `default.html` — a built-in player shell that includes `base.js` and `run.js`. Your page is embedded inside an `<iframe>` inside this shell:

```
WebView2
└── default.html  (built-in player shell)
    ├── base.js   (effect filters, time perception, mouseOut dispatcher)
    └── run.js    (resourceLoad, play, parallax, playback/audio control)
        └── <iframe src="https://wallpaper.localhost/<wpId>/index.html">
                └── your index.html
```

The shell handles all communication with the host process. **You do not need to implement any JS callbacks in your page.** Mouse events, playback control, effect filters, and time perception are all managed by the built-in shell.

Your `index.html` is a plain web page — write it as you would any standalone web application.

---

## Mouse Interaction

Only **cursor presence** is available to your page via standard DOM events:

- The built-in `base.js` dispatches a native `mouseleave` event to `document` when the cursor leaves the wallpaper area.
- Your page can listen to `document.addEventListener('mouseleave', ...)` and `document.addEventListener('mousemove', ...)` normally — the iframe receives real pointer events while the cursor is over it.

Cursor **coordinates and click forwarding from outside the iframe are not supported**. The cursor must be physically over your iframe for pointer events to reach it.

---

## WebView2 Environment

| Setting | Value |
| ------- | ----- |
| Virtual host | `https://wallpaper.localhost/<wpId>/` — your entire extracted directory is accessible under this origin |
| Web security | Disabled (`--disable-web-security`) — cross-origin local file access is allowed |
| User data folder | `%Temp%\VirtualPaper\WebView2\` (isolated, no shared browser state) |
| Context menu | Disabled in production builds |
| Downloads | Cancelled automatically |
| New windows / popups | Blocked |

All assets referenced by relative paths in your HTML resolve against the virtual host URL, so standard `<script src="...">`, `<link href="...">`, and `fetch(...)` calls work as expected.

---

## Notes

- External network requests are not blocked at the player level, but wallpapers should be self-contained for offline use.
- A crash inside the iframe (your page) does not affect the main VirtualPaper service.
- The `tags` field in `project.json` uses **semicolons** as separators (e.g. `"nature;abstract"`).
