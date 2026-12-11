> Project: [GXGLoveYoimiya/Auto-SIM-PIN](https://github.com/GXGLoveYoimiya/Auto-SIM-PIN)

## Why I Made This

Once a PIN is set on a SIM card, every reboot requires entering the SIM PIN first and then the lock screen password—three times with dual SIMs. A PIN prevents someone from pulling the card out and using it directly, but entering two sets of passwords at boot is a hassle.

Auto SIM PIN lets the phone handle this on its own: at boot you only enter your lock screen password, and after unlocking, the background service automatically unlocks the SIM card with your saved PIN, restoring signal within seconds.

## What It Does

- **No more SIM PIN screen at boot** — you only need to enter your lock screen password.
- **Auto-verify PIN after unlock**, handling SIM swaps and hot-swapping automatically as well.
- **Remembers PINs per card**: Stored separately by each SIM card's ICCID, so swapping cards won't use the wrong PIN.
- **Won't lock out your card**: Each card is tried automatically at most once per insertion; if it fails, it stops and waits until you save a new PIN.
- **Manual PUK entry**: Notifies you if a card becomes PUK-locked, and lets you enter the PUK and a new PIN in the app.
- Separate toggles for "Skip SIM PIN screen at boot" and "Background auto-verify"; the UI supports 11 languages.

## How It Works

HyperOS's lock screen has a hidden setting `sim_lock_enable`; when set to `1`, the SIM PIN screen is not shown at boot. Installing the module turns it on.

After boot, the module starts a background process as root that checks SIM card and lock screen states every 3 seconds. When it finds a card waiting for a PIN and the phone is unlocked, it reads the saved PIN for that card and submits it for verification through the system telephony service.

PINs are stored in the app's credential-encrypted storage, so the background process cannot read them until the first unlock after boot. This is by design: the SIM card stays locked until the phone is unlocked.

## Notes

- Requires Root; so far it has only been tested on a Xiaomi 15 Pro (xiaomi.eu HyperOS 3.0, SukiSU Ultra).
- "Skip boot screen" only works on Xiaomi systems; on other systems auto-verification works in principle, though boot will still ask for the SIM PIN first.
- There is no signal from boot until your first unlock (emergency calls still work).
- PINs are stored in plaintext in the app's private directory, so any program with root access on the phone can read them.
- Make sure you know your SIM card's PUK code.

For full limitations, risks, and recovery steps, see the project's [README](https://github.com/GXGLoveYoimiya/Auto-SIM-PIN).

## Download

Download the zip from [Releases](https://github.com/GXGLoveYoimiya/Auto-SIM-PIN/releases), flash it in your root manager, reboot, then open the app to save the PIN for each card.
