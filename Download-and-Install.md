# Download & Install

## System requirements

- **Windows:** Windows 10 or Windows 11.
- **Mac:** macOS on Apple Silicon or Intel.
- An internet connection to sign in, to update, and for cloud features. Once you are signed in, your station keeps
  playing if the internet drops.

## Download

Get the latest installer from the **Download** section of the
[Ether website](https://ether-technologies.com), or from the
[latest release](https://github.com/jwjens/ether/releases/latest):

- **Windows:** the file named **Ether-Setup-** *version* **.exe**.
- **Mac:** the file named **Ether-** *version* **.dmg**. For Apple Silicon Macs, the file ending in **-arm64.dmg**.

## Install on Windows

1. Double-click **Ether Setup** *version* **.exe**.
2. The installer asks where to install. Keep the suggested folder or choose your own.
3. Finish the installer. It puts an **Ether** shortcut on the desktop and in the Start menu.

## Install on a Mac

1. Open the Ether **.dmg** file.
2. Drag Ether into your **Applications** folder.
3. Open **Applications** and double-click **Ether**. The Mac version isn't signed by Apple yet, so the first time,
   macOS says it can't check Ether. Click **Done** (or **OK**), not **Move to Trash**.
4. Open **System Settings → Privacy & Security**, scroll down to the line about **Ether**, and click **Open Anyway**.
   Enter your Mac password if asked, then click **Open Anyway** again.
5. Ether opens. From then on it opens normally.

If macOS instead says Ether **is damaged and can't be opened**, open **Terminal** (Applications → Utilities), type
`xattr -dr com.apple.quarantine /Applications/Ether.app`, press Return, and open Ether again.

## Next

Open Ether and sign in: see **[[Getting Started|Getting-Started]]**.

You install Ether once. After that it updates itself: see
**[[Updates & Release Notes|Updates-and-Release-Notes]]**.
