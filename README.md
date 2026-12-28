# Toss

Send files straight between phones and computers, whatever they run. No account, no cables.

**Nothing to install:** open [toss.tossover.workers.dev](https://toss.tossover.workers.dev) on both devices.

<img src="screen.png" width="560" alt="Two phones held together, then a file arriving on the other phone">

## Get the app

| Device | Download |
|---|---|
| Android | [Toss-android.apk](https://github.com/daan1shh/toss/releases/latest/download/Toss-android.apk) |
| Mac | [Toss-mac.zip](https://github.com/daan1shh/toss/releases/latest/download/Toss-mac.zip) |
| Windows | [Toss-windows-amd64.exe](https://github.com/daan1shh/toss/releases/latest/download/Toss-windows-amd64.exe) ([ARM version](https://github.com/daan1shh/toss/releases/latest/download/Toss-windows-arm64.exe)) |
| Linux | [Toss-linux-amd64.tar.gz](https://github.com/daan1shh/toss/releases/latest/download/Toss-linux-amd64.tar.gz) ([ARM version](https://github.com/daan1shh/toss/releases/latest/download/Toss-linux-arm64.tar.gz)) |
| iPhone, iPad | Use the [website](https://toss.tossover.workers.dev) |

This is an early test version, so your device will warn you that it doesn't know the app:

- **Android:** open the file, then allow your browser to install apps when it asks.
- **Mac:** open Toss once, then go to System Settings, Privacy & Security, and choose Open Anyway.
- **Windows:** choose More info, then Run anyway.

## How to use it

- **Two phones:** open Toss on an Android phone with NFC and hold the phones back to back. New, and still being tried out on real phones.
- **Same Wi-Fi:** choose Same Wi-Fi on both devices, then tap the other one.
- **Different Wi-Fi:** choose Different Wi-Fi, send the link and let the other person in.

Nothing arrives until you tap Accept.

## Where your files go

On the same Wi-Fi they go straight from one device to the other. On different networks Toss tries a direct connection first. If that's blocked, files pass through the cloud, encrypted so that only the two devices can open them, and Toss doesn't store them there.

One exception: without internet, a phone that doesn't have the app can use a simple page on your Wi-Fi. That page isn't encrypted, and Toss tells you so.

## Tell me what you think

What worked, and what didn't? [Write it here](https://github.com/daan1shh/toss/issues/new). Please include which devices you used.
