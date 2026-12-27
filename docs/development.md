# Development guide

[Back to README](../README.md)

## Code map

| Path | Responsibility |
| --- | --- |
| `src/main.tsx` | React entry point and AppProvider |
| `src/App.tsx` | Navigation views, recovery banners and shared overlays |
| `src/context/AppContext.tsx` | Application state, local data actions and backup handling |
| `src/timer/` | Timer state, time calculation and controls |
| `src/stats/` | Statistics computation |
| `src/components/` | Timer, projects, notes, whiteboard, statistics, settings and reusable UI |
| `src/lib/storage.ts` | Browser data storage, legacy key migration and recovery |
| `src/lib/whiteboardStorage.ts` | Whiteboard IndexedDB storage |
| `src/types.ts` | Shared domain models and default settings |
| `vite.config.ts` | Vite and production asset base |

The app keeps its main views mounted while switching tabs so timer state and background music are not interrupted. The whiteboard is loaded lazily using React Suspense. Timer and storage changes should keep persisted data usable on refresh.

## Checks for contributors

Run `npm run check`, `npm test` and `npm run build` before submitting behavior changes. During development use `npm run dev`; use `npm run test:watch` for interactive tests.

For a manual smoke test on a disposable browser profile:

- Start, pause and resume the timer; change views and reload.
- Add a task, associate a session with it, and inspect Statistics.
- Create and edit a note, then verify it survives a refresh.
- Create a whiteboard and reopen it.
- Toggle theme and alerts; verify relevant settings persist.
- Export a test backup, import it into a separate profile, and inspect the restored items.

Do not use a profile with real data for destructive tests. Avoid changing legacy Supabase migration files when working on the current local-first frontend.
