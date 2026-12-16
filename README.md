# VPMBGI: Vietnamese Public Merged Dataset for Broken Glass Insulator Detection

**VPMBGI** is a public dataset for broken glass insulator detection in high-voltage power transmission lines. It contains approximately **1,010 labeled images** collected from Vietnamese power-line inspection sources, with bounding-box annotations in **YOLOv7 format**.

<p align="center">
  <a href="https://github.com/phd-benel/VPMBGI/releases/tag/dataset">
    <img src="https://img.shields.io/badge/Dataset-Download-orange" alt="Download Dataset">
  </a>
  <img src="https://img.shields.io/badge/Images-~1%2C010-blue" alt="Approximately 1010 Images">
  <img src="https://img.shields.io/badge/Annotation-YOLOv7-green" alt="YOLOv7 Format">
  <img src="https://img.shields.io/badge/Task-Object%20Detection-purple" alt="Object Detection">
  <img src="https://img.shields.io/badge/Application-UAV%20Inspection-lightgrey" alt="UAV Inspection">
  <a href="https://creativecommons.org/licenses/by/4.0/">
    <img src="https://img.shields.io/badge/License-CC%20BY%204.0-red" alt="CC BY 4.0">
  </a>
</p>

---

## Overview

Automated inspection of high-voltage power transmission lines is an important application of computer vision and deep learning. In particular, detecting broken glass insulators is essential for identifying potential defects in electrical infrastructure and supporting maintenance operations.

However, broken insulator detection remains challenging due to the small size of defects, complex backgrounds, varying inspection conditions, and the limited availability of publicly accessible annotated datasets.

To address this challenge, **VPMBGI (Vietnamese Public Merged Dataset for Broken Glass Insulator Detection)** was assembled from multiple publicly available Vietnamese image sources. The dataset brings together images collected during power-line inspections conducted by ground patrol teams, helicopters, and drones.

It provides researchers with a collection of real-world inspection images for developing and evaluating object detection methods for electrical infrastructure monitoring.

## Dataset Highlights

- **Approximately 1,010 labeled images** of broken glass insulators.
- **Vietnamese power-line inspection imagery** collected from multiple public sources.
- **Bounding-box annotations** identifying broken glass insulator defects.
- **YOLOv7 annotation format** for object detection experiments.
- **Real-world inspection conditions**, including images captured from ground patrols, helicopters, and UAVs.
- **CC BY 4.0 license** for the dataset images.

## Dataset Samples

<p align="center">
  <img src="https://user-images.githubusercontent.com/82882383/208425768-ed544869-8049-4236-abae-68d34c7be8f0.png" alt="VPMBGI broken glass insulator dataset samples" width="85%">
</p>

<p align="center">
  <em>Figure 1. Examples of broken glass insulator images and annotations from the VPMBGI dataset.</em>
</p>

## Dataset Construction and Annotation

The dataset was constructed by merging images from several publicly available Vietnamese power-line inspection sources.

The preparation process involved the following steps:

1. **Image collection:** Images were gathered from public datasets documenting high-voltage power-line inspections conducted by ground patrol agents, helicopters, and drones.
2. **Data cleaning:** Irrelevant images and samples not suitable for broken glass insulator detection were removed.
3. **Defect annotation:** Broken glass insulators were manually annotated using rectangular bounding boxes.
4. **Annotation quality control:** Labels were checked for accuracy and consistency to ensure that defect instances were correctly identified and localized.
5. **Dataset export:** The annotated dataset was exported using the Roboflow platform in YOLOv7-compatible format.

The resulting dataset contains approximately 1,010 original labeled images and aims to represent diverse real-world inspection conditions.

## Dataset Download

<badge color="success">Public dataset</badge>

The complete dataset, including images and annotations, is available through the GitHub Releases section.

<p align="center">
  <a href="https://github.com/phd-benel/VPMBGI/releases/tag/dataset">
    <img src="https://img.shields.io/badge/Download-VPMBGI%20Dataset-brightgreen?style=for-the-badge" alt="Download VPMBGI Dataset">
  </a>
</p>

**Annotation format:** YOLOv7

**License:** CC BY 4.0

## Potential Research Applications

VPMBGI can be used as a benchmark or data source for research involving:

- Broken glass insulator detection.
- Power transmission line inspection.
- UAV-based electrical infrastructure monitoring.
- Electrical equipment defect detection.
- Small object detection in aerial imagery.
- Deep learning and computer vision.
- Automated anomaly detection in power grids.
- Object detection model evaluation and comparison.

## Related Research

VPMBGI has been used in our research on deep learning-based broken glass insulator detection.

**YOLOv8-Gold: Detecting Broken Glass Insulators for Automated UAV Power Line Inspection Based on an Improved YOLOv8 Model**

The study introduces an improved YOLOv8 architecture incorporating the Gold-YOLO neck and its Gather-and-Distribute mechanism.

- **Paper:** [Springer – AI2SD 2023](https://doi.org/10.1007/978-3-031-54318-0_27)
- **Implementation:** [YOLOv8-Gold GitHub Repository](https://github.com/phd-benel/yolov8_gold)

## Original Data Sources

VPMBGI was assembled using publicly available Vietnamese datasets and inspection images:

1. [Su110kV_Broken Dataset – Roboflow](https://universe.roboflow.com/hieulc-cpc-vn/su110kv_broken)
2. [Project Overview – Roboflow](https://universe.roboflow.com/qbpcluoi110gd1/cdien_ttinh_ct_vo-nqghi)
3. [Cách điện thủy tinh bị vỡ bát trung thế – DAKNONGPC](https://universe.roboflow.com/daknongpc/cach-dien-thuy-tinh-bi-vo-bat-trung-the)
4. [3cdien_ttinh_ct_vo – Roboflow](https://universe.roboflow.com/qbpcluoi110gd3/3cdien_ttinh_ct_vo)
5. [SUTHUYVO-MATBAT Dataset – Roboflow](https://universe.roboflow.com/daknongpc/suthuyvo-matbat)

We acknowledge the original contributors and data providers whose publicly available images made the construction of this dataset possible.

## License and Usage

The images in the VPMBGI dataset are distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to share and adapt the dataset, including for research and commercial purposes, provided that appropriate credit is given to the original sources and the dataset.

For more information, please refer to the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).

## Citation

If you use VPMBGI in your research, please consider citing the following publication, which used this dataset:

```bibtex
@incollection{benelmostafa2024detecting,
  author    = {Benelmostafa, Badr-Eddine and
               Aitelhaj, Rita and
               Elmoufid, Mohamed and
               Medromi, Hicham},
  title     = {Detecting Broken Glass Insulators for Automated UAV Power Line Inspection Based on an Improved YOLOv8 Model},
  booktitle = {International Conference on Advanced Intelligent Systems for Sustainable Development},
  series    = {Lecture Notes in Networks and Systems},
  volume    = {930},
  publisher = {Springer, Cham},
  year      = {2024},
  doi       = {10.1007/978-3-031-54318-0_27}
}
```

## Contact

For questions, additional information, or collaboration opportunities, please open an issue in this repository.

---

## VPMBGI：越南玻璃绝缘子破损检测公开数据集

**VPMBGI（Vietnamese Public Merged Dataset for Broken Glass Insulator Detection）** 是一个面向高压输电线路巡检的公开计算机视觉数据集，主要用于玻璃绝缘子破损缺陷的目标检测研究。

该数据集整合了多个越南公开电力巡检图像来源，包含约 **1,010 张原始标注图像**。图像采集方式包括地面巡检、直升机巡检以及无人机航拍，并采用矩形边界框对破损玻璃绝缘子进行标注。

### 数据集特点

- **约 1,010 张标注图像：** 来自多个越南公开输电线路巡检数据源。
- **目标检测标注：** 使用矩形边界框标记玻璃绝缘子破损缺陷。
- **YOLOv7 格式：** 可用于基于 YOLO 系列模型的目标检测实验。
- **真实巡检场景：** 包含地面、直升机和无人机采集的电力巡检图像。
- **开放数据集：** 图像采用 CC BY 4.0 许可协议。

### 研究应用

VPMBGI 可用于无人机输电线路巡检、电力设备缺陷检测、玻璃绝缘子异常识别、小目标检测、深度学习和计算机视觉等研究方向。

### 相关资源

- **数据集下载：** https://github.com/phd-benel/VPMBGI/releases/tag/dataset
- **YOLOv8-Gold 实现：** https://github.com/phd-benel/yolov8_gold
- **相关 Springer 论文：** https://doi.org/10.1007/978-3-031-54318-0_27

**关键词：** VPMBGI、玻璃绝缘子破损检测、输电线路巡检、无人机巡检、电力设备缺陷检测、YOLOv7、目标检测、计算机视觉、深度学习、小目标检测、电力巡检数据集。
