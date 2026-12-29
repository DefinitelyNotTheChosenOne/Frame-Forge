# Frame Forge

**GPU video enhancement for Windows 10 & 11**

Watch local videos or enhance a browser window in real time. FrameForge can generate intermediate frames for smoother motion, upscale the picture, and save an enhanced copy when you want to keep the result.

**[Download FrameForge for Windows 10 / 11 x64](https://github.com/DefinitelyNotTheChosenOne/Frame-Forge/releases/download/v1.2.9/FrameForge-Setup-1.2.9-x64.exe)** &nbsp; · &nbsp; [Release notes](https://github.com/DefinitelyNotTheChosenOne/Frame-Forge/releases/tag/v1.2.9) &nbsp; · &nbsp; [Report a problem](https://github.com/DefinitelyNotTheChosenOne/Frame-Forge/issues/new)

[♥ Support me on Ko-fi](https://ko-fi.com/definitelynotthechosenone) &nbsp; · &nbsp; [Follow me on GitHub](https://github.com/DefinitelyNotTheChosenOne)

> **Version 1.2.9 · Windows 10 & 11**  
> **New in 1.2.9** · Added live VSync clock auto-sync (`estimated-display-fps`) in both **Web video** and **Video player** to stop continuous late-frame stutter on monitors with fractional crystals (e.g. `99.93 Hz` vs `100 Hz`), Adaptive-Sync / FreeSync (VRR), or external FPS caps, and fixed the **Late frames** label in **Performance**.  
> The installer is unsigned. Check its SHA-256 against the value below before running it. Setup needs an internet connection to download about 232 MB of media tools.

## Get started

1. Download `FrameForge-Setup-1.2.9-x64.exe`. If you’re upgrading, close FrameForge first, then run the installer. You’ll need Windows 10 (1903+) or Windows 11 x64, [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/), and a Direct3D 11 compatible GPU with an up-to-date driver. Setup will let you know if WebView2 Runtime is missing on Windows 10.
2. Review the download notice and choose **Install**. Setup retrieves [mpv](https://github.com/zhongfly/mpv-winbuild/releases/tag/2026-12-19-af46702b05), [FFmpeg and ffprobe](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-12-18-12-47) directly from their publishers, unpacks both archives with its built-in extractor, and checks both archives and all three executables against their expected SHA-256 hashes before installation.
3. Open **FrameForge** from the Start menu. Choose a workspace to begin.

| Workspace | What you can do |
| --- | --- |
| **Video player** | Drop in a file or open a folder. Compare the original picture with upscaling, sharpening and motion smoothing. |
| **Web video** | Enhance a visible browser window with a seamless overlay while keeping the site's playback, subtitle and fullscreen controls. Detects which monitor each browser window is on automatically. No browser extension is required. |
| **Converter** | Save an enhanced copy. Try a short clip first and preview the result. |
| **Performance** | Check live rendering speed, active playing monitor, frame timing and GPU usage for either local video playback or an active browser overlay. |
| **Benchmark** | Run a quick PC test and get a plain-English rating (**Bad** to **Excellent**) with recommended settings. |

## Compare your picture

1. In **Video player**, open a file and choose an enhancement preset. Try **Anime Clean** for animation.
2. Select **Compare**. Drag the white handle to see the original picture on the left and the enhanced picture on the right. Double-click the handle to center it. Hold **O** to check the original without processing.
3. Choose **Enhanced** to watch. Under **Frame generation**, pick your screen’s native rate or half rate (such as **50** / **100** on a 100 Hz monitor, or **60** / **120** / **144** / **240** on high-refresh monitors). You can also choose **Display** or enter a custom rate.
4. Check **Output** at the bottom of the player to see the processed picture size. FrameForge fits it to your screen. The requested frame rate is a target, and the actual speed can vary.

## Understand your results

Open **Benchmark → Run test** (or **Run again** after your first run). FrameForge uses two sample clips and leaves your settings unchanged.

- **Overall PC rating** rates your PC from **Bad** to **Excellent** so you know right away what FrameForge features your system handles comfortably.
- **Smoother motion** tests how quickly your processor adds extra frames to a one-second clip. Even if CPU export is slower, your graphics card still handles live watching smoothly.
- **Larger picture** tests how quickly your graphics card enlarges a four-second clip from 720p to Full HD (1080p).

**What should I try?** links to the video player, browser overlay and converter. Open **Technical details** for exact fps and millisecond timings, or check **Performance** while watching your own video or browser overlay.

## Browser overlay

1. Play an unprotected video in a dedicated browser window (Chrome, Edge, Brave, Firefox, Opera, Vivaldi, etc.). Keep it visible.
2. In **Web video**, click **Find browser windows**, choose the matching title (including its detected monitor and refresh rate) and select **Seamless overlay**.
3. Leave **Detect video only** on. FrameForge samples motion in the selected window for about 1.25 seconds when you start, detects the full video rectangle, and measures Auto-FPS strictly inside that rectangle so browser UI animations outside the video don't skew the rate. Subtitles and controls inside the video area are included.
4. Set **Source** to **Auto** or choose the known video rate. Leave **Upscaling** on **Display** for lowest GPU load, or choose **Lanczos (GPU)** (`Native Display`, `1080p`, `1440p`, `4K`, or custom) or **Anime4K CNN** for [anime presets and line effects](#anime4k-offline).
5. Turn on **GPU frame generation** and set **Target FPS**. The dropdown lists the exact stutter-free Windows VSync rates supported by your active monitor (or choose **Custom…** to enter a manual cap and preview its locked VSync rate). Entry-level GPUs (≤ 6 GB VRAM) start on the **Ultra Light** motion preset by default, and you can raise any slider or preset anytime.
6. Start the overlay during a moving scene. Keep the page still until the picture appears. Check the detected size and active monitor in the status line, or switch to **Performance** to view live graphs without stopping the overlay.

**If the picture moves or the crop looks wrong**, click **Scan again** after scrolling or changing layouts. A window resize stops the cropped overlay. Restart it at the new size. If detection misses a still scene, try again during motion or switch the site player to fullscreen. To enhance the entire window, turn off **Detect video only** before starting.

*Windows 10 note:* Browser overlay uses Windows Graphics Capture (Windows 10 1903+). On Windows 10, Windows may display a yellow capture border around the captured browser window, and cursor hiding requires Windows 10 version 2004 (build 19041) or later.

| Shortcut | Action |
| --- | --- |
| **Alt + Shift + O** | Toggle the overlay to compare the picture |
| **Alt + Shift + P** | Hide the overlay briefly |
| **Alt + Shift + X** | Stop the overlay and window capture |

**Privacy** · The desktop overlay processes the selected window locally. Anything you open in that window can enter the capture, including other tabs. Stop the overlay when you're finished. Protected video is unsupported.

## Anime4K offline

Choose **Anime4K CNN** in **Video player → Enhancement → Upscaling → Algorithm**, the Converter’s **Export enhancement** panel, or **Web video → Upscaling**. All 12 shaders are built in. No account or model download is needed. The browser controls are in FrameForge’s desktop overlay. The separate browser extension uses its own renderer.

| Preset | What it does |
| --- | --- |
| CNN only | Upscale without extra restoration |
| A | Restore details |
| B | Apply softer restoration |
| C | Denoise while enlarging |
| A+A | Restore again after the first enlargement |
| B+B | Apply a second soft restoration pass |
| C+A | Denoise and then restore |

Start with **Auto** and **Mode A**. Turn on **Darken Lines** to deepen outlines or **Thin Lines** to refine heavier lines. Both start off. Their initial strengths are 1.50 and 0.60. Reduce the strength if faces or text look too sharp. Each export job keeps its own settings.

**Workgroup size** changes how GPU threads process CNN layers. Auto keeps the standard fragment shaders. Try 8×8, 16×16 or 32×8 to run those layers as compute shaders on compatible GPUs. A larger group does not guarantee faster playback.

Upscaling normally starts above 1.2× enlargement on both axes. For a browser window up to 1920×1080, **Process at 2×** can enlarge the capture internally and fit it back to the window. This can increase GPU load. Line effects can run without upscaling. Check the CNN activity indicator during playback. With Anime4K in Converter, Original means 2×. The Vulkan export path accepts input up to 1080p.

## Tune the picture

- **For animation**, start with **Anime Clean** (or **Ultra Light** / **Light** on 4–6 GB GPUs such as GTX 1650). If fast cuts cause ghosting around faces or subtitles, reduce motion strength or switch frame generation off for that scene.
- **For smoother anime playback**, select **Web video → Anime4K CNN → Apply smooth settings**. This keeps your target FPS, selects Mode A with automatic workgroups, reduces motion processing and turns off 2× processing and both line effects. If playback still stutters, try a lower target.
- **For 4K**, check the output size after the arrow in the status line. FrameForge preserves the picture’s aspect ratio. Upscaling cannot recover every detail missing from the original.

**Target FPS** is the requested rate. **GPU draws/s** counts rendering work, including repeated pictures, and can exceed the display refresh rate. **Late frames** reached output behind schedule. **Skipped frames** were dropped. Playback depends on the source, GPU and display.

<details>
<summary><strong>Verify the installer and manage your installation</strong></summary>

In PowerShell, open the folder containing the download and run `Get-FileHash .\FrameForge-Setup-1.2.9-x64.exe -Algorithm SHA256`. Compare the result with this value.

```text
6855b37d7dd810e96a3a897f4acef0761410684c6f4efc73a21234ac26d4efa8
```

If the values differ, discard the file. Keep Windows security protections enabled.

To remove FrameForge, open **Settings → Apps → Installed apps** (or **Apps & features** on Windows 10) **→ FrameForge → Uninstall**. Local preferences and recent-file information may remain on your PC.

</details>

## Support FrameForge

If FrameForge makes movie nights or your favorite shows a little better, [buy me a coffee on Ko-fi](https://ko-fi.com/definitelynotthechosenone). Your support helps me spend more time improving playback and testing new features.

You can also [follow my work on GitHub](https://github.com/DefinitelyNotTheChosenOne) or [report a playback issue](https://github.com/DefinitelyNotTheChosenOne/Frame-Forge/issues/new). Thanks for trying FrameForge!

---

This repository distributes the Windows installer and user guide. FrameForge’s application source is private. The optional browser extension and standalone Live viewer are separate from this release.
