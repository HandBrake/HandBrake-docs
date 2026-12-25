---
Type:            article
State:           [ obsolete ]
Title:           Troubleshooting common issues
Project:         HandBrake
Project_URL:     https://handbrake.fr/
Project_Version: 1.11.0
Language:        English
Language_Code:   en
Authors:         [ Bradley Sepos <bradley@bradleysepos.com> (BradleyS) ]
Copyright:       2026 HandBrake Team
License:         Creative Commons Attribution-ShareAlike 4.0 International
License_Abbr:    CC BY-SA 4.0
License_URL:     https://handbrake.fr/docs/license.html
---

Troubleshooting common issues
=============================

<!-- .system-linux -->

## HandBrake for Linux

### Cannot find HandBrake executable

The HandBrake graphical interface executable is `ghb`. Simply launch your terminal application and type `ghb` followed by the return key.

Please consult your distribution's documentation for how to add HandBrake to your application launcher.

### General troubleshooting

Try each of the following steps until HandBrake is working again.

1. Make sure you have official HandBrake and not a broken third-party build; see [Where to get HandBrake](../get-handbrake/where-to-get-handbrake.markdown)
2. Restart your computer
3. Delete your HandBrake configuration data and presets (replace username with your own)
    - /home/username/.config/ghb
4. Install/reinstall the latest version of HandBrake; see [Downloading and installing HandBrake](../get-handbrake/download-and-install.markdown)

If the above does not solve your issue, someone may be able to help via HandBrake's [Community support](community-support.markdown) channels.

<!-- /.system-linux -->
<!-- .system-macos -->

## HandBrake for Mac

### HandBrake does not launch

*HandBrake releases since version 1.1.0 are signed with an Apple Developer Certificate. These instructions are only applicable to [snapshot builds](https://github.com/HandBrake/handbrake-snapshots/releases/tag/win)[^snapshot-builds].*

Unlike HandBrake releases, HandBrake snapshot builds are not code signed using an Apple Developer Certificate. The first time you attempt to launch a HandBrake snapshot or snapshot build, your Mac may present this message to you[^gatekeeper-disabled]:

![Mac Gatekeeper message](../../images/mac/gatekeeper-message-1.1.0.png "Gatekeeper may present this message when launching a HandBrake snapshot build for the first time.")

Select `OK` to dismiss the Gatekeeper message, then hold down the `Control` key and select the HandBrake icon to bring up the shortcut menu. Select `Open` and your Mac will ask whether you are certain you wish to open HandBrake. Confirm that you want to trust HandBrake by again selecting `Open`.[^gatekeeper-instructions]

![Opening HandBrake using Finder's shortcut menu](../../images/mac/shortcut-menu-open-1.1.0.png "Launching HandBrake using the Open option in the Finder's shortcut menu will bypass the initial Gatekeeper message.")

![Gatekeeper message with Open option](../../images/mac/gatekeeper-message-quarantine-1.1.0.png "Gatekeeper may also present this message when launching HandBrake for the first time. Selecting Open will tell Gatekeeper to trust HandBrake.")

Now HandBrake is up and running. You should not have to repeat this process in the near future.

### General troubleshooting

Try each of the following steps until HandBrake is working again.

1. Restart your computer
2. Delete your HandBrake configuration data and presets (replace `Username` with your user name)
    - /Users/Username/Library/Containers/fr.handbrake.HandBrake/Data/Library/Application Support/HandBrake/
    - /Users/Username/Library/Application Support/HandBrake
3. Install/reinstall the latest version of HandBrake; see [Downloading and installing HandBrake](../get-handbrake/download-and-install.markdown)

If the above does not solve your issue, someone may be able to help via HandBrake's [Community support](community-support.markdown) channels.

<!-- /.system-macos -->
<!-- .system-windows -->

## HandBrake for Windows

### Downloading Microsoft .NET Core

- [Microsoft .NET Core 10.0.x](https://dotnet.microsoft.com/download/dotnet/10.0/runtime) 
  - Please make sure to download the "Desktop Runtime" under the "run desktop apps" section of the page.
  - Download the "x64" version for Intel or AMD based systems.
  - Download the "Arm64" for ARM based devices running Windows. 


### General troubleshooting

Try each of the following steps until HandBrake is working again.

1. Restart your computer
2. Make sure you have the latest version of .NET Desktop Runtime installed for your system. 
3. Delete your HandBrake configuration data and presets (replace username with your own)
    - C:\Users\username\AppData\Roaming\HandBrake
    - C:\Users\username\AppData\Local\HandBrake
4. Install/reinstall the latest version of HandBrake; see [Downloading and installing HandBrake](../get-handbrake/download-and-install.markdown)

If the above does not solve your issue, someone may be able to help via HandBrake's [Community support](community-support.markdown) channels.

<!-- /.system-windows -->

[^snapshot-builds]: Snapshot builds are based on HandBrake's latest development code, including new and experimental features that may be unstable or significantly different than the latest release version. Although everyone is welcome to try them, snapshot builds are best suited for experienced users and developers.

[^gatekeeper-disabled]: If Gatekeeper is disabled on your Mac, you may not see this message.

[^gatekeeper-instructions]: These instructions are taken directly from Apple's Gatekeeper support documents. You can learn more about Gatekeeper [here](https://support.apple.com/en-us/HT202491)
