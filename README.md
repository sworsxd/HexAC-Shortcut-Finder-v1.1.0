<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=FFFFFF&center=true&vCenter=true&width=600&height=70&lines=HEXAC;SHORTCUT+FINDER">
  <img alt="HexAC Shortcut Finder" src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=111111&center=true&vCenter=true&width=600&height=70&lines=HEXAC;SHORTCUT+FINDER">
</picture>

A read-only Windows utility that finds shortcuts pointing somewhere they should not, and inspects the files behind them.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-111111?style=flat-square)
![Language](https://img.shields.io/badge/C%2B%2B-111111?style=flat-square&logo=cplusplus&logoColor=white)
![UI](https://img.shields.io/badge/UI-Direct2D-111111?style=flat-square)
![Architecture](https://img.shields.io/badge/arch-x64-111111?style=flat-square)
![Access](https://img.shields.io/badge/files-read--only-111111?style=flat-square)

<br>

<a href="assets/showcase.mp4"><img src="docs/screenshots/preview.jpg" alt="Watch the HexAC showcase video" width="760"></a>

<sub>Click the image to watch the showcase.</sub>

</div>

## Overview

A shortcut can carry the name and icon of a familiar program while launching something else, for example a "Spotify" shortcut whose target is a randomly named `.7y` file that is really a DLL. HexAC compares every shortcut with its target, scores what does not match and reads the target's content. Two more views look for suspicious files that have no shortcut and analyze any single file you drop in.

## Features

**Scanner**
- Checks shortcuts on the desktop, in the Start menus, in Quick Launch and among the taskbar pins
- Lists each finding with its points, such as a name mismatch or an icon taken from another file
- Inspects the target file's content for remote loading and memory-write chains
- Sorts results into Cheat, Threat, Suspicious, Broken and Clean, with one-click filters
- Opens the shortcut or its target in Explorer, or copies the path

**Files**
- Finds unusual extensions such as `.7y`, random names, hidden files, loose scripts and executables
- Searches Desktop, Downloads, Documents, Startup, AppData and ProgramData
- Ranks the candidates and inspects the strongest ones
- Copies the full report to the clipboard

**Analyzer**
- Accepts any file by drag and drop or **Open File**
- Shows format, size, entropy, SHA-256, PE imports, observed behaviors and notable strings
- Decodes Base64, hex, single-byte XOR, ROT13, escape sequences and UTF-16 layers
- Reports unreadable content as unknown instead of guessing

## Screenshots

| Scanner | Files |
| :---: | :---: |
| <img src="docs/screenshots/scanner.png" alt="Scanner result for a Spotify shortcut that targets a .7y file"> | <img src="docs/screenshots/files.png" alt="Files view with an expanded result"> |

| Analyzer |
| :---: |
| <img src="docs/screenshots/analyzer.png" alt="Analyzer report for a system driver file" width="560"> |

<sub>User names in paths are covered.</sub>

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Windows 10 or Windows 11, x64 |
| Runtime | [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe) |
| Privileges | Standard user |

## Usage

1. Download `HexAC.exe` from the **Releases** page and run it. There is nothing to install.
2. Press **Scan** or `Enter` to check your shortcuts.
3. Open a result to see why it was flagged.
4. Use **Files** for a wider search, or drop a file on **Analyzer** for a detailed report.

## Shortcuts

| Key | Action |
| --- | --- |
| `Enter` | Start the scan, or analyze in the Analyzer view |
| `F5` | Rescan shortcuts |
| `Esc` | Stop the running scan |
| `Ctrl` + `Tab` | Switch view |
| `Ctrl` + `C` | Copy the report (Files and Analyzer) |

## What raises a shortcut's score

| Signal | Example |
| --- | --- |
| Name mismatch | The shortcut is called Spotify, the target is not |
| Borrowed icon | The icon comes from a different file than the target |
| Unexpected target | A library, driver, script or installer instead of an application |
| Suspicious location | A Temp folder or a random hexadecimal folder name |
| Hidden attributes | The shortcut or its target is marked hidden or system |
| Suspicious arguments | Hidden or encoded commands, remote addresses, `rundll32.exe` with a masked extension |
| Target content | Remote loading combined with process-write or loader APIs |

## Limits

| Limit | Value |
| --- | --- |
| Largest file inspected | 128 MiB |
| Decoded layers per file | 24 layers or 4 MiB |
| Archives | Recognized, but their contents are not extracted |

The Files view inspects the strongest candidates only, and says so when it reaches its candidate limit.

## Project layout

```text
├── assets/
│   └── showcase.mp4
├── docs/
│   └── screenshots/
│       ├── analyzer.png
│       ├── files.png
│       ├── preview.jpg
│       └── scanner.png
└── README.md
```

## Forensic notes

- The analysis is static. Files are read, never executed, modified or unpacked.
- A result is a lead, not a verdict. Legitimate tools and installers can also be marked Suspicious.
- Clean means that no known marker was found. It does not prove that a file is safe.
- A shortcut can be Suspicious while its target's content is marked Clean, because the two are judged separately.
- Run the tool only on systems you own or are authorised to examine.
