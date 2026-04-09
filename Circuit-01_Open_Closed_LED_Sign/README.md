# Circuit 01: Open / Closed LED Sign

## Description

This is a practical circuit designed to display "Open" or "Closed" signs using LEDs. The circuit is powered by a 9V supply and uses a single switch to toggle between the two states. The main goal of this project is to learn how to correctly calculate resistor values and power dissipation to safely drive multiple LEDs.

## Bill of Materials (BOM)

- 9V Power Supply / Battery
- 1x SPDT Switch (Single Pole Double Throw)
- Multiple LEDs (e.g., Green for "Open", Red for "Closed")
- Current Limiting Resistors (Values depend on calculations)

## Design Steps & Summary

1. **Power & Load Definition:** The circuit operates on a 9V power source. The LEDs are grouped to form the required words or indicators.
2. **Current Calculation:** We determined the required current for each LED branch to ensure they light up brightly without burning out.
3. **Resistor Selection (Ohm's Law):** We calculated the exact resistance needed using Ohm's Law ($R = \frac{V}{I}$).
4. **Power Dissipation ($P = I^2 \times R$):** A critical step was calculating the power (in Watts) that each resistor will dissipate. This ensures we select a resistor with the correct power rating (e.g., 0.5W or 1W) so it does not overheat or get damaged.
5. **Switching Mechanism:** An SPDT switch is used to easily route the current to either the "Open" LED group or the "Closed" LED group.

## Schematic Diagram

> [!NOTE]
> Insert the schematic image here (e.g., `![Schematic](./Documentation/schematic.png)`)
