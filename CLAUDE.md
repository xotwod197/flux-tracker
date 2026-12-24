# CLAUDE.md — Flux project notes

**Read this first.** This file is the hand-off between work sessions on different machines and
different Claude accounts. It holds what Flux is, where things live, the rules Ramiro has set,
and a dated log of every change. **At the end of any session that changes Flux, add an entry to
the Changelog below and commit it with the change.** Keep it short and factual.

This repo is public — never put passwords, share paths with server names, or anything
company-internal in here.

---

## What Flux is

Self-hosted personal task tracker. One HTML file (`Flux-Tracker.html`) served by one
PowerShell script (`Start-Flux.ps1`) on `http://localhost:7789`. Data is a single
`flux-data.json` in a folder of the user's choosing (atomic writes, rotating backups, graceful
fallback if the folder is unreachable). Runs as a Chrome PWA (`--app=`) via a silent VBS launcher
and a scheduled task so it auto-starts at login.

Features: Dashboard (bento stat cards with sparklines), Kanban / List / Calendar views, task detail
sheet, subtasks, recurring tasks, tags with collapse, completion history, Pomodoro timer,
Comfy/Compact density toggle, light and dark mode, Apple-style date & time picker with optional
due time.

**Task data:** `due` is `YYYY-MM-DD` (or null); `dueTime` is optional `HH:MM` 24-hour and only
exists when a time was set (old tasks without it behave exactly as before).

Publicly it is referred to as **"Task App"** (on the portfolio site), not "Flux".

## Files

| File | Purpose |
|---|---|
| `Flux-Tracker.html` | The whole app — UI, logic, styling. Single self-contained file, no build step. Only external load is Google Fonts (Plus Jakarta Sans, Inter, JetBrains Mono); it falls back to system fonts offline. |
| `Start-Flux.ps1` | PS 5.1-compatible local server + JSON persistence. **The repo copy is the generic/public version** (`DataFolder` defaults to `Documents\Flux_Data`). Ramiro's personal install points at his own share — don't overwrite the repo copy with the personal one. |
| `Flux.vbs` / `Flux-AutoLaunch.vbs` | Silent launchers (start server, open the PWA). |
| `README.md` | Public README with the screenshot gallery. Update the gallery when the look changes. |
| `screenshots/` | 25 demo-data screenshots (`01-dashboard.png` … `25-collapsed-sidebar-dark.png`, 2880×1800 PNG; the time picker is 2880×2250) used by the README gallery. |
| `fluxdashboard.png` | Hero image at the top of the README. |
| `icons/` | App icon (SVG source + PNGs) and `manifest.webmanifest`, served by `Start-Flux.ps1`. Must sit next to the script. |

## Where things live (work PC)

- **Live install:** `C:\My Apps\Flux\` — this is what actually runs. Older versions kept beside it as
  `Flux-Tracker-BEFORE-TERMINAL.html`, `Flux-Tracker-TERMINAL.html`, `Flux-Tracker-IOS.html`,
  `Flux-Tracker-PRE-PICKER.html` (macOS look before the date/time picker),
  `Flux-Tracker-PRE-MENUS.html` (before the Apple menus/alerts update),
  `Flux-Tracker-PRE-CALENDAR.html` (before the calendar day/month panels).
- **Git clone:** `C:\Users\rherrera\github\flux-tracker\` — kept separate from the install.
- **Workflow:** edit/test in `C:\My Apps\Flux\Flux-Tracker.html` → copy it into the clone →
  `git add -A; git commit; git push` with the git CLI.
- Two Claude accounts are used (work + home). Neither can see the other's chat history — this
  file is the shared memory.

## Repo (universal) vs. work PC (personal) — differences that are on purpose

| File | Repo copy | `C:\My Apps\Flux` copy |
|---|---|---|
| `Flux-Tracker.html` | **Identical** — always copy the live file into the clone. | |
| `Start-Flux.ps1` | Generic: `DataFolder = $env:USERPROFILE\Documents\Flux_Data`, `AutoOpenBrowser = $true`, setup comments, `Test-DataFolder`. | Personal: DataFolder on Ramiro's own network share, `AutoOpenBrowser = $false`, `Test-NetworkShare`. **Logic must match** — port any code fix to both. |
| `README.md` | Public install guide + screenshot gallery. | Personal setup notes with his share paths. Not synced. |
| `Flux.vbs`, `Flux-AutoLaunch.vbs`, `LICENSE` | Same content (line endings may differ). | |

## Rules and preferences

- Keep it **one HTML file**, no frameworks, no CDNs (Google Fonts is the only exception), works offline.
- UI reference for controls: Apple iOS 27 UI Kit (Sketch). The date/time picker copies its
  "Compact Picker": Liquid Glass popover 320px, 13px corners, 12px side padding; header
  "Month YYYY ›" 17px semibold with blue chevron; weekday row 13px bold caps secondary;
  38px day circles, 20px numbers; today = blue text on 12% blue; selected = black circle
  (white in dark); today+selected = blue circle; Time row 52px with time pill (12% gray fill)
  and AM/PM segmented control (white thumb, #636366 in dark). Use it for any new pickers.
- No native browser date/time inputs and no `prompt()`/`confirm()`/`alert()` — use the in-app
  picker, `appAlert()` / `appConfirmDelete()` for dialogs, and the Apple pop-up menus for lists.
- **Main use: half a monitor — his Flux window is about 1264 x 1351px** (half of a 2560-wide
  screen), rarely full screen. Design and test at ~1264x1351 first, also check ~960px wide
  and full screen. (Narrow <=768px is the stacked phone layout.)
- Menus copy the kit's iPad menu: glass panel, 24-32px corners, 8px padding, 38px rows, 15px
  text, checkmark column, pill hover highlight, 1px separators, section titles. Alerts: glass
  card ~300px, 32px corners, 17px semibold title, 14px message, capsule buttons (Cancel gray,
  destructive red text, default blue fill); Esc = Cancel, focus starts on Cancel for deletes.
- `Start-Flux.ps1` must stay **PowerShell 5.1 compatible**.
- Current look is **macOS-style** (not iPhone/iOS): Plus Jakarta Sans, system grays, glass chrome,
  Apple/SwiftUI-style spring motion on buttons, hover and view changes. Don't drift back to the
  mint theme, the terminal look, or the iOS look — they're kept only as backups.
- Features and behaviour stay the same across redesigns; a restyle is a restyle.
- Flux is usually open on the **right half** of a vertical monitor, with another tool on the left.
  The UI has to show everything at that width without cramming.
- Before replacing the live file, keep the previous version as a `Flux-Tracker-<LOOK>.html`
  backup in `C:\My Apps\Flux`.
- Screenshots in the repo use **demo data only** — nothing real.

## Changelog (newest first)

### 2026-12-23
- **README screenshots refreshed — 11 → 25 views**, rendered from the current app (new icon, Cancel/Done
  picker): dashboard, kanban, list, calendar, day agenda + month list, date picker, time wheels,
  month/year wheels, pop-up menus, in-app alert, search, task detail, focus timer, weekly review, streak,
  at risk, in progress, time analytics, completion history, archive, settings, compact + collapsed,
  dashboard dark, kanban dark, collapsed sidebar dark. Old `01-dashboard-light`, `05-task-detail` …
  `11-collapsed-sidebar-dark` removed; `fluxdashboard.png` (README hero) replaced. Render method: real
  app file, mocked `/api` backend, frozen clock (Wed 2026-12-16 10:42), made-up demo data (projects Work,
  Home Lab, Study, Personal; no real hosts, shares, people or company details), 1440×900 @2x, Inter in
  place of Plus Jakarta Sans. The portfolio uses the same renders with the name swapped to "Task App".
- README feature list brought up to date: calendar day agenda + month list, click/double-click days,
  due times + compact picker with Cancel/Done, overdue after the due time, pop-up menus, segmented
  priority, in-app alerts, Work as the default project, focus timer task picker (breaks don't count),
  "Due now" notifications, fixed sidebar, density toggle, Back/Dashboard, app icon, safe saves.
- **App icon / logo**: blue gradient tile (#4FB2FF → #0A7AFF → #3D4FE0) with a white progress
  ring (~80%) and checkmark, Liquid Glass sheen. Source `icons/favicon.svg`; PNGs 192/512,
  maskable 512, apple-touch 180, favicon 32, plus `icons/manifest.webmanifest` (name "Flux",
  standalone). Inline copies in the HTML `<head>` (tab/window icon works even without the server
  routes). Sidebar shows the logo next to "Flux." (logo only in the collapsed rail).
  `<meta name="theme-color">` follows the in-app light/dark theme (PWA title bar).
- **`Start-Flux.ps1` (both copies)**: `IconFolder` config + `Send-FileResponse` (binary-safe) +
  route serving `/manifest.webmanifest`, `/favicon.svg|png`, `/apple-touch-icon.png`,
  `/icon-192.png`, `/icon-512.png`, `/icon-maskable-512.png` from `.\icons`. Needs a server
  restart to take effect; the installed Chrome app must be uninstalled + reinstalled to pick
  up the new icon (Chrome keeps the icon it captured at install). Personal copy backed up as
  `C:\My Apps\Flux\Start-Flux-PRE-ICON.ps1`.
- **Date/time picker: Cancel and Done buttons** at the bottom of the popover (filled the empty
  space under the time wheels). Cancel puts back the date/time from when the popover opened;
  Done keeps the changes. Esc = Cancel, Enter = Done. Clicking outside still just closes it
  and keeps the changes. Time wheels made a little shorter (172px) so the popover is compact.
  The Calendar page's month/year jump has no buttons (it updates as you scroll).

### 2026-12-21
- **Apple date & time picker** (copied from the iOS 27 UI Kit "Compact Picker"):
  - Task sheet "Due" field is now pills — `Dec 24, 2026` + `2:30 PM` + ✕ clear — instead of
    Chrome's native date input. Clicking opens a Liquid Glass popover: month grid, ‹ › month
    arrows, tap the "December 2026 ›" header for month/year wheels, Time row with time pill
    (opens hour/minute wheels) and AM/PM segmented control, ✕ to remove the time.
  - Keyboard: arrows move days, PageUp/PageDown change month, Enter picks, Esc closes the
    popover only (not the sheet). First click outside only dismisses the popover.
  - **New optional field `dueTime`** ("HH:MM"). Shown as "Today, 2:30 PM" on cards, list,
    detail, search, review/at-risk pages; list sorts same-day tasks by time; recurring copies
    keep the time.
  - A task due today with a time is **overdue once that time passes** (was date-only).
  - Notifications check every minute; timed tasks notify "Due now" at their time.
  - **Calendar page** restyled to the kit: "December 2026 ›" header opens the month/year
    wheels, round ‹ › arrows, "Today" pill, caps weekday row, day-number circles (today = blue
    filled), timed tasks show a short time ("2:30p") and are sorted by time within the day.
  - Previous version kept as `Flux-Tracker-PRE-PICKER.html` in `C:\My Apps\Flux`.
- **Server fixes ported to the repo's generic `Start-Flux.ps1`**: 25 MB write cap, explicit
  UTF-8 (no BOM) read/write and UTF-8 request reader. Generic settings kept.
- **Calendar page: day agenda + month list under the grid** (the space below was empty):
  - Single click a day = select it (black circle; today = blue). Double-click = New Task on
    that day (was single click). Arrow keys move the selection; Enter = new task.
  - Left panel: the selected day — tasks due that day (all-day first, then by time), check
    circle to complete, project color bar, time / priority; "+" adds a task on that day.
    When today is selected it also lists Overdue tasks.
  - Right panel: the month — segmented To Do / Done. To Do = open tasks due this month,
    grouped by day (overdue days in red). Done = tasks completed this month (including
    auto-archived), newest first. Clicking a day header selects that day.
  - Panels sit side by side when there's room (>= ~700px content), stacked otherwise.
    Both follow the view's project/tag filter.
- **Apple alerts** replace the browser's confirm/alert boxes: delete task (detail page), delete
  project (says how many tasks go with it), Import JSON (bad file / replace-all confirm).
- **Apple pop-up menus** replace Chrome's native dropdown lists for every `select.form-select`
  and `select.history-toolbar-select` (task sheet Project/Status/Repeat, Completion History
  filters, Pomodoro task). The real `<select>` stays hidden and keeps the value and `change`
  events, so other code is unchanged. Keyboard: ↑/↓, Enter, Esc, type a letter to jump.
  Project items show their color dot; `<optgroup>` becomes a section title.
- **Priority** in the task sheet is now a Low / Medium / High segmented control.
- **List view at half-screen**: the title column was squeezed to ~25px at ~960px wide. The
  table now adapts to its own width (container queries): narrower columns under 860px, the
  Project column hides under 720px (a project color dot shows before the title instead),
  Priority and Due hide under 520px.
- **Pomodoro picks the task**: "Focusing on" menu in the timer (In Progress / To Do sections,
  remembers your choice). Only Focus sessions add time, only to the chosen task — breaks no
  longer count as task time. Task detail page has a **Start Focus** button.
- **New tasks default to the "Work" project** (task sheet and quick add) via `defaultProjectId()`
  — matches a project named "Work" (any case), falls back to the first project. Inside a
  project view, new tasks still go to that project.
- **Sidebar fixed in place** on desktop widths (>768px): the motion layer had set
  `.sidebar { position: relative }`, which cancelled the original sticky sidebar so it scrolled
  away with the page. Now sticky + full height like the top bar; only the open view scrolls
  (sidebar scrolls internally, scrollbar hidden, only if its own content is taller than the window).
  Phones/narrow (<=768px) keep the stacked layout.
- `C:\My Apps\Flux\Flux-AutoLaunch.vbs` updated to the repo's universal version (finds the PWA
  from Chrome or Edge); old one kept as `Flux-AutoLaunch-OLD.vbs`.

### 2026-10-15
- **macOS redesign** (`9b55983`): Apple-style spring motion, Back/Dashboard navigation,
  README rebuilt with an 11-image screenshot gallery (`screenshots/`), new `fluxdashboard.png`.
  Replaced the iOS look from the day before. Features unchanged.
- Added this `CLAUDE.md`.

### 2026-10-14
- **iOS redesign**: Plus Jakarta Sans, system colors, glass chrome, segmented controls, splash
  screen. (Superseded by the macOS look the next day; kept as `Flux-Tracker-IOS.html` locally.)
- **Terminal redesign** earlier the same day: bento dashboard, sparklines, Comfy/Compact density
  toggle, boot-sequence splash. The bento dashboard, sparklines and density toggle carried
  forward into the later looks; the terminal styling did not.
- Removed a duplicate HTML file and refreshed `fluxdashboard.png`.

### 2026-07-02 and earlier
- Apr–Jul 2026: original mint-theme build, several "Add files via upload" revisions of
  `Flux-Tracker.html`, LICENSE added. (Pre-dates this file; details not recorded.)

## Open items

- Quick add (`#project !high ^tomorrow +tag`) has no time syntax yet.
