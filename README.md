# Real-Time Road Scene Segmentation using YOLOv11

Link Of Dataset From Kaggle : https://www.kaggle.com/datasets/dansbecker/cityscapes-image-pairs 

## Overview  
This project implements a real-time road scene segmentation pipeline using the YOLOv11 model. Given a video stream or image input from a front-facing camera (e.g. dashcam), the model segments and detects road areas (and optionally other relevant classes such as drivable area, lanes, etc.).  

This can be useful for applications such as autonomous driving, driver assistance systems, traffic monitoring, and other computer-vision tasks requiring real-time road understanding.  

## Features  
- Real-time segmentation / detection of road / drivable areas using YOLOv11.  
- Works on video streams (e.g. from a camera) for continuous inference.  
- Simple setup using Python and common libraries.

## Dependencies / Requirements  
- Python 3.x  
- `ultralytics` library (for YOLOv11)  
- Other libraries (e.g. OpenCV, if used for video / image processing)  
- (Optional) GPU support — recommended for real-time processing  

You can install dependencies using:

```bash
pip install ultralytics opencv-python


from ultralytics import YOLO

# Load pre-trained YOLOv11 model
model = YOLO("yolov11")  # or path to custom weights

# For an image:
results = model("path/to/image.jpg")
results.show()  # display the segmentation / detection output

# For video / camera stream: use OpenCV to read frames, apply model on each frame, and display/save results.
