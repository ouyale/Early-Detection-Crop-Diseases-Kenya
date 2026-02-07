# Early Detection of Crop Diseases in Kenyan Smallholder Farms 🌿

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-Object_Detection-00FFFF?logo=yolo&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-Deep_Learning-purple)
![Kivy](https://img.shields.io/badge/Kivy-Mobile_App-3DDC84?logo=android&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success)

> **Led a 52-member Omdena team as Product Owner to build an AI-powered mobile application for real-time crop disease detection — achieving up to 100% classification accuracy across 4 crops and 20+ disease classes for Kenyan smallholder farmers.**

<br>

<p align="center">
  <img src="https://img.shields.io/badge/🌾_YOLO_Maize_Accuracy-99.6%25-green?style=for-the-badge" alt="Maize Accuracy"/>
  &nbsp;&nbsp;
  <img src="https://img.shields.io/badge/🫘_Beans_Accuracy-100%25-brightgreen?style=for-the-badge" alt="Beans Accuracy"/>
  &nbsp;&nbsp;
  <img src="https://img.shields.io/badge/🍅_Tomato_Accuracy-99.1%25-green?style=for-the-badge" alt="Tomato Accuracy"/>
  &nbsp;&nbsp;
  <img src="https://img.shields.io/badge/👥_Collaborators-52+-blue?style=for-the-badge" alt="Collaborators"/>
</p>

<br>

<p align="center">
  <img src="images/banner.png" width="600" alt="Crop Disease Detection in Kenya"/>
</p>

<br>

## Table of Contents

- [My Role & Contributions](#my-role--contributions)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Model Performance](#model-performance)
- [Deployment](#deployment)
- [Technologies Used](#technologies-used)
- [Team & Acknowledgments](#team--acknowledgments)
- [Links & Resources](#links--resources)
- [Author](#author)

<br>

## My Role & Contributions

As **Product Owner** for the Omdena Kenya Chapter, I led the end-to-end delivery of this AI-powered crop disease detection system. My responsibilities included:

- **Team Leadership** — Coordinated **52+ collaborators** across data collection, model development, and deployment task groups
- **Product Strategy** — Defined the project vision, success criteria, and delivery roadmap
- **Sprint Management** — Led sprint planning, daily standups, task prioritization, and retrospectives
- **Stakeholder Communication** — Served as the primary liaison between the technical team, Omdena leadership, and agricultural domain experts
- **Technical Oversight** — Oversaw the complete ML pipeline from raw image data collection through model evaluation and mobile app deployment
- **Model Selection** — Drove the decision to deploy YOLO based on its superior accuracy-speed tradeoff across all four crop categories
- **Quality Assurance** — Established evaluation benchmarks and ensured models met accuracy thresholds before deployment approval

<br>

## Problem Statement

Kenya's **7.5 million smallholder farmers** produce approximately **80% of the country's agricultural output**, yet they face a critical challenge: **limited access to crop disease diagnostic resources**. When diseases go undetected, farmers can experience **30–40% yield losses**, directly threatening food security and rural livelihoods.

**The Challenge:**
- Rural farmers lack access to agricultural extension officers and laboratories
- Disease identification requires expert knowledge that is not widely available
- Late detection leads to widespread crop damage and economic loss
- Existing solutions require internet connectivity, which is unreliable in rural Kenya

**Our Solution:**
An **AI-powered, offline-capable mobile application** that enables farmers to photograph their crops and receive **instant, accurate disease identification** — directly on their smartphones, without needing internet access.

<br>

## Dataset

| Property | Detail |
|----------|--------|
| **Total Images** | 17,939 labeled training samples |
| **Crops Covered** | Cassava, Maize, Tomato, Beans |
| **Disease Classes** | 20+ across all crop types |
| **Label Format** | Numeric class labels with disease name mapping |
| **Image Source** | Field photographs from Kenyan farms + public datasets |

### Disease Distribution (Cassava — Largest Category)

| Disease | Samples | Percentage |
|---------|---------|------------|
| Cassava Mosaic Disease (CMD) | 11,027 | 61.5% |
| Healthy | 2,166 | 12.1% |
| Cassava Green Mottle (CGM) | 1,993 | 11.1% |
| Cassava Brown Streak Disease (CBSD) | 1,831 | 10.2% |
| Cassava Bacterial Blight (CBB) | 921 | 5.1% |

> A sample of the labeled dataset is included in [`data/sample_labels.csv`](data/sample_labels.csv) to demonstrate the schema and class distribution.

<br>

## Methodology

The project followed a structured ML pipeline, executed across multiple task groups:

### 1. Data Collection & Preprocessing
- Aggregated crop disease images from Kenyan field surveys and public research datasets
- Standardized image dimensions, formats, and quality
- Validated labels and removed corrupted or mislabeled samples
- Applied data augmentation (rotation, flipping, brightness adjustment) to address class imbalance

### 2. Exploratory Data Analysis
- Analyzed class distribution across all 4 crops
- Identified significant class imbalance (CMD dominated at 61.5% of cassava samples)
- Examined image quality variability and established preprocessing standards

### 3. Model Development
Three deep learning architectures were developed and evaluated:

| Model | Architecture | Approach |
|-------|-------------|----------|
| **YOLO** | You Only Look Once | Single-shot detection with classification head |
| **ResNet** | Residual Networks | Transfer learning with pretrained ImageNet weights |
| **ViT** | Vision Transformer | Attention-based image classification |

### 4. Model Evaluation & Selection
- Evaluated all models across each crop category independently
- Compared accuracy, inference speed, and model size
- Selected **YOLO** for deployment based on best overall accuracy and real-time inference capability

### 5. Mobile App Development
- Built Android application using **Kivy** framework
- Integrated TensorFlow Lite model for on-device inference
- Designed for offline operation in low-connectivity rural areas

### 6. Testing & Deployment
- Field-tested with sample crop images from Kenyan farms
- Validated accuracy on held-out test sets
- Packaged for Android distribution

<br>

## Model Performance

### YOLO (Selected for Deployment)

| Crop | Accuracy | Notes |
|------|----------|-------|
| **Maize** | **99.6%** | Near-perfect disease classification |
| **Beans** | **100%** | Perfect classification on test set |
| **Tomato** | **99.1%** | Excellent across all tomato disease classes |
| **Cassava** | **88.7%** | Most challenging due to 5 disease classes + healthy |

### Model Comparison Summary

| Metric | YOLO | ResNet | ViT |
|--------|------|--------|-----|
| **Best For** | Speed + Accuracy | Transfer Learning | Complex Patterns |
| **Inference Speed** | Fastest | Moderate | Slowest |
| **Maize** | 99.6% | High | High |
| **Beans** | 100% | High | High |
| **Tomato** | 99.1% | High | High |
| **Cassava** | 88.7% | Moderate | Moderate |
| **Selected** | ✅ Yes | ❌ No | ❌ No |

> **YOLO was selected for deployment** due to its superior accuracy across all crop categories and its fast inference speed, which is critical for real-time mobile usage.

<br>

## Deployment

The final solution was packaged as an **Android mobile application** designed for Kenyan smallholder farmers:

- **Framework:** Kivy (Python-based cross-platform mobile framework)
- **Model Format:** TensorFlow Lite (.tflite) for on-device inference
- **Offline Capable:** All inference runs locally — no internet required
- **Camera Integration:** Real-time image capture and disease classification
- **User Interface:** Simple, farmer-friendly design with disease name and treatment recommendations
- **Target Users:** 7.5M+ smallholder farmers in Kenya

### How It Works
1. Farmer opens the app and points the camera at a crop leaf
2. The app captures the image and runs the YOLO model locally
3. Disease classification result is displayed with the disease name
4. Farmer receives actionable information about the identified disease

<br>

## Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| TensorFlow | Deep learning framework (model training) |
| PyTorch | Deep learning framework (ViT experiments) |
| YOLO | Primary detection & classification model |
| ResNet | Transfer learning baseline |
| Vision Transformer (ViT) | Attention-based classification |
| Kivy | Android mobile app framework |
| TensorFlow Lite | On-device model deployment |
| OpenCV | Image preprocessing & augmentation |
| Pandas | Data analysis & label processing |
| NumPy | Numerical computations |
| Matplotlib | Visualization & analysis plots |

<br>

## Team & Acknowledgments

This project was completed as part of the **Omdena Kenya Chapter** — a collaborative AI initiative bringing together data scientists, ML engineers, and domain experts to solve real-world challenges.

| Role | Team Members |
|------|-------------|
| **Product Owners** | **Barbara Obayi**, Haron Hama, Kunal Sood |
| **Total Collaborators** | 52+ |
| **Organization** | [Omdena](https://omdena.com/) |
| **Chapter** | Kenya Local Chapter |

Special thanks to all 52+ collaborators who contributed their expertise across data collection, model development, app design, and testing.

<br>

## Links & Resources

| Resource | Link |
|----------|------|
| **Original Omdena Repo** | [OmdenaAI/KenyaChapter_EarlyDetectionofCropDiseases](https://github.com/OmdenaAI/KenyaChapter_EarlyDetectionofCropDiseases) |
| **Project Documentation** | [docs/project_documentation.pdf](docs/project_documentation.pdf) |
| **Sample Dataset** | [data/sample_labels.csv](data/sample_labels.csv) |
| **Omdena** | [omdena.com](https://omdena.com/) |

<br>

## Author

**Barbara Obayi** — Machine Learning Engineer & Product Owner

[![GitHub](https://img.shields.io/badge/GitHub-ouyale-181717?logo=github)](https://github.com/ouyale)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Barbara_Obayi-0A66C2?logo=linkedin)](https://www.linkedin.com/in/barbara-weroba-obayi31/)
[![Portfolio](https://img.shields.io/badge/Portfolio-ouyale.github.io-4fc3f7)](https://ouyale.github.io)

---
