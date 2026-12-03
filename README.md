
# MSBA 503 – Object Detection Comparison

## Project Overview

This project was completed for MSBA 503: Advanced Analytics for AI at the University of San Diego. The objective is to compare two deep learning object detection algorithms across ten photographs of varying complexity.

## Models Used

- YOLO26n
- Faster R-CNN (ResNet-50 FPN)

Both models use pretrained COCO weights and a confidence threshold of 0.50 for the comparative analysis.

## Image Dataset

Ten photographs were collected from Pexels (https://www.pexels.com/). The images represent a variety of environments, object sizes, and levels of complexity.

The image categories include:

- Car
- Bicycle
- Living room
- Kitchen
- Market
- Intersection
- Dog
- Farm
- Restaurant
- Parking lot

The original images are not included in this repository.

## Required Python Libraries

- ultralytics
- torch
- torchvision
- Pillow
- matplotlib
- pandas

## Instructions for Running the Notebook

1. Download the Object Detection Comparison.ipynb file.
2. Create a folder named images in the same directory as the notebook.
3. Download ten JPG photographs representing the image categories listed above.
4. Save the photographs in the images folder.
5. Update the individual image paths in the demonstration cells to match your selected filenames.
6. Open the notebook in JupyterLab.
7. Install any missing Python libraries.
8. Run all cells in sequential order.

An internet connection may be required to download the pretrained model weights during the initial execution.

## Methodology

Both models were evaluated using the same ten photographs. The following metrics were collected:

- Number of objects detected
- Object classifications
- Detection confidence scores
- Processing time
- Bounding box coordinates

Processing time was measured on the CPU using three runs per image for each model. Average processing times were calculated for comparison.

## Additional Image Features

Image dimensions, total pixel counts, and relative bounding box areas were calculated. Relative bounding box area represents the percentage of the original photograph occupied by a detected object's bounding box.

This measurement allows detected object sizes to be compared across images with different resolutions.

## Key Findings

- YOLO detected 40 objects across the ten images.
- Faster R-CNN detected 246 objects across the same images.
- YOLO processed all ten images faster than Faster R-CNN.
- Faster R-CNN produced higher average confidence scores in eight of the ten images.
- Faster R-CNN produced smaller average relative bounding box areas in all ten images.

The results demonstrate a trade-off between processing speed and detection volume, particularly in crowded environments containing smaller objects.

## Limitations

Higher detection counts and confidence scores do not necessarily indicate greater detection accuracy. Ground-truth annotations were not used to formally evaluate precision or recall. Processing times may also vary depending on hardware and image characteristics.

## Course Information

University of San Diego  
Master of Science in Business Analytics  
MSBA 503: Advanced Analytics for AI  
Fall 2026
