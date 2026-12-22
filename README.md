# AndroidConnect

AndroidConnect shows your Android phone in Finder like a drive, over a USB cable or Wi-Fi. It also imports new photos and videos in one click. It lives in the macOS menu bar.

Website: https://androidconnect.web.app

## Requirements

- macOS 14 or later
- an Android phone with File transfer over USB, and a cable that carries data
- for Wi-Fi: Android 11 or later with Wireless debugging turned on, on the same network as the Mac

Nothing to install on the phone. After connecting the cable, unlock the phone and choose File transfer. To use Wi-Fi, pair the phone once in Settings with a QR code.

The interface is in English and Polish.

## Install

Download the DMG from [Releases](../../releases), open it and drag AndroidConnect to Applications.

## Pricing

7-day free trial, then Annual 14.99 USD/year or Lifetime 29.99 USD. A license key works on up to 3 Macs.

## Bugs

Open an issue in this repository and include:

- macOS version
- phone model and Android version
- AndroidConnect version
- the log file `~/Library/Logs/AndroidConnect.log` (it holds no file names)

## License

Proprietary. The source code is not public.

AndroidConnect includes adb from the Android Open Source Project, linked with libusb (LGPL 2.1). Its unmodified sources are attached to every release, and the build script and all licenses are in the app: Settings → Open Source Licenses.

The Android robot is reproduced or modified from work created and shared by Google and used according to terms described in the [Creative Commons 3.0 Attribution License](https://creativecommons.org/licenses/by/3.0/).
