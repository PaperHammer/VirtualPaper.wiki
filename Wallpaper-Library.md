# Wallpaper library

[English](Wallpaper-Library) | [简体中文](Wallpaper-Library.zh.CN)

## Add and find wallpapers

Use **Add wallpaper** to select supported files. Multi-file selection and folder import can add several items in one operation. Import reports successes, unsupported files and other failures together; an unsupported file does not stop the remaining files. File paths in the unsupported-file list open the corresponding location in Explorer.

The library includes imported and built-in wallpapers. Cards show the content type, title and description. Hover a card to reveal its actions, including favorites and editing information. Open details for full metadata and the wallpaper ID.

Search titles, descriptions, authors and original/personal tags across the full library. Use **Filters** to combine wallpaper type, favorites and matching tags; results load incrementally as you scroll. The tag field suggests existing tags as you type. Use sorting to change the order. If expected items are hidden, clear the search and filters first.

## Edit information

Choose **Edit info** from a card action or context menu to edit the title, description, authors and your tags. Type an author or tag and press **Enter** to add it; use its × control to remove it, then save. Favorites are managed separately from metadata editing. Personal tags are separate from the original tags, with batch add/remove/replace actions. Saving metadata or personal tags updates already-open previews and details. Tags wrap fully; authors appear below them with a label and semicolon-separated names.

## Preview and fit an image

Preview a wallpaper before applying it, then adjust its effects and display arrangement. **Fit to screen** can select an image from the library using thumbnails and names, or open a file from your computer. Optional enhancement is described in [AI features](AI-Features).

## Windows pictures and slideshow groups

The first library visit imports still pictures from the current Windows directory's `Web/Wallpaper` and `Web/touchkeyboard` using the normal progress/cancel flow. `Web/Wallpaper/Spotlight` and its descendants are excluded. This is attempted only once per user configuration: cancellation, failure, deleting imported items, and upgrades do not trigger it again. These Windows directories are not watched in the background; manual imports remain available.

The included wallpaper collection also supplies a default [slideshow group](Wallpaper-Slideshow). Add or edit groups in their manager, then choose the playback target through Screen controls. Groups do not bind to a particular monitor or arrangement.

## Built-in wallpapers and storage

Installation and updates add prepared built-in wallpapers to a separate library directory. Existing item directories are left intact, including modified metadata and files you deleted inside them. An entirely missing built-in item directory can be added again by a later installation or update.

Use **Settings → General → Storage path** to relocate the libraries. This one setting moves both the ordinary and built-in wallpaper directories. The application copies data before switching locations and cleaning up source data that is safe to remove. If migration reports a problem, keep the original data and follow the message rather than deleting folders manually.

Back up both libraries and application configuration; favorites, personal tags, effect presets and slideshow groups also use application-level configuration files. See [Application settings](Application-Settings) and [FAQ](FAQ).
