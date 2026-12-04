# IPL Cricket Performance Analytics

An exploratory data analysis project on Indian Premier League (IPL) cricket data from 2007 to 2026. The project uses Python and data analysis libraries to explore batting, bowling, team, match, toss, and scoring trends across IPL seasons.

## Project Objectives

The goal is to identify and communicate patterns in IPL performance through data cleaning, exploratory data analysis (EDA), summary tables, and visualizations.

## Notebook

[Open the IPL Cricket Performance Analytics notebook](IPL_Cricket_Performance_Analytics_Organized.ipynb)

The notebook can be viewed directly on GitHub or opened in Google Colab.

## Analysis Covered

The notebook explores the following questions:

1. **Scoring Trends Across Seasons** – How have run rates, boundary percentages, and wicket rates changed across IPL seasons and match phases?
2. **Chasing vs Defending** – How often do teams win while chasing compared with teams defending a target?
3. **Toss Impact** – How are toss outcomes and decisions related to match results?
4. **First-Innings Score Analysis** – How do first-innings scores and defending results vary across venues and score ranges?
5. **Batter Performance by Phase** – Which batters perform strongly in the Powerplay, Middle Overs, and Death Overs?
6. **Batter Consistency Across Seasons** – Which batters combine strong scoring rates with consistency across qualifying seasons?
7. **Team Performance** – How do teams compare in overall results and season-wise win percentages?
8. **Bowler Performance by Phase** – Which bowlers take wickets, restrict scoring, and rank well across different match phases?

## Visualizations

### Scoring Trends Across Seasons

**Run Rate by Match Phase**

![IPL run rate trends by phase](Images/iplRunRateTrendsbyPhase.png)

**Boundary Percentage by Match Phase**

![IPL boundary percentage trends by phase](Images/iplBoundaryPercentageTrendsbyPhase.png)

**Wicket Rate by Match Phase**

![IPL wicket rate trends by phase](Images/iplWicketRateTrendsbyPhase.png)

### Match and Toss Analysis

**Chasing vs Defending Win Percentage by Season**

![Chasing versus defending win percentage](Images/iplChasingvsDefendingWinPercentageBySeason.png)

**Toss Winner Success Percentage by Venue**

![Toss winner success percentage by venue](Images/tossWinnerSuccessPercentagebyIPLVenue.png)

**Defending Win Percentage by Venue and First-Innings Score**

![Defending win percentage by venue and first innings score](Images/defendingWinPercentagebyVenueandFirstInningsScore.png)

### Team Performance

**Team Win Percentage Across Seasons**

![Team win percentage across seasons](Images/iplTeamWinPercentageAcrossSeasons.png)

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Dataset

The project uses IPL ball-by-ball, match-summary, and player data sourced from Kaggle:

[IPL Dataset: 2008 to 2026](https://www.kaggle.com/datasets/debabrata2050/ipl-dataset-2008-to-2026)

The dataset is not included in this repository. Download it from Kaggle and place the required CSV files in the data location expected by the notebook before running the analysis.

## How to Run

1. Clone or download this repository.
2. Download the dataset from the Kaggle link above.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Upload or place the downloaded CSV files where the notebook expects them.
5. Run the notebook cells in order.

## Important Notes

- The analysis is descriptive and identifies patterns in the available data; it does not establish cause and effect.
- Minimum sample-size filters are used in selected player and venue comparisons.
- Phase-based analysis uses Powerplay (overs 0–5), Middle Overs (overs 6–14), and Death Overs (overs 15–19).
- Results depend on the coverage and quality of the source dataset.

## Project Status

Exploratory data analysis and notebook presentation are completed. The repository is being organized for sharing.
