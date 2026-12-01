# TaskWave — Follow the work

TaskWave is a **social task board**. Instead of a private checklist, people
post the tasks they are taking on — and every task shows its **current
position**: where it stands, how far along it is, and the journey it took to
get there. Other people can follow a task and watch its status change over
time, from first idea to done.

## Why it was built

Most task apps are private checklists. TaskWave asks a different question:
what if doing the work was visible? Posting a task in public creates gentle
accountability — followers see the journey, and the journey itself becomes
the record of the work.

## What it does

- **Post a task** — title, description, category, due date, and a starting
  status (Planned, Started, or In progress).
- **Live status** — every task carries a visible status stamp and a progress
  bar: Planned, Started, In progress, Stuck, or Done.
- **Progress updates** — post an update on any task: change its status, move
  the progress slider, and write what happened. Each update is appended to
  the task's timeline.
- **Journey timeline** — expand any task to see its full history, update by
  update, with timestamps.
- **Task detail view** — open any task for the full picture: description,
  progress, the whole journey, and its comments, with follow/unfollow in
  one place.
- **Comments** — comment on any task to ask a question or cheer the author
  on; comments are saved with the task.
- **Follow a task** — follow the journeys you care about, see follower counts,
  and filter the feed to just the tasks you follow.
- **Status board** — a live count of tasks in each status; click a status to
  filter the feed to it.
- **Search, sort & views** — search tasks by title, description, or author;
  sort by newest, oldest, most followed, or due soonest; filter by
  category; switch between All Tasks, Following, and My Tasks.
- **Your identity** — pick a display name; it appears on everything you post.
- **The ledger line** — a one-line summary under the masthead: how many
  tasks are on the board, how many are done, stuck, and overdue, and how
  many you follow.
- **Due-date smarts** — due tags read "Due today", "Due tomorrow", or
  "Due in N days" when the date is near, and "Overdue" when it has passed
  (a finished task is never marked overdue).
- **Feedback on every action** — a toast confirms when a task is published,
  followed, updated, commented on, or deleted, so nothing happens silently.
- **Safe deletes** — deleting a task or restoring the samples asks in a
  styled confirm dialog, not a browser popup.
- **Empty states that explain themselves** — each view (Following, My
  Tasks, a search with no matches, a filtered status) says why it is empty
  and what to do next.
- **Small comforts** — live character counters in the composer, press `/`
  anywhere to jump to search, and a custom-styled progress slider in the
  update form.
- **Persistence** — everything is stored in the browser with localStorage.
  No account, no server, no build step. Saved data is normalised on load,
  so an older or incomplete record can never blank the board.

On first visit the feed is seeded with four sample tasks so the board feels
alive. Use **Restore sample tasks** in the footer to bring them back.

## Tech stack

Plain HTML, CSS and JavaScript — no framework, no build step, no
dependencies. State lives in a single `script.js` (load, normalise, render,
act), storage is `localStorage` under the `taskwave.v2` key, and the feed
re-renders from state on every change.

## Design

The visual identity is a warm paper-and-ink editorial style — "The Daily
Ledger": serif headlines, ruled lines, and status stamps in a single
vermilion accent, instead of the usual gradient-card look.

## How to run

No build step and no dependencies. Open the file directly, or serve the
folder with any static server:

```bash
# Option 1: open in a browser
open index.html

# Option 2: serve locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Structure

```
TaskWave/
├── index.html   # Page structure: masthead, composer, status board, feed,
│                # toolbar (filters + sort), task detail dialog
├── style.css    # Paper/ink editorial theme, responsive layout
├── script.js    # State, rendering, filters, sort, follow, updates,
│                # detail view, comments, localStorage
└── README.md    # This file
```

## Data

All data is stored under the `taskwave.v2` key in localStorage. Clearing
browser data resets the app to the sample tasks.
