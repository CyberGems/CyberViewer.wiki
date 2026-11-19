**English** · [Español](Backup-es)

# Backup

CyberViewer backs up its supported application settings and favorites, both on a schedule and on demand. Everything is in **Settings → Backup & Data**.

## Export and import

The **Export** action saves a JSON backup containing supported application settings and favorites. The **Import** action reads a compatible JSON backup and restores those values.

Backup files are validated before they are applied. Favorites are sanitized and duplicate paths are removed.

## Scheduled backups

The **Automatic Backup** section saves settings and favorites on a schedule, enabled by default:

| Setting | Description |
|---|---|
| **Scheduled backups** | Turn scheduled backups on or off |
| **Frequency** | Create a backup on every startup, hourly, daily, weekly, or monthly. Daily is the default |
| **Backups to keep** | Keep up to 50 backups; the oldest files beyond the limit are deleted. Five are kept by default |
| **Location** | Use the default app data folder or pick a custom folder |
| **Backup Now** | Create a backup immediately |

The **Available backups** list shows each file with its timestamp and offers **Restore** and **Delete**. Restoring replaces current preferences and favorites with the chosen backup; a safety backup of the current state is saved automatically before restoring.

## What a backup does not include

Session data stays local and separate from settings backups, so the previous tabs and views are not restored from a backup. Disabling the session option removes the saved session. The thumbnail cache is also outside the backup; clear it from Settings and let CyberViewer rebuild it.

## Related

- [Settings](Settings) — Data and Diagnostics, updates and the factory reset
- [Viewing](Viewing) — session restore and the thumbnail cache
- [Installation & Setup](Installation-and-Setup) — where settings are stored
