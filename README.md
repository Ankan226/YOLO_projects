
# YOLO Projects - Computer Vision

## Overview

This repository contains a collection of Python-based computer vision projects focusing on object detection, keypoint detection, posture detection, image processing, and real-time webcam applications.

The repository includes multiple computer vision experiments implemented using Python.

## Projects Included

### 1. Nose Keypoint Detection

File: `nose_keypoint.py`

A computer vision project focused on detecting the nose keypoint from visual input.

### 2. Posture Detection

File: `posture_detection.py`

A posture detection project that analyzes body posture using computer vision techniques.

### 3. Reverse Blur

File: `reverse_blur.py`

An image processing project focused on reducing blur and improving image clarity.

### 4. Live Webcam Processing

File: `webcam_live.py`

A real-time computer vision application that processes live video captured through a webcam.

## Technologies Used

- Python
- Computer Vision
- YOLO
- OpenCV
- NumPy
- MediaPipe (if required by the implementation)

## Project Structure

```text
YOLO_projects/
│
├── nose_keypoint.py
├── posture_detection.py
├── reverse_blur.py
└── webcam_live.py
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Ankan226/YOLO_projects.git
```

Navigate to the project directory:

```bash
cd YOLO_projects
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

Install the commonly used computer vision libraries:

```bash
pip install opencv-python numpy ultralytics mediapipe
```

Note: Install only the dependencies required by each script. Additional model weights or configuration files may be necessary.

## How to Run

Run the individual Python scripts:

### Nose Keypoint Detection

```bash
python nose_keypoint.py
```

### Posture Detection

```bash
python posture_detection.py
```

### Reverse Blur

```bash
python reverse_blur.py
```

### Live Webcam

```bash
python webcam_live.py
```

Note: Some scripts may require input images, video files, pretrained weights, or a connected webcam.

## Key Features

- Computer vision experimentation.
- Keypoint detection.
- Posture detection.
- Image processing.
- Real-time webcam processing.

## Future Improvements

- Improve detection accuracy.
- Add more computer vision models.
- Optimize real-time processing.
- Add sample input and output images.
- Include model evaluation metrics.

## Author

**Ankan Pal**

GitHub: https://github.com/Ankan226