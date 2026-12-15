# A Deep Learning Framework for OMI Detection from 12-Lead ECG Signals

## 1. Project Overview

This project focuses on detecting Occlusion Myocardial Infarction (OMI) using 12-lead Electrocardiogram (ECG) signals through deep learning techniques.

The framework analyses ECG signals to identify patterns associated with OMI. It includes ECG data preprocessing, handling class imbalance using Synthetic Minority Over-sampling Technique (SMOTE), deep learning model training, and performance evaluation.

## 2. Objectives

- To analyse 12-lead ECG signals for OMI detection.
- To preprocess and prepare ECG data for deep learning.
- To handle class imbalance using SMOTE.
- To develop and evaluate deep learning models.
- To compare model performance using evaluation metrics.

## 3. Technologies Used

- Python
- Google Colab / Jupyter Notebook
- TensorFlow / Keras (if used in the notebooks)
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Imbalanced-learn

## 4. Repository Structure

```text
OMI-Detection-12-Lead-ECG/
├── Report/
│   └── Final_Report.docx
├── PPT/
│   └── Project_Presentation.pptx
├── Presentation_Video/
│   └── Presentation.mp4
├── Dataset/
│   └── Dataset files
├── Results/
│   └── Result images (.png / .jpg)
├── Code/
│   └── Python notebooks and scripts
└── README.md
```

## 5. Installation Requirements

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn
```

If the project uses TensorFlow/Keras, install it as well:

```bash
pip install tensorflow
```

For Jupyter Notebook:

```bash
pip install notebook
```

## 6. How to Run the Project

1. Clone or download this GitHub repository.
2. Open the project in Google Colab or Jupyter Notebook.
3. Upload or connect the required ECG dataset.
4. Open the relevant notebook from the `Code` folder.
5. Update the dataset path to match your environment.
6. Run the notebook cells in order.
7. Complete ECG preprocessing and class balancing.
8. Train the deep learning models.
9. Evaluate the models and generate the result graphs and confusion matrices.

## 7. Model Evaluation

The models are evaluated using the following metrics:

- Accuracy
- Precision
- Sensitivity (Recall)
- Specificity
- F1-score
- ROC-AUC
- PR-AUC
- Confusion matrix

The results are used to compare the evaluated deep learning models for OMI detection.

## 8. Results

The `Results` folder contains generated performance graphs and confusion matrices in PNG or JPG format. These visualizations help assess and compare model performance.

## 9. Project Materials

This repository is intended to contain:

- Final project report
- Project presentation (PPT)
- Presentation video
- Dataset, where sharing is permitted
- Result images
- All project code files

## 10. Conclusion

This project investigates the use of deep learning techniques for OMI detection from 12-lead ECG signals. It combines ECG preprocessing, class-imbalance handling, model training, and performance evaluation to study automated OMI detection.

## 11. Author

**Supritha B**

Ph.D. Scholar – Artificial Intelligence and Data Science

**Institution:** Amrita Vishwa Vidyapeetham
