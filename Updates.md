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

Before switching, the new build must answer `/healthz`. If it fails, the previous version is put back and that release is skipped for a while so the device is not stuck in a loop.

## Manual update

```bash
cd /path/to/SquadronDashboard
git fetch --tags origin
git reset --hard v1.8.0
git clean -fd
npm install --omit=dev
```

Use `origin/Stable` or `origin/Update` instead of a tag when that is what you want. Then restart: `sqndash --restart`, or stop and `npm start`, or `docker compose up -d --build`.

## Commands

```bash
sqndash --check
sqndash --update
sqndash --force-update
sqndash --restart
```

Windows: `.\sqndash.cmd` or `.\sqndash.ps1` from the project folder.

## Maintainers: cut a release

```bash
git checkout Stable && git pull
# bump package.json, merge from Update if needed
git tag v1.8.0
git push origin v1.8.0
```

Tags must match `vMAJOR.MINOR.PATCH`. Names like `v1.8.0-beta` are ignored on the stable channel.

## Settings across updates

Settings live in `data/`, not in git. A copy is kept in `.squadron-dashboard-backup` next to the app folder. After an update, missing settings are restored from that backup when the app starts or when the next update runs.
