# Heat Pump Payback Index (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24752498.svg)](https://doi.org/10.5281/zenodo.24752498)

How many years it takes an air-source heat pump to pay for itself, by U.S. state and by 50 large metro areas.

Interactive map and full write-up: https://hvacbaseline.com/research/heat-pump-payback-index/
Method: https://hvacbaseline.com/methodology/

## Headline findings

- Median payback across states: 12.9 years (when the existing furnace is due for replacement anyway, using the state's most common heating fuel).
- 8 states pay back in under 10 years. Fastest: North Dakota 6.5, West Virginia 6.9, Maryland 7.3.
- In 25 states the most common heating fuel is natural gas and a heat pump does not pay back on energy savings alone at current prices.
- If the furnace and the central AC both need replacing, the median payback falls to 4.0 years.

## File

`data/heat-pump-payback-index-2026.csv` — 101 rows (51 states incl. DC + 50 metros).

| column | meaning |
|---|---|
| type | `state` or `metro` |
| code_or_cbsa | state code or CBSA code |
| name, state | display name and state |
| rank | rank by headline payback (1 = fastest) |
| headline_payback_years | payback for the most common heating fuel, replacing at end of life of the old system; empty = does not pay back; 30 = capped at 30+ years |
| main_heating_fuel | most common heating fuel (Census ACS) |
| annual_savings_usd | yearly energy cost difference vs. the main fuel (negative = heat pump costs more) |
| hdd | heating degree days, base 65 F |
| heat_pump_typical_usd | typical installed cost of a central heat pump |
| full_replacement_payback_years | payback when furnace and AC are replaced together |
| high_efficiency_payback_years | payback for a high-efficiency unit (higher COP, 15% price premium) |
| gas_payback, oil_payback, propane_payback, electricity_payback | payback by current heating fuel |

## Sources

- Heating fuel shares: U.S. Census Bureau, ACS 1-year 2024, table B25040.
- Heating degree days: NOAA NCEI U.S. Climate Normals 1991-2020, population-weighted by county.
- Electricity and natural gas residential prices: EIA, 2024 annual.
- Heating oil and propane prices: EIA weekly retail prices, October 2025 - March 2026 heating season.
- Installed costs: HVAC Baseline cost model (equipment list prices + BLS OEWS May 2025 labor wages).

## Assumptions and limits

- One typical single-family home (heat loss 450 BTU/hr per F); real homes vary widely.
- Seasonal heat pump COP from 3.2 (mild climates) to 1.9 (cold climates).
- Federal, state and utility incentives are not included.
- Figures are estimates for comparison between places, not a quote for a specific home.

## License

CC BY 4.0. You may reuse the data with attribution:
"HVAC Baseline, Heat Pump Payback Index 2026, https://hvacbaseline.com/research/heat-pump-payback-index/, doi:10.5281/zenodo.24752498"

Contact: research@hvacbaseline.com
