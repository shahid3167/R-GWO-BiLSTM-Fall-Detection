
# R-GWO-BiLSTM Implementation

This directory contains the Jupyter notebook implementations of the **Refined Grey Wolf Optimisation-based Bidirectional Long Short-Term Memory (R-GWO-BiLSTM)** framework for IoT-oriented fall detection with applications to elderly and disabled people.

The notebooks accompany the research manuscript:

**An IoT-Oriented Metaheuristic-Optimized BiLSTM Framework for Fall Detection with Applications to Elderly and Disabled People**

## Implementation Notebooks

| Notebook | Description |
|:---------|:------------|
| `R_GWO_BiLSTM.ipynb` | Main framework implementation and MobiFall v2.0 evaluation. |
| `GWO_BiLSTM_SiSFALL.ipynb` | Independent model retraining and evaluation using the SisFall dataset. |
| `R_GWO_BiLSTM_Optimization_and_Ablation.ipynb` | Optimizer comparisons, controlled ablation experiments and model refinement analysis. |
| `R_GWO_BiLSTM_IoT_Deployment_and_Computational_Efficiency.ipynb` | CPU benchmarking, computational complexity and IoT-oriented deployment feasibility analysis. |

## 1. Main R-GWO-BiLSTM Implementation

**Notebook:** `R_GWO_BiLSTM.ipynb`

The main experimental workflow includes:

- MobiFall v2.0 dataset loading and preprocessing.
- Accelerometer and gyroscope signal processing.
- Temporal observation window generation.
- Subject-independent training, validation and testing.
- Baseline BiLSTM model development.
- Grey Wolf Optimisation for hyperparameter selection.
- Multi-seed candidate evaluation and selection.
- Validation-based classification threshold optimisation.
- Final classification performance evaluation.
- Computational complexity and inference analysis.

## 2. Independent SisFall Evaluation

**Notebook:** `GWO_BiLSTM_SiSFALL.ipynb`

This notebook evaluates the selected model configuration using the independent SisFall dataset.

The experimental workflow includes:

- SisFall dataset loading and preprocessing.
- Inertial sensor signal harmonisation.
- Temporal window generation and feature normalisation.
- Subject-independent data partitioning.
- Model retraining using the selected architecture and hyperparameters.
- Validation-based threshold calibration.
- Classification performance evaluation.
- Participant-level and age-group performance analysis.

The model is retrained using SisFall training data rather than directly transferring the trained MobiFall model.

## 3. Optimisation and Controlled Ablation Analysis

**Notebook:** `R_GWO_BiLSTM_Optimization_and_Ablation.ipynb`

This notebook examines the individual contributions of hyperparameter optimisation, multi-seed candidate selection and classification threshold refinement.

The experimental analysis includes:

- Baseline BiLSTM (B-BiLSTM).
- Conventional GWO-BiLSTM.
- Threshold-refined GWO-BiLSTM (T-GWO-BiLSTM).
- Refined GWO-BiLSTM (R-GWO-BiLSTM).
- Matched-budget comparisons with random search and Particle Swarm Optimisation (PSO).
- Controlled comparisons using common classification thresholds.
- Within-model threshold refinement analysis.
- Matched-seed candidate comparisons.
- Classification performance and computational cost analysis.

The refinement concerns the model-development and selection procedure without modifying the conventional GWO position-update equations.

## 4. IoT Deployment and Computational Efficiency

**Notebook:** `R_GWO_BiLSTM_IoT_Deployment_and_Computational_Efficiency.ipynb`

This notebook investigates the computational requirements and potential deployment feasibility of the proposed framework.

The experimental analysis includes:

- Trainable parameter count.
- Multiply-accumulate operations (MACs).
- Model storage requirements.
- CPU-based single-window inference latency.
- Batch inference throughput.
- Process memory measurements.
- Local sensor-window processing latency.
- Analytical IoT communication payload assessment.
- Computational comparisons between model configurations.

The CPU benchmarks and analytical communication scenarios assess computational feasibility. They do not constitute physical wearable deployment, measured wireless communication performance or clinical validation.

## Recommended Execution Order

| Order | Notebook | Purpose |
|:-----:|:---------|:--------|
| 1 | `R_GWO_BiLSTM.ipynb` | Main model development and evaluation |
| 2 | `GWO_BiLSTM_SiSFALL.ipynb` | Independent dataset evaluation |
| 3 | `R_GWO_BiLSTM_Optimization_and_Ablation.ipynb` | Optimisation and ablation experiments |
| 4 | `R_GWO_BiLSTM_IoT_Deployment_and_Computational_Efficiency.ipynb` | Computational and deployment assessment |

## Execution Instructions

The notebooks can be executed using Jupyter Notebook or Google Colab.

To reproduce the experiments:

1. Download the MobiFall v2.0 and SisFall datasets from their authorised sources.
2. Install the required Python dependencies.
3. Open the corresponding implementation notebook.
4. Update the dataset and output paths to match your computing environment.
5. Check the availability of any saved models or intermediate experimental outputs required by the notebook.
6. Execute the notebook cells sequentially.
7. Review the generated classification results, computational measurements and figures.

GPU acceleration is recommended for model training and metaheuristic optimisation. The deployment-oriented computational benchmarks should be executed using the documented CPU configuration.

## Reproducibility

The experimental framework incorporates:

- Subject-independent data partitioning.
- Training-derived feature normalisation.
- Controlled random seeds.
- Validation-based hyperparameter selection.
- Multi-seed candidate evaluation.
- Validation-only classification threshold calibration.
- Independent held-out test evaluation.
- Five-fold subject-independent validation.
- Controlled ablation experiments.
- Documented computational benchmarking conditions.

The held-out test partitions are reserved for performance evaluation and are not used for hyperparameter selection or classification threshold calibration.

## Experimental Outputs

The repository includes PDF plots and experimental outputs associated with the revised manuscript.

These cover classification performance, optimisation behaviour, participant-level evaluation, ablation experiments and computational efficiency.

## Research Scope and Limitations

The proposed framework is intended for wearable sensor-based fall detection with applications to elderly and disabled people.

The experiments rely on publicly available inertial sensor datasets containing predominantly simulated falls. Further validation involving representative elderly and disabled populations, continuous real-world monitoring and physical wearable deployment is required.
