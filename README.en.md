# QR Link Opener

English | [繁體中文](README.md)

A small Windows tool: press `Ctrl + Shift + Q`, drag a box around a QR code on your screen, then open the link or copy its content.

## Download

Go to the [**download page**](https://github.com/ek56842/qr-link-opener/releases/latest) and pick one:

| | Installer | Portable |
|---|---|---|
| File | `QR-Link-Opener-Setup.exe` | `QR-Link-Opener-Portable.exe` |
| Best for | **Most people. Choose this if unsure** | Anyone who prefers not to install, or uses a USB drive |
| Getting started | Run setup, then open it from the Start menu | Put it in a permanent folder and double-click it |
| Shortcuts | Start menu, optional desktop | None |
| Removing it | Windows Settings > Apps; also clears settings and history | Turn off "Start with Windows" in Settings, quit, then delete the file. Settings and history are in `%APPDATA%\QRLinkOpener` |
| Features, speed, updates | Same | Same |

Works on Windows 11 and on Windows 10 from the May 2019 update (1903).

**Have an older version?** Just install or open the new one. It closes and replaces the old version. Windows asks for permission once when removing an installed 1.x. Delete old portable files yourself if they were renamed or never run.

### "Windows protected your PC"

This app has no paid publisher certificate, so Windows may show this blue screen. If the file came from the download page above, click **More info**, then **Run anyway**. Some work or school computers may not allow it.

## How to use

1. Press `Ctrl + Shift + Q`, or click the QR icon at the bottom right.
2. Drag a box around the QR code. Press `Esc` or right-click to cancel.
3. Check the content, then press `Enter` to open the link or `Ctrl + C` to copy.

If the box contains several QR codes, you can choose one. Right-click the icon for scan history and settings, including the shortcut, starting with Windows, and language.

## Privacy and safety

- Your screen and QR codes are processed only on your computer and never uploaded.
- Links open only after you press **Open link**, and the site name is clearly shown.
- The latest 100 scans are kept encrypted on your computer. You can clear or turn off history at any time.
- The app contacts GitHub only to look for new versions. You can turn this off in Settings.

## License

Free for anyone to download and use. Modifying, selling or redistributing it is not allowed; see the [license](LICENSE).

Uses [ZXing.Net](THIRD-PARTY-NOTICES.txt) to read QR codes.
