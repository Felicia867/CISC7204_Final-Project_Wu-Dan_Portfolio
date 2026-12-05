# About Me

I am Wu Dan, a student developing skills in Python, data analysis, statistical modeling, and data visualization. My work focuses on using data-driven approaches to explore research questions and communicate meaningful findings through clear, reproducible analyses.

## Technical Skills

- Python and pandas
- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Statistical analysis and hypothesis testing
- Logistic regression and correlation analysis
- Matplotlib and Seaborn for data visualization
- Jupyter Notebook and GitHub
- Reproducible research and project documentation

## Featured Project: Sports Injury Risk Analysis and Prediction

### Research Question

Do different sports exhibit statistically significant differences in their rates of severe injury risk, and how do factors such as training load, fatigue, and previous injury history relate to injury risk?

### Approach

I developed the Python data analysis pipeline for this collaborative project, working with three datasets:

- **DS1:** A primary clinical biomechanics dataset containing 15,000 records across 10 sports.
- **DS2:** A supplementary dataset used to validate training load measurements.
- **DS3:** An independent dataset of 800 university football players used for external validation.

My contributions included:

- Cleaning and preprocessing all three datasets.
- Handling missing values and transforming the original four-level injury risk variable into a binary outcome.
- Developing the code for the project's seven core visualizations.
- Supporting the analysis of injury risk patterns and communicating statistical findings through visualizations.

The project also applied Wilson confidence intervals, Chi-square tests, Pearson correlations, and logistic regression to investigate injury-related factors.

### Visualization

The project includes seven visualizations covering sport-specific injury risk rates, correlation patterns, workload distributions, adjusted odds ratios, and external validation.

<img width="2967" height="1752" alt="Figure1_DotPlot" src="https://github.com/user-attachments/assets/bb9a33b6-9fe4-474c-b24f-a004e52b42ae" />
<img width="2114" height="1422" alt="Figure2_Boxplot" src="https://github.com/user-attachments/assets/64778d36-4b2f-4561-adf4-b55564e6c4bc" />
<img width="2860" height="2372" alt="Figure3_Heatmap" src="https://github.com/user-attachments/assets/530feb34-d5a5-4db6-aead-e92e932b347d" />
<img width="3576" height="2353" alt="Figure4_Forest_plot" src="https://github.com/user-attachments/assets/018a3ab3-f8cd-4308-9020-e6769b15b5ca" />
<img width="1459" height="1152" alt="Figure5_dataset2_Scatter_plot" src="https://github.com/user-attachments/assets/f437ecfd-442b-4695-8bfd-fe5934f6dc07" />
<img width="1759" height="1152" alt="Figure6_dataset2_Box_plot" src="https://github.com/user-attachments/assets/92d34396-867e-4e43-8a1f-7dc355f25c1c" />
<img width="1457" height="702" alt="Figure7_dataset3_Forest_plot" src="https://github.com/user-attachments/assets/5d36afff-e1d2-4012-a22b-3fe00e47e6a6" />

### Findings

- Critical injury risk rates across the ten sports were consistently high, ranging from approximately 85.8% to 87.5%, with overlapping 95% confidence intervals.
- Workload ratio was identified as an important predictor of critical injury risk.
- Athletes in the Critical group showed a higher median workload ratio (approximately 1.5) than those in the Non-Critical group (approximately 1.0).
- External validation using DS3 found that previous injury history was associated with approximately twice the odds of subsequent injury (Adjusted OR = 2.04, 95% CI: 1.77–2.34).

### Limitation

The primary dataset has substantial class imbalance, with 86.7% of observations classified as Critical. The cross-sectional design also limits causal interpretation. In addition, the independent validation dataset focuses only on university football players, so further validation across different sports and populations is needed.

### Project Repository

https://github.com/Felicia867/CISC7204_Final_Project_ClassF_Team04.git

### My Contribution

**Wu Dan – Project Developer**

I built the Python analysis pipeline, managed the Jupyter notebooks, cleaned and processed the three datasets, and generated the initial code for all seven project visualizations. Through this project, I strengthened my practical skills in Python programming, data processing, and publication-quality visualization.

### Status

Completed.
