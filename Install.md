# Install

## Raspberry Pi

Fresh Pi OS:

```bash
curl -fsSL https://raw.githubusercontent.com/AstroLabs-UK/SquadronDashboard/refs/heads/Stable/install.sh | bash
sudo reboot
```

Already cloned:

```bash
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
./install.sh
```

Safe to run `install.sh` more than once. It installs Node if needed, runs the app as a systemd service, sets up auto-update and auto-shutdown, and puts `sqndash` on your PATH. At the end it prints a random 6-digit PIN for `/edit`. Write that down.

### Kiosk

Fullscreen Chromium when the desktop starts:

```bash
chromium-browser --kiosk --noerrdialogs --disable-infobars http://localhost:3000
```

Add that to your Pi OS autostart file. On many images that is `~/.config/lxsession/LXDE-pi/autostart`. Older setups want `@` in front of the line. Path depends on the Pi OS version.

The app reloads itself after an update, so you rarely need to touch the screen.

### Find the Pi on the network

```bash
hostname -I
```

Open `http://<that-ip>:3000` from a phone or laptop on the same LAN.

## Windows

Install [Node.js LTS](https://nodejs.org/) and [Git for Windows](https://git-scm.com/download/win), then:

```powershell
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
npm install --omit=dev
npm start
```

Display: http://localhost:3000  
Edit: http://localhost:3000/edit

From the project folder:

```powershell
.\sqndash.cmd --check
.\sqndash.cmd --set-pin
```

## Linux (no install script)

```bash
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
npm install --omit=dev
npm start
```

## Docker

```bash
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
docker compose up -d --build
docker compose logs -f
```

Settings persist in a volume (see `docker-compose.yml`).

## After install

1. Open `/edit` from something on the same network.
2. Set name, weather, calendar, leaderboard as needed.
3. Confirm the PIN (`sqndash --set-pin` to change it).
4. Point the kiosk browser at the display URL if you have not already.

Runtime settings live in `data/` on the device. They are not in git. A backup copy sits in `.squadron-dashboard-backup` next to the app folder.
