# R-GWO-BiLSTM: Refined Grey Wolf Optimisation for Wearable Fall Detection

Research implementation accompanying the manuscript **An IoT-Oriented Metaheuristic-Optimized BiLSTM Framework for Fall Detection with Applications to Elderly and Disabled People**.

## Overview

R-GWO-BiLSTM combines bidirectional temporal learning with Grey Wolf Optimisation (GWO), multi-seed candidate selection and validation-based decision threshold calibration. The framework distinguishes falls from activities of daily living (ADLs) using six-channel wearable inertial measurements.

The refinement concerns model configuration and operating-point selection; it does not introduce a new GWO position-update rule. The intended application is fall monitoring for elderly and disabled people. The experiments use controlled recordings and do not establish clinical validity or real-world wearable deployment performance.

## IoT-Oriented System Architecture

The conceptual architecture integrates wearable sensing, data acquisition, preprocessing, temporal classification and potential remote fall notification. Sensing and communication components illustrate intended integration rather than a physically deployed system.

<p align="center">
  <img src="Results/SystemModel.png" width="850" alt="Conceptual IoT-oriented fall detection system">
</p>

## Datasets and Evaluation

| Characteristic | MobiFall v2.0 | SisFall |
|:---|:---|:---|
| Participants | 24 | 38 |
| Sensor inputs | Accelerometer and gyroscope | Selected accelerometer and gyroscope |
| Processed sampling frequency | 100 Hz | 100 Hz |
| Observation window | 2 seconds | 2 seconds |
| Model input | 200 × 6 | 200 × 6 |
| Evaluation | Subject-independent holdout and five-fold validation | Independent retraining and subject-independent holdout |

The original MobiFall holdout uses 16 training, four validation and four test participants. SisFall includes 23 younger and 15 older participants. The MobiFall-selected configuration is retrained on SisFall without transferring fitted weights or conducting a new GWO search.

Dataset sources:
- MobiFall: [Original dataset publication](https://doi.org/10.1109/BIBE.2013.6701629) and [extended dataset publication](https://doi.org/10.4018/IJMSTR.2014010103).
- SisFall: [Original dataset publication](https://doi.org/10.3390/s17010198).

## Implementation Notebooks

The repository includes the original implementation and three additional experimental notebooks.

| Notebook | Purpose |
|:---|:---|
| `GWO_BiLSTM.ipynb` | Original MobiFall preprocessing, GWO search, candidate refinement, training and evaluation |
| `GWO_BiLSTM_SiSFALL.ipynb` | Independent SisFall retraining and evaluation |
| `R_GWO_BiLSTM_Optimization_and_Ablation.ipynb` | Matched-budget optimizer comparisons and controlled ablation experiments |
| `R_GWO_BiLSTM_IoT_Deployment_and_Computational_Efficiency.ipynb` | CPU benchmarking, resource analysis and deployment-oriented assessment |

See the [repository file listing](https://github.com/shahid3167/R-GWO-BiLSTM-Fall-Detection) for notebook locations and the accompanying PDF plots.

## Methodology

1. Synchronise and resample inertial measurements, construct two-second windows and normalise using training-derived parameters.
2. Separate participants across training, validation and testing partitions.
3. Search BiLSTM hyperparameters using conventional GWO with 10 agents and 15 iterations. The fitness objective is `J(λ) = 1 − PR-AUC(validation)(λ)`, using Keras PR-AUC rather than average precision.
4. Re-evaluate the five leading candidates using seeds 42, 52 and 62. Select the highest mean validation PR-AUC, with lower sample standard deviation as the tie-breaker.
5. Train the selected configuration and select the decision threshold by maximising validation Matthews correlation coefficient (MCC).
6. Lock the threshold before evaluating unseen test participants.

<p align="center">
  <img src="Results/GWO.png" width="850" alt="Grey Wolf Optimizer search mechanism">
</p>

### Selected Model Configuration

| Parameter | Value |
|:---|:---|
| First BiLSTM layer | 62 units per direction |
| Second BiLSTM layer | 17 units per direction |
| Dropout | 0.425933 |
| Learning rate | Approximately 0.00054327 |
| Batch size | 64 |
| Output activation | Sigmoid |
| Trainable parameters | 54,689 |

## Experimental Results

### Subject-Independent Holdout Performance

| Metric | MobiFall v2.0 | SisFall |
|:---|---:|---:|
| Accuracy | 99.16% | 99.81% |
| Precision | 100.00% | 100.00% |
| Sensitivity | 66.67% | 95.47% |
| Specificity | 100.00% | 100.00% |
| F1-score | 80.00% | 97.68% |
| Decision threshold | 0.92 | 0.69 |

The MobiFall holdout contains 16 missed fall windows and no false positives. High accuracy should therefore be interpreted alongside fall sensitivity.

### Five-Fold Subject-Level Validation on MobiFall

| Metric | Mean ± standard deviation |
|:---|---:|
| Accuracy | 97.15 ± 1.90% |
| Sensitivity | 88.75 ± 8.57% |
| F1-score | 69.39 ± 16.30% |

### Optimisation and Ablation

Controlled experiments examine GWO against random search and particle swarm optimisation under a matched candidate-evaluation budget, multi-seed candidate selection, and decision threshold calibration. The results identify trade-offs rather than uniform superiority across metrics.

### Computational Efficiency

| Metric | R-GWO-BiLSTM |
|:---|---:|
| Trainable parameters | 54,689 |
| Affine MACs per window | 10.582 million |
| Parameter reduction relative to baseline | 31.37% |
| Affine MAC reduction relative to baseline | 31.12% |
| Float32 parameter storage | 0.218756 MB |
| Keras checkpoint archive | 0.720266 MB |
| Historical batch-amortised inference | 0.4049 ms/window |
| Median cloud CPU single-window inference | 25.36 ms |
| Median local CPU processing | 24.97 ms |

Affine MACs are not a complete FLOP count. Historical batch-amortised timing and single-window CPU timing describe different measurement protocols. Neither establishes wearable-device latency or fall-onset-to-alert time.

## Figures and Experimental Outputs

The repository includes PDF plots accompanying the manuscript, covering classification performance, participant-level evaluation, optimisation and ablation, multi-seed assessment and computational efficiency. The PDF format preserves publication-quality graphics.

## Reproducing the Experiments

1. Clone the repository using `git clone https://github.com/shahid3167/R-GWO-BiLSTM-Fall-Detection.git`.
2. Obtain the datasets from their authorised sources and follow their usage conditions.
3. Open the relevant notebook in Google Colab or Jupyter.
4. Review the notebook environment setup and configure dataset and output paths for your environment.
5. Execute the cells sequentially, beginning with the original MobiFall implementation and retaining any artifacts required by the additional notebooks.

The original training environment used Python 3.13.15, TensorFlow 2.20.0 and an NVIDIA Tesla T4 GPU. The deployment-oriented benchmark used a separately documented cloud CPU configuration. Consult each notebook for its dependencies, seeds and execution settings.

## Limitations

The datasets primarily contain simulated falls, and the independent test cohorts are limited. SisFall provides some older-adult coverage, but neither dataset establishes performance in a dedicated disability cohort. Offline window classification and cloud CPU benchmarking do not demonstrate continuous real-world wearable monitoring, energy efficiency or wireless alert delivery.

## Citation

Abdulrahman A. Alzahrani, Shahid Hussain and Sahbi Boubaker. **An IoT-Oriented Metaheuristic-Optimized BiLSTM Framework for Fall Detection with Applications to Elderly and Disabled People.** Manuscript prepared for *Scientific Reports*.

Publication details and DOI will be added when available.

## Authors

- **Abdulrahman A. Alzahrani**, University of Jeddah and King Salman Center for Disability Research, Saudi Arabia. Email: aasalzahrani1@uj.edu.sa
- **Shahid Hussain**, Atlantic Technological University (ATU), Galway, Ireland. Email: shahid.hussain@atu.ie
- **Sahbi Boubaker**, University of Jeddah, Saudi Arabia. Email: sboubaker@uj.edu.sa

## License and Data Availability

The implementation is licensed under the MIT License as stated in the repository's existing README. See [LICENSE](LICENSE) for details. The datasets remain subject to their original access, citation and redistribution conditions.
