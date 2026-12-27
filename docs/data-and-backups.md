# Data, privacy and backups

[Back to README](../README.md)

Akidoro is local-first. Notes, settings, timer progress, projects, tasks and session history are stored in browser storage. Whiteboard scenes use IndexedDB. There is no active account sync, so another browser profile, device or origin does not automatically share this data.

## Make a backup

1. Open **Settings → Data & privacy**.
2. Choose **Export backup (JSON)** and keep the file somewhere safe.
3. Check the file has downloaded successfully before clearing browser data or changing devices.

The full backup includes settings, saved sessions, notes, projects, tasks, saved music links and whiteboards that could be read at export time. It does not include the countdown's active timer state. **Export history as JSON** exports session history only and is not a full backup.

## Restore or move data

On the destination browser, open Settings, select **Import backup**, choose your JSON file and confirm the merge when prompted. Review the resulting notes, projects, history, settings and whiteboards. Export a fresh copy of existing data beforehand.

The importer accepts Akidoro backup versions 1 and 2. It merges sessions and notes by ID, can replace settings from the imported file, and remaps colliding project and whiteboard IDs to preserve both sets of records. Repeatedly importing the same file can create extra projects or boards; avoid doing that unnecessarily.

## Recovery

If a recovery banner appears, use **Restore from browser storage** to recover available missing records. Legacy account-scoped data stays separate until you explicitly choose an import. Neither recovery path restores files lost after browser site data has been cleared.

Backups can include private notes, activity history and drawing data. Keep them private; do not post actual backup files in public GitHub issues.
