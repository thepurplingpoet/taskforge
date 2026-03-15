# TaskForge

A zero-dependency, privacy-first task manager with XP, streaks, and full customization. No accounts, no servers, no tracking. Your data stays on your device.

**Use it now:** [thepurplingpoet.github.io/taskforge](https://thepurplingpoet.github.io/taskforge/)

**Or download the single HTML file** (`taskforge.html`) and run it completely offline — no internet needed, ever.

---

## Table of Contents

1. [Two Ways to Use TaskForge](#two-ways-to-use-taskforge)
2. [Getting Started](#getting-started)
3. [Installing as an App](#installing-as-an-app)
4. [Interface Overview](#interface-overview)
5. [Adding Tasks](#adding-tasks)
6. [Managing Tasks](#managing-tasks)
7. [Subtasks](#subtasks)
8. [Filtering and Sorting](#filtering-and-sorting)
9. [XP and Leveling System](#xp-and-leveling-system)
10. [Streak Tracking](#streak-tracking)
11. [Stats Dashboard](#stats-dashboard)
12. [Settings and Customization](#settings-and-customization)
13. [Themes](#themes)
14. [Tags](#tags)
15. [How Your Data Is Saved](#how-your-data-is-saved)
16. [Data Import and Export](#data-import-and-export)
17. [Keyboard Shortcuts](#keyboard-shortcuts)
18. [Drag-and-Drop Reorder](#drag-and-drop-reorder)
19. [Use Cases](#use-cases)
20. [Privacy and Data Isolation](#privacy-and-data-isolation)
21. [Self-Hosting / Deploying Your Own Instance](#self-hosting)
22. [Technical Details](#technical-details)
23. [Troubleshooting](#troubleshooting)
24. [License](#license)

---

## Two Ways to Use TaskForge

TaskForge is available in two forms. Both have identical features. Choose whichever fits your workflow.

### Option A: Hosted PWA (recommended for mobile)

Visit [thepurplingpoet.github.io/taskforge](https://thepurplingpoet.github.io/taskforge/) in any browser. Your data autosaves to your browser's localStorage on every change — close the tab, come back tomorrow, everything is there. You can install it as a standalone app on your phone or desktop for a native-app experience (see [Installing as an App](#installing-as-an-app)).

**Best for:** Phone users, people who want install-and-forget simplicity, anyone who doesn't want to manage files.

### Option B: Standalone HTML File (complete offline experience)

Download `taskforge.html` and open it directly in any browser. This version uses a self-modifying save mechanism — when you click 💾 or press `Ctrl+S`, the app reads its own source code, embeds your current data into it, and downloads a new copy. Open that new copy next time and your tasks are baked right into the file.

No internet. No localStorage. No dependencies. Just a file that carries its own state.

**Best for:** Privacy maximalists, offline-first users, people who want a portable file they can put on a USB stick or share directly.

### Feature Comparison

| | Hosted PWA | Standalone HTML |
|---|---|---|
| Works offline | ✅ (after first load) | ✅ (always) |
| Autosaves | ✅ (localStorage) | ❌ (manual save to file) |
| Installable as app | ✅ (PWA install prompt) | ⚠️ (Chrome shortcut only) |
| Portable across devices | Via Export JSON | Copy the file |
| Works without internet ever | ❌ (needs first load) | ✅ |
| Zero browser storage used | ❌ (uses localStorage) | ✅ |
| Data survives clearing browser data | ❌ | ✅ (it's in the file) |

---

## Getting Started

### Hosted Version

1. Visit [thepurplingpoet.github.io/taskforge](https://thepurplingpoet.github.io/taskforge/).
2. Start adding tasks using the input bar at the bottom.
3. That's it. Your data autosaves.

### Standalone HTML Version

1. Download `taskforge.html` from this repository.
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge).
3. Start adding tasks.
4. Press **💾** or `Ctrl+S` / `Cmd+S` to save. A new file downloads with your data embedded.
5. Next time, open the **saved copy** — not the original.

> **Important (standalone only):** Always open the most recently saved copy. The original download starts with zero tasks. Each save produces a new file containing everything.

---

## Installing as an App

The hosted version can be installed as a standalone app that looks and feels native.

### Android (Chrome)

1. Visit [thepurplingpoet.github.io/taskforge](https://thepurplingpoet.github.io/taskforge/).
2. Tap the three-dot menu → **"Install app"** or **"Add to Home screen."**
3. TaskForge appears on your home screen with its own icon.

### iOS (Safari)

1. Visit the link in Safari.
2. Tap the **Share** button → **"Add to Home Screen."**

### Desktop (Chrome / Edge)

1. Visit the link.
2. Click the **install icon (⊕)** in the address bar, or go to the three-dot menu → **"Install app."**

### Standalone HTML — Desktop Shortcut

If you're using the standalone file and want a standalone window:

1. Open `taskforge.html` in Chrome.
2. Three-dot menu → **"More tools"** → **"Create shortcut."**
3. Check **"Open as window"** → click **Create.**

---

## Interface Overview

The interface has four main zones:

**Header bar** (top, sticky): App name and three buttons — Stats (📊), Settings (⚙️), and Save/Export (💾). On the hosted version, the 💾 button downloads a backup file. On the standalone version, it's your primary save mechanism. A red dot appears on it when you have unsaved changes.

**XP section** (below header, optional): Current level, XP progress bar, and streak counter. Hidden if you disable XP in settings.

**Filter bar** (below XP): Scrollable row of filter buttons — All, Active, Completed, plus any tags that have tasks assigned. Each shows a count badge.

**Task list** (main area): Tasks grouped into Active and Completed sections. Each task shows its name, optional notes, subtasks, tag, XP value, due date, and action buttons on hover.

**Add bar** (bottom, fixed): Input field for adding tasks, with an ⚡ button to expand quick-add options (priority, tag, XP, due date).

---

## Adding Tasks

### Quick Add

1. Type a task name in the bottom input bar.
2. Press **Enter** or click **Add**.

The task is created with default settings: no priority, no tag, default XP value (configurable in settings), no due date.

### Adding with Options

1. Click the **⚡ button** to expand the quick-add panel.
2. Set any combination of:
   - **Priority:** Cycles through None → 🟢 Low → 🟡 Medium → 🔴 High → None.
   - **Tag:** Cycles through None → your configured tags → None.
   - **XP:** Number field. Leave blank for the default XP value.
   - **Due date:** Date picker.
3. Type the task name and press Enter or Add.
4. Options reset after each task is added.

---

## Managing Tasks

### Completing a Task

Click the **checkbox** on the left of any task. It moves to the Completed section with a strikethrough. If XP is enabled, you earn the task's XP and a confetti animation plays.

Click again to **uncomplete**. XP is subtracted back.

### Editing a Task

Click the **✏️ button** (visible on hover; always visible on mobile). The edit modal lets you change:

- **Name** — the task title.
- **Notes** — longer descriptions or context.
- **Priority** — None, Low, Medium, or High.
- **Tag** — select from your configured tags, or None.
- **XP** — the XP awarded on completion.
- **Due date** — calendar date picker.
- **Subtasks** — add, edit, or remove checklist items (see below).

Click **Save** to apply, or **Cancel** / click the backdrop / press Escape to discard.

### Deleting a Task

Click the **🗑️ button** on hover. A confirmation dialog appears if "Confirm Delete" is enabled in settings (on by default).

Deleted tasks are gone permanently. Use Export JSON as a backup before bulk deletions.

---

## Subtasks

Any task can have a checklist of subtasks — smaller steps within a larger task.

### Adding Subtasks

1. Open the edit modal (✏️).
2. Scroll to the **Subtasks** section.
3. Type a name in "Add subtask..." and press **Enter** or click **+**.
4. Repeat as needed. Click **Save**.

### Completing Subtasks

Click a subtask in the task list to toggle it. Completed subtasks get a strikethrough. Subtask completion is independent of the parent task.

### Editing and Removing Subtasks

In the edit modal, each subtask has an editable text field and a **×** button to remove it.

### Disabling Subtasks

Settings → Features → toggle **Subtasks** off. Existing subtask data is preserved but hidden.

---

## Filtering and Sorting

### Filters

The filter bar shows:

- **All** — every task, grouped into Active and Completed.
- **Active** — only incomplete tasks.
- **Completed** — only completed tasks.
- **Tag filters** — one button per tag that has at least one task. Only appears when relevant.

Each button shows a **count badge**.

### Sort Order

Tasks are automatically sorted:

1. Incomplete first, then completed.
2. Within incomplete: **High → Medium → Low → No priority.**
3. Within the same priority: **newest first** (by creation date).

Override with drag-and-drop (see [Drag-and-Drop Reorder](#drag-and-drop-reorder)).

---

## XP and Leveling System

An optional gamification layer. Complete tasks to earn XP and level up.

### Leveling Formula

- Level 1 requires 100 XP.
- Level 2 requires 200 XP (300 total to reach Level 3).
- Level N requires N × 100 XP.

Higher levels take progressively more effort.

### Default XP

Every new task gets a default XP value (configurable in Settings → Default XP Per Task). Override per-task in the quick-add panel or edit modal.

### Disabling XP

Settings → Features → toggle **XP System** off. The XP bar, level display, and XP badges all disappear. Data is preserved — toggle it back on anytime.

---

## Streak Tracking

Tracks consecutive days you've completed at least one task.

- Complete a task today after completing one yesterday → streak increments.
- First completion after a gap → streak resets to 1.
- Skip a day entirely → streak resets to 0.
- **Best streak** (all-time record) is tracked separately.

Displayed below the XP bar as "🔥 Streak: Xd" and "🏆 Best: Xd."

Disable in Settings → Features → **Streak Tracking**. Data still tracked internally.

---

## Stats Dashboard

Click **📊** in the header. Shows:

- **Level** and **Total XP** — lifetime progress.
- **Current Streak** and **Best Streak** — daily consistency.
- **Done Today** and **This Week** — recent activity.
- **Active** — currently incomplete tasks.
- **All-Time Done** — total tasks ever completed.
- **Tag Breakdown** — task count per tag.

---

## Settings and Customization

Click **⚙️** in the header.

### App Name

Change "TaskForge" to anything. The header, browser tab title, and download filename all update. Create purpose-specific instances: "Study Tracker," "Sprint Board," "Habit Log," etc.

### Feature Toggles

| Toggle | Controls |
|--------|----------|
| **XP System** | Level/XP bar and XP badges on tasks |
| **Streak Tracking** | Streak counter below XP bar |
| **Priority Indicators** | Colored left borders (red/yellow/green) |
| **Subtasks** | Subtask checklists inside tasks |
| **Confirm Delete** | Confirmation dialog before deleting |

All default to **on**. Toggling off hides UI but preserves data.

### Default XP Per Task

Number field for the XP value assigned to new tasks when not specified. Default: 10.

---

## Themes

Five color themes, switchable in Settings → Theme.

| Theme | Style |
|-------|-------|
| **Ember** (default) | Dark background, orange/amber accents |
| **Ocean** | Deep navy, cyan/teal accents |
| **Forest** | Dark green, sage/green accents |
| **Midnight** | Deep indigo, purple/lavender accents |
| **Paper** | Light cream, warm brown accents (light mode) |

Affects all UI: backgrounds, borders, text, accents, XP bar gradient, tag colors, browser theme-color.

---

## Tags

Customizable labels for categorization and filtering.

### Defaults

Four starting tags: **Work**, **Personal**, **Health**, **Learning**. Fully editable.

### Managing Tags

In Settings → Tags:

- **Add:** Type a name (max 20 characters), press Enter or click Add.
- **Remove:** Click **✕** on any tag chip. Removing a tag from settings doesn't remove it from tasks already using it.

### Using Tags

- **Quick add:** Click the Tag button in the quick-add panel to cycle through tags.
- **Edit modal:** Select from the dropdown.
- **Filtering:** Tags with assigned tasks appear as filter buttons.

Tags are auto-colored in a rotating palette: indigo, teal, red, purple.

---

## How Your Data Is Saved

### Hosted Version (GitHub Pages)

Data **autosaves to localStorage** on every change. Close the tab, reopen it days later — everything is there. No manual action needed.

The **💾 button** (or `Ctrl+S`) downloads a backup file — an HTML snapshot with your data embedded. Use this to transfer data to another device, keep an offline archive, or migrate to the standalone version.

### Standalone HTML Version

The file uses a **self-modifying save** mechanism. The HTML source contains a line:

```javascript
const SAVED_DATA = {"tasks":[],"settings":{...}};
```

When you save:

1. TaskForge reads its own HTML source.
2. Finds the `SAVED_DATA` line with a regex.
3. Replaces it with your current tasks and settings serialized as JSON.
4. Downloads the updated HTML as a new file.

The result is a byte-for-byte identical app with only the data line changed. Open the new file tomorrow — everything is loaded.

**There is no autosave in standalone mode.** If you close the tab without saving, unsaved changes are lost. The red dot on 💾 reminds you when changes are pending.

### Recommended Workflow (Standalone)

1. Open the most recently saved copy.
2. Work with tasks.
3. Save (`💾` or `Ctrl+S`) before closing.
4. Replace the old file with the new one.

### Filename

Downloads are named after your app name (lowercased, spaces → underscores) with `.html`. E.g., "Study Tracker" → `study_tracker.html`.

---

## Data Import and Export

Available in Settings → Data. Works identically in both versions.

### Export JSON

Downloads a `.json` file with your complete task list and settings. Use for backups or transferring data between devices/versions.

### Import JSON

Opens a file picker. Select a previously exported `.json` file. Tasks and settings are loaded from it. A confirmation alert appears on success.

> **Note:** Importing overwrites current tasks. Export first if you want to keep existing data.

### Clear All

Deletes every task and resets all stats (XP, streaks, completion counts) to zero. Settings (theme, tags, app name, toggles) are preserved. Confirmation dialog appears first.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+S` / `Cmd+S` | Save/download file (prevents browser's save dialog) |
| `Escape` | Close any open modal |
| `/` | Focus the add-task input (when no modal is open and no input is focused) |

---

## Drag-and-Drop Reorder

Click and hold a task, drag it to a new position, and drop. The new order is preserved when you save.

> **Note:** Drag-and-drop uses the HTML5 drag API, which works on desktop browsers. On mobile, task ordering follows the automatic sort (priority, then creation date).

---

## Use Cases

TaskForge is a blank canvas. Some ideas:

**Daily to-do list** — Default setup. Add tasks each morning, check them off, save before bed.

**Habit tracker** — Tags like "Morning Routine," "Exercise," "Reading." XP and streaks for motivation. Clear completed weekly.

**Sprint board** — Rename the app to your sprint. Tags for "To Do," "In Progress," "Review." Priorities for urgency. Disable XP.

**Study planner** — Tags per subject. Subtasks for topics within a session. XP to track effort.

**Project tracker** — One file per project (standalone) or one browser per project (hosted). Subtasks for milestones. Notes for context. Due dates for deadlines.

**Grocery/shopping list** — Disable XP, streaks, priorities. Just add/complete/delete.

---

## Privacy and Data Isolation

**Your data never leaves your device.** There is no server, database, analytics, or tracking of any kind.

**Hosted version:** Each visitor's data lives in their own browser's localStorage, completely isolated. Your tasks are invisible to everyone else — even people visiting the exact same URL. Different browser, different device, different person = completely separate data. The GitHub Pages server only serves static files; once loaded, the app makes zero network requests.

**Standalone version:** Data is inside the HTML file on your disk. It never touches the network.

**The only way data moves** is if you explicitly export it (JSON or file download) and share it yourself.

> **Note:** If two people share the same browser profile on the same device, they share localStorage. In practice this is rare — different people use different devices or browser profiles.

---

<a name="self-hosting"></a>

## Self-Hosting / Deploying Your Own Instance

Want your own URL? Fork this repo and deploy to GitHub Pages:

1. Fork or create a new repository.
2. Ensure the file structure is:
   ```
   ├── index.html
   ├── manifest.json
   ├── sw.js
   ├── taskforge.html    ← standalone version
   ├── README.md
   └── icons/
       ├── icon-192.png
       ├── icon-512.png
       ├── icon-maskable-192.png
       ├── icon-maskable-512.png
       └── favicon.png
   ```
3. Go to **Settings → Pages → Deploy from a branch → main / root (/).**
4. Your instance is live at `https://<username>.github.io/<repo>/` in 1-2 minutes.

Works with any static hosting: Netlify, Cloudflare Pages, Vercel, or even a local server (`python3 -m http.server 8000`).

---

## Technical Details

### File Size

~60 KB with no tasks. Each task adds roughly 200-500 bytes. 1,000 tasks keeps the file under 500 KB.

### Browser Compatibility

Standard HTML5, CSS3, ES6. Works on Chrome, Firefox, Safari, Edge (2020+). Does not work on Internet Explorer.

### Zero Dependencies

No external scripts, stylesheets, fonts, or APIs. The standalone file is entirely self-contained — CSS, JS, icons, and manifest are all inlined or base64-encoded. The hosted version uses separate files for the manifest and service worker (required for PWA install prompts) but still loads zero third-party resources.

### PWA Support

The hosted version has a proper `manifest.json` and `sw.js` (service worker) enabling native install prompts and offline caching. The standalone file has inlined equivalents that work when served over HTTP.

### Data Storage

**Hosted:** localStorage (autosave on every change). **Standalone:** No browser storage at all — data lives in the file itself via the self-modifying save mechanism. Both versions support JSON export/import for cross-version data transfer.

### The Self-Modifying Save Mechanism

The standalone file contains a JavaScript line that is both executable code and a serialization target:

```javascript
const SAVED_DATA = {"tasks":[],"settings":{...}};
```

On save, the app reads its own HTML via `document.documentElement.outerHTML`, regex-replaces that line with the current state, and triggers a Blob download. The result is a functionally identical HTML file with only the data line changed.

---

## Troubleshooting

**"I opened the standalone file but my tasks are gone."**
You're opening the original file, not the saved copy. Check your downloads folder for the most recent version. The original always starts empty.

**"The install/PWA option doesn't appear."**
PWA install only works over HTTPS or localhost. Use the [hosted version](https://thepurplingpoet.github.io/taskforge/) or run `python3 -m http.server 8000` locally. For the standalone file, use Chrome's "Create shortcut → Open as window" instead.

**"I cleared my browser data and lost my tasks (hosted version)."**
The hosted version stores data in localStorage, which is wiped when you clear browser data. Use the 💾 button periodically to download backup files. The standalone version is immune to this since data lives in the file.

**"Ctrl+S opens the browser's save dialog instead."**
Click anywhere inside the app first to ensure it has focus, then try again. TaskForge intercepts `Ctrl+S` and triggers its own save.

**"My tasks are out of order."**
Tasks are auto-sorted by: completion status → priority → creation date. Drag-and-drop custom ordering is preserved within the same priority/completion group.

**"I accidentally deleted a task."**
There is no undo. Enable "Confirm Delete" in settings. For important data, export JSON as a backup before making changes.

**"Tags I removed from settings still show on tasks."**
Removing a tag from settings removes it from the picker, not from tasks already using it. Edit those tasks individually to change the tag.

**"Can I use both versions and sync data between them?"**
Yes. Use **Export JSON** from one version and **Import JSON** into the other. The JSON format is identical. The 💾 button on the hosted version also produces a standalone HTML file you can open directly.

---

## License

TaskForge is free to use, modify, and distribute. There is no tracking, telemetry, or analytics of any kind.
