# Ultimatum Game – SEU332 Behavioural Game (Group 8)

A two-player, three-round Ultimatum Game website (RM100 -> RM60 -> RM30), built as a single HTML file.

## What is in this folder
| File | What it is |
|---|---|
| `index.html` | The complete website (HTML, CSS and JavaScript in one file). |
| `original-prompt.txt` | The full requirements used to build it. Use it to ask for changes. |
| `README.md` | This guide. |

## Links
- Live artifact (current version): https://claude.ai/artifact/WY1w6kn4zG6TeU39uGiYmu
- Excel library used for export (loaded automatically): https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js

## How the game works
1. Intro page, then demographics (11 questions): Player 1 answers first, then Player 2.
2. Explanation page.
3. Round 1 (RM100): Player 1 proposes, Player 2 accepts/rejects. Accept = game ends.
4. Round 2 (RM60): Player 2 proposes, Player 1 accepts/rejects.
5. Round 3 (RM30): Player 1 proposes, Player 2 accepts/rejects. Reject = both get RM0.
6. Summary page, then the overall dashboard (filter: All / Accepted / Rejected) with "Download Excel".
Both players share one device and pass it between turns.

## Next step: publish for everyone

### Option A – Share the claude.ai artifact link
1. Open the live artifact link above (the owner's account).
2. Use the artifact's Share option and set the link so the intended people can open it.
3. Send that link to participants.
Note: shared storage (so all games combine on one dashboard) only works for viewers that the artifact can read and write for. If a participant's browser cannot reach it, their games stay on their own device only. Test with a second phone before the real session.

### Option B – Host `index.html` on any static host (Netlify Drop, GitHub Pages, Cloudflare Pages)
1. Upload `index.html` (keep the file name `index.html`).
2. Share the URL it gives you.
Note: on a normal host there is no shared storage. Each device only keeps its own games (browser localStorage), so the dashboard and Excel show only games played on that device. To collect everyone's results in one place, send each game to a Google Sheet (needs a small Google Apps Script endpoint added to `finish()` in the code).

## Before going live
- Play one full game and check: demographics, flip card, accept/reject, summary, dashboard, Excel download.
- The dashboard has no password. Anyone who opens the page can see the results and download the Excel file.
- Clear test games before the real session (the data lives in shared storage and in each browser's localStorage under `ug_games`).

## Where to edit things in `index.html`
- `R=[...]` : round pots and who proposes.
- `Q=[...]` : demographic questions and answer options.
- `finish()` : saves each completed game.
- `excel()` : columns of the Excel export.

## Privacy
No names or personal identifiers are collected. Participation is anonymous and for academic use only.
