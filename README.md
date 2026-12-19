# SwiftRef Releases

Public release installers for **SwiftRef** — Fast Visual Reference Board, Paint-Over & Environment Planning Studio.

## Download

Get the latest release from the [Releases](https://github.com/afoodz-git/SwiftRef-Releases/releases) page:

- **Windows (Installer)**: `.msi` (`x64`)
- **Windows (Portable)**: `SwiftRef_<version>_x64-portable.zip` (extract & run `SwiftRef.exe`)
- **macOS**: `.dmg` (`Apple Silicon` / `aarch64`)

## Installation Notes

### Windows
Because builds are not yet code-signed, Windows SmartScreen may show an *"Unknown publisher"* warning. Click **More info → Run anyway** to continue.

For the portable build, unzip anywhere and run `SwiftRef.exe` (keep the `mcp/` folder beside it if you use MCP integration).

### macOS
Because builds are not yet signed or notarized with an Apple Developer certificate, macOS Gatekeeper may block the first launch. After dragging **SwiftRef.app** into **Applications**, run:

```bash
xattr -cr /Applications/SwiftRef.app
```

Then open **SwiftRef** normally.