# Setup Instructions for Deep Learning Pets

## Python Version Requirement
Use **Python 3.11** for this repository.

## Installation Steps (Windows)

```bash
py -3.11 -m venv .venv311
.venv311\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Running the Application

```bash
python app.py
```

Then open your browser to `http://127.0.0.1:5000`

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
