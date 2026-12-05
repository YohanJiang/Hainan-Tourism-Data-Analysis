# 📊 Spatio-Temporal User Behavior Analysis (C端用户时空行为分析)

## 📖 1. Project Overview
This project delivers a comprehensive data pipeline analyzing C-end traffic across 18 regional nodes in Hainan Province (2025). By simulating real-world unstructured data extraction, it transforms noisy raw reports into actionable business insights, specifically focusing on peak-shaving and regional traffic balancing.

## 🛠️ 2. Tech Stack
*   **Language**: Python 3.10+
*   **Data Processing**: Pandas, NumPy, Regular Expressions (Regex)
*   **Visualization**: Matplotlib, Seaborn
*   **Environment**: Jupyter Notebook

## ⚙️ 3. Data Pipeline
*   **Extraction**: Raw data extracted from unstructured public reports.
*   **Cleaning**: Utilized Regex to extract pure numeric values from string columns containing noise/garbage characters, ensuring 100% data integrity for downstream analysis.
*   **Aggregation**: Applied `Groupby` and `Pivot_table` to transform micro-level monthly data into macro-level trends.

## 💡 4. Key Business Insights
### Insight 1: Spatial Head Effect (区域头部效应)
![Ranking](pic/3_各市县全年总量排名.png)
*Top 20% of regional nodes (e.g., Sanya, Haikou) contributed over 70% of total traffic. Business recommendation: Implement cross-regional marketing to divert overflow traffic from top-tier areas to potential secondary nodes.*

### Insight 2: Temporal Traffic Anomalies (时空流量异常)
![Heatmap](pic/4_各市县全年客流热力图.png)
*The heatmap reveals distinct seasonal fluctuations (dual-peak pattern in Q1 and Q4). Recommendation: Dynamically allocate service resources and launch targeted off-season promotions to smooth the traffic curve.*

## 🚀 5. How to Run
1. Clone this repository.
2. Install dependencies: `pip install pandas matplotlib seaborn`
3. Open `notebook/main.ipynb` and run all cells.