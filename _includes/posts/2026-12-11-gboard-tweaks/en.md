> Project: [GXGLoveYoimiya/GboardTweaks](https://github.com/GXGLoveYoimiya/GboardTweaks)

## Why I Made This

Gboard is my go-to keyboard, though a few small quirks always bothered me: candidates jumping around when uppercase English letters are mixed into Pinyin, clipboard items expiring after just an hour, and not being able to change the accent color of custom image themes. Gboard Tweaks is an LSPosed module that fixes these one by one.

Every feature has its own toggle, all off by default so you can turn on only what you need.

## Features

### Pinyin (Simplified & Traditional)

- **Only show raw input when uppercase**: When your input contains uppercase letters, the candidate bar only shows what you typed without English suggestions.
- **Commit raw text on punctuation or Enter**, without spaces; you can also keep typing digits (e.g., ABC123).
- **Time and date**: Type shijian / riqi to show the current time or today's date in the candidate bar.
- **Turn 「。」 into 「.」 after digits**, making decimals easier to type.
- **Calculate expressions directly**: Type `12*3.5+8=` to show the calculated result in the candidate bar.

### Japanese

- Half-width letters and digits by default.
- Show flick characters for each direction on the 12-key layout.

### Clipboard

- Set your own retention time and maximum saved items (Gboard normally keeps items for 1 hour and shows 5 items).
- Tapping an item to paste moves it to the top the next time you open the clipboard.

### Theme

- Accent color for custom image themes: follow Gboard, follow system, extract from the image, or set a custom color, with Light, Medium, and Dark tones.

### Other

- **Self-check**: After a Gboard update, check here first to see whether each feature still works.
- UI supports 简体中文, 繁體中文, 日本語, and English.

## Requirements

- Android 12 or higher, rooted, with LSPosed installed
- Gboard (tested on 18.6.8)

## Download

Download the APK from [Releases](https://github.com/GXGLoveYoimiya/GboardTweaks/releases), enable it in LSPosed (the Gboard scope is selected automatically), turn on the features you need, and tap "Restart Gboard".

The module has no network access and collects no data.
