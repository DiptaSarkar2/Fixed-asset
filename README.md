# Fixed Asset Depreciation Report

## Overview
This repository contains the Power BI semantic model for the Fixed Asset Depreciation WIP_Markup report exported in TMDL (Tabular Model Definition Language) format.

## Recent Changes (May 7, 2026)
### Fixed Issues
1. **Interest Rate Measure** - Now correctly calculates totals using ISBLANK() detection and SUMX iteration
2. **CAPEX Measure** - Updated to properly sum values across fiscal years in total row

### DAX Updates
- Interest Rate now uses `ISBLANK(SelectedFY)` to detect total context
- Proper fiscal year iteration with `SUMX(VALUES(...))` for accurate aggregation
- Rate lookups (SOFR/TIBOR) now correctly apply MIN() function within proper context

## Model Details
- **Compatibility Level**: 1600 (Power BI)
- **Language**: English (US)
- **Key Tables**: Consolidated, Plus Markup, SOFR/TIBOR Rate tables
- **Measures**: Interest Rate, CAPEX, Cons Ending Balance, SOFR/TIBOR Rate Per Year
