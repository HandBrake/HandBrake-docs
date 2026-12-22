---
Type:            article
Title:           Official presets
Project:         HandBrake
Project_URL:     https://handbrake.fr/
Project_Version: Latest
Language:        English
Language_Code:   en
Authors:         [ Bradley Sepos <bradley@bradleysepos.com> (BradleyS) ]
Copyright:       2026 HandBrake Team
License:         Creative Commons Attribution-ShareAlike 4.0 International
License_Abbr:    CC BY-SA 4.0
License_URL:     https://handbrake.fr/docs/license.html
---

Official presets
================

A `Preset` is a group of settings specifically tailored for the software or device you want your videos to play on. Selecting a `Preset` can go a long way toward ensuring your video works where you want it to.

HandBrake includes a number of official `Presets` that select specific settings to ensure compatibility for specific devices, the web, and for general use. When selecting one of these `Presets`, higher resolution video will be downscaled to a maximum resolution, and higher frame rates will be peak limited to a maximum frame rate. Audio and other settings may also be enforced.

Here are some examples of how `Presets` work in practice:

- When selecting one of the 720p30 `Presets`, a Source with 1080p video at 60 frames per second will be downscaled to 720p resolution and peak limited to 30 frames per second
- When selecting one of the 720p30 `Presets`, a Source with 480p video at 30 frames per second will not be scaled or peak limited
- When selecting a `Preset` that does not include surround sound, only stereo audio is encoded; the discrete surround audio is dropped
- When selecting a `Preset` that includes surround sound, stereo audio is encoded and surround audio is "passed through" if possible (or encoded to a compatible format)

Select a `Preset` and explore which settings have changed. These settings will be used to make your new video.

The default `Fast 1080p30` preset is a good choice if you're just getting started. It's fast and compatible across a wide range of software and devices.

## General presets

HandBrake's General `Presets` use the [MP4 container](https://en.wikipedia.org/wiki/MPEG-4_Part_14) and are intended to be broadly compatible across a wide range of software and devices.[^high-quality-settings-less-compatible]

Each General `Preset` is named according to the quality or speed, maximum resolution, and maximum frame rate it produces.

| Preset                            | Type | Video     | Audio                            | Picture Quality | Encoding Speed | File Size      |
|-----------------------------------|------|-----------|----------------------------------|-----------------|----------------|----------------|
| Very Fast 2160p60 4K AV1          | MP4  | **AV1**   | AAC stereo                       | Average         | Very fast      | Small          |
| Very Fast 2160p60 4K HEVC         | MP4  | **H.265** | AAC stereo                       | Average         | Very fast      | Small          |
| Very Fast 1080p30                 | MP4  | H.264     | AAC stereo                       | Average         | Very fast      | Small          |
| Very Fast 720p30                  | MP4  | H.264     | AAC stereo                       | Average         | Very fast      | Small          |
| Very Fast 576p25                  | MP4  | H.264     | AAC stereo                       | Average         | Very fast      | Small          |
| Very Fast 480p30                  | MP4  | H.264     | AAC stereo                       | Average         | Very fast      | Small          |
| Fast 2160p60 4K AV1               | MP4  | **AV1**   | AAC stereo                       | Standard        | Fast           | Average        |
| Fast 2160p60 4K HEVC              | MP4  | **H.265** | AAC stereo                       | Standard        | Fast           | Average        |
| **Fast 1080p30**                  | MP4  | H.264     | AAC stereo                       | Standard        | Fast           | Average        |
| Fast 720p30                       | MP4  | H.264     | AAC stereo                       | Standard        | Fast           | Average        |
| Fast 576p25                       | MP4  | H.264     | AAC stereo                       | Standard        | Fast           | Average        |
| Fast 480p30                       | MP4  | H.264     | AAC stereo                       | Standard        | Fast           | Average        |
| HQ 2160p60 4K AV1 Surround        | MP4  | **AV1**   | AAC stereo; Dolby Digital (AC-3) | High            | Slow           | Large          |
| HQ 2160p60 4K HEVC Surround       | MP4  | **H.265** | AAC stereo; Dolby Digital (AC-3) | High            | Slow           | Large          |
| HQ 1080p30 Surround               | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | High            | Slow           | Large          |
| HQ 720p30 Surround                | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | High            | Slow           | Large          |
| HQ 576p25 Surround                | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | High            | Slow           | Large          |
| HQ 480p30 Surround                | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | High            | Slow           | Large          |
| Super HQ 2160p60 4K AV1 Surround  | MP4  | **AV1**   | AAC stereo; Dolby Digital (AC-3) | Super High      | **Very slow**  | **Very large** |
| Super HQ 2160p60 4K HEVC Surround | MP4  | **H.265** | AAC stereo; Dolby Digital (AC-3) | Super High      | **Very slow**  | **Very large** |
| Super HQ 1080p30 Surround         | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | Super high      | **Very slow**  | **Very large** |
| Super HQ 720p30 Surround          | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | Super high      | **Very slow**  | **Very large** |
| Super HQ 576p25 Surround          | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | Super high      | **Very slow**  | **Very large** |
| Super HQ 480p30 Surround          | MP4  | H.264     | AAC stereo; Dolby Digital (AC-3) | Super high      | **Very slow**  | **Very large** |

## Web presets

HandBrake's Web `Presets` use the broadly compatible [MP4 container](https://en.wikipedia.org/wiki/MPEG-4_Part_14) and are tailored for sharing videos on the Internet.

Creator `Presets` produce videos suitable for uploading to video hosting services such as [Vimeo](https://vimeo.com/) and [YouTube](https://www.youtube.com/).[^video-hosting-services] These `Presets` generally produce higher quality audio and video to reduce generational loss commonly accrued during re-encoding into multiple formats and resolutions by video hosting services.

Social `Presets` are designed to guarantee video up to a certain duration will produce a file smaller than a specific size for sharing with online social communities such as [Discord](https://discordapp.com/).[^social-services] The maximum `Source` duration and target file size are part of each `Preset` name.

| Preset                              | Type | Video | Audio      | Picture Quality   | Encoding Speed | File Size         |
|-------------------------------------|------|-------|------------|-------------------|----------------|-------------------|
| Creator 2160p60 4K                  | MP4  | H.264 | AAC stereo | High              | Medium         |             Large |
| Creator 1440p60 2.5K                | MP4  | H.264 | AAC stereo | High              | Medium         |             Large |
| Creator 1080p60                     | MP4  | H.264 | AAC stereo | High              | Medium         |             Large |
| Creator 720p60                      | MP4  | H.264 | AAC stereo | High              | Medium         |             Large |
| Social 25 MB 30 Seconds 1080p60     | MP4  | H.264 | AAC stereo | Depends on source | Medium         |     25 MB or less |
| Social 25 MB 1 Minute 720p60        | MP4  | H.264 | AAC stereo | Depends on source | Medium         |     25 MB or less |
| Social 25 MB 2 Minutes 540p60       | MP4  | H.264 | AAC stereo | Depends on source | Medium         |     25 MB or less |
| Social 25 MB 5 Minutes 360p60       | MP4  | H.264 | AAC stereo | Depends on source | Medium         |     25 MB or less |
| Social 10 MB 30 Seconds 720p60      | MP4  | H.264 | AAC stereo | Depends on source | Medium         |     10 MB or less |
| Social 10 MB 1 Minute 540p60        | MP4  | H.264 | AAC stereo | Depends on source | Medium         |     10 MB or less |
| Social 10 MB 2 Minutes 360p60       | MP4  | H.264 | AAC stereo | Depends on source | Medium         |     10 MB or less |

## Devices presets

HandBrake's Devices `Presets` target specific devices and classes of devices, such as mobile phones, tablets, TV media players, and game consoles.

Most Devices `Presets` use the broadly compatible [MP4 container](https://en.wikipedia.org/wiki/MPEG-4_Part_14), while a select few use the [Matroska Multimedia Container](https://en.wikipedia.org/wiki/Matroska) to support advanced features such as [Ultra HD 4K resolution](https://en.wikipedia.org/wiki/4K_resolution) and additional audio types compatible with target devices.

Each Devices `Preset` is named according to the device name or class, maximum resolution, and maximum frame rate it produces.

| Preset                               | Type    | Video     | Audio                            | Encoding Speed |
|--------------------------------------|---------|-----------|----------------------------------|----------------|
| Amazon Fire 2160p60 4K HEVC Surround | MP4     | **H.265** | AAC stereo; Dolby Digital (AC-3) | Slow           |
| Amazon Fire 1080p30 Surround         | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Amazon Fire 720p30 Surround          | MP4     | H.264     | AAC stereo                       | Medium         |
| Android 1080p30                      | MP4     | H.264     | AAC stereo                       | Medium         |
| Android 720p30                       | MP4     | H.264     | AAC stereo                       | Medium         |
| Android 576p25                       | MP4     | H.264     | AAC stereo                       | Medium         |
| Android 480p30                       | MP4     | H.264     | AAC stereo                       | Medium         |
| Apple 2160p60 4K HEVC Surround       | MP4     | **H.265** | AAC stereo; Dolby Digital (AC-3) | Slow           |
| Apple 1080p60 Surround               | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Apple 1080p30 Surround               | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Apple 720p30 Surround                | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Apple 540p30 Surround                | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Chromecast 2160p60 4K HEVC Surround  | MP4     | **H.265** | AAC stereo; Dolby Digital (AC-3) | Slow           |
| Chromecast 1080p60 Surround          | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Chromecast 1080p30 Surround          | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Playstation 2160p60 4K Surround      | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Slow           |
| Playstation 1080p30 Surround         | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Playstation 720p30                   | MP4     | H.264     | AAC stereo                       | Medium         |
| Playstation 540p30                   | MP4     | H.264     | AAC stereo                       | Medium         |
| Roku 2160p60 4K HEVC Surround        | **MKV** | **H.265** | AAC stereo; AAC, Dolby Digital (AC-3), Dolby Digital Plus (E-AC-3), DTS, or MP3 | Slow |
| Roku 1080p30 Surround                | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Roku 720p30 Surround                 | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |
| Roku 576p25                          | MP4     | H.264     | AAC stereo                       | Medium         |
| Roku 480p30                          | MP4     | H.264     | AAC stereo                       | Medium         |
| Xbox 1080p30 Surround                | MP4     | H.264     | AAC stereo; Dolby Digital (AC-3) | Medium         |

## Matroska presets

HandBrake's Matroska `Presets` target software and devices supporting the [Matroska Multimedia Container](https://en.wikipedia.org/wiki/Matroska). MKV files support virtually all video and audio types, including many that the [MP4 container](https://en.wikipedia.org/wiki/MPEG-4_Part_14) does not.

Each Matroska `Preset` is named according to the video type, maximum resolution, and maximum frame rate it produces.

| Preset               | Type | Video | Audio         | Encoding Speed |
|----------------------|------|-------|---------------|----------------|
| AV1 MKV 2160p60 4K   | MKV  | AV1   | AAC stereo    | **Slow**       |
| H.265 MKV 2160p60 4K | MKV  | H.265 | AAC stereo    | **Slow**       |
| H.265 MKV 1080p30    | MKV  | H.265 | AAC stereo    | **Slow**       |
| H.265 MKV 720p30     | MKV  | H.265 | AAC stereo    | **Slow**       |
| H.265 MKV 576p25     | MKV  | H.265 | AAC stereo    | **Slow**       |
| H.265 MKV 480p30     | MKV  | H.265 | AAC stereo    | **Slow**       |
| H.264 MKV 2160p60 4K | MKV  | H.264 | AAC stereo    | Standard       |
| H.264 MKV 1080p30    | MKV  | H.264 | AAC stereo    | Standard       |
| H.264 MKV 720p30     | MKV  | H.264 | AAC stereo    | Standard       |
| H.264 MKV 576p25     | MKV  | H.264 | AAC stereo    | Standard       |
| H.264 MKV 480p30     | MKV  | H.264 | AAC stereo    | Standard       |
| VP9 MKV 2160p60 4K   | MKV  | VP9   | Opus stereo   | **Ultra slow** |
| VP9 MKV 1080p30      | MKV  | VP9   | Opus stereo   | **Ultra slow** |
| VP9 MKV 720p30       | MKV  | VP9   | Opus stereo   | **Ultra slow** |
| VP9 MKV 576p25       | MKV  | VP9   | Opus stereo   | **Ultra slow** |
| VP9 MKV 480p30       | MKV  | VP9   | Opus stereo   | **Ultra slow** |

## Hardware presets

HandBrake's Hardware `Presets` encode video using dedicated media engines provided by modern graphics hardware, and are optimized for maximum encoding speed.

More information on specific hardware encoders:

- [Intel Quick Sync Video (QSV)](video-qsv.markdown)
- [NVIDIA NVENC](video-nvenc.markdown)
- [AMD VCN](video-vcn.markdown)
- [Microsoft Media Foundation (MF)](video-mediafoundation.markdown)
  - For Windows on ARM devices such as Qualcomm Snapdragon

HandBrake will disable any Hardware `Preset` where the associated hardware and software drivers are not detected, or are outdated.

| Preset                              | Type | Video | Audio       | Encoding Speed |
|-------------------------------------|------|-------|-------------|----------------|
| AV1 NVENC 2160p 4K                  | MP4  | AV1   | AAC stereo  | Very Fast      |
| AV1 QSV 2160p 4K                    | MP4  | AV1   | AAC stereo  | Very Fast      |
| AV1 VCN 2160p 4K                    | MP4  | AV1   | AAC stereo  | Very Fast      |
| H.265 NVENC 2160p 4K                | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 NVENC 1080p                   | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 QSV 2160p 4K                  | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 QSV 1080p                     | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 VCN 2160p 4K                  | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 VCN 1080p                     | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 MF 2160p 4K                   | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 MF 1080p                      | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 Apple VideoToolbox 2160p 4K   | MP4  | H.265 | AAC stereo  | Very Fast      |
| H.265 Apple VideoToolbox 1080p      | MP4  | H.265 | AAC stereo  | Very Fast      |
| VP9 QSV 1080p30                     | MKV  | VP9   | Opus stereo | Very Fast      |

## Professional presets

HandBrake's Professional presets are suited for professional video editing and archival workflows. These presets typically create files much larger than most compressed sources and are not suitable for general use.

Production Standard and Max `Presets` create mastering grade, short GOP, constant frame rate video with high bit rate audio. Suitable for 8-bit 4:2:0 workflows where the wide compatibility provided by H.264 video and AAC stereo audio in an MP4 container is desired.

Production DNxHR and ProRes `Presets` create mastering grade, intra-frame, constant frame rate video with lossless audio. Suitable for up to 10-bit 4:2:2 workflows where visually lossless intermediate/mezzanine formats are supported. ProRes additionally supports hardware accelerated encoding on Apple Macs.

Production Proxy `Presets` create fast to encode, intra-frame video limited to one-quarter the desired primary editing resolution. Choose the proxy preset that most closely matches your primary editing preset, at the desired resolution reduction.

Preservation `Presets` create lossless video with unaltered or lossless source audio, targeting long-term professional archival standards.

| Preset                        | Type | Video  | Audio           | Max Resolution | Depth / Chroma | Picture Quality     | Frame Types | GOP Size | Encoding Speed    | File Size |
|-------------------------------|------|--------|-----------------|----------------|----------------|---------------------|-------------|----------|-------------------|-----------|
| Production Max                | MP4  | H.264  | AAC stereo      | Unlimited      |  8-bit 4:2:0   | HQ Master           | I-/P-frame  | 1-12     | Depends on source | Gigantic  |
| Production Standard           | MP4  | H.264  | AAC stereo      | Unlimited      |  8-bit 4:2:0   | Standard Master     | I-/P-frame  | 1-12     | Depends on source | Huge      |
| Production Proxy 1080p        | MP4  | H.264  | AAC stereo      | 1/4 2160p 4K   |  8-bit 4:2:0   | Proxy               | Intra-frame | 1        | Fast              | Average   |
| Production Proxy 540p         | MP4  | H.264  | AAC stereo      | 1/4 1080p HD   |  8-bit 4:2:0   | Proxy               | Intra-frame | 1        | Very Fast         | Small     |
| Production DNxHR HQX          | MOV  | DNxHR  | PCM             | Unlimited      | 10-bit 4:2:2   | HQ Master           | Intra-frame | 1        | Medium            | Gigantic  |
| Production DNxHR SQ           | MOV  | DNxHR  | PCM             | Unlimited      |  8-bit 4:2:2   | Standard Master     | Intra-frame | 1        | Medium            | Gigantic  |
| Production DNxHR Proxy 2160p  | MOV  | DNxHR  | PCM             | 1/4 4320p 8K   |  8-bit 4:2:2   | Proxy               | Intra-frame | 1        | Medium            | Large     |
| Production DNxHR Proxy 1080p  | MOV  | DNxHR  | PCM             | 1/4 2160p 4K   |  8-bit 4:2:2   | Proxy               | Intra-frame | 1        | Fast              | Average   |
| Production DNxHR Proxy 540p   | MOV  | DNxHR  | PCM             | 1/4 1080p HD   |  8-bit 4:2:2   | Proxy               | Intra-frame | 1        | Very Fast         | Small     |
| Production ProRes 422 HQ      | MOV  | ProRes | PCM             | Unlimited      | 10-bit 4:2:2   | HQ Master           | Intra-frame | 1        | Medium            | Gigantic  |
| Production ProRes 422         | MOV  | ProRes | PCM             | Unlimited      | 10-bit 4:2:2   | Standard Master     | Intra-frame | 1        | Medium            | Gigantic  |
| Production ProRes 422 LT      | MOV  | ProRes | PCM             | Unlimited      | 10-bit 4:2:2   | Reduced Size Master | Intra-frame | 1        | Medium            | Huge      |
| Production ProRes Proxy 2160p | MOV  | ProRes | PCM             | 1/4 4320p 8K   | 10-bit 4:2:2   | Proxy               | Intra-frame | 1        | Medium            | Large     |
| Production ProRes Proxy 1080p | MOV  | ProRes | PCM             | 1/4 2160p 4K   | 10-bit 4:2:2   | Proxy               | Intra-frame | 1        | Fast              | Average   |
| Production ProRes Proxy 540p  | MOV  | ProRes | PCM             | 1/4 1080p HD   | 10-bit 4:2:2   | Proxy               | Intra-frame | 1        | Very Fast         | Small     |
| Preservation FFV1             | MKV  | FFV1   | Source passthru | Unlimited      | Source         | Lossless            |             |          | Depends on source | Gigantic  |
| Preservation FFV1 FLAC        | MKV  | FFV1   | FLAC            | Unlimited      | Source         | Lossless            |             |          | Depends on source | Gigantic  |
| Preservation FFV1 PCM         | MKV  | FFV1   | PCM             | Unlimited      | Source         | Lossless            |             |          | Depends on source | Gigantic  |

## Deprecated or removed presets

From time to time, official `Presets` may be deprecated or removed. These and suitable replacements, if available, are listed here.

The Production presets category was renamed Professional in HandBrake 1.8.0.

### Legacy Web presets

| Preset                          | Similar Preset                      | Notes                                                                                                  |
|---------------------------------|-------------------------------------|--------------------------------------------------------------------------------------------------------|
| Discord Tiny 5 Minutes 240p30   | Web > Social 25 MB 5 Minutes 360p60 | Reduce resolution and bit rate as needed to accommodate longer durations and/or file size constraints. |
| Email 25 MB 3 Minutes 720p30    | Web > Social 25 MB 2 Minutes 540p60 | Web > Social 25 MB 1 Minute 720p60 or Web > Social 25 MB 5 Minutes 360p60 may also be suitable.        |
| Email 25 MB 5 Minutes 480p30    | Web > Social 25 MB 5 Minutes 360p60 |                                                                                                        |
| Email 25 MB 10 Minutes 288p30   | Web > Social 25 MB 5 Minutes 360p60 | Reduce resolution and bit rate as needed to accommodate longer durations and/or file size constraints. |
| Social 100 MB 5 Minutes 1080p30 | Web > Social 25 MB 1 Minute 720p60  | Web > Social 25 MB 30 Seconds 1080p60 or Web > Social 25 MB 2 Minutes 540p60 may also be suitable.     |
| Social 50 MB 5 Minutes 720p30   | Web > Social 25 MB 2 Minutes 540p60 | Web > Social 25 MB 1 Minute 720p60 or Web > Social 25 MB 5 Minutes 360p60 may also be suitable.        |
| Social 50 MB 10 Minutes 480p30  | Web > Social 25 MB 5 Minutes 360p60 |                                                                                                        |
| Social 8 MB 3 Minutes 360p30    | Web > Social 25 MB 5 Minutes 360p60 | Reduce resolution and bit rate as needed to accommodate longer durations and/or file size constraints. |
| Vimeo YouTube 720p30            | Web > Creator 720p60                |                                                                                                        |

As of HandBrake 1.6.0, the Vimeo YouTube HQ `Presets` have been renamed Creator, the Gmail `Presets` have been renamed Email 25 MB, and the Discord `Presets` have been renamed Social.

As of HandBrake 1.7.0, the Email 25 MB `Presets` have been superseded by the Social 25 MB `Presets`, which for shorter durations produce higher quality video at up to 60 frames per second.

### Legacy Devices presets

| Preset                       | Similar Preset                   | Notes                                                                                           |
|------------------------------|----------------------------------|-------------------------------------------------------------------------------------------------|
| Apple 240p30                 | None                             | Obsolete.                                                                                       |
| Windows Mobile 1080p30       | General > Fast 1080p30           | Later Windows Mobile and Windows Phone devices, and Windows 10 Mobile devices.                  |
| Windows Mobile 720p30        | General > Fast 720p30            | Add vbv-bufsize=10000:vbv-maxrate=10000 to the additional encoder options for older devices.    |
| Windows Mobile 540p30        | General > Fast 480p30            | Add vbv-bufsize=4000:vbv-maxrate=4000 to the additional encoder options for older devices.      |
| Windows Mobile 480p30        | General > Fast 480p30            | Add vbv-bufsize=2000:vbv-maxrate=2000 to the additional encoder options for older devices.      |
| Xbox Legacy 1080p30 Surround | Devices > Apple 1080p30 Surround | Disable anamorphic, dimensions must be evenly divisible by 8, video must be H.264 Main Profile. |

### Legacy Matroska presets

| Preset          | Similar Preset    | Notes                                                                 |
|-----------------|-------------------|-----------------------------------------------------------------------|
| VP8 MKV 1080p30 | None              | Obsolete. AV1 is the successor to VP9, which is the successor to VP8. |
| VP8 MKV 720p30  | None              | Obsolete. AV1 is the successor to VP9, which is the successor to VP8. |
| VP8 MKV 576p30  | None              | Obsolete. AV1 is the successor to VP9, which is the successor to VP8. |
| VP8 MKV 480p30  | None              | Obsolete. AV1 is the successor to VP9, which is the successor to VP8. |

As of HandBrake 1.6.0, all 2160p60 presets have been renamed 2160p60 4K.

### Legacy 0.10.x presets

| Preset              | Similar Preset                   | Notes                                                                                                                                   |
|---------------------|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Normal              | General > Fast 1080p30           | Decomb filter, peak limited to 30 FPS, slightly decreased video bit rate, improved motion quality, foreign audio search.                |
| High Profile        | General > HQ 1080p30 Surround    | Peak limited to 30 FPS, reduced video bit rate spikes, foreign audio search.                                                            |
| Universal           | None                             | General > Fast 576p25/480p30 may be suitable replacements where compatibility with ancient devices and surround sound are not required. |
| iPod                | None                             | Obsolete.                                                                                                                               |
| iPhone & iPod touch | Devices > Apple 540p30 Surround  | Decomb filter, slightly increased video bit rate, surround sound, foreign audio search.                                                 |
| iPad                | Devices > Apple 720p30 Surround  | Decomb filter, slightly decreased video bit rate, surround sound, foreign audio search.                                                 |
| AppleTV             | Devices > Apple 540p30 Surround  | Decomb filter, foreign audio search.                                                                                                    |
| AppleTV 2           | Devices > Apple 720p30 Surround  | Decomb filter, slightly decreased video bit rate, foreign audio search.                                                                 |
| AppleTV 3           | Devices > Apple 1080p30 Surround | Decomb filter, slightly decreased video bit rate, foreign audio search.                                                                 |
| Android             | Devices > Android 576p25/480p30  | Decomb filter, peak limited to 25 FPS (Android 576p25 only), slightly increased video bit rate, foreign audio search, chapter markers.  |
| Android Tablet      | Devices > Android 720p30         | Decomb filter, slightly increased video bit rate, foreign audio search, chapter markers.                                                |
| Windows Phone 8     | None                             | Obsolete.                                                                                                                               |

[^high-quality-settings-less-compatible]: Higher quality General `Presets` may include settings that are incompatible with older or slower devices.

[^video-hosting-services]: Creator presets are designed and tested to meet these specific services' video guidelines. Compatibility with other services is possible, but neither tested nor guaranteed.

[^social-services]: Social presets are designed and tested to meet these specific services' video guidelines. Compatibility with other services is possible, but neither tested nor guaranteed.
