# rinuploader

A small Windows app that prepares your videos before you upload them to
TikTok.

- **No compression**: your video uploads exactly as you exported it. TikTok
  won't re-encode it, so it keeps its original quality. Supports 4K and up to
  120 fps.
- **SDR → HDR10**: converts a normal (SDR) video to HDR10 with brighter,
  glowing highlights, then applies No compression too. Pick **Natural**
  (brighter than the original) or **Vivid** (brightest, with a bit more color).

rinuploader is an independent tool. It is not made by, affiliated with or
endorsed by TikTok.

> [!WARNING]
> **rinuploader is still in testing. Expect bugs.** Keep a copy of your
> original videos.
>
> If something goes wrong, please **[report it here](../../issues/new)**
> so it can be found and fixed. See [Reporting a bug](#reporting-a-bug).

## Download

Get `rinuploader.exe` from the **[latest release](../../releases/latest)**.

It's a single portable file with nothing to install: put it somewhere like
your Desktop or Documents and double-click it. Avoid `Program Files`;
Windows blocks automatic updates there.

## Requirements

- **Windows 10 or 11**, 64-bit.
- **FFmpeg must be installed.** rinuploader uses FFmpeg to read and convert
  videos but doesn't include it. See below.
- **Optional: an Nvidia GPU** makes HDR conversion much faster. Without one,
  turn off **Use Nvidia GPU** in the app; it then uses your CPU, which is
  slower but works on any PC.
- Windows 11 already includes WebView2, which the app needs. On Windows 10,
  if the app doesn't open, install the
  [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)
  from Microsoft.

### Installing FFmpeg

The easiest way is one command. Open **Terminal** or **PowerShell** and run:

```powershell
winget install Gyan.FFmpeg
```

Then **close and reopen rinuploader** so it can find FFmpeg.

To check it worked, open a new terminal and run `ffmpeg -version`. It
should print a version number instead of an error.

If you install FFmpeg another way, use a **full** build: HDR conversion needs
its `zscale` (zimg) and `libx265` features, and the GPU option needs
`hevc_nvenc`. FFmpeg must be on your `PATH`.

## Recommended export settings

When you export your video from your editing app, before opening it in
rinuploader:

| Setting    | Recommended                                                  |
| ---------- | ------------------------------------------------------------ |
| File size  | **Under 200 MB** (rinuploader accepts up to 300 MB)          |
| Bitrate    | **Around 30 Mbps at most** for short clips; **lower** for longer clips |
| Resolution | **1080p**                                                    |

## Uploading to TikTok

If TikTok's **content check lite** keeps loading for a long time after you
add the video, **just post it**.

## Updates

rinuploader checks this page for a new version each time it starts. When
there is one, it shows what's new and asks whether to update. Click
**Update now** and it downloads the update, replaces itself and restarts.
Click **Later** to keep using your current version.

Every update is digitally signed, and the app checks that signature
before installing. If a download wasn't signed with the developer's key,
the app won't install it.

## Good to know

- **The first launch may show a Windows SmartScreen warning** ("Windows
  protected your PC"), because the app isn't signed with a paid certificate.
  Click **More info** → **Run anyway**.
- **HDR conversion re-encodes the video** (the colors change, so it has to).
  It keeps the original bitrate, but the result is not bit-for-bit identical
  to the original the way No compression is.
- **Above 60 fps:** TikTok officially supports up to 60 fps. Higher frame
  rates may not be accepted by TikTok, and an app can't change that.
- **Videos up to 300 MB** can be opened. For bigger files, trim them or
  export at a lower bitrate (see
  [Recommended export settings](#recommended-export-settings)).
- Outputs are saved next to the original video: `<name>_rinuploader.mp4`
  (No compression), `<name>_hdr.mp4` (HDR Natural) or `<name>_hdr_vivid.mp4`
  (HDR Vivid). Your original is never changed. (Version 0.1.0 named the
  No compression output `<name>_optimized.mp4`.)

## Reporting a bug

Open a new issue on the **[Issues page](../../issues)** (you need a free
GitHub account). It helps a lot to include:

- **What you did**: which option (No compression, or HDR with Natural or
  Vivid), and whether **Use Nvidia GPU** was on.
- **What happened**: the error message shown in the app (click **Copy
  error**, or select the text and copy it), or a screenshot.
- **About the video**: resolution, frame rate, length, and where it came from
  (phone, editing app, screen recording…). The app shows most of this when
  you pick the video.
- **Your rinuploader version** (the release you downloaded, e.g. `v0.2.0`;
  or right-click `rinuploader.exe` → **Properties** → **Details**) and your
  Windows version.

Please don't upload private videos to a public issue.

## Licenses

rinuploader runs the FFmpeg program installed on your PC. FFmpeg is a
separate project with its own license; see [ffmpeg.org](https://ffmpeg.org).
