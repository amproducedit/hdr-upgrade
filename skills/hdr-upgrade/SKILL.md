---
name: hdr-upgrade
description: Use when someone wants a finished video (AI clip, short, trailer) upgraded to an HDR look (brighter highlights, deeper blacks, richer colour) for free: SDR to HDR10 or HLG with ffmpeg or Premiere Pro, plus an SDR "HDR-pop" grade for normal feeds.
---

# HDR upgrade (free)

Turns a finished SDR video into a real **HDR10** (PQ) or **HLG** file, or gives SDR deliverables an HDR-style pop. Free tools only: ffmpeg (a build with libplacebo and x265, e.g. the Gyan "full" build on Windows) or Premiere Pro's own HDR export.

## Naming rule
Never call the result "Dolby Vision" or use Dolby's logo: that format and mark are licensed by Dolby. Say "HDR", "HDR10" or "HLG".

## Pick the output
| Where it goes | Make | Why |
|---|---|---|
| Instagram / TikTok / Shorts | **HLG** (Rec.2100 HLG, 10-bit HEVC) | degrades gracefully on SDR screens |
| YouTube, trailers, TVs | **HDR10** (Rec.2100 PQ, 10-bit HEVC + mastering metadata) | biggest highlight headroom |
| SDR feeds (X, most ads) | **SDR HDR-pop grade** | punch without HDR playback quirks |
Always keep the SDR master, and deliver both when unsure.

## 1. SDR to HDR10 (inverse tone mapping, ffmpeg + libplacebo)
```
ffmpeg -i in.mp4 -init_hw_device vulkan -vf "hwupload,libplacebo=inverse_tonemapping=1:colorspace=bt2020nc:color_primaries=bt2020:color_trc=smpte2084:range=tv:format=yuv420p10le,hwdownload,format=yuv420p10le" \
 -c:v libx265 -preset slow -crf 14 -pix_fmt yuv420p10le -tag:v hvc1 \
 -color_primaries bt2020 -color_trc smpte2084 -colorspace bt2020nc \
 -x265-params "hdr10=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc:master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,50):max-cll=1000,400" \
 -c:a aac -b:a 320k out_HDR10.mp4
```

## 2. SDR to HLG
Same chain with `color_trc=arib-std-b67` in libplacebo, `-color_trc arib-std-b67`, and x265 `transfer=arib-std-b67` (drop `hdr10=1`, `master-display` and `max-cll`).

If libplacebo/Vulkan isn't available, fall back to zscale (flatter result): `-vf "zscale=t=linear:npl=203,format=gbrpf32le,zscale=p=bt2020:t=smpte2084:m=bt2020nc:r=tv,format=yuv420p10le"`.

## 3. Premiere Pro route
Sequence working colour space Rec.2100 PQ (or HLG); Lumetri for highlight roll-off; export HEVC (H.265) Main10 with HDR metadata matching PQ/HLG. Work on a duplicate `_HDR` sequence; never change the SDR master.

## 4. SDR "HDR-pop" grade
Gentle S-curve for contrast, protect highlights (soft knee, no clipping), blacks just above 0, +10-20% vibrance (not saturation), light local contrast, subtle bloom on speculars. ffmpeg starter: `-vf "eq=contrast=1.08:saturation=1.12:gamma=0.97,unsharp=5:5:0.4"`, then judge by eye.

## QA (every file)
- `ffprobe -show_streams` shows 10-bit, bt2020 primaries and the right transfer (smpte2084 / arib-std-b67); HDR10 carries mastering metadata.
- Watch on an HDR screen and an SDR screen: no clipped skies, no neon skin, no banding, captions not blinding (caption white around 203 nits / 75% HLG).
- Audio loudness unchanged.
- Platforms only show HDR on capable devices: do a private/unlisted test upload before posting.

## Delivery
`<name>_HDR10.mp4` / `<name>_HLG.mp4` next to the SDR master, with a note of the method, transfer and peak nits.
