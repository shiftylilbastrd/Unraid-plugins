# Dashboard Tile Update for Unraid

For Unraid 7.3.4. This plugin changes how certain native dashboard tiles look **when collapsed**, so the one or two numbers you actually glance at are visible without expanding the tile. It does not create new tiles or add rows to existing ones — it only injects browser-side code that reuses values Unraid already renders.

**Processor tile:** when collapsed, the CPU model description is replaced by total power, temperature, and overall load with a small load bar. Expanding the tile restores the CPU model description.

**Tailscale tile:** when collapsed, shows just `Online: Yes/No`. Expanding the tile shows the full detail (hostname, DNS name, Tailscale IPs) as normal.

If a value is unavailable in the native tile, the compact summary displays a dash.

## Install from GitHub

In Unraid, open **Plugins → Install Plugin**, paste this URL, and click **Install**:

```text
https://raw.githubusercontent.com/shiftylilbastrd/Unraid-plugins/main/dashboard-tile-update/dashboard-tile-update.plg
```

Hard-refresh the Dashboard with **Ctrl+F5** after installation.

This plugin replaces the earlier `cpu-tile-summary` plugin (same CPU behavior, plus Tailscale). If you have `cpu-tile-summary` installed, remove it first from the Plugins page, then install this one.

## Remove

Use the plugin's **Remove** action from the Plugins page, then refresh the Dashboard. It restores the standard tiles because the plugin only injects browser-side code and does not edit Unraid's or the Tailscale plugin's own files.

## How it works

Each tile's native dashboard code already renders everything; the hook just watches the tile's own collapse chevron (the same `.openclose` control Unraid uses on all dashboard tiles) and swaps in a compact one-line summary when collapsed, built from text Unraid or the Tailscale plugin already put in the DOM. See the Unraid WebGUI [DashStats.page](https://github.com/unraid/webgui/blob/master/emhttp/plugins/dynamix/DashStats.page) for the native CPU tile markup, and the [Tailscale plugin's Dashboard.php](https://github.com/unraid/unraid-tailscale/blob/main/src/usr/local/emhttp/plugins/tailscale/include/Pages/Dashboard.php) for its tile markup.
