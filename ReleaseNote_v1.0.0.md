# IconEditX v1.0.0 Release Notes

**Date:** 2026-03-30
**Status:** Initial Release

---

## Welcome to IconEditX!

The first official release of **IconEditX**, a lightweight and fast Icon Editor for Windows with multi-frame ICO support.

---

## Key Features

### Drawing Tools
- **Pencil**: Pixel-level freehand drawing with left/right click color support
- **Eraser**: Clear pixels to transparent with custom cursor
- **Fill (Bucket)**: Flood fill with contiguous pixel color replacement
- **Color Picker**: Pick colors from canvas (left click = foreground, right click = background)
- **Line**: Draw straight lines with Shift to constrain axis
- **Rectangle**: Outlined and filled rectangles
- **Circle/Ellipse**: Outlined and filled ellipses
- **Text**: Add text with customizable font, size, bold/italic, and live preview
- **Move**: Translate canvas content
- **Select**: Rectangular selection with move, resize, cut, copy, paste, and Shift+drag aspect ratio locking

### Multi-Frame ICO Support
- Create multi-resolution icon files with multiple frames
- Add, remove, duplicate, and reorder frames
- Resize individual frames to different dimensions
- Frame thumbnail panel with real-size preview

### Image Operations
- Flip Horizontal / Vertical
- Rotate 90 CW / CCW
- Rotate by custom angle
- Insert external image into canvas
- Full Undo / Redo history

### File Format Support
- **Open**: ICO, PNG, BMP, WebP, JPG, JPEG, GIF
- **Save**: ICO (multi-frame), PNG, BMP
- Command-line file open support

### Color Management
- 40+ predefined color palette (basic, extended, pastels)
- Recent colors tracking (last 12 used)
- Foreground / Background dual color system
- Full alpha channel support with checkerboard transparency preview

### View & Interface
- Toggle pixel grid overlay (Ctrl+G)
- Center crosshair guides (Ctrl+H)
- Zoom in / out
- Dark theme throughout
- Status bar with coordinates, tool info, and operation feedback

### Canvas Presets
- Standard sizes: 16x16, 24x24, 32x32, 48x48, 64x64, 128x128, 256x256
- Custom dimensions up to 512x512

---

## System Requirements

| Requirement | Specification |
|-------------|---------------|
| OS | Windows 10 or later |
| Framework | .NET 8.0 |
| Architecture | x64 |

---

## Installation

1. Download the release ZIP file
2. Extract to your preferred location
3. Run `IconEditX.exe`

No installation required - fully portable application.

---

## Third-Party Libraries

This release uses the following open-source libraries:

- **SixLabors.ImageSharp** - WebP image decoding (Apache 2.0 License)

---

Thank you for using IconEditX!

_Copyright (c) 2026 HappySloth._
