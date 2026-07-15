# Preventive & Corrective Maintenance Program

## Overview
A generic maintenance framework — covering both **preventive** (scheduled)
and **corrective** (troubleshooting/repair) work — based on practices I used
during my electromechanical maintenance work at **SOREM** (Thiès, Senegal),
where rotating equipment (motors, pumps, conveyors) was maintained under a
formal system with scheduled inspections, standardized maintenance sheets
("fiches"), equipment history logs, and structured fault diagnosis when
breakdowns occurred.

This repo shows how that system worked, generalized so it can be applied to
any plant environment (e.g. food/beef processing equipment: motors, pumps,
conveyors, gearboxes, electrical panels).

## Why preventive maintenance matters
Unplanned downtime on production equipment is costly and, in environments like
meat processing, can also create food-safety and safety risks. A structured PM
program:
- Catches wear (bearings, belts, seals, alignment) before failure
- Keeps a documented history per asset for troubleshooting patterns
- Supports compliance and audit requirements
- Reduces reactive/emergency repairs over time

## What's in this repo
| File | Purpose |
|---|---|
| `PM-schedule-template.md` | Example PM schedule by equipment type & frequency |
| `maintenance-log-template.md` | Equipment history log ("fiche de suivi") used to record each intervention |
| `inspection-checklist-template.md` | Field checklist used during a PM round |
| `corrective-troubleshooting-method.md` | Structured diagnostic approach used for breakdown/corrective repairs |

## How this worked in practice (SOREM)
1. Each critical asset (motor, pump, conveyor) had an assigned PM frequency
   (weekly/monthly/quarterly) based on duty cycle and criticality.
2. A standardized inspection checklist was used during each round — visual
   inspection, lubrication check, vibration/noise, temperature, alignment,
   electrical panel condition.
3. Findings and any corrective action were logged on the equipment's
   maintenance sheet, building a running history.
4. Recurring issues on a given asset were flagged for root-cause review
   (often traced back to alignment, lubrication schedule, or electrical
   supply issues).

## Skills demonstrated
- Preventive & predictive maintenance planning
- Corrective maintenance: breakdown diagnosis and repair
- Mechanical troubleshooting (motors, pumps, conveyors, gearboxes)
- Maintenance documentation & recordkeeping
- Root-cause thinking on recurring failures
