# Helpers

Create all helpers in the UI: **Settings → Devices & services → Helpers → Create helper**. Number helpers use display mode *Input field*.

**Do not set an `initial` value.** With `initial`, every HA restart resets the helper. In production this silently switched the planner back to dry run after restarts until the helpers were recreated without it.

"Example" values are generic starting points; *site* means "use your own installation's value". Values marked *set by automation* are written by the system itself.

## Battery and planner

| Name | Entity | Range / step | Example | Meaning |
|---|---|---|---|---|
| Battery capacity | `input_number.battery_capacity` | 10-200 / 0.1 kWh | *site* | Usable battery capacity |
| Battery minimum | `input_number.battery_minimum` | 5-100 / 1 % | 30 | Lowest SOC the day slots allow |
| Battery margin | `input_number.battery_margin` | 0-30 / 1 % | 10 | Safety margin added to the morning target |
| Battery maximum | `input_number.battery_maximum` | 50-100 / 1 % | 100 | Cap for the planner target |
| Winter minimum target | `input_number.winter_min_target` | 30-100 / 1 % | 95 | Minimum night charge target in winter mode |
| Charge target (plan) | `input_number.charge_target_plan` | 0-100 / 1 % | *set by planner* | Target chosen for tonight |
| Max charge power | `input_number.max_charge_power` | 1-10 / 0.5 kW | 5 | Used to estimate charging time |
| Grid charge current | `input_number.grid_charge_current` | 10-240 / 1 A | *site* | Must match the inverter's battery setting (Grid charge A) |
| PV forecast share | `input_number.pv_forecast_share` | 30-100 / 5 % | 60 | How much of the forecast the planner trusts |
| Daily consumption | `input_number.daily_consumption` | 5-100 / 1 kWh | *learned* (start with your average) | 06:00-22:00 consumption without EVs, EMA |
| Morning consumption | `input_number.morning_consumption` | 0-60 / 0.5 kWh | *site* | Lower bound for the morning need |
| Load meter at 6 | `input_number.load_meter_at_6` | 0-100 / 0.1 kWh | *set by automation* | Inverter daily load meter snapshot at 06:00 |

## Grid limit

| Name | Entity | Range / step | Example | Meaning |
|---|---|---|---|---|
| Grid limit | `input_number.grid_limit` | 5-30 / 0.5 kW | *site* | Contracted power |
| Grid limit reserve | `input_number.grid_limit_reserve` | 0-5 / 0.5 kW | 1 | Protection trips at limit − reserve |
| Grid limit hysteresis | `input_number.grid_limit_hysteresis` | 0-5 / 0.5 kW | 2 | Charging resumes at limit − reserve − hysteresis |

## EV detection

| Name | Entity | Range / step | Example | Meaning |
|---|---|---|---|---|
| EV power | `input_number.ev_power` | 0-12000 / 1 W | *set by automation* | Detected EV charging power, 0 = no EV |
| EV meter at 6 | `input_number.ev_meter_at_6` | 0-100000 / 0.01 kWh | *set by automation* | `sensor.ev_energy` snapshot at 06:00 (lowered when a session is confirmed late) |

## Switches and state

| Name | Entity | Type | Meaning |
|---|---|---|---|
| Battery automation enabled | `input_boolean.battery_automation_enabled` | Toggle | Master switch: scripts write to the inverter only when on |
| Dry run | `input_boolean.dry_run` | Toggle | When on, scripts only send a notification of what they would write |
| Winter mode | `input_boolean.winter_mode` | Toggle | Enables winter strategy (minimum target, weekend hold) |
| Charge plan active | `input_boolean.charge_plan_active` | Toggle, *set by planner* | Tonight's plan includes grid charging (enables limit protection) |
| Phase guard active | `input_boolean.phase_guard_active` | Toggle, *set by automation* | Phase guard has lowered a slot floor |
| Night plan date | `input_datetime.night_plan_date` | Date, *set by planner* | Date of the last successful night plan |
| Last inverter write from HA | `input_datetime.last_inverter_write_from_ha` | Date and time, *set by automation* | Timestamp of the last `ss_` write from HA (cooldowns, external-change filter) |

## Integrations used

- **Sunsynk/Deye Inverter add-on (multi)** by kellerza, via MQTT (Mosquitto broker): all `ss_*` entities. See [`examples/sunsynk-multi-addon.example.yaml`](examples/sunsynk-multi-addon.example.yaml).
- **Workday** (your country, Mon-Fri, excludes weekends and holidays): `binary_sensor.workday_sensor` and the `workday.check_date` action.
- **Forecast.Solar**: `sensor.energy_production_today`, `sensor.energy_production_tomorrow`.
- **Home Assistant Companion app**: `notify.mobile_app_phone` (rename to your device).
