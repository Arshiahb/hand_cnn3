# hand_cnn3

A custom Convolutional Neural Network (CNN) project for **hand gesture classification** using **PyTorch**.  
This repository includes the full notebook for data preparation, training, validation, confusion matrix visualization, model saving, and webcam-based inference.

---

## Project Overview

This project builds and trains a custom CNN model to classify hand gestures into the following classes:

- `call`
- `dislike`
- `like`
- `stop`
- `timeout`
- `victory`

The workflow includes:

- dataset loading using `ImageFolder`
- image preprocessing and safe augmentation
- train/validation split
- CNN model definition
- training and validation loops
- confusion matrix visualization
- model saving
- real-time inference using webcam and OpenCV

---

## Repository Structure
```text
hand_cnn3/
├── main.ipynb
├── README.md
├── requirements.txt
└── .gitignore

-------------------------------------------------------------------------------------------------------------------



Requirements

pip install -r requirements.txt


Suggested requirements.txt:

txt
torch
torchvision
numpy
matplotlib
scikit-learn
seaborn
opencv-python
pillow
notebook
-------------------------------------------------------------------------------------------------------------------


Dataset
The dataset is not included in this repository.

The notebook expects the dataset to be organized in a structure compatible with torchvision.datasets.ImageFolder, like this:



all_data/raw/
├── call/
├── dislike/
├── like/
├── stop/
├── timeout/
└── victory/

-------------------------------------------------------------------------------------------------------------------


Model
The model used in this project is a custom CNN architecture implemented in PyTorch.

Main components include:

convolutional layers
batch normalization
ReLU activations
max pooling
fully connected classification layers
The model is trained for multi-class classification over 6 hand gesture categories.


-------------------------------------------------------------------------------------------------------------------

Training
The notebook includes:

preprocessing and augmentation
dataset splitting
training loop
validation loop
loss and accuracy tracking
Training settings in the notebook include values similar to:

IMG_SIZE = 128
BATCH_SIZE = 64
learning_rate = 0.0001
num_epochs = 100
To train the model:

Place the dataset in the expected folder structure
Open the notebook
Run all cells in order
Launch Jupyter with:



jupyter notebook


Then open:
main.ipynb
-------------------------------------------------------------------------------------------------------------------



Evaluation
The project includes validation and performance visualization using:

training loss curve
validation loss curve
training accuracy curve
validation accuracy curve
confusion matrix
A confusion matrix is generated using:

sklearn.metrics.confusion_matrix
seaborn.heatmap
This helps analyze which gesture classes are being confused by the model.
-------------------------------------------------------------------------------------------------------------------
Saving the Model
After training, the notebook saves the trained model weights as:


hand_gesture_cnn_custom.pth
Example from the notebook:
torch.save(model.state_dict(), "hand_gesture_cnn_custom.pth")

-------------------------------------------------------------------------------------------------------------------
Model Weights
Trained model weights (.pth) are not included in this repository.

If you want to run inference, you have two options:

Train the model first to generate:

   hand_gesture_cnn_custom.pth
   
Manually provide a trained weight file in the project root directory
Expected location:


hand_cnn3/
├── main.ipynb
├── hand_gesture_cnn_custom.pth

-------------------------------------------------------------------------------------------------------------------


Webcam Inference
The final part of the notebook includes real-time inference using OpenCV.

It:

opens the webcam
preprocesses frames
loads the trained model
predicts the gesture class
smooths predictions using recent outputs
The class labels used for inference are:

python:

['call', 'dislike', 'like', 'stop', 'timeout', 'victory']
To use webcam inference
Make sure:

OpenCV is installed
your webcam is working
hand_gesture_cnn_custom.pth exists
the model class is defined before loading weights

-------------------------------------------------------------------------------------------------------------------

Notes
This repository does not include:
dataset files
trained model weights
The dataset path should be changed from absolute to relative before sharing publicly
If running on Windows, using:
python
  NUM_WORKERS = 0
  
is often safer for DataLoader

If CUDA is available, the notebook will automatically use GPU

-------------------------------------------------------------------------------------------------------------------


.gitignore Recommendation
Use the following .gitignore to avoid uploading unnecessary or large files:

gitignore
# dataset
all_data/

# model weights
*.pth
*.pt

# python cache
__pycache__/
*.pyc

# notebook checkpoints
.ipynb_checkpoints/

# virtual environments
.venv/
venv/
.env

# OS files
.DS_Store
Thumbs.db
-------------------------------------------------------------------------------------------------------------------


Future Improvements
Possible future extensions for this project:

convert notebook code into modular .py scripts
add test/inference script outside Jupyter
export best model automatically
add early stopping
add learning rate scheduling
use transfer learning (e.g. MobileNetV2, EfficientNet)
deploy as a small web app or desktop demo
-------------------------------------------------------------------------------------------------------------------


License
You can add a license depending on how you want to share the project, for example:

MIT License
Apache 2.0
or keep it without a license for now

-------------------------------------------------------------------------------------------------------------------

Author
Developed by Arshia.