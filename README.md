# PE8645 | Group 1
Does a physics-informed battery model improve microgrid dispatch?

Presentation 5 January 2027 · Report and code 12 January 2027

## First run
1. Download P. Kollmeyer, [Panasonic 18650PF Li-ion Battery Data, v1](https://doi.org/10.17632/wykht8y7tg.1). Keep the original wykht8y7tg-1.zip outside Git.
2. Upload 01_Data_Audit.ipynb to Google Colab. Run all cells and choose the original data ZIP when prompted. Alternatively place the ZIP beside the notebook locally and run in Jupyter with NumPy, SciPy and Matplotlib installed.
3. Check for 92 indexed MAT files, 85,260 cold and 102,800 warm HPPC samples. Compare results/pulse.png and results/inventory.csv with the included outputs. Only the two HPPC files are loaded for signal checks.

![First discharge event](results/pulse.png)

## Next experiments
- Battery lead: identify pulse and rest periods, check capacity and initial SOC assumptions, then fit 1RC and independent 2RC models.
- ML lead: map overlapping drive cycles before partitioning. Keep LA92_NN and its component records out of different splits. Fit preprocessing only on training data.
- Dispatch lead: verify a 100 kWh ideal battery starting at 50% reaches 45% after delivering 20 kW for 15 minutes with no losses. Use positive discharge and seconds inside the cell model.

No fitted parameters or dispatch results yet. AI assisted with the initial notebook. Each author should verify their own results before submission.
