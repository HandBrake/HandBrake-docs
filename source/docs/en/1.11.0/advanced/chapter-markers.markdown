---
Type:            article
State:           [ obsolete ]
Title:           Chapter Markers
Project:         HandBrake
Project_URL:     https://handbrake.fr/
Project_Version: 1.11.0
Language:        English
Language_Code:   en
Authors:         [ Scott (s55) ]
Copyright:       2026 HandBrake Team
License:         Creative Commons Attribution-ShareAlike 4.0 International
License_Abbr:    CC BY-SA 4.0
License_URL:     https://handbrake.fr/docs/license.html
---

Chapter Markers
===============

## Chapters

HandBrake can copy chapter markers from your source to the MP4, MKV, or WebM output file.

In HandBrake, if you click on the Chapters tab, you'll see a list of detected chapters. HandBrake will automatically generate chapter names in the following format:  "Chapter n" where n is the chapter number.

![Chapters Tab](../../images/windows/chapters-1.8.0.png "Chapters Tab")

## Renaming chapters

If you wish, you can rename these by simply altering the names shown in the chapters tab.

For Windows and macOS users, you can also import or export the set of chapter markers. HandBrake supports importing of CSV (Comma Separated Value) files.

Click the Import button to choose a CSV file. The file must be in the following format:

```
1,Chapter Name
2,Chapter 2 Name
3,Chapter 3 Name
....
```

Finally, you can export the current chapter list to CSV format by clicking the 'export' button.

For Linux users you can export and import XML files only at present. To create a template for importing, simply export the current state.

## Sources without chapters

Unfortunately, HandBrake can not currently add chapter markers if they did not already exist in the source.
