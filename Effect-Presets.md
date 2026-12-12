# Effect presets

[English](Effect-Presets) | [简体中文](Effect-Presets.zh.CN)

Presets save combinations of playback effects for reuse. They do not contain wallpaper media and are separate from [image-editor canvas effects](Image-Effects).

## Apply a preset

1. Open a wallpaper's preview/effects panel.
2. Select a preset compatible with that wallpaper type.
3. Preview the result and save the wallpaper's settings when satisfied.

Changing individual parameters can make the selection appear as a custom combination. A preset does not replace the wallpaper's title, authors or media files.

## Manage presets

Open the preset manager from the library's additional actions. The list is on the left; selecting an entry shows its parameters on the right.

| Action | Result |
| --- | --- |
| Select built-in | Inspect its read-only parameters; scrolling and parameter summaries remain available |
| New | Start an unsaved preset from defaults |
| New from selected | Copy the selected preset into a new, editable draft |
| New from wallpaper | Choose a library wallpaper and capture its current effects |
| Save | Save the named custom preset |
| Delete | Remove a custom preset after confirmation |

The wallpaper chooser shows thumbnails and names, with name/author search and a favorites filter. New drafts are not selected saved entries. The right-aligned Unsaved marker reflects differences from the saved values and disappears when all edits are reverted. Use Save to retain changes; closing with unsaved edits asks for confirmation. Built-in entries cannot be overwritten or deleted.

**Wallpaper type / Applies to** describes compatibility, not an immediate apply command. Common presets work across supported types; type-specific presets include the corresponding settings, such as scaling and parallax. A preset saved in the manager is applied separately from the wallpaper's effects panel.

Custom presets are stored locally in `effect_presets.json` under the application data directory, independently of wallpaper folders. Include this configuration in backups. [Storage implementation](https://github.com/PaperHammer/VirtualPaper/blob/07d4e1519fb9f4c03e0292286876f29d4c4d0875/src/VirtualPaper.Common/Runtime/PlayerWeb/EffectPresetStore.cs).
