# Does a physics-informed battery model improve microgrid dispatch?

**PE8645 · Group 1**  
Fan Xinyin · Zhou Xiaoya · Letizia d’Addato

We compare battery voltage predictions and power requests for a synthetic microgrid with 50 kWp PV, 30 kW wind and a nominal 100 kWh / 50 kW battery. A lower voltage error did not translate into a large reduction in unserved energy under the tested dispatch rule.

## Reproduce the study

1. Clone the repository. Download the [Panasonic 18650PF data, version 1](https://doi.org/10.17632/wykht8y7tg.1) and put the unopened file named `wykht8y7tg-1.zip` beside the notebooks.
2. Use Python 3.12. From the repository root on Windows, run the commands below in PowerShell. On macOS or Linux replace `py -3.12` with `python3.12` and `.venv\Scripts\python.exe` with `.venv/bin/python`.
3. In JupyterLab run each notebook from top to bottom in the order below. Use a fresh kernel for each notebook. Allow several minutes. Keep the working directory at the repository root.

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jupyterlab
```

| Order | Question | Main output under results/ |
|---|---|---|
| [01](01_Data_Audit.ipynb) | Which cell tests are available? | inventory.csv |
| [02](02_Data_Preprocessing.ipynb) | How are pulses and SOC reconstructed? | preprocessing/pulses.csv |
| [03](03_ECM_Parameter_Identification.ipynb) | Which 1RC and 2RC parameters fit each pulse? | ecm/parameters_2RC.csv |
| [04](04_Parameter_Analysis.ipynb) | Where is interpolation supported? | analysis/screening.png |
| [05](05_OCV_SOC_Characterization.ipynb) | How is quasi-OCV estimated? | ocv/ocv_25C.csv |
| [06](06_Dynamic_Simulation_and_Validation.ipynb) | How sensitive is voltage to the reference curve? | validation/udds_metrics.csv |
| [07](07_Hybrid_Voltage.ipynb) | Does a trained residual improve prediction? | models/voltage.csv |
| [08](08_Power_Limits.ipynb) | What AC power can be sustained for 15 minutes? | models/sop.csv |
| [09](09_Microgrid_Dispatch.ipynb) | How do three controllers perform in 12 baseline cases? | models/summary.csv |
| [09A](09A_Current_Assumptions.ipynb) | How much do fixed current assumptions matter? | current_audit/current_comparison.csv |
| [10](10_Model_Robustness.ipynb) | Does the model generalize to highway records? | robustness/highway.csv |
| [11](11_Microgrid_Sensitivity.ipynb) | Do outage results depend on the scenario? | sensitivity/scenarios.csv |
| [12](12_Temperature_Consistency.ipynb) | Does retraining with nominal temperature change dispatch? | temperature_check/paired_outages.csv |

Run 02 before 03 and 11 before 12 even if summary files are already present. Raw traces and the 34,560 interval rows are generated locally. Timing outputs vary by machine. Notebook outputs are cleared in the distributed source. Tables, model weights and figures are stored separately.

## Read the results

M0 tracks energy. M0_fixed adds fixed AC caps. M1 is a first-order circuit. Offset adds one LA92 correction per temperature. M2 learns a residual from SOC, current, temperature and polarization. The 2RC reference limits delivery. Adjusting its voltage baseline can reverse the ranking of power errors.

![Daily shortfall by controller and reference](results/sensitivity/shortfall.png)

Notebook 11 evaluates 120 battery trajectories under three grid conditions. The outage changes residual grid supply only. Across 48 matched outages the largest simulated reduction in unserved energy from M1 to M2 was approximately 0.044 kWh. This small difference should be interpreted cautiously given numerical and reference uncertainty.

## Scope and checks

- Confirm 121 pulses and 112 eligible fits. Notebook 11 verifies the 12 baseline cases. Notebook 12 checks all 72 original M2 outcomes.
- LA92 trains the network, US06 selects checkpoints, and UDDS and highway records evaluate it on the same cell. The two warm highway records repeat a profile.
- The common voltage comparison covers 65–85% SOC. Wider dispatch scenarios rely on interpolation across gaps and endpoint holding. The nominal temperature check does not model cell heating.
- The current caps, synthetic profiles, converter efficiency and 100S93P pack are study assumptions. Reference power is simulated. Do not use these values as hardware limits.

## Sources and implementation

P. Kollmeyer, *Panasonic 18650PF Li-ion Battery Data*, Mendeley Data, v1, 2018. [Dataset and citation](https://doi.org/10.17632/wykht8y7tg.1) · [Panasonic NCR18650PF specification](https://api.pim.na.industrial.panasonic.com/file_stream/main/fileversion/3447).

AI assistance was used to develop and review the Python notebooks and documentation. The notebooks include the numerical assumptions and checks needed to inspect the results.
