# Setup Instructions for Deep Learning Pets

## Python Version Requirement
This project requires **Python 3.7 - 3.10** because TensorFlow 2.13.0 is not yet compatible with Python 3.11+

## Installation Steps

### Option 1: Using Python 3.10 (Recommended)
1. Download Python 3.10 from https://www.python.org/downloads/release/python-3100/
2. During installation, check "Add Python to PATH"
3. Run:
```bash
py -3.10 -m pip install -r requirements.txt
```

### Option 2: Using Conda (Easier)
```bash
conda create -n deep-learning-pets python=3.10
conda activate deep-learning-pets
pip install -r requirements.txt
```

## Running the Application

```bash
python app.py
```

Then open your browser to `http://localhost:5000`

## Upload an Image
1. Go to the home page
2. Click "Choose File" and select a cat or dog image
3. Click "Predict" to see the classification result

## Model Information
- **Architecture:** VGG16
- **Input Size:** 64x64 pixels
- **Classes:** Cat, Dog
- **Model File:** `model/model.h5`

## Project Structure
```
.
├── app.py                 # Flask application
├── prediction/
│   └── predict.py         # Prediction logic
├── model/
│   └── model.h5          # Pre-trained model
├── templates/
│   └── index.html        # Frontend UI
├── static/
│   └── css/              # Styling
└── com_in_pwskills_utils/
    └── utils.py          # Utility functions
```
