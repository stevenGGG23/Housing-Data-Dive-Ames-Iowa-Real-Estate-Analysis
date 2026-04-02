# Housing Data Dive — Ames Iowa Real Estate Analysis
**Steven Gobran | DATA 3500 — D01 | University of Cincinnati**

---

## Presentation
[Watch on YouTube](https://www.youtube.com/watch?v=xHWD7KZUAk4)

Hope you guys like it!

---

## Project Overview
This project analyzes the Ames Iowa Housing Dataset to uncover what drives
home sale prices. The analysis is framed around a real estate company looking
to make smarter pricing, investment, and property evaluation decisions.

**Overarching Question:** What drives home sale prices in Ames, Iowa?

**Three Questions Explored:**
1. What variables are most correlated with sale price?
2. How does neighborhood affect price?
3. Does the year a home was built relate to its sale price?

---

## File Structure
```
housing-data-dive/
│
├── housing_data_dive_final.ipynb   # Main Jupyter Notebook with all code and analysis
├── housing.csv                     # Ames Iowa Housing Dataset (1,460 rows, 81 columns)
├── data_description.txt            # Full variable descriptions for the dataset
└── README.md                       # This file
```

---

## Dataset
- **Source:** Ames Iowa Housing Dataset
- **Rows:** 1,460 homes
- **Columns:** 81 variables
- **Target Variable:** SalePrice
- **Price Range:** $34,900 — $755,000
- **Median Sale Price:** $163,000

---

## Key Findings

### Question 1 — Key Predictors of Price
- Overall Quality (r=0.79) is the strongest predictor by a wide margin
- Above-grade living area (r=0.71) — bigger homes consistently sell for more
- Garage size and total basement SF also correlate strongly (r≈0.62)
- Quality 1 homes median: $50,150 vs Quality 10 homes median: $432,390 — an 8x gap

### Question 2 — Neighborhood Effects
- NridgHt, NoRidge, and StoneBr are the priciest neighborhoods (medians above $278K)
- MeadowV, IDOTRR, and BrDale are the most affordable (medians below $110K)
- 3.5x price gap between the most and least expensive neighborhoods

### Question 3 — Year Built
- Moderate correlation (r=0.52) between year built and sale price
- Homes built after 2000 have notably higher medians than older decades
- Effect is real but weaker than quality or size

---

## Libraries Used
- **pandas** — data loading and manipulation
- **matplotlib** — data visualization and charts
- **numpy** — numerical operations and correlation calculations

---

## Notebook Layout
| Section | Description |
|---|---|
| Cell 1 | Import libraries and load dataset |
| Cell 2 | Summary statistics for key variables |
| Cell 3 | Sale price distribution histogram |
| Cell 4 | Top 10 correlations with sale price |
| Cell 5 | Correlation bar chart |
| Cell 6 | Living area vs sale price scatter plot |
| Cell 7 | Sale price by overall quality box plot |
| Cell 8 | Median sale price by neighborhood bar chart |
| Cell 9 | Year built vs sale price scatter plot |
| Cell 10 | Median sale price by decade bar chart |
| Cell 11 | Final key takeaways summary |

---

## Resources
- Dataset: [Kaggle — House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)
- pandas: [pandas.pydata.org](https://pandas.pydata.org)
- matplotlib: [matplotlib.org](https://matplotlib.org)
- numpy: [numpy.org](https://numpy.org)
- Course: DATA 3500 — Data Analytics, University of Cincinnati
