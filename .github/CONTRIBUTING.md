# Contributing

The page is one file, `index.html`. It has no build step and no tests. Open it in a browser to check a change.

## How the pieces fit

| Part | Where | Role |
|------|-------|------|
| Page | `index.html` | Markup, styles and script in one file |
| Data table | `data` in the script | One CPI value and one USD/INR rate per year, 1990 to 2026 |
| Basket prices | `price2025` in the script | 2025 prices of rice, milk, petrol and a cinema ticket |
| Charts | Chart.js 4.4.1 from jsdelivr | Fig. 1 real value of ₹100, Fig. 2 USD/INR |
| Hero | `assets/readme/hero.png` | Screenshot of the live page, shown in the README |

The year slider runs from 1990 to 2025. Fig. 1 plots `100 * (CPI of the chosen year / CPI of year t)` for each year t. The line above the figures uses the 2026 CPI as the present: `100 * (CPI of the chosen year / CPI of 2026)`. The basket price for the chosen year is the 2025 price times that same ratio, and the page divides ₹100 by it. See [docs/data.md](../docs/data.md) for the data and its sources.

## Files

- `index.html` self-contained. Loads Google Fonts (Dancing Script) and Chart.js 4.4.1 from jsdelivr. No build step.


## Deploy on GitHub Pages

```bash
git clone https://github.com/03shraddha/rupee-decline.git
cd rupee-decline
# copy index.html into this folder, then:
git add index.html README.md
git commit -m "Add rupee purchasing power dashboard"
git push origin main
```

Then on GitHub:

1. Open the repo Settings tab.
2. Click Pages in the left sidebar.
3. Under Source, select Deploy from a branch.
4. Choose `main` branch, `/ (root)` folder, click Save.
5. Wait about 60 seconds. The page will be live at:
   `https://03shraddha.github.io/rupee-decline/`
