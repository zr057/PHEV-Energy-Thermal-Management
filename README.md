# PHEV Energy and Thermal Management

## [View the complete project on my research portfolio](https://zr057.github.io/projects/phev-energy-thermal.html)

**Independent course design · Python simulation · July 2026**

I developed an end-to-end Python simulation for coordinated energy and battery thermal management of a plug-in hybrid electric vehicle under the CLTC-P driving cycle. The project connects vehicle-demand modeling, component efficiency, battery SOC, heat generation, cooling demand, online energy management, parameter studies, and an offline dynamic-programming benchmark.

## Quick start

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python strategy_comparison.py
```

Run the offline benchmark separately with:

```bash
python dp_thermal_ecms_evaluation.py
```

## Engineering question

How should engine and battery power be allocated when energy consumption, terminal SOC, battery temperature, and cooling demand all matter? The project treats these quantities as a coupled control problem rather than judging a strategy by direct fuel use alone.

## My work

- Built a longitudinal vehicle model from speed, acceleration, rolling resistance, aerodynamic drag, and road gradient.
- Modeled engine fuel consumption, motor/generator efficiency, battery current and SOC, first-order thermal dynamics, ambient heat transfer, and active cooling.
- Implemented CD-CS, ECMS, Thermal ECMS, and dynamic programming.
- Studied the ECMS equivalence factor, SOC-feedback coefficient, temperature-penalty weight, ambient temperature, initial SOC, and cooling power.
- Created a unified evaluation pipeline covering fuel, electrical energy, cooling energy, comprehensive fuel, terminal SOC, peak temperature, and temperature-limit violations.
- Used dynamic programming as an offline global reference to quantify the value of full-cycle preview.

## Model and control structure

| Layer | Main elements |
| --- | --- |
| Vehicle demand | CLTC-P speed trace, road load, acceleration, and wheel power |
| Powertrain | Engine-generator set, DC bus, traction motor, and regenerative braking |
| Battery state | Current, SOC, internal loss, and operating constraints |
| Thermal state | Heat generation, ambient exchange, active cooling, and battery temperature |
| Control | CD-CS, ECMS, Thermal ECMS, and dynamic programming |

## Control methods

| Method | Implementation and purpose |
| --- | --- |
| CD-CS | Switches between charge-depleting and charge-sustaining operation according to SOC thresholds |
| ECMS | Converts electrical energy into equivalent fuel and minimizes instantaneous equivalent consumption with SOC feedback |
| Thermal ECMS | Adds a temperature-dependent battery-power penalty and cooling demand to the ECMS objective |
| Dynamic programming | Uses SOC and battery temperature as states and engine power as the control input to obtain an offline global benchmark |

## Reported online-strategy comparison

The course report compares the three online strategies on the same reported **12.04 km** simulated segment at **35 °C**, with an initial SOC of **0.60**, ECMS equivalence factor `s = 1.6`, and Thermal ECMS penalty weight `w_T = 5.0`.

| Strategy | Fuel (L/100 km) | Electrical energy (kWh/100 km) | Comprehensive fuel (L/100 km) | Final SOC | Peak battery temperature |
| --- | ---: | ---: | ---: | ---: | ---: |
| CD-CS | 0.00 | 14.09 | 7.05 | 0.569 | 35.3 °C |
| ECMS | 43.56 | -42.48 | 22.32 | 0.694 | 36.5 °C |
| Thermal ECMS | 16.72 | -5.26 | 14.09 | 0.612 | 35.0 °C |

The report defines comprehensive fuel as direct fuel plus electrical and cooling energy converted with a factor of `0.5`. Under the selected parameters, Thermal ECMS reduced large battery-current operation, limited peak temperature, and ended closest to the initial SOC among the online cases. The result should therefore be read as a balance among energy, SOC, and thermal behavior.

![Comparison of CD-CS, ECMS, and Thermal ECMS](strategy_comparison.png)

## Dynamic-programming benchmark

| Strategy | Comprehensive fuel | Interpretation |
| --- | ---: | --- |
| Thermal ECMS | 13.98 L/100 km | Causal online strategy |
| Dynamic programming | **7.05 L/100 km** | Offline global reference |

The dedicated DP evaluation reports an approximately **49.6%** reduction relative to its accompanying Thermal ECMS run. This benchmark is reported separately from the online-strategy table above: the two Thermal ECMS values come from different evaluation outputs and should not be read as the same run. The result quantifies the value of full-cycle preview; it does not imply that the offline solution can be directly deployed in real time.

## Repository structure

| File | Description |
| --- | --- |
| `cdcs_25c.py` | CD-CS simulation at an ambient temperature of 25 °C |
| `cdcs_35c.py` | CD-CS simulation at an ambient temperature of 35 °C |
| `ecms_dual_soc.py` | ECMS evaluation with different initial SOC values |
| `aecms_parameter_optimization.py` | Adaptive ECMS parameter sweep and optimization |
| `strategy_comparison.py` | Unified comparison of CD-CS, ECMS, and Thermal ECMS |
| `dp_thermal_ecms_evaluation.py` | Dynamic-programming benchmark and Thermal ECMS evaluation |
| `requirements.txt` | Python dependencies |

## Technical stack

Python, NumPy, pandas, SciPy, and Matplotlib.

## Scope and next steps

- Component maps and thermal parameters are simplified and should be calibrated with measured vehicle data.
- Additional driving cycles, temperatures, and matched terminal-SOC comparisons would strengthen generalization.
- Hardware-in-the-loop testing would be the next step toward evaluating real-time feasibility.
- The repository does not claim that the offline dynamic-programming solution is directly deployable.

## Author

Rong Zhang · Intelligent Vehicle Engineering · July 2026 · [Research portfolio](https://zr057.github.io)
