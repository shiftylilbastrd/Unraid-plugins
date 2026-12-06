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

After installing, open **Settings → Utilities → Offsite backup**, fill in `CHRONOS` (its IP address) and the MAC addresses, and click **Apply**. They are not stored in this public repo.

## Settings page

Settings → Utilities → Offsite backup. Click **Apply** to save. Saving rewrites the schedule automatically, and changes apply on the next run.

| Setting | Default | Meaning |
| --- | --- | --- |
| Run on a schedule / time of day | Yes, 6:00 | Daily schedule |
| CHRONOS IP address | (set it) | CHRONOS address |
| CHRONOS MAC addresses | (set it) | For Wake-on-LAN, separated by spaces |
| Warn if one run copies more than (GB) | `100` | Normal runs are about 40 to 50 GB |
| Keep removed or overwritten files for (days) | `30` | Pruning of the holding folder on CHRONOS |
| Wait for CHRONOS to wake (seconds) | `600` | |
| Dry run | No | Report only, change nothing |
| SSH key, source, destination, holding folder | see the page | Advanced |

The page also shows the last 40 lines of the log. The settings are stored in `/boot/config/plugins/offsite-backup/offsite-backup.cfg`, which updates never overwrite.

## Run it by hand

```bash
/usr/local/emhttp/plugins/offsite-backup/offsite-backup.sh
```

## Remove

Use **Remove** on the Plugins page. This also deletes the settings file and the schedule.
