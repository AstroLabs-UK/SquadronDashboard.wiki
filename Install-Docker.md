# Install · Docker

```text
Install
├── Raspberry Pi     → [Install](Install)
├── Windows          → [Windows](Install-Windows)
├── Linux            → [Linux](Install-Linux)
└── Docker           ← you are here
```

```bash
git clone https://github.com/AstroLabs-UK/SquadronDashboard.git
cd SquadronDashboard
docker compose up -d --build
docker compose logs -f
```

Open http://localhost:3000 and http://localhost:3000/edit.

Settings persist in a volume (see `docker-compose.yml`). Map a different host port if 3000 is taken.

![Status](images/Status.png)

Health check used by Compose and the update safety net:

```text
GET /healthz
```
