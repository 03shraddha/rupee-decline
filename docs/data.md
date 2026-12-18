# Data

Where the numbers on the page come from. Back to the [README](../README.md).

| Series | Source | Notes |
|--------|--------|-------|
| CPI | World Bank WDI, indicator FP.CPI.TOTL for India | 2010 = 100 |
| USD/INR | RBI via CEIC | Annual averages |
| Basket prices | MoSPI | Indicative 2025 prices |

The page footnote says the 2025 and 2026 figures are projected.

## Basket prices in 2025

| Item | Price in rupees |
|------|-----------------|
| Rice, per kg | 45 |
| Milk, per litre | 60 |
| Petrol, per litre | 105 |
| Cinema ticket | 250 |

## Formula

Fig. 1, the real value of ₹100 in year t, with a chosen base year: `100 * (CPI of base year / CPI of year t)`.

The worth today of ₹100 from the chosen year: `100 * (CPI of chosen year / CPI of 2026)`.

The basket price for the chosen year is the 2025 price times `CPI of chosen year / CPI of 2026`. The quantity is ₹100 divided by that price. It does not come from price records of that year.
