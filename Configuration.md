The Code Generator uses a defined model to generate code that is confifured through a JSON file, for each node the corresponding code is implemented as part of the mls_lib library.

. The nodes that are available for the user to put on the client are available on the [mls_code_generation_configuration](https://github.com/MLS-Toobox/mls_code_generator_config) repository. The nodes specified have all the necessary data to generate code that is implemented inside the [mls_lib](https://github.com/MLS-Toobox/mls_lib), which has the functionality of the node.

For each node representing a task in the editor, there are a node in the file [nodes.json](https://github.com/MLSToolbox/mls_code_generator_config/blob/main/nodes.json) in the mls_code_generation_configuration repository
Let's go through the fields that define a node:
* `node`: Defines the display name of the node on the client.
* `info.title`: Brief description of the functionality of the node.
* `category`: Used for organizing the nodes on the client.
* `params`: List of parameters that are used to customize the working of the node.
    * `param_label`: Name of the param.
    * `param_type`: Type of the value that goes in the parameter.
        * `string`
        * `number`
        * `description`: string that can not be parametrized
        * `list` 
        * `map`
        * `option`: Value must be taken from a provided list of values on the `options.json`.
        * `option_of_options`: Similar to `option`, but the available options are split into categories.
    * `optionId` (opt): Required to identify what list of options is used in the `option` and `option_of_options` to be used.
    * `show`: Boolean is used to know if it is interesting to show the value of the parameter on the node.
* `inputs`: List of the sockets that will be used as inputs.
    * `port_label`: Label of the socket in the interface.
    * `port_value`: Name of the argument in the implementation of the node that uses the value of this input.
    * `port_type`: Type of the socket, defined in the `sockets.json`. It should refer to the type of data that is moving through the port.
* `outputs`: List of the sockets that will be used as outputs.
    * `port_label`: Label of the socket in the interface.
    * `port_value`: Name of the argument in the implementation of the node that uses the value of this output.
    * `port_type`: Type of the socket, defined in the `sockets.json`. It should refer to the type of data that is moving through the port.
* `dependencies`: Dictionary used for the code generator to know what module of MLS Lib to import this node from and other needed codes:
    * **KEY**: Defines the module this node implementation is in.
    * **VALUE**:
        * `origin`: Values can be `custom` or `parameter`
        * `value`:
            * In case of `origin=custom`: The import is going to be done from the value in this field.
            * In case of `origin=parameter`: The import is going to be done from the value of the parameter specified in this field.
* `origin`: Definition used to generate the code and where to get the name of the implementation from.
    * `custom`: Custom name for the class.
    * **OR**
    * `parameter`: The value here is the label of the parameter that has the name of the class as its value.
 
After adding any new nodes to the configuration. Code can be generated with this configuration and therefore its implementation must be added as a new step inside the MLS Lib.

From the definition of the nodes, it can be easily understood that new datatypes that require new sockets can be expanded on the `sockets.json` file of the configuration.

The values for the `options` and `options_of_options` types of parameters can be extended by modifying the `options.json` file.
