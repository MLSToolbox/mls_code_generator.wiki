The MLS Code Generator is designed to be extendable. The typical extension that is done is the addition of new tasks, that are represented as new type of nodes in the editor. This page contains the details to extend the editor and the code generation with new nodes. 

We use an example that needs the new node named IrisDatasetLoader that corresponds to a Data Collection node. This new task allows you to add a new node to your pipelines, which provides the data and target for the [Iris Dataset](https://scikit-learn.org/stable/auto_examples/datasets/plot_iris_dataset.html#sphx-glr-auto-examples-datasets-plot-iris-dataset-py). 

For the tool to add the option for the new node, in the [MLS Code Generator Config](https://github.com/MLSToolbox/mls_code_generator_config), a new node needs to be specified:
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

After all this changes, the [MLS Library](https://github.com/MLSToolbox/mls_lib) is extended, the code generator can use this class for its pipelines.

All this code can be found in the branches `new_feature_demo` of the [MLS Library](https://github.com/MLSToolbox/mls_lib) and [MLS Code Generator Config](https://github.com/MLSToolbox/mls_code_generator_config) repositories.