# Install

Pick your platform:

```text
Install
├── Raspberry Pi (room screen)     → below
├── Windows                        → [Windows](Install-Windows)
├── Linux (no install script)      → [Linux](Install-Linux)
└── Docker                         → [Docker](Install-Docker)
```

After any install, open `/edit` on the same network, set the squadron name and sources, and keep the PIN somewhere safe.

![Room display](images/Dashboard.png)

---

## Raspberry Pi

Best option for a wall-mounted room screen.

### One-line install (fresh Pi OS)

```bash
curl -fsSL https://raw.githubusercontent.com/AstroLabs-UK/SquadronDashboard/refs/heads/Stable/install.sh | bash
sudo reboot
```

### Or clone first

```bash
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
./install.sh
```

`install.sh` is safe to run again. It installs Node if needed, runs the app as a systemd service, sets up auto-update and auto-shutdown, and puts `sqndash` on your PATH. At the end it prints a random 6-digit PIN for `/edit`. Write that down.

### Kiosk (fullscreen Chromium)

```bash
chromium-browser --kiosk --noerrdialogs --disable-infobars http://localhost:3000
```

Put that in your Pi OS autostart file (often `~/.config/lxsession/LXDE-pi/autostart`; older setups want `@` in front of the line).

### Find the Pi on the network

```bash
hostname -I
```

Then open `http://<ip>:3000` and `http://<ip>:3000/edit`.

![Edit on a phone](images/Edit-Mobile.png)

### PIN unlock

If a PIN is set, `/edit` asks for it first:

![Editor unlock](images/Pin.png)

Change it later with:

```bash
sqndash --set-pin
```

### Other platforms

* [Windows](Install-Windows)
* [Linux](Install-Linux)
* [Docker](Install-Docker)
