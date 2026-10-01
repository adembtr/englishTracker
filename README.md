# English Tracker

Track the English words and grammar patterns you keep running into while reading, and get a nudge when it is time to study them.

**Live demo:** [adembtr.github.io/englishTracker/english-trakcer.html](https://adembtr.github.io/englishTracker/english-trakcer.html)

## How it works

Instead of a fixed review calendar, English Tracker counts **encounters**:

1. Add a **word** (with its definition or translation) or a **grammar rule** (with an example sentence) the first time you meet it. It starts in **Monitoring**.
2. Each time you come across it again, press **+** to log another encounter.
3. At **3 encounters** the item is flagged **Needs Study** with a "Study Now!" alert; at 5 or more it is marked critical.
4. After studying it, press the **check** button (shown from 3 encounters): the encounter counter resets and a new **study cycle** begins (status **Learning**).
5. From the second cycle on, an item can be archived as **Mastered**.

## Features

- **Vocabulary** and **Grammar** tabs, each with search, a status filter (Needs Study / Learning / Monitoring / Mastered) and sorting (most encounters, recently added, alphabetical, study cycle)
- Color-coded cards showing current and total encounters, the date added, time since the last study session, the cycle number and a "New" badge for items added in the last 24 hours
- Dashboard counters for Needs Study, Learning, Tracking and Mastered
- Daily **study streak**, counted on consecutive days when you mark items as studied
- **Analytics** tab:
  - status distribution (donut chart)
  - repeat-study chart: words studied 1x, 2x and 3x+ (bar chart)
  - "Persistent Difficulties": words you have studied 3 or more times
  - totals for words, grammar rules, streak days and mastered items
- **Settings** tab:
  - export everything to a JSON backup file
  - import a backup, either replacing the current data or merging it (duplicates are skipped)
- Backup reminder banner when the last export is 7 or more days old
- All data stays in your browser (`localStorage`); nothing is sent to a server

## Tech stack

- [React 19](https://react.dev/)
- [shadcn/ui](https://ui.shadcn.com/) components on [Radix UI](https://www.radix-ui.com/) primitives
- [Tailwind CSS](https://tailwindcss.com/)
- [Recharts](https://recharts.org/) for the charts
- [Sonner](https://sonner.emilkowal.ski/) toasts and [Lucide](https://lucide.dev/) icons
- Bundled with [Parcel](https://parceljs.org/) into one self-contained HTML file

The repository contains only that production build, `english-trakcer.html` (about 950 KB with all JavaScript and CSS inlined). The React source code is not included.

## Run locally

No installation or build step is needed: clone the repository and open `english-trakcer.html` in a modern browser. Or serve the folder locally:

```bash
git clone https://github.com/adembtr/englishTracker.git
cd englishTracker
python3 -m http.server 8000
```

Then open http://localhost:8000/english-trakcer.html. Web fonts are loaded from Google Fonts, so they need an internet connection.

## License

Released under the [MIT License](LICENSE).

---

Built by [Adem Batur](https://github.com/adembtr)
