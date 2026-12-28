# Frame Forge

**GPU video enhancement for Windows · by Oso Labs**

Watch local videos or enhance a Brave window in real time. FrameForge can generate intermediate frames for smoother motion, upscale the picture, and save an enhanced copy when you want to keep the result.

**[Download FrameForge for Windows 11 x64](https://github.com/DefinitelyNotTheChosenOne/Frame-Forge/releases/download/v0.1.0/FrameForge-Setup-0.1.0-x64.exe)** &nbsp; · &nbsp; [Release notes](https://github.com/DefinitelyNotTheChosenOne/Frame-Forge/releases/tag/v0.1.0) &nbsp; · &nbsp; [Report a problem](https://github.com/DefinitelyNotTheChosenOne/Frame-Forge/issues/new)

> **Version 0.1.0 · Preview**  
> The installer is unsigned. Check its SHA-256 against the value below before running it. Setup needs an internet connection to download about 232 MB of media tools.

## Get started

1. Download `FrameForge-Setup-0.1.0-x64.exe` and run it. You’ll need Microsoft Edge WebView2 Runtime and a Direct3D 11 compatible GPU with an up-to-date driver.
2. Review the download notice and choose **Install**. Setup retrieves [mpv](https://github.com/zhongfly/mpv-winbuild/releases/tag/2026-12-19-af46702b05), [FFmpeg and ffprobe](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-12-18-12-47) directly from their publishers. It checks both archives and all three executables before installation.
3. Open **FrameForge** from the Start menu. Choose a workspace to begin.

| Workspace | What you can do |
| --- | --- |
| **Video player** | Drop in a file or open a folder. Compare the original picture with upscaling, sharpening and motion smoothing. |
| **Web video** | Enhance a visible Brave window while keeping the site's playback, subtitle and fullscreen controls. No browser extension is required. |
| **Converter** | Save an enhanced copy. Try a short clip first and preview the result. |
| **Performance** | Check rendering speed and GPU usage as you adjust quality. |

## Watch in Brave

1. Play an unprotected video in a dedicated Brave window. Keep it visible.
2. In **Web video**, click **Find Brave windows**, choose the matching title and select **Seamless overlay**.
3. Leave **Source** on **Auto** while the video plays. Choose **Lanczos (GPU)** for **Native Display**, **1080p**, **1440p**, **4K** or a custom output size.
4. Turn on **GPU frame generation** and set **Target FPS**. Try **120 fps** first, then **144**, **165** or **240** if your screen supports it. **Custom** accepts 24–240 fps.
5. Start the overlay. You can adjust the frame rate while watching. Stop and restart the overlay to change the output resolution.

| Shortcut | Action |
| --- | --- |
| **Alt + Shift + O** | Toggle the overlay to compare the picture |
| **Alt + Shift + P** | Hide the overlay briefly |
| **Alt + Shift + X** | Stop the overlay and window capture |

**Privacy** · The desktop overlay processes the selected window locally. Anything you open in that window can enter the capture, including other tabs. Stop the overlay when you're finished. Protected video is unsupported.

## Tune the picture

- **For animation**, start with **Anime Clean**. If fast cuts cause ghosting around faces or subtitles, reduce motion strength or switch frame generation off for that scene.
- **For smoother playback**, try **Light** or reduce the target FPS before lowering resolution. A 24 fps source can stay at 24 fps while the output targets 120 fps.
- **For 4K**, check the output size after the arrow in the status line. FrameForge preserves the picture’s aspect ratio. Upscaling cannot recover every detail missing from the original.

The target is a requested frame rate. **Draws/s** counts rendering work and can include repeated frames. **Skipped frames** indicate missed updates. Actual motion depends on the video, GPU and display refresh rate.

<details>
<summary><strong>Verify the installer and manage your installation</strong></summary>

In PowerShell, open the folder containing the download and run `Get-FileHash .\FrameForge-Setup-0.1.0-x64.exe -Algorithm SHA256`. Compare the result with this value.

```text
aa526add915f8da735b48298f800c04a433eeed5039583975dbe4a3e5d7a41ef
```

If the values differ, discard the file. Keep Windows security protections enabled.

To remove FrameForge, open **Settings → Apps → Installed apps → FrameForge → Uninstall**. Local preferences and recent-file information may remain on your PC.

</details>

---

This repository distributes the Windows installer and user guide. FrameForge’s application source is private. The optional browser extension and standalone Live viewer are separate from this release.
