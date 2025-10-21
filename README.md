# 📈 Stock Market Analysis

A comprehensive Python-based analysis of stock market data and investment strategies. This project demonstrates data-driven decision making using fundamental analysis, technical indicators, and portfolio optimization techniques.

## 🎯 Project Overview

This project analyzes stock market data to:
- Track and visualize stock price movements
- Calculate returns and risk metrics
- Analyze correlations between different assets
- Evaluate portfolio performance
- Calculate risk-adjusted returns (Sharpe Ratio)
- Provide data-driven investment insights

**Context:** This project demonstrates systematic approaches to equity analysis, combining technical indicators with fundamental research methodologies to inform investment decisions.

## 📊 Key Features

### 1. **Price Analysis**
- Historical price tracking with moving averages (20-day and 50-day MA)
- Visual identification of trends and patterns
- Multi-stock comparison

### 2. **Returns Analysis**
- Daily, cumulative, and annualized returns
- Return distribution visualization
- Performance comparison across stocks

### 3. **Risk Assessment**
- Volatility calculations (standard deviation)
- Correlation matrix between assets
- Sharpe Ratio for risk-adjusted performance
- Best/worst day analysis

### 4. **Portfolio Simulation**
- Equal-weight portfolio construction
- Portfolio vs individual stock performance
- Diversification benefits analysis

## 🛠️ Technologies Used

- **Python 3.8+**
- **pandas** - Data manipulation and analysis
- **yfinance** - Real-time stock market data
- **numpy** - Numerical computations
- **matplotlib & seaborn** - Data visualization
- **Jupyter Notebook** - Interactive analysis environment

## 📁 Project Structure

```
Stock-Market-Analysis/
├── README.md                      # Project documentation
├── stock_analysis.ipynb           # Main analysis notebook
├── requirements.txt               # Python dependencies
├── images/                        # Generated visualizations
│   ├── stock_prices_analysis.png
│   ├── returns_analysis.png
│   ├── correlation_matrix.png
│   └── portfolio_performance.png
└── data/                          # Optional: saved datasets
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/JavarBS/Stock-Market-Analysis.git
cd Stock-Market-Analysis
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **Launch Jupyter Notebook:**
```bash
jupyter notebook stock_analysis.ipynb
```

4. **Run all cells** to see the analysis

## 📈 Usage

### Analyzing Different Stocks

Edit the `tickers` list in the notebook to analyze your own portfolio:

```python
# Change these to your stocks
tickers = ['AAPL', 'MSFT', 'GOOGL', 'TSLA', 'NVDA']
```

### Adjusting Time Period

Modify the date range for different analysis periods:

```python
# Analyze last 6 months instead of 1 year
start_date = end_date - timedelta(days=180)
```

### Custom Portfolio Weights

Change the portfolio allocation:

```python
# Example: 40% AAPL, 30% MSFT, 30% GOOGL
portfolio_weights = {
    'AAPL': 0.40,
    'MSFT': 0.30,
    'GOOGL': 0.30
}
```

## 📊 Sample Output

The analysis generates several visualizations:

1. **Price Charts** - Historical prices with moving averages
2. **Returns Analysis** - Cumulative and daily return distributions
3. **Correlation Matrix** - Asset correlation heatmap
4. **Portfolio Performance** - Portfolio vs individual stocks

## 🔍 Key Insights from Analysis

- **Risk-Adjusted Returns:** Uses Sharpe Ratio to identify best performers considering both return and risk
- **Diversification Benefits:** Correlation analysis shows how different assets move together
- **Volatility Assessment:** Identifies which investments carry the most risk
- **Performance Attribution:** Tracks which stocks drive portfolio returns

## 📚 What I Learned

This project helped me:
- Systematize my investment research process
- Use data to validate investment theses
- Understand portfolio diversification quantitatively
- Calculate risk-adjusted returns for better decision making
- Automate repetitive analysis tasks

## 🎓 Skills Demonstrated

- **Data Analysis:** Pandas, NumPy for financial data manipulation
- **Data Visualization:** Creating professional charts with Matplotlib/Seaborn
- **Financial Knowledge:** Returns, volatility, correlation, Sharpe Ratio
- **Python Programming:** Clean, documented, modular code
- **Problem Solving:** Translating investment questions into data analysis

## 🔮 Future Enhancements

- [ ] Add backtesting functionality for trading strategies
- [ ] Implement optimization algorithms for portfolio weights
- [ ] Include fundamental data (P/E ratios, earnings, revenue)
- [ ] Add machine learning models for price prediction
- [ ] Create interactive dashboards with Plotly/Dash
- [ ] Integrate real-time data updates

## 📝 Notes

- **Data Source:** Uses Yahoo Finance API via `yfinance` library
- **Disclaimer:** This is for educational purposes only. Not financial advice.
- **Historical Data:** Past performance doesn't guarantee future results

## 🤝 Connect

- **LinkedIn:** [linkedin.com/in/javarbscott](https://linkedin.com/in/javarbscott)
- **GitHub:** [github.com/JavarBS](https://github.com/JavarBS)
- **Email:** javarbs@gmail.com

## 📄 License

This project is open source and available under the MIT License.

---

⭐ **If you found this helpful, please star this repository!**

*Built with 💚 by Javar Scott | Data Analyst | Los Angeles, CA*