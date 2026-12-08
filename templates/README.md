# Template sensors

In production these sensors were created in the UI (**Settings → Devices & services → Helpers → Create helper → Template**). Each `.jinja` file holds the state template. Paste it into the helper's *State template* field and set the unit and classes from the table below.

| File | Entity | Unit | Device class | State class | Purpose |
|---|---|---|---|---|---|
| `cheap_tariff_g12w.jinja` | `binary_sensor.cheap_tariff_g12w` | – | – | – | G12w cheap-rate window (22-06, 13-15 on workdays, all day on days off) |
| `allowed_charge_power.jinja` | `sensor.allowed_charge_power` | kW | power | measurement | Charging headroom under the grid limit right now |
| `pv_forecast_tomorrow_usable.jinja` | `sensor.pv_forecast_tomorrow_usable` | kWh | energy | – | Tomorrow's forecast discounted by a trust factor |
| `battery_morning_target.jinja` | `sensor.battery_morning_target` | % | – | – | SOC needed at 06:00 (input to the night planner) |
| `soc_gap_to_target.jinja` | `sensor.soc_gap_to_target` | % | – | – | Target minus current SOC |
| `energy_to_charge.jinja` | `sensor.energy_to_charge` | kWh | – | – | Gap converted to energy |
| `grid_charge_time.jinja` | `sensor.grid_charge_time` | h | – | – | Time needed at the fixed grid charge current |
| `pv_total_power.jinja` | `sensor.pv_total_power` | W | power | measurement | PV strings + PV on the AUX/GEN port, if any |
| `pv_total_today.jinja` | `sensor.pv_total_today` | kWh | energy | total_increasing | Daily PV from both sources |
| `ev_power_estimate.jinja` | `sensor.ev_power_estimate` | W | power | measurement | Detected EV charging power (source for the EV Integral helper) |
| `forecast_accuracy.jinja` | `sensor.forecast_accuracy` | % | – | – | Actual PV vs forecast, today |

## Related non-template helpers

| Helper type | Entity | Source | Settings |
|---|---|---|---|
| Integral | `sensor.aux_pv_energy` | `sensor.ss_aux_power` | trapezoidal, 2 decimals, max sub-interval 1 min |
| Utility Meter | `sensor.aux_pv_daily` | `sensor.aux_pv_energy` | daily cycle, periodically resetting |
| Integral | `sensor.ev_energy` | `sensor.ev_power_estimate` | left Riemann, 2 decimals, prefix k, unit h, max sub-interval 1 min |
