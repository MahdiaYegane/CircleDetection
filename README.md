# Circle Detection

An OpenCV example that converts an image to grayscale, smooths it, and detects circles with the Hough Circle Transform.

## Requirements

- Python 3
- OpenCV and NumPy

```bash
python -m pip install opencv-python numpy
```

## Run

Update the image path in `circle_detection.py` and run:

```bash
python circle_detection.py
```

The detected circles are drawn over the source image. Adjust the `HoughCircles` parameters in the script for other images.
