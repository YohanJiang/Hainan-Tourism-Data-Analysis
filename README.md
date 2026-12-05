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

## 💡 4. Key Business Insights (核心业务洞察)

### Insight 1: Temporal Traffic Trend (全年流量趋势)
![Trend](pic/1_全省全年淡旺季趋势图.png)
*发现：海南旅游存在明显的“双峰”季节性特征（Q1与Q4为旺季），夏季为流量波谷。建议：在平季实施精准营销，平滑流量曲线。*

### Insight 2: Dual-Core Driving Effect (核心节点对比)
![Core Cities](pic/2_核心市县全年走势对比.png)
*发现：海口与三亚构成“双核驱动”格局。三亚在旺季的流量爆发力极强，海口则全年保持平稳，体现了省会城市的客流稳定性。*

### Insight 3: Spatial Head Effect (区域头部效应)
![Ranking](pic/3_各市县全年总量排名.png)
*发现：显著的头部效应，Top 20% 的核心区域贡献了超过 70% 的总流量。建议：通过跨区域联动营销，将头部城市的溢出流量引导至中西部次级节点。*

### Insight 4: Spatio-Temporal Anomalies (时空热力分布)
![Heatmap](pic/4_各市县全年客流热力图.png)
*发现：热力图直观展示了高价值区域（深红色）的集中度。建议：根据热力峰值动态调配服务资源，提前布局旺季的接待能力。*

### Insight 2: Temporal Traffic Anomalies (时空流量异常)
![Heatmap](pic/4_各市县全年客流热力图.png)
*The heatmap reveals distinct seasonal fluctuations (dual-peak pattern in Q1 and Q4). Recommendation: Dynamically allocate service resources and launch targeted off-season promotions to smooth the traffic curve.*

## 🚀 5. How to Run
1. Clone this repository.
2. Install dependencies: `pip install pandas matplotlib seaborn`
3. Open `notebook/main.ipynb` and run all cells.
