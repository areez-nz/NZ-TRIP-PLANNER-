# Auckland Trip Split

A one-page app for tracking shared trip expenses (NZD) and working out who owes whom.

## Features
- Add expenses: amount, what it was, who paid, who it was for (50/50, one person, or a custom %), category, date, place and a note
- Running balance showing who owes whom, with an optional FJ$ equivalent
- Record pay-backs to settle up
- Trip log grouped by day, with category filters, editing and deleting
- Spending breakdown by category
- Trip notes

## Running it
Open `index.html` in Chrome or Safari. There is nothing to install or build.

## Hosting on GitHub Pages
1. Create a new repository and upload `index.html` and this README.
2. Go to **Settings → Pages**, set the source to the `main` branch with the `/ (root)` folder, and save.
3. After a minute, the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Where data is saved
Outside Claude, entries are saved in the browser you use (localStorage). Each device and browser keeps its own separate list, and clearing your browser data erases it.
The shared sync across devices only works in the version published on Claude.
