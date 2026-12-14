# ChartVault-Testers

Test builds of ChartVault, for people trying it before it is released.

## Windows

The setup program is in the [installer release](../../releases/tag/installer).

## Android (tablets and phones, Android 10 or later)

1. On the device, open this page, then the `android` folder, then `ChartVault-android.apk`, and choose **Download raw file**
   (the download button at the top right of the file view).
2. Open the downloaded file. Android asks once to allow installs from your browser or Files app; allow it, then install.
3. After that, open ChartVault and use **Check for updates**: it reads `android/latest.json` here, downloads the newer
   build, checks its fingerprint (SHA-256) and asks Android to install it. Your charts and progress stay as they are.

Files in `android/`: `ChartVault-android.apk` (the app), `ChartVault-android.apk.sha256` (its fingerprint) and `latest.json`
(the build number the app compares with its own). These are test builds, signed with a shared test key.
