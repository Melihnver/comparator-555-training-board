# Analog & Digital Logic Training PCB

A 2-layer educational hardware board designed in **KiCad** and verified in **TINA-TI** to demonstrate fundamental analog comparator, timing, and digital logic concepts for new Formula Student electrical team members.

## Circuit Overview & Calculations
* **Comparator Stage (LMV358):** Compares a potentiometer voltage divider against a fixed `3.33V` reference (`R3 = 1kΩ`, `R5 = 2kΩ` on a `5V` rail). Outputs `HIGH` at 20% pot sweep (`4.0V > 3.33V`) and `LOW` at 80% sweep (`1.0V < 3.33V`).
* **Square Wave Generator (NE555P):** Configured in astable mode (`R1 = 33kΩ`, `R2 = 1kΩ`, `C1 = 10uF`) to generate an approximate `1 Hz` clock signal with a ~50% duty cycle.
* **Logic Gating (74LS08):** Combines the comparator state and clock signal via an `AND` gate to drive the status LED (`D1`) only when the threshold condition is met.

## Hardware Design Highlights
* **2-Layer Stackup:** Dedicated bottom (`B.Cu`) continuous ground plane with minimized jumper routing.
* **Validation:** Passed Electrical Rule Check (ERC) and Design Rule Check (DRC) with zero errors.

## Schematic & PCB Layout
![3D PCB Render](images/pcb_3d_view.png)
![PCB Layout](images/pcb_2d_layout.png)

*Full schematic available in [`docs/schematic.pdf`](docs/schematic.pdf).*
