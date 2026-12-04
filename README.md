# Exoplanet Data Analysis: Orbital Period vs Planetary Radius

A beginner-friendly data analysis project that investigates whether an observable relationship exists between an exoplanet's **orbital period** and its **planetary radius**, using confirmed-planet data downloaded directly from NASA's Exoplanet Archive.

This documentation is written as a set of instructions: follow it from top to bottom and you can reproduce the entire project in Google Colab or VS Code, then publish it on GitHub.

---

## Table of contents

1. [About this project](#1-about-this-project)
2. [Research question and hypothesis](#2-research-question-and-hypothesis)
3. [Data source and references](#3-data-source-and-references)
4. [Project files](#4-project-files)
5. [Requirements and setup](#5-requirements-and-setup)
6. [Step-by-step analysis](#6-step-by-step-analysis)
7. [How to interpret each output](#7-how-to-interpret-each-output)
8. [Results from the example run](#8-results-from-the-example-run)
9. [Limitations](#9-limitations)
10. [Conclusion](#10-conclusion)
11. [How to run the project](#11-how-to-run-the-project)
12. [How to publish on GitHub](#12-how-to-publish-on-github)
13. [Suggested repository structure](#13-suggested-repository-structure)
14. [References and acknowledgement](#14-references-and-acknowledgement)

---

## 1. About this project

An **exoplanet** is a planet that orbits a star beyond our Solar System. Two measurements are central to this investigation:

| Measurement | Unit | Column name |
| --- | --- | --- |
| Orbital period: the time a planet takes to complete one orbit around its host star | days | `pl_orbper` |
| Planetary radius: the planet's radius compared with Earth's radius | Earth radii | `pl_rade` |

The project downloads the data directly from the archive, cleans the relevant columns, explores the distributions, calculates correlations, and creates graphs. It is an **observational analysis**, not an experiment, so a relationship does not demonstrate that orbital period causes a planet to have a particular radius.

**Important:** the dataset is live and can change as NASA updates measurements and confirms new planets. The exact number of rows and the statistical results may differ when you run this on another date. Record the date you run it and use the results printed by your own run in your final report.

---

## 2. Research question and hypothesis

**Research question:** Is there an observable relationship between an exoplanet's orbital period and its planetary radius?

- **Null hypothesis (H0):** There is no monotonic association between orbital period and planetary radius in the analysed sample.
- **Alternative hypothesis (H1):** There is a monotonic association between orbital period and planetary radius in the analysed sample.

**Spearman's rank correlation** is the main correlation measure, because exoplanet measurements are highly skewed and a straight-line relationship should not be assumed. **Pearson correlation** is reported as a supplementary measure.

---

## 3. Data source and references

The data come from the **NASA Exoplanet Archive, Planetary Systems Composite Parameters (`pscomppars`) table**, one row per planet, retrieved through the archive's TAP service (an SQL-like query interface).

> **Note on retired tables:** NASA retired the older Confirmed Planets, Extended Planet Parameters, and Composite Parameters tables in April 2021. Some older documentation pages now display the notice: *"This table has been retired and is no longer being updated. Please use the Planetary Systems (PS) or Planetary System Composite Parameters (PSCompPars) Tables for the most current data, and refer to the documentation for data column definitions."* This project already queries the current `pscomppars` table, so the code needs no change; the up-to-date links are listed below.

NASA documentation defines `pl_orbper` as orbital period in days and `pl_rade` as planetary radius in Earth radii. The query requests the planet name, these two measurements, and their limit flags. Only rows with positive orbital periods and radii, and with limit flags indicating measured values (`0`), are retrieved. This avoids treating upper or lower limits as ordinary measured values.

---

## 4. Project files

- `Exoplanet_Orbital_Period_vs_Radius.ipynb` — the complete Colab/Jupyter notebook with explanations, code, graphs, statistical analysis, limitations, and conclusion.
- `README.md` — this guide.
- `images/` — graphs produced by the documented run.
- `data/` — the cleaned dataset and summary CSVs from the documented run.

When you run the notebook, it also creates (or overwrites):

- `cleaned_exoplanet_data.csv`
- `exoplanet_period_group_summary.csv`
- `correlation_results.csv`

---

## 5. Requirements and setup

### Libraries used

| Library | Purpose |
| --- | --- |
| **pandas** | Loads and organises tabular data into a DataFrame |
| **NumPy** | Supports numerical calculations and bin definitions |
| **Matplotlib** | Creates graphs |
| **Seaborn** | Helps create statistical visualisations (styling) |
| **SciPy** | Calculates statistical correlations and their p-values |
| **requests** | Sends the web request to download the NASA table |
| **io** | Lets pandas read the downloaded CSV data from memory |
| **datetime** | Records when the dataset was retrieved |

### Option A: Google Colab (no installation)

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook** and upload `Exoplanet_Orbital_Period_vs_Radius.ipynb`.
3. Run the notebook from top to bottom with **Runtime → Run all** (or run each cell with its play button).
4. If a library is reported missing, install it in a separate cell with `!pip install package-name`.
5. The download cell needs an internet connection.
6. When finished, download the notebook with **File → Download → Download .ipynb** so the code, outputs, and graphs stay together.

### Option B: VS Code (local Python)

1. Install [Python](https://www.python.org/downloads/) and [VS Code](https://code.visualstudio.com/), then add the **Python** and **Jupyter** extensions.
2. Create a project folder and place the notebook (or create a new `.ipynb` file) inside it.
3. In a terminal, install the libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy requests
```

4. Open the notebook and run each cell in order with the run button (or `Shift+Enter`).
5. The CSV files listed above are written to the same folder.

---

## 6. Step-by-step analysis

Each step below matches a notebook section: first the explanation, then the code to run.

### Step 1: Import the libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import requests
from io import StringIO
from scipy.stats import spearmanr, pearsonr
from datetime import datetime, timezone

sns.set_theme(style="whitegrid")
pd.set_option("display.max_columns", None)

print("Libraries imported successfully.")
```

### Step 2: Download the dataset from NASA

The TAP service allows data to be requested using an SQL-like query. The query selects only the columns needed rather than downloading every available measurement. The `where` conditions keep planets with positive values and measured (not limit-only) periods and radii; `order by` sorts by orbital period.

```python
query = """
select pl_name, pl_orbper, pl_rade, pl_orbperlim, pl_radelim
from pscomppars
where pl_orbper is not null
  and pl_rade is not null
  and pl_orbper > 0
  and pl_rade > 0
  and pl_orbperlim = 0
  and pl_radelim = 0
order by pl_orbper
"""

url = "https://exoplanetarchive.ipac.caltech.edu/TAP/sync"
response = requests.get(
    url,
    params={"query": query, "format": "csv"},
    timeout=120
)
response.raise_for_status()

df_raw = pd.read_csv(StringIO(response.text))
retrieval_date = datetime.now(timezone.utc).strftime("%Y-%m-%d")

print("Dataset downloaded successfully.")
print("Date retrieved (UTC):", retrieval_date)
print("Rows and columns:", df_raw.shape)
df_raw.head()
```

### Step 3: Understand the dataset

Before cleaning, inspect the number of records, column names, data types, and missing values. The analysis focuses on three fields:

| Column | Meaning | Why it is needed |
| --- | --- | --- |
| `pl_name` | Exoplanet name | Identifies each planet |
| `pl_orbper` | Orbital period in days | Independent variable |
| `pl_rade` | Planetary radius in Earth radii | Dependent variable being compared |

The two limit-flag columns were included only to filter the data; they are not used in the correlation calculation.

```python
print("First five rows:")
display(df_raw.head())

print("\nDataset information:")
df_raw.info()

print("\nMissing values in each column:")
display(df_raw.isna().sum())

print("\nSummary statistics before final cleaning:")
display(df_raw[["pl_orbper", "pl_rade"]].describe())
```

*(In VS Code, replace `display(x)` with `print(x)` if the `display` function is not available.)*

### Step 4: Clean and prepare the data

Cleaning is necessary because missing, invalid, or repeated records can distort statistics and graphs. The steps are:

1. Keep only the planet name, orbital period, and radius columns.
2. Convert the two measurement columns to numeric values (unconvertible values become missing, `NaN`).
3. Remove rows missing a planet name or either measurement.
4. Remove duplicate planet records.
5. Retain only positive orbital periods and radii.
6. Keep the values as reported by NASA; **no arbitrary outlier removal** is performed.

**Why not remove extreme values?** Some planets genuinely have very long orbital periods or large radii. Removing them just because they look unusual could remove real astronomical information. Instead, the graphs use logarithmic axes where appropriate to make the wide range easier to inspect.

```python
# Keep only the columns needed for the research question
df = df_raw[["pl_name", "pl_orbper", "pl_rade"]].copy()

# Ensure measurements are numeric
df["pl_orbper"] = pd.to_numeric(df["pl_orbper"], errors="coerce")
df["pl_rade"] = pd.to_numeric(df["pl_rade"], errors="coerce")

# Remove incomplete and duplicate records
rows_before = len(df)
df = df.dropna(subset=["pl_name", "pl_orbper", "pl_rade"])
df = df.drop_duplicates(subset=["pl_name"])

# Remove physically invalid values for this analysis
df = df[(df["pl_orbper"] > 0) & (df["pl_rade"] > 0)].copy()

rows_after = len(df)
removed = rows_before - rows_after

print("Rows before final cleaning:", rows_before)
print("Rows after final cleaning:", rows_after)
print("Rows removed during cleaning:", removed)
print("Remaining missing values:")
display(df.isna().sum())
display(df.head())
```

### Step 5: Descriptive statistics

| Statistic | What it shows |
| --- | --- |
| Mean | Arithmetic average; strongly affected by extreme values |
| Median | Middle value after sorting; often more representative for skewed astronomical data |
| Standard deviation | How spread out values are around the mean |
| Minimum / maximum | The range of recorded measurements |

Orbital periods and planetary radii use different units, so their numerical values must not be compared directly.

```python
summary = df[["pl_orbper", "pl_rade"]].describe().T
summary["median"] = df[["pl_orbper", "pl_rade"]].median()
display(summary)

print("Number of unique planets analysed:", df["pl_name"].nunique())
```

### Step 6: Explore the distributions (histograms)

A histogram shows how frequently values occur within intervals. Logarithmic horizontal axes are used because both variables cover broad ranges; a log scale spaces powers of ten more evenly and does not change the underlying measurements.

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

axes[0].hist(df["pl_orbper"], bins=40, edgecolor="black")
axes[0].set_xscale("log")
axes[0].set_title("Distribution of Exoplanet Orbital Periods")
axes[0].set_xlabel("Orbital period (days, log scale)")
axes[0].set_ylabel("Number of planets")

axes[1].hist(df["pl_rade"], bins=40, edgecolor="black")
axes[1].set_xscale("log")
axes[1].set_title("Distribution of Exoplanet Radii")
axes[1].set_xlabel("Planetary radius (Earth radii, log scale)")
axes[1].set_ylabel("Number of planets")

plt.tight_layout()
plt.show()
```

### Step 7: Scatter plot, orbital period vs planetary radius

A scatter plot displays each planet as one point and is the main visual check for whether two numerical variables move together. Both axes use logarithmic scales because the measurements span several orders of magnitude.

```python
plt.figure(figsize=(10, 7))
plt.scatter(df["pl_orbper"], df["pl_rade"], alpha=0.55, s=22)
plt.xscale("log")
plt.yscale("log")
plt.title("Exoplanet Orbital Period vs Planetary Radius")
plt.xlabel("Orbital period (days, log scale)")
plt.ylabel("Planetary radius (Earth radii, log scale)")
plt.tight_layout()
plt.show()
```

### Step 8: Correlation analysis

Two measures are calculated:

- **Pearson correlation (r):** strength of a **linear** relationship.
- **Spearman rank correlation (rho):** whether one variable tends to increase or decrease as the other increases, based on ranks; it can detect **monotonic** patterns that are not linear.

Spearman is the main measure because the data are skewed and the relationship may not be linear. A **p-value** is also reported: a small p-value (often below 0.05) is evidence against the null hypothesis under the test assumptions. It does not measure the importance of a relationship, and large datasets can produce small p-values for weak correlations.

```python
spearman_rho, spearman_p = spearmanr(df["pl_orbper"], df["pl_rade"])
pearson_r, pearson_p = pearsonr(df["pl_orbper"], df["pl_rade"])

print(f"Spearman correlation (rho): {spearman_rho:.4f}")
print(f"Spearman p-value: {spearman_p:.6g}")
print()
print(f"Pearson correlation (r): {pearson_r:.4f}")
print(f"Pearson p-value: {pearson_p:.6g}")

if spearman_p < 0.05:
    print("\nAt the 0.05 significance level, the Spearman result is statistically significant.")
else:
    print("\nAt the 0.05 significance level, the Spearman result is not statistically significant.")
```

### Step 9: Compare typical radius across orbital-period groups

Planets are grouped into orbital-period ranges (chosen for descriptive comparison, not strict physical categories). The **median** radius is used because it is less affected by unusually large planets than the mean.

```python
period_bins = [0, 10, 100, 1000, np.inf]
period_labels = ["0-10 days", "10-100 days", "100-1,000 days", "Over 1,000 days"]

df["period_group"] = pd.cut(
    df["pl_orbper"],
    bins=period_bins,
    labels=period_labels,
    right=False
)

group_summary = (
    df.groupby("period_group", observed=False)
      .agg(
          planet_count=("pl_name", "count"),
          median_radius=("pl_rade", "median"),
          mean_radius=("pl_rade", "mean")
      )
      .reset_index()
)

display(group_summary)
```

```python
plt.figure(figsize=(10, 6))
plt.bar(group_summary["period_group"].astype(str),
        group_summary["median_radius"],
        edgecolor="black")
plt.yscale("log")
plt.title("Median Planetary Radius by Orbital-Period Group")
plt.xlabel("Orbital-period group")
plt.ylabel("Median radius (Earth radii, log scale)")
plt.tight_layout()
plt.show()
```

### Step 10: Export the cleaned dataset and results

```python
df.to_csv("cleaned_exoplanet_data.csv", index=False)
group_summary.to_csv("exoplanet_period_group_summary.csv", index=False)

results = pd.DataFrame({
    "measure": ["number_of_planets", "spearman_rho", "spearman_p_value",
                "pearson_r", "pearson_p_value", "retrieval_date_utc"],
    "value": [len(df), spearman_rho, spearman_p, pearson_r, pearson_p, retrieval_date]
})
results.to_csv("correlation_results.csv", index=False)

print("Files saved:")
print("- cleaned_exoplanet_data.csv")
print("- exoplanet_period_group_summary.csv")
print("- correlation_results.csv")
display(results)
```

---

## 7. How to interpret each output

### Histograms (Step 6)

Describe where most planets are concentrated and whether either distribution has a long tail. Compare the mean and median: a large difference indicates that a small number of extreme values influence the mean. **Do not write that the data are normally distributed unless the shape of the histogram supports that conclusion.**

### Scatter plot (Step 7)

Look for:

- **Direction:** does the cloud of points generally rise, fall, or show no clear direction?
- **Strength:** are points tightly grouped around a pattern, or widely scattered?
- **Clusters:** are there dense groups of planets in particular regions?
- **Outliers:** are there planets far from the main concentration?

A broad scatter does not necessarily mean there is no relationship; it may indicate that orbital period alone is not enough to explain planetary radius.

### Correlations (Step 8)

Use the sign and magnitude of Spearman's rho:

- **Positive:** larger orbital periods tend to be associated with larger radii.
- **Negative:** larger orbital periods tend to be associated with smaller radii.
- **Near zero:** little evidence of a monotonic association.

The closer the absolute value is to 1, the stronger the monotonic association. **Do not interpret correlation as causation.** Planet formation, host-star properties, orbital migration, and observational selection effects may all influence the population.

### Grouped comparison (Step 9)

State which group has the largest and smallest median radius and consider the number of planets in each group; a median based on a small group is less stable than one based on many planets. Grouping simplifies the data and hides variation within each group, so it should support, not replace, the scatter plot and correlation analysis.

---

## 8. Results from the example run

Results below come from the documented run of this notebook, retrieved from the archive on **2026-12-04 (UTC)**. Because the archive is live, **your run may produce slightly different numbers**; always report your own output and your retrieval date.

### Correlation results

| Measure | Value |
| --- | --- |
| Number of planets after cleaning | 6,064 unique exoplanets |
| Spearman rho | 0.304203 |
| Spearman p-value | 5.04 x 10^-130 (reported as 0.0 in the notebook output due to floating-point rounding) |
| Pearson r | 0.019261 |
| Pearson p-value | 0.133695 |
| Retrieval date (UTC) | 2026-12-04 |

### Descriptive statistics

| Statistic | Orbital period (days) | Planetary radius (Earth radii) |
| --- | --- | --- |
| Count | 6,064 | 6,064 |
| Mean | approx. 70,598 | 5.54 |
| Median | 10.62 | 2.75 |

The means are far larger than the medians for both variables, which indicates **right-skewed** distributions influenced by extreme values.

### Graphs from the run

**Distribution of orbital periods and planetary radii** (log-scale histograms). Most planets cluster at short orbital periods (the first bar groups everything below about 1 day) and small radii; the radius distribution peaks around 1 to 3 Earth radii with a second bump near 11 to 13 Earth radii (sub-Jovian planets).

![Distribution of exoplanet orbital periods and radii](images/orbital_period_histogram.png)

**Orbital period vs planetary radius** (log-log scatter). A dense cloud of small, short-period planets dominates the plot, with a visible horizontal band of planets near 12 Earth radii spanning a wide range of periods.

![Exoplanet orbital period vs planetary radius scatter plot](images/orbital_period_vs_radius.png)

### Orbital-period group summary

| Period group | Planet count | Median radius (Earth radii) | Mean radius (Earth radii) |
| --- | --- | --- | --- |
| 0-10 days | 2,925 | 2.35 | 5.17 |
| 10-100 days | 2,143 | 2.58 | 3.52 |
| 100-1,000 days | 614 | 12.50 | 9.87 |
| Over 1,000 days | 382 | 12.80 | 12.69 |

![Median planetary radius by orbital-period group](images/median_radius_by_period_group.png)

### How to read these results

- **Spearman (0.3042, p approx. 5.04 x 10^-130):** statistically significant at the 0.05 level, indicating a **weak positive monotonic association**. This is evidence against the null hypothesis of no monotonic association.
- **Pearson (0.0193, p = 0.133695):** not statistically significant at the 0.05 level, so there is almost no evidence of a **linear** relationship.
- **Grouped comparison:** the median radius stays around 2.4 to 2.6 Earth radii for planets with periods under 100 days, then jumps to roughly 12.5 Earth radii for planets with periods over 100 days. Longer-period planets in this sample are typically much larger, consistent with the weak positive monotonic association.
- Taken together: a weak positive association may exist, but there is no strong evidence of a linear relationship between orbital period and planetary radius.

| Information | Status | Value |
| --- | --- | --- |
| Number of planets after cleaning | Available | 6,061 unique exoplanets |
| Descriptive statistics | Available | Orbital period: mean approx. 70,631 days vs median 10.61 days. Planetary radius: mean 5.54 vs median 2.75 Earth radii |
| Spearman correlation | Available | rho = 0.3038, p-value approx. 1.30 x 10^-129 |
| Pearson correlation | Available | r = 0.0193, p-value = 0.133558 |
| Orbital-period group summary | Run the notebook | Printed in Step 9 of your run |
| Graph images | Run the notebook | Produced by Steps 6, 7, and 9 of your run |

How to read this table:

- The means are far larger than the medians for both variables, which indicates **right-skewed** distributions influenced by extreme values.
- **Spearman (0.3038, p approx. 1.30 x 10^-129):** statistically significant at the 0.05 level, indicating a **weak positive monotonic association**. This is evidence against the null hypothesis of no monotonic association.
- **Pearson (0.0193, p = 0.133558):** not statistically significant at the 0.05 level, so there is almost no evidence of a **linear** relationship.
- Taken together: a weak positive association may exist, but there is no strong evidence of a linear relationship between orbital period and planetary radius.

---

## 9. Limitations

1. **Detection bias:** discovery methods do not detect every type of planet equally well. For example, transit surveys are more sensitive to planets that pass in front of their stars and can favour short-period planets.
2. **Incomplete measurements:** only planets with positive, measured (not limit-only) values for both variables are included, which reduces the sample.
3. **Changing database:** NASA updates the archive as new planets are confirmed and measurements are revised, so results can change over time.
4. **Different planetary systems:** planets orbit stars with different masses and properties; orbital period alone does not describe the full orbital environment.
5. **Correlation is not causation:** this project can identify statistical patterns but cannot establish why a pattern exists.
6. **Measurement uncertainty:** this beginner-level analysis does not weight planets by their measurement uncertainties.
7. **Only two variables considered:** planetary mass, composition, temperature, and host-star characteristics may also influence planetary radius.

These limitations mean conclusions should be restricted to the available sample rather than generalised to every exoplanet in the galaxy.

---

## 10. Conclusion

The purpose of this project was to investigate whether an observable relationship exists between the orbital period of an exoplanet and its planetary radius using data obtained from the NASA Exoplanet Archive. A total of 6,064 unique exoplanets were included in the analysis (retrieved 2026-12-04).

The descriptive statistics revealed considerable variation in both variables. The mean orbital period was approximately 70,598 days, compared to a median of 10.62 days. Similarly, the mean planetary radius was 5.54 Earth radii, while the median was 2.75 Earth radii. The differences between the means and medians suggest that both distributions are right-skewed and influenced by extreme values.

The scatter plot showed a large concentration of planets with relatively short orbital periods and smaller planetary radii. However, the data points were widely distributed, with no obvious straight-line pattern. This suggested that orbital period alone may not be sufficient to explain differences in planetary radius.

The correlation tests provided further evidence. The Pearson correlation coefficient was 0.0193, with a p-value of 0.133695. This indicated almost no linear relationship between the two variables, and the result was not statistically significant at the 0.05 level. In contrast, the Spearman correlation coefficient was 0.3042, with a p-value of approximately 5.04 x 10^-130. This indicated a weak but statistically significant positive monotonic association.

Based on these findings, the null hypothesis of no monotonic association can be rejected for the Spearman test. However, the Pearson test does not provide sufficient evidence to reject the null hypothesis of no linear correlation. Therefore, the results suggest that a weak positive association may exist, but there is no strong evidence of a linear relationship between orbital period and planetary radius.

One limitation of this investigation is that it considers only two planetary properties. Other factors, such as planetary mass, composition, temperature and the characteristics of the host star, may also influence planetary radius. Furthermore, the dataset contains extreme values that affect the distributions and statistical calculations.

Overall, this project demonstrated how a large astronomical dataset can be collected, cleaned, organised and analysed using Python. It also showed the importance of using different statistical methods rather than relying on a single graph or correlation coefficient. The findings suggest that orbital period and planetary radius have a weak positive monotonic association, but that orbital period alone cannot explain the variation in the sizes of exoplanets.

---

## 11. How to run the project

### In Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. **File → Upload notebook** and upload `Exoplanet_Orbital_Period_vs_Radius.ipynb`.
3. **Runtime → Run all**, or run each cell with its play button.
4. Read the explanations and inspect the outputs after each section.
5. Complete the conclusion with the actual values produced by your run.
6. **File → Download → Download .ipynb** to keep the code, outputs, and graphs together.

### In VS Code

1. Install Python and the Python + Jupyter VS Code extensions.
2. Run `pip install pandas numpy matplotlib seaborn scipy requests`.
3. Open the notebook and run every cell top to bottom.
4. Record the retrieval date printed in Step 2 and use your own printed results.

---

## 12. How to publish on GitHub

1. Go to [GitHub](https://github.com/) and sign in or create an account.
2. Click the **+** icon in the top-right corner and choose **New repository**.
3. Name it `exoplanet-orbital-period-analysis`.
4. Add the description: `A beginner data analysis project exploring the relationship between exoplanet orbital period and planetary radius using NASA Exoplanet Archive data.`
5. Choose **Public** (visible to others) or **Private** (restricted).
6. Tick **Add a README file** only if you want GitHub to create one automatically; if it does, replace its contents with this README.
7. Click **Create repository**.
8. In the repository, select **Add file → Upload files**.
9. Upload `Exoplanet_Orbital_Period_vs_Radius.ipynb` and this `README.md`.
10. If you have run the notebook and want to include the outputs, upload the three CSV files it creates too. These files are generated from the live archive; include the retrieval date in your project notes.
11. Scroll down and click **Commit changes**.

You can return to the repository from any computer by signing in to GitHub. To continue working, download the notebook from the repository or open it in Colab.

---

## 13. Suggested repository structure

```text
exoplanet-orbital-period-analysis/
│
├── README.md
├── Exoplanet_Orbital_Period_vs_Radius.ipynb
│
├── data/
│   ├── cleaned_exoplanet_data.csv
│   ├── exoplanet_period_group_summary.csv
│   └── correlation_results.csv
│
└── images/
    ├── orbital_period_histogram.png
    ├── median_radius_by_period_group.png
    └── orbital_period_vs_radius.png
```

The `data` and `images` folders in this project are already populated with the outputs of the documented run. If you re-run the notebook, replace them with your own outputs so the repository always matches your retrieval date. You can also create folders directly on GitHub using **Add file → Create new file**, entering a path such as `data/README.md`, and committing it, then upload your files into the matching folders.

---

## 14. References and acknowledgement

> **Archive note:** some older NASA Exoplanet Archive documentation pages (for the retired Confirmed Planets and Composite Parameters tables) now carry this notice: *"This table has been retired and is no longer being updated. Please use the Planetary Systems (PS) or Planetary System Composite Parameters (PSCompPars) Tables for the most current data, and refer to the documentation for data column definitions."* The current links are listed below.

1. NASA Exoplanet Archive, Planetary Systems Composite Parameters table and data services: <https://exoplanetarchive.ipac.caltech.edu/>
2. Planetary Systems (PS) interactive table: <https://exoplanetarchive.ipac.caltech.edu/cgi-bin/TblView/nph-tblView?app=ExoTbls&config=PS>
3. Planetary Systems Composite Parameters (PSCompPars) interactive table: <https://exoplanetarchive.ipac.caltech.edu/cgi-bin/TblView/nph-tblView?app=ExoTbls&config=PSCompPars>
4. Planetary Systems and Planetary Systems Composite Parameters Data Column Definitions: <https://exoplanetarchive.ipac.caltech.edu/docs/API_TD_columns.html>
5. TAP (Table Access Protocol) User Guide: <https://exoplanetarchive.ipac.caltech.edu/docs/TAP/usingTAP.html>
6. Developing a More Integrated NASA Exoplanet Archive (details on the retired and new tables): <https://exoplanetarchive.ipac.caltech.edu/docs/transition.html>
7. NASA Exoplanet Archive data/service DOI: `10.26133/NEA1`

When using archive data in a project, acknowledge the NASA Exoplanet Archive and include the DOI above. Data obtained from the NASA Exoplanet Archive.
