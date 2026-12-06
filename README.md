# ZoomIt — Screen Zoom, Live Annotation, OCR Snip & Presentation Recording Utility



**ZoomIt** (`ZoomIt64.exe` / `ZoomIt.exe`) is a lightweight, zero-installation **screen magnification, real-time annotation, and technical presentation utility** from Microsoft Sysinternals. Engineered for software architects, live coding presenters, instructors, and technical content creators, it runs unobtrusively in the Windows system tray and activates instantly via global hotkeys to zoom into interfaces, draw vector shapes over live desktops, extract text via **built-in OCR**, record **MP4/GIF** demos, and auto-type code snippets (`DemoType`).

[Architecture](#presentation--capture-workflow) • [Core Capabilities](#core-capabilities--features) • [Master Hotkey Reference](#complete-keyboard-shortcut-reference) • [Drawing & Shapes](#annotation-pens--vector-shapes) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Presentation & Capture Workflow

ZoomIt operates directly over Windows Desktop Duplication and GDI/DirectX compositor layers with zero perceptible latency:

```text
[ Windows System Tray (ZoomIt64.exe) ]              [ Active Presentation / Demo Screen ]
  Global Low-Level Hotkey Listener                     Multi-Monitor & High-DPI Displays
       │                                                         │
       ├── Ctrl + 1 / Ctrl + 4 ──► [ Static Zoom & LiveZoom ] ───► Smooth Pan & Interactive Clicks
       ├── Ctrl + 2 / Shift+4  ──► [ Vector Draw & LiveDraw ] ───► Arrows, Boxes, Blur & Text
       ├── Ctrl + 5 / Ctrl + 8 ──► [ MP4 / GIF / Panorama ]   ───► Hardware Capture + Trim Editor
       ├── Ctrl + 6 / Alt + 6  ──► [ Region Snip & OCR Text ] ───► Clipboard Image or Plain Text
       └── Ctrl + 3 / Ctrl + 7 ──► [ Break Timer & DemoType ] ───► Countdown & Auto-Typed Code
```

---

### Core Capabilities & Features

* **Static Zoom (`Ctrl+1`) & Interactive LiveZoom (`Ctrl+4`):** Smoothly magnify any screen region for audiences, or use **LiveZoom** / **LiveDraw** (`Ctrl+Shift+4`) to keep applications, terminals, and mouse clicks fully interactive while zoomed in.
* **Vector Screen Annotation & Sketchpad:** Draw freehand lines, straight arrows, rectangles, ellipses, translucent highlighters, and **privacy blur** strokes directly over live windows—or switch to an instant **Whiteboard (`W`)** / **Blackboard (`K`)** canvas.
* **Screen Recording (`MP4` / `GIF`) & Trim Editor (`Ctrl+5`):** Record full-screen, cropped region, or active window demos to `MP4` or `GIF` with optional microphone/system audio and an integrated post-capture **Trim & Clip Stitch Editor**.
* **Region Snipping & Instant OCR Text Capture (`Ctrl+Alt+6`):** Capture cropped screenshots to clipboard/PNG/WebP/JPG, or extract selectable plain text from unselectable UI dialogs and videos via local **OCR** (`Ctrl+Alt+6`).
* **DemoType Automated Live Coding (`Ctrl+7`):** Pre-load multi-step code snippets or CLI commands from a text file and have ZoomIt type them out realistically at human speed during live demos (`Space` to advance snippets).
* **Customizable Break Timer (`Ctrl+3`):** Full-screen countdown timer with background transparency, custom wallpaper support, and tray minimization without pausing the clock.

---

### Complete Keyboard Shortcut Reference

| Mode / Feature | Default Hotkey | Description |
| :--- | :--- | :--- |
| **Zoom Mode** | `Ctrl + 1` | Freeze screen and magnify (Mouse Wheel / `Up`/`Down` arrows to zoom) |
| **Draw Without Zoom** | `Ctrl + 2` | Annotate directly on the screen at native 100% resolution |
| **Break Countdown Timer** | `Ctrl + 3` | Launch full-screen workshop/break timer (`Alt+Tab` to minimize) |
| **LiveZoom Mode** | `Ctrl + 4` | Magnify screen while keeping underlying apps and clicks interactive |
| **LiveDraw Mode** | `Ctrl + Shift + 4` | Draw annotations over live, moving desktop content |
| **Record Full Screen** | `Ctrl + 5` | Start/stop `MP4` or `GIF` screen recording |
| **Record Cropped Region** | `Ctrl + Shift + 5` | Drag to select and record a specific rectangular area (`MP4`/`GIF`) |
| **Record Hovered Window** | `Ctrl + Alt + 5` | Record only the window currently beneath the mouse cursor |
| **Snip Screen Region** | `Ctrl + 6` | Capture a selected screen region directly to the clipboard (`Ctrl+Shift+6` to file) |
| **OCR Text Capture** | `Ctrl + Alt + 6` | Select any screen region and copy recognized text (OCR) to clipboard |
| **DemoType Snippet Runner** | `Ctrl + 7` | Start automated snippet typing (`Space` next snippet, `Ctrl+Shift+7` previous) |
| **Panorama Scrolling Capture** | `Ctrl + 8` | Start/stop scrolling panorama screenshot capture |
| **Exit Active Mode** | `Esc` or `Right-Click` | Cleanly exit Zoom or Draw mode and clear temporary overlays |

---

### Annotation Pens & Vector Shapes

While inside **Draw Mode** (`Ctrl+2` or left-clicking inside `Ctrl+1` Zoom Mode):

* **Pen Colors:** Press `R` (Red), `G` (Green), `B` (Blue), `Y` (Yellow), `O` (Orange), or `P` (Pink).
* **Translucent Highlighter:** Hold `Shift` + Color Key (`Shift+Y`, `Shift+G`, `Shift+R`, `Shift+B`, `Shift+O`, `Shift+P`).
* **Privacy Blur Pen:** Press `X` (or `Shift+X` for strong blur) to obfuscate sensitive API keys, passwords, or IPs on screen.
* **Geometric Shapes:** Hold `Shift` (Straight Line), `Ctrl` (Rectangle), `Tab` (Ellipse), or `Ctrl+Shift` (Arrow) while dragging.
* **Text & Canvas:** Press `T` to type text (`Shift+T` right-aligned), `W` for White canvas, `K` for Black canvas, `Ctrl+Z` to undo last stroke, and `E` to erase all drawings.

---

### Troubleshooting & FAQ

**How do I run ZoomIt silently at Windows startup without showing the configuration dialog?**
Launch `ZoomIt64.exe` with the `-accepteula` flag (or add a shortcut in `shell:startup`), and disable *"Show tray icon"* or configure custom hotkeys once in the tray preferences.

**Why does `LiveZoom` (`Ctrl+4`) show a warning or fail on multi-monitor setups with mixed DPI scaling?**
Ensure **Windows Display Scaling** is settled before starting a presentation, or use standard **Zoom Mode (`Ctrl+1`)** which captures a crisp high-DPI snapshot across heterogeneous monitor configurations.

**How do I resolve hotkey conflicts between standalone ZoomIt and Microsoft PowerToys ZoomIt?**
Microsoft PowerToys includes an integrated ZoomIt module. Never run standalone `ZoomIt64.exe` and PowerToys ZoomIt simultaneously—disable one of them to prevent global shortcut collisions.

---

> **Search Keywords & Related Topics:** `ZoomIt` • `ZoomIt64.exe` • `Sysinternals ZoomIt` • `Screen Zoom Windows 11` • `Draw on Screen Presentation Tool` • `LiveZoom Windows` • `ZoomIt Shortcuts Cheat Sheet` • `Screen Recorder MP4 GIF Windows` • `OCR Screen Capture Windows` • `DemoType Live Coding Tool` • `Break Timer Presentation` • `Portable Presentation Utility`
