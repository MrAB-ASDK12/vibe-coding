# Dana's Advent Calendar 🎄

A 24-door advent calendar for December 2026. Doors unlock at midnight Iowa time.

## Files
- `index.html` — the calendar page
- `advent.xlsx` — **the spreadsheet you edit** (one row per door)
- `xlsx.full.min.js` — lets the page read the spreadsheet

## Editing
1. Open `advent.xlsx` in Excel, Numbers, or Google Sheets (keep it as .xlsx).
2. Change any row. `aaron_notes` never shows on the site.
3. Upload the new `advent.xlsx` to this repo (Add file → Upload files), replacing the old one. Commit.

## Testing without spoiling
- `…/?preview` unlocks every door.
- `…/?date=2026-12-18` shows the calendar as if it were that day.
Opened doors are remembered per browser, so testing on Dana's device would mark doors as opened there.

## Next year
Change `YEAR` and `CHANUKKAH_FIRST_NIGHT` near the top of the script in `index.html`, and refill the spreadsheet.
