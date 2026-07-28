# 🏏 IPL Cricket Matches & Player Performance Analysis

Welcome to the **IPL Cricket Matches & Player Performance Analysis** project! This repository contains a detailed data exploration and visualization of Indian Premier League (IPL) matches played between **2008 and 2020**.

The analysis is performed in the Jupyter Notebook: [ipl_analysis.ipynb](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/udemy%20projects/IPL%20analysis/ipl_analysis.ipynb).

---

## 🔍 Table of Contents
1. [Project Objectives](#-project-objectives)
2. [Datasets Used](#-datasets-used)
3. [Key Python Libraries Used](#-key-python-libraries-used)
4. [Exploratory Data Analysis (EDA) Workflow](#-exploratory-data-analysis-eda-workflow)
5. [Summary of Findings](#-summary-of-findings)
6. [Project Structure](#-project-structure)
7. [Prerequisites & Execution](#-prerequisites--execution)

---

## 🎯 Project Objectives
- **Integrate Multiple Datasets:** Load and clean ball-by-ball delivery databases alongside match-level results.
- **batsman Profile Analysis:** Focus on Virat Kohli's run distribution (runs from boundaries vs running) and dismissal styles.
- **Toss Strategy Analysis:** Evaluate how toss decisions changed over seasons and whether winning the toss yields a significant match-winning advantage.
- **Franchise Performance Metrics:** Compare matches played against wins for all teams to identify the most successful and consistent franchises.
- **Interactive Visualizations:** Build beautiful, interactive pie and bar charts using Plotly.

---

## 🗄️ Datasets Used

This project merges and analyzes two primary datasets (2008-2020):
1. **`IPL Matches 2008-2020.csv`**: Contains match-level details (venue, teams, toss decisions, winners, result margins, and Player of the Match awards).
2. **`IPL Ball-by-Ball 2008-2020.csv`**: Contains delivery-level details (batsmen, bowlers, runs scored off each delivery, and wicket information).

---

## 🛠️ Key Python Libraries Used

- **`pandas`**: Data manipulation, filtering, grouping, and merging indices.
- **`numpy`**: Scientific computing and vector operations.
- **`matplotlib.pyplot` & `seaborn`**: Plotting static graphics and grids.
- **`plotly.express` & `plotly.graph_objs`**: Rendering interactive, browser-compatible charts.

---

## 📈 Exploratory Data Analysis (EDA) Workflow

### 1. Basic Tournament Metrics
- **Matches Played:** Analyzed tournament scale (816 total matches played).
- **Venues & Teams:** Mapped 33 unique cities and 15 distinct participating teams.
- **Toss & Player Dominance:** Identified Mumbai Indians as the team winning the most tosses (106) and AB de Villiers as the player winning the most Player of the Match awards.

### 2. In-Depth Batsman Analysis: Virat Kohli
- Filtered ball-by-ball records specifically for Virat Kohli.
- Calculated the total runs scored from singles (1s), doubles (2s), triples (3s), fours (4s), and sixes (6s).
- Visualized run distribution using a Plotly Pie Chart.
- **Key Insight:** A significant portion of Kohli's runs come from strike rotation (singles and doubles) rather than just boundary boundaries, showcasing his running efficiency.
- Analyzed dismissal kinds (most commonly caught).

### 3. Toss Decisions Over Time
- Tracked captain strategies (batting first vs fielding first) across seasons.
- **Key Insight:** Chasing targets (fielding first) grew into the dominant strategy from 2016 onwards.

### 4. Toss Winner vs. Match Winner Correlation
- Calculated whether winning the toss correlates with winning the match.
- **Key Insight:** Toss winners only have a **51.2%** chance of winning the match, debunking the myth that winning the coin toss gives a major advantage.

### 5. Franchise Wins and Consistency Comparison
- Grouped matches played and wins for all 15 franchises.
- Merged the datasets and plotted a grouped bar chart using Plotly to show overall franchise success.
- **Key Insight:** Mumbai Indians and Chennai Super Kings emerged as the most successful and consistent teams.

---

## 📂 Project Structure
```text
├── ipl_analysis.ipynb             # Jupyter Notebook with logic, code comments, and Plotly charts
├── IPL Matches 2008-2020.csv      # Match-level csv dataset
├── IPL Ball-by-Ball 2008-2020.csv # Ball-level csv dataset
├── .gitignore                     # Ignored files list (Jupyter checkpoints, Python caches)
└── README.md                      # Project documentation (this file)
```

---

## ⚙️ Prerequisites & Execution

### Setup Environment
Install the required dependencies:
```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

### Running the Project
1. Run the Jupyter Notebook server:
   ```bash
   jupyter notebook
   ```
2. Open and run the cells in [ipl_analysis.ipynb](file:///c:/Users/SATYAJIT%20NAYAK/Desktop/udemy%20projects/IPL%20analysis/ipl_analysis.ipynb) to inspect datasets and visualize interactive cricket plots.
