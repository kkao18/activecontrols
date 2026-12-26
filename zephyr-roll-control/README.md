# Zephyr Roll Control

**Status: design in progress (December 2026).** Everything here is modeled in CAD. Nothing in this folder has been printed, strength tested or flown yet.

A 3D-printed middle section with three servo-driven fins, designed to control the roll of a 4-inch Zephyr high-power rocket kit. It is a step toward steering the rocket in pitch and yaw with fins further forward.

![Middle section with control fins](images/middle_section.png)

## How it works
- **Middle section:** one 264 mm printed piece that joins the forward and aft body tubes. It is held with screws instead of epoxy, so it can come apart for access.
- **Control fins:** three 80 x 50 mm fins, staggered between the kit's three main fins, turning up to 10° each way. One small screw holds each fin to its shaft, so fins can be swapped without opening the rocket.
- **Fin drive:** each servo sits beside its fin shaft and turns it through a short pushrod and lever. Two bearings support each 6 mm shaft, so the servo doesn't carry the side load from the air.
- **Electronics holder:** a snap-in frame inside the aft end for the flight computer, battery and ejection switching boards.
- **Piston ejection bulkheads:** the [earlier parachute ejection design](../README.md#media), resized for the Zephyr's wider tube. The earlier version was ground tested. This size has not been.

| Fin drive | Electronics holder | Lower ejection bulkhead |
|---|---|---|
| ![Fin drive](images/fin_drive.png) | ![Electronics holder](images/electronics_holder.png) | ![Lower bulkhead](images/lower_bulkhead.png) |

## Why the fins are this size
Control fins ahead of the main fins leave swirling air behind them. That air pushes the main fins the opposite way, which cancels some of the roll and can even reverse it.

A simplified model at 200 m/s and 10° of fin angle gave:

| Fin (span x chord) | Roll torque left after the main fins push back |
|---|---|
| 50 x 50 mm | about 9% |
| **80 x 50 mm (chosen)** | about 36% |
| 100 x 50 mm (option) | about 49% |

The shafts, bearings and mounts are sized for the 100 mm fin in case more roll authority is needed. The model ignores stall and the slower air near the body, so the result still needs CFD or a wind tunnel test.

## Simulation
[`simulation/zephyr_control_fins.ork`](simulation/zephyr_control_fins.ork) opens in OpenRocket 24.12. With an I357T motor and no nose weight, it predicts about 0.72 calibers of stability and a peak of about 500 m. About 200 g of nose weight is planned to bring stability above 1 caliber. Many part masses are still estimates.

OpenRocket does not model the control fins' wake on the main fins, so it overstates roll by roughly five times.

## Printed parts
| File | Quantity |
|---|---|
| [middle_section.stl](cad/middle_section.stl) | 1 |
| [electronics_holder.stl](cad/electronics_holder.stl) | 1 |
| [fin_drive_frame.stl](cad/fin_drive_frame.stl) | 1 |
| [control_fin_80mm.stl](cad/control_fin_80mm.stl) | 3 |
| [control_fin_100mm.stl](cad/control_fin_100mm.stl) | optional, replaces the 80 mm fins |
| [fin_lever.stl](cad/fin_lever.stl) (hole spacing may change to match the servo arm) | 3 |
| [zephyr_lower_bulkhead.stl](cad/zephyr_lower_bulkhead.stl) | 1 |
| [zephyr_upper_bulkhead.stl](cad/zephyr_upper_bulkhead.stl) | 1 |
| [charge_cap.stl](cad/charge_cap.stl) | 2 |

## Next steps
- [ ] Test print the fin drive frame, one fin and one lever to check fit
- [ ] Measure servo current and bench test the fin drive
- [ ] Check the strength of the printed coupler ends
- [ ] Check roll reversal with CFD or a wind tunnel
- [ ] Ground test the resized ejection system
- [ ] Fly, once the university approves testing

*CAD and sizing calculations were done with help from Claude, an AI assistant.*
