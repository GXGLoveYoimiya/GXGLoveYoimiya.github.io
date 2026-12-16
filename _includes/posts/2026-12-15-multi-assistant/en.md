> Project: [GXGLoveYoimiya/MultiAssistant](https://github.com/GXGLoveYoimiya/MultiAssistant)

## Why I Made This

Android allows only one default voice assistant at a time. Once I set another app as the default, the Google app stopped listening for Hey Google, and on my phone Hey Google also stops when the screen is off. On top of that, I use xiaomi.eu, and global HyperOS doesn't support Super XiaoAi: installation, voice wake-up, screen recognition and circle select all fail. Multi Assistant is an LSPosed module that lets these voice assistants work at the same time.

Every feature has its own toggle and is off by default; turn on only what you need.

## Features

### General

- **Always enable Hey Google**: Keep Hey Google working when another app is the default voice assistant. Takes effect after reboot.
- **Hey Google with screen off**: Some phones don't support official Google voice wake-up and stop Hey Google when the screen is off. Enable to wake it with the screen off. Takes effect after restarting the Google app.

### HyperOS

- **Fix Super XiaoAi**: Fixes the signature conflict that blocks installing Super XiaoAi on global ROMs, as well as broken wake-up, screen recognition and circle select. Takes effect after reboot.
- **Coexist with Hey Google**: On some Xiaomi phones, turning on Hey Google breaks Super XiaoAi voice wake-up. Enable to use both together. Requires the companion KernelSU/Magisk module; takes effect after reboot.

### Other

- Home shows the module status, the default voice assistant and the versions of related apps; the button in the top-right corner restarts the Google app. The interface is available in 11 languages, and you can check for updates manually on the Settings page.

## Requirements

- Android 12 or later, rooted, with LSPosed
- The Google app (tested on 17.82)
- For the HyperOS features: Super XiaoAi and Super XiaoAi voice wake-up, installed yourself (tested on Super XiaoAi 7.13.40). "Coexist with Hey Google" also needs KernelSU or Magisk and only works on phones with Qualcomm chips.

## Download

Download the APK from [Releases](https://github.com/GXGLoveYoimiya/MultiAssistant/releases) and enable it in LSPosed (the scope is checked automatically). For "Coexist with Hey Google", also download the companion module and install it in KernelSU or Magisk. Turn on the features you need, then reboot the phone or restart the Google app as each switch describes.

After boot, the Google app sometimes doesn't start listening on its own, so the module restarts its voice process automatically; wake-up may take a minute or two to become available.

No data is collected; the module contacts GitHub only when you tap "Check for updates" on the Settings page.
