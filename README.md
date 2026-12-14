# Bishnupur Monument Identification and Information Retrieval System

## 1. Project Overview
This project develops an AI-based image classification and information retrieval system for identifying historical monuments and temples in Bishnupur, West Bengal.

The system takes a temple image as input, processes it using image processing techniques and a Convolutional Neural Network (CNN), and retrieves relevant monument information.

## 2. Objectives
- Identify historical monuments using input images.
- Apply image preprocessing and Canny Edge Detection.
- Develop a CNN-based classification model.
- Display the top 3 predicted monument classes.
- Retrieve relevant information, reference links, Google Maps locations and nearby tourist attractions.

## 3. Monuments Covered
The system supports eight monument classes:
1. Krishna Balaram Deul Temple
2. Stone Chariot
3. Jor Bangla Temple
4. Maleswar Temple
5. Gardarja (Gate of Old Fort)
6. Shyam Rai Temple
7. Rasmancha
8. Dalmadal Canon

## 4. Technologies Used
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Python-docx
- Google Colab

## 5. Methodology
1. Dataset loading and image preprocessing.
2. Image resizing to 224 × 224 pixels.
3. Grayscale conversion.
4. Gaussian blurring for noise reduction.
5. Canny Edge Detection.
6. CNN-based feature learning and classification.
7. Top-3 prediction generation.
8. Information retrieval using stored Word documents.

## 6. Model Architecture
The edge-based CNN consists of:
- Convolutional layer with 32 filters
- Convolutional layer with 64 filters
- Convolutional layer with 128 filters
- Max Pooling layers
- Flatten layer
- Fully Connected Dense layer
- Softmax output layer with 8 classes

## 7. Results
The final edge-based CNN evaluation was performed on 80 validation images.

- Overall Classification Accuracy: 90.00%
- Weighted Precision: 91.16%
- Weighted Recall: 90.00%
- Weighted F1-score: 90.02%

The system also generates top-3 predictions and retrieves relevant information about the identified monument.

## 8. Applications
- Heritage tourism
- Historical monument identification
- Digital preservation of cultural heritage
- Tourist information retrieval

## 9. How to Run
1. Open the notebook in Google Colab.
2. Connect the required Google Drive dataset.
3. Provide the required monument information documents.
4. Execute the notebook cells sequentially.
5. Upload a temple image to test the prediction and retrieval system.

## 10. Author
Madhurya Chowdhury

B.Tech – Computer Science and Engineering
University of Engineering and Management, Kolkata

