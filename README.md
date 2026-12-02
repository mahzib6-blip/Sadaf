# Focusly 🌙

Persian-first offline desktop planner for Windows: daily tasks, monthly calendar, monthly/yearly goals, focus timer, breathing break and private journal.

## Run
Requires Node.js 22+ and npm.

```bash
npm install
npm run dev:desktop
```

## Build Windows installer

```bash
npm run dist:win
```

The NSIS installer is generated in `release/`. GitHub Actions builds on pushes to `main`, uploads the `.exe` artifact, and publishes GitHub Releases for `v*` tags.

## Privacy
Tasks, goals and notes are stored in local browser storage on this device. No account, telemetry or cloud sync is included. This is a planning/wellbeing companion, not medical care. Stop optional breathing exercises if uncomfortable.

## Roadmap
Jalali calendar mode, recurring reminders, encrypted backup/export, CSV/JSON export, drag-to-reschedule week view.

MIT License.
