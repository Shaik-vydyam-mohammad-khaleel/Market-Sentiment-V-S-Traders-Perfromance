# Market Sentiment vs Trader Performance Analysis

This project analyzes the relationship between **Bitcoin market sentiment** (Fear & Greed Index) and **trader performance** using historical trading data from Hyperliquid. The goal is to understand how sentiment influences trading behavior, profitability, win rate, and risk-taking.

## Project Structure

```
ds_<candidate_name>/
│
├── notebook_1.ipynb        # Main analysis notebook (Google Colab)
├── notebook_2.ipynb        # Optional additional notebook
│
├── csv_files/              # Raw + processed datasets
│   ├── trades_raw.csv
│   ├── sentiment_raw.csv
│   ├── merged_dataset.csv
│   └── other intermediate files
│
├── outputs/                # Saved charts and visualization outputs
│   ├── pnl_by_sentiment.png
│   ├── sentiment_pie_chart.png
│   ├── daily_pnls.png
│   ├── winrate_bar_chart.png
│   └── more EDA images...
│
├── ds_report.pdf           # Final summarized report (insights + explanations)
│
└── README.md               # Setup instructions and overview
```

## Objective

To determine how different market sentiment conditions (Fear, Greed, Extreme Fear, etc.) impact:

- Trade profitability  
- Win rates  
- Trade volume  
- Largest gains/losses  
- Daily PnL trends  
- Trader behavior under emotional market states  

## Data Sources

### 1. Historical Trader Data (Hyperliquid)
Includes trade-level information such as:
- execution_price  
- size_tokens  
- size_usd  
- start_position  
- closed_pnl  
- fee  
- timestamp  
- side  
- leverage (if present)  

### 2. Fear & Greed Index Dataset
Includes:
- timestamp  
- value (0–100)
- classification (Fear, Greed, etc.)
- date  

Merged using the **date** column for unified analysis.

## Preprocessing Steps

1. Loaded datasets from CSV  
2. Standardized column names  
3. Converted timestamps and extracted date  
4. Merged datasets using the `date` column  
5. Removed duplicates and handled missing values  
6. Converted numeric columns to proper types  
7. Dropped unnecessary columns  
8. Created additional features:
   - profitable (1/0)  
   - is_long  
   - notional  
   - return  

## Analysis Performed

- Trade count by sentiment  
- Average PnL by sentiment  
- Win rate by sentiment  
- Largest profit/loss by sentiment  
- Daily average PnL over time  
- Distribution of profitable trades across sentiment categories  

## Key Insights Summary

- **Fear** generated the highest trade volume during market corrections.  
- **Extreme Fear** led to the **largest profits**, indicating rebound opportunities.  
- **Greed** produced the **highest total losses**, likely due to overconfidence.  
- **Extreme Greed** had the **highest win rate**, aided by strong bullish momentum.  
- Daily PnL fluctuated in response to short-term market conditions.

Full detailed results can be found in **ds_report.pdf**.

## How to Run

1. Upload the project folder to Google Drive.  
2. Open Google Colab.  
3. Load `notebook_1.ipynb`.  
4. Run all cells in order.

Ensure:
- CSV files are inside `csv_files/`
- Plots will automatically save to `outputs/`

## Dependencies

```
pandas
numpy
matplotlib
seaborn
```


