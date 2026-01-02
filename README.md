# 🐍 Nobel Prize Analysis - Day 79

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/pandas-1.0%2B-brightgreen)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-4.0%2B-important)](https://plotly.com/python/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)

This project focuses on analyzing Nobel Prize laureates data to uncover interesting patterns and trends using Python's data analysis and visualization libraries.

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Key Learning Points](#-key-learning-points)
- [Usage](#-usage)
- [Data Exploration](#-data-exploration)
- [Contributing](#-contributing)

## 🚀 Project Overview

This project demonstrates advanced data analysis and visualization techniques using the Nobel Prize dataset. The analysis includes data cleaning, exploration, and creating interactive visualizations to understand trends and patterns among Nobel Prize laureates across different categories and time periods.

## 🛠 Getting Started

### Prerequisites
- Python 3.7 or higher
- Jupyter Notebook
- Required Python packages: pandas, numpy, plotly, seaborn, matplotlib

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd Day-79
   ```

2. **Set up a virtual environment (recommended)**
   ```bash
   python -m venv venv
   venv\Scripts\activate  # On Windows
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```
   
   Or install them individually:
   ```bash
   pip install pandas numpy plotly seaborn matplotlib jupyter
   ```

## 📁 Project Structure

```
Day 79/
├── Nobel_Prize_Analysis.ipynb  # Jupyter notebook with the analysis
├── requirements.txt            # Project dependencies
└── README.md                   # This file
```

## 🎯 Key Learning Points

### Data Cleaning & Preparation
- Uncover and investigate NaN values in the dataset
- Convert objects and string data types to appropriate formats
- Handle missing data and clean data for analysis

### Data Analysis
- Use `.value_counts()` for categorical data analysis
- Group and aggregate data with `.groupby()`
- Merge datasets with `.merge()`
- Sort values with `.sort_values()`
- Perform advanced aggregations with `.agg()`

### Data Visualization
- Create interactive donut and bar charts with Plotly
- Generate Sunburst charts for hierarchical data visualization
- Create Choropleth maps to display geographical data
- Use Seaborn's `.lmplot()` for regression analysis
- Visualize data distributions with histograms in Seaborn
- Create box plots for statistical analysis

### Time Series Analysis
- Create rolling averages to smooth out time-series data
- Analyze trends over time
- Compare different time periods

### Advanced Techniques
- Show best-fit lines across multiple categories using the row, hue, and lowess parameters
- Understand how different visualizations can reveal different aspects of the same data
- Create visualizations with multiple segments using plotly

## 💻 Usage

1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Nobel_Prize_Analysis.ipynb
   ```

2. Run the cells sequentially to see the analysis:
   - Data loading and initial exploration
   - Data cleaning and preprocessing
   - Exploratory data analysis
   - Interactive visualizations and insights

## 🔍 Data Exploration Highlights

The analysis covers:
- Historical trends in Nobel Prize awards
- Distribution of prizes across categories
- Gender distribution among laureates
- Geographic distribution of winners
- Age trends of laureates over time
- Organizations with multiple prize winners
- Comparison between different prize categories

## 🤝 Contributing

Contributions are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>