# Smart Health Monitoring System using EEG Signals

## Overview
This project focuses on developing a smart health monitoring system using EEG (Electroencephalography) signals to recognize human emotional states. The system leverages machine learning techniques to classify emotions such as Happy, Calm, Angry, and Sad based on brainwave activity.

The model uses the DREAMER EEG dataset and applies preprocessing, feature extraction, and classification techniques to achieve high accuracy in emotion detection.

---

## Features
- EEG-based emotion recognition system
- Machine Learning-based classification (Random Forest)
- Multi-domain feature extraction (time, frequency, wavelet, entropy)
- Emotion classification using Valence and Arousal
- High accuracy (>90%) in emotion prediction
- Scalable and modular design

---

## Tech Stack
- Python
- NumPy, Pandas
- SciPy
- Scikit-learn
- MNE (EEG processing)
- Matplotlib, Seaborn
- PyWavelets

---

## Dataset
- Dataset Used: DREAMER Dataset
- Subjects: 23 participants
- EEG Channels: 14
- Sampling Rate: 128 Hz
- Labels: Valence & Arousal

---

## Methodology

### 1. Data Preprocessing
- Signal normalization
- Noise removal and artifact handling
- Baseline correction

### 2. Feature Extraction
- Time-domain features (mean, variance, RMS)
- Frequency-domain features (Power Spectral Density)
- Wavelet features (DWT)
- Entropy-based features
- Hjorth parameters

### 3. Classification
- Machine learning models tested:
  - Logistic Regression
  - KNN
  - SVM
  - Decision Tree
  - Random Forest (Best)

### 4. Emotion Mapping
- Valence & Arousal → Emotional states:
  - Happy
  - Calm
  - Angry
  - Sad

---

## Results
- Random Forest Accuracy: **~92%**
- Overall system accuracy: **>90%**
- High precision, recall, and F1-score
- Robust performance on noisy EEG data

---

## How to Run
1. Load the DREAMER dataset
2. Run preprocessing scripts
3. Extract features from EEG signals
4. Train the Random Forest model
5. Evaluate model performance

---

## Applications
- Mental health monitoring
- Stress and fatigue detection
- Brain-Computer Interfaces (BCI)
- Personalized healthcare systems
- Adaptive learning systems

---

## Future Scope
- Real-time EEG signal processing
- Integration with wearable devices
- Deep learning models (CNN, LSTM)
- Multi-modal emotion detection (EEG + ECG + GSR)

---

## Limitations
- Uses pre-recorded dataset (not real-time)
- Limited number of subjects
- Sensitive to noise and artifacts
