# MachineMitra – Machine Learning

MachineMitra incorporates machine learning techniques to support predictive maintenance through vibration analysis and process failure classification.

## 1. Bearing Fault Detection – CWRU Bearing Dataset

A Random Forest classifier was developed to identify bearing faults using vibration signal features extracted through Fast Fourier Transform (FFT).

| Parameter | Details |
|---|---|
| Dataset | CWRU Bearing Dataset |
| Total Samples | 1,682 vibration samples |
| Feature Extraction | Fast Fourier Transform (FFT) |
| Algorithm | Random Forest Classifier |
| Validation Method | Leave-One-Load-Out Cross-Validation |
| Training Approach | Train on 3 loads and test on 1 unseen load |
| Validation Rounds | 4 |
| Approx. Training Samples per Round | 1,260 |
| Approx. Testing Samples per Round | 420 |
| Recorded Accuracy | 99.6% |

## 2. Process Failure Prediction – AI4I 2020 Dataset

The AI4I 2020 Predictive Maintenance Dataset was used for process failure classification.

| Parameter | Details |
|---|---|
| Dataset | AI4I 2020 Predictive Maintenance Dataset |
| Total Records | 10,000 |
| Training Records | 7,000 (70%) |
| Testing Records | 3,000 (30%) |
| Split | 70:30 |

### Testing Data Distribution

| Failure Category | Records |
|---|---:|
| No Failure | 2,901 |
| Heat Dissipation Failure | 34 |
| Power Failure | 28 |
| Overstrain Failure | 24 |
| Tool Wear Failure | 13 |
| **Total** | **3,000** |

**Note:** The recorded accuracy of 99.6% applies to the CWRU-based Random Forest classifier only. It does not represent the AI4I 2020 model accuracy.

## 3. Machine Learning Purpose

- Analyse vibration features for bearing fault detection.
- Support process failure classification.
- Assist predictive maintenance and machine condition analysis.

## 4. Model Files

Model training scripts, trained model files, datasets and evaluation outputs can be organised in the following subfolders as the corresponding files are added:

- `training/`
- `model/`
- `dataset/`
- `evaluation/`
