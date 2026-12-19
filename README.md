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
  <a href="#screenshots">Screenshots</a> ·
  <a href="#full-feature-list">Features</a> ·
  <a href="#essential-shortcuts">Shortcuts</a> ·
  <a href="#installation-notes">Install</a> ·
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
| **Windows (Installer)** | `SwiftRef_<version>_x64_en-US.msi` | Recommended for most users. Registers `.sref` / `.rforge` file associations. |
| **Windows (Portable)** | `SwiftRef_<version>_x64-portable.zip` | No install required. Unzip anywhere and run `SwiftRef.exe`. |
| **macOS (Apple Silicon)** | `SwiftRef_<version>_aarch64.dmg` | For M1 to M4 Macs *(included on releases built with macOS enabled)*. |

> This repository hosts **public release binaries only**. For overview and updates, visit **[swiftref.afudz.tech](https://swiftref.afudz.tech/)**.

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/paintover-clean.webp" alt="Paint-Over Studio" /><br />
      <sub><strong>Paint-Over Studio</strong>: Brush, arrows &amp; studio zone boxes</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/box-region.webp" alt="Zone Boxes &amp; Breakdown" /><br />
      <sub><strong>Zone Boxes</strong>: Non-destructive crop extraction &amp; live 2-way sync</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/artist-check-populated.webp" alt="Artist Check" /><br />
      <sub><strong>Artist Check</strong>: Value, silhouette, squint &amp; composition guides</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/planner-populated.webp" alt="3D Production Planner" /><br />
      <sub><strong>3D Production Planner</strong>: Assets, materials &amp; naming profiles</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/video-board2.webp" alt="Video &amp; Media Board" /><br />
      <sub><strong>Video &amp; Media</strong>: Offline streaming &amp; web embeds</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/composer-1440.webp" alt="AI Board Composer" /><br />
      <sub><strong>Board Composer</strong>: Gemini Vision breakdowns &amp; auto-layout</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/projects-populated.webp" alt="Project Hub" /><br />
      <sub><strong>Project Hub</strong>: Manage, filter &amp; pin <code>.sref</code> projects</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://swiftref.afudz.tech/shots/settings-1440.webp" alt="Settings" /><br />
      <sub><strong>Settings</strong>: Searchable 6-tab Liquid Glass configuration</sub>
    </td>
  </tr>
</table>

---

## Full Feature List

### 1. Reference Board, Window & Overlay
- **Frameless Liquid Glass & Zen UI**: Rounded borderless desktop window with floating Apple Liquid Glass chrome, anti-white-flash startup, Zen Mode (`H`), and bilingual **English / Bahasa Indonesia** interface.
- **Overlay & Window Locks**: *Always on Top* (`Ctrl+Shift+A`), *Transparent Overlay* (`Ctrl+Y`), window opacity (`5% to 100%`), *Quick Summon* (`Alt+Shift+R`) & System Tray, *Canvas Lock* (`Ctrl+R`), *Window Lock* (`Ctrl+W`), *Click-Through Lock* (`Ctrl+T`) with anti-trapped guard, and per-item / cluster / note lock (`Alt+L`).
- **GPU Navigation & Focus**: Smooth `1% to 10000%` GPU pan & zoom, transform gizmo, cursor-anchored spawn/paste/drop, **Focus Browse** (`Space` + `←`/`→`), **Canvas Isolate** (`/` & `Esc`), and **Quick Search** (`Ctrl+K`).
- **Unified Multi-Selection & Layout**: Marquee / `Ctrl+A` / `Shift+Click` across **Photos + Clusters + Notes**, align (`Ctrl+Arrow`), normalize (`Ctrl+Alt+Arrow`), arrange (*By Name / By Order / Stack / Distribute*), optimal auto-pack (`Ctrl+P`), and clusters (`Ctrl+G`).

### 2. Media, Video & Non-Destructive Editing
- **Sharp Static Images**: PNG, JPEG, WebP, and BMP imported at 1:1 native pixels with ICC color profile preservation, 3-tier image pyramid cache, and *CatmullRom* sharpening.
- **Image Info Inspector (`i`)**: Native resolution, megapixels, aspect ratio, canvas size & `%` scale (1-click reset to `100%`), file size, transforms, and auto-extracted **Page / Source URL** & **Direct Image URL**.
- **Animated GIF / WebP**: Inline playback (`K`) and frame-by-frame stepping (`,` / `.`).
- **Local & Linked Video**: Offline HTTP `206` Range streaming for local videos (stored raw verbatim in `.sref`, muted & paused by default, auto-loop, *Save Video Copy*), plus click-to-play embeds for **YouTube**, **Vimeo**, **Pinterest Pin video**, and direct video URLs (`.mp4`, `.m4v`, `.webm`, `.mov`, `.ogv`) with *Save Offline* and *Refresh Link*.
- **Non-Destructive Transforms**: Quick Crop (`C+Drag`, reset `Ctrl+Shift+C`), Flip H/V, ±90° or free rotation, per-item (`Alt+G`) & global (`G`) grayscale, opacity presets (`25%/50%/75%/100%`), layer ordering, and *Replace Image*.

### 3. Paint-Over, Zone Boxes & Artist Check
- **Stylus Paint-Over**: Pressure-sensitive ribbon brush (`D`), dynamic anchored callout arrows (`A`), text notes (`T`), eraser (`E`), paint layer toggle (`L`), and **Screen & Canvas Eyedropper** (`I` / `S`).
- **Studio Bounding Boxes (`R`)**: Clean tier selector (`Auto / P / S / T`), *Auto Board* non-destructive crop extraction, live 2-way sync (crop, name, color, `P1`/`S1`/`T1` badge, tier) with `Breakdown`, and per-tier opacity/visibility controls.
- **Artist Check (`G`)**: Real-time GPU filters (**B&W, 3-Val, 5-Val, Silhouette, Saturation**), **Dark / Mid / Light %** value bar, **Squint Blur**, **Threshold**, **Flip H**, interactive **Thirds / Golden / Center / Horizon (1-VP & 2-VP)** guides, and palette extraction (*Brief & Notes* or *Pin to Canvas*).

### 4. 3D Production Planner, Folder Viewer & Materials
- **Adaptive Project Plan Studio**: Toggle between *Wide Studio* and *Dock Side* with 4 tabs: **Breakdown**, **Materials**, **Folders**, and **Brief & Notes**.
- **3D & PBR Folder Viewer**: Import folders and hover-preview 3D meshes & PBR texture sets directly from your board.
- **Project Naming Profiles**: Built-in `UE5`, `Unity`, `Blender`, and `Custom` presets (`SM_`, `SK_`, `PF_`, `GEO_`, `M_`, `MI_`, `ML_`, `MLB_`, `Mat_`, `SG_`, `MAT_`, `SHD_`) with flexible texture suffixes, 1-click copy, and inline drag-and-drop mini-tree.
- **Folders (Working Tree)**: Live sibling disk tree next to `.sref`, inline rename, Auto-Sync rescan (`↻`), and **Tidy Now** with *Undo Last Tidy*.
- **Materials & Trim Sheets**: Material Layer workflow, Trim Sheet editor, `Open Pinterest`, `Linked Models`, Canvas Isolate (`/`), and `Lighting & Color Palette`.

### 5. AI Board Composer (Gemini Vision)
- **4-Tab Composer**: `Setup`, `Breakdown`, `Materials & Trims`, and `Board Design`.
- **Live 2-Way Board Sync**: *Merge with Existing* or *Replace Draft* while preserving manually curated cluster photos.
- **Game-Engine Audit**: 9 discipline presets, 2-Pass `box_2d` + 4-Zone sweep, completeness checks (`Tileable` / `MI_*`, `Trim Sheet`, `Atlas`, `Decal`, Water/Glass), editable Pinterest prompts, 8 layout presets with live SVG blueprint, and safe loose-photo packing (`Pack N Photos`).
- **Secure API Key Storage**: Stored in OS Credential Manager (masked + *Test Key*, never written into `.sref` files).

### 6. Updates Devlog
- ArtStation-style chronological progress log with `Capture Canvas`, `Upload File`, `Ctrl+V` paste, *Before / After* split slider, Markdown export, and live **`PROJECT UPDATES`** canvas projection across 4 layouts (*Horizontal Strip*, *Vertical Column*, *Clean Grid*, *Hero + Strip*).

### 7. Storage, PureRef Interop & Exports
- **Single-File `.sref` Container**: ZIP + BLAKE3 deduplicated blob store + SQLite `workspace.db` + crash-recovery autosave drafts. Stores raw image & video bytes verbatim with full backward compatibility for legacy `.rforge` projects.
- **PureRef `.pur` Support**: Import `.pur` files, paste directly from PureRef clipboard, and export back to **PureRef (`.pur` 2.1)**.
- **Composite PNG Export & Native Drag-Out**: High-res offscreen board PNG export (grayscale, paint-over, custom resolution & background), multi-select OS clipboard, and **Win32 OLE Drag-Out** (`Ctrl+Shift+Drag`) straight into Blender, Unreal, or Photoshop.

### 8. Local MCP Server (29 Tools)
- Connect AI agents directly to your active SwiftRef board via the bundled **`mcp/swiftref-mcp.mjs`** server (included in both `.msi` and portable `.zip` builds).

### 9. Project Hub & Settings (`Ctrl+,`)
- **Project Hub**: Visual `.sref` gallery with cover previews, pinning, `All / Pinned / Recent` filters, `Grid / List` views, *Duplicate*, *Reveal in Explorer*, and missing-file detection.
- **Settings**: Searchable 6-tab Liquid Glass configuration (**General**, **Canvas**, **Window & Overlay**, **AI & API Key**, **Media & Storage**, **Shortcuts & About**) with per-tab reset and *Health Check*.

---

## Essential Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space+Drag` / `MMB` / `Alt+Drag` | Pan canvas |
| `Wheel` / `Z+Drag` / `Ctrl+MMB` | Zoom canvas (`1% to 10000%`) |
| `Space` (on selection) | Focus Image (`←` / `→` browse, `Esc` exit) |
| `/` / `Esc` | Toggle Canvas Isolate / Exit Isolate |
| `Ctrl+K` | Quick Search on canvas |
| `Ctrl+Space` / `0` | Fit board to screen |
| `H` | Toggle Zen UI |
| `G` | Toggle Artist Check / Grayscale |
| `Ctrl+S` / `Ctrl+Shift+S` / `Ctrl+L` / `Ctrl+Shift+N` | Save / Save As / Open `.sref` / New empty board |
| `Ctrl+C` / `Ctrl+V` / `Ctrl+Shift+Drag` | Copy / Paste at cursor / Native OLE Drag-Out |
| `Ctrl+G` / `Ctrl+N` / `Ctrl+P` / `Alt+L` | New Cluster / Text Note / Optimal Pack / Lock selection |
| `C+Drag` / `Ctrl+Shift+C` | Quick Crop / Reset Crop |
| `K` / `,` / `.` | Play/Pause & Step Frame (GIF / Video / Embed) |
| `D` / `A` / `R` / `T` / `I` / `E` / `L` | Brush / Arrow / Zone Box / Text / Eyedropper / Eraser / Paint Layer |
| `Alt+Shift+R` | Global Quick Summon / Hide window |
| `Ctrl+Shift+A` / `Ctrl+Y` / `Ctrl+T` | Always on Top / Transparent Overlay / Click-Through |
| `Ctrl+,` | Open Settings |

---

## Installation Notes

### Windows: Installer (`.msi`)
Because builds are not yet code-signed, Windows SmartScreen may show an *"Unknown publisher"* warning. Click **More info → Run anyway** to proceed.

### Windows: Portable (`.zip`)
Extract the archive to any folder and launch **`SwiftRef.exe`**. Keep the bundled `mcp/` folder alongside the executable if you plan to use MCP integration.

### macOS: Apple Silicon (`.dmg`)
Because builds are not yet signed or notarized with an Apple Developer certificate, macOS Gatekeeper may block the first launch. After dragging **SwiftRef.app** into **Applications**, run:

```bash
xattr -cr /Applications/SwiftRef.app
```

Then open **SwiftRef** normally.

---

<div align="center">
  <sub>Made by <a href="https://github.com/afoodz-git">afoodz-git</a> · <a href="https://swiftref.afudz.tech/">swiftref.afudz.tech</a></sub>
</div>