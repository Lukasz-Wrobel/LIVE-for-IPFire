# LIVE – Firewall Dashboard for IPFire

**Version 2.1 BETA | IPFire 2.29 | Unofficial community project**

[Deutsch](README.de.md) · [Installer](install-LIVE.sh) · [CGI source](LIVE.cgi)

LIVE is a browser-based, read-only firewall monitoring and reporting dashboard for IPFire. It turns existing firewall logs into an animated world map, interactive charts, rankings and historical reports. It runs inside the original IPFire WebGUI, preserving its navigation and footer, and can also be opened as a standalone dashboard for multi-monitor monitoring.

> [!WARNING]
> **BETA SOFTWARE — INSTALL AND USE AT YOUR OWN RISK**
>
> LIVE v2.1 is experimental software under active development. It has not undergone a comprehensive independent security audit or been validated across all IPFire 2.29 Core Updates and themes. Bugs, inaccurate or incomplete results, increased CPU/RAM usage, data loss, security issues or disruption of the firewall or WebGUI may occur.
>
> Installation, updates and use are at your own risk. The installer runs with root privileges: inspect the source and verify the download before execution. Make a full system backup and test recovery before installing. Use an isolated test system; production and mission-critical use is not recommended during beta.
>
> The software is provided AS IS, without warranties or guarantees, to the extent permitted by applicable law. Liability is excluded only to the extent legally permissible; mandatory statutory rights and liabilities remain unaffected. LIVE is an independent community project, not an official IPFire add-on or a substitute for IDS/IPS.

## Quick installation with one command (recommended)

**IPFire 2.29 · SSH · root**

1. Sign in to your IPFire system via SSH as `root`.
2. After making a full system backup and reviewing the [installer source](install-LIVE.sh), run this command:

```bash
curl -fL --proto '=https' --proto-redir '=https' -o /root/install-LIVE.sh https://raw.githubusercontent.com/Lukasz-Wrobel/LIVE-for-IPFire/main/install-LIVE.sh && echo '5fbfa3b3f81f02e85f2b0f8d406ebe41da3badad3b7dd35814bba2bc1f6deb42  /root/install-LIVE.sh' | sha256sum -c - && bash -n /root/install-LIVE.sh && bash /root/install-LIVE.sh
```

This downloads the installer from GitHub via HTTPS to `/root/install-LIVE.sh`, checks the pinned SHA-256 checksum for this beta version and validates the shell syntax. Installation starts only if every check succeeds. No manual file upload to the firewall is required.

Then open **Logs → LIVE** (German: **Protokolle → LIVE**) in the IPFire WebGUI or visit `https://IPFIRE-IP:444/cgi-bin/LIVE.cgi`. A restart is normally unnecessary.

Requirements: outbound HTTPS access to GitHub, `curl`, `sha256sum`, `bash`, and a public repository containing `install-LIVE.sh` on the `main` branch. If you receive HTTP 404, check the branch and filename. If the checksum differs, do not execute the file; verify the checksum for the intended version from a trusted source. A matching checksum confirms file identity, not software safety. For firewalls without internet access, use the offline installation option below.

## Screenshots

The following screenshots were rendered from the LIVE v2.1 dashboard using **1,842 synthetic firewall events** and simulated country assignments. IP addresses have been pixelated in the images. They do not show real firewall activity or a validated installation on physical IPFire hardware.

### World map and rankings

![World map and rankings](screenshots/worldmap.png)

### Dashboard overview (English)

![Dashboard overview (English)](screenshots/dashboard.png)

### Analytics: radar, donut and timeline

![Analytics: radar, donut and timeline](screenshots/analytics.png)

### IP and rule rankings

![IP and rule rankings](screenshots/rankings.png)

### Firewall event monitor

![Firewall event monitor](screenshots/firewall-logs.png)

### Dashboard and location settings

![Dashboard and location settings](screenshots/settings.png)

### Dashboard overview (German)

![Dashboard overview (German)](screenshots/dashboard-de.png)

## Features

- Animated world map with configurable destination name, city and coordinates.
- Live view of today's events, with fast preview and background loading of full statistics.
- Historical analysis by day, calendar week, month, custom date range or all available logs.
- Radar/spider charts, donut charts, timelines and expandable country, port and IP rankings.
- Full source and destination IPv4/IPv6 addresses, protocols, ports and firewall rule labels.
- Searchable, paginated event table; no fixed total event-count limit for analysis.
- PDF summary reports, PDF reports with event details and CSV exports.
- Individual modules in popup windows or fullscreen, with shared data from the main window.
- German and English interface, configurable themes, saved browser layouts and location settings.
- Progress indicator, incremental polling, optional archive metadata index, adaptive polling and sleep mode.
- Local IPFire Location lookups and embedded map assets; no external API or CDN required.

## Requirements

- IPFire 2.29 with a working WebGUI and its standard Perl libraries (including JSON::PP, IO::Uncompress::Gunzip, Time::HiRes, Digest::SHA and File::Temp).
- Root SSH access for installation, and an authenticated WebGUI session for viewing.
- A modern browser supporting JavaScript, Fetch, localStorage and fullscreen; allow popups if needed.
- Existing firewall logging and read access to `/var/log/messages` for the actual WebGUI CGI user. Location functions/database must be available for country lookups.
- A recent system backup and sufficient memory for the selected log volume.

## Option A – Offline installation using the installer

The installer contains the complete CGI source. No separate CGI upload is required.

1. Download `install-LIVE.sh` from this repository or its release. Inspect the script before running it as root. Check its SHA-256 against the release checksum if published.
2. Upload the file to `/root/` on your IPFire system using SCP or an SFTP client such as WinSCP. Preserve LF line endings.
3. Connect via SSH as root and run:

```bash
cd /root
bash -n install-LIVE.sh
bash install-LIVE.sh
```

The installer checks the expected IPFire directory structure and dependencies, validates the Perl and menu source, backs up existing LIVE files and installs:

| Path | Purpose |
|---|---|
| `/srv/web/ipfire/cgi-bin/LIVE.cgi` | Dashboard (mode 0755, root:root) |
| `/var/ipfire/menu.d/75-live-dashboard.menu` | Separate Logs menu entry (mode 0644, root:root) |
| `/var/ipfire/live-dashboard-backups/` | Root-only backups and rollback state |

Open the WebGUI and select **Logs → LIVE** (German: **Protokolle → LIVE**). A firewall restart is normally unnecessary. The installer does not download packages, edit firewall rules or relax log permissions.

## Option B – Manual installation

Download `LIVE.cgi` and upload it to `/root/LIVE.cgi`. Back up an existing installation before replacing it. Run as root:

```bash
perl -c /root/LIVE.cgi
```

Continue only if the syntax check succeeds:

```bash
if [ -f /srv/web/ipfire/cgi-bin/LIVE.cgi ]; then
  cp -p /srv/web/ipfire/cgi-bin/LIVE.cgi "/root/LIVE.cgi.backup.$(date +%Y%m%d-%H%M%S)"
fi
install -o root -g root -m 0755 /root/LIVE.cgi /srv/web/ipfire/cgi-bin/LIVE.cgi
```

Manual installation installs only the dashboard, not the menu entry or automatic rollback state. Use the installer for full menu integration. File names are case-sensitive.

## Accessing LIVE

Replace `IPFIRE-IP` with your firewall's management address:

```text
https://IPFIRE-IP:444/cgi-bin/LIVE.cgi
https://IPFIRE-IP:444/cgi-bin/LIVE.cgi?standalone=1
```

The first URL uses native IPFire header/footer functions and a same-origin iframe. The second opens the standalone view. Use popup/fullscreen controls to move individual modules to other monitors. Keep the main dashboard window open to supply data to its popups.

## Configuration and operation

Use the dashboard settings to select a language, change the map target, configure the refresh interval, choose themes and arrange or hide modules. Save the layout in your browser; it is not a global firewall setting. Use configuration export/import to transfer layouts between browsers.

For daily monitoring use **LIVE / Today**. For historical analysis choose a range and wait for the progress indicator to complete. The initial charts are a preview, not complete period totals. PDF and CSV exports refer to the loaded period. Large archive scans and full event PDFs may take time and consume significant memory; use the summary report or shorter intervals on low-resource systems.

## Troubleshooting

| Problem | Suggested action |
|---|---|
| LIVE missing from menu | Confirm automatic installation succeeded; reload WebGUI. Check for conflicting custom menu entries. |
| 403 Forbidden | Use the authenticated IPFire WebGUI. Do not bypass authentication. |
| 503 or native shell fails | Try the standalone URL and verify the IPFire header API and Core Update compatibility. |
| No events | Verify that firewall logging is enabled, inspect the system log and check read access as the actual CGI user. |
| No country information | Check IPFire's local Location functions and database. Private/unmapped addresses may have no country. |
| Popup blocked | Allow popups for the trusted firewall management origin. |
| High CPU or RAM | Use a longer refresh interval, shorter range, pause or close the dashboard. |

Lightweight diagnostic commands (SSH):

```bash
perl -c /srv/web/ipfire/cgi-bin/LIVE.cgi
perl /srv/web/ipfire/cgi-bin/LIVE.cgi --check
```

The second command checks log readability for the invoking user, not necessarily the CGI user. Do not make firewall logs world-readable. Do not run `--check-full` on production merely to check syntax; it scans archives.

## Updates and rollback

To update an installer-managed installation, upload the new installer and run it again. It saves the previous files. To restore the previous installer-managed state:

```bash
cd /root
bash install-LIVE.sh --rollback
```

Rollback restores the last saved state, which may include an earlier version or no installation. Browser preferences and the optional metadata cache are not removed by rollback. A manually installed CGI must be restored from its manual backup. Check LIVE after each IPFire Core Update.

## Security, privacy and interpretation

LIVE is intended only for authenticated administrators on a trusted management network. Keep the WebGUI inaccessible from the public internet. The CGI checks the WebGUI's authenticated `REMOTE_USER`; it does not implement a separate login. The optional archive index stores file metadata and date bounds in a private directory under `/var/tmp/`. No persistent analysis daemon is installed. Running requests may take a short time to stop after a window closes.

Firewall logs, full IP addresses and exports can contain sensitive or personal data. Do not publish real logs, credentials, configuration backups or unredacted screenshots in this repository or issue reports. Use synthetic or properly sanitized examples. The map represents approximate country-based source locations, not exact attacker locations; logged or blocked packets are not proof of an attack. Allowed/blocked statistics are derived from recognized log labels, not a complete inventory of network traffic.

## Development and release integrity

The shell installer embeds the CGI source; when changing `LIVE.cgi`, update the embedded payload as well and rerun syntax checks. The two files supplied for v2.1 contain identical CGI source. Review changes and test authentication, installation, rollback, archive parsing and GUI integration before distributing a new release.

## License and acknowledgements

**Proposed project license: GNU General Public License v3.0 (GPL-3.0-only), subject to maintainer confirmation.** Before publishing as an open-source release, confirm the rights and license choice, add the full license text as `LICENSE`, add the appropriate source notices, and update this section. Until then, this draft does not grant additional permissions for any protected project code.

- [IPFire](https://www.ipfire.org/) is an independent open-source firewall project. LIVE uses its installed WebGUI and Location interfaces; their respective licenses and copyright notices remain applicable. See [IPFire licensing information](https://www.ipfire.org/docs/legal/licenses).
- The embedded map is identified in the source as Natural Earth data, made available in the public domain: [Natural Earth terms of use](https://www.naturalearthdata.com/about/terms-of-use/).
- LIVE was developed with AI assistance and is an independent, unofficial community project. It is not affiliated with, endorsed by or supported by the IPFire Project. Third-party names are used for compatibility identification.

## Feedback

Report reproducible bugs through GitHub Issues with the LIVE version, IPFire version and Core Update, browser, steps to reproduce and sanitized error messages. Do not disclose credentials or security-sensitive logs. For suspected security vulnerabilities, arrange private disclosure with the maintainer before publishing details.
