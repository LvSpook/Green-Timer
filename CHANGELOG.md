> **Work in Progress (Pre-Release)** — This build is actively in development. Features and UI may continue to evolve, and feedback or bug reports are welcome!

## What's New in v1.3.3 (WIP)

### Reliability
- **Only one copy can run.** Launching `GreenTimer.exe` again now brings the running overlay back into view instead of starting a second timer and a second tray icon.
- **The window can no longer get lost.** If a saved position lands off-screen — after unplugging a monitor or changing resolution — the overlay returns to the top-right of the primary screen on the next launch.
- **Escape no longer quits.** It hides the overlay to the tray, so a stray keypress can never stop a running timer. Quit is still on the tray menu and in Settings.
- **Frame rate independent fluid animation.** The Fluid display style now moves at the same speed on a 60 Hz, 144 Hz or throttled display, and stays still when Reduce motion is on.
- **Log rotation keeps working.** The older log copy is now capped as well, so a long-running install cannot build up unbounded logs.

### First Run
- **A one-time tip on a fresh install** points at the right-click menu, which is the only way to reach Settings from the overlay. It disappears on the first click or right-click and never comes back. (It replaces the old behaviour of opening the Settings window automatically.)

### Appearance
- **The edge distance no longer jumps as the timer changes.** The panel now measures the digits in fixed-width slots that assume a `0`, so every digit sits the same distance from the background edge. When a leading zero disappears the panel shrinks toward the middle by exactly one slot instead of snapping to the digits.
- **The distance is adjustable** on the Appearance tab as "Edge distance", and it applies equally to the left/right and top/bottom edges. The outline and shadow get their own extra room, so the visible gap stays exactly what you set.
- **The background has its own opacity.** A new "Background opacity" slider on the Appearance tab fades just the panel behind the numbers, separately from the existing "Window opacity" which fades everything including the digits and border. It starts at the look the app has always had, and **Reset** puts it back there. The two work together: window opacity fades the whole overlay, then background opacity fades what remains.
- **No more stray latch on the corner.** The bottom-right corner used to show a permanent diagonal hatch to advertise that it could be dragged, which made it look like a deliberate decoration and could be mistaken for a glitch. All four corners now look identical at rest: a faint outline appears only while the pointer is over one or a resize is in progress, and dragging still works from any of them.
- **The panel follows the digits both ways.** When the number got shorter the background used to stay at whatever width it had grown to, because the old auto-fit could only grow. It now narrows as well, down to a two-digit width so a lone `0` never collapses to a sliver, and it can be switched off with the new **Fit to digits** checkbox on the Appearance tab if you would rather keep the size you set yourself.

### Quick Adjust
- **Adding time can exceed the starting countdown.** `+1m` (and `+10s`) now push the countdown past the value it was originally set to instead of stopping there. The timer keeps running from the new value.
- **Subtracting stops at zero.** It no longer silently clamps; countdown modes rest at zero, count-up never goes below zero, and Pomodoro/Interval stay inside the current phase so a phase cannot be left overdue.
- **Adjusting works while paused too,** so a timer can be set up before it starts.
- **The window no longer shrinks when you use them.** The automatic text hug could collapse the box to its 80 px minimum whenever the display was short, such as a paused timer at `0`, and that tiny size was then saved as your own. Hugging is now floored at a two-digit width, so a bare `0` keeps a sensible shape.
- **Quick adjust from Settings no longer resizes the Settings window.** Window geometry changes are now pinned to the timer, so the dialog and the overlay can no longer steal each other's size.

### Right-Click Menu
- **The menu stays on screen.** Right-clicking near the right edge now opens it to the left of the click instead of running off the screen, and near the bottom it opens upwards. It is placed correctly on the first frame, so it never flashes off-screen and jumps back.
- **Its corners are rounded** to match the highlight that follows the mouse over each option, and the curve is smooth rather than faceted. The outline used to be built from eight straight segments per corner, which showed as a pale staircase; it is now drawn at a fixed high resolution.
- **The Reset icon points the right way.** Its arrowhead now sits at the open end of the ring and points out of the gap, so it reads as a proper refresh arrow rather than a tick crossing the stroke.

### Settings Search
- **Typing stays in the search box.** It used to lose the caret after the first letter, and again when the last letter was deleted, so every word had to be started with a new click. The cursor now stays put until you click somewhere else.
- **Results can be edited on the spot.** Each match shows the real control for that setting, so a value can be changed without leaving the search.
- **Each result has a jump arrow.** It opens the setting's own tab and briefly pulses an outline around the exact row, so it is obvious which one it landed on.

### Settings
- **The dialog opens in the middle of the screen,** the same place every time. Windows used to cascade it wherever it liked, which could leave it flush against a corner or with its title bar off the top of the screen on a small display.
- **"Keep current" instead of a second Cancel.** The button that dismisses the Restore Defaults prompt sat directly above the footer's own Cancel and said the same word, so it was unclear which one closed what.

### Notes
- **One note, saved between launches.** Left-click the timer to open a note window underneath it, type, and the text is kept automatically.
- **It closes when you click the timer again**, and not before. Clicking another window, the desktop, or anywhere else leaves the note where it is, so it can sit beside your work.
- **A blank page, framed in your timer's colour.** There is no title bar, header, close button, counter or hint text: just the writing. The frame uses the timer's number colour, and the page behind the text uses the timer's own background.
- **The page is see-through, the writing is not.** The note now has a real see-through surface, so the background fades towards whatever is behind it while the text stays fully solid. Its opacity is adjustable on the Notes tab, from fully solid to almost invisible, and starts on **Same as timer background**, which matches the timer panel's own fade.
- **The frame can be turned off.** A "Show a border" option on the Notes tab removes it, letting the text use the space the border took.
- **Its corners can be rounded.** A "Corner radius" slider on the Notes tab shapes the window itself, so the corners are genuinely cut away rather than drawn over. **Same as timer** matches the timer's own corners. The curve is drawn at a fixed high resolution, so a large radius stays smooth instead of turning into a staircase. Rounded corners and the see-through page work together, so a faded note has soft corners too.
- **The text has its own colour,** with a picker on the Notes tab, or it can be left following the timer's numbers. The caret uses the text colour, and selected text is highlighted in a translucent version of the frame colour.
- **It fills the block, wraps, and scrolls.** Long notes wrap at the window edge and scroll down inside the panel instead of overflowing.
- **It follows the timer.** Drag the timer anywhere and the note travels with it, staying centred underneath, so the two can never be separated.
- **The edges can be dragged to resize it,** and it does not have to stay square. The note re-centres under the timer as it grows or shrinks, so it always stays beneath the panel. The size is remembered. Resizing can be switched off on the Notes tab, which also has width and height fields and a Reset button.
- **Double-click still pauses the timer.** A single click waits out the double-click window first, so a double-click never pops the note open as well.
- **Global hotkeys are paused while you type** so a bound letter types instead of firing its shortcut.
- **A Notes tab in Settings** holds the whole note text, with its own **Save Note** and **Clear Note** buttons. Saving or clearing there updates an open note window straight away, and Cancel does not undo a note you already saved.

### Under the Hood
- Removed dead code, made the settings enums derive their defaults, and cleared every Clippy warning in the project.

## What's New in v1.3.2

### Global Hotkeys
- **Custom hotkeys.** Add your own extra bindings on the Hotkeys tab: pick any action from a dropdown, press Record, and that key does it too. `+` adds another row and `−` removes one. The built-in keys keep working, and a key already in use is reported instead of silently failing.

### About Tab
- **Simpler About page.** Version, a one-line description, a button that opens the GitHub repository, and the update check. The system details, settings-file path and hardcoded hotkey list are gone.
- **Pre-release updates are on the About page too**, right next to the update button, so the option sits with the thing it affects.

### Updates
- **Opt in to pre-release updates.** A new setting under Behavior ("Offer work-in-progress builds") makes the updater look at pre-release tags such as `v1.3.2-wip`, which GitHub hides from the normal "latest release" endpoint. Off by default.
- **The updater now downloads the installer, not the portable exe.** It used to take the first `.exe` it found, which was the bare `GreenTimer.exe`. It now prefers an `.msi`, then an Inno Setup `*_Setup_*.exe`, and never the portable binary.
- Update prompts and downloads keep the correct file extension, so an `.msi` opens with Windows Installer instead of being run as a program.

### Installer & Packaging
- **Standalone exe now has its own icon.** The icon and version details are compiled into `GreenTimer.exe`, so a single-file download shows the Green Timer icon in Explorer, on the desktop, and in Alt-Tab instead of the generic executable icon. It no longer needs the separate `.ico` beside it.

### Timer Modes & Controls
- **Interval (HIIT) Mode**: Configurable Work, Rest, and Rounds with automatic phase transitions.
- **Target Time Mode**: Count down to a specific 24-hour local clock time (e.g. `17:00`).
- **Quick Adjust**: Nudge the timer on the fly (`-1m`, `-10s`, `+10s`, `+1m`) without stopping it.
- **Hide Leading Zeros**: Compact digit display option (e.g. `5:00` instead of `05:00`).
- **Auto-Reset on Zero** (loop countdowns) and **Warning Beeps** (10s and 3-2-1 cues).
- **Lap History**: Collapsible lap log with split times, **Copy CSV**, and **Clear Laps**.

### Themes, Visuals & Polish
- **5 New Built-in Themes**: Cyberpunk Neon, Minimal Glass, Retro LCD, Warm Paper, and High Contrast.
- **Custom Theme Builder**: Create, save, and apply your own custom color/background/border themes.
- **Coherent Theming Everywhere**: Themes now style the overlay, Settings window, right-click menu, taskbar icon, and system tray icon.
- **Smart Contrast Warning**: Alerts you in Settings if text and background colors have low contrast.
- **Visual Upgrades**: Custom label above timer, gradient progress fill, warning/overdue pulse animation, text drop shadow, **Compact Mini-Mode**, **Hover-to-Fade**, and **Show Background** toggle.
- **Full Rotation & Crisp Corners**: Rotating 90°/270° now rotates the window, background, and sprite assets cleanly; themed borders no longer clip at rounded corners.

### Behavior, UX & Menu
- **Pop-Out Right-Click Menu**: Redesigned with theme-matched styling, crisp vector icons, auto-dismiss on click-outside, and a **Right-Click Menu Customizer** in Settings.
- **4-Corner Draggable Resize**: Resize smoothly from any corner when unlocked.
- **Settings Search Bar**: Quickly filter and jump to any setting across tabs.
- **Dynamic Settings**: Options now appear only when relevant to the active mode/style.
- **Saved Profiles & Per-App Auto-Switch**: Save/load named setups and bind profiles to specific windows.
- **Auto-Start on Launch**, **Magnetic Edge Snapping**, **Import/Export JSON**, and global hotkeys for **Show/Hide** (`F11`) and **Mini-Mode** (`F12`).
- **Hover Tooltips**: Short descriptions appear after hovering over non-self-explanatory option labels.

### Project & Fixes
- Fixed Settings window taskbar icon appearing as a black square.
- Updated system tray icon & menu with live theming and new quick toggles.
- Organized Rust source into `src/core/`, `src/ui/`, and `src/system/`.

---

**AI assistance disclosure:** parts of this project were written with the help of an AI coding assistant, under human direction and review. This project is not affiliated with or endorsed by any AI model provider. AI-assisted code can contain mistakes a human would not have made; see the [README](https://github.com/LvSpook/Green-Timer#-ai-assistance-disclosure) for details.

