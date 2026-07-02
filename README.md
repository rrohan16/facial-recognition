# Face & Smile Detection with OpenCV

Real-time face and smile detection using OpenCV's Haar Cascade classifiers and a webcam feed.

## Features

- **`face_detect.py`** — Detects faces in real time from a webcam feed and draws a bounding box around each one.
- **`smiledetect.py`** — Detects faces, then searches each face region for a smile. When a smile is detected, "SMILING" is displayed above the face.

## Requirements

- Python 3.x
- OpenCV (`opencv-python`)
- A working webcam

## Installation

```bash
pip install opencv-python
```

## Usage

Make sure the Haar Cascade XML files are in the same directory as the scripts:

- `haarcascade_frontalface_default.xml`
- `haarcascade_smile.xml`

Then run either script:

```bash
python face_detect.py
```

```bash
python smiledetect.py
```

A window will open showing your webcam feed with face (and smile) detection overlaid. Press **ESC** to quit.

## How It Works

1. Each frame from the webcam is converted to grayscale, since Haar Cascade classifiers work on grayscale images.
2. `detectMultiScale()` scans the frame at multiple scales to locate faces.
3. In `smiledetect.py`, once a face is found, the smile cascade searches within that face's region of interest (ROI) for a smile pattern.
4. Bounding boxes and labels are drawn on the original color frame and displayed in a live window.

## Project Structure

```
.
├── face_detect.py                          # Face detection only
├── smiledetect.py                          # Face + smile detection
├── haarcascade_frontalface_default.xml     # Pre-trained face detector
└── haarcascade_smile.xml                   # Pre-trained smile detector
```

## Notes

- Detection accuracy depends on lighting, camera angle, and distance from the camera.
- Adjust `scaleFactor`, `minNeighbors`, and `minSize` in `detectMultiScale()` to tune sensitivity and reduce false positives.

## License

Feel free to use and modify this project for learning or personal use.
