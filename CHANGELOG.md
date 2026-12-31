# Iris changelog

What changed in each release of Iris for Windows. Installed copies update themselves.

## 0.2.1 (2026-12-31)

### Fixes
- **Automatic updates work again on PCs that hold an expired certificate.** On those, Iris couldn't connect to GitHub and never said so. If your copy is older than this one and hasn't updated by itself, install this version by hand once.
- If updates keep being refused, Iris now tells you, and the tray menu has *Update by hand*.

## 0.2.0 (2026-12-31)

### New
- **Skills.** Import markdown files with instructions, such as how to translate or explain errors, in Settings → Skills. Type `/` in the question box to use one, and it stays on for the conversation. Skills work with every model. They are instructions only: Iris never runs anything in them.

## 0.1.4 (2026-12-22)

### New
- **Several snips in one question.** With Iris open, press your snip hotkey again to add another part of the screen. While an answer is showing, the new snip goes with your follow-up. Snips are numbered, so you can ask about "snip 2". Up to 6 per question.
- The question box says which hotkey adds another snip, and you can drag it out of the way.
- A setting to turn off the blue outline around the snip (Settings → Appearance).

### Changed
- Only closing Iris (Esc or ✕) ends a conversation. *New snip* in the answer window is now *Add snip*, and *New snip* in the tray menu is now *Snip*.
- The Glass theme is gone. If you used it, Iris switches to Dark with the same see-through level. Blur is still its own setting.

## 0.1.3 (2026-12-19)

### Security
- Updates are signed, and Iris checks the signature and the download again before installing.
- Answers can no longer make Iris open files or network locations.
- Iris warns before sending snips to a model server over an unencrypted connection.
