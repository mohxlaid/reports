# Chapter IV: Development and Evaluation of Remaining Useful Life Prediction Models

## IV.1 Introduction

This chapter presents the development, implementation, and evaluation of the predictive models adopted in this work for **Remaining Useful Life (RUL)** estimation. The study was organized around two complementary experimental tracks. The first track relied on a **simulation-based dataset** generated from an induction motor model developed in Simulink/Simscape, where stator winding degradation was introduced in a controlled and progressive manner. The second track used a **real run-to-failure dataset**, namely the XJTU-SY bearing dataset, as a practical case study for validating the adopted methodology under realistic operating conditions.

The main objective of this chapter is not limited to reporting model outputs, but rather to describe the complete workflow followed in this project: dataset definition, signal preparation, feature extraction, target construction, model training, performance evaluation, and interpretation of results. Since the problem addressed in this work is an RUL estimation problem, all developed models were treated as **regression models**, and their performance was evaluated using regression-oriented metrics.

Another important aspect of this chapter is the comparison between a **controlled simulation environment** and a **real industrial-like degradation dataset**. This comparison makes it possible to discuss not only the predictive capabilities of the models, but also the effect of data nature, variability, and operating conditions on model generalization. In this sense, the simulation part constitutes the principal axis of the project, while the XJTU-SY experiments provide a realistic application case that highlights the practical challenges of prognostics.

**[Insert Figure 1 here: Global workflow of the proposed RUL prediction framework]**

---

## IV.2 Overview of the Adopted Datasets

### IV.2.1 Simulink-Based Degradation Dataset

A simulation-based dataset was developed to represent a controlled degradation scenario in an induction motor. The selected simulated fault was **stator winding degradation**, which was modeled progressively through discrete severity levels rather than as an abrupt failure. This choice made it possible to generate structured degradation trajectories suitable for RUL prediction.

The Simulink model included the basic electrical and mechanical subsystems of an induction motor system, namely the three-phase source, induction motor block, mechanical load, and signal acquisition blocks. During the simulations, the degradation severity was progressively increased, and signals such as **rotor speed** and **electromagnetic torque** were recorded. These signals were later transformed into time-domain features and associated with normalized RUL labels.

The simulation dataset was organized under three operating conditions, denoted here as **Condition A**, **Condition B**, and **Condition C**. In the adopted experimental setup, the models were trained on data generated under Conditions A and B, then evaluated on Condition C to test their ability to generalize to an unseen operating regime.

**[Insert Figure 2 here: Full Simulink model of the induction motor degradation system]**

**[Insert Table 1 here: Simulation severity levels and operating conditions]**

### IV.2.2 Real Run-to-Failure Dataset: XJTU-SY

For the real-data case study, this work used the **XJTU-SY bearing dataset**, which is a run-to-failure dataset acquired from a bearing test rig driven by an AC induction motor. The dataset contains complete degradation sequences from the healthy state until failure, making it appropriate for prognostics and RUL prediction rather than simple fault classification.

The dataset includes **three operating conditions**:

- **Condition 1:** 35 Hz / 12 kN  
- **Condition 2:** 37.5 Hz / 11 kN  
- **Condition 3:** 40 Hz / 10 kN  

Each condition contains several bearings with different final fault types. In this project, the main real-data experiments were conducted on **outer race faults**, since this fault category offered the most consistent and sufficient number of degradation sequences for a structured RUL study.

For each measurement instant, one CSV file is available. Each file contains two vibration channels:

- **Horizontal vibration**
- **Vertical vibration**

The sampling frequency is **25.6 kHz**, each signal segment contains **32768 samples**, and a new acquisition is recorded every **one minute**. This structure makes the dataset naturally suitable for run-to-failure sequence analysis.

The selected bearings used in this study were:

- **Condition 1:** Bearing1_1, Bearing1_2, Bearing1_3  
- **Condition 2:** Bearing2_2, Bearing2_4, Bearing2_5  
- **Condition 3:** Bearing3_1, Bearing3_5  

These bearings all correspond to the **outer race fault type**, which ensured consistency during the main comparative experiments.

**[Insert Table 2 here: XJTU-SY operating conditions and selected bearings]**

---

## IV.3 Data Preprocessing and Target Construction

### IV.3.1 Signal Preparation

Before model training, the acquired signals were organized according to their chronological order. Since the adopted task is a run-to-failure RUL estimation problem, preserving the temporal order of samples is essential. Each vibration file in the XJTU-SY dataset represents one time step in the degradation process, and the sequence of files corresponds to the progressive deterioration of the bearing.

Similarly, in the simulation dataset, each generated run corresponds to a controlled degradation state. The outputs collected from the Simulink model were organized so that each run represented one point along a progressive degradation trajectory.

No class labels were used, since the task is not classification-based. Instead, each sample was associated with a continuous target representing the remaining useful life.

### IV.3.2 Feature Extraction

Rather than training the models directly on raw signals, the project first extracted handcrafted features that summarize the statistical behavior of each signal segment. These features were mainly derived from the **time domain**, since this approach proved effective in both the simulation and real-data parts.

The main extracted features included:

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

For the XJTU-SY dataset, these features were extracted from both the horizontal and vertical vibration signals. For the simulation dataset, the same philosophy was followed, but the features were computed from the recorded speed and torque signals.

These features were selected because they describe important degradation-related characteristics such as signal energy, variability, asymmetry, impulsiveness, and amplitude changes. In bearing degradation analysis, these properties are often strongly correlated with the progression of damage.

**[Insert Table 3 here: Extracted features used in this study]**

### IV.3.3 RUL Target Construction

A central step in this work was the construction of the target variable.

For the **real dataset**, the RUL target was built from the run-to-failure sequence itself. If a given bearing contains \(N\) files, then the last file corresponds to **RUL = 0**, while earlier files are assigned higher RUL values according to their distance from failure.

For the **simulation dataset**, the target was built from the ordered degradation severity levels. Since the degradation progression was designed manually, the severity ladder was directly transformed into normalized RUL values ranging from **1.0** for the healthy state to **0.0** for the most degraded state.

This dual strategy allowed both datasets to be treated within a common RUL prediction framework.

### IV.3.4 Data Normalization

During the real-data experiments, it became clear that using **raw RUL values** was not always suitable when comparing bearings with different run-to-failure lengths. Bearings with longer or shorter lifetimes generated targets on different scales, which negatively affected model generalization.

To address this issue, this work adopted **Normalized RUL**, defined so that:

- **1.0** corresponds to the beginning of degradation (healthy/early stage)
- **0.0** corresponds to failure or the final recorded point

This normalization step significantly improved cross-condition generalization in the XJTU-SY experiments and became part of the best-performing pipeline for the outer race case study.

### IV.3.5 Training and Testing Split

The training and testing strategy was designed to evaluate not only interpolation inside the same condition, but also generalization across different operating conditions.

In the real-data experiments:

- The initial baseline was developed within **Condition 1**  
- Cross-condition testing was then performed on **Condition 2**
- A harder generalization test was finally conducted on **Condition 3**

In the simulation experiments:

- Training was performed on **Conditions A and B**
- Testing was conducted on **Condition C**

This setup made it possible to examine whether the models were learning meaningful degradation patterns or merely memorizing a specific operating regime.

---

## IV.4 RUL Model Development

### IV.4.1 Random Forest Regressor

The first and most important baseline model adopted in this work was the **Random Forest Regressor**. This model was selected because it is robust, easy to train, relatively interpretable, and well suited to datasets where handcrafted statistical features are used as inputs.

Random Forest was used throughout both the simulation and real-data experiments. In particular, it became the strongest baseline for:

- Baseline modeling within Condition 1
- Cross-condition outer race experiments on Condition 2
- Simulation-based RUL prediction on the Simulink dataset

The model hyperparameters were selected to provide a reasonable trade-off between generalization and stability. The main configuration used in the project relied on:

- `n_estimators = 300`
- `max_depth = 10`
- `min_samples_split = 5`
- `min_samples_leaf = 2`
- `random_state = 42`

This model also allowed the extraction of **feature importance**, which was useful for interpreting which signal descriptors contributed most to RUL prediction.

### IV.4.2 Gradient Boosting Regressor

A Gradient Boosting model was explored during the real-data experiments as a comparative approach. The objective of this trial was to verify whether a boosting-based regressor could provide smoother or more accurate predictions than Random Forest, especially on the more difficult outer race cases.

However, the results obtained with this model were not more convincing than those of the Random Forest baseline. Consequently, Random Forest was retained as the main classical machine learning model in this project.

### IV.4.3 Long Short-Term Memory (LSTM)

Because RUL estimation is intrinsically linked to temporal progression, the study also investigated a **Long Short-Term Memory (LSTM)** model. Unlike Random Forest, which operates on independent feature vectors, LSTM is capable of modeling temporal dependencies by processing sequences of feature vectors over time.

In this work, LSTM was not trained on raw vibration signals directly. Instead, it was trained on **feature sequences**, meaning that the statistical features extracted from consecutive signal segments were grouped into ordered windows and presented to the network as temporal input sequences.

The LSTM architecture used in this work included:

- One LSTM layer
- Dropout for regularization
- Dense hidden layer
- Final regression output layer

This model was mainly used in the following contexts:

- Comparative deep learning modeling on the Simulink dataset
- Cross-condition outer race generalization on the harder Condition 3 bearings

### IV.4.4 Baseline and Comparative Modeling

The overall modeling strategy followed a progressive logic:

1. Start with a stable classical baseline using Random Forest  
2. Evaluate its behavior inside and across operating conditions  
3. Improve target construction using Normalized RUL  
4. Introduce LSTM when cross-condition temporal modeling became necessary  

This structure ensured that the project remained methodologically clear and interpretable, rather than relying directly on a complex deep learning model without a baseline reference.

---

## IV.5 Model Training and Implementation

### IV.5.1 Training Procedure

The training procedure followed the same high-level steps in both simulation and real-data experiments:

1. Read the ordered signal files  
2. Extract handcrafted statistical features  
3. Build the target variable (raw or normalized RUL)  
4. Split data into training and testing subsets according to the experiment design  
5. Train the regression model  
6. Predict RUL on the testing subset  
7. Evaluate performance using regression metrics  

For Random Forest, the input to the model was a feature matrix where each row corresponded to a signal segment or run.

For LSTM, the feature matrix was transformed into sequences using a sliding-window strategy so that each prediction depended on a short temporal history rather than a single feature vector.

### IV.5.2 Sequence Preparation for LSTM

For the LSTM experiments, a fixed sequence length was used to convert consecutive feature vectors into temporal sequences. Each sequence represents a short degradation trajectory, while the target corresponds to the normalized RUL associated with the last time step in that sequence.

This step was particularly important in the Condition 3 experiments, where the degradation patterns were harder to model with static regressors.

### IV.5.3 Smoothing Strategy

In several Random Forest experiments, a **moving average smoothing** step was applied to the predicted RUL sequence. The main purpose of this step was to reduce short-term fluctuations and make the predictions more consistent with the expected monotonic degradation trend.

In the outer race experiments, smoothing proved useful in some cases, especially when combined with Normalized RUL. However, it was not universally beneficial. For example, in the simulation baseline, the raw Random Forest prediction was already strong and smoothing slightly degraded the final performance.

### IV.5.4 Implementation Environment

The full implementation was carried out in Python for the machine learning and deep learning parts, while MATLAB/Simulink was used for the simulation-based dataset generation. The codebase was organized into separate scripts for:

- data loading
- feature extraction
- dataset building
- baseline training
- cross-condition experiments
- LSTM sequence modeling

This modular organization allowed the project to grow gradually while keeping the experiments reproducible and interpretable.

---

## IV.6 Model Evaluation Metrics

Since the project addresses a continuous RUL estimation problem, the models were evaluated using **regression metrics** rather than classification metrics. The adopted metrics were:

### IV.6.1 Mean Absolute Error (MAE)

MAE measures the average absolute difference between the true RUL and the predicted RUL. It gives an intuitive estimate of how far the predictions are from the real values.

### IV.6.2 Root Mean Squared Error (RMSE)

RMSE measures the square root of the average squared prediction error. Compared with MAE, it penalizes larger errors more strongly, making it useful when severe prediction deviations must be highlighted.

### IV.6.3 Coefficient of Determination (R²)

R² evaluates how well the model explains the variability of the target. It is particularly useful in this work because it reflects how closely the predicted degradation trajectory follows the true degradation trend.

In this project:

- **High positive R²** indicates good tracking of the degradation evolution
- **R² near zero** indicates weak explanatory power
- **Negative R²** indicates that the model failed to generalize adequately

**[Insert Table 6 here: Evaluation metrics used in this study]**

---

## IV.7 Results and Discussion

### IV.7.1 Results on the Simulink-Based Dataset

The simulation-based experiments produced the strongest and most stable results in the whole project. This was expected because the degradation progression was generated in a controlled environment, with clearly defined severity levels and operating conditions.

#### A) Random Forest on Simulink

The Random Forest baseline achieved excellent performance on the simulation dataset. When trained on Conditions A and B and tested on Condition C, it reached:

- **MAE = 0.0659**
- **RMSE = 0.0745**
- **R² = 0.9551**

This result indicates that the model captured the degradation pattern with very high accuracy, even under an unseen operating condition. It also confirms that the time-domain features extracted from rotor speed and electromagnetic torque were sufficient to represent the simulated degradation process effectively.

Smoothing was also tested, but in this case it slightly reduced the predictive quality, lowering the coefficient of determination to approximately **0.9325**. This means that the raw prediction was already smooth and accurate enough, and post-processing was not necessary.

**[Insert Figure 3 here: Random Forest actual vs predicted RUL on the Simulink dataset]**

#### B) LSTM on Simulink

The LSTM model also produced good results on the simulation dataset. Its performance reached:

- **MAE = 0.0928**
- **RMSE = 0.1422**
- **R² = 0.8316**

Although this performance is clearly lower than that of the Random Forest baseline, it still demonstrates that the sequence-based model was able to learn the general degradation trend.

The comparison between the two models suggests that the simulation dataset is sufficiently structured and predictable for handcrafted features combined with a classical regressor to outperform a more complex temporal neural network.

**[Insert Figure 4 here: LSTM actual vs predicted RUL on the Simulink dataset]**

**[Insert Figure 5 here: LSTM training and validation loss curves on the Simulink dataset]**

#### C) Discussion of Simulation Results

The superiority of Random Forest on the simulation dataset can be explained by the controlled nature of the generated degradation. The fault severity evolved through clearly separated levels, and the extracted features from speed and torque already summarized the degradation behavior effectively. In such a structured case, the classical regression model was able to exploit the patterns more efficiently than the sequence-based deep learning model.

Overall, the simulation study confirmed that the developed methodology is fully capable of learning a meaningful RUL mapping when the degradation process is well defined and the operating conditions remain controlled.

**[Insert Table 4 here: Summary of simulation-based model performance]**

---

### IV.7.2 Real-Data Case Study: XJTU-SY Outer Race Fault

The real-data case study was intentionally focused on the **outer race fault**, because this fault type provided multiple run-to-failure bearings across the three operating conditions. This allowed the project to investigate both intra-condition and cross-condition generalization.

#### A) Baseline within Condition 1

The first real-data baseline was established using:

- **Training set:** Bearing1_1 + Bearing1_2  
- **Testing set:** Bearing1_3  

Using the Random Forest Regressor with time-domain vibration features, the model achieved:

- **MAE ≈ 26.26**
- **RMSE ≈ 29.91**
- **R² ≈ 0.57**

After smoothing, the coefficient of determination improved slightly to approximately **0.586**.

This result represents a valid baseline because the model was able to capture the general degradation trend within the same operating condition, although the point-by-point prediction was still imperfect. Feature importance analysis also showed that the most influential descriptors came mainly from the **horizontal vibration channel**, particularly features such as `h_max`, `h_std`, `h_rms`, and `h_ptp`.

**[Insert Figure 6 here: Baseline actual vs predicted RUL within Condition 1]**

#### B) Cross-Condition Generalization in Condition 2

The next step was to evaluate whether the model trained on Condition 1 outer race bearings could generalize to outer race bearings from Condition 2.

Initially, when **raw RUL** was used as the target, the results were unstable: the model generalized well to one bearing but failed on others. This behavior suggested that the difference in sequence lengths between bearings negatively affected generalization.

To overcome this limitation, the target was reformulated as **Normalized RUL**. This modification significantly improved the Condition 2 results:

- **Bearing2_2:** R² = **0.7238**
- **Bearing2_4:** R² = **0.5736**
- **Bearing2_5:** R² = **0.5122**

These results demonstrate that the use of normalized targets is more appropriate when comparing degradation trajectories of unequal lengths. After this change, the Random Forest model combined with time-domain features and smoothing became the best-performing classical pipeline for the outer race case study.

**[Insert Figure 7 here: Actual vs predicted normalized RUL for Bearing2_2]**

#### C) Condition 3 and the Limits of Generalization

Condition 3 represented the hardest real-data scenario in this project. When the Random Forest model trained on Condition 1 outer race bearings was applied to **Bearing3_1**, the result remained poor, and the coefficient of determination was negative. This indicates that the classical model was unable to generalize adequately to this more distant operating regime.

To improve the situation, the study introduced an LSTM model based on feature sequences. On **Bearing3_1**, the LSTM achieved:

- **MAE = 0.1970**
- **RMSE = 0.2315**
- **R² = 0.3474**

This was the best result obtained on Condition 3 and clearly outperformed the previous classical models on that bearing.

However, this improvement did not generalize to all Condition 3 bearings. On **Bearing3_5**, the LSTM performance deteriorated again:

- **MAE ≈ 0.231**
- **RMSE ≈ 0.281**
- **R² ≈ -0.335**

This means that, although LSTM was beneficial for Bearing3_1, it did not solve the generalization issue for all outer race degradation trajectories. The likely explanation is that the degradation path of Bearing3_5 differs substantially from the patterns seen during training.

**[Insert Figure 8 here: Actual vs predicted normalized RUL for Bearing3_1 using LSTM]**

**[Insert Figure 9 here: Actual vs predicted normalized RUL for Bearing3_5 using LSTM]**

#### D) Discussion of Real-Data Results

The real-data results reveal three important findings.

First, the **baseline within the same condition** is feasible and yields meaningful performance. This confirms that the selected time-domain vibration features are relevant for representing outer race degradation.

Second, **Normalized RUL** is a crucial improvement for cross-condition prediction. Without normalization, the model struggled to reconcile bearings with different lifetime lengths; after normalization, Condition 2 performance became significantly more stable.

Third, **Condition 3 remains challenging**, even after moving from Random Forest to LSTM. This shows that the difficulty is not only due to model choice, but also to the intrinsic variability of real degradation trajectories across bearings and operating conditions.

**[Insert Table 5 here: Summary of real-data model performance on XJTU-SY]**

---

## IV.8 Discussion: Simulation Versus Real Data

One of the most important observations in this work is the clear performance gap between the simulation-based experiments and the real-data experiments.

The simulation results were much stronger because the degradation process was:

- designed explicitly
- progressively controlled
- recorded under clean and structured conditions
- associated with clear target labels

In contrast, the real dataset introduced several additional difficulties:

- larger variability between bearings
- less uniform degradation trajectories
- more complex condition changes
- measurement noise and real-world fluctuations
- different sequence lengths across run-to-failure records

Therefore, the fact that the simulation dataset yielded higher performance does not indicate a weakness in the methodology. On the contrary, it confirms that the modeling pipeline is valid in a controlled environment, while the real-data case study highlights the additional challenges encountered in practical prognostics applications.

This distinction is scientifically important. The simulation part serves as the **principal and controlled proof of concept**, whereas the XJTU-SY experiments act as a **realistic application and validation step**. Together, they provide a coherent and well-balanced predictive maintenance study.

**[Insert Table 7 here: Comparison between simulation-based and real-data experiments]**

---

## IV.9 Best Model Selection

Based on the obtained results, the best models can be summarized as follows:

- **Best overall model on the simulation dataset:**  
  **Random Forest Regressor**, with **R² = 0.9551**

- **Best classical machine learning pipeline on the real dataset:**  
  **Random Forest + time-domain features + Normalized RUL + smoothing**

- **Best deep learning result on the real dataset:**  
  **LSTM on Bearing3_1**, with **R² = 0.3474**

These results confirm that the best model depends strongly on the data characteristics. In the structured simulation environment, Random Forest was clearly sufficient and even superior to LSTM. In the real-data setting, the same model remained effective for Condition 1 and Condition 2, but LSTM became useful in the more difficult Condition 3 case.

---

## IV.10 Limitations of the Present Study

Despite the encouraging results, several limitations remain.

First, the real-data part focused mainly on the **outer race fault**, while **inner race** was not yet fully developed in the current chapter. This means that the conclusions cannot be generalized to all bearing fault categories without further experiments.

Second, the LSTM experiments were limited to selected cases, mainly due to time and project scope constraints. A more extensive study could investigate alternative sequence lengths, additional architectures, or raw-signal-based deep learning.

Third, the simulation dataset was built around one main fault type, namely stator winding degradation. Although this is sufficient for a strong project core, extending the simulation part to additional fault families could enrich the study in future work.

Finally, the real-data results show that cross-condition generalization remains a difficult problem, especially when the degradation paths differ significantly between bearings.

---

## IV.11 Conclusion

This chapter presented the complete development and evaluation process of the proposed RUL prediction models. Two complementary datasets were used: a **Simulink-based induction motor degradation dataset** and the **XJTU-SY real run-to-failure bearing dataset**.

The simulation study demonstrated that the proposed methodology is highly effective in a controlled environment. In particular, the Random Forest model achieved excellent performance with **R² = 0.9551**, confirming that the selected time-domain features and normalized target construction were suitable for RUL estimation.

The real-data case study showed that the same methodology can also provide useful results on real degradation sequences, especially after adopting **Normalized RUL**. Good cross-condition results were obtained on Condition 2, while Condition 3 remained more challenging. The LSTM model provided a partial improvement on Bearing3_1, but not on all bearings.

Overall, the results confirm that the project achieved its principal objective: developing and evaluating a complete RUL prediction workflow for predictive maintenance, combining a strong simulation-based study with a realistic real-data application. The chapter also highlighted the importance of target construction, feature design, and operating-condition variability in prognostics problems.

---

## Suggested Figure and Table Placement Summary

### Figures
- **Figure 1:** Global workflow of the proposed RUL prediction framework  
- **Figure 2:** Full Simulink model of the induction motor degradation system  
- **Figure 3:** Random Forest actual vs predicted RUL on the Simulink dataset  
- **Figure 4:** LSTM actual vs predicted RUL on the Simulink dataset  
- **Figure 5:** LSTM training and validation loss on the Simulink dataset  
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
