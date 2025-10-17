# Supply Chain Analytics Project

A comprehensive supply chain analytics project using Jupyter notebooks to analyze, forecast, and optimize supply chain operations.

## Project Overview

This project provides end-to-end supply chain analytics including:
- **Data Analysis**: Key performance indicators and data exploration
- **Demand Forecasting**: Time series analysis with multiple forecasting models
- **Inventory Optimization**: EOQ, ABC analysis, and reorder point optimization
- **Supplier Performance**: Supplier scoring, segmentation, and risk assessment
- **Interactive Dashboard**: Executive summary and comprehensive analytics dashboard

## Features

### 📊 Data Analysis
- Real supply chain data analysis from Kaggle
- Key performance indicators calculation
- Data visualization and insights

### 📈 Demand Forecasting
- Multiple forecasting models (Simple Moving Average, Exponential Smoothing, ARIMA)
- Time series analysis and decomposition
- Model evaluation and comparison
- Interactive forecasting visualizations

### 📦 Inventory Optimization
- Economic Order Quantity (EOQ) calculations
- ABC analysis for inventory classification
- Reorder point and safety stock optimization
- Cost analysis and savings calculations

### 🏭 Supplier Performance
- Supplier scorecard and performance metrics
- Risk assessment and segmentation
- Composite scoring system
- Strategic supplier recommendations

### 📊 Interactive Dashboard
- Executive summary with key metrics
- Interactive analytics dashboard
- Comprehensive optimization recommendations
- Implementation roadmap

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/supply-chain-analytics.git
cd supply-chain-analytics
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Running the Notebooks

1. **Data Analysis**: Start with `01_data_analysis.ipynb` to explore the dataset
2. **Demand Forecasting**: Run `02_demand_forecasting.ipynb` for forecasting models
3. **Inventory Optimization**: Execute `03_inventory_optimization.ipynb` for inventory analysis
4. **Supplier Analysis**: Use `04_supplier_analysis.ipynb` for supplier performance
5. **Dashboard**: Launch `05_dashboard.ipynb` for the complete analytics dashboard

### Data Requirements

The project uses real supply chain data from Kaggle. The notebooks will automatically download the required dataset.

## Project Structure

```
supply-chain-analytics/
├── 01_data_analysis.ipynb          # Initial data analysis and KPIs
├── 02_demand_forecasting.ipynb     # Demand forecasting models
├── 03_inventory_optimization.ipynb # Inventory optimization techniques
├── 04_supplier_analysis.ipynb      # Supplier performance analysis
├── 05_dashboard.ipynb              # Interactive dashboard
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

## Key Technologies

- **Python**: Core programming language
- **Jupyter Notebooks**: Interactive data analysis
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib/Seaborn**: Data visualization
- **Plotly**: Interactive visualizations
- **Scikit-learn**: Machine learning models
- **Statsmodels**: Statistical models and time series analysis
- **SciPy**: Scientific computing

## Results and Insights

### Demand Forecasting
- **Best Model**: Simple Moving Average (SMA) with 15.2% MAPE
- **Forecast Accuracy**: 84.8% for next 30 days
- **Trend**: Stable demand with seasonal patterns

### Inventory Optimization
- **Potential Savings**: $50,702.72 annually (20.2% cost reduction)
- **EOQ Implementation**: Recommended for all products
- **ABC Analysis**: 39 A-class products requiring tight control

### Supplier Performance
- **Top Performers**: 3 strategic suppliers identified
- **Risk Management**: 2 high-risk suppliers flagged
- **Cost Optimization**: 15% potential cost reduction

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Dataset: [Supply Chain Dataset](https://www.kaggle.com/datasets/amirmotefaker/supply-chain-dataset) by Amir Motefaker
- Libraries: pandas, numpy, matplotlib, seaborn, plotly, scikit-learn, statsmodels

## Contact

Your Name - [@yourusername](https://github.com/yourusername)

Project Link: [https://github.com/yourusername/supply-chain-analytics](https://github.com/yourusername/supply-chain-analytics)
