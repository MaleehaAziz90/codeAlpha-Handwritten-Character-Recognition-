# codeAlpha-Handwritten-Character-Recognition-
Deep learning project that recognizes handwritten digits and characters using CNN with the MNIST and EMNIST datasets.
# Handwritten Character Recognition using CNN

## Overview

This project recognizes handwritten digits using a Convolutional Neural Network (CNN). It is built with TensorFlow/Keras and trained on the MNIST dataset. The project can be extended to recognize handwritten letters using the EMNIST dataset.

---

## Features

- CNN-based handwritten digit recognition
- Automatic MNIST dataset download
- Image preprocessing with OpenCV
- Data augmentation
- Early stopping and model checkpointing
- Accuracy and loss visualization
- Confusion matrix
- Predict custom handwritten images
- Easily extendable to EMNIST

---

## Dataset

MNIST Dataset

- 60,000 Training Images
- 10,000 Testing Images
- Image Size: 28×28 pixels
- Classes: Digits 0–9

---

## Technologies

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

---

## Project Structure

Handwritten-Character-Recognition/

├── dataset/

├── models/

├── screenshots/

├── train.py

├── predict.py

├── model.py

├── utils.py

├── requirements.txt

├── README.md

├── LICENSE

└── .gitignore

---

## Installation

```bash
git clone https://github.com/yourusername/Handwritten-Character-Recognition.git

cd Handwritten-Character-Recognition

pip install -r requirements.txt
```

---

## Train the Model

```bash
python train.py
```

---

## Predict a Digit

```bash
python predict.py
```

---

## Sample Output

Prediction: 7

Confidence: 99.85%

---

## Future Improvements

- Handwritten alphabet recognition
- Full word recognition using CRNN
- Attention-based OCR
- Web application using Flask
- Mobile deployment
- Real-time webcam recognition

---

## License

This project is licensed under the MIT License.
