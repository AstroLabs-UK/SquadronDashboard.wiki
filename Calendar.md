# Calendar

On `/edit`, pick **Calendar source**: ICS import or TimeTree.

## ICS

Works with Google, Outlook, iCloud, or any calendar that gives a private iCal / subscribe URL.

![ICS settings](images/Edit-Calendar-ICS.png)

### Google Calendar

1. Open the squadron calendar → Settings for that calendar.
2. Under Integrate calendar, copy **Secret address in iCal format**.
3. Paste it on `/edit`, Save, then Test calendar.

`webcal://` links are stored as `https://`.

### Uniform from events

In the description, on its own line:

```text
Uniform: Working blues
```

Or in the title:

```text
Parade [Uniform: PT kit]
```

You can also type uniform rows by hand:

![Events and uniform](images/Edit-Events-Uniform.png)

## TimeTree

Built into the dashboard. No extra process.

![TimeTree settings](images/Edit-Calendar-TimeTree.png)

1. Set source to TimeTree.
2. Enter email and password, click Connect.
3. Choose a calendar.
4. Tick tags to filter the public list (none ticked = show everything).
5. Optional: mark Uniform tags so those event titles feed the Uniform panel.
6. Save, then Test calendar.

Credentials stay in `data/data.json` on the device. The public API never gets the real password. Editors see `********` after save. Downloaded backups strip the password.

Events refresh at most about every 10 minutes. If TimeTree is down, the last good list is kept for up to about a day. Tag names refresh about once a week.

Uses the same unofficial API as [timetree-live-ics](https://github.com/mr-onadasky/timetree-live-ics). Fine on the same Pi as the rest of the app.

## Status

`/status` shows feed health. An amber strip appears on the public board if the calendar is offline or only serving cache.
