# Adding new nodes/tasks to the code generator
The MLS Code Generator is designed to be extendable. The typical extension that is done is the addition of new tasks. In this example, a new task called IrisDatasetLoader will be added. This new task allows you to add a new node to your pipelines, which provides the data and target for the [Iris Dataset](https://scikit-learn.org/stable/auto_examples/datasets/plot_iris_dataset.html#sphx-glr-auto-examples-datasets-plot-iris-dataset-py). 

For the tool to add the option for the new node, in the [MLS Code Generator Config](https://github.com/MLS-Toobox/mls_code_generator_config), a new node needs to be specified:
```json
{           
    "node" : "IrisDatasetLoader",
    "category" : "Data Collection",
    "info" : {
        "title" : "Loads Iris dataset from sklearn"
    },
    "params" : [
        {"param_label" : "description", "param_type" : "description", "show" : true}
    ],
    "inputs" : [],
    "outputs" : [
        {"port_label" : "data", "port_type" : "DataFrame"},
        {"port_label" : "target", "port_type" : "DataFrame"}
    ],
    "dependencies" : {
        "data_collection" : {
            "origin": "custom",
            "value": "IrisDatasetLoader"
        }
    },
    "external_dependencies" : [],
    "origin" : {
        "custom" : "IrisDatasetLoader"
    }
}
```
Here, the value for `"node"` provides the task's name, the `category` specifies in which group the node will be added, `info` provides some information about what the node does. `params` doesn't provide any extra information but a description is always helpful so the user can annotate any details about the node, no ports for `inputs` are required and the `outputs` are the data and labels, all of the type `DataFrame`. Then it is important to specify in the `dependencies` where the class that executes this task is and in `origin` the name of the class. The new node will appear in the MLS Toolbox Client.

Finally, the mls_lib needs to be extended to implement the class executing the task. As written in the configuration, this class is added to the data_collection folder:
```python
""" IRIS DATASET LOADER """
from mls_lib.orchestration.task import Task
from mls_lib.objects.data_frame import DataFrame
from sklearn import datasets

class IrisDatasetLoader(Task):
    """ Iris Dataset Loader """

    def __init__(self) -> None:
        super().__init__()
    
    def execute(self):
        iris = datasets.load_iris()
        iris_data = iris.data
        iris_target = iris.target
        
        iris_data_df = DataFrame()
        iris_data_df.set_data(iris_data)
        
        iris_target_df = DataFrame()
        iris_target_df.set_data(iris_target)
        
        self._set_output("data", iris_data_df)
        self._set_output("target", iris_target_df)
```

It is important to update the `__init__.py` of the data_collection folder so the class can be imported directly:

```python
""" Data Collection Components """
# PREVIOUS MODULES
from . iris_dataset_loader import IrisDatasetLoader
```

Now that the [MLS Library](https://github.com/MLS-Toobox/mls_lib) is extended, the code generator can use this class for its pipelines.

All this code can be found in the branches `new_feature_demo` of the [MLS Library](https://github.com/MLS-Toobox/mls_lib) and [MLS Code Generator Config](https://github.com/MLS-Toobox/mls_code_generator_config) repositories.

# Simple Pipeline example
One simple case for the pipeline can be shown by giving a trivial solution for a prediction in one of the toy datasets that SciKit Learn provides. The selected dataset for this example is the [Diabetes dataset](https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html)
## Dataset information
The dataset is composed of 442 samples and 11 columns. The first 10 columns provide information about the patient, and the final one shows the expected progression of the diabetes in one year. 
## The pipeline
![main editor](https://raw.githubusercontent.com/MLS-Toolbox/pipeline_examples/main/diabetes_prediction/media/00_main.png)
The pipeline is composed of a `Data Collection` stage, which gets the raw data from a file, a `Feature Engineering` stage, which splits the columns into the features used to train and the truth or target values and performs some transformations on the data to facilitate the training, and a `Model Training` stage, which splits the intro train and test subsets and trains the model. Finally, the 'Model Evaluation' stage gives an accuracy metric for our model. 
The model file used in this pipeline can be found on the [pipeline examples](https://github.com/MLS-Toolbox/pipeline_examples/tree/main/diabetes_prediction) repository.
## The results
By tweaking some of the parameters, this pipeline can obtain an accuracy of almost 60% while maintaining a train percentage of 70% of the dataset.

# Real case scenario example
For a real case scenario, a pipeline that tackles the [Big Mart Sales Prediction Practice Problem](https://www.analyticsvidhya.com/datahack/contest/practice-problem-big-mart-sales-iii) hackathon. The dataset is explained in the *Problem Statement* tab. Summing up, some information from an item is given and the idea is to predict the sale price of a given item in a given outlet.
## Dataset information
For this problem, the organizers provide two files, one used for training and the other for performing a prediction and doing a submission. The data scientists at BigMart have collected 2013 sales data for 1559 products across 10 stores in different cities. The train dataset has  8523 samples and the submission one has 5681 values. 
## The pipeline
![main editor real case scenario](https://raw.githubusercontent.com/MLS-Toolbox/pipeline_examples/main/big_mart_sales_prediction/media/00_main.png)
The pipeline is composed of 7 stages, where the *Data Cleaning* one is reused as it needs to be performed for both datasets. The model file and a detailed description of the pipeline are on the [pipeline examples](https://github.com/MLS-Toolbox/pipeline_examples/tree/main/big_mart_sales_prediction) repository.
## The results
After playing with different parameters, to model obtained an accuracy of 61% while maintaining a train percentage of 70% of the dataset. The submission to the hackathon got a score of **1 153**, placing it in the 1 500 place of the 50 000 submissions.