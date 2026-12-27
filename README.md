<table align="right"><tr><td><img width="400" src="docs/demo.gif" alt="Picking a year to see what 100 rupees from then is worth now"></td></tr></table>

# On the Decay of the Hundred Rupee Note

An interactive single-page working paper visualising the declining purchasing power of the Indian rupee, 1990 to 2025.

Light-mode, LaTeX-paper aesthetic with typewriter and Garamond typography. CPI series from the World Bank WDI (FP.CPI.TOTL, 2010 = 100). USD/INR annual averages from RBI / CEIC / Wikipedia.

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

## Files

- `index.html` self-contained. Loads Google Fonts (EB Garamond, Special Elite, JetBrains Mono) and Chart.js 4.4.1 from jsdelivr. No build step.

## Data notes

Basket prices are indicative 2025 averages from MoSPI and trade press. Quantities for earlier years are derived by deflating with the CPI ratio, not from direct historical price series, so they show the relative purchasing power rather than recorded retail prices.
