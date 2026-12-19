<div align="center">

<img src="https://swiftref.afudz.tech/icon.png" width="96" height="96" alt="SwiftRef Logo" />

# SwiftRef

**Reference Board, Paint-Over Studio & 3D Production Planner**

Lightweight on RAM · Works 100% offline · Opens PureRef (`.pur`) files · Previews 3D meshes & PBR folders on hover · 29 local MCP tools.

<p>
  <a href="https://github.com/afoodz-git/SwiftRef-Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/afoodz-git/SwiftRef-Releases?style=for-the-badge&label=Latest&color=18181B&labelColor=27272A" alt="Latest Release" />
  </a>
  <a href="https://github.com/afoodz-git/SwiftRef-Releases/releases">
    <img src="https://img.shields.io/github/downloads/afoodz-git/SwiftRef-Releases/total?style=for-the-badge&label=Downloads&color=18181B&labelColor=27272A" alt="Total Downloads" />
  </a>
  <a href="https://swiftref.afudz.tech/">
    <img src="https://img.shields.io/badge/Website-swiftref.afudz.tech-38BDF8?style=for-the-badge&labelColor=18181B" alt="Website" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-18181B?style=for-the-badge&labelColor=27272A" alt="Platform" />
</p>

<p>
  <a href="#download"><strong>Download</strong></a> ·
  <a href="#highlights">Highlights</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#installation-notes">Installation Notes</a> ·
  <a href="https://swiftref.afudz.tech/">Website</a>
</p>

<br />

<img src="https://swiftref.afudz.tech/shots/populated-canvas.webp" width="100%" alt="SwiftRef Reference Board" />

</div>

---

## Download

Grab the latest build from the **[Releases](https://github.com/afoodz-git/SwiftRef-Releases/releases/latest)** page:

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Windows (Installer)** | `SwiftRef_<version>_x64_en-US.msi` | Recommended for most users — registers `.sref` / `.rforge` file associations. |
| **Windows (Portable)** | `SwiftRef_<version>_x64-portable.zip` | No install required — unzip anywhere and run `SwiftRef.exe`. |
| **macOS (Apple Silicon)** | `SwiftRef_<version>_aarch64.dmg` | For M1–M4 Macs *(available on releases built with macOS enabled)*. |

> This repository hosts **public release binaries only**. Full documentation and product overview live at **[swiftref.afudz.tech](https://swiftref.afudz.tech/)**.

---

## Highlights

- **PureRef-Grade Canvas & Overlay** — Frameless Liquid Glass window that floats above Blender, Unreal Engine, ZBrush, Maya, or Photoshop with *Always on Top*, *Transparent Overlay*, *Click-Through Lock*, and global *Quick Summon* (`Alt+Shift+R`).
- **Lightweight & 100% Offline** — Native Rust + Tauri v2 backend, 3-tier image pyramid cache, zero-Base64 media streaming, and single-file **`.sref`** project containers (plus full **`.pur`** PureRef & legacy **`.rforge`** support).
- **Stylus Paint-Over & Artist Check** — Pressure-sensitive brush, callout arrows, auto-sync breakdown zone boxes, eyedropper, and real-time value / silhouette / saturation / squint checks.
- **3D Production Planner & Folder Viewer** — Hover-preview 3D meshes & PBR texture folders, structured asset/material naming profiles (`UE5`, `Unity`, `Blender`, `Custom`), and working-tree sync.
- **Local Video & Embeds** — Stream local videos offline or embed YouTube, Vimeo, and Pinterest clips right on the board.
- **Local MCP Server (29 Tools)** — Connect AI agents directly to your board using the bundled `mcp/swiftref-mcp.mjs`.

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/paintover-clean.webp" alt="Paint-Over Studio" /><br />
      <sub><strong>Paint-Over Studio</strong> — Brush, callouts &amp; studio zone boxes</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/artist-check-populated.webp" alt="Artist Check" /><br />
      <sub><strong>Artist Check</strong> — Value, silhouette &amp; composition guides</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/planner-populated.webp" alt="3D Production Planner" /><br />
      <sub><strong>3D Production Planner</strong> — Assets, materials &amp; naming profiles</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/video-board2.webp" alt="Video &amp; Media Board" /><br />
      <sub><strong>Video &amp; Media</strong> — Offline streaming &amp; web embeds</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/composer-1440.webp" alt="AI Board Composer" /><br />
      <sub><strong>Board Composer</strong> — Structured breakdowns &amp; auto-layout</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/projects-populated.webp" alt="Project Hub" /><br />
      <sub><strong>Project Hub</strong> — Manage &amp; pin <code>.sref</code> projects</sub>
    </td>
  </tr>
</table>

---

## Installation Notes

### Windows — Installer (`.msi`)
Because builds are not yet code-signed, Windows SmartScreen may show an *"Unknown publisher"* warning. Click **More info → Run anyway** to proceed.

### Windows — Portable (`.zip`)
Extract the archive to any folder and launch **`SwiftRef.exe`**. Keep the bundled `mcp/` folder alongside the executable if you plan to use MCP integration.

### macOS (`.dmg`)
Because builds are not yet signed or notarized with an Apple Developer certificate, macOS Gatekeeper may block the first launch. After dragging **SwiftRef.app** into **Applications**, run:

```bash
xattr -cr /Applications/SwiftRef.app
```

Then open **SwiftRef** normally.

---

<div align="center">
  <sub>Made by <a href="https://github.com/afoodz-git">afoodz-git</a> · <a href="https://swiftref.afudz.tech/">swiftref.afudz.tech</a></sub>
</div>