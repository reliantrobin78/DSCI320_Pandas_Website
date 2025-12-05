## Parkinson's Disease Voice Telemonitoring Dataset

### Audience
 
The intended audience for this dashboard includes medical researchers, data scientists, and health-technology professionals working with digital biomarkers and telemonitoring systems. This phase of the project is designed for users who are comfortable with interactive data visualizations and want to explore how acoustic voice features relate to Parkinson's disease severity. Because the dashboard uses linked brushing, programmatic filtering, and coordinated multiple views, it is also suitable for a data-science audience interested in multivariate visual analysis.

### Dataset

The dataset comes from a longitudinal Parkinson's telemonitoring study and contains approximately **5,900 sustained vowel recordings** from **42 patients**\. A telemonitoring device automatically extracted a set of acoustic features that quantify variability in frequency, amplitude, and harmonics-to-noise balance.
Each recording is paired with a motor severity score measured during the same clinical session.
The dataset includes:

- frequency variability (pitch-related measures)
- amplitude variability (loudness-based instability)
- harmonics-to-noise ratios (a proxy for voice quality and vocal fold stability)
- jitter, shimmer, and other fine-grained perturbation metrics
- speaker-level demographics such as gender and ID
- clinical motor severity scores collected on the same day

These acoustic features capture subtle changes in vocal stability that can reflect underlying neuromotor control. In this phase of the analysis, the focus is not prediction but **exploration of how these voice features shift across different levels of Parkinson's motor severity**.

### General Takeaways



## Project Goal

The primary objective for the initial stage of analysis is not focused on prediction but on **understanding and characterizing the relationships** between these acoustic markers and varying levels of Parkinson's motor severity. The goal is to determine **how these acoustic features behave** across the spectrum of the clinical motor severity score.

# Drishti Aggarwal
## Inquiry Theme Statement

My overall theme explored how various vocal irregularity features such as pitch variability, amplitude variability, signal predictability, and noise–harmonics balance relate to motor severity in individuals with Parkinson’s disease. Across my views, I examined whether certain acoustic patterns tend to appear in patients with higher or lower motor severity scores, and how these patterns vary across demographic factors like sex and age.

---

### View 1  
## Directional View: Voice Irregularity Features and Motor Severity Score
<img width="898" height="565" alt="Screenshot 2025-12-04 at 5 16 59 PM" src="https://github.com/user-attachments/assets/7f564bac-3d4f-4896-a1a8-c85a123dbde9" />

**What questions does this view answer?**
- How does motor severity score vary with different dimensions of voice irregularity, specifically amplitude variability and harmonics-to-noise ratio?
- Do participants with higher motor severity tend to show higher variability in amplitude, pitch, or noise harmonics ratio?
- Within user-selected regions of interest, how does the distribution of motor severity change?

**Low-Level Tasks**
- *Retrieve value:* Identify motor severity scores for individual points.  
- *Filter:* Use the selection brush to isolate subsets of participants.  
- *Compare:* Visually compare severity patterns across amplitude variability vs harmonics-to-noise ratio.  
- *Cluster / Identify anomalies:* Detect dense regions or unusual outliers in voice irregularity features.  
- *Summarize:* Use the linked histogram to observe severity distributions for selected subsets.

## Marks and Channels

**Marks used:** point (circle)

**Channels:**
- **Position:**  
  - x = Amplitude Variability (left plot), Harmonics Noise Ratio (right plot)  
  - y = Motor Severity Score
- **Color hue:** encodes pitch variability  
- **Opacity:** lower opacity for background points to highlight brushed points

**Why these choices?**
- Points positioned on x and y are optimal for showing continuous relationships.  
- Color introduces a third feature without overwhelming the plot.  
- Reduced opacity for background points makes the selection stand out.  
- Constant point size avoids misleading emphasis.

**Data encodings:**
- Amplitude Variability → x  
- Harmonics Noise Ratio → x (right plot)  
- Motor Severity Score → y  
- Pitch Variability → color  
- Selection state → opacity and histogram update  

## Interactions (DMI + Bidirectional Linking)

**Available interactions:**
- Brushing on each scatterplot  
- Linked filtering across both scatterplots  
- Severity sliders to set minimum and maximum motor severity  
- Hover tooltips for retrieve-value tasks  
- Histogram updates based on brushed subset  

**Why these interactions?**
- Brushing supports exploratory reasoning and cluster detection.  
- Sliders allow focusing on clinically relevant severity ranges.  
- Linked updates ensure scatterplots and histogram stay synchronized.

**How they support tasks:**
- Brushing enables filtering, cluster detection, and anomaly identification.  
- Sliders support comparison across severity ranges.  
- Linked histogram aids summarization.  
- Tooltips support retrieve-value tasks.

## Critique of View 1

**What works well**
- Combining brushing with severity sliders enables flexible filtering.  
- Sliders make early-stage vs advanced-stage exploration simple.  
- Histogram responds clearly to both selection and sliders.  
- Consistent encodings across plots support cognitive coherence.

**What could be better**
- Users may be unsure whether brushing or sliders are “dominant” filters.  
- Fixed bin widths may hide differences within narrow severity ranges.  
- Numeric input boxes could allow more precise slider control.

**Course Principles Critique**
- Interaction aligns with task needs.  
- Multivariate detail is shown without clutter.  
- Encodings leverage strong perceptual channels.  
- Selected vs unselected data is distinguishable, though color separation could improve.

---

## View 2  
## Severity Group Comparison: Signal Predictability × Noise Harmonics Ratio
<img width="1245" height="506" alt="Screenshot 2025-12-04 at 5 17 17 PM" src="https://github.com/user-attachments/assets/4a0b59bd-7e85-494f-9227-b3a638a614e8" />

## Questions This View Answers
- How does the relationship between signal predictability and noise harmonics ratio differ across low, medium, and high motor severity groups?  
- Within each group, do individuals show distinct patterns in amplitude variability or motor severity?  
- Do these patterns change when filtering by sex?

## Low-Level Tasks
- *Filter:* Click severity groups; use sex dropdown.  
- *Cluster:* Identify patterns within severity groups.  
- *Retrieve value:* Inspect points via position, color, and size.  
- *Compare:* Contrast group differences.  
- *Summarize:* Observe spread and overall structure.  
- *Identify anomalies:* Spot outliers in the feature space.

## Marks and Channels

**Bar chart (severity groups):**
- Mark = rectangle  
- x = count  
- y = severity group  
- Color = highlight on selected group

**Scatterplot:**
- Mark = point  
- x = Signal Predictability  
- y = Noise Harmonics Ratio  
- Color = Motor Severity Score (continuous)  
- Size = Amplitude Variability  
- Opacity = reduced for background points  

**Why these choices?**
- Scatterplot conveys continuous relationships clearly.  
- Color and size enable multivariate encoding.  
- Clickable bar chart gives intuitive categorical filtering.  
- Sex dropdown is ideal for binary segmentation.

## Interactions
- Click-to-filter bar chart  
- Sex dropdown  
- Linked highlighting  
- Immediate dynamic updates  

## How They Support Tasks
- Filtering supports subgroup comparison.  
- Interactivity isolates relevant subsets.  
- Layout keeps logic clear and interpretable.

## Critique of View 2

**What works well**
- Clear filtering structure through bar chart and dropdown  
- Four-dimensional scatterplot remains readable  
- Group differences become more visible after filtering  

**What could improve**
- Scatterplot is dense without filters  
- Color scale may limit precision  
- A trend line could reveal patterns more clearly  

**Course Principles**
- Good balance between information and simplicity  
- Interactivity reduces cognitive load  
- Strong use of perceptual channels  

---

## View 3  
## Age-Filtered, DMI-Linked Scatterplots: Pitch Variability × Amplitude Variability and Pitch Variability × Signal Predictability
<img width="831" height="646" alt="Screenshot 2025-12-04 at 5 17 36 PM" src="https://github.com/user-attachments/assets/a800af36-0484-410a-8356-2223e30a131e" />

## Questions This View Answers
- How do feature relationships change across different age ranges?  
- Do male and female voices show different structural patterns?  
- How does motor severity distribute within brushed subsets?  
- Are feature relationships consistent across demographic subgroups?

## Low-Level Tasks
- *Filter:* Age slider; legend-based sex filter  
- *Brush / select:* Highlight regions in either scatterplot  
- *Explore:* Follow selections across two plots  
- *Compare:* Sex differences; feature-pair differences; age differences  
- *Summarize:* Histogram of motor severity  
- *Identify anomalies:* Spot unusual points in either plot  

## Marks and Channels

**Scatterplots**
- Mark = point  
- x (both plots) = Pitch Variability  
- y (left) = Amplitude Variability  
- y (right) = Signal Predictability  
- Color = sex  
- Opacity = selection state  
- Size = constant  

**Histogram**
- x = Motor Severity  
- height = count  
- Color = selection-aware

**Age Slider**
- Encodes the minimum age filter

## Why These Choices
- Scatterplots best show continuous pairwise feature relationships.  
- Shared x axis supports mental alignment between plots.  
- Sex color encoding supports categorical comparison.  
- Histogram ties selections back to clinical severity.  
- Slider is intuitive for numeric demographic filtering.

## Interactions
- Bidirectional brushing  
- Legend-based highlighting  
- Age filtering  
- Linked histogram updates  
- Dynamic opacity changes  

## How They Support Tasks
- Filtering supports subgroup analysis (age, sex).  
- Brushing supports cluster and anomaly exploration.  
- Linking supports pattern-tracking across features.  
- Histogram supports summarization of clinical severity.

## Critique of View 3

**What works well**
- Shared x axis enhances comparability.  
- Age slider and legend highlight enable demographic segmentation.  
- Brushing clearly reveals cross-feature alignment.  
- Histogram reinforces clinical interpretation.  

**What could improve**
- Very high or narrow age ranges produce sparse views.  
- Color-blind palette alternatives could improve accessibility.  
- Numeric entry box would support finer age adjustments.

**Course Principles**
- Interaction supports exploratory tasks.  
- Strong encodings (position, color) ensure interpretability.  
- Cognitive load remains manageable due to clear separation of controls.

---

## Individual Summary

Across my three views, my main goal was to explore how different voice irregularity features relate to motor severity while still making the dashboard genuinely interactive. Each view taught me something different about both the data and the design process.

In the first view, I focused on understanding patterns between amplitude variability and severity. Building the brushing interaction made me realize how much the choice of interaction shapes what users notice. Even a simple brush can shift attention toward clusters that were not obvious at first.

The second view pushed me to think more about grouping and comparison. Creating severity categories helped reveal broader patterns, but I also learned how sensitive the results are to how those bins are defined. This view made me realise that preprocessing decisions can strongly influence the view’s interpretability.

The third view was the most challenging. Getting multiple scatterplots, a demographic filter, and the legend highlight to work together exposed a lot of hidden complexity in Altair. I had to rethink how filters pass through each chart and how to keep interactions intuitive instead of overwhelming. Adding the severity histogram helped tie the view back to the clinical interpretation, which made the whole dashboard feel more connected.

Overall, I learned that interactive visualization is less about adding features and more about making intentional choices about what users should be able to ask. If I were to do this again, I would spend more time up front planning interactions instead of adjusting them reactively. Still, the process made me more confident in linking charts, managing selections, and designing views that support exploratory questions.

---

# Rohan Agarwal


## Inquiry Theme Statement

My inquiry theme focuses on exploring how **voice biomarkers** captured through remote telemonitoring can help understand **Parkinson’s disease severity and progression**. Voice measurements reflect physiological changes that accompany motor dysfunction, so analyzing these features can provide non-invasive insights into patient status. My goal is to understand individual patient differences, demographic and vocal relationships with severity, and whether voice-based patient subtypes reveal meaningful distinctions in disease burden.


## Advanced Data Wrangling Explanation

The dataset contains repeated recordings of 42 Parkinson’s patients, each with several months of observations and 16 acoustic biomarkers. Preparing the dataset for visual analysis involved multiple advanced transformations to bridge raw signal processing data with clinical interpretability.

**1. Standardization and Normalization**
I first standardized all 16 voice biomarkers using z-scores. The feature set includes metrics with vastly different magnitudes—such as jitter percentage values under 0.01 and harmonic-to-noise ratios exceeding 20. Direct comparison would be misleading without normalization, so z-scoring allowed deviations to be interpreted uniformly across all biomarkers, centering the data around population means.

**2. Fingerprint Aggregation and Reshaping**
To create individual patient "voice fingerprints," I aggregated the standardized biomarkers by patient and calculated the mean for each feature. Because Altair works naturally with "long" data, I reshaped this aggregated table using `melt` into a `feature_name` and `z_score` format. This allowed biomarker deviations to be encoded efficiently as a diverging bar chart per patient.

**3. Modeling Disease Progression**
To capture disease progression, I modeled each patient’s `total_UPDRS` trajectory using a simple linear regression of severity over time. The slope of this regression summarized the patient’s daily rate of change in disease severity. This slope metric was crucial for ranking patients from "fastest worsening" to "most stable." I merged these slopes back into the full dataset and generated ranks to allow for the interactive filtering of top progressors.

**4. Demographic Baselines**
For demographic analysis, I extracted the earliest `motor_UPDRS` measurement for each patient to represent their baseline severity. This enabled a patient-level scatter plot relating age to baseline severity while keeping the full longitudinal recordings available for deeper analysis of specific voice metrics.

**5. Clustering and Subtype Discovery**
For subtype discovery, I discretized `total_UPDRS` into severity bands. I then ran KMeans clustering on selected voice features to form unsupervised voice clusters. Because cluster-by-severity combinations were incomplete, I used a full `MultiIndex` reindexing approach to generate a consistent heatmap structure. Finally, I computed cluster-wise means for selected biomarkers, normalized them to a 0-1 range for comparability, and reshaped them for parallel coordinate visualization.

**Conclusion**
Across all three views, the wrangling combined multilevel aggregation, normalization, regression-based summarization, discretization, scaling, clustering, and comprehensive reshaping to create interpretable and cohesive inputs for visualization.

---

## View 1: Patient Voice Fingerprints and Clinical Progression

### Directional View
This view explores how individual patients deviate from population-level voice patterns and how these differences connect to clinical disease progression.

### Questions and Low-Level Tasks (Stasko)
* **Question Answered:** How does an individual patient’s voice biomarker profile compare to the population, and how does this relate to their daily clinical progression rate?
* **Retrieve Value:** Identify precise z-scored deviations for each biomarker.
* **Filter:** Select a patient and restrict ranking views using a slider.
* **Compare:** Compare progression levels across patients and deviations across biomarkers.
* **Characterize Distribution:** Understand which biomarkers show consistent elevation or suppression.
* **Find Extremum and Sort:** Identify patients with the most rapid worsening.

> <img width="786" height="1209" alt="Screenshot 2025-12-04 173825" src="https://github.com/user-attachments/assets/d3b91e44-cf19-46c8-9333-2ffc1b31312a" />


### Describe Channels and Encoding
This view is structured as a three-panel dashboard:
1.  **Fingerprint Panel:** Uses a diverging bar chart. The **x-channel** encodes the standardized biomarker value (positive = above average, negative = below average). The **y-channel** lists biomarker names. **Color** encodes whether the value is above or below zero (diverging). This communicates direction and magnitude at a glance.
2.  **Ranking Panel:** Ranks patients by clinical progression slope. The **x-channel** encodes slope, **y-channel** encodes patient ID (sorted descending). **Color** encodes worsening vs. stable disease. **Opacity** highlights the selected patient.
3.  **Trajectory Panel:** Shows longitudinal trajectories using line marks. The **x-channel** encodes time (days), **y-channel** encodes `total_UPDRS`. **Stroke width** and **opacity** emphasize the selected patient against a context of all other patients.

### Describe Interaction
* **Dropdown Menu:** Selects a specific patient for the fingerprint view.
* **Slider:** Filters progression panels to show only the top N ranked progressors.
* **Point Selection:** Bi-directionally links the ranking chart and trajectory chart. Clicking a bar highlights the trajectory; clicking a trajectory highlights the bar.
* **Tooltips:** Provide exact values across all charts for inspection.

### Critique of the View 
* **Suitability:** The view supports the analytic question directly by showing how voice deviations map onto clinical worsening. The layout encourages a natural progression from fingerprint interpretation to ranking to temporal patterns.
* **What Works Well:** The diverging bar chart is intuitive and compact. Ranking makes progression interpretable at scale. Bi-directional linking enhances discoverability. Separation of panels prevents clutter.
* **What Could Be Better:** The fingerprint view is not linked back to the progression selection automatically. Overplotting in trajectory lines may obscure subtle changes. Linear modeling simplifies complex patterns and may miss non-linear progression.
* **Course Principles:** Encoding choices leverage position, color, and length effectively. Interactivity reduces cognitive load via stepwise filtering. Design balances density and interpretability.

---

## View 2: Demographic and Voice Feature Relationships with Disease Severity

### Directional View
This view focuses on understanding how age, gender, and selected voice metrics relate to measured disease severity.

### Questions and Low-Level Tasks (Stasko)
* **Question Answered:** How do demographic factors and specific voice biomarkers relate to disease severity at both baseline and across all recordings?
* **Correlate:** Relate predictors such as age and voice metrics to severity.
* **Filter:** Isolate subgroups through brushing, clicking, and legend filters.
* **Retrieve Value:** Inspect individual patient attributes.
* **Compare:** Contrast male and female patterns.
* **Characterize Distribution:** Explore how severity spreads within demographic slices.

> <img width="1112" height="739" alt="Screenshot 2025-12-04 173836" src="https://github.com/user-attachments/assets/8a706400-1113-4968-982c-bf61efe62835" />


### Describe Channels and Encoding
The view is composed of two vertically stacked panels:
1.  **Demographic Scatter Plot (Top):** **X-channel** encodes patient age, **y-channel** encodes baseline `motor_UPDRS`. Each point is a patient. **Color** encodes gender, and **opacity** adjusts based on selection.
2.  **Longitudinal Plot (Bottom):** **X-channel** encodes `total_UPDRS`, **y-channel** encodes the selected voice metric (controlled via radio selection). **Color** encodes gender. Multiple regression lines show overall trends per gender. Smaller points and reduced opacity manage density.

### Describe Interaction
* **Brushing:** A brush selection on the top plot filters the bottom plot dynamically, allowing demographic constraint over time-series observations.
* **Clicking:** Selects a patient across both panels.
* **Legend Interaction:** Filters gender categories.
* **Radio Buttons:** Toggles between multiple voice metrics for the y-axis of the bottom panel.
* **Checkbox:** Toggles trend lines on/off.

### Critique of the View
* **Suitability:** Highly effective at assessing demographic and voice feature correlations with severity. Dynamic metric selection is particularly powerful.
* **What Works Well:** Brushing links the two levels naturally. Gender-based filtering is intuitive. Radio selection allows for compact exploration of multiple metrics. Trend lines summarize relationships visually.
* **What Could Be Better:** Mixing patient-level (top) and observation-level (bottom) data might confuse some analyses. Overplotting remains a concern in the lower panel. Regression lines lack uncertainty bands.
* **Course Principles:** Uses strong positional channels for correlation tasks. Interaction reduces clutter and supports "focus plus context."

---

## View 3: Voice-Based Patient Subtypes and Severity Patterns

### Directional View
This view investigates whether voice-derived clusters reveal meaningful differences in severity and vocal characteristics.

### Questions and Low-Level Tasks (Stasko)
* **Question Answered:** Can patients be grouped into meaningful voice-based subtypes, and how do these clusters relate to disease severity?
* **Cluster:** Identify voice-based patient groups.
* **Characterize Distribution:** Understand how severity levels populate each cluster.
* **Compare:** Contrast multi-feature voice profiles across clusters.
* **Retrieve Value:** Obtain cluster-specific severity means and counts.

> <img width="776" height="669" alt="Screenshot 2025-12-04 173844" src="https://github.com/user-attachments/assets/9019eb09-08fd-4dad-9d93-ca3b868b1a6b" />


### Describe Channels and Encoding
This view couples a heatmap with a parallel coordinates plot:
1.  **Heatmap:** **X-channel** encodes Cluster ID, **y-channel** encodes discretized severity bands. **Color** encodes the mean `total_UPDRS` for that combination. This communicates the severity load per cluster.
2.  **Parallel Coordinates:** **X-channel** encodes individual voice features, **y-channel** encodes normalized values (0-1). **Color** encodes Cluster ID. **Stroke width** and **opacity** emphasize selected clusters.

### Describe Interaction
* **Point Selection:** Highlights specific clusters in the parallel coordinates plot.
* **Tooltips:** Assist with retrieving exact values.
* **Note:** While the heatmap is not electronically linked to the selection, the conceptual connection via Cluster IDs helps users interpret severity patterns relative to voice profiles.

### Critique of the View
* **Suitability:** Directly addresses clustering and multi-feature comparison tasks.
* **What Works Well:** The heatmap provides a quick overview of severity distribution. Parallel coordinates reveal deep structure in the voice feature space. Normalization improves interpretability. Selection-driven highlighting aids pattern recognition.
* **What Could Be Better:** Linking the heatmap and parallel coordinates interactions would strengthen the design. The choice of *k* clusters is not visually justified. Parallel coordinates can be hard to read when multiple lines overlap.
* **Course Principles:** Balances summary and detail views. Uses strong channels for multivariate data. Interaction supports focus plus context.

---

## Individual Summary

I was responsible for designing and implementing three views that collectively explore voice-based indicators of Parkinson’s disease progression. I developed the complete wrangling pipeline, including standardizing voice features, deriving patient-level fingerprints, computing slope-based severity progression metrics, calculating baseline severity values, discretizing severity bands, and clustering patients based on selected vocal features. I also implemented the visual encodings and interactive components such as dropdowns, sliders, brushing, legend filtering, and selection linking.

Through this project, I learned the importance of structuring wrangling steps around analytic questions rather than forcing questions to fit the data. The progression slopes illustrated how summarization can reveal broad trends, but also highlighted the need for caution when patient trajectories deviate from linearity. The demographic view taught me the importance of consistent aggregation levels, while the clustering view showed both the power and limitations of unsupervised methods in exploratory contexts.

If I revisited the project, I would strengthen cross-linking between the fingerprint and progression views, apply uncertainty bands for regression, and use silhouette analysis or elbow methods to justify cluster count choices. I would also improve the flow between the heatmap and parallel coordinates chart using interactive filtering. Overall, the project deepened my ability to combine wrangling, visual encoding, and interaction design to support nuanced exploratory analysis.

Here is the text converted into a clean, structured Markdown format.

---

# Jibek Dzhunusova
## Inquiry Theme Statement: Investigating How Voice Biomarkers Vary Over Time within Patients

This project explores variability in Parkinson’s disease voice biomarkers by examining how key vocal measures—such as Jitter(%), Shimmer(dB), UPDRS scores, and DFA—change over time, distribute within individuals, and relate across the broader patient population. 

The inquiry centers on understanding patterns of instability, degrees of variability, and cross-patient differences that may indicate severity, irregularity, or progression in vocal symptoms. Using a combination of time-series, distributional, and relational visualizations, this analysis enables both within-patient and between-patient comparisons while supporting interactive exploration through brushing, highlighting, and bidirectional linking. Together, the three views help reveal whether certain patients show unusually high fluctuations, whether distributions are concentrated or widely spread, and whether these patterns align with overall UPDRS severity or demographic factors such as age group.


## Advanced Data Wrangling Explanation


The Parkinson’s Telemonitoring dataset contains 5,875 recordings across 42 patients. Each row represents a single session with vocal features and UPDRS scores. To support the three linked views, the data was transformed into two levels: record-level data (for time-series and violin plots) and patient-level summaries (for scatter plots).

First, recordings were grouped by `subject#` to compute per-patient metrics such as mean UPDRS, mean DFA, and total number of recordings. These summaries serve as the scatterplot dataset, where each point represents a patient rather than a single assessment.

For the time-series view, recordings were cleaned, sorted by session order, and the Jitter/Shimmer fields were extracted without aggregation to preserve temporal variation.

For the violin plot, the dataset was kept at the record level but made interactive by using lookup joins on `subject#`. This allows brushing in the scatterplots to filter the violin plot dynamically and show only selected patients’ distributions.

Additional wrangling included creating age-group bins for point-size encoding, converting patient IDs to labels for tooltips, and ensuring consistent numeric types. All three views link through the shared key `subject#`, enabling synchronized brushing and bidirectional highlighting.

---

## View 1: Time-Series Plot of Jitter(%) and Shimmer(dB)

**Analytic Question:**
How do Jitter and Shimmer change over time for each patient, and how do these temporal patterns differ between patients?

**Task Abstractions:**
* **Compare Trends:** Examine the trajectories of Jitter and Shimmer across sessions.
* **Filter:** Select specific patients to isolate and compare time-series patterns.
* **Identify Anomalies:** Detect sudden spikes or irregular changes in vocal instability.
<img width="1263" height="841" alt="Screenshot 2025-12-04 191136" src="https://github.com/user-attachments/assets/4b1baca8-662e-4176-b923-edc2401d35e6" />

**Channels + Encoding:**
* **X-axis:** Recording session index (temporal)
* **Y-axis:** Jitter(%) or Shimmer(dB)
* **Color:** Patient ID (distinguishes trajectories)
* **Line mark:** Represents changes over time for each patient
* **Tooltip:** Exact score + patient identifier

**Interaction (DMI):**
Users can filter by patient selection, enabling multiview coordination. Selecting patient 14 or 36 allows examination of extreme cases—steady vs. highly irregular patterns.

**Critique:**
* **Strengths:** Excellent for spotting spikes, comparing individual trajectories, and identifying instability.
* **Limitations:** With many lines, overplotting can increase visual noise; it requires filtering to be interpretable.

---

## View 2: Violin Plot of UPDRS / Voice Variability for Selected Patients

**Analytic Question:**
What does the distribution of UPDRS or voice-feature values reveal about each selected patient’s variability?

**Task Abstractions:**
* **Summarize Distribution:** Visualize density and common value ranges.
* **Compare Variability:** Use brushing to compare multiple patients.
* **Retrieve Frequencies:** Identify how often certain scores occur.


<img width="921" height="1134" alt="Screenshot 2025-12-04 191156" src="https://github.com/user-attachments/assets/31ba9c41-7bd5-4302-a2fe-2a84aa1aa5f4" />

**Channels + Encoding:**
* **X-axis:** Selected patients (categorical)
* **Y-axis:** UPDRS or voice-feature values
* **Area width:** Density of occurrences
* **Color:** Patient ID consistency
* **Tooltip:** Count and value distribution

**Interaction (DMI):**
Violin plots update only when users brush-select patients in the scatter plot or time series. This supports linked, bidirectional filtering across views.

**Critique:**
* **Strengths:** Provides a compact summary of variation and shape of distributions.
* **Limitations:** Violin shape may be hard to interpret without interactive tooltips; requires selection limits (≤7 patients) to stay readable.

---

## View 3: Scatter Plots of UPDRS, DFA, Age Groups, and Recording Count

**Analytic Question:**
How do patients differ in severity, recording frequency, and voice biomarkers, and what patterns appear when comparing selected patients?

**Task Abstractions:**
* **Correlate:** Compare UPDRS with DFA and number of recordings.
* **Filter & Highlight:** Brush on one plot to highlight the same patients in the paired view.
* **Cluster by Attributes:** Detect subgroups using point size (age group) and position.


> <img width="928" height="327" alt="Screenshot 2025-12-04 191207" src="https://github.com/user-attachments/assets/db57af69-ad18-4880-b947-4abf281650a6" />


**Channels + Encoding:**
* **X-axis:** Mean UPDRS
* **Y-axis:** Mean DFA / Recording count
* **Color:** Sex group or patient category
* **Size:** Age group
* **Point mark:** Each dot = one patient
* **Tooltip:** Full patient summary stats

**Interaction (DMI + Bidirectional Linking):**
Brushing in one scatter plot highlights the same patients in the second scatter plot and updates the violin plot. This allows fluid cross-view exploration of severity + variability.

**Critique:**
* **Strengths:** Strong for revealing correlation patterns and clusters. Age group encoding adds demographic context.
* **Limitations:** Size encoding overlaps in dense areas; users may misinterpret point size as magnitude instead of categorical bins.

---

## Individual Summary


Across the three coordinated visualizations, this analysis provides a multilevel perspective on Parkinson’s voice biomarkers. The time-series view reveals how vocal irregularity evolves for each patient, highlighting temporal instability patterns and enabling direct comparisons—such as patient 36’s extreme fluctuations versus patient 14’s relatively stable trajectory. The violin plot complements this by summarizing within-patient variability, showing whether distributions are tight (consistent values) or wide (high instability), and how often specific UPDRS or feature values occur. This distributional view becomes especially powerful when linked to brushing from the other two views, allowing users to isolate only those patients of interest.

The scatter plots provide the cross-patient perspective, exposing broader relationships between severity, voice measures, and demographic factors like age group. They help identify whether patients with more recordings tend to have higher severity, how DFA relates to UPDRS, and how selected patients compare to the overall population. Through bidirectional linking, users can seamlessly move between global patterns and detailed patient-level variability.

Together, these views form a cohesive analytical system that supports temporal, distributional, and relational reasoning—allowing for a richer understanding of variability in Parkinson’s vocal biomarkers.

---



#  Zhanerke Zhumash

### Inquiry Theme
**Temporal evolution of acoustic biomarkers and their relationship with Parkinson’s disease severity.**

---

## Advanced Data Wrangling Explanation

**For View 1:**
- I subset the UCI Parkinson’s telemonitoring data to key acoustic and clinical variables, then renamed columns into interpretable labels. I transformed demographic fields by mapping `sex` to `"Male"/"Female"` and binning age into ordered ranges. To focus on early progression, I filtered recordings to `test_time ≤ 100` days and computed per-subject means, then derived feature–severity correlations. Finally, I reshaped the data to long format for time-series plots and built interaction-ready tables that support filtering by severity sliders, feature selection, age group, sex, and brushed time windows.

**For View 2:**
- I first combined the UCI Parkinson’s feature and target tables and explicitly re-ordered columns so `subject#` is the primary key. I then created a human-readable `sex_label` field by mapping the binary sex variable to “Male” and “Female.” To analyze patient-level patterns, I aggregated recordings by `subject#`, computing mean `total_UPDRS`, mean `motor_UPDRS`, and mean values for a rich set of acoustic features (jitter, shimmer, HNR, RPDE, DFA, PPE). This produced a compact `subject_means` table for scatterplots and regression lines. Separately, I derived `gender_counts` via a grouped nunique on `subject#`, and retained the full longitudinal df for time-series plots, where a slider-filtered `test_time` keeps trajectories aligned with interactive sex-based filtering and custom pink/blue subject palettes.

**For View 3:**
- The wrangling begins by computing each subject’s mean acoustic features and then measuring the between-subject standard deviation, revealing which biomarkers vary the most across individuals. The bar chart ranks these features and allows users to click one feature to explore. The linked scatterplot then displays how that chosen feature’s subject-level mean relates to their average Total UPDRS severity, enabling a clean comparison of variability versus disease burden.

---

## View 1: Temporal Patterns of Voice Irregularity Across Demographic Groups

### Questions (Stasko)
Do voice features show recurring or periodic patterns over time, within specific age and sex groups, that may signal early progression of Parkinson’s motor symptoms?

### Low-Level Tasks
* **Compare:** Contrast temporal patterns between the selected feature and motor UPDRS.
* **Characterize Trend:** Observe average trajectories of selected voice features and motor UPDRS across time.
* **Filter:** Restrict the data to selected voice feature, specific age ranges or sex groups to compare subpopulations.
* **Identify:** Detect periodic oscillations that may precede increases in motor severity.

![Embedded Screenshot](image.png)

### Channels and Encoding
* **Position (x):** `test_time` encodes progression across days, supporting temporal trend detection.
* **Position (y):** Mean aggregated values for the selected voice feature or `motor_UPDRS`.
* **Color:** Chosen feature used in the correlation panel; time-series plots use a consistent red tone to emphasize shape rather than grouping.
* **Length (bars):** Correlation values at left show strength and direction of association with `motor_UPDRS`.
* **Opacity:** Demographic filters dim non-selected groups to highlight relevant subpopulations.

### Interactions (DMI + Bi-directional)
* **Feature selection (DMI):** Clicking a bar in the correlation chart updates both temporal plots to show that feature’s aggregated trajectory.
* **Demographic filters (DMI):** Choosing an age bin or sex group instantly recalculates and updates the time-series view.
* **Time-brushing (bi-directional):** Brushing a time window highlights the corresponding segments in both the feature-trajectory plot and the motor-severity trajectory, tightly linking feature fluctuations with changes in symptom severity.

### Critique of the View
This view shows the overall patterns in the data without getting too messy from all the individual patient lines. The age and sex filters make it easy to compare different groups, and the correlation chart helps users know which feature they should look at first. 

One weakness is that averaging the data can hide some unusual patients or rare patterns, but it is still useful because our goal here is to understand the general trends in the population.

---

## View 2: Demographic Differences in Motor Severity and Voice Features

### Questions
How do age and sex relate to UPDRS severity and different voice features, and do older patients or male and female patients show different or consistently higher symptom and biomarker patterns?

### Low-Level Tasks
* **Compare:** Look at how many male vs female patients are in the dataset.
* **Correlate:** See how the selected feature relates to `total_UPDRS` for each sex.
* **Identify:** Check whether males or females show higher severity or different slopes.
* **Filter:** Pick a sex group or a feature to explore more deeply.

![alt text](image-1.png)

### Channels + Encoding
* **Position (x/y):** Scatterplot uses the selected feature on the x-axis and mean `total_UPDRS` on the y-axis.
* **Color:** Sex is encoded with pink (Female) and blue (Male).
* **Length (bars):** Bar heights show the number of patients by sex.
* **Line slope:** Regression lines show how severity changes with the feature for each sex.
* **Opacity:** In the time-series panel, only the selected sex is visible (other sex becomes transparent).

### Interactions (DMI + Bi-Directional)
* **Feature dropdown (DMI):** Users pick any feature (motor, jitter, shimmer, RPDE, etc.), and the scatterplot updates with a new relationship.
* **Sex filter (DMI) (bidirectional):** Clicking the bar chart selects Male or Female, updating all charts at once; The same occur when clicking on the timeseries curve, pointing to the selected sex group.
* **Time slider** Adjusting the slider updates the UPDRS time-series to show only a chosen time window.
* *Combined goal:* Together, these interactions let users explore “How does sex change the relationship between feature X and motor severity over time?”

### Critique
This view makes it easy to compare males and females and see how each feature connects to UPDRS. The trend lines help show if one sex has a stronger relationship than the other, and the dropdown keeps everything clean instead of making many separate plots. 

One weakness is that we use subject averages, so we might miss some interesting within-patient changes, but for comparing the two groups, this simple view works well.

---

## View 3: Between-Patient Variability in Voice Features and Severity

### Analytic Question
How much do different voice features vary across patients, and for any feature we select, do higher feature values relate to higher Total UPDRS, and do these patterns differ between male and female patients?

### Low-Level Tasks
* **Characterize Distribution:** Measure how variable each voice feature is across subjects.
* **Filter:** Select one feature from the bar chart to explore in detail.
* **Compare:** Check if male and female patients show similar or different severity patterns.
* **Correlate:** See whether patients with higher average feature values also show higher average `Total UPDRS`.

![alt text](image-2.png)

### Channels + Encodings
**Bar chart (left):**
* **Length:** Shows between-subject standard deviation (bigger bar = more variable feature).
* **Color:** Selected feature is highlighted in blue; others are gray.

**Scatterplot (right):**
* **X-position:** Mean value of the selected feature for each subject.
* **Y-position:** Subject’s mean `Total UPDRS`.
* **Color:** Pink for females, blue for males to compare groups.
* **Opacity:** Consistent, focuses attention on distributions across subjects.

### Interactions (DMI)
* **Feature selection (DMI):** Clicking any bar updates the scatterplot to show only that voice feature’s relationship with severity.
* **Tooltips:** Help users read exact mean values for each patient.

### Critique
This view is nice because it shows which voice features are the most different between patients, and then lets us explore how each feature relates to severity. The point colors make it easy to compare males and females. 

One limitation is that we use subject averages, so we lose information about how a feature changes over time, but it keeps the view simple and good for comparing patients as a group.

---

## Individual Summary

For my part of the project, I looked at how different voice features connect to Parkinson’s severity and how these features change over time. First of all, I checked which vocal features actually relate to the motor scores. I found that voice features like RPDE, PPE, and HNR seem to change the most when symptoms get worse, so these features might be good early signals.

I also looked at how these features evolve across time. Since the data is noisy and every patient has recordings at different moments, I showed aggregated trends of mean values instead of mixing all the individual lines together. I added simple filters for age and sex so users can compare different groups in an easy and interactive way.

One thing I found interesting was designing the visualizations from the user’s perspective. I tried not to reveal everything at once, but instead let users explore and answer the analytic questions themselves. The goal was to guide them without forcing conclusions, so they can discover patterns naturally through interaction.

Finally, I checked if any repeating or cyclical patterns exist in features like RPDE and PPE. I avoided smoothing the curves because it can hide important real-world fluctuations that might matter for early detection.

Overall, I wanted my views to feel intuitive, interactive, and helpful for understanding how voice can act as a digital biomarker for Parkinson’s.



## Final Summary: Group Summary of Project Deliverable

As a team, our shared goal was to understand how voice biomarkers relate to Parkinson’s disease severity and how these relationships change across patients, subgroups, and time. Although each of our inquiry themes focused on a different aspect of the dataset, together our views form a coherent story about how vocal irregularity features can help characterize severity and progression in Parkinson’s disease.

One part of our project examined how markers of vocal irregularity, such as pitch variability, amplitude variability, signal predictability, and harmonics to noise balance, relate to motor severity. Through these views, we explored how these acoustic dimensions shift across low, medium, and high severity groups, and how these relationships differ by age and sex. This gave us a population level understanding of how voice features change as symptoms worsen.

Another part of our work focused on how an individual patient’s voice profile compares to the rest of the cohort. These views helped us see which patients stand out from population trends and whether their acoustic patterns align with their observed severity or progression rate. This perspective added a more personalized layer to the analysis.

We also looked at how voice biomarkers vary over time within patients and across patients. By examining temporal patterns in features like jitter and shimmer, as well as distributions of UPDRS values, we were able to observe stability, fluctuation, and variability in symptom progression. This longitudinal approach helped us understand not just where a patient is at one moment, but how their voice changes across multiple recordings.

Finally, our team explored temporal dynamics and signal complexity in relation to demographic factors. These views examined whether age or sex groups show systematically different motor severity levels or voice feature patterns, and whether recurring or periodic acoustic changes appear over time. This allowed us to connect temporal shifts with patient characteristics and look for early indicators of progression.

Together, our views support both broad exploration and detailed investigation. We can compare individual patients to the cohort, explore severity groups, examine demographic differences, and trace how biomarkers evolve over time. This combined approach helped us identify clear patterns, including increased vocal instability and noise in higher severity groups, meaningful demographic influences on voice features, and variability in how patients progress.

Overall, our project provides a cohesive set of dashboards that help us understand how voice biomarkers relate to disease severity and how these patterns unfold across different patients and contexts. Our findings suggest that acoustic features carry clinically relevant information and have potential value for tracking Parkinson’s severity and progression.






