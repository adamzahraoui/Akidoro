# Akidoro

A local-first productivity workspace for focused work: Pomodoro sessions, tasks, projects, notes, a whiteboard, weekly statistics and link-based music.

**No sign-in or remote configuration required.** Built with React, TypeScript and Vite.

## Features

- Focus, short break and long break timers, customizable durations, focus mode and a floating timer.
- Projects and tasks to organize work, with weekly statistics and session history.
- Searchable plain-text notes, previews, pins, and an Excalidraw-based whiteboard.
- Browser-local persistence with a versioned JSON backup and manual recovery options.
- Optional completion sounds, notifications, light/dark themes and YouTube/Spotify embeds without connecting a music account.

## Quick start

Use Node.js 22 (the version used by the deployment workflow).

```bash
npm ci
npm run dev
```

Open `http://localhost:5173/`. No environment variables are required.

Run the repository's checks:

```bash
npm run check
npm test
npm run build
```

## User guides

| Guide | What's inside |
| --- | --- |
| [Timer](docs/timer.md) | Modes, keyboard shortcuts and floating timer |
| [Projects, notes and whiteboard](docs/projects-and-notes.md) | Organize focus work and capture ideas |
| [Statistics](docs/statistics.md) | Weekly totals, history and filters |
| [Data and backups](docs/data-and-backups.md) | Move data safely, merge backups and recover local data |
| [Music and alerts](docs/music-and-alerts.md) | External players, sound and notifications |

## Development and deployment

- [Development guide](docs/development.md): code structure and regression checklist.
- [GitHub Pages deployment](docs/deployment.md): verify the build and publish it manually to `/Akidoro/`.

## Local-first data

Data stays in the current browser profile and website origin. Clearing site data can erase it; moving devices requires an export and import. Use **Settings → Export backup (JSON)** before changing browsers or clearing data. Backup imports merge records but may also change settings or remap IDs; see the [backup guide](docs/data-and-backups.md).

Historical Supabase migrations and remote infrastructure are intentionally left untouched. The frontend no longer relies on them for normal use.
