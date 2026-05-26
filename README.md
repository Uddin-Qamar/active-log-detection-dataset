# Active Log Detection Dataset

This repository provides a dataset for the paper:

**"Real-Time Active Log Detection for Forest Harvesting Using Deep Learning"**

---

## 📌 Description

This dataset is designed for the task of **active-log detection** during mechanized forest harvesting operations. The data was collected from real harvester-head environments under challenging conditions, including clutter, occlusions, machine motion, and varying illumination.

- Total images: 2200
- Videos: 29 (not fully released)
- Task: Single-class object detection (active log)
- Annotation format: YOLO (text-based bounding boxes)
- Annotation tool: CVAT (Computer Vision Annotation Tool)

---

## 📂 Dataset Structure

The dataset is organized as follows:

dataset/
├── sample_images/
│   ├── train/
│   ├── val/
│   └── test/
│
├── sample_annotations/
│   ├── train/
│   ├── val/
│   └── test/
│
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
│
└── sample_video/
    └── V26.MP4


### Details:
- **sample_images/** → Example RGB images from the dataset  
- **sample_annotations/** → Corresponding annotation files (CVAT or converted formats)  
- **labels/** → YOLO-format labels for object detection  
- **sample_video/** → One real video sequence showing the harvester-head operation from which sample images were extracted  

Each split (train/val/test) follows the same structure used in the paper.

---

## ⚠️ Full Dataset Availability

Due to constraints of the industrial project, the **full dataset (videos, the complete image set, and annotations)** cannot be publicly released.

However:
- A representative subset is provided in this repository
- The full dataset may be available from the corresponding author upon reasonable request and subject to approval

---

## 🎯 Intended Use

This dataset can be used for research in:

- Real-time object detection
- Forestry automation
- Industrial computer vision
- Robotic perception in dynamic environments

---

## 📊 Task Definition

- Object class: **Active log**
- Task: Bounding-box detection
- Format: YOLO labels (`.txt`)


 ## 📽️ Notes on Video

The provided sample video illustrates:
- Real-time harvesting conditions  
- Scene complexity (multiple logs, occlusion, motion)  
- Context for the extracted images  


## 📽️ Demo Video

A demonstration video showing real-time active-log detection for all three evaluated models (YOLOv5s, YOLOv8s, and RT-DETR-L) is available below:

👉 [https://your-video-link](https://studentuef-my.sharepoint.com/:v:/g/personal/qamarudd_uef_fi/IQDDoRLVVhtmQZ6LXoFJJjQEAVLoKVraT9dQ9tWLmsH743o?e=mgWodz&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

The video presents side-by-side comparisons under real harvesting conditions, illustrating detection performance, temporal stability, and behavior in challenging scenarios such as occlusion, clutter, and motion.


