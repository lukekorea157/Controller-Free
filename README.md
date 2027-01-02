# Controller-Free

Controller-Free turns an Android phone into a wireless game controller for a Windows PC. No physical controller is needed: the phone sends your inputs over your local Wi-Fi network, and the PC receives them as a virtual Xbox 360 controller, so games that support an Xbox 360 controller can use your phone as one.

It also streams the PC's audio to the phone, so you can listen through the phone while you play.

## What it does

- **Phone as controller:** Use the touchscreen controls in the Android app instead of a physical gamepad.
- **Xbox 360 layout:** The on-screen controls follow the familiar Xbox 360 controller layout, including analog sticks, triggers, and buttons.
- **Virtual Xbox 360 controller on Windows:** The Windows receiver presents the phone to Windows and games as a virtual Xbox 360 controller through ViGEmBus, which is included with the installer.
- **PC audio on your phone:** Audio from the PC is streamed to the phone over the same local network. In Luke's experience, the audio has been perfect.
- **Lightweight:** The receiver uses very few resources. As an example, it has been seen using only about **3.9 MB of RAM**.
- **Local Wi-Fi connection:** The phone and PC connect over Wi-Fi on the same local network (LAN). No cable between the phone and PC is needed.

## Downloads

This repository contains both parts of Controller-Free:

| File | What it is |
| --- | --- |
| `Controller-v3.6.apk` | The Android controller app (version 3.6) for your phone. |
| `ControllerReceiver-v4.7-Setup.exe` | The Windows receiver installer (version 4.7) for your PC. ViGEmBus is included with the installer. |

You need both: the app on the phone sends the inputs, and the receiver on the PC turns them into a virtual Xbox 360 controller and streams the PC audio back to the phone.

**v3.6 bug fix:** v3.6 fixes a layout scaling bug where controls could appear giant and overlapping after resume/rotation and needed a force close; layout now recomputes after the window settles and validates saved geometry.

### SHA256 hashes (v1.1)

You can verify that your downloads are the original v1.1 files by checking their SHA256 hashes:

- `Controller-v3.6.apk` — `5fa7568690227b5c63bb23e8dbd07c0243abc385d145ff556fb2eaf75e08af53`
- `ControllerReceiver-v4.7-Setup.exe` — `22d8f2ce2778bf1f5c209be016e1539f782b2d4990a5fd841c2642c54a253e6d`

On Windows, run `certutil -hashfile <file> SHA256` in Command Prompt or PowerShell and compare the result with the hash above.

## Requirements

- An Android phone
- A Windows PC
- The phone and PC connected to the **same Wi-Fi / local network**

## Setup

### 1. Install the Windows receiver

1. Download `ControllerReceiver-v4.7-Setup.exe` from this repository.
2. Run the installer on your Windows PC. If Windows SmartScreen shows a "Windows protected your PC" message, click **More info**, then **Run anyway** to continue. Then follow the installer's steps. ViGEmBus, which provides the virtual Xbox 360 controller, is included with the installer.
3. Start the Controller Receiver on the PC and leave it running while you play. If Windows Firewall asks whether to allow the receiver on your network, allow it on your private/home network so the phone can reach it.

### 2. Install the Android app

1. Download `Controller-v3.6.apk` from this repository onto your Android phone.
2. Open the APK to install it. Android may ask you to allow installing apps from your browser or file manager; allow it for this install if prompted.
3. Make sure the phone is connected to the same Wi-Fi network as the PC.

### 3. Connect and play

1. With the receiver running on the PC, open the Controller app on the phone and connect to the PC over your local network.
2. Start a game on the PC that supports an Xbox 360 controller. Your phone should now work as that controller, with its Xbox 360-style layout of sticks, triggers, and buttons.
3. PC audio is streamed to the phone, so you can listen through the phone while playing.

## Troubleshooting

- **The phone cannot find or connect to the PC:** Check that both devices are on the same Wi-Fi network, that the receiver is running on the PC, and that Windows Firewall is not blocking the receiver on your private network.
- **The game does not respond to the phone:** Make sure the receiver is running and connected before or while starting the game, and that the game supports an Xbox 360 controller.
- **No audio on the phone:** PC audio must be turned **ON** in the phone app's **CONFIG** — if it is off there, the receiver will say audio is **OFF** and no sound will stream to the phone. Also confirm the phone is connected to the receiver and that audio is playing on the PC.

## Credits

- **Lumen (Muse)** did the heavy lifting in building Controller-Free.
- **Luke** tested and debugged it in real use.

## License

No license is stated for this project. All rights reserved.
