# Reports

## 1. Introduction

Parkinson’s disease (PD) is a progressive neurodegenerative disorder that affects motor function, coordination, and speech. Because symptoms gradually worsen over time, consistent monitoring is crucial for evaluating disease progression and treatment response. Traditional in-person assessments are often subjective and limited in frequency due to clinical and logistical constraints. As a result, researchers have turned toward remote, data-driven methods that can track symptoms continuously and objectively. Among these emerging approaches, voice analysis has shown strong potential: speech reflects fine motor control, vocal cord stability, and respiratory function, all of which are commonly impaired in individuals with Parkinson’s disease.

The Parkinson’s Telemonitoring Dataset provides a rich opportunity to study these patterns quantitatively. It contains biomedical voice measurements collected from 42 patients diagnosed with early-stage Parkinson’s disease. Each participant was monitored remotely for approximately six months, generating nearly 5,900 recordings. For every session, a telemonitoring device automatically extracted a set of acoustic features that describe small fluctuations in voice frequency and amplitude. These include measures of jitter (cycle-to-cycle frequency variation), shimmer (cycle-to-cycle amplitude variation), harmonic-to-noise ratios, and advanced nonlinear measures such as RPDE, DFA, and PPE, which capture irregularities and long-term dependencies in vocal patterns. Alongside these acoustic metrics, two clinical scores — motor_UPDRS and total_UPDRS — quantify each patient’s motor impairment and overall symptom severity according to a standardized neurological scale.

The dataset originates from the UCI Machine Learning Repository (Little et al., 2009), where it was introduced as part of a study demonstrating that simple speech recordings could serve as non-invasive indicators of Parkinson’s progression. It is particularly valuable because it captures repeated measures for each individual, allowing both cross-sectional and longitudinal analysis of how voice features evolve over time. This structure enables investigation not only of differences between patients but also of within-subject variability which is a critical aspect of understanding how Parkinson’s symptoms fluctuate day to day.

The main goal of this project is to explore and visualize the dataset through a comprehensive exploratory data analysis (EDA) process. By applying data abstraction and visualization techniques, the analysis seeks to uncover relationships between voice features and disease severity, assess which vocal attributes are most stable or unstable across sessions, and identify potential patterns that could inform future modeling or diagnostic tools. The emphasis is on generating interpretable, evidence-driven insights rather than predictive outcomes.

The intended audience for this work includes medical researchers, data scientists, and health-technology professionals interested in digital biomarkers and telemonitoring. The findings contribute to the broader understanding of how everyday data such as speech can reflect complex neurological conditions. More broadly, this project demonstrates the value of reproducible, transparent EDA practices in health data science, where clarity of visual evidence is essential for bridging clinical knowledge and computational insight. By examining patterns of variability and association in this dataset, we move closer to understanding how subtle acoustic changes in the human voice can reveal meaningful indicators of neurological health.

## 2. About the Data

### Parkinson’s Telemonitoring Dataset – Variable Description

#### 1. Basic Subject Info
- **subject#** – ID of the patient; the same number can appear many times because the person was recorded on multiple days.
- **age** – Age of the patient in years.
- **sex** – Biological sex, encoded as a binary variable (0 = male, 1 = female).
- **test_time** – Time (in days) since that patient’s first recording; shows progression for that person.

#### 2. Clinical Targets
- **motor_UPDRS** – Motor part of the Unified Parkinson’s Disease Rating Scale. Higher = worse motor symptoms.
- **total_UPDRS** – Overall/total UPDRS score for that time point. Higher = worse overall condition.

#### 3. Voice Stability – Jitter (frequency variation)
These measure how much the **pitch period** changes from one vibration cycle to the next.
- **Jitter(%)** – Percent change in pitch period from cycle to cycle.
- **Jitter(Abs)** – Same idea but in seconds (absolute time).
- **Jitter:RAP** – Jitter averaged over 3 neighboring cycles; smoother, short-term measure.
- **Jitter:PPQ5** – Jitter averaged over 5 cycles; a slightly longer smoothing.
- **Jitter:DDP** – Another short-term jitter form (often ≈ 3 × RAP).

#### 4. Voice Stability – Shimmer (amplitude variation)
These measure how much the **loudness/amplitude** changes from cycle to cycle.
- **Shimmer** – Percent change in amplitude from cycle to cycle.
- **Shimmer(dB)** – Same as above but expressed in decibels.
- **Shimmer:APQ3** – Amplitude changes averaged over 3 cycles.
- **Shimmer:APQ5** – Amplitude changes averaged over 5 cycles.
- **Shimmer:APQ11** – Amplitude changes averaged over 11 cycles (more smoothed).
- **Shimmer:DDA** – Another short-term shimmer form (often ≈ 3 × APQ3).

<p align="center"> <img src="../images/Jitter-Shimmer-Graph.png" width="500"> </p> <p align="center"><em>Figure:</em> Visualization of jitter (frequency variation) and shimmer (amplitude variation) in voice cycles.</p>


#### 5. Noise / Harmonicity
- **NHR** (Noise-to-Harmonics Ratio) – How much noise there is compared to the clean, harmonic part of the voice. Higher = noisier voice.
- **HNR** (Harmonics-to-Noise Ratio) – Opposite view: how strong the clean part is compared to noise. Higher = cleaner voice.

#### 6. Advanced / “Hard” Features

These three variables capture **deeper patterns** in voice variation, as Parkinson’s disease can cause not only basic instability but also more irregular changes over time.

##### 6.1 RPDE (Recurrence Period Density Entropy)
- **Purpose*:** Measures how regularly the voice cycles repeat over time.
- It looks for repeating patterns (regular/irregular) in the voice signal.
- If cycles repeat nicely → more regular → **lower** RPDE.
- If cycles are irregular and don’t repeat well → **higher** RPDE.

##### 6.2 DFA (Detrended Fluctuation Analysis)
- **Purpose:** Assesses how voice fluctuations behave over longer time scales, capturing whether variations are random or follow an underlying trend.
- Healthy voices show stable, correlated patterns; Parkinson’s voices often show altered or irregular fluctuations.

##### 6.3 PPE (Pitch Period Entropy)
- **Purpose:** an advanced form of Jitter that measure both the magnitude and irregularity of pitch from one cycle to the next
- If pitch is steady → low entropy → good.
- If pitch keeps changing unpredictably → high entropy → common in disordered speech.

---
### Data Abstraction

| Attribute Name                                                                 | Attribute Type                | Data Semantics                                                                      | Cardinality      |
|--------------------------------------------------------------------------------|--------------------------------|--------------------------------------------------------------------------------------|------------------|
| subject#                                                                       | Categorical (nominal)         | Unique ID for each patient; same ID appears multiple times across sessions          | 42 patients      |
| age                                                                            | Quantitative (continuous)     | Patient age in years                                                                 | 23 (from 36 to 85)     |
| sex                                                                            | Categorical (binary)          | Biological sex, encoded as 0 = male, 1 = female                                      | 2                |
| test_time                                                                      | Quantitative (continuous)     | Days since patient’s first recording; captures session/progression order             | -4.262500-215.49        |
| motor_UPDRS                                                                   | Quantitative (continuous)     | Motor component of UPDRS; higher = worse motor symptoms                              | 5.037700-39.511           |
| total_UPDRS                                                                   | Quantitative (continuous)     | Overall UPDRS score at that session; higher = worse overall condition                |7-54           |
| Jitter(%), Jitter(Abs), Jitter:RAP, Jitter:PPQ5, Jitter:DDP                    | Quantitative (continuous)     | Cycle-to-cycle frequency (pitch period) variation in the vocal signal                | ~0–0.17   |
| Shimmer, Shimmer(dB), Shimmer:APQ3, Shimmer:APQ5, Shimmer:APQ11, Shimmer:DDA   | Quantitative (continuous)     | Cycle-to-cycle amplitude (loudness) variation in the vocal signal                    | ~0–2.107    |
| NHR (Noise-to-Harmonics Ratio)                                                 | Quantitative (continuous)     | Amount of noise relative to harmonic (periodic) energy in the voice                  | ~0.0002-0.748           |
| HNR (Harmonics-to-Noise Ratio)                                                 | Quantitative (continuous)     | Amount of harmonic energy relative to noise; higher = cleaner voice                  | ~1.65-37.875           |
| RPDE (Recurrence Period Density Entropy)                                      | Quantitative (continuous)     | How regularly vocal cycles repeat; lower = more regular, higher = more irregular     | ~0.151-0.966         |
| DFA (Detrended Fluctuation Analysis)                                          | Quantitative (continuous)     | Long-range correlation in vocal fluctuations across time scales                      | ~0.514-0.865         |
| PPE (Pitch Period Entropy)                                                    | Quantitative (continuous)     | Advanced pitch variability measure; captures magnitude and irregularity of pitch     | ~0.022-0.731           |

---

### Exploratory Data Analysis

#### Drishti Aggarwal's EDA
[EDA Notebook (Drishti)](../analysis/Drishti/analysis1.ipynb)

---

#### Jibek Dzhunusova's EDA
[EDA Notebook (Jibek)](../analysis/Jibek/analysis2.ipynb)


---
#### Rohan Agarwal's EDA
[EDA Notebook (Rohan)](../analysis/Rohan/analysis3.ipynb)


---
#### Zhanerke Zhumash's EDA
[EDA Notebook (Zhanerke)](../analysis/Zhanerke/analysis4.ipynb)

---

## Focus of Inquiry

### Drishti Aggarwal

#### Inquiry Theme: How do combinations of vocal irregularity features relate to motor severity in Parkinson’s speech performance?

**Analytic Question 1:**
Does higher amplitude variability, combined with higher Noise-to-Harmonics Ratio (NHR), correspond to higher Motor Severity Scores, and does Pitch Period Entropy (PPE) strengthen this relationship?

#### Task Abstraction
Task 1: Correlate- Plot Amplitude Variability vs NHR, color by Motor Severity, size by PPE
Task 2: Create an interactive scatterplot of Amplitude Variability vs Noise-to-Harmonics Ratio, colored by Motor Severity.
Allow users to brush-select a region of the scatterplot. On selection, a side bar chart updates, showing the count of Low / Medium / High severity speakers in the selected region.

**Analytic Question 2:**
Does having a higher level of vocal noise (Noise-to-Harmonics Ratio, NHR, and Harmonics-to-Noise Ratio, HNR) consistently correspond to higher Motor Severity Scores?

#### Task Abstraction
Task 1 Filter: 3 boxplots to show how the severity score distribution changes with the change in noise levels from low -> medium -> high. 
Task 2: Compute derived value: Log transform HNR and see the linear relationship it has with motor severity score. 

**Analytic Question 3:**
Does Signal Predictability change how vocal irregularity relates to Motor Severity?

#### Task Abstraction
Task 1: Correlate: Compare the relationship strength (slope) between high and low signal predictability groups. 
Task 2: Filter and Compare: A Signal Predictability slider to filter the dataset and update the scatterplot, so users can observe how the relationship changes across the predictability range.

---

### Jibek Dzhunusova

#### Inquiry Theme: Investigating How Voice Biomarkers Vary Over Time, within Patients, and across patients

**Analytic Question 1:** How do Jitter and Shimmer change over time for each patient, and how do these temporal patterns differ between patients?

#### Task Abstraction
*Task 1:* Compare Trends — Examine and compare the temporal trajectories of Jitter(%) and Shimmer(dB) across sessions for selected patients. 
*Task 2:* Filter — Select specific patients to isolate their time-series patterns and reveal differences in stability vs. fluctuation.
*Task 3:* Identify Anomalies — Detect unusually high spikes or irregular shifts that may indicate periods of worsening vocal instability.

**Analytic Question 2:** What does the distribution and frequency of UPDRS or voice-feature values reveal about the variability of each patient’s condition?

#### Task Abstraction
*Task 1:* Summarize Distribution — Visualize the spread, density, and common value ranges of UPDRS or voice features for each patient.
*Task 2:* Compare Variability — Brush-select patients from other views to compare how variability differs between them.
*Task 3:* Retrieve Frequency Values — Examine how often specific UPDRS or feature values occur to assess consistency vs. instability.

**Analytic Question 3:** 3. How do patients differ in severity, recording frequency, and voice biomarkers, and what patterns appear when we compare selected patients?

#### Task Abstraction
*Task 1:* Task 1: Correlate — Compare relationships between UPDRS, DFA, and recording frequency to identify global patterns across patients.
*Task 2:* Filter and Highlight — Brush on one scatterplot to highlight the same patients in the paired plot, enabling cross-measure comparison.
*Task 3:* Cluster by Attributes — Use point size (age group) and location to visually detect subgroups or clusters of patients with similar profiles.

---
### Rohan Agarwal

#### Inquiry Theme: Voice Biomarkers and Parkinson's Disease Progression

**Analytic Question 1:** Temporal Disease Progression: How do voice features change over time in relation to UPDRS severity progression?

This question examines whether voice instability (measured by Jitter and Shimmer) increases as Parkinson's symptoms worsen over time. If voice features track disease progression, they could serve as continuous monitoring tools between clinical visits.

#### Task Abstraction

1. Compute Derived Value: Calculate per-subject slopes (ΔUPDRS/Δtime, ΔShimmer/Δtime, ΔJitter/Δtime) to quantify individual progression rates over the study period.

2. Correlate: Assess whether voice feature slopes correlate with UPDRS slopes across subjects - i.e., do patients whose voices deteriorate faster also show faster clinical decline?

3. Filter: Enable selection of individual subjects to examine their specific trajectories, allowing detailed inspection of progression patterns.

4. Characterize Distribution: Understand the distribution of progression rates across the patient population to identify "fast progressors," "stable patients," and potential "improvers."

Attributes Used: subject#, test_time, motor_UPDRS, total_UPDRS, Jitter(%), Shimmer(dB)

**Analytic Question 2:** Demographic Influences: Do age and sex influence the relationship between voice instability and disease severity?

This question investigates whether demographic factors moderate the voice-severity relationship. Understanding demographic effects is crucial for developing personalized voice-based monitoring systems that account for natural voice variation across age and sex.

#### Task Abstraction

1. Characterize Distribution: Compare distributions of voice features (Jitter, Shimmer, HNR) across different age groups and between sexes to identify baseline differences.

2. Correlate: Compute correlation strength between voice features and UPDRS scores separately for males vs. females and across age groups to determine if relationships differ by demographics.

3. Determine Range: Show the spread (min-max, interquartile range) of voice features within each demographic group to understand variability.

4. Filter: Isolate specific demographic subgroups (e.g., "males over 70") to enable focused comparison and pattern detection within homogeneous populations.

Attributes Used: age, sex, Jitter(%), Shimmer(dB), HNR, total_UPDRS, motor_UPDRS


**Analytic Question 3:** Voice Feature Clustering: Do voice feature patterns reveal natural patient groupings aligned with disease severity?

This question explores whether multivariate combinations of voice features form distinct clusters corresponding to mild, moderate, and severe PD. Identifying such patterns could enable automated severity classification from voice recordings alone.

#### Task Abstraction
1. Cluster: Apply Principal Component Analysis (PCA) to reduce 6 voice features to 2 principal components, revealing natural groupings of similar voice profiles in the data.

2. Correlate: Assess inter-correlations among voice features to understand which features are redundant vs. complementary, informing future feature selection.

3. Find Anomalies: Identify outlier observations with unusual voice patterns that don't fit the typical mild/moderate/severe progression, potentially indicating measurement errors or atypical disease presentations.

4. Compute Derived Value: Create severity bands (Low < 25, Mid 25-35, High > 35 on total_UPDRS) and calculate PC1/PC2 scores to enable visualization of cluster-severity alignment.

Attributes Used: Jitter(%), Shimmer(dB), NHR, HNR, RPDE, PPE, total_UPDRS, motor_UPDRS

---
### Zhanerke Zhumash


#### Inquiry Theme: Temporal evolution of acoustic biomarkers and their relationship with Parkinson’s disease severity
This analysis focuses on identifying early signals of disease progression by examining how vocal features such as HNR, PPE, and RPDE evolve over time and interact with motor and total UPDRS scores. 

**Analytic Question 1:** Which vocal features are most associated with symptom severity (motor_UPDRS and total_UPDRS)? 
This question examines which specific voice features (such as HNR, RPDE, and PPE) have the strongest statistical relationship with Parkinson’s symptom severity, measured by motor and total UPDRS scores. Identifying which acoustic characteristics most closely reflect disease severity helps isolate reliable digital biomarkers for non-invasive monitoring.
#### Task Abstraction
1. Correlate: Compute pairwise correlations between each acoustic feature (e.g., HNR, RPDE, PPE) and UPDRS scores to identify which are most strongly linked to symptom severity.
2. Compare: Create a summary bar chart comparing correlation strengths across features to determine which voice metrics best capture disease severity.

**Analytic Question 2:** How do key acoustic features such as HNR, RPDE, and PPE change over time within each subject? 

This question explores how key acoustic features evolve over time within each subject, revealing how vocal stability and irregularity change as the disease progresses. Tracking within-subject patterns highlights whether subtle vocal changes come before clinical worsening.



#### Task Abstraction
1. Characterize Distribution/Trend: Plot line graphs of each feature against test_time for every subject, overlaying UPDRS scores to observe parallel or leading changes.
2. Filter: Focus on early monitoring periods (e.g., first 50 days) to explore whether fluctuations in voice features precede severity increases.

**Analytic Question 3:** Are there recurring or periodic patterns in voice variability that could signal early Parkinson’s progression?

This question explores whether recurring or periodic patterns appear in vocal irregularity features such as PPE and RPDE across time. Identifying cyclical or repeating fluctuations can uncover underlying rhythms in symptom progression. Recognizing these temporal patterns may lead to more accurate forecasting of symptom changes.
#### Task Abstraction
1. Aggregate: Compute daily and monthly averages for PPE and RPDE to smooth the data and reveal cyclical trends across subjects.
2. Characterize: Generate a heatmap to visualize these temporal fluctuations and examine whether peaks and troughs align with changes in UPDRS scores.



---

## 4. Preliminary Sketches (~250 - 500 words)

### Drishti Aggarwal

**Analytic Question 1:** Does higher amplitude variability, combined with higher Noise-to-Harmonics Ratio (NHR), correspond to higher Motor Severity Scores, and does Pitch Period Entropy (PPE) strengthen this relationship?

*Task 1 (Correlate):* Scatterplot of Amplitude Variability (x) vs NHR (y), with Motor Severity encoded by color and PPE encoded by point size to observe how multiple irregularity features jointly relate to severity.
![IMG_0602](https://github.com/user-attachments/assets/b2ce365b-89cd-4763-bdaf-c6d4f3d26000)

*Task 2 (Characterize Distribution):* An interactive brush on this scatterplot highlights a region of points, and a linked bar chart displays the count of Low / Medium / High severity cases in the selected subregion.
![IMG_0603](https://github.com/user-attachments/assets/ddc599d7-0d9b-4b03-894c-4bce49c557cc)

**Critique:**
Task 1 presents multi-feature relationships and Task 2 allows the exploration of how severity shifts across the space of the feature. The main challenge is avoiding visual overload when color and size encodings overlap and in the interactive highlighting, a guided explanation can be useful. 


**Analytic Question 2:** Does having a higher level of vocal noise (Noise-to-Harmonics Ratio, NHR, and Harmonics-to-Noise Ratio, HNR) consistently correspond to higher Motor Severity Scores?

*Task 1 (Filter + Compare):* Boxplots of Motor Severity across Low / Medium / High noise groups (quantile-based) compare how severity shifts as noise increases.
![IMG_0604](https://github.com/user-attachments/assets/a90febc1-632b-4393-be54-bb7b59d2f5a7)

*Task 2 (Compute Derived Value):* A scatterplot of log(HNR) vs Motor Severity reduces the skew and helps reveal clearer linear patterns.
![IMG_0605](https://github.com/user-attachments/assets/c25a810b-340f-445a-b999-8abc34fa8d7d)

**Critical Analysis:**
A limitation is that grouping a continuous variable may simplify patterns, however, it gives clarity on broad directional trends effectively.

**Analytic Question 3:** Does Signal Predictability change how vocal irregularity relates to Motor Severity?

*Task 1 (Correlate):* Side-by-side scatterplots of Amplitude Variability vs Motor Severity for Low vs High Signal Predictability groups compare relationship strength through slopes..
![IMG_0606](https://github.com/user-attachments/assets/d3e3f0dc-ceb8-40eb-a831-d73a034f059e)

*Task 2 (Filter + Compare, Interactive):* A Signal Predictability slider filters the dataset and updates the scatterplot, allowing users to observe how the relationship evolves across the predictability range.
![IMG_0607](https://github.com/user-attachments/assets/4675f69a-ad73-4120-afc8-29dd0f261757)

---

### Jibek Dzhunusova
**Analytic Question 1:** Which voice features are most stable or unstable across sessions?

![IMG_7EC51A854351-1](https://github.com/user-attachments/assets/0b394858-cf9b-4982-bb21-d872745315bd)

**Critique:**

Task 1 quantifies variability effectively, but with many continuous features, interpretation can become dense. Task 2’s sorted bar chart conveys which features are most and least stable at a glance, though smaller differences between features may be hard to distinguish without confidence intervals. Task 3’s temporal plots illustrate instability patterns over time clearly, but showing multiple subjects can lead to overlapping lines and visual clutter. Adding smoothing or focusing on a few representative cases could enhance readability.

**Analytic Question 2:** Do patients with more variable voice features tend to have higher average UPDRS scores?

![JPEG image-406A-AFE2-20-0](https://github.com/user-attachments/assets/37a4fbe2-2be6-415c-ac91-8f1a3151e591)

**Critique:**

Task 1 effectively summarizes each patient’s overall voice variability, giving a clear quantitative basis for comparison. Task 2’s scatter plot with a regression line illustrates the general relationship between variability and UPDRS severity well, though subtle nonlinear patterns may be overlooked. Task 3’s grouped boxplots provide a simple comparison of severity levels across variability groups, but visual overlap and small sample differences between bins may reduce interpretive precision.

**Analytic Question 3:** Are there subtypes of patients based on their voice variability patterns?

![IMG_9F5483E83FFC-1](https://github.com/user-attachments/assets/2e31b994-bf68-4c14-94a9-36c4104bd12e)


**Critique:**

Task 1 identifies patient subtypes effectively by summarizing voice variability across features, though visual overlap in the scatter plot can make cluster boundaries unclear. Task 2’s heatmap communicates how features differ between clusters well but may lose detail if too many features are shown at once. Task 3’s bar chart clearly compares mean UPDRS across clusters, linking voice-based subtypes to symptom severity, though with few clusters, differences may appear overstated without error bars or variance indicators.

---

### Rohan Agarwal

**Critical Analysis**

*Analytic Question 1 — Critique of Low-Fi Sketches*
How do voice features change over time in relation to UPDRS progression?

Sketch A shows both UPDRS and voice features over time, but it becomes messy and hard to compare across subjects. Sketch B reduces each subject to a point using slopes, making it very clear whether faster voice deterioration matches faster UPDRS progression. Sketch C shows how many patients progress at different rates, but does not link voice features to UPDRS. Sketch B answers the question best because it shows the direct relationship between voice change and disease progression.
<img width="616" height="498" alt="Screenshot 2025-11-09 at 6 37 55 PM" src="https://github.com/user-attachments/assets/7d842e3d-33d5-4287-92e7-c33167cdd498" />
<img width="620" height="297" alt="Screenshot 2025-11-09 at 6 38 01 PM" src="https://github.com/user-attachments/assets/0d4c48ec-c2c8-4082-9192-f22c958d7c3e" />

*Analytic Question 2 — Critique of Low-Fi Sketches*
Do age and sex influence the relationship between voice instability and disease severity?

Sketch A shows differences between males and females, but not how voice features relate to UPDRS. Sketch B shows correlation strength by group, but is difficult to read and lacks the actual data points. Sketch C shows age group patterns, but again does not connect them back to disease severity. The medium-fidelity sketch was chosen because it shows age, sex, and severity together in one view, making the relationship easy to interpret.
<img width="597" height="433" alt="Screenshot 2025-11-09 at 6 42 17 PM" src="https://github.com/user-attachments/assets/afc2b341-a15c-4833-9375-8ce491940236" />


*Analytic Question 3 — Critique of Low-Fi Sketches*
Do voice feature patterns reveal natural patient groups based on disease severity?

Sketch A shows clusters, but does not explain why the groups form. Sketch B helps explain feature relationships, but tells nothing about patient groupings. Sketch C highlights outliers, but not cluster structure. The medium-fidelity sketch was chosen because it shows clusters, severity levels, and feature strength at the same time, making the result clear and useful.
<img width="625" height="385" alt="Screenshot 2025-11-09 at 6 42 45 PM" src="https://github.com/user-attachments/assets/bfc792c6-8880-4393-bb89-b420c6b12ed0" />


---
### Zhanerke Zhumash
- **EDA Notebook (Zhanerke)**: [EDA Notebook (Zhanerke)](https://github.com/your-repo/path/to/analysis4.ipynb)
**Analytic Question 1:** Which vocal features are most associated with symptom severity (motor_UPDRS and total_UPDRS)? 
![746359EB-C6D9-4169-B61B-E218D80C26D7](https://github.com/user-attachments/assets/b3f0e30f-c777-4caa-8d67-ec312bb86210)

Critical Analysis:
The scatterplots show strong associations between certain voice features and UPDRS, but overlapping points hide subtle trends.
The bar chart provides a clean ranking, though it flattens inter-subject variation and ignores nonlinear effects.


**Analytic Question 2:** How do key acoustic features such as HNR, RPDE, and PPE change over time within each subject? 
![JPEG image-4831-B3BB-CB-0](https://github.com/user-attachments/assets/c28d6a90-9018-482d-b990-6a133df89a15)

Critical Analysis:
Sketch 1 for Task 1 captures within-subject variability and reveals that certain features, like RPDE and PPE, show steady upward trends as the disease progresses. However, overlapping subject lines make the visualization cluttered.

Sketch 2 combines Task 2 and Task 3, where they narrow the scope down to early time windows and adds valuable interpretability by aggregating data by subject and time respectively. Task 2 narrows the scope to early time windows, effectively highlighting potential leading fluctuations before severity increases, though focusing on too few days may miss long-term trends.



**Analytic Question 3:** Are there recurring or periodic patterns in voice variability that could signal early Parkinson’s progression?

![JPEG image-4ECC-A299-E5-0](https://github.com/user-attachments/assets/2fcc8587-f38b-4fbc-a881-729b9ce55356)
![D9DC132E-3A77-42DD-B20F-9600B6BF733B](https://github.com/user-attachments/assets/a5dd8f96-a725-4c7c-9a7d-18766bf72ba2)

Critical Analysis:
Sketch 1 for task 1 (aggregate) adds valuable interpretability by aggregating data by subject and time intervals, reducing noise and exposing general temporal patterns.  However, the choice of time interval for aggregation can influence overgeneralization of the trend.

Sketch 2 for task 2 (Characterize) 
The heatmap effectively captures how voice variability (through different variables) fluctuates across subjects and over time, revealing potential synchronized peaks that align with disease progression. Its color intensity helps identify periods of instability that may come before UPDRS increases. This offers us an insight into population-level temporal patterns. However, differences in color scaling and dense gradients can reduce clarity. For this reason, I am expecting to do multiple normalizations and aggregation by certain social groups for accurate interpretation.



---

## Next Steps (~250 words)


1. Implement selected visualizations in Altair
   - Turn the 3 analytic questions into actual views (stability ranking, variability vs UPDRS scatter, clustering/PCA view).
   - Make sure each view uses tidy data (grouped by subject or feature as needed).
   - Keep code modular so teammates can add their view without breaking others.

2. Add interactivity + filtering
   - Add basic controls: dropdown to select feature, slider to select variability range, and subject filter.
   - Link two views at least once (e.g., click on unstable feature → show its time series for a subject).
   - Keep interactions lightweight so they work in the final dashboard.

3. Do deeper statistical checks

- For Q2: calculate correlation between voice variability and UPDRS, show the number in the dashboard.
- For Q3: after clustering, compute average UPDRS per cluster to justify that the clusters are meaningful.
- Document assumptions (grouped by subject, aggregated over sessions) so the TA can follow.

4. Refine based on PM2 feedback

- Fix labeling, axis titles, and units (esp. for jitter/shimmer).
- Remove any views that don’t directly answer one of the 3 analytic questions.

5. Assemble a cohesive dashboard/layout

- Arrange views so it tells a story:
  1. feature-level (stability)
  2. patient-level (variability vs UPDRS)
  3. group-level (clusters).

- Add short text blocks explaining what to look at in each section.
- Keep visual style consistent (same color scheme, fonts, background).

6. Prepare presentation/demo assets

- Script 1–2 minutes per analytic question: “what we asked → what we did → what we found.”
- Take screenshots/gifs of interactive parts in case live demo lags.
- Divide speaking parts later once everyone knows which viz they own.












