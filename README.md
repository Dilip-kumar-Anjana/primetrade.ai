# primetrade.ai

# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview
This project analyzes the relationship between Bitcoin market sentiment
(Fear & Greed Index) and trader performance using historical trading data
from Hyperliquid.

The goal is to understand how trader profitability, win rates, and risk
behavior vary under different market sentiment conditions.

---

## Datasets Used
1. **Bitcoin Fear & Greed Index**
   - Daily market sentiment classified as Extreme Fear, Fear, Neutral, Greed, Extreme Greed.

2. **Hyperliquid Trader Data**
   - Trade-level data including execution price, position size, leverage, and closed PnL.

---

## Methodology
- Cleaned and preprocessed timestamp data.
- Merged trader data with daily sentiment using trade dates.
- Engineered performance metrics such as:
  - Trade result (Profit/Loss/Breakeven)
  - Average PnL
  - Win rate (% profitable trades)
- Conducted exploratory data analysis by sentiment category.
- Applied statistical testing (Mann–Whitney U test) to validate findings.

---

## Key Insights
- Greed-driven markets show higher average PnL and win rates.
- Fear-driven markets exhibit lower profitability and increased downside risk.
- Median PnL is close to zero across sentiments, indicating disciplined exits.
- Statistical testing confirms sentiment-driven performance differences
  are significant (p-value = 0.00095).

---

## Conclusion
Market sentiment plays a statistically measurable role in trader performance.
Incorporating sentiment indicators into trading strategies can enhance
risk management and improve decision-making consistency.

---

## Tools & Technologies
- Python
- Pandas, NumPy
- SciPy
- Jupyter Notebook

---

## Author
**Dilip Kumar Anjana**  
B.Tech CSE | Data Science & Analytics  
