This page contains an example of using the editor to generate code for a pipeline to provide a solution for a prediction in one of the toy datasets that SciKit Learn provides. The selected dataset for this example is the [Diabetes dataset](https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html)

# Dataset information
The dataset is composed of 442 samples and 11 columns. The first 10 columns provide information about the patient, and the final one shows the expected progression of the diabetes in one year. 

# The pipeline
![main editor](https://raw.githubusercontent.com/MLS-Toolbox/pipeline_examples/main/diabetes_prediction/media/00_main.png)
The pipeline is composed of a `Data Collection` stage, which gets the raw data from a file, a `Feature Engineering` stage, which splits the columns into the features used to train and the truth or target values and performs some transformations on the data to facilitate the training, and a `Model Training` stage, which splits the intro train and test subsets and trains the model. Finally, the 'Model Evaluation' stage gives an accuracy metric for our model. 
The model file used in this pipeline can be found on the [pipeline examples](https://github.com/MLS-Toolbox/pipeline_examples/tree/main/diabetes_prediction) repository.

# The results
By tweaking some of the parameters, this pipeline can obtain an accuracy of almost 60% while maintaining a train percentage of 70% of the dataset.

# Real case scenario example
For a real case scenario, a pipeline that tackles the [Big Mart Sales Prediction Practice Problem](https://www.analyticsvidhya.com/datahack/contest/practice-problem-big-mart-sales-iii) hackathon. The dataset is explained in the *Problem Statement* tab. Summing up, some information from an item is given and the idea is to predict the sale price of a given item in a given outlet.

# Dataset information
For this problem, the organizers provide two files, one used for training and the other for performing a prediction and doing a submission. The data scientists at BigMart have collected 2013 sales data for 1559 products across 10 stores in different cities. The train dataset has  8523 samples and the submission one has 5681 values. 
## The pipeline
![main editor real case scenario](https://raw.githubusercontent.com/MLS-Toolbox/pipeline_examples/main/big_mart_sales_prediction/media/00_main.png)
The pipeline is composed of 7 stages, where the *Data Cleaning* one is reused as it needs to be performed for both datasets. The model file and a detailed description of the pipeline are on the [pipeline examples](https://github.com/MLS-Toolbox/pipeline_examples/tree/main/big_mart_sales_prediction) repository.

# The results
After playing with different parameters, to model obtained an accuracy of 61% while maintaining a train percentage of 70% of the dataset. The submission to the hackathon got a score of **1 153**, placing it in the 1 500 place of the 50 000 submissions.