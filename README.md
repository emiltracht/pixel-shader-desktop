# Pixel Shader Desktop

Installers for the [Pixel Shader](https://pixel-shader.com) desktop app. This repo holds the releases only, no code.

Pixel Shader animates pixel art. Paint zones over your art and pick a motion (wind, water, light, fire, and more). It plays as a seamless loop and exports. Motion stays whole-pixel and uses only the colours from your art.

The desktop app is the same editor as the browser version at [pixel-shader.com](https://pixel-shader.com), packaged as its own app. It is an extra, not a replacement. The website stays.

## Download

Get the latest build from the [Releases page](https://github.com/emiltracht/pixel-shader-desktop/releases/latest):

- **macOS** (Apple Silicon and Intel): `Pixel-Shader-universal.dmg`
- **Windows**: `Pixel-Shader-x64.exe`
- **Linux**: `Pixel-Shader-x86_64.AppImage` (make it executable, then run it)

### Unsigned app warnings

The app is not signed yet, so your OS may warn you the first time you open it.

- **macOS**: Open the app once, then go to **System Settings → Privacy & Security** and click **Open Anyway** next to Pixel Shader. (Right-click → Open no longer does this on macOS 15 and later.) If macOS says the app is damaged, run this once in Terminal instead:
  ```sh
  xattr -cr "/Applications/Pixel Shader.app"
  ```
- **Windows**: SmartScreen may warn you. Click **More info → Run anyway**.

## Why use the desktop app

- **Works offline**: Both the editor and the Aseprite link run locally. Your art stays on your computer.
- **Direct Aseprite link**: Choosing **Animate with Pixel Shader…** in Aseprite sends your sprite straight to the app on your computer. Nothing goes over the internet. If the app is not running, the extension opens the website instead, as before.
- **Start screen**: Opens to your recent files, like Aseprite's home screen.

## Aseprite extension

Get the extension from the **Aseprite** button in the app header, or from the website. After an update to the extension, download it again in Aseprite to get the new version.

## Updates

- **Windows and Linux**: New versions download in the background and show **Restart to update** in the header. The app saves your work first.
- **macOS**: The button says **Download update** and opens the Releases page, because in-place updates need a signed app.

## Problems and feedback

If you run into a problem or have feedback, open an issue in this repo.
