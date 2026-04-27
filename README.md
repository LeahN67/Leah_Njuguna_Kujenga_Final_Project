# The Carbon Justice Gap
### How Much Revenue Are Murang'a Farmers Losing Because MRV Is Too Expensive - And Can a $0 Satellite Pipeline Fix It?

**Kujenga Final Project | Author:** Leah Njuguna | **Country:** Kenya | **April 2026**

---

## Overview

Smallholder farmers in Murang'a County, Kenya hold roughly **97.5 million tonnes of CO2 equivalent** in soil organic carbon and aboveground biomass across 253,743 hectares. Yet they earn almost none of the resulting revenue from voluntary carbon markets. The barrier is not the carbon - it is the cost of *Measurement, Reporting and Verification* (MRV): traditional ground-based methods cost **USD 20-50 per tonne** to verify, which frequently exceeds the market price of carbon credits.

This project uses four mathematical tools to quantify the revenue gap and model what a near-zero-cost satellite MRV pipeline changes for farmers.

---

## Research Question

> **What is the annual revenue gap for Murang'a farming households, and what does a $0.30/t satellite MRV pipeline unlock?**

---

## Methods

| Section | Tool | Question answered |
|---------|------|-------------------|
| 2 | Linear regression | How does MRV cost eat into farmer revenue as a function of carbon price? |
| 3 | RothC differential equation model | How do regenerative farming practices change soil carbon trajectories over 8 years? |
| 4 | Welch's t-test | Are SOC differences between sub-counties statistically real or satellite noise? |
| 5 | Revenue scenario analysis | What does the justice gap look like per household at real market prices? |

---

## Key Findings

| | Traditional MRV ($25/t) | Satellite dMRV ($0.30/t) |
|---|---|---|
| Revenue at $13/t carbon | $0 / farm / yr | $69 / farm / yr |
| Revenue at $28/t carbon | $16 / farm / yr | $150 / farm / yr |
| County total gap at $28/t | - | **$24.1M / yr unlocked** |

- **Kangema** sub-county has the highest SOC (116 tC/ha); **Maragwa** the lowest (51 tC/ha). The difference is statistically significant (p < 0.001, Cohen's d = 2.99) - real spatial inequality, not measurement noise.
- The RothC model shows that regenerative practices (+40% NPP, more resistant plant inputs) meaningfully slow the rate of SOC decline relative to status quo over 8 years under real Murang'a climate data.

---

## Datasets

| File | Description | Source |
|------|-------------|--------|
| `muranga_subcounties.csv` | SOC, NDVI, temperature, rainfall per sub-county | Satellite-derived via GEE (SoilGrids 2.0 + Sentinel-2 + CHIRPS + ERA5), exported April 2026 |
| `muranga_climate_monthly.csv` | Monthly climate time series 2017-2024 | CHIRPS v3 + ERA5 Land via GEE |
| `mrv_cost_comparison.csv` | MRV verification costs by method | World Bank Carbon Pricing Report 2023; Verra 2024; Gold Standard 2024 |
| `carbon_price_history.csv` | Voluntary carbon market prices 2018-2025 | World Bank State and Trends of Carbon Pricing 2024 |

The satellite datasets are fully reproducible in [Google Earth Engine](https://code.earthengine.google.com) using the pipeline documented in the notebook (Section 0).

---

## Figures

| File | Description |
|------|-------------|
| `fig1_justice_gap.png` | Farmer revenue captured (%) vs MRV cost - the core linear relationship |
| `fig2_rothc.png` | RothC carbon trajectories under three management scenarios |
| `fig3_hypothesis.png` | SOC pixel distributions: Kangema vs Maragwa t-test |
| `fig4_revenue.png` | Annual county revenue vs carbon price for satellite vs traditional MRV |
| `fig5_household.png` | Per-household revenue comparison at $13/t and $28/t carbon |

---

## Reproducing the Analysis

**Requirements:** Python 3.9+

```bash
pip install numpy pandas matplotlib scipy
jupyter notebook Leah_Njuguna_Kenya_final_project.ipynb
```

Run all cells in order. The notebook loads data from the CSVs in this directory - no internet connection required after cloning.

To regenerate the satellite data from scratch, paste the GEE pipeline from Section 0 of the notebook into [code.earthengine.google.com](https://code.earthengine.google.com) and run it with a Google Earth Engine account.

---

## Limitations

- SOC pixel distributions use SoilGrids percentile layers (p5, p95), not independent field samples. Phase 2 will add ground-truth soil cores.
- RothC is calibrated for monocropping systems (Kamoni et al. 2007); Murang'a's intercropping introduces additional uncertainty.
- The 1% annual verifiable stock assumption is conservative - the actual fraction depends on BCR additionality methodology.
- Revenue projections assume all eligible carbon sells at market price; transaction costs and contract terms will reduce this.

---

## References

- Coleman, K. & Jenkinson, D.S. (1996). RothC-26.3 - A model for the turnover of carbon in soil.
- Kamoni, P.T. et al. (2007). Predicted soil organic carbon stocks and changes in Kenya. *Geoderma* 141, 3-4.
- World Bank (2024). State and Trends of Carbon Pricing 2024.
- Falloon, P. et al. (1998). Estimating the size of the inert organic matter pool. *Soil Biology and Biochemistry* 30.

---

*Kujenga - Mathematical Models and AI | April 2026*
