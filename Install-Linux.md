# Install · Linux

```text
Install
├── Raspberry Pi     → [Install](Install)
├── Windows          → [Windows](Install-Windows)
├── Linux            ← you are here
└── Docker           → [Docker](Install-Docker)
```

No Pi installer script. Use Node directly:

```bash
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
npm install --omit=dev
npm start
```

Display: http://localhost:3000  
Edit: http://localhost:3000/edit

![Edit · General](images/Edit-General.png)

Set a PIN if the machine is on a shared network:

```bash
./sqndash.sh --set-pin
```

![Editor unlock](images/Pin.png)

For a permanent service, use systemd yourself or run under Docker (see [Docker](Install-Docker)).
