# HDR Upgrade

A free Claude plugin that upgrades finished videos to HDR: brighter highlights, deeper blacks and richer colour, using ffmpeg or Premiere Pro. No paid tools, no credits.

- **HDR10** for YouTube, trailers and TVs
- **HLG** for Reels, TikTok and Shorts
- **HDR-pop grade** for normal SDR feeds
- QA on every file; your original is never touched

## Install
1. Download `hdr-upgrade.plugin` from this repo (or the site).
2. In Claude: **Plugins → Add → Upload plugin**, pick the file, click **Upload**.
3. Ask Claude: "upgrade this video to HDR".

Needs ffmpeg with libplacebo and x265 (e.g. the Gyan "full" build on Windows: `winget install Gyan.FFmpeg`) or Premiere Pro.

## Note
This makes standard HDR10/HLG video. It is not Dolby Vision and is not affiliated with Dolby; Dolby Vision is a trademark of Dolby Laboratories.

Made by Anthony Marino · MIT licence
