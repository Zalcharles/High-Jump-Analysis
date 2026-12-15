# High-Jump-Analysis# Elite High Jump Performance Analysis

A data science project exploring every men's outdoor high jump of **2.36m or higher** ever recorded, and whether an athlete's own height plays a role in how high they can jump.

## Overview

- **254 performances** by **65 athletes** from **28 countries**, spanning **1980 to 2025**
- Covers legends like Javier Sotomayor, Mutaz Essa Barshim, Bogdan Bondarenko, and Patrik Sjöberg
- Built with Python, pandas, NumPy, and Matplotlib in a Jupyter notebook

## Questions explored

1. Who are the greatest high jumpers of all time, and how often did they clear elite heights?
2. How has the elite bar (2.36m+) been cleared over time?
3. Which countries dominate the sport?
4. At what age do jumpers typically clear their best heights?
5. How rare is each elite height?
6. **Does an athlete's physical height matter?**

## Key findings

- **Javier Sotomayor's 2.45m world record (1993) has been cleared only once in history** and has stood for over 30 years. He also has the most 2.36m+ clearances of any athlete.
- **Physical height was only weakly correlated with best jump** (r = 0.14, based on 17 athletes). Once you're at the elite level, being tall doesn't predict who jumps highest.
- **Shorter jumpers were the most efficient.** Charles Austin (1.83m) and Stefan Holm (1.81m) cleared the bar about 0.56m above their own height, more than the tallest jumpers in the dataset (Patrik Sjöberg and Zhang Guowei, both 2.00m, at roughly 0.38 to 0.42m above their own height).

## Files

| File | Description |
|------|-------------|
| `high_jump_analysis.ipynb` | The full analysis notebook (code, charts, and written findings) |
| `highjump_men_outdoor.csv` | 254 elite performances: height, athlete, nationality, birth date, venue, date |
| `athlete_heights.csv` | Physical heights (in meters) for 17 athletes |

## How to run it

1. Clone or download this repository.
2. Install the requirements:
   ```
   pip install pandas numpy matplotlib jupyter
   ```
3. Open `high_jump_analysis.ipynb` in Jupyter or VS Code (with the Jupyter extension) and choose **Run All**.

Keep the notebook and both CSV files in the same folder, since the notebook reads them using relative paths.

## Data sources and limitations

- **Performance data:** all-time men's outdoor high jump list from [alltime-athletics.com](https://www.alltime-athletics.com), parsed into a structured CSV. Marks with an "A" are altitude-aided and flagged in the `altitude_aided` column.
- **Athlete heights:** taken from Wikipedia and Wikidata infoboxes.
- **Coverage:** height data exists for 17 of the 65 athletes, which together account for about 69% of the 254 jumps. These figures are not verified against official records and can vary slightly between sources, so the height correlation should be read as a suggestive result, not a definitive one.
- The dataset only includes jumps at 2.36m or higher, so it describes the elite tier, not high jumpers in general.

## Ideas for extending the project

- Add women's high jump data to compare eras and records
- Include indoor performances
- Fill in the remaining athletes' heights for a stronger analysis
- Model how long world records typically last
- Plot career trajectories (height vs. age) for athletes with many elite jumps
