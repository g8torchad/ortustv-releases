# Ortus TV

A home screen and app launcher for Android TV, Google TV and Fire TV.

This repo only holds the release downloads. Get the newest version from
[**Releases**](https://github.com/g8torchad/ortustv-releases/releases/latest).

## Install on Google TV / Android TV

1. **Install Downloader.** Open the Play Store, search for **Downloader** (by AFTVnews) and install it.
2. **Turn on Developer options.** Go to Settings → System → About, select **Android TV OS build**
   and press OK about 7 times until you see "You are now a developer."
3. **Download Ortus TV.** Open Downloader and enter:
   ```
   https://github.com/g8torchad/ortustv-releases/releases/latest/download/ortustv.apk
   ```
4. **Allow the install.** The first time, your TV will say it isn't allowed to install apps from
   this source. Choose **Settings**, turn on **Downloader**, then press Back and choose **Install**.
5. **If Play Protect warns you**, choose **Install anyway** (it may be under *More details*).
   Ortus TV isn't in the Play Store, so Google can't scan it. That's why it warns.
6. **Open Ortus TV** and follow the setup steps. You'll need a free
   [TMDB API key](https://www.themoviedb.org/settings/api) for movie and show info.

## Install on Fire TV

The steps are the same. Install Downloader from the Amazon Appstore, then turn on
Settings → My Fire TV → Developer options → **Install unknown apps** → Downloader.

## Updating

Repeat step 3. The new version installs over the old one and keeps your profiles.

## Files

`ortustv.apk` is the current release. Each release lists its SHA-256 checksum so you can check the download.
