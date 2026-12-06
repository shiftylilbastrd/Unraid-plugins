# Offsite backup

Copies Athena's backup share (`/mnt/user/backup`) to the CHRONOS server over SSH with rsync.

- Wakes CHRONOS with Wake-on-LAN if it is asleep, then waits for it.
- Mirrors the share. Files that were removed or overwritten go to a dated holding folder on CHRONOS first, which is pruned after `KEEP_DAYS` (30).
- Notifies only on failure, and sends a **warning** if one run copies more than `MAX_GB` (100 GB). A normal run is about 40 to 50 GB.
- Runs daily at 6:00 am. Log: `/var/log/offsite-backup.log` (last 2000 lines kept).

## Install

In Unraid, open **Plugins → Install Plugin**, paste this URL, and click **Install**:

```text
https://raw.githubusercontent.com/shiftylilbastrd/Unraid-plugins/main/offsite-backup/offsite-backup.plg
```

After installing, fill in `CHRONOS` (its IP address) and `MACS` (its MAC addresses, space separated) in the settings file. They are not stored in this public repo.

## Settings

`/boot/config/plugins/offsite-backup/offsite-backup.cfg`. Updates never overwrite this file. Changes apply on the next run.

| Setting | Default | Meaning |
| --- | --- | --- |
| `DRY_RUN` | `no` | `yes` = report only, change nothing |
| `CHRONOS` | (set it) | CHRONOS IP address |
| `MACS` | (set it) | CHRONOS MAC addresses for Wake-on-LAN |
| `KEEP_DAYS` | `30` | Days to keep removed or overwritten files on CHRONOS |
| `WAKE_TIMEOUT` | `600` | Seconds to wait for CHRONOS to wake |
| `MAX_GB` | `100` | Warn if one run copies more than this many GB |

The advanced settings (`KEY`, `SRC`, `DEST`, `HOLD`) are in the same file, commented out with their defaults.

## Schedule

`/boot/config/plugins/offsite-backup/offsite-backup.cron`. Edit the time, then run `update_cron`.

## Run it by hand

```bash
/usr/local/emhttp/plugins/offsite-backup/offsite-backup.sh
```

## Remove

Use **Remove** on the Plugins page. This also deletes the settings file and the schedule.
