# MLSToolbox Code Generator

MLSToolbox Code Generator is a user-friendly, extensible, and comprehensive tool designed to support data scientists in automating the creation of high-quality ML pipelines based on the application of the core software engineering design principles (cohesion, coupling and object-oriented SOLID principles).

<p align="center" width="100%">
   <img src="https://github.com/MLSToolbox/.github/blob/main/media/mls_code_generator/mls_code_generator_architecture.png" alt="MLSToolbox Code Generator architecture" width="500">
</p>

## Components

The MLSToolbox Code Generator tool comprises a set of repositories that split the different components and functionalities.

| Component| Description |
| ---| ----------- |
| [mls_toolbox_client](https://github.com/MLS-Toobox/mls_toolbox_client) | An Angular-based component for displaying a node-based editor to define ML pipelines |
| [mls_toolbox_server](https://github.com/MLS-Toobox/mls_toolbox_server) | A Flask-based component for redirecting the mls_toolbox_client requests to the services provided by the mls_code_generator |
| [mls_code_generator](https://github.com/MLS-Toobox/mls_code_generator) | A Python component for mainly generating Python code for the ML pipelines represented in the editor |
| [mls_lib](https://github.com/MLS-Toobox/mls_lib) | A Python library containing object classes, used in the generated code, representing the structure and the main concepts required to instantiate any pipeline, its stages and the tasks that these stages perform |
| [mls_code_generator_config](https://github.com/MLS-Toolbox/mls_code_generator_config)| A repository containing several extensible JSON files that define the graphical elements of the graphical editor representing the predefined steps of a ML pipeline |

# Documentation
You can find all the information you need in our [WIKI!](https://github.com/MLSToolbox/mls_code_generator/wiki)).
