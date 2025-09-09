This page contains an example of using the MLSToolbox Code Generator tool for graphically defining an ML pipeline and generating the corresponding Python code. The defined ML pipeline aims to train a linear regression model for sentiment analysis using the users' review comments about their purchase experience in the largest department store in Brazilian marketplaces. 

# Dataset information

The selected datasets for this example and their structure may be found in the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

# The pipeline

<img width="1159" height="305" alt="image" src="https://github.com/user-attachments/assets/9e3f81d1-55d9-4376-ab47-4553928f210a" /> 

The pipeline is composed of the following stages:
* `Data Collection`: gets the data of the customers, purchases and review comments from the olis_data_dataset dataset
* `Data Cleaning`: replace null values for the median for 4 columns and replace null values for a specific text "No Review" for the review_comment_message column
* `Feature Engineering`: selects the columns to train the model and splits the columns into the features used to train and the truth or target values. 
* `Model Training`: splits the features and truth into data to train the model and into data for testing the model.
* `Model Evaluation`: calculates the accuracy, MSE and R2 metrics of the trained model.

All the information required to reproduce the diabetes example and the generated code of the ML pipeline can be found on the [pipeline examples](https://github.com/MLSToolbox/mls_pipeline_examples/tree/main/diabetes_prediction) repository.

# Data cleaning stage

posar algun detall o imatge del que es pot fer al cleaning

# Data collection

Comentar que les dades s'agafen d'un .csv amb les dades curades, però que es podria fer la combinació dels diferents .csv en el data collection.

<imatge que està fent la lidia amb un data collection amb joins>