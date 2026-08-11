
````markdown
# 🧠 Occlusion-Aware Self-Supervised Pretraining for Robust Brain MRI Diagnostics

## 📖 Overview

This repository presents the implementation and research work for:

**"Occlusion-Aware Self-Supervised Pretraining for Robust Brain MRI Diagnostics (OASP)"**

Brain MRI analysis systems often struggle when images contain motion artifacts, partial field-of-view scans, signal dropouts, or missing anatomical regions. Traditional supervised learning methods require complete and high-quality data, limiting their effectiveness in real-world clinical environments.

To address this challenge, we propose an **Occlusion-Aware Self-Supervised Pretraining (OASP)** framework that learns robust anatomical representations from incomplete and corrupted MRI scans.

The framework combines:

- Structured Occlusion Modeling
- Contrastive Representation Learning
- Anatomical Reconstruction Learning
- Self-Supervised Pretraining
- Robust MRI Feature Extraction

The proposed approach achieves superior segmentation, lesion detection, and classification performance even under severe occlusion scenarios.


## 🎯 Key Contributions

✔️ Novel Occlusion-Aware Self-Supervised Pretraining Framework

✔️ Realistic Clinical Degradation Simulation

✔️ Hybrid Contrastive + Reconstruction Learning

✔️ Robust Feature Learning from Incomplete MRI Data

✔️ Improved Generalization Across Multi-Center Datasets

✔️ Enhanced Performance Under Heavy Occlusion Conditions


## 🏗️ Proposed Framework

The OASP framework consists of three major stages:

### 1️⃣ Structured Occlusion Generation

Generates realistic MRI degradations such as:

- Region Masking
- Motion Artifacts
- Signal Dropouts
- Partial Field-of-View Acquisition

### 2️⃣ Self-Supervised Representation Learning

A shared encoder learns anatomical representations from:

- Original MRI Volumes
- Occluded MRI Views

### 3️⃣ Hybrid Learning Objective

Combines:

- Reconstruction Loss
- Contrastive Consistency Loss

to preserve anatomical information while learning occlusion-invariant features.


## 📊 Architecture Workflow

```text
Input MRI Volume
        │
        ▼
Structured Occlusion Modeling
        │
        ▼
Multiple Occluded MRI Views
        │
        ▼
Shared Encoder Network
        │
        ▼
Latent Feature Representation
        ├─────────────┐
        ▼             ▼
 Reconstruction   Contrastive
    Decoder        Learning
        │             │
        └──────┬──────┘
               ▼
      Hybrid Loss Optimization
               │
               ▼
    Robust MRI Representation
               │
               ▼
 Downstream Medical Tasks
 (Segmentation, Detection,
     Classification)
````


## 🧾 Dataset Information

The framework was evaluated using multi-center Brain MRI datasets.

| Dataset                 | Modality | Task                         |
| ----------------------- | -------- | ---------------------------- |
| BraTS                   | T1 MRI   | Segmentation, Classification |
| Clinical MRI Repository | T1 MRI   | Detection, Classification    |

### Data Characteristics

* Multi-center acquisition
* Different MRI scanners
* Diverse patient populations
* Labeled and unlabeled MRI volumes


## 🔬 Mathematical Formulation

### Occlusion Generation

[
x_i' = T_i(x)
]

where:

* (x) = original MRI volume
* (T_i) = occlusion transformation


### Encoder Representation

[
z = f_\theta(x)
]

[
z_i' = f_\theta(x_i')
]


### Reconstruction Loss

[
L_{rec}=||x-\hat{x}||_2^2
]


### Contrastive Loss

[
L_{con}=
-\log
\frac{\exp(sim(h_i,h_j)/\tau)}
{\sum_k \exp(sim(h_i,h_k)/\tau)}
]


### Total Loss

[
L_{total}=\lambda_1L_{rec}+\lambda_2L_{con}
]


## 📈 Experimental Results

### Segmentation Performance

| Method              | Dice Score ↑ | HD95 ↓  |
| ------------------- | ------------ | ------- |
| Supervised          | 0.81         | 6.4     |
| Standard SSL        | 0.85         | 5.2     |
| **OASP (Proposed)** | **0.89**     | **3.9** |



### Lesion Detection Performance

| Method              | AUC ↑     | Sensitivity ↑ |
| ------------------- | --------- | ------------- |
| Supervised          | 0.87      | 0.82          |
| Standard SSL        | 0.90      | 0.85          |
| **OASP (Proposed)** | **0.938** | **0.889**     |



### Classification Accuracy Under Occlusion

| Occlusion Level | Supervised | Standard SSL | OASP      |
| --------------- | ---------- | ------------ | --------- |
| 0%              | 81.0%      | 83.1%        | **86.7%** |
| 30%             | 72.0%      | 75.0%        | **84.0%** |
| 50%             | 60.0%      | 68.4%        | **82.9%** |
| 70%             | 48.0%      | 58.0%        | **75.3%** |



## 🚀 Advantages of OASP

* Learns from unlabeled MRI data
* Handles missing anatomical structures
* Robust to heavy occlusions
* Better cross-center generalization
* Improved lesion detection accuracy
* Preserves anatomical consistency



## 🛠️ Technology Stack

### Deep Learning

* Python
* PyTorch
* NumPy
* Scikit-Learn

### Medical Imaging

* Nibabel
* MONAI
* SimpleITK

### Visualization

* Matplotlib
* Seaborn



## 📚 Research Paper

### Title

**Occlusion-Aware Self-Supervised Pretraining for Robust Brain MRI Diagnostics**

### Abstract

This work introduces an Occlusion-Aware Self-Supervised Pretraining framework designed to improve robustness in brain MRI analysis under incomplete and corrupted imaging conditions. The proposed framework combines structured occlusion simulation, reconstruction learning, and contrastive representation learning to obtain anatomically meaningful and occlusion-invariant features. Experimental results demonstrate superior segmentation, lesion detection, and classification performance compared to conventional supervised and self-supervised approaches.



## 📂 Repository Structure

```text
├── data/
├── notebooks/
├── models/
├── results/
├── figures/
├── paper/
│   └── OASP_Paper.pdf
├── README.md
└── requirements.txt
```



## 📜 Citation

```bibtex
@article{oasp2026,
  title={Occlusion-Aware Self-Supervised Pretraining for Robust Brain MRI Diagnostics},
  author={Gowri Shankar Allam},
  year={2026}
}
```



## 👨‍💻 Author

**Gowri Shankar Allam**

B.Tech – Artificial Intelligence & Machine Learning

Mohan Babu University

📧 Email: [your-email@example.com](mailto:your-email@example.com)

🔗 LinkedIn: your-linkedin-profile

🔗 GitHub: [https://github.com/GowriShankarAllam](https://github.com/GowriShankarAllam)



## ⭐ Support

If you find this work useful, please consider starring the repository.

````



# Recommended Images for GitHub

Create a `figures/` folder and add:

### 1. Architecture Diagram (Highly Recommended)
Use the workflow from Figure 1:

```text
Input MRI
    ↓
Occlusion Modeling
    ↓
Multiple Occluded Views
    ↓
Shared Encoder
   ↙      ↘
Decoder   Contrastive Branch
   ↘      ↙
 Hybrid Loss
    ↓
 Downstream Tasks
````

Filename:

```text
figures/oasp_architecture.png
```

Add in README:

```markdown
## Framework Architecture

![OASP Architecture](figures/oasp_architecture.png)
```



### 2. Performance Comparison Chart

Create a bar chart comparing:

| Method     | Dice |
| ---------- | ---- |
| Supervised | 0.81 |
| SSL        | 0.85 |
| OASP       | 0.89 |

Filename:

```text
figures/performance_comparison.png
```

Add:

```markdown
## Performance Comparison

![Performance](figures/performance_comparison.png)
```



### 3. Occlusion Examples (Very Attractive)

Show:

* Original MRI
* 30% Occlusion
* 50% Occlusion
* 70% Occlusion

Filename:

```text
figures/occlusion_examples.png
```

Add:

```markdown
## Occlusion Simulation Examples

![Occlusion Examples](figures/occlusion_examples.png)
```

These three images alone will make the repository look publication-quality and significantly more professional.
