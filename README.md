# Relaycam

Turn an Android phone into a Wi-Fi webcam for a Windows PC. Control the phone’s camera in your browser and use **Relaycam for Windows** to bring the feed into compatible video apps, including Discord and Zoom.

## Requirements

- Android 8.0 or later
- A 64-bit Windows 10 PC with an Intel or AMD processor for the Windows receiver
- A trusted local network shared by both devices. The phone uses Wi-Fi and the PC can use Wi-Fi or Ethernet.
- Chrome or Edge on the PC for the Camera desk

## Quick start

1. Get `Relaycam.apk` and `Relaycam-Windows-10.zip` from the project’s Releases page when binaries are available. Install the APK on your phone and extract the entire Windows ZIP to a folder you plan to keep.
2. Open Relaycam on your phone, tap **Start camera**, and allow camera access.
3. Open the **PC address** shown on the phone in Chrome or Edge. Enter the six-digit pairing code. On your own PC, select **Remember this browser** if you want it to reconnect without another code.
4. Open `Relaycam.exe` from the extracted folder. Click **Install webcam** and approve the Windows prompt. You only need to register the webcam once for that folder.
5. In Camera desk, click **Copy stream URL**. Paste it into Relaycam for Windows. The receiver connects automatically and shows the incoming resolution and frame rate.
6. Open Discord or Zoom and select **Relaycam** in its camera settings. Keep the phone sharing and the Windows receiver running. Select your usual microphone in the video app.

## Camera controls

| Feature | What it does |
| --- | --- |
| Capture presets | Choose **720p30**, **720p60**, or **1080p30**. Availability depends on the phone, lens, and encoder. |
| 1080p bitrate | Choose **5 Mbps** for lower network load or **8 Mbps** for more detail. |
| Lens and framing | Switch cameras when available, adjust zoom, auto-rotate the image, rotate it manually by 90°, or flip the shared video with **Mirror video**. |
| Focus and exposure | Use autofocus, click the preview to focus, and adjust exposure when supported. **Lock camera settings** holds the current framing, focus, and supported exposure and white balance settings. |
| Phone status and audio | See the battery percentage and charging status. Enable phone audio for the browser and stream URL, then adjust the mic level in Camera desk. |

The Windows virtual webcam carries video. To include phone audio in OBS, use the stream URL as a **Media Source** with input format `mpegts` and enable the phone microphone in Relaycam.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Two Relaycam cameras appear** | Windows can list the paired **network camera** and the **virtual webcam** installed by Relaycam.exe under the same name. For Discord or Zoom, use the entry that shows video while Relaycam.exe says **Receiving**. |
| **You want to remove the network camera entry** | Disable it in **Camera desk → Webcam setup → Disable Windows Camera**. Remove the paired Relaycam network device in **Windows Settings → Devices → Bluetooth & other devices** if it remains listed, then reopen your video app. |
| **The virtual webcam is missing or black** | Check that Relaycam.exe says **Receiving**, that **Install webcam** completed, and that Windows allows desktop apps to access the camera. Reopen the video app after registration. |
| **Video looks choppy in a call** | Start with **720p30** and check the receiver’s reported fps. The video app can choose its own resolution and frame rate, so its output may differ from the browser preview. |
| **The built-in Windows Camera app is black** | Try **Webcam setup → Reconnect Windows Camera**, then reopen the app. That optional connection uses Windows 10’s ONVIF network-camera support. Its compatibility can differ from Discord and Zoom, which can use the DirectShow virtual webcam. |

For updates and removal instructions, see the [Windows receiver guide](windows/README.md).

## Connection privacy

The stream travels over your local network. Anyone on that network with the stream URL can watch while sharing is active. Keep the URL private and tap **Stop sharing** on the phone or in the Relaycam notification when you’re done.

## Build from source

**Android.** Open `android/` in Android Studio with JDK 17 and Android SDK Platform 35. From the `android/` directory, run `bash ./gradlew assembleDebug` on macOS or Linux, or `gradlew.bat assembleDebug` on Windows. Find the debug APK in `android/app/build/outputs/apk/debug/`. Updating an installed APK requires the same signing key.

**Windows.** Build the receiver and both DirectShow camera DLLs with LLVM-MinGW on Linux or WSL. The Windows ZIP includes the FFmpeg decoder and its matching source archive. See the [Windows build instructions](windows/README.md#build-from-source).

## Third-party notices

The Windows package includes FFmpeg under LGPL 2.1 or later and Microsoft DirectShow base classes under the MIT license. The browser and font notices are included with the [Android assets](android/app/src/main/assets/).
