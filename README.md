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
  <a href="#comparison">Comparison</a> ·
  <a href="#key-features">Key Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#essential-shortcuts">Shortcuts</a> ·
  <a href="#installation-notes">Install</a>
</p>

<br />

<img src="https://swiftref.afudz.tech/shots/populated-canvas.webp" width="100%" alt="SwiftRef Reference Board" />

</div>

---

## Download

Grab the latest build from the **[Releases](https://github.com/afoodz-git/SwiftRef-Releases/releases/latest)** page:

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Windows (Installer)** | `SwiftRef_<version>_x64_en-US.msi` | Recommended. Registers `.sref` / `.rforge` file associations. |
| **Windows (Portable)** | `SwiftRef_<version>_x64-portable.zip` | No install required. Unzip and run `SwiftRef.exe`. |
| **macOS (Apple Silicon)** | `SwiftRef_<version>_aarch64.dmg` | For M1 to M4 Macs *(included on releases with macOS enabled)*. |

> Public release binaries only. Learn more at **[swiftref.afudz.tech](https://swiftref.afudz.tech/)**.

---

## Comparison

| Feature | SwiftRef | PureRef | Miro / Milanote |
| :--- | :---: | :---: | :---: |
| Offline & local-first | **Yes** | Yes | Cloud |
| Native desktop app | **Rust + Tauri** | C++ | Browser |
| Opens & exports `.pur` | **Yes** | Yes | - |
| Single-file project container | **`.sref`** | `.pur` | - |
| Always on top / click-through | **Yes** | Yes | - |
| Stylus paint-over & arrows | **Yes** | - | Basic |
| Zone boxes & breakdown sync | **Yes** | - | - |
| Artist check (value / silhouette) | **Yes** | Grayscale | - |
| Guides & palette extraction | **Yes** | - | - |
| Local video & frame stepping | **Yes** | - | Upload |
| YouTube / Vimeo / Pinterest embeds | **Yes** | - | Yes |
| 3D mesh & PBR folder viewer | **Yes** | - | - |
| 3D production planner | **Yes** | - | - |
| Trim sheets & material layers | **Yes** | - | - |
| AI Board Composer | **BYOK** | - | Paid |
| Updates devlog & before/after | **Yes** | - | - |
| Local MCP server (29 tools) | **Yes** | - | - |
| Native drag-out to 3D/2D apps | **Yes** | Yes | - |
| Real-time multiplayer | - | - | Yes |
| English & Bahasa Indonesia UI | **Yes** | - | Partial |

--- | :---: | :---: | :---: |
| **100% Offline & Local-First** | ✅ | ✅ | ❌ Cloud |
| **Lightweight RAM / Native App** | ✅ Rust + Tauri | ✅ C++ | ❌ Browser |
| **Opens & Exports `.pur` (PureRef)** | ✅ | ✅ | ❌ |
| **Single-File Project Container** | ✅ `.sref` | ✅ `.pur` | ❌ |
| **Always on Top / Transparent / Click-Through** | ✅ | ✅ | ❌ |
| **Stylus Paint-Over & Callout Arrows** | ✅ | ❌ | ⚠️ Basic |
| **Studio Zone Boxes + 2-Way Breakdown Sync** | ✅ | ❌ | ❌ |
| **Real-Time Artist Check (Value / Silhouette / Squint)** | ✅ | ⚠️ Grayscale only | ❌ |
| **Composition Guides & Palette Extraction** | ✅ | ❌ | ❌ |
| **Local Video Streaming & Frame Stepping** | ✅ | ❌ | ⚠️ Upload |
| **YouTube / Vimeo / Pinterest Video Embeds** | ✅ | ❌ | ✅ |
| **3D Mesh & PBR Folder Hover Viewer** | ✅ | ❌ | ❌ |
| **3D Production Planner (UE5 / Unity / Blender)** | ✅ | ❌ | ❌ |
| **Trim Sheets & Material Layer Tracking** | ✅ | ❌ | ❌ |
| **AI Board Composer (Gemini Vision)** | ✅ BYOK | ❌ | ⚠️ Paid AI |
| **Devlog / Updates Timeline + Before/After Slider** | ✅ | ❌ | ❌ |
| **Local MCP Server (29 AI Agent Tools)** | ✅ | ❌ | ❌ |
| **Native Drag-Out to Blender / UE5 / Photoshop** | ✅ Win32 OLE | ✅ | ❌ |
| **Real-Time Multiplayer Collaboration** | ❌ | ❌ | ✅ |
| **Bilingual UI (English / Bahasa Indonesia)** | ✅ | ❌ | ⚠️ Partial |

---

## Key Features

### Canvas & Overlay
- Infinite GPU canvas (`1% to 10000%` zoom)
- Frameless Liquid Glass window & Zen Mode (`H`)
- Always on Top, Transparent Overlay & Click-Through Lock
- Global Quick Summon (`Alt+Shift+R`) & System Tray
- Focus Browse (`Space` + arrows) & Canvas Isolate (`/`)
- Quick Search (`Ctrl+K`) across the entire board
- Unified multi-selection (Photos + Clusters + Notes)
- Align, distribute, normalize, stack & Optimal Auto-Pack (`Ctrl+P`)
- Clusters, text notes, per-item locking & full Undo/Redo
- Bilingual UI: English & Bahasa Indonesia

### Media & Video
- Sharp 1:1 PNG, JPEG, WebP & BMP with ICC color preservation
- 3-tier image pyramid cache for smooth large boards
- Animated GIF & WebP playback with frame-by-frame stepping
- Offline local video streaming (HTTP `206`, auto-loop)
- YouTube, Vimeo, Pinterest & direct video URL embeds
- Quick Crop, Flip H/V, Rotate, Opacity & Replace Image
- Image Info Inspector with auto-extracted source URLs

### Paint-Over & Artist Check
- Pressure-sensitive stylus ribbon brush (`D`)
- Dynamic anchored callout arrows (`A`) & text annotations (`T`)
- Eraser (`E`), paint layer toggle (`L`) & screen/canvas eyedropper (`I`/`S`)
- Studio Zone Boxes (`R`) with `Auto / P / S / T` tiers
- Non-destructive *Auto Board* crop extraction
- Real-time B&W, 3-Val, 5-Val, Silhouette & Saturation filters
- Dark / Mid / Light value bar, Squint Blur & Threshold
- Thirds, Golden Ratio, Center & 1-VP / 2-VP Horizon guides
- One-click color palette extraction pinned to canvas

### 3D Production & AI Tools
- Import folders & hover-preview 3D meshes and PBR textures
- Adaptive Project Plan Studio (*Breakdown, Materials, Folders, Brief & Notes*)
- Naming profiles for `UE5`, `Unity`, `Blender` & `Custom`
- Trim Sheet & Material Layer tracking with linked models
- Working Tree folder sync, inline rename & *Tidy Now* (with undo)
- AI Board Composer powered by Gemini Vision (BYOK, stored in OS Credential Manager)
- Game-engine material audit & 8 auto-layout board blueprints
- Updates Devlog with *Before / After* slider & canvas strip projection
- **29-tool local MCP server** (`mcp/swiftref-mcp.mjs`) for AI agents

### Storage, Interop & Workflow
- Single-file `.sref` container (ZIP + BLAKE3 dedup + SQLite + crash recovery)
- Import `.pur` files, paste PureRef clipboard & export `.pur` 2.1
- High-res composite PNG export (custom resolution, paint-over & grayscale)
- Native Win32 OLE Drag-Out (`Ctrl+Shift+Drag`) straight to 3D/2D apps
- Project Hub gallery with pinning, filters, duplicate & cover previews
- Searchable 6-tab Settings modal with per-tab reset & Health Check

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/paintover-clean.webp" alt="Paint-Over Studio" /><br />
      <sub><strong>Paint-Over Studio</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/box-region.webp" alt="Zone Boxes &amp; Breakdown" /><br />
      <sub><strong>Zone Boxes &amp; Breakdown</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/artist-check-populated.webp" alt="Artist Check" /><br />
      <sub><strong>Artist Check</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/planner-populated.webp" alt="3D Production Planner" /><br />
      <sub><strong>3D Production Planner</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/video-board2.webp" alt="Video &amp; Media Board" /><br />
      <sub><strong>Video &amp; Media</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/composer-1440.webp" alt="AI Board Composer" /><br />
      <sub><strong>AI Board Composer</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/projects-populated.webp" alt="Project Hub" /><br />
      <sub><strong>Project Hub</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/settings-1440.webp" alt="Settings" /><br />
      <sub><strong>Settings</strong></sub>
    </td>
  </tr>
</table>

---

## Essential Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space+Drag` / `MMB` / `Alt+Drag` | Pan canvas |
| `Wheel` / `Z+Drag` / `Ctrl+MMB` | Zoom canvas |
| `Space` / `Ctrl+Space` | Focus image / Fit board to screen |
| `/` / `Esc` | Canvas Isolate / Exit |
| `Ctrl+K` / `H` / `G` | Quick Search / Zen UI / Artist Check |
| `Ctrl+S` / `Ctrl+L` / `Ctrl+Shift+N` | Save / Open `.sref` / New board |
| `Ctrl+G` / `Ctrl+N` / `Ctrl+P` | New Cluster / Note / Optimal Pack |
| `C+Drag` / `Ctrl+Shift+Drag` | Quick Crop / Native Drag-Out |
| `K` / `,` / `.` | Play/Pause & Step Frame |
| `D` / `A` / `R` / `T` / `I` / `E` / `L` | Brush / Arrow / Box / Text / Eyedropper / Eraser / Paint Layer |
| `Alt+Shift+R` | Global Quick Summon |
| `Ctrl+Shift+A` / `Ctrl+Y` / `Ctrl+T` | Always on Top / Transparent / Click-Through |
| `Ctrl+,` | Open Settings |

---

## Installation Notes

### Windows: Installer (`.msi`)
Builds are not yet code-signed, so SmartScreen may show an *"Unknown publisher"* warning. Click **More info → Run anyway**.

### Windows: Portable (`.zip`)
Unzip anywhere and launch **`SwiftRef.exe`**. Keep the `mcp/` folder beside it if you use MCP integration.

### macOS: Apple Silicon (`.dmg`)
Builds are not yet signed or notarized. After dragging **SwiftRef.app** into **Applications**, run:

```bash
xattr -cr /Applications/SwiftRef.app
```

---

<div align="center">
  <sub>Made by <a href="https://github.com/afoodz-git">afoodz-git</a> · <a href="https://swiftref.afudz.tech/">swiftref.afudz.tech</a></sub>
</div>