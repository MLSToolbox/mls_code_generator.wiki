File menu is accessible on the first icon on the panel. This menu contains three kinds of options:
* Creating a new pipeline (two first options): the tool provides two options to start creating a pipeline. 
* Load and save pipelines(two options in the middle): these options are meant to read and save the JSON files representing the pipeline.
* Generating code (last option): this option generated the Python code corresponding to the pipeline defined in the general editor area.

<p align="center" width="100%">
   <img src="https://github.com/MLSToolbox/.github/blob/main/media/mls_code_generator/mls_code_generator_file_menu.png" alt="File menu" width="200">
</p>

## Creating a new pipeline
* New Empty Pipeline: this option is for creating the pipeline from scratch. 
* New Empty Pipeline: this option allows to create a pipeline froma a template. The pipeline from the template will be loaded into the General Editor area.

The templates are JSON files representing pipelines. The offered templates are the ones defined in the file [available_editors.json](https://github.com/MLSToolbox/mls_code_generator_config/blob/main/templates/available_editors.json) in the folder [mls_code_generator_config/templates](https://github.com/MLSToolbox/mls_code_generator_config/tree/main/templates). Template JSON files are stored in the same folder. 

<p align="center" width="100%">
   <img src="https://github.com/MLSToolbox/.github/blob/main/media/mls_code_generator/mls_code_generator_templates.png" alt="Pipeline Templates" width="50%">
</p>

## Load and save pipelines
* Load Pipeline 
* Save Pipeline

## Generationg Code
A zip file is generated including the Python code corresponding to the pipeline into the General Editor area.
 
<p align="center" width="100%">
   <img src="https://github.com/MLSToolbox/.github/blob/main/media/mls_code_generator/mls_code_generator_code.png" alt="Generated code" width="500">
</p>