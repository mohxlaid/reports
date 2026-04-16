# Outer Race Fault RUL Prediction for Induction Motor Bearings

## 1. Project Overview

This README documents the complete workflow followed to study **Outer race bearing fault** using the **XJTU-SY bearing dataset** in a **Remaining Useful Life (RUL)** setting.

The goal of the work was **not** fault classification, but rather estimating the **remaining time before failure** from vibration-based degradation signals collected from a bearing test rig driven by an **AC induction motor**.

The work progressed in stages:

1. Start with a simple baseline inside one operating condition.
2. Evaluate generalization to new bearings of the same fault type.
3. Evaluate generalization across operating conditions.
4. Compare **Raw RUL** versus **Normalized RUL**.
5. Compare classical ML models and a deep learning sequence model.
6. Summarize the strengths and limitations of the final Outer race pipeline.

---

## 2. Problem Definition

### Objective
Estimate the **Remaining Useful Life (RUL)** of bearings affected by **Outer race fault**.

### Why RUL instead of classification?
In this project, the target is a **continuous value** representing the remaining lifetime before failure, rather than a discrete label such as healthy/faulty.

### Practical interpretation
If a bearing has a predicted low RUL, then the system is close to failure and maintenance should be scheduled soon.

---

## 3. Dataset

## 3.1 Dataset used
The project uses the **XJTU-SY bearing dataset**, which is suitable for RUL because it contains **run-to-failure sequences**.

## 3.2 Test rig characteristics
The data was collected from a bearing test platform based on an **AC induction motor**, with controlled operating conditions and full degradation sequences until failure.

## 3.3 Operating conditions
The dataset contains three conditions:

- **Condition 1:** `35Hz / 12kN`
- **Condition 2:** `37.5Hz / 11kN`
- **Condition 3:** `40Hz / 10kN`

## 3.4 Signal structure
Each sample is stored as a CSV file containing:

- Column 1: **Horizontal vibration**
- Column 2: **Vertical vibration**

Other details:

- Sampling frequency: **25.6 kHz**
- Length of each signal: **32768 points**
- One CSV captured every **1 minute**

## 3.5 Fault labels relevant to this study
Only **Outer race fault** sequences were considered in this report.

### Outer race bearings used
- **Condition 1:** `Bearing1_1`, `Bearing1_2`, `Bearing1_3`
- **Condition 2:** `Bearing2_2`, `Bearing2_4`, `Bearing2_5`
- **Condition 3:** `Bearing3_1`, `Bearing3_5`

---

## 4. Why Outer Race Was Chosen First

Outer race fault was selected as the first study case because:

- It is one of the most repeated fault types in the dataset.
- It provides multiple bearings across different conditions.
- It is suitable for staged experimentation from simple to more advanced models.

This made it a strong candidate for building a complete and coherent RUL workflow before moving later to another fault such as **Inner race**.

---

## 5. Methodology

## 5.1 Overall workflow
The full workflow followed in this project is:

1. Read the bearing CSV files in chronological order.
2. Extract features from horizontal and vertical vibration signals.
3. Build an RUL target for each time step.
4. Train regression models.
5. Evaluate on **unseen bearings**, not on random shuffled samples.
6. Compare results under different operating conditions.
7. Improve the target formulation using **Normalized RUL**.
8. Test a sequence model (**LSTM**) for difficult generalization cases.

---

## 5.2 Feature extraction
Time-domain features were extracted from each signal.

### Features used
For both horizontal and vertical vibration, the extracted features included:

- Mean
- Standard deviation
- RMS
- Maximum
- Minimum
- Peak-to-peak
- Skewness
- Kurtosis
- Crest factor
- Shape factor
- Impulse factor
- Margin factor

These features were used as inputs to the machine learning models.

---

## 5.3 Target construction

### Raw RUL
For a bearing with `N` files:

- First file -> high RUL
- Last file -> `RUL = 0`

Example for a bearing with 123 files:

- `1.csv -> 122`
- `2.csv -> 121`
- ...
- `123.csv -> 0`

Because one sample is recorded every minute, this RUL can be interpreted in **minutes to failure**.

### Normalized RUL
Later, the raw target was replaced by a **normalized RUL** target to reduce the effect of different run lengths across bearings.

This turned out to be a very important improvement for cross-condition generalization.

---

## 5.4 Train/test strategy

A key methodological choice in this project was to split data at the **bearing level**, not randomly.

### Why this is important
Randomly mixing samples from the same bearing into train and test would create **data leakage**, because nearby samples in a degradation trajectory are highly correlated.

### What was done instead
Entire bearings were used for training, and **different unseen bearings** were used for testing.

This makes the evaluation much more realistic.

---

## 6. Experimental Stages

## 6.1 Stage 1 - First baseline inside Condition 1

### Setup
- **Train:** `Bearing1_1 + Bearing1_2`
- **Test:** `Bearing1_3`
- **Model:** `RandomForestRegressor`
- **Features:** time-domain only
- **Target:** Raw RUL

### Result
- **MAE ≈ 26.26**
- **RMSE ≈ 29.91**
- **R² ≈ 0.57**

### Interpretation
This was the first successful baseline.
The model captured the **general degradation trend**, although it was not highly accurate point by point.

### Smoothed result
After applying smoothing to the predictions:

- **R² ≈ 0.586**

### Conclusion of Stage 1
This baseline was considered **good enough** to continue.

---

## 6.2 Stage 2 - Feature selection trial

A reduced version using only top features was tested.

### Observation
Using only top-ranked features did **not** improve the results.

### Conclusion
Keeping the full time-domain feature set was better than using only a small subset.

---

## 6.3 Stage 3 - Generalization to Condition 2 with the same fault type

### Goal
Check whether a model trained on **Outer race** under Condition 1 can generalize to **Outer race** bearings under Condition 2.

### Common training setup
- **Train:** `Bearing1_1 + Bearing1_2 + Bearing1_3`
- **Model:** `RandomForestRegressor`
- **Features:** time-domain
- **Post-processing:** smoothing

### Tests
- `Bearing2_2`
- `Bearing2_4`
- `Bearing2_5`

---

## 6.4 Stage 3A - Condition 2 using Raw RUL

### Test on `Bearing2_2`
After smoothing:

- **MAE = 20.37**
- **RMSE = 24.43**
- **R² = 0.7238**

**Judgment:** Excellent

### Test on `Bearing2_4`
After smoothing:

- **MAE = 16.02**
- **RMSE = 18.93**
- **R² = -1.44**

**Judgment:** Failure

### Test on `Bearing2_5`
After smoothing:

- **MAE = 114.21**
- **RMSE = 133.46**
- **R² = -0.860**

**Judgment:** Failure

### Conclusion of Raw RUL stage
Raw RUL produced **unstable generalization** across Condition 2 bearings.

---

## 6.5 Stage 3B - Condition 2 using Normalized RUL

To solve the instability caused by different degradation lengths, the target was changed from **Raw RUL** to **Normalized RUL**.

### Results after smoothing

#### `Bearing2_2`
- **R² = 0.7238**

#### `Bearing2_4`
- **MAE = 0.1601**
- **RMSE = 0.1930**
- **R² = 0.5736**

#### `Bearing2_5`
- **MAE = 0.1687**
- **RMSE = 0.2022**
- **R² = 0.5122**

### Conclusion of Stage 3
This was one of the most important findings of the entire Outer race study:

> **Normalized RUL was clearly better than Raw RUL for cross-condition evaluation when the bearing sequences had different lengths.**

This made the Condition 2 results much more stable and scientifically meaningful.

---

## 6.6 Stage 4 - Condition 3 using Random Forest

### Setup
- **Train:** `Bearing1_1 + Bearing1_2 + Bearing1_3`
- **Test:** `Bearing3_1`
- **Model:** `RandomForestRegressor`
- **Features:** time-domain
- **Target:** Normalized RUL
- **Post-processing:** smoothing

### Result
- **MAE = 0.3853**
- **RMSE = 0.4573**
- **R² = -1.507**

### Conclusion
The Random Forest pipeline that worked reasonably well in Condition 2 did **not** generalize well to Condition 3.

---

## 6.7 Stage 5 - LSTM for Condition 3

Because Condition 3 was more difficult, an **LSTM** sequence model was tested.

### Test on `Bearing3_1`

#### LSTM result
- **MAE = 0.1970**
- **RMSE = 0.2315**
- **R² = 0.3474**

#### After smoothing
- **R² = 0.3477**

### Interpretation
LSTM improved performance on `Bearing3_1` and became the **best model** tested for that bearing.

It captured:

- The global downward trend
- The later degradation behavior
- The near-failure descent better than the classical models

### Important note
The validation loss suggested **early overfitting**, but the final prediction was still better than the previous classical models for `Bearing3_1`.

---

## 6.8 Stage 6 - LSTM on `Bearing3_5`

The same LSTM was then tested on another Outer race bearing from Condition 3.

### Result
- **MAE ≈ 0.231**
- **RMSE ≈ 0.281**
- **R² ≈ -0.335**

### Interpretation
Although LSTM succeeded on `Bearing3_1`, it failed on `Bearing3_5`.

### Conclusion of Stage 6
The issue was no longer only about model choice.
The main challenge became the **difference in degradation trajectories from one bearing to another**.

---

## 7. Final Results Summary

## 7.1 Core results table

| Stage | Train | Test | Target | Model | Smoothing | MAE | RMSE | R² | Judgment |
|---|---|---|---|---|---|---:|---:|---:|---|
| Baseline C1 | B1_1 + B1_2 | B1_3 | Raw RUL | RF | No | 26.26 | 29.91 | 0.57 | Good |
| Baseline C1 | B1_1 + B1_2 | B1_3 | Raw RUL | RF | Yes | ~26.26 | 29.36 | 0.586 | Better |
| C2 | B1_1 + B1_2 + B1_3 | B2_2 | Raw RUL | RF | Yes | 20.37 | 24.43 | 0.724 | Excellent |
| C2 | B1_1 + B1_2 + B1_3 | B2_4 | Raw RUL | RF | Yes | 16.02 | 18.93 | -1.44 | Failure |
| C2 | B1_1 + B1_2 + B1_3 | B2_5 | Raw RUL | RF | Yes | 114.21 | 133.46 | -0.860 | Failure |
| C2 | B1_1 + B1_2 + B1_3 | B2_4 | Normalized RUL | RF | Yes | 0.1601 | 0.1930 | 0.5736 | Good |
| C2 | B1_1 + B1_2 + B1_3 | B2_5 | Normalized RUL | RF | Yes | 0.1687 | 0.2022 | 0.5122 | Good |
| C3 | B1_1 + B1_2 + B1_3 | B3_1 | Normalized RUL | RF | Yes | 0.3853 | 0.4573 | -1.507 | Failure |
| C3 | Feature sequences | B3_1 | Normalized RUL | LSTM | Yes | 0.1970 | 0.2315 | 0.3477 | Moderate success |
| C3 | Feature sequences | B3_5 | Normalized RUL | LSTM | Yes | 0.2310 | 0.2810 | -0.335 | Failure |

---

## 7.2 Most important findings

### 1. The baseline was valid
The first Random Forest model successfully learned the general degradation trend inside Condition 1.

### 2. Train/test methodology was sound
The split was done at the **bearing level**, which avoided data leakage and produced more reliable evaluation.

### 3. Normalized RUL was a major improvement
This was one of the strongest conclusions of the project.
It significantly improved cross-condition generalization in Condition 2.

### 4. Condition 3 remained difficult
Even after target normalization, the classical models struggled to generalize.

### 5. LSTM helped, but not uniformly
LSTM improved prediction for `Bearing3_1`, but failed on `Bearing3_5`.
So the model alone did not fully solve the variability problem.

---

## 8. Interpretation of the Outer Race Study

## What can be claimed confidently?
The implemented pipeline can estimate the **Remaining Useful Life** of bearings affected by **Outer race fault**, especially:

- inside **Condition 1**
- and across **Condition 2** when **Normalized RUL** is used

## What should be stated carefully?
The pipeline does **not** generalize equally well to all bearings under all conditions.
Condition 3 showed that some bearings remain difficult to predict.

## Best scientific wording
A fair final claim is:

> The obtained results are sufficient to demonstrate that the proposed pipeline can estimate the Remaining Useful Life of bearings affected by outer race fault, especially under Condition 1 and Condition 2. However, the observed performance degradation in some Condition 3 bearings indicates that the prediction capability is still condition-dependent and not fully generalizable across all operating scenarios.

---

## 9. Best Pipeline Obtained for Outer Race

## Best ML pipeline
- `RandomForestRegressor`
- Time-domain features
- **Normalized RUL**
- Smoothing
- Training on `Bearing1_1 + Bearing1_2 + Bearing1_3`

## Best DL outcome
- `LSTM`
- Best result obtained on `Bearing3_1`
- Better than classical models for that specific bearing

---

## 10. Limitations

The main limitations observed in the Outer race study were:

1. **Condition dependence**
   - Good performance in Condition 1 and Condition 2 does not guarantee the same in Condition 3.

2. **Bearing-to-bearing variability**
   - Different degradation trajectories can strongly affect performance.

3. **Limited number of bearings per condition**
   - This reduces the statistical breadth of the study.

4. **Model-specific instability**
   - LSTM improved one case but failed on another similar case.

---

## 11. Why the Methodology Was Correct

The methodology used in this work is considered valid because:

- The task was formulated as **RUL regression**, which matches the project objective.
- The dataset was appropriate for run-to-failure analysis.
- Feature extraction was consistent across all experiments.
- Train/test splitting was done by **whole bearing**, not by random sample.
- Cross-condition experiments were designed progressively.
- Target reformulation was introduced only after identifying a real limitation in Raw RUL.

This makes the methodology academically solid, even if it is not the most exhaustive possible evaluation protocol.

---

## 12. Visual Results

> Put your figures inside an `images/` folder next to this README.

### Suggested figure structure

```text
project/
├── README_outer_race_rul.md
└── images/
    ├── baseline_condition1_prediction.png
    ├── feature_importance_rf.png
    ├── condition2_bearing2_2_prediction.png
    ├── condition2_bearing2_4_raw_vs_norm.png
    ├── condition2_bearing2_5_raw_vs_norm.png
    ├── condition3_bearing3_1_rf.png
    ├── condition3_bearing3_1_lstm.png
    ├── condition3_bearing3_5_lstm.png
    └── lstm_loss_curve.png
```

### Figures to include

#### Baseline prediction inside Condition 1
![Baseline Condition 1](images/baseline_condition1_prediction.png)

#### Random Forest feature importance
![Feature Importance](images/feature_importance_rf.png)

#### Condition 2 - `Bearing2_2`
![Condition 2 - Bearing2_2](images/condition2_bearing2_2_prediction.png)

#### Raw vs Normalized RUL on `Bearing2_4`
![Bearing2_4 Raw vs Normalized](images/condition2_bearing2_4_raw_vs_norm.png)

#### Raw vs Normalized RUL on `Bearing2_5`
![Bearing2_5 Raw vs Normalized](images/condition2_bearing2_5_raw_vs_norm.png)

#### Random Forest on `Bearing3_1`
![Condition 3 - Bearing3_1 RF](images/condition3_bearing3_1_rf.png)

#### LSTM on `Bearing3_1`
![Condition 3 - Bearing3_1 LSTM](images/condition3_bearing3_1_lstm.png)

#### LSTM on `Bearing3_5`
![Condition 3 - Bearing3_5 LSTM](images/condition3_bearing3_5_lstm.png)

#### LSTM training history
![LSTM Loss Curve](images/lstm_loss_curve.png)

---

## 13. Recommended Project Structure

```text
src/
├── data_loader.py
├── features.py
├── build_dataset.py
├── train_baseline.py
├── train_condition2_outerrace_normalized.py
├── train_condition3_outerrace_normalized.py
├── train_lstm_feature_sequences.py
└── archive/
    ├── train_condition2_outerrace.py
    ├── train_mixed_conditions_normalized.py
    ├── train_mixed_conditions_fft_normalized.py
    ├── train_mixed_conditions_gbr_fft_normalized.py
    ├── train_top_features.py
    └── train_smoothing.py
```

---

## 14. Final Conclusion

The Outer race study was completed successfully as a full RUL case study.

### Final conclusion in plain words
- The project successfully built a **valid RUL prediction workflow** for Outer race fault.
- The best classical pipeline used **Random Forest + time-domain features + Normalized RUL + smoothing**.
- The model generalized well to **Condition 2** after target normalization.
- **Condition 3** remained difficult.
- **LSTM** improved one difficult case (`Bearing3_1`) but failed on another (`Bearing3_5`).
- Therefore, the Outer race case is **strong enough as a complete project chapter**, but still shows realistic limitations in generalization.

### Decision taken after this stage
The logical next step after completing Outer race was to stop further tuning on this fault and move to a second fault type, starting with **Inner race**.

---

## 15. Short Arabic Summary

تم في هذا المشروع دراسة عطل **Outer race** كمشكلة **Remaining Useful Life (RUL)** باستخدام بيانات الاهتزاز من مجموعة بيانات XJTU-SY. بدأ العمل ببناء نموذج أساسي داخل Condition 1 باستخدام `RandomForestRegressor`، ثم تم اختبار التعميم على Condition 2 وCondition 3. أظهرت النتائج أن استخدام **Normalized RUL** حسن التعميم بشكل واضح في Condition 2، بينما بقي Condition 3 أكثر صعوبة. كما حسّن **LSTM** الأداء على `Bearing3_1` لكنه لم ينجح على `Bearing3_5`. بشكل عام، تعتبر نتائج Outer race كافية لتقديم دراسة كاملة ومقنعة أكاديميًا، مع الإشارة بوضوح إلى أن قدرة النموذج على التعميم ما تزال مرتبطة بظروف التشغيل ومسار التدهور الخاص بكل bearing.
