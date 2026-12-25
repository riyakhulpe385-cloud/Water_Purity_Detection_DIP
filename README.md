# Water Purity Detection Using Digital Image Processing

An individual academic project exploring the analysis of visual water characteristics using computer vision and rule-based image processing.

## Objective

To analyze visible indicators such as brightness, edge density and color variation in water images.

## Methodology

1. Image resizing and center-region cropping.
2. HSV and grayscale image conversion.
3. Average brightness calculation.
4. Canny edge detection.
5. Brown tint detection using color segmentation.
6. Rule-based visual classification and visualization.

## Technology Stack

- Python
- OpenCV
- NumPy
- Matplotlib

## Sample Input

![Sample Water Image](sample_water.jpg)

## How to Run

Install the required libraries:

```bash
pip install opencv-python numpy matplotlib
```

Execute the Python file from the repository folder:

```bash
python water_purity_detection_gh.py
```

## Project Type

Individual academic project.

## Limitations

The project uses a heuristic score based on visual image characteristics.

It does not measure actual physical turbidity, chemical contamination or microbiological water quality. Its classification must not be used to determine whether water is safe for consumption.
