# SwiftRef Releases

Public release installers for **SwiftRef** — Fast Visual Reference Board, Paint-Over & Environment Planning Studio.

## Download

Get the latest installer from the [Releases](https://github.com/afoodz-git/SwiftRef-Releases/releases) page:

- **Windows**: `.msi` installer (`x64`)
- **macOS**: `.dmg` installer (`Apple Silicon` / `aarch64`)

## Installation Notes

### Windows
Because builds are not yet code-signed, Windows SmartScreen may show an *"Unknown publisher"* warning. Click **More info → Run anyway** to continue.

### macOS
Because builds are not yet signed or notarized with an Apple Developer certificate, macOS Gatekeeper may block the first launch. After dragging **SwiftRef.app** into **Applications**, run:

```bash
xattr -cr /Applications/SwiftRef.app
```

Then open **SwiftRef** normally.