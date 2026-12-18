# AGENTS.md

On the Decay of the Hundred Rupee Note: one static page, `index.html`, on how much the Indian rupee lost in purchasing power from 1990 to 2025. Live page: https://03shraddha.github.io/rupee-decline/

- No build step, no dependencies to install, no tests. Open `index.html` in a browser to check a change.
- The page holds its markup, styles, script and data. Keep it in one file.
- The CPI and USD/INR numbers sit in the `data` object in the script. Keep the source note in the page footnote true when you change them.
- Do not present basket quantities as recorded prices. They are derived from the CPI ratio.
- Do not rename `index.html`: GitHub Pages serves it from the root of `main`.

Details: [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) and [docs/data.md](docs/data.md).
