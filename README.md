# Phone Photo Collector

A C++ application that automatically collects all photos from an Android phone connected via USB.

## Features
- Automatically detects connected Android device
- Finds all photos across multiple directories
- Copies photos to a local folder
- Progress bar showing copy status
- Duplicate file handling
- Supports all Windows versions

## Requirements
- Windows OS (7, 8, 10, 11)
- ADB (Android Debug Bridge) installed
- Android phone with USB debugging enabled

## Installation

1. **Install ADB:**
   - Download from: https://developer.android.com/studio/releases/platform-tools
   - Extract to a folder (e.g., C:\adb)
   - Add to PATH: Control Panel > System > Advanced System Settings > Environment Variables

2. **Build the application:**
   ```bash
   build.bat
