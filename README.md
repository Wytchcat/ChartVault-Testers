# ChartVault-Testers

Test builds of **ChartVault**, a local stitch tracker: open a chart, mark stitches off, keep a thread box and estimate
skeins. No account, no cloud. For people trying it before it is released; please tell the owner what you find.

## Windows (Windows 10 or 11)

1. Open the [Releases page](../../releases) and find the newest release whose tag starts with `chartvault-v`
   (for example `chartvault-v0.27.0`). Ignore the older release named `installer`.
2. Under **Assets**, download `ChartVaultSetup-<number>.exe`.
3. Double-click it. ChartVault's own setup window opens; it shows the free space on the drive. Press **Install**
   (Enter does the same). It installs for you only, so it needs **no administrator rights**, and it adds Desktop and
   Start Menu shortcuts.
4. **"Windows protected your PC" (SmartScreen):** the setup is not code-signed, so Windows may say the publisher is
   unknown. Choose **More info**, then **Run anyway**.
5. Optional boxes: **Keep my data beside the program** (portable data; charts, progress and automatic backups can use a
   lot of storage), and the **Cloud drives** page for the drives you use.
6. When it finishes, open **ChartVault**.

**Optional check:** where a release has a `.sha256` file beside the setup, `Get-FileHash .\ChartVaultSetup-<number>.exe`
in PowerShell should print the same value.

**Updating:** run the newer setup the same way; your charts and progress stay. Or press **Check for updates** under
the side menu.

**Uninstalling:** use **Uninstall ChartVault** in the Start Menu or **Settings > Apps**. It never deletes your charts.

If you also use Stitchwright on the same computer, its **Open in ChartVault** button opens a pattern here.

## Android (tablets and phones, Android 10 or later)

1. On the device, open this page, then the [`android`](android) folder, then `ChartVault-android.apk`, and choose
   **Download raw file** (the download button at the top right of the file view).
2. Open the downloaded file. Android asks once to allow installs from your browser or Files app; allow it, then install.
   If Play Protect warns about an unfamiliar app, choose **Install anyway**: these are test builds, not on Google Play.
3. Open **ChartVault**.

**Updating:** open ChartVault and use **Check for updates**. It reads `android/latest.json` here, downloads the newer
build, checks its fingerprint (SHA-256) and asks Android to install it. Your charts and progress stay as they are.

Files in `android/`: `ChartVault-android.apk` (the app), `ChartVault-android.apk.sha256` (its fingerprint) and
`latest.json` (the build number the app compares with its own). These are test builds, signed with a shared test key.

## Privacy

Charts and progress stay on your device. Check for updates only asks this public repository for the newest build and
sends nothing about you or your charts.
