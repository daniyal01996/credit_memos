# Counterparty Credit Memo Portfolio

Credit assessment of four energy-sector counterparties, using selected FY2022–24 financials.

## Results
Each memo assesses a requested exposure of USD 150m.

| Counterparty | Internal rating (1 = best) | Unsecured limit | Tenor |
|---|---|---|---|
| Saudi Aramco | 2 (Strong) | USD 150m | 30 days |
| Shell | 3 (Good) | USD 150m | 30 days |
| Valero | 4 (Satisfactory) | USD 75m, balance secured | 30 days |
| Trafigura | 6 (Weak, largely secured) | USD 10m, balance secured | 14 days |

## Method
1. Data integrity checks and blank-field audit
2. Financial spreading and ratio analysis
3. Weighted internal rating scorecard
4. Limit, tenor and security sizing
5. Stress test with operating cash flow down 20%, 30% and 50%
6. One credit memo per counterparty

## Limitations
- Ratings are my own illustrative scorecard, not agency ratings.
- Requested exposure, limits, weights and thresholds are assumptions.
- Analysis is at group level, not the contracting entity.
- Some fields are missing, and figures have not been verified against the filings.

## How to run
```
pip install numpy pandas matplotlib jupyter
jupyter notebook Project1_credit_memos.ipynb
```
Place the nine input CSV files next to the notebook or in a `data/` folder. Results are written to `outputs/`.

*Educational project. Not a real credit approval.*
