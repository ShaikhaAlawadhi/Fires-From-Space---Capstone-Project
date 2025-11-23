# Fires-From-Space-Capstone-Project
This project analyzes MODIS and VIIRS satellite fire detections during Australia’s 2019 bushfire season (Aug 1 – Sept 1, 2019). The goal is to understand where, when, and how intensely fires occurred using spatial and temporal analysis.
📌 Overview
This project analyzes the 2019 Australia bushfire season, focusing on satellite-detected fire hotspots from MODIS and VIIRS sensors. The goal is to identify spatial and temporal patterns, evaluate fire intensity, and provide insights for environmental researchers, policymakers, and emergency responders.
The project combines Python, Excel, Tableau, and presentation materials to deliver an end-to-end data analytics workflow.
🎯 Objectives
Identify geographic distributions of detected fire hotspots
Analyze temporal trends (daily & weekly fire activity)
Evaluate fire intensity indicators such as brightness and FRP
Compare MODIS vs. VIIRS sensor activity
Generate actionable insights and recommendations
📁 Project Structure
Fires-From-Space/
│
├── data/
│   ├── Shaikha_Alawadhi-Fires From Space-Excel.xlsx      # Excel data preparation
│   ├── *.csv                                              # Cleaned or transformed data (optional)
│
├── notebooks/
│   └── Shaikha_Alawadhi-Fires From Space-Python.ipynb     # Python analysis & visualizations
│
├── tableau/
│   └── Shaikha_Alawadhi-Fires From Space-Tableau.twb      # Tableau dashboard
│
├── presentation/
│   └── Shaikha_Alawadhi-Fires From Space-Presentation.pdf # Final slides
│
└── README.md                                               # Project documentation
🛠 Tools & Technologies
Python
Used for:
Data cleaning and preprocessing
Time-series analysis
Exploratory data analysis (EDA)
Plotting trends and comparing MODIS vs VIIRS
Excel — Shaikha_Alawadhi-Fires From Space-Excel.xlsx
Used for:
Initial data filtering
Column validation
Calculating summaries and preparing values before Python/Tableau
Tableau
Used to build:
Spatial hotspot maps
FRP (Fire Radiative Power) intensity charts
MODIS vs. VIIRS comparison visuals
A full interactive dashboard
Presentation (PDF)
A clean, professional summary of findings, methodology, and recommendations.
📊 Dataset Columns Explained
Key columns from MODIS/VIIRS satellite data include:
latitude, longitude – Fire hotspot location
brightness – Fire temperature indicator
scan, track – Pixel size and satellite scan geometry
acq_date, acq_time – Timestamp of detection
satellite – Terra / Aqua (for MODIS)
instrument – MODIS or VIIRS
confidence – h (high), n (nominal), l (low)
bright_t31 – Background temperature
frp – Fire Radiative Power (fire strength)
daynight – D or N
type – Fire classification
🌍 MODIS & VIIRS Algorithm Summary
MODIS detects thermal anomalies using 4 µm (Band 21/22) and 11 µm (Band 31) infrared bands
VIIRS provides higher-resolution environmental monitoring
Fire detection is based on temperature differences and surrounding pixel validation
Confidence levels:
80–100: High
50–79: Nominal
0–49: Low
🚀 Installation & Usage
1. Clone the repository
git clone https://github.com/yourusername/Fires-From-Space.git
cd Fires-From-Space
2. Install Python dependencies
pip install -r requirements.txt
3. Open the Jupyter Notebook
jupyter notebook notebooks/
4. Open Tableau Dashboard
Load the .twb file using Tableau Desktop.
📈 Insights & Key Findings
Early-season hotspot clusters can help forecast major fires
FRP values identify high-intensity zones requiring priority response
VIIRS provided more frequent detections due to its revisit cycle
Daily monitoring improves emergency planning and ecological recovery strategies
🔧 Future Enhancements
Integrate machine learning fire-risk prediction
Automate satellite data ingestion
Build a live web dashboard with hourly updates
📜 License
This project is released under the MIT License.
🙌 Acknowledgements
NASA FIRMS Fire Data
MODIS & VIIRS satellite teams
Data analytics tools: Python, Excel, Tableau
