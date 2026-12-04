# Squadron Dashboard wiki

Guides that would make the README too long. Short overview stays in the [README](https://github.com/AstroLabs-UK/SquadronDashboard#readme).

Code: [AstroLabs-UK/SquadronDashboard](https://github.com/AstroLabs-UK/SquadronDashboard)

![Room display](images/Dashboard.png)

## Guides

* [Install](Install) – Pi, Windows, Linux, Docker
* [Calendar](Calendar) – ICS and TimeTree
* [Leaderboard](Leaderboard) – Google Sheet CSV
* [Display & sleep](Display-Schedule) – weekly on-hours, parade night, sleep fade
* [Custom boards](Custom-Boards) – text and HTML panels
* [Mesh](Mesh) – multi-screen settings share
* [Edit tips](Edit-Tips) – search, presets, layout
* [Updates](Updates) – channels, tags, force update
* [Troubleshooting](Troubleshooting)

## On the device

| Page | URL |
|------|-----|
| Display | `http://<device>:3000/` |
| Edit | `http://<device>:3000/edit` |
| Events | `http://<device>:3000/events` |
| Status | `http://<device>:3000/status` |
| Updating | `http://<device>:3000/updating` |
| Health | `http://<device>:3000/healthz` |

Port defaults to 3000. Set `PORT` if you need another.
