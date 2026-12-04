# Display & sleep

## Sleep vs power-off

By default the room screen **sleeps** (pure black cover + best-effort HDMI blank). The Pi stays on.

Wake by:

* Opening `/edit` or `/events` and entering the PIN, or  
* Powering the TV on (HDMI connect is watched on Raspberry Pi)

Optional on `/edit`: **Also shut down the computer** — uses the OS shutdown timer instead of soft sleep.

![General settings](images/Edit-General.png)

## Sleep animation

When the screen sleeps (inactivity timer, weekly schedule, **Sleep screen** on `/edit`, or restart):

1. Full **black** cover appears **immediately** (no frozen half-drawn UI).
2. Logo fades in on black (custom loading logo if set).
3. Logo fades out.
4. Screen stays pure black until wake.

**Restart** and **Sleep screen** notify the room display quickly (about every 0.8s). Restart puts screens to sleep first so they go black straight away.

## Weekly on-hours schedule

When enabled, the screen is **awake only** during the windows you set; it sleeps the rest of the time.

**Default after install/update:** Monday and Tuesday, **19:00–21:30** (local time).

You can add **multiple** windows (any combination of days and times) under General on `/edit`.

Turn the schedule off to leave only the inactivity timer (and manual sleep).

## Parade night now

On `/edit` → **Parade night now**:

* Keeps the screen **awake** until a time you choose (HH:MM), or for about 2.5 hours if you leave the time blank.
* Overrides the weekly schedule until it expires.
* **Clear parade override** returns to normal schedule behaviour.

## Inactivity timer

**Screen off after (minutes)** still applies while the schedule says the screen should be on. After that many minutes with no wake, soft sleep runs again.
