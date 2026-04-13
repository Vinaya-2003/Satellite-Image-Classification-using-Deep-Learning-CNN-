Overview:

This project focuses on classifying satellite images into different land categories using a Convolutional Neural Network (CNN). The model is trained to identify patterns in images and classify them into predefined classes.

Objective:

To build a deep learning model that can automatically classify satellite images into:

Water
Green Area
Desert
Cloudy

Technologies Used:

Python
NumPy
OpenCV
Matplotlib & Seaborn
Scikit-learn
TensorFlow / Keras

Dataset Structure:

data/
│
├── water/
├── green_area/
├── desert/
└── cloudy/

Each folder contains images belonging to a specific class.

Workflow:

1. Data Loading
Images loaded using glob
2. Preprocessing
Resize images to 128x128
Convert BGR → RGB
Label encoding
3. Data Shuffling
Randomized dataset to remove bias
4. Visualization
Display sample images
5. Train-Test Split
80% training
20% testing
6. Model Building
CNN with Conv2D, MaxPooling, Dense layers
7. Training
Optimizer: Adam
Loss: Categorical Crossentropy
8. Evaluation
Accuracy Score
Classification Report
Confusion Matrix

Results:

Model successfully classifies satellite images into 4 categories
Performance evaluated using accuracy and classification metrics

Future Improvements:

Use larger dataset
Apply data augmentation
Try advanced architectures (ResNet, VGG16)
Hyperparameter tuning

Use Cases:

Environmental monitoring
Land classification
Disaster management
Agriculture analysis
