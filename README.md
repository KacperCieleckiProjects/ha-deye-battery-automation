# Home Assistant battery automation for a Deye hybrid inverter

Home Assistant automations that decide **when and how much a large home battery charges from the grid** on a Polish time-of-use tariff (G12w). They keep the house under its **contracted grid power and per-phase limits** and **learn the household's consumption** without counting EV charging.

Everything runs locally in Home Assistant. The automations control the inverter only through its time-of-use slots. They never talk to the battery directly.

> **About this repository.** The system has been in daily production use since autumn 2026, with Polish names and messages. This repository is a sanitised **English translation** of that configuration as of December 2026. The logic is unchanged, but entity IDs, variables and texts were renamed and translated. All site-specific details (hardware sizes, connection data, household information, network details and device identifiers) were removed or replaced with neutral example values. The translated files have not been run in this exact form, so review them before using them on your own system.

---

## The problem

| Constraint | Detail |
|---|---|
| Tariff | G12w: cheap 22:00-06:00 and 13:00-15:00 on workdays, all day on weekends and public holidays |
| Battery | Grid charging runs at a fixed current set on the inverter, which cannot be changed from HA, so the only control is *whether* and *up to which SOC* to charge |
| Grid connection | A contracted power limit for the total, and a per-phase limit set by the main breaker |
| Inverter | Deye three-phase hybrid, 6 time-of-use slots (`Prog1`…`Prog6`), read and written over Modbus TCP |
| Loads | Large single-phase loads and EVs charging from the inverter's LOAD output, **no separate EV meter** |
| Second controller | The vendor app (Solarman) can change the same settings at any time |

The battery should be just full enough each morning to get through the expensive part of the day. It should never trip the main breaker while charging at night. It should not sit at 100 % for long, and it must keep working after HA restarts, data dropouts and manual changes.

## Architecture

```mermaid
flowchart LR
  subgraph IN["Inputs"]
    INV["Deye inverter<br/>Sunsynk add-on via MQTT<br/>(ss_* entities)"]
    FS["Forecast.Solar"]
    WD["Workday calendar"]
    HLP["Helpers<br/>limits, targets,<br/>learned consumption"]
  end

  subgraph HA["Home Assistant"]
    TPL["Template sensors<br/>morning target, headroom"]
    NP["Night planner<br/>21:30, retries every 10 min"]
    MR["Morning reset<br/>06:05"]
    GL["Grid limit protection<br/>22:00-06:00, 2 s"]
    CR["Charge restore<br/>hysteresis"]
    PG["Phase guard<br/>24/7"]
    CL["Consumption learning<br/>06:00 / 22:00"]
    EV["EV charging detection"]
    WG["Watchdogs<br/>planner, data feed, external changes"]
  end

  SN["Script: set night slots<br/>Prog6 + Prog1"]
  SD["Script: set day slots<br/>Prog2-5"]
  OUT["Inverter TOU slots"]
  NTF["Notifications<br/>HA + phone"]

  INV --> TPL
  FS --> TPL
  HLP --> TPL
  TPL --> NP
  WD --> NP
  NP --> SN
  NP --> SD
  MR --> SN
  MR --> SD
  GL --> SN
  CR --> SN
  PG --> SN
  PG --> SD
  EV --> CL
  CL --> HLP
  SN --> OUT
  SD --> OUT
  WG --> NTF
  GL --> NTF
  PG --> NTF
```

All writes go through two scripts. The scripts check a master switch and a dry-run switch, write only the values that differ, and **wait for the inverter to confirm** the new values. If no confirmation arrives within 2 minutes, they raise an alert.

### A typical winter workday

| Time | What happens |
|---|---|
| 06:00 | Consumption learning stores the house and EV meter snapshots |
| 06:05 | Morning reset: night slots to the minimum (no grid charging), day slots to the 30 % floor, 13:00-15:00 slot to 100 % so the battery holds during the cheap midday window |
| all day | Phase guard watches each phase. EV detection watches for charging sessions |
| 21:30 | Night planner computes the target SOC for 06:00 and writes Prog6/Prog1 (Allow Grid + target, or No Grid) |
| 22:00 | Consumption learning updates the learned daily consumption (without EVs) |
| 22:00-06:00 | Grid limit protection and charge restore keep the total and per-phase load under the limits while charging |
| 23:00 | Planner watchdog checks that tonight's plan was actually written |

## Design decisions

### 1. Control the inverter's time-of-use slots only
HA writes only the mode (`Allow Grid` / `No Grid or Gen`) and the SOC floor or target of the six inverter slots. The inverter's own BMS logic keeps protecting the battery. If HA dies, the last written slots stay in effect and the system degrades safely. In a `No Grid` slot the percentage acts as a **discharge floor**, so 100 % means "battery holds". In an `Allow Grid` slot it is the **grid charge target**.

### 2. Night planner for the G12w tariff
[`scripts/battery_night_plan.yaml`](scripts/battery_night_plan.yaml) decides once per evening (retrying every 10 minutes until it succeeds):

- **Target** = minimum SOC + margin + max(morning need, learned daily consumption − usable PV forecast), capped at the maximum ([`templates/battery_morning_target.jinja`](templates/battery_morning_target.jinja)). The PV forecast is discounted, because the planner trusts only 60 % of it.
- **Winter mode:** at least 95 % before a workday. Before a weekend day or holiday the battery **holds** from 22:00, because the whole day off is on the cheap rate. Cycling the battery then would only add wear. Friday night charges to a fixed 90 % for the weekend.
- **Calibration:** once a week, the night before the first workday after days off, it charges to 100 % so the BMS can recalibrate its SOC reading.
- It uses the **Workday** integration's `check_date` action to look at *tomorrow*, so public holidays are handled. If that fails, it falls back to Mon-Fri.
- If any input is missing, it changes nothing and alerts. After a successful write it stores the date, which the watchdog checks at 23:00.

### 3. Grid limit protection: total and per-phase
Grid charging at a fixed several-kW rate on top of the house load can exceed the contracted power. A large single-phase load or an EV can overload one phase even when the total is fine. The example configuration trips at *grid limit − reserve* (15 kW) and at 5.5 kW on any phase; both are configurable. [`automations/battery_grid_limit_protection.yaml`](automations/battery_grid_limit_protection.yaml) reacts within 2 s, with a 1-minute backup trigger, in three cases:

- **A** the battery is charging and the grid total, house + charging, or any phase exceeds the limit;
- **B** charging is about to start (`Allow Grid`) and house + charging would exceed the limit;
- **C** after an earlier trip the battery is holding, but the grid or a phase is still over the limit.

When it trips, the battery holds (No Grid 100 %) and the house runs from the grid. If the house alone is over the limit, or one house phase is above 5.5 kW, it drops the floor to the minimum instead, so the **battery actively offloads the grid**. A 6-minute cooldown after any HA write prevents it from reacting to stale inverter readings.

### 4. Charge restore with real hysteresis
[`automations/battery_charge_restore.yaml`](automations/battery_charge_restore.yaml) resumes charging only when house + charging stays at or below *limit − reserve − hysteresis* (13 kW) **continuously for 3 minutes**. It also requires that inverter data is fresh, the grid has been up for 2 minutes and nothing was written from HA in the last 10 minutes. The 2 kW gap between the trip threshold and the restore threshold prevents oscillation.

### 5. Phase guard
Measurements on a Deye three-phase hybrid showed that the inverter balances phases **only while the battery is charging or discharging**. While the battery holds, each house phase draws directly from the same grid phase. [`automations/battery_phase_guard.yaml`](automations/battery_phase_guard.yaml) runs around the clock. When a grid phase stays above 5.5 kW for a minute, it lowers the active slot's floor so the battery starts supplying the house. Once the guard has been active for at least 15 minutes and the most loaded house phase is below 4.5 kW, it restores the slots according to the plan. After 22:00 that means tomorrow's plan, so a Friday evening restore does not undo the weekend hold. If the battery cannot help, it only notifies.

### 6. Learning consumption without the EVs
The planner needs a realistic daily consumption figure, but EV charging sessions would inflate it. [`automations/battery_consumption_learning.yaml`](automations/battery_consumption_learning.yaml) takes the 06:00-22:00 consumption on workdays and subtracts the estimated EV energy. It then updates an exponential moving average (80 % old, 20 % today). It rejects days outside a plausible range. In summer it skips days more than 12 kWh above the learned value, which usually means an EV the detection missed. Every skipped or failed day produces a notification with the reason.

### 7. Detecting EV charging without a meter
When EVs charge from the inverter's LOAD output, there is no dedicated EV meter. [`automations/ev_charging_detection.yaml`](automations/ev_charging_detection.yaml) looks for a **step within an EV power window (3.2-4.7 kW in the example) within one minute** that then holds for **1.5 hours**. Cooktops, ovens and heaters rarely do that. Once a session is confirmed, it stores the step as the EV power and back-fills the first 1.5 h. A template sensor and an Integral helper turn that power into EV energy. The session ends on a matching drop (±0.6 kW), when the house draws less than the EV power, or after 16 h.

### 8. Defensive plumbing
- **Master switch and dry run** ([`helpers.md`](helpers.md)): with dry run on, the scripts only report what they would write. This is how every change was tested before going live.
- **No `initial` on helpers:** an `initial` value silently reset the planner to dry run after every HA restart. The helpers were recreated without it.
- **Catch-up after restarts:** the morning reset and the weekend hold guard also run 3 minutes after HA starts.
- **HA write marker:** every `ss_` write from HA is timestamped. This drives the cooldowns and lets [`battery_external_change_alert`](automations/battery_external_change_alert.yaml) flag changes made in the vendor app.
- **Data feed watchdog** ([`sunsynk_watchdog.yaml`](automations/sunsynk_watchdog.yaml)): if house, grid and battery power are all frozen for 5 minutes, it restarts the add-on, at most every 30 minutes. If that does not help, it asks for the data logger to be power-cycled.
- **Grid outage handling** ([`battery_grid_outage.yaml`](automations/battery_grid_outage.yaml)): on an outage it turns grid charging off, and when the grid returns it restores the night plan.

## Repository layout

```
automations/   13 automations, one file each (paste into Automation editor → ⋮ → Edit in YAML)
scripts/       3 scripts: night plan, set night slots, set day slots
templates/     11 template sensors (.jinja) + table of units/classes
helpers.md     every input_* helper with range, example value and meaning
examples/      sanitised Sunsynk Multi add-on configuration
```

## Using it

1. Install the [Sunsynk/Deye add-on (multi)](https://github.com/kellerza/sunsynk) with Mosquitto, and check that the `ss_*` entities (including `ss_prog1…6_charge/capacity`) exist.
2. Add the Workday (your country) and Forecast.Solar integrations, plus the Companion app for `notify.mobile_app_phone` (rename it to your device).
3. Create the helpers from [`helpers.md`](helpers.md), then the template, Integral and Utility Meter helpers from [`templates/README.md`](templates/README.md).
4. Add the scripts, then the automations.
5. Start with **Dry run on**, watch the notifications for a few days, and only then switch to live mode.

Several values are example settings and have to be adapted to the site: the 5.5 kW / 4.5 kW phase thresholds, the slot start hours (1, 6, 9, 13, 15, 22), the 51.5 V pack voltage, the EV power window and the tariff hours.

## Known limitations

- Limit protection case A assumes a constant charging power (current × 51.5 V).
- It has not been verified whether, at a 30 % floor, the battery actually offloads an overloaded phase. The phase guard has not yet been exercised by a real overload.
- EV detection misses steps outside the configured power window, simultaneous charging sessions, and sessions shorter than 1.5 h. An HA restart during the 1.5 h check drops that session. As of December 2026 it is new and not yet validated in practice. The same applies to the weekend hold guard.
- Changes made in the vendor app are reported, not reverted. Slot modes and floors return at the next scheduled write, but slot times and other inverter settings do not.

## Glossary

| Term | Meaning |
|---|---|
| G12w | Polish two-rate tariff with cheap nights, a cheap midday window on workdays, and cheap weekends and holidays |
| SOC | Battery state of charge, % |
| TOU slot / `ProgN` | One of the six inverter time-of-use periods (start time, grid charge mode, SOC %) |
| Allow Grid | Slot mode that lets the inverter charge the battery from the grid up to the slot SOC |
| No Grid or Gen | Slot mode without grid charging. The slot SOC is the discharge floor |
| Hold | No Grid at 100 %: the battery neither discharges nor charges from the grid (PV can still charge it) |

## Author

**Kacper Cielecki**: Cybersecurity with AI student, building Home Assistant energy automations for PV owners.
[GitHub](https://github.com/KacperCieleckiProjects)

## License

[MIT](LICENSE)
