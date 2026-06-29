# Student Admission Predictor

A machine learning project that predicts student admission outcomes using Decision Tree Classification. This project analyzes student academic performance data to classify admission decisions.

## Overview

This project builds a predictive model to classify student admissions into three categories:
- **Admitted**: Student is admitted
- **Waitlist**: Student is on the waitlist
- **Rejected**: Student is rejected

The model uses student academic metrics (10th and 12th grade marks) as features to make predictions.

## Project Structure

```
├── dtc-v1.ipynb           # Initial Decision Tree Classifier implementation
├── dtc-v2.ipynb           # Refined version of the model
├── data/
│   └── students.csv       # Student data with academic records and admission outcomes
├── pyproject.toml         # Python project configuration
└── README.md              # This file
```

## Requirements

- Python >= 3.14
- pandas >= 3.0.3
- scikit-learn >= 1.9.0
- matplotlib >= 3.11.0

## Installation

1. Clone or download this repository
2. Install dependencies using:
   ```bash
   uv sync
   ```

## Data

The `data/students.csv` file contains student records with the following columns:
- `marks_10th`: 10th grade marks
- `marks_12th`: 12th grade marks
- `admission`: Admission decision (Rejected, Waitlist, or Admitted)

## Usage

### Option 1: Using Jupyter Notebooks

Open and run either notebook in Jupyter:
```bash
jupyter notebook dtc-v1.ipynb
# or
jupyter notebook dtc-v2.ipynb
```

Both notebooks perform the following steps:
1. Load student data from CSV
2. Encode admission outcomes as numeric values
3. Visualize grade distributions by admission status
4. Train a Decision Tree Classifier
5. Evaluate model performance
6. Display predictions

### Option 2: Run Notebooks in VS Code

Open the notebooks directly in VS Code with the Jupyter extension installed.

## Model Versions

- **dtc-v1.ipynb**: Initial implementation with basic Decision Tree Classifier
- **dtc-v2.ipynb**: Refined version with potential improvements or different hyperparameters

## Output

The notebooks generate:
- Histograms showing mark distributions by admission status
- Model accuracy and performance metrics
- Confusion matrices
- Predictions on the dataset

## License

See LICENSE file for details.
