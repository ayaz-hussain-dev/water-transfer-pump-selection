# Water transfer pump selection and pipe sizing

The task was to move **80 m³ of water through 200 m of pipe in eight hours**. I modelled two Lowara pumps in Excel to see whether a wider pipe would allow the smaller pump to meet the deadline.

I selected the **Lowara 10HM02 with a 65 mm pipe**. At low water, the model predicts a fill time of **7 hours 8 minutes**, leaving 52 minutes to spare. The same pump takes 9 hours 14 minutes with a 50 mm bore.

[Read the two-page report](Ayaz_Hussain_Water_Transfer_Pump_Study.pdf) · [Open the Excel workbook](Water_Transfer_Pump_Study.xlsx)

![Two open tanks linked by a pump and 200 m of pipe. With the source at +2 m and the receiving tank at +14 m, the static lift is 12 m.](figures/tank-layout.png)

## Why the pipe diameter matters

The model assumes two tanks open to the atmosphere. With the receiving tank at +14 m, the pump has to lift the water 10 m under normal conditions and 12 m when the source is low. I held both levels fixed during each transfer.

To finish on time, the pump must deliver at least **10 m³/h** (80 m³ ÷ 8 h). At that flow, the wider pipe reduces the water velocity and cuts the head lost to friction and fittings by 6.33 m.

| At 10 m³/h | 50 mm bore | 65 mm bore |
| :--- | ---: | ---: |
| Water velocity | 1.41 m/s | 0.84 m/s |
| Straight-pipe loss | 8.16 m | 2.20 m |
| Fitting loss | 0.57 m | 0.20 m |
| Total head loss | 8.73 m | 2.40 m |
| Head required at low water | 20.73 m | 14.40 m |
| **10HM02 head margin** | **−3.87 m** | **+2.47 m** |

At 10 m³/h the 10HM02 supplies 16.87 m of head. With the 50 mm pipe, the system needs 18.73 m even at the normal source level. That rules out this combination at both water levels.

## Finding the operating point

The system head is the sum of the static lift (Δz), pipe friction and fitting losses. I used the Darcy–Weisbach equation for the friction term.

**H = Δz + (fL/D + ΣK) × v²/(2g)**

I calculated the mean velocity (v) from the flow and internal diameter (D). Both pipes have the same length (L = 200 m) and assumed Darcy friction factor (f = 0.020). I used g = 9.81 m/s².

The entrance, two long-radius elbows, two open gate valves, an open swing check valve and the outlet give a combined loss coefficient (ΣK) of 5.6.

I joined adjacent points from Lowara’s three-phase, 50 Hz performance tables with straight lines. The chart shows both pumps at the low source level. Each dot marks an operating point where the pump head equals the system head.

![Pump and system curves at low water. The 10HM02 crosses the 65 mm system curve at 11.22 m³/h and 15.02 m head, above the minimum flow of 10 m³/h.](figures/pump-curves.png)

With the 65 mm pipe, the 10HM02 has 2.47 m of head to spare at the minimum flow. As flow increases, the pipe losses rise and the available pump head falls. The curves meet at **11.22 m³/h and 15.02 m of head**.

## Fill times and annual electricity budgets

| Source level | Pump | Bore | Flow (m³/h) | Head (m) | Fill time | £/year |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| Normal | 10HM02 | 50 mm | 9.40 | 17.71 | 8 h 31 min | £685 |
| Normal | 10HM02 | 65 mm | 12.09 | 13.51 | 6 h 37 min | £533 |
| Normal | 15HM02 | 50 mm | 12.73 | 24.15 | 6 h 17 min | £916 |
| Normal | 15HM02 | 65 mm | 19.13 | 18.77 | 4 h 11 min | £610 |
| Low | 10HM02 | 50 mm | 8.66 | 18.55 | 9 h 14 min | £744 |
| **Low** | **10HM02** | **65 mm** | **11.22** | **15.02** | **7 h 8 min** | **£574** |
| Low | 15HM02 | 50 mm | 11.98 | 24.54 | 6 h 41 min | £974 |
| Low | 15HM02 | 65 mm | 18.11 | 19.86 | 4 h 25 min | £644 |

Each row assumes 365 full transfers a year at the stated source level, including any time beyond the deadline. I used the catalogue maximum electrical input throughout each fill (0.90 kW for the 10HM02 and 1.63 kW for the 15HM02). The workbook uses unrounded fill times and the UK non-domestic average of 24.51p/kWh for April to June 2026.

Three combinations meet the deadline at both water levels. Of these, the 10HM02 with the 65 mm pipe has the lowest electricity budget. At low water, 0.90 kW × 7.13 h gives 6.42 kWh per fill, or **2,342 kWh and £574 a year**.

With only **seven hours** available, the 10HM02 would miss the deadline by eight minutes at low water. The 15HM02 with the 65 mm pipe would then be my choice. It meets the shorter deadline for an extra £70 a year at low water.

## What I would check on site

The layout is hypothetical. Before specifying a pump, I would check the net positive suction head (NPSH) margin using the pump elevation, lowest source level, water temperature, atmospheric pressure and suction losses. I would compare the available NPSH with the manufacturer’s requirement at the operating flow.

To compare whole-life costs, I would need the input power at duty, the site tariff and estimates for installation and maintenance. At commissioning, I would measure flow, head and electrical input to check the model.

## Using the workbook

Open **Operating points** and switch cell **C19** between *Low* and *Normal* to compare the curves. The table above the chart shows both water levels throughout.

To try the seven-hour case, change **Design duty → C9** from 8 to 7 and check the recommended pump and bore in **Energy costs → row 25**. Set C9 back to 8 to restore the original brief.

The **Pump data** sheet lists the catalogue values. The **Curve calculations** sheet shows how the model finds each intersection.

## Sources

- [Xylem Lowara e-HM technical brochure, 50 Hz, p. 31](https://amp.xylem.com/asset/71ae4a81-155e-40e2-80bc-10551176909a/191003921_J_11-2025_eHM-50Hz_EN.pdf#page=31) · Three-phase pump curves and maximum electrical input.
- [US EPA, EPANET 2.2 User Manual, Table 3.3](https://19january2021snapshot.epa.gov/sites/static/files/2020-05/documents/epanet_userss_manual_2.2.0.pdf#page=33) · Fitting loss coefficients.
- [DESNZ, Quarterly Energy Prices, September 2026, p. 7](https://assets.publishing.service.gov.uk/media/6aba2810fe72ed1e2b02f0e7/Quarterly_Energy_Prices_September_2026.pdf#page=7) · UK non-domestic average for April to June 2026, including the Climate Change Levy.
- [Hydraulic Institute, ANSI/HI 9.6.1](https://www.pumps.org/product/ansi-hi-9-6-1-rotodynamic-pumps-guideline-for-npsh-margin/) · Guidance on NPSH margin.
