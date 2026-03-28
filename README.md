                                    Trader Performance vs Market Sentiment Analysis

Objective: Analyze how market sentiment (Fear vs Greed) impacts trader behavior and performance using Hyperliquid trading data.

Setup and How to Run:
    1. Install dependencies
         pip install pandas matplotlib seaborn scikit-learn
    2. Open the project
         Open the folder in VS Code (or Jupyter Notebook)
    3. Run the notebook
         Open analysis.ipynb
         Click Run All Cells
    4. Output
       The notebook will generate:
         -Data analysis tables
         -Charts (PnL, win rate, behavior analysis)
         -Insights and strategy recommendations

Dataset:
    -Bitcoin Market Sentiment (Fear/Greed Index)
    -Historical Trader Data (Hyperliquid)

Methodology:
    Cleaned datasets and handled missing values
    Converted timestamps and aligned both datasets at daily level
    Merged trader data with sentiment data
    Created key metrics:
        -Daily PnL per trader
        -Win rate
        -Average trade size
        -Trade frequency
        -Long/Short ratio
        -Performed analysis across sentiment regimes
        -Segmented traders based on:
        -Trade frequency
        -Trade size
        -Consistency

Key Insights:
    -Trader performance varies with sentiment, with lower PnL and win rates observed during -Fear periods, indicating higher market uncertainty.
    -Trading activity increases during Greed periods, suggesting overtrading behavior driven by market optimism.
    -Consistent traders outperform volatile traders, especially during Fear periods, indicating the importance of disciplined trading strategies.

Strategy Recommendations:
    -Reduce position sizes during Fear periods to manage risk effectively.
    -Avoid excessive trading during Greed periods to prevent overtrading losses.
    -Adopt consistent and disciplined trading strategies for stable long-term performance.

Bonus (Clustering):
    K-Means clustering was used to group traders into behavioral archetypes:
        -Aggressive traders
        -Moderate traders
        -Conservative traders