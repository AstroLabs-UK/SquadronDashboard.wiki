# Updates

## Channels

| Channel | Follows |
|---------|---------|
| stable (default) | Tags like `v1.8.0`, Stable branch as fallback |
| update | Tip of the Update branch |

```bash
sqndash --channel
sqndash --channel stable
sqndash --channel update
```

Use **update** on a test machine. Room screens should stay on **stable** unless you are deliberately testing.

## Auto-update

On a Pi installed with `install.sh`, a host timer runs shortly after boot and about every 30 minutes.

Windows and bare Node check at launch and every 5 minutes. Disable with `AUTO_UPDATE=0`.

Before switching, the new build must answer `/healthz`. If it fails, the previous version is put back and that release is skipped for a while.

While an **automatic** update is applying, the **room screen stays on the dashboard** and shows a small spinner in the top-right of the header (logo and clock are slightly squeezed).

## Force update

**Force update** on `/edit` (orange button when available) downloads new code to disk.

* Room screens go to the full **`/updating`** page for a force update.
* Settings in `data/` are kept.
* The new code is applied on the next process start — use **Restart now** (or reboot) when you want it live.

![Screens and backup](images/Edit-Screens-Backup.png)

## Manual update

```bash
cd /path/to/SquadronDashboard
git fetch --tags origin
git reset --hard v1.8.0
git clean -fd
npm install --omit=dev
```

Then `sqndash --restart`, or stop and `npm start`, or `docker compose up -d --build`.

## Commands

```bash
sqndash --check
sqndash --update
sqndash --force-update
sqndash --restart
```

Windows: `.\sqndash.cmd` from the project folder.

## Maintainers: cut a release

```bash
git checkout Stable && git pull
git tag v1.8.0
git push origin v1.8.0
```

Tags must match `vMAJOR.MINOR.PATCH`.

## Settings across updates

Settings live in `data/`, not in git. A copy sits in `.squadron-dashboard-backup` / `sqndash-data-backup` and is restored if needed after an update.
