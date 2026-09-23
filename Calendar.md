# Calendar

On `/edit`, pick **Calendar source**: ICS import or TimeTree.

## ICS

Works with Google, Outlook, iCloud, or any calendar that gives a private iCal / subscribe URL.

### Google Calendar

1. Open the squadron calendar → Settings for that calendar.
2. Under Integrate calendar, copy **Secret address in iCal format**.
3. Paste it on `/edit`, Save, then Test calendar.

`webcal://` links are stored as `https://`.

### What appears on the board

Upcoming events only. Finished ones drop off. All-day and multi-day events work. Repeats, moved occurrences, and cancellations from the ICS file are applied.

### Uniform from events

In the description, on its own line:

```text
Uniform: Working blues
```

Or in the title:

```text
Parade [Uniform: PT kit]
```

Those fill the Uniform panel for this week and next. You can also type uniform rows by hand on `/edit`.

## TimeTree

Built into the dashboard. No extra process.

1. Set source to TimeTree.
2. Enter email and password, click Connect.
3. Choose a calendar.
4. Tick tags to filter the public list (none ticked = show everything).
5. Optional: mark **Uniform tags** so those event titles feed the Uniform panel.
6. Save, then Test calendar.

### Credentials

Kept in `data/data.json` on the device only. The public API never gets the real password. Editors see `********` after save.

Downloaded backups strip the password. Restore keeps the password already on the Pi if the file had none.

### Refresh

Events update at most about every 10 minutes. If TimeTree is down, the last good list is kept for up to about a day. Tag names refresh about once a week so renames do not stick forever in the edit UI.

Uses the same unofficial TimeTree web API as [timetree-live-ics](https://github.com/mr-onadasky/timetree-live-ics). A few HTTP calls on a timer. Fine on the same Pi as the rest of the app.

## Status and stale banner

`/status` shows whether the feed is configured, last fetch time, errors, and for TimeTree the calendar name, masked email, and tag counts.

If the feed is offline or only serving cache, the public board shows an amber strip at the top.
