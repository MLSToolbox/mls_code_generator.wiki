File menu is accessible on the first icon on the panel. This menu contains three kinds of options:
* Creating a new pipeline (two first options): the tool provides two options to start creating a pipeline. The first option is creating the pipeline from scratch ("New Empty Pipeline" option) or using a template ("New Pipeline from Template" option).
* Load and save pipelines(two options in the middle): these options are meant to read and save the JSON files representing the pipeline.
* Generating code (last option): this option generated the Python code corresponding to the pipeline defined in the general editor area.

<p align="center" width="100%">
   <img src="https://github.com/MLSToolbox/.github/blob/main/media/mls_code_generator/mls_code_generator_file_menu.png" alt="File menu" width="200">
</p>

**Pipeline Templates**. The templates are JSON files that are located in the specific folder [mls_code_generator_config/templates](https://github.com/MLSToolbox/mls_code_generator_config/tree/main/templates) and need to be included in the file [available_editors.json](https://github.com/MLSToolbox/mls_code_generator_config/blob/main/templates/available_editors.json).