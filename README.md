# Semiconductor Manufacturing Portfolio

## Project 1: Wafer Sort, Yield Analysis and Process Monitoring

### Project Overview

This independent learning project demonstrates basic semiconductor manufacturing data analysis using a simulated wafer-sort dataset.

The project uses Python to analyse die-level electrical test results, calculate wafer yield, visualise PASS/FAIL distributions and monitor process measurements using introductory Statistical Process Control (SPC) charts.

**Important:** This project uses simulated data. It does not represent real wafer measurements or hands-on operation of a wafer prober, semiconductor fabrication equipment or reliability testing chambers.

### Objectives

1. Understand wafer sort / Circuit Probe (CP) data.
2. Perform die-level PASS/FAIL classification.
3. Calculate wafer yield and failure statistics.
4. Visualise die-level results using a wafer map.
5. Monitor film thickness and leakage current using introductory control charts.
6. Understand the distinction between specification limits and statistical control limits.

### Technologies Used

- Python 3
- NumPy
- pandas
- Matplotlib
- Jupyter Notebook

### Project Analysis

**1. Wafer Sort and Yield Analysis**
- Analyse simulated electrical test results.
- Classify dies according to defined acceptance criteria.
- Calculate PASS/FAIL counts and wafer yield.

**2. Wafer Map Visualisation**
- Display the spatial distribution of passing and failing dies.
- Identify the locations of failing dies.

**3. Statistical Process Control**
- Analyse film thickness measurements.
- Analyse leakage current measurements.
- Calculate preliminary statistical control limits.
- Visualise measurements against the calculated limits.

### Key Results

The current dataset contains:

- Total dies tested: 149
- Passing dies: 142
- Failing dies: 7
- Calculated wafer yield: 95.30%

*Results are based on the current simulated dataset and may change when the random seed or acceptance criteria are modified.*

### Requirements

Python 3.10 or later is recommended.

Install the required libraries:

```bash
python -m pip install numpy pandas matplotlib
```

### How to Run

Run the Jupyter Notebook or execute the Python script from the project directory:

```bash
python src/wafer_yield_analysis.py
```

### Expected Outputs

The analysis generates:

- `wafer_test_results.csv` – simulated die-level test data.
- `wafer_map.png` – wafer-level PASS/FAIL visualisation.
- `process_control_chart.png` – process monitoring visualisation.
- `yield_summary.txt` – summary of wafer yield results.

### Suggested Learning Activities

1. Review the Python source code.
2. Run the analysis using the original dataset.
3. Understand each column in the CSV file.
4. Change the random seed and compare the results.
5. Modify the electrical and physical acceptance limits.
6. Observe how changes affect wafer yield.
7. Prepare a one-page technical report.

### Important Semiconductor Terminology

- **CP / Wafer Sort:** Electrical testing of individual dies while they are still on the wafer.
- **Yield:** The proportion of tested dies that meet the defined acceptance criteria.
- **Control Limits:** Statistically calculated boundaries used to monitor process behaviour.
- **Specification Limits:** Engineering or customer-defined acceptance boundaries.
- **SPC:** Statistical Process Control, a methodology for monitoring and controlling process variation.

### Project Scope and Limitations

This is an introductory simulation project intended to demonstrate foundational knowledge of semiconductor test data analysis and process monitoring.

The control charts are educational examples. Industrial SPC implementation requires appropriate sampling strategies, process-sequence information, stability assessment and suitable control-chart methods.

No physical wafer probing, semiconductor production or reliability chamber testing was performed.