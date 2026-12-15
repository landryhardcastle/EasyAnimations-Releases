# EasyAnimations

**Turn a video of a person into a Unity-ready animation, on your own PC.**
A free Windows app by [Castle Craft Studios](https://www.castlecraftstudios.com/): record or pick a video, see the
motion on a 3D figure, trim it and export a Unity Humanoid FBX (or GLB / BVH), with fingers and facial expressions.

### [⬇ Download the latest version](../../releases/latest)

**On this page:** [What you need](#what-you-need) · [Install](#install) ·
[The Windows warning](#the-windows-protected-your-pc-warning) · [The AI models](#the-ai-models) ·
[Better hand tracking](#better-hand-tracking-optional) · [Updates](#updates) · [If something goes wrong](#if-something-goes-wrong)

## What you need

| | Minimum | Recommended |
|---|---|---|
| **Windows** | 10 or 11, 64-bit | |
| **Graphics card** | NVIDIA GTX 16-series or RTX, 6 GB of video memory | 8 GB or more |
| **Memory (RAM)** | 12 GB | 16 GB |
| **Free disk space** | 20 GB | 32 GB with the optional hand tracker |

AMD and Intel graphics cards won't work. Update your NVIDIA driver first if you haven't in a while.

## Install

Plan for about 11 GB of downloads in total. How long that takes depends on your internet speed.

1. **Download the installer.** On the [latest release](../../releases/latest), under **Assets**, click
   **EasyAnimations-Setup-*(version)*.exe**. You don't need the other files there. If your browser says the file
   isn't commonly downloaded, choose to keep it.
2. **Run it.** Windows will probably show a blue **"Windows protected your PC"** box. Click **More info**, then
   **Run anyway**. [Here's why it appears](#the-windows-protected-your-pc-warning).
3. **Follow the installer.** Accept the Terms of Use, choose whether you want a desktop shortcut, and click
   **Install**.
4. **Leave the console window open.** It downloads the libraries the app needs (about 3.5 GB, usually 10-20 minutes)
   and closes by itself when it's done.
5. **Start EasyAnimations** and accept the Terms of Use in the app.
6. **Click "Download models"** on the left, under **First-time setup**. This gets the AI models (about 7.7 GB) and
   Blender, if you don't already have it (about 0.4 GB). It only happens once.
7. **Make your first animation.** Click **+ New animation**, then drop in a video or record yourself with your webcam.
   It works best with the whole body in view, good light and a camera that stays still.

## The "Windows protected your PC" warning

Windows shows this box for apps that aren't **code-signed**. Signing needs a paid certificate, and we're a small
studio giving this app away, so we don't have one yet. The box means Windows doesn't recognize the publisher. It
doesn't mean it found a virus.

**To continue:** click **More info**, then **Run anyway**.

- **Only download EasyAnimations from this page**, or from the link on
  [castlecraftstudios.com](https://www.castlecraftstudios.com/). If you got the file anywhere else, don't run it.
- **Want to check your file?** GitHub shows a `sha256` code next to the installer on the release page. Run this in
  PowerShell from the folder you downloaded it to. The code it prints should match (capital letters don't matter):

  ```powershell
  Get-FileHash .\EasyAnimations-Setup-*.exe
  ```
- **No "Run anyway" button?** Some Windows 11 PCs have **Smart App Control** turned on, which can block unsigned apps
  completely. We don't recommend turning off your PC's protection just for us.

## The AI models

Everything runs on your own computer. The models are downloaded once, straight from the people who make them, and your
videos are never uploaded.

| Model | What it does | Size | Commercial use? |
|---|---|---|---|
| **Standard (NVIDIA GEM-X)** | Turns the video into body movement. This is the main model, and the one to use for most things. | about 7.7 GB | ✅ Yes |
| **Built-in hand and face tracking (Google MediaPipe)** | Fingers and facial expressions. Comes with the app. | included | ✅ Yes |
| **NVIDIA EgoHand** *(optional)* | Stronger finger tracking for fast or blurry hands. | about 11 GB | ✅ Yes |
| **Alternative (GVHMR)** *(optional)* | A second body model, for clips longer than 60 seconds or to compare results. Also needs a free personal SMPL-X sign-up. | about 9 GB | ❌ **No** |

- **Making a game or anything else that earns money?** Use the Standard model, with either hand tracker. Don't use
  GVHMR: it's only for non-commercial research, education and art. The app labels every clip made with it.
- Standard clips can be up to 60 seconds long.
- Each model has its own license from its maker. The app's Terms of Use and third-party notices list them.

## Better hand tracking (optional)

The built-in hand tracker is fast and good for most clips. If your video has **fast, blurry or partly hidden hands**,
you can add **NVIDIA EgoHand**, which keeps following the fingers where the built-in one gives up. It's **free, and
commercial use is allowed**.

1. Open **Settings** (top right) and find **Finger tracking**.
2. Under **NVIDIA EgoHand**, click **Download…**, read the licenses, tick the box and click **Download**. It's about
   11 GB. You can stop and continue later.
3. When it's finished, make sure **NVIDIA EgoHand** is selected and click **Save**.
4. New animations now use it. For clips you've already made, click **↻** on the clip to convert it again.

**Good to know:**
- Converting takes about twice as long, and needs about 10 GB of free RAM and 5 GB of video memory.
- Finger movement is a bit calmer than with the built-in tracker. You can switch back in Settings at any time.
- The licenses do have some limits, such as no military or weapons use. The app links to all of them before you
  download.

## Updates

The app checks this page when it starts and shows an **Update** button when there's a new version. You can also use
**Settings → Check for updates**. Your animations, models and settings are kept.

## If something goes wrong

- **The install stopped or the app won't open:** check your internet connection and free disk space, then run
  **EasyAnimations (repair)** from the Start menu.
- **The app says your graphics card can't be used:** install the newest driver from
  [nvidia.com](https://www.nvidia.com/drivers), restart your PC and try again.
- **A conversion fails:** close games and other heavy programs, or try a shorter part of the video.
- **Not sure what's wrong?** **Settings → This PC** shows what the app found and any problems.

## Support us

EasyAnimations is free. If it helps you, you can [**buy us a coffee ☕**](https://buymeacoffee.com/castlecraftstudios).

---

This page holds only the installer. Everything runs locally: your videos never leave your computer.
