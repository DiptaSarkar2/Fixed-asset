# Changelog

## [2026-05-07]
### Fixed
- **Interest Rate Measure**: Fixed total row showing 0 by implementing proper blank detection
  - Changed from `HASONEVALUE()` to `ISBLANK(SelectedFY)`
  - Implemented `SUMX(VALUES(...))` loop for fiscal year iteration
  - Properly scoped rate lookups (SOFR/TIBOR) with `CALCULATE()` context
  
- **CAPEX Measure**: Updated to correctly aggregate across all fiscal years in total column

## [2026-03-09]
### Initial
- Model created with Fixed Asset Depreciation calculations
