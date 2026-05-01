
cat << 'EOF' > README.md
# Depth From Defocus (DfD) – Mobile Camera Calibration & DDFS Extensions

Thesis: Depth From Defocus  
Author: Md Shadab (21EE38031)  
Institute: IIT Kharagpur  

---

## Overview

This repository implements depth estimation from focal stacks captured using mobile cameras and extends the Deep Depth from Focal Stack (DDFS) framework to real-world smartphone settings.

Problem:
Depth estimation depends on camera parameters (focus distance, aperture, focal length), which are unknown or unreliable in mobile devices.

Solution:
- Mobile camera parameter calibration
- Camera-invariant cost volume generation
- Modified DDFS inference pipeline for real-world data

---

## Repository Structure

.
├── mobile_depth_parameter_calibration.zip  
├── ddfs_modified/  
├── README.md  

---

## Components

1. Mobile Depth Parameter Calibration

- Metric calibration (real-world units)
- Unitless calibration (MobileDepth style)
- Circle of Confusion (CoC) computation

Input:
Focal stack images

Output:
Camera parameters and CoC values

---

2. Modified DDFS Code

Enhancements:
- Custom dataset loader (CustomDataset)
- No ground-truth required
- Cost volume scripts:
  - compute_cost_volume_perpixel.py
  - compute_cost_volume_mobile_depth.py
- Orientation correction
- Raw depth output (.npy)
- Debug diagnostics

---

## Installation

git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt

---

## Data Preparation

Capture focal stack using mobile camera (e.g., Open Camera)

Structure:

images/
  a00.jpg
  a01.jpg
  a02.jpg
  ...

---

## Cost Volume Generation

Metric:

python compute_cost_volume_perpixel.py \
    output_dir/ \
    --img_dir images/scene/ \
    --depth_min 0.1 \
    --depth_max 1.0 \
    --depth_samples 64

Unitless:

python compute_cost_volume_mobile_depth.py \
    output_dir/ \
    --img_dir images/scene/ \
    --img_start 0 \
    --img_end 4 \
    --depth_min 0.1 \
    --depth_max 3.0

---

## Inference

python test.py \
    --dataset CUSTOM \
    --data_dir output_dir/ \
    --checkpoint pretrained_model.pth

---

## Output

- Color depth map (PNG)
- Raw depth map (.npy)
- Console logs (min/max depth)

---

## Key Concepts

- Depth from Defocus (DfD)
- Circle of Confusion (CoC)
- Cost Volume
- Wiener Deconvolution
- Camera invariance

---

## Results

- Works on real smartphone (Samsung Galaxy A35)
- No retraining required
- Supports:
  - Metric depth (meters)
  - Relative depth (unitless)

---

## Limitations

- Requires static scene
- Weak performance in textureless regions
- Unitless mode has no absolute scale

---

## Setup Note

unzip mobile_depth_parameter_calibration.zip

---

## Acknowledgements

Prof. Rajiv Ranjan Sahay  
IIT Kharagpur  
DDFS authors  
MobileDepth authors  

---

## Contact

Md Shadab  
IIT Kharagpur  

EOFcat << 'EOF' > README.md
# Depth From Defocus (DfD) – Mobile Camera Calibration & DDFS Extensions

Thesis: Depth From Defocus  
Author: Md Shadab (21EE38031)  
Institute: IIT Kharagpur  

---

## Overview

This repository implements depth estimation from focal stacks captured using mobile cameras and extends the Deep Depth from Focal Stack (DDFS) framework to real-world smartphone settings.

Problem:
Depth estimation depends on camera parameters (focus distance, aperture, focal length), which are unknown or unreliable in mobile devices.

Solution:
- Mobile camera parameter calibration
- Camera-invariant cost volume generation
- Modified DDFS inference pipeline for real-world data

---

## Repository Structure

.
├── mobile_depth_parameter_calibration.zip  
├── ddfs_modified/  
├── README.md  

---

## Components

1. Mobile Depth Parameter Calibration

- Metric calibration (real-world units)
- Unitless calibration (MobileDepth style)
- Circle of Confusion (CoC) computation

Input:
Focal stack images

Output:
Camera parameters and CoC values

---

2. Modified DDFS Code

Enhancements:
- Custom dataset loader (CustomDataset)
- No ground-truth required
- Cost volume scripts:
  - compute_cost_volume_perpixel.py
  - compute_cost_volume_mobile_depth.py
- Orientation correction
- Raw depth output (.npy)
- Debug diagnostics

---

## Installation

git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt

---

## Data Preparation

Capture focal stack using mobile camera (e.g., Open Camera)

Structure:

images/
  a00.jpg
  a01.jpg
  a02.jpg
  ...

---

## Cost Volume Generation

Metric:

python compute_cost_volume_perpixel.py \
    output_dir/ \
    --img_dir images/scene/ \
    --depth_min 0.1 \
    --depth_max 1.0 \
    --depth_samples 64

Unitless:

python compute_cost_volume_mobile_depth.py \
    output_dir/ \
    --img_dir images/scene/ \
    --img_start 0 \
    --img_end 4 \
    --depth_min 0.1 \
    --depth_max 3.0

---

## Inference

python test.py \
    --dataset CUSTOM \
    --data_dir output_dir/ \
    --checkpoint pretrained_model.pth

---

## Output

- Color depth map (PNG)
- Raw depth map (.npy)
- Console logs (min/max depth)

---

## Key Concepts

- Depth from Defocus (DfD)
- Circle of Confusion (CoC)
- Cost Volume
- Wiener Deconvolution
- Camera invariance

---

## Results

- Works on real smartphone (Samsung Galaxy A35)
- No retraining required
- Supports:
  - Metric depth (meters)
  - Relative depth (unitless)

---

## Limitations

- Requires static scene
- Weak performance in textureless regions
- Unitless mode has no absolute scale

---

## Setup Note

unzip mobile_depth_parameter_calibration.zip

---

## Acknowledgements

Prof. Rajiv Ranjan Sahay  
IIT Kharagpur  
DDFS authors  
MobileDepth authors  

---

## Contact

Md Shadab  
IIT Kharagpur  

EOF
