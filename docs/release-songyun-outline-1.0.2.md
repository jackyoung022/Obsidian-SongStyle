Songyun Outline 1.0.2 improves active-heading tracking in editing views so the outline highlights the heading your cursor is actually working under.

- **Cursor-based focus in Editing view (Live Preview & Source mode)**: Tracks `editor.getCursor("head").line` via `selectionchange`, `pointerup`, `click`, `keyup`, and `editor-change`, keeping the active paper tab synced with the section under your cursor even when scrolling or navigating with keyboard/mouse.
- **Scroll-top focus preserved in Reading view**: Continues using the top visible scroll position when reading notes.
- **Quieter TOC updates**: Skips redundant DOM updates and outline auto-scrolling when the active heading has not changed.

## Install

Download `Songyun-Outline-v1.0.2.zip`, replace the existing `songyun-outline/` plugin folder, then reload community plugins.
