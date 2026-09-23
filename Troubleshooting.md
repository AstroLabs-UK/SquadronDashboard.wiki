# Troubleshooting

## PIN and /edit

| Problem | What to try |
|---------|-------------|
| Cannot open `/edit` | Use the PIN from install, or `sqndash --set-pin` on the device |
| Forgot PIN | `sqndash --set-pin` sets a new one |
| Too many wrong attempts | Wait about 5 minutes |

![Editor unlock](images/Pin.png)

## Calendar

| Problem | What to try |
|---------|-------------|
| No events | Source set? ICS link valid? TimeTree connected and calendar chosen? |
| Test calendar fails | Check `/api/events` and `/status` |
| Tags empty after refresh | Connect once if the catalogue never saved. Password still stored? |
| Only some events | Tag filter on? Uncheck all tags to show everything |

![TimeTree tags](images/Edit-Calendar-TimeTree.png)

## Leaderboard and news

| Problem | What to try |
|---------|-------------|
| Empty leaderboard | Sheet published as CSV? URL on `/edit`? Open `/api/leaderboard` |
| Empty news | News ticked under Widgets? Open `/api/news` |

![Widgets](images/Edit-Widgets.png)

## Status page

![Status](images/Status.png)

Green = healthy. Amber = warning (often cached data or missing optional source). Use this before digging in logs.

## Updates

| Problem | What to try |
|---------|-------------|
| Devices not updating | Tag pushed as `vX.Y.Z`? `sqndash --check` |
| Safety check failed | New version did not start; fix and retag, or `sqndash --force-update` |
| Force update hangs on Pi | Re-run `install.sh`, or SSH and run `sqndash --force-update` |

## Backup

![Backup controls](images/Edit-Screens-Backup.png)

Download strips the TimeTree password. Restore keeps the password already on the device if the file had none.

## Wake-on-LAN

Opening `http://<pi>:3000` cannot wake a powered-off Pi. Use a phone WoL app with the Pi’s MAC on the same LAN. Ethernet is more reliable than Wi-Fi.

## Logs on a Pi

```bash
journalctl -u squadron-dashboard -e
```

Unit name may vary slightly; use whatever `install.sh` printed.
