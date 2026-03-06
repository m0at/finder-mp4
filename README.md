# Convert to MP4 — macOS Finder Quick Action

Right-click any video file in Finder and convert it to MP4 (H.264 + AAC) via Quick Actions.

## Requirements

- macOS
- [ffmpeg](https://formulae.brew.sh/formula/ffmpeg) installed via Homebrew:
  ```
  brew install ffmpeg
  ```

## Install

Copy the workflow to your Services folder:

```bash
cp -r "Convert to MP4.workflow" ~/Library/Services/
```

Then refresh Finder:

```bash
/System/Library/CoreServices/pbs -update
killall Finder
```

If the action doesn't appear, go to **System Settings → Privacy & Security → Extensions → Finder** and enable **Convert to MP4**.

## Usage

1. Right-click a video file (`.mov`, `.avi`, `.mkv`, `.wmv`, etc.) in Finder
2. Select **Quick Actions** → **Convert to MP4**
3. The converted `.mp4` file appears in the same folder

Multiple files can be selected and converted at once. Existing files are never overwritten — a numeric suffix is added if needed.

## Conversion Settings

- Video: H.264, CRF 23, medium preset
- Audio: AAC 128k
- `faststart` flag for web streaming compatibility

## Uninstall

```bash
rm -rf ~/Library/Services/"Convert to MP4.workflow"
```
