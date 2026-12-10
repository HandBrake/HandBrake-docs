---
Type:            article
Title:           Intel Quick Sync Video
Project:         HandBrake
Project_URL:     https://handbrake.fr/
Project_Version: Latest
Language:        English
Language_Code:   en
Authors:         [ Bradley Sepos <bradley@bradleysepos.com> (BradleyS), Scott (s55), Anton Kesy <anton.kesy@intel.com> ]
Copyright:       2026 HandBrake Team
License:         Creative Commons Attribution-ShareAlike 4.0 International
License_Abbr:    CC BY-SA 4.0
License_URL:     https://handbrake.fr/docs/license.html
---

Intel Quick Sync Video
======================

## Supported Hardware and Configurations

- 9th-generation Intel Core processor or newer with integrated Intel graphics (HD Graphics, Iris Xe, or Arc), or a discrete Intel Arc GPU.
- Windows 10 or later
    - Intel graphics driver version 31.0.x.x or later.
- Limited support is available on some modern Linux distributions.
- FreeBSD

Please note that these are not hard limits. Hardware encoding via Intel Quick Sync Video *might* work on older GPUs and older operating systems, but this is not officially supported by HandBrake.

Which encoders are available depends on your hardware. Unsupported encoders are hidden or disabled.
See [Media Capabilities Supported by Intel Hardware](https://www.intel.com/content/www/us/en/docs/onevpl/developer-reference-media-intel-hardware/1-1/overview.html) for details.

A plugin containing all required components for Intel Quick Sync Video encoding with the Flatpak distribution of HandBrake is available on the official [HandBrake website](https://handbrake.fr).

<!-- .system-linux -->

### Linux support for low power encoding mode

By default, HandBrake tries to use the "lowpower" encoding path available in QSV. For this to work, the following requirement must be met:

- HuC firmware is required on systems older than Alder Lake. See the [Intel media driver known issues and limitations](https://github.com/intel/media-driver#known-issues-and-limitations) for details.

Alternatively, you can disable low power mode by entering the following in the `Advanced Options` field on the `Video` tab:

    lowpower=0

To avoid setting this each time, save it as a new preset.

### Linux support for Intel Arc

Support for Intel Arc on Linux has complex system requirements. *Changing your system kernel or drivers can be risky, and you do so at your own risk.*

- Linux kernel 6.2 or later.
- An up-to-date Mesa package.
- HuC firmware must be enabled.
- The latest [Intel GPU firmware](https://github.com/intel-gpu/intel-gpu-firmware).

<!-- /.system-linux -->

## Enabling support

Support for the Intel Quick Sync Video encoder and decoder is enabled in preferences on the `Video` tab. If your system is not supported, the option is disabled.

On the command line, select a QSV encoder with `--encoder`, and enable QSV decoding with `--enable-qsv-decoding` (or `--enable-hw-decoding qsv`). See the [command line reference](../cli/command-line-reference.markdown).

## Presets

The following presets are available under the 'Hardware' category in the presets menu:

- AV1 QSV 2160p 4K
- H.265 QSV 2160p 4K
- H.265 QSV 1080p

These are a good starting point for configuring HandBrake to use these encoders. See [Official presets](official-presets.markdown) for details.

## Performance

HandBrake supports both QSV encoding and decoding.

Using dedicated media hardware can reduce CPU load and power consumption compared with software processing, but the difference depends on your hardware and workload. Software encoding or decoding may be faster in some cases, though it can use more CPU and power.

The CPU will still be used for:

- Video decoding (if QSV decoding is disabled, or your source is in a format the QSV hardware does not support)
- Most video filters
- Audio encoding
- HandBrake's core engine (audio/video sync, etc.)
- Subtitle handling
- Muxing

These operations all happen in parallel as the encode job progresses. As such, it is normal to see high (or even 100%) CPU utilization even when using QSV.

It is also common, particularly on older and lower-end hardware, for CPU-based operations to be a bottleneck in the hardware encoding pipeline, resulting in reduced performance. To minimize this effect, disable any video filters you do not require.

## Decoding

QSV decoding is available for the following source formats, provided your hardware supports them:

- H.264 (up to 4096x4096)
- H.265 (8-bit and 10-bit)
- AV1
- VVC

If the source is not supported, HandBrake falls back to software decoding automatically.

QSV decoding can be turned off in preferences, or on the command line with `--disable-qsv-decoding` (or `--disable-hw-decoding` to disable all hardware decoding).

## Filters

QSV's video processing (VPP) filter can run crop/scale, rotate and format conversion on the GPU. This offloads common processing from the CPU, which can improve performance when CPU-side filtering is a bottleneck and may reduce power use; the actual benefit depends on your hardware and workload. All other filters run on the CPU.

The scaling quality can be selected with the `scalingmode` option (see [Advanced options](#advanced-options)).

## Hyper Encode

On supported systems with more than one QSV media engine (Intel Deep Link), Hyper Encode uses several engines at once to increase encoding speed. It is controlled with the `hyperencode` option:

| Value      | Description                              |
|------------|------------------------------------------|
| `off`      | Do not use Hyper Encode.                 |
| `on`       | Always use Hyper Encode.                 |
| `adaptive` | Let the driver decide when to use it.    |

    hyperencode=adaptive

If your hardware does not support Hyper Encode, the option is rejected.

## Systems with multiple GPUs

If your system has more than one QSV capable adapter, HandBrake uses the adapter with the highest hardware generation by default. To select a different adapter, use the `gpu` option, or `--qsv-adapter` on the command line.

## Advanced options

The QSV hardware encoder has a limited set of advanced encoder options. Generally speaking, it is not recommended to change these parameters, as the built-in presets offer a good range of options for common uses.

When using HandBrake's graphical interface, set the options in the `Advanced Options` field on the `Video` tab in the following format:

    option1=value1:option2=value2

When using HandBrake's command line interface, set the options using the `--encopts` parameter as follows:

    --encopts="option1=value1:option2=value2"

### Available options

Options unsupported by your hardware, driver, or selected encoder or decoder are rejected.

| Option                          | Description                                                                 |
|---------------------------------|-----------------------------------------------------------------------------|
| `target-usage`, `tu`            | Speed/quality trade-off from `1` (slowest, best quality) to `7` (fastest).  |
| `gpu`                           | Index of the graphics adapter to use.                                       |
| `async-depth`                   | Number of asynchronous operations queued before synchronizing.              |
| `memory-type`                   | `system` or `video`. Where decoded frames are stored.                       |
| `scalingmode`, `vpp-sm`         | QSV scaler mode: `auto`, `lowpower` or `hq`.                                |
| `lowpower`                      | `1` or `0`. Enable or disable the low power encoding path.                  |
| `hyperencode`                   | `off`, `on` or `adaptive`. See [Hyper Encode](#hyper-encode).               |
| `palette`, `intrabc`            | `1` or `0`. Set both to `1` on supported hardware for AV1 screen-content tools, which can improve compression. |
| `ref`, `num-ref-frame`          | Number of reference frames (0-16).                                          |
| `gop-ref-dist`                  | Distance between reference frames (-1 to 32).                               |
| `keyint`, `gop-pic-size`        | Keyframe interval.                                                          |
| `b-pyramid`                     | B-pyramid mode.                                                             |
| `scenecut`                      | Scene change detection.                                                     |
| `adaptive-i`, `i-adapt`         | Adaptive I-frame placement.                                                 |
| `adaptive-b`, `b-adapt`         | Adaptive B-frame placement.                                                 |
| `lookahead`, `la`               | Enable rate control lookahead.                                              |
| `lookahead-depth`, `la-depth`   | Lookahead depth.                                                            |
| `lookahead-ds`, `la-ds`         | Lookahead downsampling.                                                     |
| `mbbrc`, `extbrc`               | Macroblock and extended bitrate control.                                    |
| `cabac`, `trellis`, `repeatpps` | H.264 entropy coding, trellis quantization and repeated PPS.                |
| `force-cqp`                     | Force constant quantizer rate control.                                      |
| `cqp-offset-i`, `-p`, `-b`      | Quantizer offsets per frame type.                                           |
| `vbv-init`, `vbv-bufsize`, `vbv-maxrate` | VBV buffer settings.                                               |
| `colorprim`, `transfer`, `colormatrix`   | Color metadata tags.                                               |
| `tff`, `bff`, `interlaced`      | Interlaced field order.                                                     |

Example:

    --encopts="target-usage=4:lookahead=1:lookahead-depth=40"
