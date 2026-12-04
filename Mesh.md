# Multi-screen mesh

Link several devices on the same network so one **host** shares settings with **followers**. Every device still runs its own dashboard on localhost.

Configure under **Multi-screen mesh** on `/edit`.

## Roles

| Role | Behaviour |
|------|-----------|
| **Solo** | No sharing (default) |
| **Host** | Other devices can pull settings from this one |
| **Follower** | Pulls settings from the host (or backups) |

Use the same **group name** on every screen in the set.

## Discovery

Devices announce themselves with **UDP** on port **41234** so they can find each other on the LAN.

UDP is optional. If broadcast is blocked (guest Wi‑Fi, some school networks):

1. Note the host’s IP from `/edit` mesh status or the router.  
2. On each follower, set **Host URL** to `http://<host-ip>:3000`.  
3. Optionally list more URLs under **Other host URLs** (one per line).

HTTP pull works without UDP.

## Failover

Followers try, in order:

1. Configured host URL  
2. Known host URLs  
3. Discovered peers that look like hosts  

**Priority** (higher number preferred) decides which peer wins when several are available.

## What followers keep locally

These are **not** overwritten by the host:

* Squadron name  
* Theme  
* Unit crest / loading logo  
* Location  

Everything else (widgets, calendars structure, boards, schedule, etc.) can sync from the host. Passwords are not pushed as plaintext.

## Buttons

* **Scan network** – refresh peer list and this device’s IP  
* **Pull from host now** – force a settings pull (follower)
