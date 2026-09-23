# Leaderboard

The board fetches a published CSV (usually Google Sheets).

## Columns

You need a name column and a points column. Header names are matched loosely (Name, Cadet, Points, Score, and similar). First row must be headers.

Example:

| Name | Flight | Points |
|------|--------|--------|
| Bloggs J | A | 120 |

The display shows individual top 5 and, if a flight column is present, flight top 3. Parsing lives in `lib/leaderboard.js` if you need to dig in.

## Publish from Google Sheets

1. File → Share → Publish to web.
2. Pick the tab, format CSV, publish.
3. Copy the URL into **Leaderboard CSV URL** on `/edit` and Save.

The Pi must be able to fetch the URL without signing into Google. Published “anyone with the link” is the usual approach.

## Check it

Open `http://<device>:3000/api/leaderboard`. You should get JSON rows, not an error page. Empty board usually means a bad URL, an unpublished sheet, or headers the parser does not recognise. `/status` also reports CSV health.

Sheet edits show up after the next successful fetch (often within a few minutes).
