# Handwritten Digit Recognition

This project extracts handwritten digits (0–9) from a scanned sheet
and saves them as individual **28x28 grayscale images** (similar to the MNIST dataset).

##  Features
- Preprocess handwritten digit sheets using **OpenCV**.
- Detect each digit using **contour detection**.
- Save cropped digits into `digits_dataset/` folder.
- Automatically resize each digit to **28x28 pixels**.

## 🛠️ Requirements
- Python 3.8+
- OpenCV
- NumPy
-scikit-learn(for training)

## Install dependencies:
pip install opencv-python numpy

## Usage
Place your handwritten sheet image (JPEG/PNG) in the repo folder.
Run the extraction script: python digit_extractor.py
Extracted digits will be saved in digits_dataset/.

## Accuracy
Since the dataset is self-written, recognition is more challenging than MNIST.
Using a simple classifier (Logistic Regression), we achieved:
Accuracy: **~78.95%** on test data. 
Performance may vary depending on handwriting style and sheet quality.
With more samples and better preprocessing, accuracy can be improved.

Digits should be written inside boxes (or at least separated).
For better accuracy, avoid grid lines.
Output images are named like:
digit_0.png
digit_1.png
digit_2.png

## Future Work
Improve preprocessing (remove grid lines automatically).
Increase dataset size (more digit samples per digit).
Train a deeper CNN for accuracy closer to 90–95%.
