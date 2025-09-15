This page contains an example of using the MLSToolbox Code Generator tool for graphically defining an ML pipeline and generating the corresponding Python code. The defined ML pipeline aims to train a SVM model for image classification into 10 different categories. 

# Dataset information

The dataset used is the [CIFAR-10 dataset] (https://www.cs.toronto.edu/~kriz/cifar.html). It consists of 60,000 32x32 color images in 10 different categories, such as airplanes, cars, birds, cats, and more. Since SVM tends to work better on small-scale datasets, we use a smaller subset of CIFAR-10 for faster training and evaluation. 

# The pipeline

<img width="1120" height="416" alt="image" src="https://github.com/user-attachments/assets/31d2def0-c266-43ab-a70c-b98703007dbb" />

The pipeline is composed of the following stages:
* `Data Collection`: loads the colour images of the CIFAR-10 dataset and their labels.
* `Feature Engineering`: normalizes the data (scaling pixel values to range [0,1]), selects a smaller subset for faster training and selects the columns to train the model. 
* `Model Training`: splits the dataset obtained in the previous stage is split in train and test data and the model is trained with a SVM algorithm.
* `Model Evaluation`: using the trained model makes the predictions and reports the confusion matrix and metrics such as precision, recall, f1-score and support.

All the information of the image classification example and the generated code of the ML pipeline can be found on the [pipeline examples](https://github.com/MLSToolbox/mls_pipeline_examples/tree/main/svm-image-classification) repository.