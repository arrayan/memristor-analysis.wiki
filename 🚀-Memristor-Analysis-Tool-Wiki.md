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

To ensure the tool correctly groups your data, your Excel files **must** follow a specific naming convention and internal structure.

### Filename Convention
The tool uses an underscore (`_`) splitting logic to identify the device ID.
*   **Format:** `Date_DeviceID_Iteration_Type.xlsx`
*   **Example:** `20231024_A10_03_endurance_set.xlsx`
    *   The tool will identify `A10` as the **Device Name**.
    *   In **Stack Level** analysis, all files containing `A10` will be aggregated together.

### Internal Excel Structure
*   The data must be located in a sheet named **`cycles`**.
*   Required columns for full analysis: `cycle_number`, `AV` (Voltage), `AI` (Current), `NORM_COND` (Conductance).

---

## 3. How to Use the App

### Reusing old analysis
When starting the app checks its temp folder for existing (old) analysis.
If data for device or stack analysis (or both) is found, you are given the option to continue with the existing data.
If you choose to import new data instead, the existing data will be overwritten.

### Importing Data
You can trigger an import via the **File Menu** or using Keyboard Shortcuts:
*   **Device Level (`Ctrl + O`):** Used for analyzing single devices with in depth metrics.
*   **Stack Level (`Ctrl + Shift + O`):** Used for comparing multiple devices across a stack.

### The Import Process
1. Select the **Folder** containing your Excel files.
2. **Phase 1:** The tool converts raw Excel data into the database.
3. **Phase 2:** The tool generates the plots.
4. Once finished, the UI will automatically switch from the "Start" screen to the analysis results.

---

## 4. Navigating Analysis Results

The tool uses a **Nested Tab System** to keep the UI clean.

### Main Tabs
*   **Endurance Performance:** Shows how parameters (Vset, Rhrs, etc.) evolve over cycle numbers.
*   **Endurance Boxplots:** Statistical distribution of parameters per device.
*   **Endurance CDF:** Cumulative Distribution Function to analyze switching variability.
*   **Characteristic Plots:** The raw I-V (Current-Voltage) or G-V (Conductance-Voltage) curves.
*   **Correlation Scatter:** Relationships between parameters (e.g., $V_{set}$ vs $R_{hrs}$).

### Interaction Tips
*   **Legend Toggling:** Click a file name in the legend to hide/show that specific device.
*   **Responsive Scaling:** Maximize the window to make the plots larger; they will automatically adjust to fill your screen.
*   **Log/Linear Switching:** Parameters like Resistance ($R$) and Current ($I$) are automatically locked to **Log Scale**, while Voltages ($V$) are **Linear**.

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