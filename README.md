# packformat-helper

A VS Code extension to help update Minecraft `pack.mcmeta` files for Data Packs and Resource Packs.

## Features

- Automatically validates your input for Minecraft versions (e.g., `D1.21.4`, `R1.21.1`, `D24w12a`).
- Converts versions to numeric or array formats (`[94,0]`) for Minecraft 1.21.9+ compatibility.
- Supports snapshots and pre-release versions.
- Works on all open `.mcmeta` files directly from the editor.

## Requirements

- Visual Studio Code 1.70+  
- No additional dependencies

## How to Use

1. Open a `pack.mcmeta` file in VS Code.  
2. Press `Ctrl+Shift+A` (or your configured shortcut).  
3. Enter the Minecraft version (e.g., `D1.21.4`, `R1.21.1`, `D24w12a`).  
4. The extension automatically updates the file with the correct format.

## Extension Settings

This extension does not add any additional settings.

## Known Issues

- Only works for `pack.mcmeta` files currently.
- Version must exist in the conversion list (`D` and `R` lists).

## Release Notes

### 1.0.0
- Initial release of `packformat-helper`.

### 1.0.1
- Updated package.json

### 1.0.2
- Updated package.json

### 1.0.3
- Updated package.json
- Added icon.png

### 1.0.4
- Updated icon.png

### 1.0.5
- Added Version "26.1-snapshot-4"

### 1.0.6
- Added Version "26.1-snapshot-5"

### 1.0.7
- Added Version "26.1-snapshot-6"

### 1.0.8
- Partial correction to the README.md
- Ctrl+Alt+A → Ctrl+Shift+A

### 1.0.9
- Added Version "26.1-snapshot-7"

### 1.0.10
- Added Version "26.1-snapshot-8"

### 1.0.11
- Added Version "26.1-snapshot-9"
- Added Version "26.1-snapshot-10"

### 1.0.12
- Added Version "26.1-snapshot-11"

### 1.0.13
- Added Version "26.1 Pre-Release 1"

### 1.0.14
- Added Version "26.1 Pre-Release 2"
- Added Version "26.1 Pre-Release 3"

### 1.1.0
- Added Version "26.1"

### 1.1.1
- Added Version "26.1.1"
- Added Version "26.2-snapshot-1"

### 1.1.2
- Added Version "26.1.2"
- Added Version "26.2-snapshot-2"

### 1.1.3
- Added Version "26.2-snapshot-3"
- Added Version "26.2-snapshot-4"

### 1.1.4
- Added Version "26.2-snapshot-5"
- Added Version "26.2-snapshot-6"

### 1.1.5
- Added Version "26.2-snapshot-7"

### 1.1.6
- Added Version "26.2-snapshot-8"

### 1.1.7
- Added Version "26.2"

### 1.2.0
- Renamed Version "26.2" to "26.2 Pre-Release 1"
- Added Version "26.2 Pre-Release 2"
-               "26.2 Pre-Release 3"
-               "26.2 Pre-Release 4"
-               "26.2 Pre-Release 5"
-               "26.2 Pre-Release 6"
-               "26.2"

### 1.2.1
- Added Version "26.3-snapshot-1"～"26.3-snapshot-4"

### 1.2.2
- Added Version "26.3-snapshot-5"～"26.3-snapshot-7"

### 1.3.0
- Added Version "26.3-snapshot-8"～"26.3-snapshot-10"
- Added Version "26.3 Pre-Release 1"～"26.3 Pre-Release 3"

### 1.3.1
- Added Version "26.3"

### 1.4.0
- Added Version "26.4-snapshot-1"～"26.4-snapshot-6"

### 1.4.1
- Added Version "26.4-snapshot-7"～"26.4-snapshot-10"
- Added Version "26.4-rc1"
- Added Version "26.4"
- Added Version "26.4.1-rc1"
- Unified inconsistent version naming formats for 26.1 to 26.3:
  - Pre-Release X -> -preX (e.g., "26.1 Pre-Release 1" -> "26.1-pre1")
  - Note: "-rc" stands for Release Candidate.

### 1.4.2
- Fixed incorrect data pack format values for "26.4" and "26.4.1-rc1"

## More Information

- [Visual Studio Code Extensions Guide](https://code.visualstudio.com/api)

## Author
x (Twitter: [@ib_fjmy25](https://x.com/ib_fjmy25))  
