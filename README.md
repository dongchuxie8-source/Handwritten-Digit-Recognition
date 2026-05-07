# Handwritten Digit Recognition

A handwritten digit recognition system built with TensorFlow and Pygame. It uses a Convolutional Neural Network (CNN) trained on the MNIST dataset to recognize digits 0-9 in real-time.

## Project Structure

```
digits/
├── handwriting.py    # Model training script
├── recognition.py    # Handwriting recognition interface
├── model.h5          # Trained model file
├── assets/
│   └── fonts/        # Font files
└── README.md
```

## Implementation Details

Implemented a 5-layer CNN architecture in `handwriting.py`:

| Layer | Type | Parameters |
|---|---|---|
| 1 | Conv2D | 32 filters, 3x3 kernel, ReLU, input_shape=(28,28,1) |
| 2 | MaxPooling2D | pool_size=(2,2) |
| 3 | Flatten | - |
| 4 | Dense + Dropout | 128 units, ReLU, dropout=0.5 |
| 5 | Dense | 10 units, Softmax |

## Requirements

- Python 3.8+
- TensorFlow 2.x
- Pygame
- NumPy

Install dependencies:

```bash
pip install tensorflow pygame numpy
```

## Usage

### 1. Train the Model

```bash
python handwriting.py model.h5
```

Training process:
- Automatically downloads MNIST dataset
- Trains for 10 epochs
- Achieves ~98% accuracy on test set
- Saves model to `model.h5`

### 2. Run Recognition Program

```bash
python recognition.py model.h5
```

Instructions:
- Draw a digit on the 28x28 grid using your mouse
- Click **Classify** to recognize the digit
- Result is displayed on the right side
- Click **Reset** to clear and draw again

## Notes

- Draw digits in the center of the grid for best results
- Use moderate stroke thickness
- Training takes approximately 2-5 minutes depending on hardware
