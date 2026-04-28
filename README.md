exceedance detection, source apportionment, and policy evaluation.
Detailed Data Cleaning Scenarios (15–20)
1. Datetime normalization (24:10 → next day 00:10).
2. Unit standardization (ug/m3, µg/m³ → ug/m3).
3. Whitespace trimming and casing standardization for status.
4. Coordinate parsing and range validation.
5. Negative and impossible concentration checks.
6. Duplicate merge by (Plant_ID, TS).
7. Sensor span/zero calibration application.
8. Outlier filtering using rolling median and Hampel filters.
9. Missing gap filling within allowed substitution rules.
10. Instrument downtime labeling from maintenance logs.
11. Limit of detection (LOD) handling (below LOD → half LOD).
12. Status normalization (OK/FAULT/MAINT).
13. Stack ID ↔ Plant mapping validation.
14. Unit conversion for mg/Nm3 ↔ ug/m3 when needed.
15. Ambient vs stack data source tagging.
16. Lab result digitization QC (double entry checks).
17. Standard time base conversion to IST.
18. PII removal in inspection notes.
19. Regulatory threshold joins for each pollutant.
20. Audit trail creation for corrections.
Detailed Transformation Scenarios (15–20)
1. Exceedance flags vs daily/hourly standards.
2. Pollutant AQI sub‑index computation and overall AQI.
3. Emission load (kg/day) from concentration and flow.
4. Rolling 24‑hour averages and percentiles.
5. Source contribution indicators (wind‑weighted).
6. Compliance rate per plant/month.
7. Episode detection (high pollution events).
8. Spatial interpolation grids for maps.
9. Health risk proxy index (PM2.5 exposure).
10. Diurnal and weekly seasonality profiles.
11. Meteorology joins (wind, temp, RH).
12. Emission factor application for sectors.
13. Change‑point detection for drift alarms.
14. Gap‑filled vs raw comparison metrics.
15. Regulatory reporting tables (Stack, Ambient).
16. Model features for forecasting PM2.5.
17. Hotspot ranking by persistence and intensity.
18. Control measure impact evaluation (pre/post).
19. Compliance penalty estimation.
20. Open data extract with privacy safeguards.
