# Pocket Messages 1.2 · Web sync

Pocket Messages is a small Android SMS app. Version 1.2 adds **Web sync**: each SMS goes to [ntfy.sh](https://ntfy.sh) and/or a Telegram bot, so you can read it on another device. You can also control the phone from the same channel with `/start`, `/stop` and `/view`.

## What is in this repository

- `PocketMessages-1.1-Source.zip` — the original 1.1 source, unchanged.
- `yesMyes-build-9.zip` — the original yesMyes source (ntfy forwarding), unchanged.
- Four patch files with the complete 1.2 change set:
  - `websync-1.2-part1-config.patch` — build config, release signing, version 1.2, README text.
  - `websync-1.2-part2-manifest.patch` — internet, network state and boot permissions, and the boot receiver entry.
  - `websync-1.2-part2-app.patch` — new `BootReceiver.java`, `Ntfy.java`, the SMS hooks in `Radio.java`, and the Web sync screens in `SmsActivity.java`.
  - `websync-1.2-part3-clients.patch` — new `Sync.java` and `Telegram.java`.

## Make the 1.2 source

```
unzip PocketMessages-1.1-Source.zip
cat websync-1.2-part*.patch | patch -p1
```

Then open the `PocketSMS` folder in Android Studio (JDK 17, Android SDK 35, Build Tools 35.0.0) and run `./gradlew :app:assembleRelease`.

A release build needs `keystore.properties` in the project root with `storeFile`, `storePassword`, `keyAlias` and `keyPassword`. Without that file the release APK is unsigned. Android needs the same key for every update of the installed app, so keep the key and its passwords safe and out of this repository.

## Use it

1. Install the app and set it as the default SMS app.
2. Open the menu (⋮) in the SMS inbox and select **Web sync**.
3. Turn on ntfy.sh (pick a long private topic name and subscribe to it in the ntfy app) or Telegram (bot token from @BotFather, chat ID from @userinfobot).
4. Tap **Send test message**.

## Privacy

The sync settings, the device name and the read positions stay on the phone. Messages leave the phone only when Web sync is turned on. ntfy.sh and Telegram see the message text, so use a long private ntfy topic and keep the bot token secret. There is no backup and no contacts permission.
