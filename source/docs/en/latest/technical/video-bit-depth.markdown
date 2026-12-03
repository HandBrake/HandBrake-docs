---
Type:            article
Title:           10 and 12bit encoding.
Project:         HandBrake
Project_URL:     https://handbrake.fr/
Project_Version: Latest
Language:        English
Language_Code:   en
Authors:         [ Scott (s55), Anton Kesy <anton.kesy@intel.com> ]
Copyright:       2026 HandBrake Team
License:         Creative Commons Attribution-ShareAlike 4.0 International
License_Abbr:    CC BY-SA 4.0
License_URL:     https://handbrake.fr/docs/license.html
---

10 and 12-bit encoding 
===================

## Supported Encoders

The follow encoders support higher than 8-bit.

| Encoder                |
|------------------------|
| x264                   |
| x265                   |
| Intel Quick Sync Video |
| Nvidia NVEnc           |
| Apple Video Toolbox    |
| SVT-AV1                |
| VP9                    |
| FFV1                   |

Please note, you must select a "10-bit" or "12-bit" encoder from the "Video Encoder" dropdown on the "Video" tab to enable this feature.
For hardware encoders, the option will only be shown if the system supports it. 
