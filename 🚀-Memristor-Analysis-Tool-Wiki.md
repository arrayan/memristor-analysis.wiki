Welcome to the documentation for the **Memristor Analysis Tool**. This application is designed to transform raw experimental data from Excel files into high-quality, interactive visualizations for both individual device characterization and large-scale stack analysis.

---

## 1. Getting Started

### Installation
The tool is distributed as a **Portable Folder**. 
1. Download the `MemristorAnalysisTool.zip`.
2. Extract the folder to a location on your local drive (e.g., `Desktop` or `Documents`).
3. Double-click **`MemristorAnalysisTool.exe`** to launch the app.

> **Note:** The application stores its database and temporary files in your user profile: 
> `C:\Users\<Name>\AppData\Local\MemristorAnalysisTool`

---

## 2. Data Preparation (Crucial)

 To ensure the tool correctly processes your data, your Excel files must follow a specific structure depending on
  the analysis mode.

  ### Directory Structure

  **Device Level** — Place all `.xlsx` files in a single flat folder:

  MyData/
  ├── 01 electroforming.xlsx
  ├── 02 endurance set.xlsx
  └── 03 endurance reset.xlsx

  **Stack Level** — Organize files in a nested `Stack / Device / File` hierarchy:

  MyData/
  ├── SC20251208#4a/              ← Stack ID (folder name used as-is)
  │   ├── F11/                    ← Device (row=F, col=11)
  │   │   ├── 01 electroforming.xlsx
  │   │   ├── 02 endurance set.xlsx
  │   │   └── 03 endurance reset.xlsx
  │   └── G05/
  │       └── ...
  └── h25096_b1/
      └── ...

  - **Device folder names** must be letters followed by digits (e.g. `F11`, `G05`).
  - The tool derives the **Device ID** as `StackID_DeviceFolder` (e.g. `SC20251208#4a_F11`).

  ### Filename Convention

  Files must follow the pattern: `<2-digit number> <measurement type>.xlsx`

  Examples: `01 electroforming.xlsx`, `02 endurance set.xlsx`, `03 reset.xlsx`

  Recognized measurement types: `leakage`, `electroforming`, `reset`, `set`, `endurance reset`, `endurance set`,
  `endurance ratio`.

  ### Internal Excel Structure

  - Each cycle must be on its own sheet named **Run1**, **Run2**, **Run3**, etc. The cycle number is derived from
  the sheet name.
  - Any sheet that does **not** start with `Run` is imported as a metadata table.
  - Required columns for full analysis: **AV** (Voltage), **AI** (Current), **NORM_COND** (Conductance).
  - Column names are automatically cleaned: `#` characters are removed and spaces are replaced with underscores.
  - `NORM_COND` values containing `#REF` errors or comma decimals are automatically corrected.

  ### Good to Know

  - Temporary Excel lock files (`~$*.xlsx`) are automatically ignored.
  - Files are processed in parallel using all available CPU cores.

---

## 3. How to Use the App

### Reusing old analysis
When starting the app checks its temp folder for existing (old) analysis.
If data for device or stack analysis (or both) is found, you are given the option to continue with the existing data.
If you choose to import new data instead, the existing data will be overwritten.

### Importing Data
You can trigger an import via the **File Menu** or using Keyboard Shortcuts:
*   **Device Level (`Ctrl + O`):** Used for analysing single devices with in depth metrics.
*   **Stack Level (`Ctrl + Shift + O`):** Used for comparing multiple devices across a stack.

### The Import Process
1. Select the **Folder** containing your Excel files.
2. **Phase 1:** The tool converts raw Excel data into the database.
3. **Phase 2:** The tool generates the plots.
4. Once finished, the UI will automatically switch from the "Start" screen to the analysis results.

---

## 4. Navigating Analysis Results

The tool uses a **Nested Tab System** that automatically switches between **Device** and **Stack** views depending on the data imported.

#### **Device Level**
*   **Endurance Performance:** Parameter trends over cycle numbers.
*   **Boxplots & CDF:** Statistical distribution and variability per file.
*   **Characteristic Plots:** Individual I-V and G-V sweeps.
*   **Device Correlation:** Relationships between parameters (e.g., $V_{set}$ vs $I_{reset}$).

#### **Stack Level**
*   **Stack Boxplots & CDF:** Aggregated device-to-device comparisons across the wafer.
*   **Stack Correlation:** Fleet-wide scatter and heatmap matrix analysis.
*   **Aggregated Char. Plots:** Overlayed I-V curves for the entire stack.

---

### 💡 Tips for Interaction

*   **Sub-Tabs:** Click the inner tab bar to switch parameters (e.g., move from $V_{set}$ to $R_{LRS}$) within the same analysis view.
*   **Legend Toggling:** Click a filename in the legend to hide/show **all** of its cycles at once.
*   **Auto-Scaling:** maximize the window to resize plots; they stretch to fill 100% of the screen.
*   **Scaling Logic:** 
    *   **Log:** Current ($I$) and Resistance ($R$) use clean, major-magnitude grids.
    *   **Linear:** Voltages ($V$) and Conductance use standard linear axes.
*   **Data Safety:** Each new import wipes the specific mode's temporary folder to ensure you only see the most recent data.

---

## 5. Troubleshooting

### "No Data Found" / "Catalog Error"
If you see an error stating a table does not exist:
1. Ensure your Excel files contain a sheet named exactly `cycles`.
2. Ensure your filenames contain underscores (e.g., `Test_Device1_Set.xlsx`).

### Blank Plots
If a plot is empty:
1. The tool removes non-positive values ($ \le 0$) for Log Scale plots (Resistance/Current). Check if your data contains only zeros or negative values.

### Resetting the App
If you wish to clear all previous data and start fresh, you can safely delete the following folder:
`%LOCALAPPDATA%\MemristorAnalysisTool`