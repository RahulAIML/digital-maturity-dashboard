# Digital Maturity Assessment Simulation

This project simulates a Digital Maturity Assessment (DMA) system for SMEs, based on the Open DMA framework. It generates synthetic data, processes it to calculate maturity scores, performs analysis, and generates professional reports and a dashboard.

## Project Structure

- **`data/`**: Contains generated Excel datasets (`rawdma_before.xlsx`, `rawdma_after.xlsx`).
- **`images/`**: Stores generated visualizations (charts, heatmaps).
- **`reports/`**: Output directory for PDF and DOCX reports.
- **`reference_materials/`**: Contains reference documents and previous samples.
- **`data_generator.py`**: Generates synthetic data.
- **`scoring.py`**: Core scoring logic.
- **`analysis.py`**: Generates statistical analysis and visualizations.
- **`report_generator.py`**: Generates professional Word reports.
- **`dashboard.py`**: Interactive Streamlit dashboard.

## Setup

Ensure you have Python installed along with the following libraries:

```bash
pip install pandas numpy matplotlib seaborn plotly fpdf python-docx streamlit openpyxl scikit-learn
```

## Execution Order

Run the scripts in the following order to reproduce the entire workflow:

1.  **Generate Data**:
    ```bash
    python data_generator.py
    ```

2.  **Run Analysis**:
    ```bash
    python analysis.py
    ```

3.  **Generate Reports (DOCX)**:
    ```bash
    python report_generator.py
    ```

4.  **Run Regression Analysis**:
    ```bash
    python regression.py
    ```

5.  **Launch Dashboard**:
    ```bash
    streamlit run dashboard.py
    ```

## Logic Overview
- **Data Generation**: Creates "Before" and "After" datasets (1000 records) with improved maturity in the "After" set.
- **Scoring**: Maps survey responses (e.g., "Operational") to numeric scores (0-100) across 6 dimensions.
- **Reporting**: Creates individual company reports highlighting improvement and providing recommendations.
