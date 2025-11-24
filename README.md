## 📌 Overview
This project analyzes MODIS and VIIRS satellite fire detections during Australia’s 2019 bushfire season (Aug 1 – Sept 1, 2019).  
The objective is to understand where, when, and how intensely fires occurred through spatial and temporal analysis.

The project combines:
- Python (data cleaning, EDA, trend analysis)
- Excel (data preparation)
- Tableau (interactive dashboards, hotspot mapping)
- Presentation slides summarizing findings
## 🎯 Objectives
- Identify geographic distributions of detected fire hotspots  
- Analyze temporal trends (daily and weekly fire activity)  
- Evaluate fire intensity indicators such as brightness and FRP  
- Compare MODIS vs. VIIRS sensor activity  
- Generate actionable insights and recommendations  
## 🛠 Tools & Technologies

### 🐍 **Python**
Used for:
- Data cleaning and preprocessing  
- Time-series analysis  
- Exploratory data analysis (EDA)  
- Plotting trends and comparing MODIS vs VIIRS  

### 📑 **Excel**  
Used for:
- Initial data filtering  
- Column validation  
- Calculating summaries prior to Python/Tableau workflows  

### 📊 **Tableau**
Used to build:
- Spatial hotspot maps  
- FRP (Fire Radiative Power) intensity charts  
- MODIS vs. VIIRS comparison visuals  
- A full interactive dashboard  

### 🎤 **Presentation (PDF)**
Provides a clean summary of:
- Methodology  
- Key findings  
- Insights and recommendations  

## 📊 Dataset Columns Explained

<details>
<summary><strong>Click to expand dataset column definitions</strong></summary>

### 🌍 **Geospatial**
- **latitude** — Fire hotspot latitude  
- **longitude** — Fire hotspot longitude  

### 🔥 **Thermal Characteristics**
- **brightness** — Fire temperature indicator  
- **bright_t31** — Background temperature  
- **frp** — Fire Radiative Power (fire strength)  

### 🛰 **Satellite & Sensor Metadata**
- **satellite** — Terra / Aqua (MODIS)  
- **instrument** — MODIS or VIIRS  
- **scan, track** — Pixel size and scan geometry  

### ⏱ **Time Information**
- **acq_date** — Date of detection  
- **acq_time** — Time of detection  
- **daynight** — Detection during Day (D) or Night (N)  

### ⚠️ **Classification & Quality**
- **confidence** — Detection confidence (high/nominal/low)  
- **type** — Fire classification label  

</details>
## 🌍 MODIS vs. VIIRS Algorithm Summary

| Feature / Method                     | **MODIS**                                                | **VIIRS**                                                  |
|--------------------------------------|-----------------------------------------------------------|------------------------------------------------------------|
| **Primary Purpose**                  | Thermal anomaly detection                                | High-resolution environmental monitoring                   |
| **Key Bands Used**                   | 4 µm (Band 21/22), 11 µm (Band 31)                       | Multiple infrared bands with finer spatial detail          |
| **Spatial Resolution**               | ~1 km                                                     | ~375 m                                                     |
| **Detection Method**                 | Temperature differences + contextual pixel checks        | Higher-resolution radiometry + enhanced fire detection     |
| **Confidence Levels**                | Low (0–49), Nominal (50–79), High (80–100)               | Similar scale; often yields more high-confidence points    |
| **Revisit Frequency**                | 1–2 times per day per satellite                          | More frequent; captures smaller, short-lived fires         |
| **Strengths**                        | Long time-series history; stable algorithm               | Higher detail; detects smaller fires and nighttime events  |
| **Limitations**                      | May miss small or low-intensity fires                    | Larger data volume; more sensitive to noise                |
