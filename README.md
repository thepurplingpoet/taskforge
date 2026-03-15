# TaskForge

A local-first, zero-dependency task manager that runs entirely from a single HTML file. No accounts, no servers, no internet required. Your data lives inside the file itself — open it in any browser, on any machine, and your tasks are right there.

---

## Table of Contents

1. [Philosophy](#philosophy)
2. [Getting Started](#getting-started)
3. [Installing as a PWA](#installing-as-a-pwa)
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
15. [Saving Your Data](#saving-your-data)
16. [Data Import and Export](#data-import-and-export)
17. [Keyboard Shortcuts](#keyboard-shortcuts)
18. [Drag-and-Drop Reorder](#drag-and-drop-reorder)
19. [Use Cases](#use-cases)
20. [Technical Details](#technical-details)
21. [Troubleshooting](#troubleshooting)

---

## Philosophy

TaskForge is built on a simple idea: **a file that carries its own state**. There is no database, no cloud sync, no localStorage. The HTML file contains both the application code and your data. When you save, TaskForge rewrites itself — it reads its own source, replaces the data line with your current state, and downloads a new copy. Open that new copy tomorrow and everything is exactly as you left it.

This means:

- It works offline, always.
- It works on any OS, any browser, any device.
- Your data never leaves your machine unless you choose to share the file.
- There is zero setup — just open the file.

---

## Getting Started

1. **Download** the `taskforge.html` file.
2. **Open** it in any modern browser (Chrome, Firefox, Safari, Edge).
3. **Start adding tasks** using the input bar at the bottom of the screen.
4. When you're done, press the **💾 save button** (or `Ctrl+S` / `Cmd+S`) to download an updated copy with your data baked in.
5. **Next time**, open the saved copy — not the original — to continue where you left off.

> **Important:** Always open the most recently saved copy of the file. The original download has no data in it. Each save produces a new file with your current tasks and settings embedded.

---

## Installing as a PWA

TaskForge includes a web app manifest and service worker so you can install it as a standalone app on your desktop or phone.

**The catch:** PWA installation requires the file to be served over HTTP, not opened directly as a `file://` URL. Here's how to do it:

### Method 1: Local HTTP Server (recommended)

Open a terminal in the folder containing `taskforge.html` and run:

```
python3 -m http.server 8000
```

Then navigate to `http://localhost:8000/taskforge.html` in your browser.

- **Chrome/Edge (desktop):** Click the install icon (⊕) in the address bar, or go to the three-dot menu → "Install app."
- **Chrome (Android):** Three-dot menu → "Add to Home screen" or "Install app."
- **Safari (iOS):** Tap the Share button → "Add to Home Screen."

Once installed, the app opens in its own window with the TaskForge icon and no browser chrome.

### Method 2: Chrome Desktop Shortcut (works with file:// URLs)

If you don't want to run a server:

1. Open `taskforge.html` directly in Chrome.
2. Three-dot menu → "More tools" → "Create shortcut."
3. Check **"Open as window."**
4. Click **Create.**

This gives you a standalone window with the TF icon on your taskbar/dock.

### Method 3: Just Use It in a Browser Tab

No installation needed. Bookmark the file and open it when you need it.

---

## Interface Overview

The interface has four main zones:

**Header bar** (top, sticky): Shows the app name, and three buttons on the right — Stats (📊), Settings (⚙️), and Save (💾). The save button shows a red dot when you have unsaved changes.

**XP section** (below header, optional): Displays your current level, XP progress bar, and streak counter. This section is hidden if you disable XP in settings.

**Filter bar** (below XP): Horizontal scrollable row of filter buttons — All, Active, Completed, and any tags that have tasks assigned to them. Each button shows a count badge.

**Task list** (main area): Your tasks, grouped into Active and Completed sections when viewing "All." Each task shows its name, optional notes, subtasks, tag, XP value, due date, and action buttons on hover.

**Add bar** (bottom, fixed): The input field for adding new tasks, with an expand button (⚡) for quick-add options.

---

## Adding Tasks

### Quick Add

1. Type a task name in the input bar at the bottom.
2. Press **Enter** or click **Add**.

The task is created with default settings: no priority, no tag, default XP value (configurable in settings), no due date.

### Adding with Options

1. Click the **⚡ button** to the left of the input field to expand the quick-add options panel.
2. The panel shows four controls:
   - **Priority:** Click to cycle through None → 🟢 Low → 🟡 Medium → 🔴 High → None.
   - **Tag:** Click to cycle through None → your first tag → second tag → ... → None.
   - **XP:** A number field. Leave blank to use the default XP value from settings.
   - **Due date:** A date picker.
3. Set your options, type the task name, and press Enter or Add.
4. The options reset after each task is added.

---

## Managing Tasks

### Completing a Task

Click the **checkbox** (rounded square) on the left side of any task. The task moves to the Completed section, gets a strikethrough style, and fades slightly. If XP is enabled, you earn the task's XP value and a confetti animation plays.

Click the checkbox again to **uncomplete** a task. The XP is subtracted back.

### Editing a Task

Click the **✏️ pencil button** that appears when you hover over a task (always visible on mobile). This opens the edit modal where you can change:

- **Name:** The task title.
- **Notes:** A text area for longer descriptions or context.
- **Priority:** None, Low, Medium, or High.
- **Tag:** Select from your configured tags, or None.
- **XP:** The XP value awarded on completion.
- **Due date:** A calendar date picker.
- **Subtasks:** Add, edit, or remove checklist items within the task (see Subtasks section).

Click **Save** to apply changes, or **Cancel** / click the backdrop / press Escape to discard.

### Deleting a Task

Click the **🗑️ trash button** that appears on hover. If "Confirm Delete" is enabled in settings (it is by default), you'll get a confirmation dialog before the task is removed.

Deleted tasks are gone permanently — there is no undo. If you need a safety net, use Export JSON before bulk deletions.

---

## Subtasks

Any task can have a checklist of subtasks. These are smaller steps within a task.

### Adding Subtasks

1. Open the edit modal for a task (✏️ button).
2. Scroll to the **Subtasks** section at the bottom.
3. Type a subtask name in the "Add subtask..." input.
4. Press **Enter** or click the **+** button.
5. Repeat for more subtasks.
6. Click **Save** to close the modal.

### Completing Subtasks

Click on a subtask in the task list to toggle it done/undone. Completed subtasks get a strikethrough. Subtask completion is independent of the parent task's completion.

### Editing Subtasks

Open the edit modal — each subtask has an editable text field and a **×** button to remove it.

### Disabling Subtasks

If you don't need subtasks, go to Settings → Features → toggle **Subtasks** off. Existing subtask data is preserved but hidden.

---

## Filtering and Sorting

### Filter Buttons

The filter bar below the XP section shows these built-in filters:

- **All:** Shows every task, grouped into Active and Completed sections.
- **Active:** Only incomplete tasks.
- **Completed:** Only completed tasks.

Additionally, any **tag** that has at least one task assigned to it appears as a filter button. Clicking a tag filter shows only tasks with that tag.

Each button displays a **count badge** showing how many tasks match.

### Sort Order

Tasks are automatically sorted within their group:

1. **Incomplete tasks first**, then completed tasks.
2. Within incomplete tasks: **High priority → Medium → Low → No priority.**
3. Within the same priority: **newest first** (by creation date).

You can override this order manually using drag-and-drop.

---

## XP and Leveling System

TaskForge includes an optional gamification layer. When you complete a task, you earn its XP value. XP accumulates toward levels.

### How Leveling Works

- **Level 1** requires 100 XP.
- **Level 2** requires 200 XP (so 300 total to reach Level 3).
- **Level N** requires N × 100 XP.
- The formula is progressive: higher levels take more effort.

The XP bar in the header shows your progress toward the next level.

### Default XP

Every new task gets a default XP value, which is configurable in Settings → Default XP Per Task. You can override this per-task when adding (via the quick-add XP field) or editing.

### Disabling XP

Go to Settings → Features → toggle **XP System** off. The XP bar, level display, and XP badges on tasks all disappear. Your XP data is preserved behind the scenes — toggle it back on any time and everything is still there.

---

## Streak Tracking

TaskForge tracks how many consecutive days you've completed at least one task.

### How Streaks Work

- Complete at least one task today: your streak increments (if yesterday was also a completion day) or resets to 1 (if it wasn't).
- If you skip a day entirely (no completions yesterday or today), the streak resets to 0.
- Your **best streak** (all-time record) is tracked separately.

Streak counters appear below the XP bar as "🔥 Streak: Xd" and "🏆 Best: Xd".

### Disabling Streaks

Settings → Features → toggle **Streak Tracking** off. The streak display disappears. Streak data is still tracked internally.

---

## Stats Dashboard

Click the **📊 button** in the header to open the stats modal. It shows:

- **Level:** Your current level.
- **Total XP:** Lifetime XP earned.
- **Current Streak:** Consecutive days with completions.
- **Best Streak:** All-time record streak.
- **Done Today:** Tasks completed today.
- **This Week:** Tasks completed in the last 7 days.
- **Active:** Currently incomplete tasks.
- **All-Time Done:** Total tasks ever completed.
- **Tag Breakdown:** A list of your tags and how many tasks use each one.

---

## Settings and Customization

Click the **⚙️ button** in the header to open settings. Everything here is saved when you save the file.

### App Name

Change "TaskForge" to anything you want. The header, browser tab title, and the downloaded filename all update. This lets you create purpose-specific instances: "Study Tracker," "Sprint Board," "Habit Log," etc.

### Feature Toggles

Each toggle enables or disables a feature:

| Toggle | What it controls |
|--------|-----------------|
| **XP System** | The level/XP bar in the header and XP badges on tasks. |
| **Streak Tracking** | The streak counter below the XP bar. |
| **Priority Indicators** | Colored left borders on tasks (red/yellow/green). |
| **Subtasks** | Subtask checklists inside tasks. |
| **Confirm Delete** | Whether deleting a task shows a confirmation dialog. |

All toggles default to **on**. Turning a feature off hides its UI but preserves the underlying data.

### Default XP Per Task

A number field controlling the XP value assigned to new tasks when you don't specify one. Default is 10.

---

## Themes

TaskForge ships with five color themes. Switch between them in Settings → Theme by clicking a swatch.

| Theme | Style |
|-------|-------|
| **Ember** (default) | Dark background, orange/amber accents. |
| **Ocean** | Deep navy background, cyan/teal accents. |
| **Forest** | Dark green background, green/sage accents. |
| **Midnight** | Deep indigo background, purple/lavender accents. |
| **Paper** | Light cream background, warm brown accents. Light mode. |

The theme affects all UI elements: backgrounds, borders, text, accent colors, XP bar gradient, tag colors, and the browser theme-color meta tag.

---

## Tags

Tags are customizable labels you attach to tasks for categorization and filtering.

### Default Tags

TaskForge starts with four tags: **Work**, **Personal**, **Health**, **Learning**. These are fully editable.

### Managing Tags

In Settings → Tags:

- **Add a tag:** Type a name (max 20 characters) in the input and press Enter or click Add.
- **Remove a tag:** Click the **✕** on any tag chip. Removing a tag from settings does not remove it from tasks that already use it.

### Using Tags

- **When adding a task:** Click the Tag button in the quick-add panel to cycle through your tags.
- **When editing a task:** Select a tag from the dropdown in the edit modal.
- **Filtering by tag:** Tags with assigned tasks appear as filter buttons in the filter bar.

Tags are color-coded automatically using four rotating colors: indigo, teal, red, and purple.

---

## Saving Your Data

TaskForge has two persistence modes depending on how you run it.

### Hosted Version (GitHub Pages / localhost)

When served over HTTP, TaskForge **autosaves to localStorage** on every change. You don't need to do anything — close the tab, reopen it later, and your tasks are there. The 💾 button in this mode downloads a **backup file** (an HTML snapshot with your data embedded), which is useful for transferring data to another device or keeping an offline copy.

### Standalone HTML Version (file:// URL)

When opened directly as a file, localStorage may or may not persist depending on the browser. In this mode, the self-modifying save mechanism is the primary persistence method.

### How the Self-Modifying Save Works

The HTML file contains a single JavaScript line that looks like this:

```javascript
const SAVED_DATA = {"tasks":[],"settings":{...}};
```

When you click 💾 or press `Ctrl+S` / `Cmd+S`:

1. TaskForge reads its own HTML source (`document.documentElement.outerHTML`).
2. It finds the `SAVED_DATA` line using a regex.
3. It replaces that line with your current tasks and settings serialized as JSON.
4. It creates a Blob from the updated HTML and triggers a file download.

The downloaded file is a complete, self-contained copy of TaskForge with your data embedded. Open it in any browser and your tasks are already loaded.

### Save Indicator

The 💾 button in the header shows a **red dot** whenever you have unsaved changes. This appears after any action that modifies data: adding, editing, completing, deleting tasks, or changing settings.

After a successful save, the red dot disappears and the button briefly flashes green.

### What "Unsaved Changes" Means

Since there is no autosave, changes only exist in your browser's memory until you save. If you close the tab without saving, those changes are lost. The red dot on the save button is your reminder.

### Recommended Workflow

1. Open the most recent saved copy of your file.
2. Work with your tasks throughout the day.
3. Save (💾 or `Ctrl+S`) before closing. A new file downloads.
4. Replace the old file with the new one (or keep both — the new file has all the data).
5. Next time, open the new file.

### Filename

The downloaded file is named after your app name (lowercased, spaces replaced with underscores) with `.html` extension. For example, if you rename the app to "Study Tracker," the download is `study_tracker.html`.

---

## Data Import and Export

### Export JSON

Settings → Data → **Export JSON** downloads a `.json` file containing your complete task list and all settings. Use this for backups or transferring data between TaskForge instances.

The JSON file is named `{appname}_backup.json`.

### Import JSON

Settings → Data → **Import JSON** opens a file picker. Select a previously exported `.json` file. It will load the tasks and settings from the file, merging settings with your current ones. A confirmation alert appears on success.

> **Note:** Importing overwrites your current tasks with the imported ones. Export first if you want to keep your current data.

### Clear All

Settings → Data → **Clear All** deletes every task and resets all stats (XP, streaks, completion counts) to zero. A confirmation dialog appears first. Your settings (theme, tags, app name, toggles) are preserved.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+S` / `Cmd+S` | Save file (prevents browser's default save dialog) |
| `Escape` | Close any open modal |
| `/` | Focus the add-task input (only when no modal is open and no input is focused) |

---

## Drag-and-Drop Reorder

You can reorder tasks by dragging them. Click and hold a task, drag it to a new position, and drop it. The new order is preserved when you save.

> **Note on mobile:** Drag-and-drop uses the HTML5 drag API, which works on desktop browsers. On mobile, task ordering is determined by the automatic sort (priority, then creation date).

---

## Use Cases

TaskForge is a blank canvas. Here are some ways to configure it:

**Daily to-do list:** Use the default setup. Add tasks each morning, complete them during the day, save before bed.

**Habit tracker:** Create tags like "Morning Routine," "Exercise," "Reading." Add recurring habits as tasks. Use XP and streaks for motivation. Clear completed tasks weekly.

**Sprint board:** Rename the app to your sprint name. Use tags for "To Do," "In Progress," "Review." Use priorities for urgency. Disable XP if you don't need gamification.

**Study planner:** Create tags for each subject. Add subtasks for individual topics within a study session. Use XP to track study effort.

**Project tracker:** One TaskForge file per project. Use subtasks for milestones. Notes field for context. Due dates for deadlines.

**Grocery/shopping list:** Disable XP, streaks, and priorities. Just use the add/complete/delete flow. Simple and fast.

---

## Deploying to GitHub Pages

This is the recommended way to host TaskForge so it's installable as a PWA on any device.

### Step-by-step

1. Create a new GitHub repository (e.g., `taskforge`).
2. Upload all files from this project, preserving the directory structure:
   ```
   taskforge/
   ├── index.html
   ├── manifest.json
   ├── sw.js
   ├── README.md
   └── icons/
       ├── icon-192.png
       ├── icon-512.png
       ├── icon-maskable-192.png
       ├── icon-maskable-512.png
       └── favicon.png
   ```
3. Go to the repository's **Settings → Pages**.
4. Under "Source," select **Deploy from a branch**.
5. Choose **main** branch, root (`/`) folder, and click **Save**.
6. Wait 1-2 minutes. Your app is live at `https://<username>.github.io/taskforge/`.

### Installing from GitHub Pages

Once the page is live:

- **Android Chrome:** Visit the URL → three-dot menu → "Install app" or "Add to Home screen."
- **iOS Safari:** Visit the URL → Share button → "Add to Home Screen."
- **Desktop Chrome/Edge:** Visit the URL → click the install icon (⊕) in the address bar.

The installed app works fully offline thanks to the service worker.

---

## Technical Details

### File Size

The HTML file is approximately 60 KB with no tasks. Size grows linearly with the number of tasks (each task adds roughly 200-500 bytes depending on content).

### Browser Compatibility

TaskForge uses standard HTML5, CSS3, and ES6 JavaScript. It works on all modern browsers: Chrome, Firefox, Safari, Edge (versions released after 2020). It does not work on Internet Explorer.

### Zero Dependencies

There are no external scripts, stylesheets, fonts, or APIs loaded. Everything — CSS, JavaScript, icons, manifest — is inlined or base64-encoded in the single HTML file. The file works with no network connection.

### PWA Support

The file includes a web app manifest (base64-encoded as a data URI) and registers a service worker (also inlined as a blob URL). This enables the "Add to Home Screen" / "Install App" functionality when served over HTTP/localhost. The service worker provides basic caching for offline use.

### Data Storage

There is no localStorage, IndexedDB, or cookie usage. All state lives in JavaScript memory during the session and is persisted only when you explicitly save (which produces a new HTML file). This is intentional — it means there are zero privacy concerns, zero storage permission issues, and the file is truly portable.

### The Save Mechanism in Detail

The `SAVED_DATA` line in the source code is both valid JavaScript (it initializes the app state on load) and a serialization target (the save function regex-replaces it). The regex is:

```
/const SAVED_DATA = \{.*?\};/
```

This matches the single line, replaces it with the current state, and the rest of the HTML/CSS/JS remains untouched. The result is a byte-for-byte identical application with only the data line changed.

---

## Troubleshooting

**"I saved but my data is gone."**
You're probably opening the original file instead of the newly saved one. Check your downloads folder for the most recent copy. The original file always starts with zero tasks.

**"The install/PWA option doesn't appear."**
PWA install prompts only work over HTTP, not `file://` URLs. Run `python3 -m http.server 8000` in the file's directory and open via `localhost:8000`. Alternatively, use Chrome's "Create shortcut" → "Open as window" method.

**"Ctrl+S opens the browser's save dialog."**
TaskForge intercepts `Ctrl+S` and triggers its own save. If the browser dialog still appears, it may be because the page hasn't fully loaded yet or focus is outside the page. Click anywhere inside the app and try again.

**"My tasks are out of order after saving."**
Tasks are auto-sorted by completion status, then priority, then creation date. If you used drag-and-drop to reorder, the custom order is preserved only for tasks with the same priority/completion state.

**"I accidentally deleted a task."**
There is no undo. Enable "Confirm Delete" in settings to prevent accidental deletions. For important data, use Export JSON as a backup before making changes.

**"The file is getting large."**
Each task adds a few hundred bytes. Even with 1,000 tasks, the file should be under 500 KB. If you want to slim it down, delete completed tasks you no longer need or export/import to start fresh.

**"Tags I deleted still show on old tasks."**
Removing a tag from settings only removes it from the tag picker. Tasks that already had that tag still display it. Edit those tasks individually to change or remove the tag.

---

## License

TaskForge is a single self-contained HTML file. You are free to use, modify, distribute, and share it however you like. There is no tracking, telemetry, or analytics of any kind.
