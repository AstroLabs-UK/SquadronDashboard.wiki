# Troubleshooting

## PIN and /edit

| Problem | What to try |
|---------|-------------|
| Cannot open `/edit` | Use the PIN from install, or run `sqndash --set-pin` on the device |
| Forgot PIN | `sqndash --set-pin` sets a new one |
| Too many wrong attempts | Wait about 5 minutes |
| Anyone on the network can edit | Set a PIN |

## Calendar

| Problem | What to try |
|---------|-------------|
| No events | Source set on `/edit`? ICS secret link valid? TimeTree connected and calendar chosen? |
| Test calendar fails | Read the error on `/api/events` and `/status` |
| Tags empty after browser refresh | Connect once if the catalogue never saved. Is the password still stored? |
| Only some events | Tag filter active? Uncheck all tags to show everything |
| Amber banner on the board | Feed offline or cached only; check network and the ICS/TimeTree setup |

## Leaderboard and news

| Problem | What to try |
|---------|-------------|
| Empty leaderboard | Sheet published as CSV? URL on `/edit`? Name/Points headers? Open `/api/leaderboard` |
| Empty news | News ticked on `/edit`? Open `/api/news` |

## Updates

| Problem | What to try |
|---------|-------------|
| Devices not updating | Tag pushed as `vX.Y.Z`? `sqndash --check` shows the target. Update-channel devices ignore tags |
| Safety check failed | New version did not start; old one kept. Fix, tag again, or `sqndash --force-update` |
| Force update cannot find remote | `git remote -v`, then `git fetch --tags origin` |
| Force update button hangs on Pi | Re-run `install.sh`, or SSH and run `sqndash --force-update` |
| Dashboard stopped after update | Pi should return within about 30 minutes, or `sqndash --restart`. On Windows restart `npm start` |

## Settings disappeared

They should come back from `.squadron-dashboard-backup` (next to the app folder) on start or on the next update. If both `data/data.json` and that backup are gone, configure `/edit` again or restore a downloaded config file.

## Wake-on-LAN

Opening `http://<pi>:3000` cannot wake a powered-off Pi. Nothing listens on port 3000 when the machine is off.

Use a phone WoL app (or a router tool) with the Pi’s MAC address on the same LAN. Wired Ethernet is more reliable than Wi-Fi. On the Pi, magic-packet wake is something like `sudo ethtool -s eth0 wol g` (or `end0` on newer Pi OS).

## Logs on a Pi

```bash
journalctl -u squadron-dashboard -e
```

The unit name may differ slightly depending on what `install.sh` registered. Use whatever name the installer printed.

## Still stuck

1. Open `/status`
2. Hit `/healthz` (should return ok)
3. Run `sqndash --check`
4. Open the `/api/...` endpoint for the panel that failed and read the JSON error
