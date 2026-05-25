# Budget Tracker

A personal finance tracker built with vanilla HTML, CSS, and JavaScript.

**[Live Demo](https://yourusername.github.io/budget-tracker)** ← replace with your actual URL

---

## Features

- Add and delete income and expense transactions
- Organize transactions by category (housing, food, transport, etc.)
- Navigate between months to view historical data
- Doughnut chart showing spending breakdown by category
- Bar chart showing income vs. expenses over the last 6 months
- Summary cards for total income, expenses, balance, and savings rate
- Data persists in the browser via localStorage — no backend needed
- Responsive layout for mobile and desktop
- Supports light and dark mode

## Tech stack

- HTML5
- CSS3 (CSS variables, grid, flexbox)
- Vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) for data visualization

## Running locally

No build tools or dependencies required. Just open `index.html` in your browser:

```bash
git clone https://github.com/HueyLu/budget-tracker.git
cd budget-tracker
open index.html
```

## What I learned

- Managing application state in vanilla JS without a framework
- Using localStorage to persist data across sessions
- Building dynamic charts with Chart.js
- Organizing a single-page app with clean, modular functions
- Responsive layout with CSS Grid and media queries

## Roadmap

- [ ] Export transactions to CSV
- [ ] Set monthly budget goals per category
- [ ] Recurring transactions
- [ ] Multi-currency support
