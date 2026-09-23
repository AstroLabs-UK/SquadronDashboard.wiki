# Install · Windows

```text
Install
├── Raspberry Pi     → [Install](Install)
├── Windows          ← you are here
├── Linux            → [Linux](Install-Linux)
└── Docker           → [Docker](Install-Docker)
```

1. Install [Node.js LTS](https://nodejs.org/) and [Git for Windows](https://git-scm.com/download/win).
2. Clone and start:

```powershell
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
npm install --omit=dev
npm start
```

3. Open http://localhost:3000 (display) and http://localhost:3000/edit (settings).

![Edit · General](images/Edit-General.png)

### Useful commands

From the project folder:

```powershell
.\sqndash.cmd --check
.\sqndash.cmd --set-pin
.\sqndash.cmd --restart
```

Or use `.\sqndash.ps1` the same way.

### PIN

![Editor unlock](images/Pin.png)

Settings are stored under `data\` in the project folder.
