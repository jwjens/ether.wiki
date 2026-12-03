# Updates & Release Notes

## How Ether updates itself

Ether checks for a new version about 10 seconds after it starts, and every 30 minutes while it runs. Those checks
are silent unless there is an update.

1. When there is a new version, a card appears at the bottom-right: **Ether** *(version)* **is ready**.
2. Press **Update Now**. The card shows **Downloading update…** and its progress.
3. When it says **Update downloaded**, press **Restart & Update**.
4. **Then close Ether completely and open it again.** The audio engine runs separately from the window and does not
   restart with an update. To close completely, use **File → Quit Ether**, or close the window and choose
   **Stop & Quit Ether**.

**Later** hides the card for now. A downloaded update also installs the next time Ether quits.

If the audio engine is still the old version, a yellow bar across the top says so. It stays until you fully close
and reopen Ether.

## Check for an update yourself

Choose **Help → Check for Updates**. Ether always answers:

- **An update is ready:** the update card appears at the bottom-right.
- **You are up to date:** *"Ether (version) is up to date."*
- **Ether could not check** (for example, no internet): *"Couldn't check for updates:"* and the reason.

## What's in an update

Press **Details** on the update card to see what was added and fixed. If you are skipping versions, it lists every
version between yours and the new one, newest first.

To see the notes for the version you are running, open **Help → About Ether → What's New**.

## All releases

Every release, with its notes and installers, is on the
**[Releases page](https://github.com/jwjens/ether/releases)**. The current release is
**[4.6.77](https://github.com/jwjens/ether/releases/latest)**.
