# TaskWave — Follow the work

TaskWave is a **social task board**. Instead of a private checklist, people
post the tasks they are taking on — and every task shows its **current
position**: where it stands, how far along it is, and the journey it took to
get there. Other people can follow a task and watch its status change over
time, from first idea to done.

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
- **Follow a task** — follow the journeys you care about, see follower counts,
  and filter the feed to just the tasks you follow.
- **Status board** — a live count of tasks in each status; click a status to
  filter the feed to it.
- **Search & views** — search tasks by title, description, or author; switch
  between All Tasks, Following, and My Tasks.
- **Your identity** — pick a display name; it appears on everything you post.
- **Persistence** — everything is stored in the browser with localStorage.
  No account, no server, no build step.

On first visit the feed is seeded with four sample tasks so the board feels
alive. Use **Restore sample tasks** in the footer to bring them back.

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
├── index.html   # Page structure: masthead, composer, status board, feed
├── style.css    # Paper/ink editorial theme, responsive layout
├── script.js    # State, rendering, filters, follow, updates, localStorage
└── README.md    # This file
```

## Data

All data is stored under the `taskwave.v2` key in localStorage. Clearing
browser data resets the app to the sample tasks.
