# ISE 3230 — Group 9: LEGO Store Assortment Optimization

By: Hareekrishna Shankarganesh, Mahitha Bhonagiri, Brennyn Bell-Bucher

This project is a Mixed-Integer Linear Program, built and solved with GurobiPy, that decides
which LEGO sets a specialty store should stock. The model picks an assortment that
maximizes the store's retail inventory value and rare-minifigure coverage, while
staying inside a budget, a piece-count limit, and a display-space limit.

## 1. What this repo includes: 

data/
  - lego_sets_1975_2025.csv        # 18,540 sets
  - lego_themes_1975_2025.csv      # 464 themes
  - lego_minifigures_1975_2025.csv # 15,790 minifigs

src/
  - ISE3230_group_9.ipynb          # cleaning + model + analysis + figures
  - fig1_theme_cost_breakdown.png  # cost allocated to each theme
  - fig2_post_optimality.png       # budget & volume curves
  - fig3_value_minifig_tradeoff.png # retail value vs. minifig coverage tradeoff

## 2. How to run it

1. Install the requirements:
   ```bash
   pip install pandas numpy matplotlib gurobipy
   ```

2. Open the notebook from inside the src/ folder and run it top to bottom
   
3. The notebook prints the results tables and writes the three figures into src/.

## 3. Constraints used: 

Constraints:
- Budget: total price of stocked sets ≤ 5000.
- Pieces: total parts ≤ 48000.
- Volume: total display volume ≤ 24000.
- Minifig coverage: `y[m]` can only be 1 if at least one set containing `m` is stocked.
- Theme rule: each active theme must have between 2 and 12 of its sets stocked.

## 4. Summarized findings: 
Shelf Space is the real constraint. There should be 45 space efficient sets stocked across 5 themes, 400+ minifigures, fill 99.9% of shelf space, and still have 28% of the budget unspent. 
