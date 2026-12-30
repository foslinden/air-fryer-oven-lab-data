# LINDEN Shunde Thermal & Reliability Lab: Open Appliance Benchmark Datasets

Open performance benchmark datasets published by the **LINDEN Shunde Thermal & Reliability Lab** (**Foshan Linden Intelligent Appliances Co., Ltd.**, Shunde, Foshan, China).

**Official Testing & QC Lab Hub:** [In-House Air Fryer Oven & Dehydrator Testing Lab (8 Published Studies, 6 Test Benches & Certificate Ledger)](https://www.foslinden.com/oem-testing-qc-lab.html)

All thermocouple logs, anemometer readings, surface temperature-rise records, and cavity durability trials in this repository represent observable performance benchmarks collected on production 12L, 16L, and 30L countertop air fryer ovens and 8-tray/12-tray SUS304 stainless steel food dehydrators (ISO 9001:2015 manufacturing, standard OEM/ODM starting at MOQ 1,000 units).

> **Scope Note:** This repository publishes verified thermal and reliability test outcomes for appliance QA engineers, compliance auditors, and retail sourcing teams. Proprietary CAD drawings, mold tolerances, PCB schematics, firmware source code, and BOM/supplier details are excluded.

## Published Open Datasets, Permanent DOIs & Technical Reports

| # | Benchmark Study | Key Measured Findings | CSV Dataset | External Archive / DOI | Full Technical Report |
| :- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Airflow Design, 4.21 m/s Velocity & Browning (12L / 30L)** | 4.21 m/s rack-center velocity (30L, 1,711W), high vs. low fan 9-point spread across 3 tube types, 5/5 door silicone seal pass, 500g fries & toast shade logs | [`30L-12L-airflow-velocity-browning-doorseal-summary.csv`](30L-12L-airflow-velocity-browning-doorseal-summary.csv) | [Medium Buyer Summary](https://medium.com/@foslinden/same-1-700w-very-different-fries-what-4-21-b3f470e8d728) | [Airflow & Browning Lab Bulletin](https://www.foslinden.com/air-fryer-oven-airflow-design-browning-test.html) |
| **2** | **Commercial Food Dehydrator 27-Point Map & 30-Food Trials** | 0.7°C top-to-bottom spread at 60°C; 88.9–90.7°C steady band at 85°C (clearing USDA 71°C jerky safety line); scale-verified weight-loss across jerky, pet treats, mushrooms & herbs | [`dehydrator-27pt-cavity-temp-map-60c-85c.csv`](dehydrator-27pt-cavity-temp-map-60c-85c.csv) · [`dehydrator-30-foods-weight-loss-trials.csv`](dehydrator-30-foods-weight-loss-trials.csv) | [Hugging Face Dataset](https://huggingface.co/datasets/foslinden/commercial-food-dehydrator-27pt-thermal-dehydration-rates) | [Commercial Dehydrator OEM Guide](https://www.foslinden.com/commercial-food-dehydrator-jerky-pet-treats-mushrooms-herbs-oem.html) |
| **3** | **Surface Temperature Rise: EN 60335-2-9 A13 vs. UL 1026** | Measured exterior touch-temperature rise on door glass, handles, housing, and control panels across 12L, 16L, and 30L platforms | [`12L-16L-30L-surface-temp-rise-en-a13-ul1026.csv`](12L-16L-30L-surface-temp-rise-en-a13-ul1026.csv) | [Hugging Face Dataset](https://huggingface.co/datasets/foslinden/air-fryer-oven-surface-temp-rise-en-a13-ul-1026) | [Surface Temp Rise Lab Report](https://www.foslinden.com/air-fryer-oven-surface-temperature-rise-en-a13-ul-1026.html) |
| **4** | **Heating Elements: Stainless Calrod vs. Quartz vs. Carbon (30L)** | Same-chassis 9-channel K-type thermocouple logs (3s interval) comparing preheat speed, cycling amplitude, and 9-point spread | [`30L-heating-elements-highspeed-airfry-230C-9pt-3s.csv`](30L-heating-elements-highspeed-airfry-230C-9pt-3s.csv) · [`30L-heating-elements-lowspeed-bake-230C-9pt-3s.csv`](30L-heating-elements-lowspeed-bake-230C-9pt-3s.csv) | [DOI: 10.6084/m9.figshare.35497084](https://doi.org/10.6084/m9.figshare.35497084) (Figshare) | [Heating Elements 9-Point Report](https://www.foslinden.com/air-fryer-oven-heating-element-stainless-vs-quartz-vs-carbon.html) |
| **5** | **Cavity Temperature Accuracy & Preheat (12L / 16L / 30L)** | 5-second K-type cavity-center logging across 60-minute cycling; documents 39.5°C peak gap between static Toast (259.6°C) and Air Fry (220.1°C) at identical 230°C setting | [`12L-16L-30L-temperature-accuracy-summary.csv`](12L-16L-30L-temperature-accuracy-summary.csv) | [DOI: 10.5281/zenodo.25650647](https://doi.org/10.5281/zenodo.25650647) (Zenodo / CERN) | [Temperature Accuracy & Preheat Report](https://www.foslinden.com/air-fryer-oven-temperature-accuracy-preheat-test.html) |
| **6** | **Galvanized Steel vs. SUS304 Cavity Corrosion (250 Cycles)** | 28-day parallel endurance test at 450°F (232°C): 0.9% NaCl saline steam triggers first pinpoint rust at Cycle 150 and seam oxidation by Cycle 250 | [`galvanized-vs-sus304-250-cycle-milestones.csv`](galvanized-vs-sus304-250-cycle-milestones.csv) | [DOI: 10.17632/8mbrx5gxnc.1](https://data.mendeley.com/datasets/8mbrx5gxnc/1) (Mendeley Data) | [250-Cycle Cavity Corrosion Report](https://www.foslinden.com/galvanized-steel-vs-stainless-air-fryer-oven-cavity-250-cycles-test.html) |

## Official Manufacturer & Open Research Profiles

- **OEM Testing & QC Lab Hub (8 Studies & Cert Ledger):** https://www.foslinden.com/oem-testing-qc-lab.html
- **Official Website:** https://www.foslinden.com/
- **OEM / ODM Engineering Capabilities (MOQ 1,000 units):** https://www.foslinden.com/oem.html
- **12L / 16L / 30L Platform Comparison:** https://www.foslinden.com/compare.html
- **Hugging Face Open Datasets:** https://huggingface.co/foslinden
- **Zenodo (CERN) Archive:** https://zenodo.org/records/25650647
- **Figshare Author Profile:** https://figshare.com/authors/linden_foslinden/26960659
- **Mendeley Data (Elsevier):** https://data.mendeley.com/datasets/8mbrx5gxnc/1
- **Medium Engineering Notes:** https://medium.com/@foslinden
- **Contact:** `sale@foslinden.com`

## License

All CSV benchmark datasets and documentation in this repository are released under [CC BY 4.0](LICENSE). Attribution: *LINDEN Shunde Thermal & Reliability Lab, Foshan Linden Intelligent Appliances Co., Ltd. (https://www.foslinden.com)*.
