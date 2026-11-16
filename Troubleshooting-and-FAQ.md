# Troubleshooting & FAQ

## Signing in

**"Email or password is incorrect."**
Check your email and password and try again. If you forgot it, press **Forgot password?** under the **Sign in**
button.

**"Couldn't reach the server to load your stations."**
Check your internet connection and try again.

**"This account's devices are full."**
Free up a device, then sign in again.

**Setup stopped with "Setup didn't finish."**
Press **Retry**.

## Updates

**A yellow bar says the audio engine is running an older build.**
The update installed, but the audio engine has not restarted. Choose **File → Quit Ether** (or close the window and
choose **Stop & Quit Ether**), then open Ether again.

**Help → Check for Updates says "Couldn't check for updates".**
Ether shows the reason. Most often there is no internet connection. Ether checks again on its own every 30 minutes.

## Streaming

**The stream shows ERROR.**
Ether shows the server's own reason. For example, *"The server refused the stream (403)"* means another computer may
be sending to the same mount, or the password is wrong. Ether tries again every 30 seconds until you press **Stop**.

**My server uses a port other than 8000.**
Write the port after the server address in Stream Manager, for example `yourserver.example:8080`. With no port
written, Ether uses 8000.

**The listener count says "unknown".**
Ether reads the count from your Icecast server's status page. If the server does not answer, or its status page is
off, Ether shows **unknown** and the reason. It never guesses.

## Playing music

**I pressed AUTO and nothing started.**
Nothing is scheduled for the next two hours. Ether may offer to fill the queue from your rotation; otherwise the
button stays on **MANUAL** and the Program Log opens under the board. Press **Fill Day** to build the day, then press
AUTO again.

**I turned AUTO off and the music stopped after the song.**
That is MANUAL: the song on air finishes, then nothing advances on its own. Load and start decks yourself, or turn
AUTO back on.

## Keeping on air

**I closed the window. Is my station still playing?**
If you chose **Keep Playing in Tray**, yes. Ether is in the system tray; click its icon to bring the window back. If
you chose **Stop & Quit Ether**, everything stopped.

**What happens if my internet drops?**
Your station keeps playing. The schedule, queue and cart wall live on your computer. Cloud sync and remote
features pause until you reconnect.

**Can Ether come back by itself after a crash or a reboot? (Windows)**
Yes. Open **File → Settings → System → Keep My Station On Air** and turn on **Enable auto-recovery after reboot**.
Anyone who reboots that computer then lands in your Windows session without a password, so use it on a studio
computer you trust.

## Plans and billing

**A notice says my trial is ending, or a payment failed.**
Press the button on the notice to fix it on your account page. **A billing notice never stops your station.** Only
the cloud features pause if a trial or plan has ended.

**Do I need a license key?**
No. Signing in with your account's email and password is all Ether needs.

## Still stuck?

See **[[Support & Contact|Support-and-Contact]]**. Tell us your Ether version: it is at the top of
**Help → About Ether**.
