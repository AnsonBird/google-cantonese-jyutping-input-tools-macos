# Cantonese Jyutping IME for macOS (Google Input Tools)

A macOS input method built on Apple's `InputMethodKit` and [Google Input Tools](https://github.com/lennylxx/google-input-tools-macos), configured for **Cantonese Jyutping** (`yue-hant-t-i0-jyutping`) and **Traditional Chinese** (`Hant`).

## What Changed from Upstream

- **Cantonese Jyutping Engine (`GoogleInputTools/CloudInputEngine.swift`):** Updated the primary input tool endpoint identifier (`InputTool.Pinyin`) to `yue-hant-t-i0-jyutping` with a Cantonese display label (`粵語拼音(Jyutping)` / `粵拼(Jyutping)`).
- **Traditional Chinese Character Repertoire (`GoogleInputTools/Info.plist`):** Configured `tsInputMethodCharacterRepertoireKey` to `Hant` for Traditional Chinese input source registration.
- **macOS Deployment Target (`GoogleInputTools.xcodeproj/project.pbxproj`):** Updated `MACOSX_DEPLOYMENT_TARGET` from `11.0` to `12.0` for compatibility with modern Xcode toolchains.

## Requirements

- **macOS:** 12.0 or later
- **Xcode:** Installed with command-line build tools (`xcodebuild`) available
- **Network:** Active internet connection to query Google Input Tools cloud candidates

## Build & Install

1. Clone this repository and open a Terminal in the project root:

   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
