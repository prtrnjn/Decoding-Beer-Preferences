# 🍺 Decoding Beer Preferences: A Data-Driven Analysis of Beer Reviews 

## Project Overview

With thousands of breweries competing on flavor, style, and reputation, **consumer reviews have become a powerful signal of quality**.  
This project analyzes a large-scale beer review dataset to understand **what truly drives beer ratings** — moving beyond simple averages to uncover patterns in **sensory perception, alcohol strength (ABV), brewery behavior, reviewer dynamics, and long-term trends**.

Using **Exploratory Data Analysis (EDA)** and **statistical correlation tests**, the analysis translates subjective opinions into **clear, data-backed insights** that breweries, product teams, and analysts can act on.

---

## 1. Problem Statement

Despite the abundance of online beer reviews, breweries often struggle to translate consumer opinions into actionable insights.

This project addresses the following questions:

- Which sensory attributes (taste, aroma, appearance, palate) most influence overall beer ratings?
- Do stronger beers (higher ABV) actually receive better reviews?
- Which breweries and beer styles consistently perform well?
- How do reviewer behavior and review volume affect ratings?
- How have beer strength, ratings, and consumer preferences evolved over time?

The goal is to bridge the gap between **subjective taste** and **measurable quality**.

---

## 2. Data & Preparation

Dataset contains beer reviews spanning **1998–2012**

**Key features:**

  - Sensory ratings: taste, aroma, appearance, palate, overall
  - Beer attributes: style, category, ABV
  - Brewery identifiers and reviewer metadata

  **Data Loading:** 

The dataset is provided as a compressed `.tar.bz2` file and is loaded directly into pandas without manual extraction. This keeps storage efficient and ensures the analysis remains reproducible across environments.

### Missing Value Assessment

![](/images/missing_value.png)

- Initial inspection suggested a relationship between missing reviewer names and missing ABV values
- Further analysis showed **no meaningful dependency**
- Overall missingness most closely follows **MCAR (Missing Completely at Random)**, with minor MAR tendencies

This ensured that correlation tests and EDA results remain reliable.

---

## 3. Exploratory Data Analysis

The EDA phase explores the dataset from multiple angles before formal statistical testing.  
Key perspectives include alcohol strength, sensory ratings, brewery behavior, reviewer activity, and time-based trends.

---

### 3.1. Beer Strength & Brewery Performance

#### 3.1.1 Strongest Beers by Brewery

Analysis identifies breweries producing the highest-ABV beers, highlighting niche producers focused on extreme styles.

| beer_brewerId | median_abv |
|---------------|------------|
| 736           | 14.0       |
| 5562          | 13.2       |
| 6513          | 13.0       |
| 36            | 13.0       |
| 2830          | 12.0       |

#### 3.1.2 Relationship Between ABV and Overall Rating

- Spearman correlation between ABV and overall rating:  
  **ρ = 0.203, p < 0.001**
- Relationship is statistically significant but **weak**
- Ratings increase slightly up to **moderate-high ABV (16–24%)**, then decline
- Differences across ABV ranges are **small (< 0.5 points)**

**Insight:**  
Stronger beers receive marginally higher ratings, but alcohol strength explains **very little** of the variation in perceived quality.

![](images/avb_vs_rating.png)

**Segment Analysis:** Correlations can hide trends, so grouping helps visualize differences

![](images/abv_groups_vs_rating.png)


- Ratings rise slightly for **moderate-ABV beers (16–24%)** and decline for very high-ABV beers.
- Overall differences are **small (< 0.5 points)**.
- ABV has a **weak positive correlation** with ratings (**Spearman ρ = 0.20, p < 0.001**).

**Takeaway:** Alcohol strength has **limited influence** on perceived beer quality.

#### 3.1.3  Top Brewery with the most unique beers produced

|  | beer_brewerId | beer_styles |
|-------|---------------|-------------|
| 0     | 1548          | 83          |
| 1     | 1177          | 65          |
| 2     | 5318          | 59          |
| 3     | 35            | 57          |
| 4     | 3185          | 56          |
| 5     | 1628          | 55          |

There too many fine-grained categories with  104+ beer styles. Grouping beer styles into broader parent categories (e.g., Ale, Lager, Stout, IPA, Porter, Wheat, etc.), will make your analysis much clearer and more interpretable 

| Beer Category | Count  |
|---------------|--------|
| Ale           | 158079 |
| Other         | 100212 |
| IPA           | 77684  |
| Stout         | 62647  |
| Lager         | 37452  |
| Porter        | 24131  |
| Bock          | 19032  |
| Wheat Beer    | 15359  |
| Barleywine    | 13950  |
| Pilsener      | 10932  |
| Strong Ale    | 4819   |
| Sour Beer     | 4563   |

#### 3.1.3(a)  How good are there top brewers? 

**Discovering High rating - low variance breweries**

![](images/high_performing_breweries.png)

**Insight:**

- **Large breweries (100+ beers)** show **higher, more consistent ratings**, indicating strong quality control at scale.  
- **Smaller breweries (<100 beers)** have **more variable ratings**, often reflecting experimentation or growing pains.  
- **Brewery 1177** stands out with **high average ratings (>4.2)** and **low variability (<0.55)**, signaling a strong balance of **innovation and reliability**.

#### 3.1.3(b)  Do these top brewers and beer style
**Discovering if the top brewers make good beer across all styles or have they perfected only a certain style??** 

![](images/beer_categorty_vs_top_brewer_heatmap.png)

**Insight:**

- Breweries such as **1177**, **14**, and **610** maintain consistently high ratings across categories, showing broad quality and versatility. Others, like **395** and **4146**, show more category-specific weaknesses.  
- Top performers like **Brewery 1177** demonstrate excellence across multiple styles, while others appear more specialized in specific beer categories.

### 2. Popular Beers and its ABV Distrubution
#### 2.1 Top Beer Styles
 
This box plot is intentionally limited to the **most popular beer styles** rather than all available styles. Including every style would introduce heavy noise, making comparisons harder to interpret. By focusing on top styles, the visualization highlights **consumer exposure** and **market relevance**.

![](images/abv_distribution_of_popular_beers.png)

**Insight:**

- **Clear strength tiers:** High-ABV styles (Barleywine, Imperial Stout, Belgian Strong Ale) center around **10–12%**, while lighter styles (Lagers, Witbiers, Hefeweizens) cluster at **4–5%**.
- **More experimentation at the top:** Strong beers show **wider ABV variation**, whereas lighter styles remain consistent.
- **Balanced craft styles:** Porters and Amber Ales typically fall in the **5–8%** range, balancing strength and drinkability.
- **Mass-market stability:** Lagers and Wheat Beers have **narrow ABV ranges**, reflecting standardization and preference for lighter beers.

#### 2.2 Top Beer Categories

To build on the style-level box plot, a **violin plot of ABV by popular beer category** was created to examine alcohol strength at a higher aggregation level.  
This helps validate whether the patterns observed across individual styles also hold when beers are grouped into broader categories.

![](images/beer_category_abv_violin_plot.png)

- Beer categories show **distinct ABV patterns**-  **Strong Ales** and **Barleywines** dominate the high end, while **Lagers**, **Wheat**, and **Sour Beers** remain lighter in alcohol content.  
- The **Bock** category displays an **unusually wide ABV range**, likely due to style diversity or outlier entries in the dataset.

### 3. Sensory Rating Analysis

#### 3.1 Sensory Rating by Beer Category

The grouped bar chart compares **average sensory ratings across beer categories**, allowing a side-by-side view of how taste, aroma, appearance, and palate contribute to overall perception.

![](images/sensory_rating_vs_beer_category.png)

- Average sensory ratings remain **fairly consistent across categories**, mostly ranging between **3.7 and 4.1** on a 5-point scale.  
- **Stouts, Sour Beers, and Barleywines** slightly outperform other styles, especially in **taste and aroma**, while **Lagers** and **Pilseners** score slightly lower. 


#### 3.2 What drives the rating?

![](images/corr_heatmap_rating_vs_sensory.png)

Beyond a category-level averages, a **correlation heatmap** was used to quantify how each sensory attribute contributes to the overall rating.

The results show that **aroma has the strongest influence** on overall perception (**r = 0.78**), followed by **taste (r = 0.69)** and **palate (r = 0.60)**.  
In contrast, **appearance shows the weakest relationship** (**r = 0.48**), reinforcing the earlier observation that visual appeal alone does not drive high ratings.

Taken together with the sensory averages, this confirms a consistent pattern: while appearance and mouthfeel score well across categories, **flavor-driven attributes — especially aroma — are what truly differentiate highly rated beers**.

### 4. Review Behavior Analytics
#### 4.1  Review Score Distribution
**Overall behavior of reviewers** plot examines how **review scores are spread across the dataset**.  This view provides a baseline of **rating tendencies and bias**, helping contextualize later analyses on popularity, consistency, and variability in reviewer behavior.

![](images/review_score_distribution.png)

#### 4.2 Do beers with more review tend to have higher or lower rating?

To understand whether **popularity influences perceived quality**, this analysis examines the relationship between the **number of reviews a beer receives** and its **average overall rating**. The goal is to assess if increasing review volume simply reflects audience size rather than underlying quality.

A **Spearman correlation** test (ρ = 0.047, p < 0.001) shows a **very weak positive relationship** between the number of reviews and the average overall rating.  
While statistically significant due to the large sample size, the effect is **practically negligible**. This suggests that beers with more reviews do **not** receive higher ratings; instead, increased review volume mainly leads to **rating stabilization around the mean**.

![](images/no_of_reviews_vs_overall_rating.png)

#### 4.3 Top 10 Reviewers and their ratings

To assess whether **highly active reviewers introduce systematic bias**, this analysis focuses on the **top 10 reviewers by review count** and compares the **average scores they assign**.  


|      | revie_profileName     | no_of_reviews |
|------|-------------------|-------------------|
| 0    | northyorksammy    | 1858              |
| 1    | mikesgroove       | 1403              |
| 2    | BuckeyeNation     | 1298              |
| 3    | womencantsail     | 1238              |
| 4    | Phyl21ca          | 1164              |
| 5    | ChainGangGuy      | 1155              |
| 6    | Thorpe429         | 1042              |
| 7    | brentk56          | 1026              |
| 8    | NeroFiddled       | 1012              |
| 9    | feloniousmonk     | 1008              |

The goal is to understand whether frequent reviewers tend to be harsher, more generous, or broadly aligned with the overall rating behavior observed in the dataset.

![](images/reviews_of_top_10_reviewers.png)

**Key Insights:**
- Despite large differences in review volume, the **average scores given by top reviewers cluster closely** (roughly between 3.3 and 4.0).
- Highly active reviewers do **not exhibit extreme scoring behavior**, suggesting consistency rather than bias.
- The average score from top reviewers (~3.75) aligns well with the **overall rating distribution**, reinforcing the reliability of frequent contributors.

### 5. Time Series Analysis

#### 5.1 ABV Trend Over the Years

Plot shows how the **median alcohol content (ABV)** evolved across major beer categories between 1998 and 2012.

![](images/abv_trend.png)

**Key Insights:**

- **Overall Trend:** Most beer styles show a gradual **increase in ABV**, indicating a shift toward stronger beers during the 2000s, likely driven by the craft beer movement.  
- **Rising Categories:** **Stout**, **Ale**, and **IPA** display noticeable growth, with median ABV climbing from ~5–6% to around 8–10%.  
- **Stable Categories:** **Lager**, **Pilsener**, and **Wheat Beer** remain steady near 4–5%, reflecting consistent production of lighter, sessionable beers.  
- **High but Steady:** **Barleywine**, **Strong Ale**, and **Bock** maintain high ABV levels  with little change over time.  
- **Irregular Categories:** **Other** and **Sour Beer** show early volatility but stabilize in later years. 
- **Clear market shift:** The period from 1998–2012 reflects a shift toward stronger, high-ABV craft styles, while traditional lighter beers remained stable for mainstream consumers.

#### 5.2 Review Rating Trend

Chart tracks how average ratings for **Appearance**, **Palate**, **Taste**, and **Aroma** have changed over time.

![](images/review_rating_trend.png)

**Key Insights:**

- **Early Spike (1998–2000):** All review attributes peaked around 2000, especially **Aroma**, which reached above 4.2  
- **Post-2000 Dip:** Ratings dropped noticeably between 2001–2003, possibly reflecting a broader and more critical reviewing base as the number of reviews increased.  
- **Stabilization Phase:** After 2004, all attributes stabilized between **3.7 and 3.9**, showing consistency in reviewer perceptions.  
- **Attribute Comparison:** **Aroma** and **Taste** consistently score higher than **Palate** and **Appearance**, suggesting that sensory appeal and flavor drive most of the positive perception.
- **Rating Convergence:** Ratings have become more **consistent and balanced overtime**, across all attributes, reflecting a maturing review community and stabilized consumer expectations in the craft beer market.

#### 5.3 Favorability of certain beers

The heatmap tracks **average beer ratings by category over time**, providing a longitudinal view of how consumer perception evolved from 1998 to 2012.  It helps distinguish **early-reviewer behavior** from more mature rating patterns, while highlighting which beer categories consistently perform well and how rating standards stabilized 

![](images/average_rating_vs_beer_cartegory_heatmap.png)

**Key Insights:**

- Ratings were **higher before 2001 (~ 4.2 to 4.5)** but dropped and stabilized around **3.8–4.0** afterward, suggesting reviewers became more balanced over time.  
- **Stout, Barleywine, and Strong Ale** consistently scored higher than other categories, while **Lager** remained lower (~3.23  to 3.5).  
- Overall, ratings became **more consistent across styles** after the early 2000s, reflecting a maturing and more standardized review culture.

#### 5.4 Rating Variability

The following chart shows the yearly trend in average overall beer ratings along with their variation (with 1 standard deviation).

![](images/rating_variability_over_the_years.png)

**Key Insights:**

- **Early Peak (1999–2000):** Ratings peaked around 2000, averaging close to 4.1, possibly due to fewer reviews and early enthusiasm from beer enthusiasts.  
- **Post-2001 Decline:** After 2001, the average rating dropped slightly and then stabilized.
- **Consistency Over Time:** The standard deviation bands remains nearly the same, post 2004, suggesting diverse opinions among reviewers but overall rating stability across years.   
- **Rating Stabilization:** Beer ratings stabilized after the early 2000s, showing that as the number of reviews grew, evaluations became more consistent and less extreme.

- A **Spearman correlation** test (rho = –0.029, p = 0.919) shows **no monotonic trend** in rating variability over the years.  
- The **spread of reviewer opinions** has remained stable, suggesting reviewers were neither becoming more consistent nor more polarized.  

#### 5.5 Number of Beers REviewed Over the Years

![](images/no_of_beer_reviewed.png)

**Key Insights:**

- The number of unique beers reviewed increased **sharply after 2001**, showing rapid growth in beer variety.  
- Reviews peaked around **2011**, reaching close to 9,000 unique beers, before dropping in 2012.
- The trend reflects the **expansion of the craft beer industry** and increasing participation in online beer reviews during the 2000s.

## 4. Key Takeaway

### Beer Strength & Brewery Performance
- Stronger beers (higher ABV) show a **weak positive correlation** with ratings (rho = 0.20, p < 0.001) - slightly higher scores but minimal real-world impact.  
- **Moderately strong beers (16–24% ABV)** receive the highest ratings, indicating that balance and flavor matter more than alcohol content.  
- **Large breweries** producing 100+ beers tend to achieve **more consistent ratings**, while smaller ones show higher variability.  
- **Brewery 1177** stands out with both **high average ratings (>4.2)** and **low variability (<0.55)** - combining innovation with reliability.  
- **IPAs, Stouts, and Ales** remain the most favored styles, while **Lagers** and **Barleywines** rate lower overall.  



### Beer ABV Distribution
- Beer styles are **clearly stratified by alcohol strength**: high-ABV styles (Barleywine, Imperial Stout) dominate at 10–12%, while lighter styles (Lager, Wheat, Hefeweizen) cluster near 4–5%.  
- **Stronger beers** show greater ABV variability - reflecting experimentation - while **lighter styles** remain standardized.  
- The **Bock** category shows unusually wide ABV spread, likely due to sub-style diversity or outliers.



### Sensory Rating Analysis
- Average sensory ratings are **consistent** across categories (3.7 to 4.1).  
- **Aroma (r = 0.78)** and **Taste (r = 0.69)** are the strongest predictors of overall rating, highlighting **flavor and aroma** as key drivers of perception.  
- **Appearance (r = 0.48)** has the weakest correlation, showing visual aspects influence ratings the least.  
- **Stouts, Sour Beers, and Barleywines** outperform other styles on sensory appeal.



### Reviewer Behavior
- **Number of reviews** has almost **no meaningful correlation** with ratings (rho = 0.047, p < 0.001).  
- Popular beers do **not necessarily score higher** — their ratings simply **stabilize around the mean** with more reviews.  
- Review activity surged after 2001, peaking in 2011, aligning with the rise of the **craft beer movement**.



### Time Series Trends (1998–2012)
- **ABV levels increased** steadily across most styles, reflecting a shift toward stronger craft beers.  
- **Stout**, **Ale**, and **IPA** saw the biggest ABV growth, while **Lager** and **Pilsener** stayed consistent.  
- **Ratings peaked around 2000**, then **stabilized** near 3.8–3.9 after 2004.  
- **Variability in ratings** remained stable (rho = –0.029, p = 0.919), suggesting reviewers became more consistent.  
- **Number of beers reviewed** rose dramatically, peaking in 2011, mirroring global craft beer expansion.

## 5. Conclusion

This analysis reveals that while **alcohol strength** has a limited influence on ratings, **sensory satisfaction - in partical, aroma and taste -** drives most of the consumer preference.  

Over time, both **brewers and reviewers** have matured:
- Breweries improved consistency and quality control.  
- Reviewers became more balanced and objective in scoring.  
- The market shifted toward **stronger, flavor-forward craft beers**, reflecting evolving consumer expectations.

In short, **flavor quality matters more than potency** - and breweries that maintain variety and reliability, like **Brewery 1177**, earn the highest long-term consumer trust.

## 6. Tools & Technologies Used

- **Python pandas** – data manipulation and aggregation  
- **NumPy** – numerical operations and statistical calculations  
- **Matplotlib, Seaborn** -  visualizations (box plots, violin plots, heatmaps) 
- **Missingno** – data cleaning
- **Statistical Methods** – Spearman correlation for non-parametric relationship analysis  

