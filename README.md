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
   ortustv.com/get
   ```
   This one link works on every device. It gives your TV the right version automatically:
   Fire TV devices get the Fire TV version, and everything else gets the Android TV / Google TV version.
4. **Allow Downloader to install apps (one time only).** The first time, your TV will say it
   isn't allowed to install apps from this source and show a **Settings** button. Press it, then
   turn on the switch next to **Downloader** so it says **Allowed**.
   An install box for Ortus TV appears right away. **Cancel is highlighted by default, so press
   Left to select Install**, then press OK.
5. **If Play Protect warns you**, choose **Install anyway** (it may be under *More details*).
   Ortus TV isn't in the Play Store, so Google can't scan it. That's why it warns.
6. **Open Ortus TV** and follow the setup steps.

## TMDB token (do this first)

Ortus TV uses [TMDB](https://www.themoviedb.org) for **all** search, posters and show info,
using your own free token. Until you add one, Ortus TV can't look anything up — the app will
seem almost empty. The setup wizard asks for this right after your profile name, and the
easiest way is from your phone:

1. Make a free account at themoviedb.org, then go to
   [Settings → API](https://www.themoviedb.org/settings/api) and request API access.
2. Copy the **API Read Access Token**. It's the **long** one that starts with `eyJ`.
   The short 32-character "API Key" on the same page won't work.
3. **Easiest: paste it from your phone.** In Ortus TV, open Phone control and scan the QR code
   with your phone, then paste the token into the TMDB key box on the phone page. The TV
   checks the token with TMDB before saving it.
   You can also type it on the TV under Settings → Data sources, but it's a long token.

## Install on Fire TV

The steps are the same, including the same `ortustv.com/get` link, with two differences:

- Install Downloader from the Amazon Appstore.
- Developer options is hidden at first. Go to Settings → My Fire TV → About, select your
  device name and press OK 7 times. Then go to Settings → My Fire TV → Developer options →
  **Install unknown apps** and turn on **Downloader**.

## Updating

Repeat step 3. The new version installs over the old one and keeps your profiles.

## Files

Each release has two files. You don't need to choose, because `ortustv.com/get` picks for you:

| File | For |
|---|---|
| `ortustv.apk` | Fire TV |
| `ortustv-androidtv.apk` | Android TV / Google TV (NVIDIA Shield, onn, Chromecast with Google TV, TVs with Google TV built in) |

If the short link ever gives you the wrong one, you can download either file directly from
[**Releases**](https://github.com/g8torchad/ortustv-releases/releases/latest).
Each release lists the SHA-256 checksum of both files so you can check the download.
