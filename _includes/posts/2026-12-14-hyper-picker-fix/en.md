> Project: [GXGLoveYoimiya/HyperPickerFix](https://github.com/GXGLoveYoimiya/HyperPickerFix)

## Why I Made This

On my phone (xiaomi.eu with the global Xiaomi Gallery), apps that ask for photos open the system "Secure access" photo picker. It shows only a few system albums and none of the albums I created, so finding a picture takes a lot of scrolling. Hyper Picker Fix is an LSPosed module that hands all of these cases over to the full Xiaomi Gallery picker.

Every feature has its own toggle and is off by default; turn on only what you need.

## Features

### Photo picking

- **Pick photos with Xiaomi Gallery**: When an app asks for photos or videos, open the full Xiaomi Gallery picker with all your albums. Multiple selection and selection limits still apply.
- **Show camera in the picker**: The first tile in the picker is the camera, so you can take a photo and use it right away (when picking a single image).

### Permission requests

- **Pick allowed photos with Xiaomi Gallery**: When you choose to allow an app access to only some photos, pick them in Xiaomi Gallery. Photos can only be added here, not removed.

### Chooser

- **Add Gallery to the chooser**: When a web page or app uploads a file, the "Camera / Camcorder / Photos & videos" chooser gets a "Gallery" option.

### Other

- The interface is available in 11 languages, and you can check for updates manually on the Settings page.

## Requirements

- HyperOS, rooted, with LSPosed
- Xiaomi Gallery (tested on 4.3.1.18-global)

## Download

Download the APK from [Releases](https://github.com/GXGLoveYoimiya/HyperPickerFix/releases) and enable it in LSPosed (the three scope entries are checked automatically). Turn on the features you need, then tap the button in the top-right corner of Home to restart the scope.

No data is collected; the module contacts GitHub only when you tap "Check for updates" on the Settings page.
