# Chapter IV: Development and Evaluation of Remaining Useful Life Prediction Models

## IV.1 Introduction

This chapter presents the methodology and results of the proposed **Remaining Useful Life (RUL)** prediction framework. The study was built around two complementary parts. The first part is based on a **simulation-generated dataset** developed in Simulink/Simscape for an induction motor affected by progressive **stator winding degradation**. The second part is a **real-data case study** based on the XJTU-SY run-to-failure bearing dataset, used to validate the proposed workflow under realistic operating conditions.

The objective of this chapter is to describe the adopted datasets, explain the preprocessing and target construction procedures, present the developed machine learning and deep learning models, and discuss their performance in both controlled and real scenarios. Since the problem addressed in this work is an RUL estimation problem, the models were formulated as **regression models** and evaluated using appropriate regression metrics.

**[Insert Figure 1 here: Global workflow of the proposed RUL prediction framework]**

---

## IV.2 Overview of the Adopted Datasets

### IV.2.1 Simulink-Based Degradation Dataset

A simulation-based degradation dataset was generated from an induction motor model developed in Simulink/Simscape. The simulated fault considered in this work was **stator winding degradation**, introduced progressively through several severity levels rather than as a sudden fault. This strategy allowed the generation of a structured degradation trajectory suitable for RUL prediction.

The model included a three-phase source, induction motor subsystem, mechanical load, and signal acquisition blocks. The main recorded signals were **rotor speed** and **electromagnetic torque**, which were later transformed into time-domain features. The degradation levels were associated with **normalized RUL** values, where the healthy state corresponded to 1.0 and the most degraded state corresponded to 0.0.

Three operating conditions, denoted as **A, B, and C**, were considered. The models were trained on data generated under Conditions A and B and tested on Condition C to evaluate their ability to generalize to an unseen operating regime.

**[Insert Figure 2 here: Full Simulink model of the induction motor degradation system]**

**[Insert Table 1 here: Simulation severity levels and operating conditions]**

### IV.2.2 Real Run-to-Failure Dataset: XJTU-SY

The real-data part of this work used the **XJTU-SY bearing dataset**, which contains complete run-to-failure sequences acquired from a bearing test rig driven by an AC induction motor. This dataset is appropriate for prognostics because it provides full degradation histories from healthy operation to failure.

The dataset includes three operating conditions:

- **Condition 1:** 35 Hz / 12 kN  
- **Condition 2:** 37.5 Hz / 11 kN  
- **Condition 3:** 40 Hz / 10 kN  

Each sample is stored as a CSV file containing two vibration channels: **horizontal vibration** and **vertical vibration**. The sampling frequency is **25.6 kHz**, each acquisition contains **32768 samples**, and a new acquisition is recorded every **one minute**.

In this work, the real-data study focused mainly on the **outer race fault**, using the following bearings:

- Condition 1: Bearing1_1, Bearing1_2, Bearing1_3  
- Condition 2: Bearing2_2, Bearing2_4, Bearing2_5  
- Condition 3: Bearing3_1, Bearing3_5  

This selection ensured that the experiments were performed on a consistent fault type across different operating conditions.

**[Insert Table 2 here: XJTU-SY operating conditions and selected bearings]**

---

## IV.3 Data Preprocessing and Target Construction

Before model development, the datasets were prepared in a structured way. In the XJTU-SY dataset, the vibration files were ordered chronologically so that each bearing was treated as a complete run-to-failure sequence. In the simulation dataset, each run represented a controlled degradation state and was also arranged according to its severity level.

Rather than using the raw signals directly, this work relied mainly on **time-domain feature extraction**. The extracted features included:

- Mean  
- Standard deviation  
- RMS  
- Maximum  
- Minimum  
- Peak-to-peak value  
- Skewness  
- Kurtosis  
- Crest factor  
- Shape factor  
- Impulse factor  
- Margin factor  

For the XJTU-SY dataset, these features were computed from the horizontal and vertical vibration channels. For the simulation dataset, they were extracted from the recorded speed and torque signals.

The target construction differed slightly between the two datasets. In the real-data experiments, the RUL target was derived from the distance of each sample to the final failure point. In the simulation dataset, the target was built directly from the ordered severity levels.

An important improvement in the real-data experiments was the adoption of **Normalized RUL** instead of raw RUL. This normalization made the target scale comparable across bearings with different lifetime lengths and significantly improved cross-condition generalization.

**[Insert Table 3 here: Extracted features used in this study]**

---

## IV.4 Model Development

Two main model families were adopted in this work: a classical machine learning regressor and a deep learning sequence model.

### IV.4.1 Random Forest Regressor

The primary baseline model used throughout the project was the **Random Forest Regressor**. This model was selected because it is robust, relatively interpretable, and well suited to feature-based regression tasks. It was used in both the simulation and real-data experiments.

In the real-data case study, Random Forest was used for:

- baseline modeling within Condition 1  
- cross-condition generalization experiments in Condition 2  
- preliminary testing in Condition 3  

In the simulation study, it provided the best overall performance.

### IV.4.2 Long Short-Term Memory (LSTM)

To account for temporal dependencies in degradation evolution, this work also explored a **Long Short-Term Memory (LSTM)** network. Instead of using isolated feature vectors, the LSTM was trained on **feature sequences**, allowing it to model short-term temporal evolution.

The LSTM model was mainly used in two cases:

- comparative modeling on the simulation dataset  
- difficult generalization experiments on Condition 3 in the XJTU-SY dataset  

The network consisted of an LSTM layer followed by dropout and dense layers, with a final regression output.

---

## IV.5 Model Evaluation Metrics

Because the task addressed in this work is an RUL regression problem, the models were evaluated using **regression metrics** rather than classification metrics.

The adopted metrics were:

- **Mean Absolute Error (MAE)**  
- **Root Mean Squared Error (RMSE)**  
- **Coefficient of Determination (R²)**  

MAE measures the average absolute prediction error, RMSE gives more weight to large errors, and R² reflects how well the model captures the overall degradation trend.

**[Insert Table 4 here: Evaluation metrics used in this study]**

---

## IV.6 Results on the Simulink-Based Dataset

The simulation-based dataset produced the strongest results in this work.

Using the **Random Forest Regressor**, the model achieved:

- **MAE = 0.0659**
- **RMSE = 0.0745**
- **R² = 0.9551**

This result shows that the simulation-based degradation pattern was highly predictable under the adopted setup. It also confirms that the features extracted from speed and torque were sufficiently informative for RUL estimation.

When smoothing was applied, the performance decreased slightly, indicating that the raw prediction was already stable and accurate.

The **LSTM** model also achieved good results on the same dataset:

- **MAE = 0.0928**
- **RMSE = 0.1422**
- **R² = 0.8316**

Although the LSTM was successful, it remained less accurate than the Random Forest baseline. This suggests that, for the current simulation setup, the degradation pattern was already well captured by handcrafted time-domain features.

**[Insert Figure 3 here: Random Forest actual vs predicted RUL on the Simulink dataset]**

**[Insert Figure 4 here: LSTM actual vs predicted RUL on the Simulink dataset]**

**[Insert Figure 5 here: LSTM training and validation loss curves on the Simulink dataset]**

**[Insert Table 5 here: Summary of simulation-based model performance]**

### Discussion

The superior performance of Random Forest on the simulation dataset can be explained by the structured nature of the generated data. Since the degradation progression was explicitly controlled through severity levels, the extracted features were sufficient to capture the main behavior of the system without requiring a more complex temporal model.

Thus, the simulation study can be considered the principal proof of concept of the proposed RUL prediction methodology.

---

## IV.7 Real-Data Case Study: XJTU-SY

### IV.7.1 Baseline Results within Condition 1

The first real-data experiment was performed within Condition 1 using:

- **Training:** Bearing1_1 + Bearing1_2  
- **Testing:** Bearing1_3  

With the Random Forest Regressor, the model achieved:

- **MAE ≈ 26.26**
- **RMSE ≈ 29.91**
- **R² ≈ 0.57**

After smoothing, the performance improved slightly to **R² ≈ 0.586**.

This result provided a valid baseline and showed that the model was able to follow the general degradation trend within the same operating condition.

**[Insert Figure 6 here: Baseline actual vs predicted RUL within Condition 1]**

### IV.7.2 Cross-Condition Generalization in Condition 2

The second stage aimed to evaluate whether the model trained on Condition 1 could generalize to outer race bearings from Condition 2.

Initially, the results with **raw RUL** were unstable. The model performed well on one bearing but failed on others. After replacing the target with **Normalized RUL**, the results improved significantly:

- **Bearing2_2:** R² = 0.7238  
- **Bearing2_4:** R² = 0.5736  
- **Bearing2_5:** R² = 0.5122  

This clearly indicates that Normalized RUL is more appropriate when run-to-failure sequences have different lengths.

**[Insert Figure 7 here: Actual vs predicted normalized RUL for Bearing2_2]**

### IV.7.3 Condition 3 and the Limits of Generalization

Condition 3 was the most difficult case in the real-data part.

Using Random Forest, the model failed to generalize satisfactorily to **Bearing3_1**, yielding a negative R² score. To improve this result, an LSTM model based on feature sequences was introduced.

For **Bearing3_1**, the LSTM achieved:

- **MAE = 0.1970**
- **RMSE = 0.2315**
- **R² = 0.3474**

This was the best result obtained on Condition 3 and showed that sequence modeling can be beneficial in harder generalization scenarios.

However, on **Bearing3_5**, the LSTM failed again:

- **MAE ≈ 0.231**
- **RMSE ≈ 0.281**
- **R² ≈ -0.335**

This indicates that the challenge in Condition 3 is not only related to model choice, but also to the variability of degradation patterns between bearings.

**[Insert Figure 8 here: Actual vs predicted normalized RUL for Bearing3_1 using LSTM]**

**[Insert Figure 9 here: Actual vs predicted normalized RUL for Bearing3_5 using LSTM]**

**[Insert Table 6 here: Summary of real-data model performance]**

### Discussion

The real-data results confirm that the adopted methodology is effective, but also show that generalization becomes increasingly difficult when operating conditions change significantly.

Three main observations can be highlighted:

1. The baseline within the same condition was successful.  
2. Normalized RUL strongly improved cross-condition prediction in Condition 2.  
3. Condition 3 remained difficult even after introducing LSTM.  

These findings show that real degradation trajectories are much more variable than simulation-based ones, which explains the lower performance observed on the XJTU-SY dataset.

---

## IV.8 Discussion: Simulation Versus Real Data

A clear performance gap was observed between the simulation-based experiments and the real-data case study.

The simulation results were stronger because the degradation progression was:

- controlled
- structured
- associated with clean target labels
- generated under well-defined operating conditions

In contrast, the real-data experiments involved:

- more variable degradation paths  
- different lifetime lengths  
- measurement noise  
- stronger condition-to-condition changes  
- non-uniform degradation patterns across bearings  

For this reason, the higher performance on the simulation dataset should not be interpreted as a weakness of the methodology. Instead, it shows that the proposed framework works very well in a controlled degradation environment, while the real-data case study highlights the practical complexity of real prognostics problems.

In this project, the simulation part therefore represents the **main study**, whereas the XJTU-SY experiments serve as a **realistic application and validation case**.

**[Insert Table 7 here: Comparison between simulation-based and real-data experiments]**

---

## IV.9 Conclusion

This chapter presented the complete development and evaluation of the proposed RUL prediction models. Two complementary datasets were used: a simulation-generated induction motor degradation dataset and the real XJTU-SY run-to-failure bearing dataset.

The simulation study yielded the strongest results, especially with the Random Forest Regressor, which achieved **R² = 0.9551**. This confirms that the proposed pipeline is highly effective in a controlled degradation setting.

The real-data study showed that the same methodology can also produce meaningful results on real degradation sequences, especially after adopting **Normalized RUL**. Good cross-condition results were obtained in Condition 2, while Condition 3 remained more challenging. In that case, the LSTM model provided partial improvement on Bearing3_1 but failed to generalize to all bearings.

Overall, the results confirm that the project successfully developed a complete RUL prediction framework for predictive maintenance, combining a strong simulation-based core with a realistic real-data validation case.

---

## Suggested Figure and Table Placement Summary

### Figures
- **Figure 1:** Global workflow of the proposed RUL prediction framework  
- **Figure 2:** Full Simulink model of the induction motor degradation system  
- **Figure 3:** Random Forest actual vs predicted RUL on the Simulink dataset  
- **Figure 4:** LSTM actual vs predicted RUL on the Simulink dataset  
- **Figure 5:** LSTM training and validation loss curves on the Simulink dataset  
- **Figure 6:** Baseline actual vs predicted RUL within Condition 1  
- **Figure 7:** Actual vs predicted normalized RUL for Bearing2_2  
- **Figure 8:** Actual vs predicted normalized RUL for Bearing3_1 using LSTM  
- **Figure 9:** Actual vs predicted normalized RUL for Bearing3_5 using LSTM  

### Tables
- **Table 1:** Simulation severity levels and operating conditions  
- **Table 2:** XJTU-SY operating conditions and selected bearings  
- **Table 3:** Extracted features used in this study  
- **Table 4:** Evaluation metrics used in this study  
- **Table 5:** Summary of simulation-based model performance  
- **Table 6:** Summary of real-data model performance  
- **Table 7:** Comparison between simulation-based and real-data experiments  
