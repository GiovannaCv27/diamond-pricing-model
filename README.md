# diamond-pricing-model
Does carat alone price a diamond? Regression models in Python on 53,940 diamonds: adding cut, color, and clarity cut test error by 24.5%.

# Beyond the Carat: Diamond Pricing Model

**Question:** Is carat weight enough to price a diamond, or do cut, color, and clarity improve the estimate?
Framed for a hypothetical U.S. jewelry company deciding how to price its inventory.

## Data
- Seaborn `diamonds` dataset: 53,940 diamonds, no missing values
- Variables: carat, cut, color, clarity, depth, table, dimensions, and price
- Prices range from $326 to $18,823; carat weight from 0.20 to 5.01

## Approach
1. Exploratory analysis of distributions and relationships (Pearson correlation)
2. Simple linear regression of price on carat, with residual checks, OLS, and ANOVA
3. Held-out comparison: removed duplicate records (39,756 unique), split 80/20 into train and test
   - **Model 1:** carat only
   - **Model 2:** carat + cut + color + clarity (OLS with categorical variables)

## Results
| Model | Test MAE | Test RMSE |
|---|---|---|
| Carat only | $1,154.76 | $1,702.35 |
| Carat + cut + color + clarity | **$872.09** | **$1,242.03** |

- Carat and price are strongly correlated (r = 0.92), and carat alone explains about 85% of the variation in price
- Adding quality attributes **reduced average prediction error by about 24.5%**
- The carat-only model overestimates prices for the most expensive stones

## Takeaways
- Treat carat as the starting point for price, not the whole answer
- Include cut, color, and clarity in pricing estimates, and review unusual stones individually

## Limitations and next steps
- A linear model misses part of the price pattern; next step is to test nonlinear models e.g., Random Forest)
- The data is not live inventory, so results should be validated on current stock

## Tools
Python · pandas · SciPy · statsmodels · scikit-learn · Matplotlib · seaborn

🔗 Full write-up: [giovannacalabresev.com/diamonds-pricing] (https://giovannacalabresev.com/diamonds-pricing/)
