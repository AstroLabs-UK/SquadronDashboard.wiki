# Leaderboard

The board fetches a published CSV (usually Google Sheets).

![General settings including CSV URL](images/Edit-General.png)

## Columns

You need a name column and a points column. Headers are matched loosely (Name, Cadet, Points, Score, and similar). First row must be headers.

## Publish from Google Sheets

1. File → Share → Publish to web.
2. Pick the tab, format CSV, publish.
3. Paste the URL into **Leaderboard CSV URL** on `/edit` and Save.

The device must fetch the URL without signing into Google.

## Check it

Open `http://<device>:3000/api/leaderboard`. You should get JSON rows. Empty board usually means a bad URL, unpublished sheet, or odd headers. `/status` also reports CSV health.

![Status](images/Status.png)

Sheet edits show up after the next successful fetch.
