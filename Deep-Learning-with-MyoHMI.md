While standard machine learning algorithms, such as LDA, SVM, and KNN, are more than capable of performing sEMG pattern recognition in most cases, those hoping to use high-dimensional (HD) sensor arrays/grids may achieve higher accuracies with deep learning algorithms such as convolutional neural networks (CNNs). By following the steps outlined in this page, deep learning algorithms may also be used to classify gestures through on-device transfer learning.

## Table of Contents  
[Prerequisites](#prerequisites)  
[Generating the Model](#generating-the-model)  
[Using the Model](#using-the-model)  


## Prerequisites
The following must be installed on your PC:
* A Python IDE such as [PyCharm](https://www.jetbrains.com/pycharm) or [Spyder](https://www.spyder-ide.org).
* The latest version of [Python](https://www.python.org/downloads).
* The latest version of [TensorFlow](https://www.tensorflow.org/install).


## Generating the Model
Rather than generating a deep learning model directly from the mobile device, we will instead generate the model on a PC, then _transfer_ that model to the mobile device. In doing so, the mobile device will no longer have to train the model in real-time which could take hours or days, especially considering the inferior power of a mobile device. To generate the model:

1. Open any Python IDE with TensorFlow installed.

2. Open [generate_training_model.py](https://github.com/sfsu-icelab/Mobile_MyoHMI_App/blob/main/TensorFlowPC/generate_training_model.py)

2. Customize the program (Optional). The neural network described in this program is a 2-layer CNN which accepts an 8-channel x 52-window sEMG image and generates 8 output classes. However, both the architecture and the hyperparameters of the neural network may be changed by making the desired changes in the class constructor, that is, the code enclosed by `def __init__(self, learning_rate=0.001):`.

3. Run the program.

If all goes well, a file named "model.tflite" should appear in the same directory.


## Using the Model
Now the "model.tflite" file that we previously generated must be moved to the mobile device storage. To do this:

1. Open Android Studio.

2. Open the Mobile_MyoHMI_App project.

3. Copy "model.tflite" to the folder "/app/src/main/assets/model".

4. Run the project

The deep learning model that we generated may now be used by the mobile device for classification. Note that the user will still be prompted to perform gestures as the app will use that data to finetune the neural network.