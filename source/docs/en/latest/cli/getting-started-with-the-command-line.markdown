---
Type:            article
Title:           CLI Options
Project:         HandBrake
Project_URL:     https://handbrake.fr/
Project_Version: Latest
Language:        English
Language_Code:   en
Authors:         [ Bradley Sepos <bradley@bradleysepos.com> (BradleyS), Scott (s55) ]
Copyright:       2026 HandBrake Team
License:         Creative Commons Attribution-ShareAlike 4.0 International
License_Abbr:    CC BY-SA 4.0
License_URL:     https://handbrake.fr/docs/license.html
---

Getting started with the command line
=====================================

*This article discusses terminal applications and HandBrake's text-based command line interface (CLI). To instead get started with the main HandBrake app which has a normal, point-and-click graphical user interface (GUI), see [Quick start](../introduction/quick-start.markdown) or visit the [Table of contents](../table-of-contents.markdown) for more choices.*

## Opening the terminal application

<!-- .system-linux -->

On Linux desktop environments, launch the Terminal application by pressing the key command combination `Ctrl` + `Alt` + `T`. Other methods include launching the Terminal application from the Applications or Activities menu or search function.

<!-- /.system-linux -->
<!-- .system-macos -->

On macOS, launch the Terminal application by opening the Applications folder using the Finder, navigating to the Utilities folder, and opening Terminal. You can also search for Terminal using Spotlight.

<!-- /.system-macos -->
<!-- .system-windows -->

On Windows, launch Windows Terminal by opening the Start Menu and choosing the Terminal application. You can instead use Command Prompt or Windows PowerShell if you prefer them or are running an older version of Windows without Windows Terminal. You can also search for these applications from the Start Menu or Taskbar search box.

<!-- /.system-windows -->

## Useful terminal commands

| Command          | Platform     | Action                                                                                  |
|------------------|--------------|-----------------------------------------------------------------------------------------|
| `pwd`            | macOS, Linux | Show the path of the current directory (Windows displays the path in the prompt itself) |
| `ls`             | macOS, Linux | List the contents of the current directory/folder                                       |
| `dir`            | Windows      | List the contents of the current directory/folder                                       |
| `cd <directory>` | Any          | Change to the specified directory/folder                                                |
| `cd ..`          | Any          | Change to the parent directory/folder (move up one level)                               |

## Running HandBrake CLI

To run the HandBrake CLI by its name `HandBrakeCLI`, it must be installed to a location in your system `PATH`.

If you do not have the HandBrake CLI installed this way, you can still run it in one of the following ways.

Suppose you downloaded and extracted the HandBrake CLI to the `Downloads` directory within your home directory. In this scenario, you could either:

- Run it by its full path, e.g., `~/Downloads/HandBrakeCLI` (Linux/macOS) or `C:\Users\{username}\Downloads\HandBrakeCLI` (Windows).
- First change into the directory where it resides, e.g., `cd ~/Downloads` (Linux/macOS) or `cd C:\Users\{username}\Downloads` (Windows), and then run it with the dot directory prefix, e.g., `./HandBrakeCLI` (Linux/macOS) or `.\HandBrakeCLI` (Windows).

## Useful HandBrake CLI parameters

| Parameter             | Value                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------------|
| `-i` or `--input`     | Source path to the video you want to open as input                                        |
| `-o` or `--output`    | Destination path to the new video file you want to create                                 |
| `-f` or `--format`    | Container format to hold the video and audio (affects compatibility)                      |
| `-e` or `--encoder`   | Video encoder you want to use (affects compression and compatibility)                     |
| `-q` or `--quality`   | Video quality (range depends on chosen encoder, affects quality and compatibility)        |
| `-E` or `--aencoder`  | Audio encoder you want to use (affects compression and compatibility)                     |
| `-B` or `--ab`        | Audio bit rate (range depends on chosen encoder, affects quality and compatibility)       |
| `-6` or `--mixdown`   | Audio number of channels mixdown, e.g., stereo (affects compatibility)                    |
| `--preset-import-gui` | None; makes the graphical interface app (must be installed) presets available to the CLI  |
| `-Z` or `--preset`    | Name of preset to use for all settings (some can be overriden with additional parameters) |

To read the full list of available parameters, see [Command line reference](command-line-reference.markdown) or run `HandBrakeCLI --help` (Linux/macOS) or `HandBrake.exe --help` (Windows).

## Commands for creating videos

This section runs the HandBrake CLI by its name `HandBrakeCLI`. If you have not installed it to your system `PATH`, follow the above instructions for running HandBrake CLI and prepend any directory prefix as necessary.

### Example MP4 container with H.264 video and AAC stereo audio

```
# Linux/macOS
HandBrakeCLI -i "~/Movies/my-source-video.mov" -e x264 -q 22.0 -E aac -B 160 --mixdown stereo -o "~/Movies/my-converted-video.mp4"

# Windows
HandBrakeCLI -i "C:\Users\<username>\Videos\my-source-video.mov" -e x264 -q 22.0 -E aac -B 160 --mixdown stereo -o "C:\Users\<username>\Videos\my-converted-video.mp4"
```

### Example MKV container with AV1 video and Opus stereo audio

```
# Linux/macOS
HandBrakeCLI -i "~/Movies/my-source-video.mov" -e svt_av1_10bit -q 34.5 -E opus -B 160 --mixdown stereo -o "~/Movies/my-converted-video.mkv"

# Windows
HandBrakeCLI -i "C:\Users\<username>\Videos\my-source-video.mov" -e svt_av1_10bit -q 34.5 -E opus -B 160 --mixdown stereo -o "C:\Users\<username>\Videos\my-converted-video.mkv"
```

### Example using the graphical interface app presets

*The HandBrake graphical user interface (GUI) application must be installed for these commands to work.*

```
# Linux/macOS
HandBrakeCLI -i "~/Movies/my-source-video.mov" --preset-import-gui --preset "HQ 2160p60 4K AV1 Surround" -o "~/Movies/my-converted-video.mp4"

# Windows
HandBrakeCLI -i "C:\Users\<username>\Videos\my-source-video.mov" --preset-import-gui --preset "HQ 2160p60 4K AV1 Surround" -o "C:\Users\<username>\Videos\my-converted-video.mp4"
```
