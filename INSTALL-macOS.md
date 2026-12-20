# Installing OpenAnalyst-beta on a Mac

For macOS 11 or later, on Apple silicon (M1 and later) or Intel.

1. Download `OpenAnalyst-beta-<version>-macos.zip` and open it. The folder holds the app, its licence and these steps.
2. Drag `OpenAnalyst-beta` into **Applications**.
3. Open it. macOS says it can't check the app, because it isn't registered with Apple. Press **Done** (not Move to Bin).
4. Open **System Settings › Privacy & Security**, scroll down to **Security**, and press **Open Anyway** beside
   OpenAnalyst-beta. Confirm with your password or Touch ID.

That is needed once for each version you download yourself. **Open Anyway** shows for about an hour after you try to open the app; if it isn't
there, open the app once more and look again.
On a Mac managed by an employer it may be turned off; ask them.

**To update**: the app looks for a newer version when it starts and downloads it; choose **Restart to update**. (Settings ›
Interface › Look for updates at start turns that off; Help › Check for updates… asks at once.) If it can't replace itself
it links to the download: quit, replace the app in Applications, and do steps 3 and 4 again. Settings and projects stay.

**Claude Code**: with the app open, Claude Code can drive it. The app adds itself to Claude Code's servers when it
starts (if Claude Code is installed); start Claude Code again after that, then ask it, from any folder, to open a
project, colour a model or take a picture of a view. Each change it makes is one undo step marked "Agent:". Settings ›
Interface › Agent control and Connect Claude Code turn this off. `oa-cli`, beside the app, is the same tool on the
command line.
If you downloaded the app yourself, macOS stops `oa-cli` the first time Claude Code runs it, as it stopped the app: open
**System Settings › Privacy & Security**, press **Open Anyway** beside oa-cli, then start Claude Code again. A version the
app updated itself to isn't stopped.

**To uninstall**, move the app to the Bin.

This is a beta: keep copies of projects you can't make again. Maps, imagery and terrain come from the internet only when
you ask for them, and their provider is sent the area asked for. Looking for updates sends GitHub the app's version. There is
no telemetry.

By installing or using the app you agree to `LICENCE.txt`. The licences of the open-source parts are in
`THIRD-PARTY-NOTICES.txt`. Both are also inside the app.
