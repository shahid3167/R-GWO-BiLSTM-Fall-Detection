
# Datasets: MobiFall v2.0 and SisFall

## Dataset Description

The proposed **Refined Grey Wolf Optimisation-based Bidirectional Long Short-Term Memory (R-GWO-BiLSTM)** framework is evaluated using two publicly available wearable inertial sensor datasets:

- **MobiFall v2.0:** Primary dataset for model development, hyperparameter optimisation and performance evaluation.
- **SisFall:** Independent dataset for evaluating the selected model configuration through separate retraining and subject-independent testing.

Both datasets contain inertial measurements recorded during falls and activities of daily living (ADLs).

## 1. MobiFall v2.0 Dataset

### Dataset Download

The dataset is not directly included in this GitHub repository.

Researchers interested in reproducing the experimental results can download the dataset using the following link:

**Kaggle Dataset:** [Download MobiFall v2.0](https://www.kaggle.com/datasets/sha0401/mobifall-dataset-v2-0)

### Dataset Characteristics

| Characteristic | Description |
|:---------------|:------------|
| Dataset | MobiFall v2.0 |
| Participants | 24 |
| Total Recordings | 630 |
| ADL Recordings | 342 |
| Fall Recordings | 288 |
| Sensor Modalities | Accelerometer and Gyroscope |
| Experimental Sampling Frequency | 100 Hz |
| Observation Window | 2 seconds |
| Input Dimensions | 200 × 6 |
| Evaluation Strategy | Subject-Independent |

### Subject-Independent Data Partitioning

| Data Partition | Participants |
|:---------------|-------------:|
| Training | 16 |
| Validation | 4 |
| Testing | 4 |
| **Total** | **24** |

The original holdout evaluation is complemented by five-fold subject-independent validation and participant-level performance analysis.

### Implementation Notebook

`R_GWO_BiLSTM.ipynb`

### Original Dataset Publications

Vavoulas et al. (2013). The MobiFall Dataset: An Initial Evaluation of Fall Detection Algorithms Using Smartphones.

DOI: [10.1109/BIBE.2013.6701629](https://doi.org/10.1109/BIBE.2013.6701629)

Vavoulas et al. (2014). The MobiFall Dataset: Fall Detection and Classification with a Smartphone.

DOI: [10.4018/IJMSTR.2014010103](https://doi.org/10.4018/IJMSTR.2014010103)

## 2. SisFall Dataset

### Dataset Description

SisFall is a wearable inertial sensor dataset developed by the SISTEMIC research group at the Universidad de Antioquia, Colombia.

The dataset contains recordings from younger and older adults performing different activities of daily living and simulated falls.

The dataset is used to evaluate the reproducibility of the selected R-GWO-BiLSTM architecture and hyperparameter configuration through independent model retraining and subject-independent evaluation.

### Dataset Download

The SisFall dataset is not directly distributed with this repository.

**Original Dataset Repository:**

[SisFall Dataset - SISTEMIC](http://sistemic.udea.edu.co/en/investigacion/proyectos/english-falls/)

**Alternative Dataset Repository:**

[SisFall Dataset - Hugging Face Mirror](https://huggingface.co/datasets/Trupal7/Sisfall_Dataset)

**Original Dataset Publication:**

[SisFall: A Fall and Movement Dataset](https://www.mdpi.com/1424-8220/17/1/198)

If the original institutional download link is unavailable, researchers may obtain the dataset from an alternative repository, subject to verification of the original data structure and usage conditions.

### Dataset Characteristics

| Characteristic | Description |
|:---------------|:------------|
| Dataset | SisFall |
| Publication Year | 2017 |
| Total Participants | 38 |
| Younger Participants | 23 |
| Older Participants | 15 |
| ADL Types | 19 |
| Fall Types | 15 |
| Sensor Modalities | Two Accelerometers and One Gyroscope |
| Sensor Placement | Waist |
| Original Sampling Frequency | 200 Hz |
| Experimental Sampling Frequency | 100 Hz |
| Original Sensor Channels | 9 |
| Selected Input Channels | 6 |
| Observation Window | 2 seconds |
| Input Dimensions | 200 × 6 |
| Evaluation Strategy | Subject-Independent |

### Independent Model Evaluation

The SisFall evaluation retains the architecture and hyperparameter configuration selected through the MobiFall experiments.

The experimental procedure includes:

- Loading and preprocessing the SisFall recordings.
- Selecting compatible accelerometer and gyroscope channels.
- Harmonising sensor measurements and sampling frequency.
- Generating fixed-length temporal observation windows.
- Creating subject-independent training, validation and testing partitions.
- Retraining the selected R-GWO-BiLSTM configuration using SisFall training data.
- Selecting the classification threshold using SisFall validation data.
- Evaluating performance on unseen SisFall participants.
- Conducting participant-level and age-group performance analysis.

The trained MobiFall model is not directly transferred to SisFall. The network is independently retrained using SisFall training data.

### Implementation Notebook

`GWO_BiLSTM_SiSFALL.ipynb`

### Original Dataset Publication

Sucerquia, A., López, J. D., and Vargas-Bonilla, J. F. (2017).

SisFall: A Fall and Movement Dataset.

*Sensors*, 17(1), 198.

DOI: [10.3390/s17010198](https://doi.org/10.3390/s17010198)

## 3. Dataset Comparison

| Characteristic | MobiFall v2.0 | SisFall |
|:---------------|:-------------:|:-------:|
| Participants | 24 | 38 |
| Older Participants | Not specifically recruited | 15 |
| Sensor Modalities | ACC and GYRO | ACC and GYRO |
| Experimental Sampling Frequency | 100 Hz | 100 Hz |
| Selected Input Channels | 6 | 6 |
| Observation Window | 2 seconds | 2 seconds |
| Input Dimensions | 200 × 6 | 200 × 6 |
| Subject-Independent Evaluation | Yes | Yes |
| Model Development and Optimisation | Yes | No |
| Independent Model Retraining | Primary Training | Yes |
| Validation-Based Threshold Selection | Yes | Yes |
| Participant-Level Evaluation | Yes | Yes |

ACC: Accelerometer; GYRO: Gyroscope.

## 4. Data Preparation

After downloading the datasets:

1. Extract the downloaded dataset archives.
2. Place the extracted files in separate dataset directories.
3. Preserve the original participant identifiers and recording filenames.
4. Update the dataset paths specified in the corresponding Jupyter notebooks.
5. Verify the availability of the required sensor recordings.
6. Execute the preprocessing and experimental notebook cells sequentially.

### Suggested Directory Structure

    data/
    ├── README.md
    ├── MobiFall/
    │   └── Original dataset files
    └── SisFall/
        └── Original dataset files

The actual dataset paths should match the configuration specified in each implementation notebook.

## 5. Data Usage and Attribution

The MobiFall and SisFall datasets belong to their original creators and contributors.

Researchers using these datasets should:

- Cite the original dataset publications.
- Comply with the applicable dataset access and usage conditions.
- Preserve the original dataset attribution.
- Follow the applicable redistribution requirements.

This repository provides the experimental framework, implementation notebooks and associated research outputs but does not claim ownership of either dataset.

## 6. Reproducibility

The proposed framework employs subject-independent evaluation to reduce participant-level information leakage.

The experimental protocols incorporate:

- Independent participant partitioning.
- Training-derived feature normalisation.
- Controlled random seeds.
- Validation-based hyperparameter selection.
- Multi-seed candidate evaluation.
- Validation-based classification threshold optimisation.
- Independent held-out test evaluation.
- Participant-level performance analysis.

The test partitions are not used for hyperparameter selection or classification threshold calibration.

Researchers seeking to reproduce the reported results should follow the preprocessing procedures, participant partitioning, model configuration and evaluation protocols documented in the associated implementation notebooks and research manuscript.

## 7. Dataset Limitations

Both datasets contain predominantly simulated falls recorded under controlled experimental conditions.

Although SisFall includes older participants, only one older participant performed simulated falls. Neither dataset provides dedicated validation involving a representative population of people with disabilities.

Consequently, the experimental results should not be interpreted as evidence of clinical effectiveness or validated real-world wearable performance in elderly and disabled populations.

Further evaluation involving representative target populations and continuous real-world monitoring is required.

## Associated Research Manuscript

**An IoT-Oriented Metaheuristic-Optimized BiLSTM Framework for Fall Detection with Applications to Elderly and Disabled People**

**Authors:**

- Abdulrahman A. Alzahrani
- Shahid Hussain
- Sahbi Boubaker
