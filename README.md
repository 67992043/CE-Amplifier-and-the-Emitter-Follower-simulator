# CE-Amplifier-and-the-Emitter-Follower-simulator
# Cascading the CE Amplifier and the Emitter Follower — Interactive Lab Simulator

A self-contained, browser-based electronic circuit simulator built for the **"Cascading the CE Amplifier and the Emitter Follower"** laboratory experiment (Figure 4). It models a two-stage NPN (`2SC1815`) amplifier, visualizes real-time waveforms on a dual-channel oscilloscope, and automatically populates **Table 4** with CSV export support.

## Features

- **Accurate Figure 4 Topology:** Recreates the exact two-stage circuit—a voltage-divider-biased Common Emitter (CE) stage directly coupled to an Emitter Follower buffer stage, with the input attenuator ($22\text{ k}\Omega$ / $100\ \Omega$), coupling/bypass capacitors ($C_1$, $C_E$, $C_o$), and fixed $1\text{ k}\Omega$ emitter resistor on $Q_2$.
- **Physics-Based Simulation Engine:**
  - Computes the DC operating point (Q-point) and transient AC response.
  - Models `2SC1815` transistors with adjustable $\beta$ ($h_{FE}$, default `200`), current-dependent $\beta$ roll-off, Early voltage, and realistic asymmetric clipping.
  - Accounts for capacitor reactance at the selected frequency.
- **Interactive SVG Schematic:** Displays live node voltages, dynamic component labels, electrolytic polarity markings, and visual warning highlights.
- **Dual-Channel Oscilloscope:** HTML5 Canvas display showing $V_i$ and $V_{out}$, voltage amplitude, phase difference, distortion/clipping diagnostics, and Pause / Resume / Reset controls.
- **Student ID Input Calculation:** Automatically calculates the AC source voltage using the lab formula:
  $$V_s = 0.90 + \frac{\text{Last 2 digits of Student ID}}{100}\text{ V}_{pp}$$
- **Load Resistance Testing:** Quick presets for $R_L = 100\ \Omega$, $1\text{ k}\Omega$, $10\text{ k}\Omega$, and a separate heavy-load test at **$10\ \Omega$** to observe output voltage drop, clipping, and emitter follower limitations.
- **Automatic Table 4 & CSV Export:**
  - Automatically populates $V_s$, $V_i$, $V_{out}$, output power $P = \frac{V_{out}^2}{8 \times R_L}$ (in $\mu\text{W}$), and voltage gain $A_v = \frac{V_{out}}{V_i}$.
  - Includes editable cells for **"Av without emitter follower"** (for comparing with previous lab results) and a toggle to enter/distinguish manual experimental measurements.
  - One-click **CSV export** for your lab report.
- **Save & Restore Configurations:** Unlock and adjust individual component values, save/restore snapshots via `localStorage`, or reset to the original Figure 4 defaults at any time.

## Default Circuit Values (Figure 4)

| Component | Value | Status |
| --- | --- | --- |
| Supply Voltage ($V_{CC}$) | $6\text{ V}$ | Fixed default (unlockable) |
| Input Attenuator | $22\text{ k}\Omega$, $100\ \Omega$ | Fixed default (unlockable) |
| $C_1$ (Input Coupling) | $10\ \mu\text{F}$ | Fixed default (unlockable) |
| $R_1$ / $R_2$ (CE Bias) | $47\text{ k}\Omega$ / $22\text{ k}\Omega$ | Fixed default (unlockable) |
| $R_C$ / $R_E$ | $2.2\text{ k}\Omega$ / $1\text{ k}\Omega$ | Fixed default (unlockable) |
| $C_E$ (Emitter Bypass) | $470\ \mu\text{F}$ | Fixed default (unlockable) |
| $Q_1, Q_2$ | `2SC1815` ($\beta \approx 200$) | Adjustable model/parameters |
| $Q_2$ Emitter Resistor | $1\text{ k}\Omega$ | Fixed default (unlockable) |
| $C_o$ (Output Coupling) | $470\ \mu\text{F}$ | Fixed default (unlockable) |
| External Load ($R_L$) | $100\ \Omega$, $1\text{ k}\Omega$, $10\text{ k}\Omega$, $10\ \Omega$ | Adjustable / Presets |
| Input Frequency ($f$) | $1\text{ kHz}$ *(assumed default)* | Adjustable |

## How to Run

No installation, build tools, or external dependencies are required.

1. Download or clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)67992043/CE-Amplifier-and-the-Emitter-Follower-simulator.git
