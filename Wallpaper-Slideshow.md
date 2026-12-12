# Wallpaper slideshows

[English](Wallpaper-Slideshow) | [简体中文](Wallpaper-Slideshow.zh.CN)

## Manage groups

Open the slideshow group manager from the library's additional actions. Choose a group on the left to see only its members on the right. The included **Built-in wallpapers** group uses the bundled collection.

1. Create or select a group and give it a name.
2. Select **Add** to open the library picker. Search or filter favorites, select several wallpapers, then add them together.
3. Use each member's on/off switch to include or skip it without changing the saved order. Remove an item when it should leave the group entirely; its library file remains available.
4. Select **Save** to keep the changes. Reverting all changes clears **Unsaved**; closing with edits asks for confirmation.

A group stores wallpapers and enabled members. It does not bind itself to a monitor or layout. Using one wallpaper type in a group is recommended for smoother switching, but mixing types is allowed.

## Start and control playback

Open **Screen controls**, select a display and choose the wallpaper arrangement. Select a group in the slideshow controls and set the interval using seconds, minutes or hours. Start playback, then use previous/next, random playback, pause/resume or stop.

- Pause holds slideshow timing; manual previous/next remains available. Resume starts a full new interval.
- Stop keeps the current wallpaper as ordinary playback.
- Applying a different wallpaper replaces the slideshow on the affected target. Duplicate and Expand are shared layouts, so their controls affect the shared target.
- Fullscreen, battery and other playback rules can pause the slideshow timer. Manual slideshow pause and policy-driven pause are separate.

## Changes, recovery and failures

Group edits can be saved during playback. The next selection uses the latest enabled members; disabling or removing the currently displayed item does not immediately replace it. Random playback avoids adjacent repeats when another usable member exists and reduces recent repeats where group size permits.

Missing or failed members are skipped within a bounded selection attempt. If no usable member can be applied, playback pauses and reports an error. Correct the group or missing files before trying again.

The group, last wallpaper, interval, random setting and manual pause state are saved for startup recovery. The old countdown and navigation history are not restored. Display/layout recovery remains controlled by the wallpaper arrangement; groups themselves stay independent of it.

Back up `wallpaper_loops.json` together with both wallpaper libraries. Deleting a bundled default group does not recreate it on every startup; see [library storage](Wallpaper-Library).
