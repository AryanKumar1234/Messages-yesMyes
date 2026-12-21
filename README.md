# Messages + yesMyes Web sync

This repository holds the build inputs for the Messages SMS app with Web sync.

## What is here

- `Messages-1_3-Source.zip` — the 1.3 source: new logo, new name, new UI.
- `websync-1.3.a.txt`, `.b.txt`, `.c.txt` — the Web sync patch, gzip and base64 encoded. Join and decode them, then apply with `patch -p1` inside the `Messages` folder.
- `.github/workflows/build-apk.yml` — builds the APK on every push to `main` or by hand.
- `PocketMessages-1.1-Source.zip`, `websync-1.2-part*.patch` — the older 1.2 build inputs.
- `yesMyes-build-9.zip` — the original yesMyes SMS to web forwarder.

## Web sync

Each forwarded text goes to ntfy.sh and/or Telegram and ends with a short code:

```
🔑 K7QF2Z · /delete K7QF2Z
```

Commands, sent in the ntfy topic or the Telegram bot chat:

- `/delete <code>` — removes that message from ntfy and Telegram.
- `/stop` and `/start` — pause or resume forwarding; add a phone name or `all`.
- `/view` — lists the phones seen in the last 30 minutes.

ntfy alerts have a **Delete** button; Telegram messages have a **Delete** button too. The phone checks for commands when a text arrives, while the app is open, and every 15 minutes through an alarm.

## Build by hand

```
unzip Messages-1_3-Source.zip
cd Messages
cat ../websync-1.3.a.txt ../websync-1.3.b.txt ../websync-1.3.c.txt | base64 -d | gunzip | patch -p1
./gradlew :app:assembleDebug
```

A signed release needs `keystore.properties` in the `Messages` folder next to `pocketmessages-release.jks`. The key is never committed. To sign in CI, add these repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
