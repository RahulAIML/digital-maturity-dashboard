# CRISP-DM Methodology for Digital Maturity Assessment Simulation

## Business Understanding

### Problem Definition
The project aims to simulate a Digital Maturity Assessment (DMA) system for small and medium-sized enterprises (SMEs) based on the Open DMA questionnaire. The core challenge is to generate realistic synthetic data representing company responses to digital transformation questions, process this data to compute maturity scores across key dimensions, and provide analytical insights through reports and visualizations. This simulation helps in understanding how companies might improve their digital capabilities over time.

### Business Objective
To develop a comprehensive end-to-end system that generates synthetic DMA data for 1000 companies, calculates digital maturity scores, performs comparative analysis between baseline and improved states, and delivers actionable outputs including Excel datasets, PDF reports, and an interactive dashboard. The system must adhere strictly to the Open DMA framework, ensuring authenticity and relevance to real-world digital transformation assessments.

### Expected Outcome
The deliverables include two Excel files with raw survey data, a set of Python scripts for data processing and analysis, five sample company reports in PDF format, a Streamlit-based dashboard for exploration, and this CRISP-DM documentation. The system will demonstrate how DMA data can be used to identify strengths, weaknesses, and improvement opportunities in digital adoption.

## Data Understanding

### Description of Open DMA Structure
The Open DMA questionnaire consists of 11 questions (Q1–Q11), where Q1–Q10 are single-choice questions and Q11 is a multiple-choice question. Each question relates to aspects of digital transformation, grouped into six key dimensions: Digital Business Strategy, Digital Readiness, Human-Centric Digitalisation, Data Governance, Automation & AI, and Green Digitalisation. Response options include categorical values such as Yes, No, Not used, Consider to use, Testing, Implementing, Operational, and Partially.

### Variable Types
All variables are categorical, represented as text strings matching the survey options. The dataset includes a company identifier and responses to each of the 11 questions. No numerical variables are present in the raw data; scoring transforms these into quantitative measures.

### Data Characteristics
The synthetic dataset comprises 1000 company records, with each company having consistent IDs across before and after assessments. The before dataset reflects initial maturity levels ranging from 20% to 60%, while the after dataset shows improvements of 10% to 30% to simulate progress. Distributions are designed to be realistic, with varied adoption levels across dimensions.

## Data Preparation

### Encoding Strategy
Categorical responses are encoded into numerical scores for analysis. The encoding follows predefined rules to maintain consistency with maturity assessment standards.

### Scoring Logic
- Yes: 1 point
- No: 0 points
- Not used: 0 points
- Consider to use: 1 point
- Testing: 2 points
- Implementing: 3 points
- Operational: 4 points
- Partially: 0.5 points

Scores are aggregated by dimension, with each dimension's score calculated as the average of relevant question scores, scaled to a 0–100 range. The overall maturity score is the average of the six dimension scores.

### Handling Categorical Responses
All responses are treated as strings in the raw data. During processing, invalid or missing values are handled by assigning default scores (e.g., 0 for unrecognized entries). This ensures robustness in data transformation.

## Modeling

### Weighted Maturity Scoring
Maturity scores are computed without explicit weighting; each question contributes equally within its dimension. Dimension scores are normalized to 0–100, and the overall score is a simple average, providing a balanced view of digital capabilities.

### Linear Regression Setup
A linear regression model is built with the six dimension scores as independent variables (X) and the overall maturity score as the dependent variable (y). This model helps quantify the relative impact of each dimension on total maturity.

## Evaluation

### Before vs After Comparison
The system compares maturity scores and improvements across companies, highlighting average gains and distribution changes. Visualizations such as bar charts and histograms illustrate progress, while statistical summaries provide insights into effectiveness.

### Interpretation of Regression
The regression coefficients indicate how much each dimension influences overall maturity. Higher coefficients suggest greater importance, guiding prioritization in digital strategies.

### Correlation Analysis
A correlation matrix examines relationships between dimensions, revealing synergies or trade-offs. Heatmaps visualize these correlations, aiding in understanding interconnected digital aspects.

## Deployment

### Dashboard
The Streamlit dashboard offers interactive exploration, including gauges for maturity levels, radar charts for dimensional breakdowns, and selectors for company-specific views. It integrates analysis results for user-friendly access.

### Automated Reports
PDF reports are generated automatically for selected companies, featuring summaries, charts, comparisons, and recommendations. This enables scalable delivery of personalized assessments.
