# Video Game Sales Trends (1980 to 2024)

**Explored how video game releases and sales changed by genre, platform, publisher and region, and why releases dropped after 2008.**

Team project for STAT 206. Built in Python (Jupyter).

---

## Questions

- Have action and adventure games grown since 1980?
- How did the number of releases per platform change over console generations?
- Why did yearly releases fall sharply after 2008, especially around 2012?
- How do genre mixes compare between the classic dataset and 2024 data?

## Data

- `vgsales.csv` (VGChartz): game sales by platform, year, genre, publisher and region
- `vgchartz-2024.csv`: newer VGChartz data, including post-2017 and digital-era titles

The data files are not in this repo; download them from Kaggle and update the file paths in the notebook.

## Approach

- Counts of releases per year by genre and by platform
- Genre comparisons between the two datasets
- Context from console generations, the move to 3D, rising development costs, and the growth of PC gaming after Steam

## Key findings

- **Releases rose steadily from 1995 to 2008**, during the fifth and sixth console generations and the move to 3D games.
- **Releases then fell sharply**, with a major drop around 2012. The team's explanation: rising development costs, and big-budget (AAA) titles crowding out smaller releases.

## Files

| File | What it is |
|---|---|
| `STAT206-FP.ipynb` | Analysis notebook |
| `Team October Check-In.docx`, `Team October Check-In 2.docx` | Project check-ins |

## Tools

Python · pandas · matplotlib · seaborn · plotly · statsmodels
