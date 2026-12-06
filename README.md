# Unraid Plugins

A collection of small plugins and WebGUI enhancements for Unraid.

## Dashboard Tile Update

Shows CPU power, temperature, and overall load in the collapsed Processor tile description, and "Online: Yes/No" in the collapsed Tailscale tile. The source, installer, and plugin details are in [`dashboard-tile-update/`](dashboard-tile-update/). Replaces the earlier `cpu-tile-summary` plugin — remove that one first if it's installed.

Install from **Plugins → Install Plugin**:

```text
https://raw.githubusercontent.com/shiftylilbastrd/Unraid-plugins/main/dashboard-tile-update/dashboard-tile-update.plg
```

## Corsair PSU Center with Dashboard tile

Auto-detects supported Corsair PSUs, provides the full monitoring and control page, and adds a native Dashboard tile. Details and migration steps are in [`corsairpsucenter/`](corsairpsucenter/).

Install from **Plugins → Install Plugin**:

```text
https://raw.githubusercontent.com/shiftylilbastrd/Unraid-plugins/main/corsairpsucenter/corsairpsucenter.plg
```

## User share array disk allocation

Adds an **Array disks** column to Shares → User Shares, showing each share's effective allowed array disk numbers. The plugin details and installer are in [`user-share-array-disk-allocation/`](user-share-array-disk-allocation/).

Install from **Plugins → Install Plugin**:

```text
https://raw.githubusercontent.com/shiftylilbastrd/Unraid-plugins/main/user-share-array-disk-allocation/user-share-array-disk-allocation.plg
```

## Offsite backup

Copies Athena's backup share to the CHRONOS server over SSH. Wakes CHRONOS if needed, keeps removed files in a dated holding folder, notifies only on failure, and warns when a run is much larger than usual. Settings and the schedule are in [`offsite-backup/`](offsite-backup/).

Install from **Plugins → Install Plugin**:

```text
https://raw.githubusercontent.com/shiftylilbastrd/Unraid-plugins/main/offsite-backup/offsite-backup.plg
```
