The MLSToolbox Code Generator tool allows data scientists to define ML pipelines using its graph-based editor. Stages are represented by nodes. The data flowing between different stages are represented by connections lines. The canvas for creating the graph representing an ML pipeline is shown in Figure 1.

<p align="center" width="100%">
   <img src="https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/00_home_panel.png" alt="MLS Code Generator editor" width="75%">
</p>
<p align="center" width="100%">
   Figure 1: The main editor view
</p>

The editor is made of panels. The main view, where the graph shows up, has a side menu on the left with different utilities and a side panel on the right that opens when a node is selected.

## The main editor view (poder es podria dir graph explorer)

Using the button on the top left corner (see Figure 1), stages can be added. All the nodes of the editor can be dragged around, copied (`ctrl + c`), pasted (`ctr+v`), and deleted (`ctrl+supr`). At the bottom left corner, the graphical options for moving around the editor and arranging nodes may be found.  

Some nodes may have ports of different colors. The color of the ports indicates what type of data is flowing through the pipeline and connections can only be made between ports of the same type or ports of a generic type. 
Connections between the nodes can be created by dragging from an output port (the ones on the right of one node) to an input port (the ones on the left of another node). Connections can be deleted by dragging from the right part of the connection into the canvas (see Figure 2). 

<p align="center" width="100%">
   <img src="https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/01_connections.png" alt="MLS code generator connection" height="250">
</p>

<p align="center" width="100%">
   Figure 2: Dragging a connection between two stages
</p>

### Graph explorer (pendent de fer)
This section summarizes the stages and nodes available on the editor. By clicking on any nodes or stages, the editor will go to them and open their properties on the right-side panel.

<p align="center" width="100%">
   <img src="https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/02_stage_edit.png" alt="MLS code generator_stage edit" height="300">
</p>

<p align="center" width="100%">
   Figure 3:  (falta modificar la figura)
</p>


## The left (utilities) menu (pendent de fer)

Some useful utilities and important features may be found on the left menu.
In this section, a new editor can be created. It can be created empty, from a template, or from existing editors that must be provided.

Using the `Generate Code` button, the tool will use the defined graph to generate a functional code, and a .zip file with it will be provided with the code.

****Falta figura

## The right-side panel (revisar el text)

The stages can be edited by clicking on them and modifying the stage information in the right-side panel that emerges (see Figure 3). Several information may be update depending on the specific stage. For example, *********falta completar

<p align="center" width="100%">
   <img src="https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/02_stage_edit.png" alt="MLS code generator_stage edit" height="300">
</p>

<p align="center" width="100%">
   Figure X: Updating stage information using the right-side panel
</p>

To add tasks inside a stage, click on it so the side panel on the right shows up, and then click on the "Edit Step" button that should be at the bottom.

Now you're inside the stage, which can be confirmed as the name appearing on the upper left changed to the name of the stage. The button that is next to it allows you to return to the main editor.

<p align="center" width="100%">
   <img src="https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/03_in_stage.png" alt="MLS code generator in stage" height="300">
</p>

You can also see that the `Add stage` button has changed into an `Add` button with an arrow pointing down. By clicking on the arrow, a menu with the available steps shows, and you can configure your step with them. Use the Input and Output nodes of the `Step Management` section to define the inputs and outputs of the stage so it can be connected to other ones.

<p align="center" width="100%">
   <img src="https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/04_add_node.png" alt="MLS code generator in stage" height="300">
</p>

The properties of the nodes can be edited on the side panel.

In the case of the nodes representing stages, a parameter called `link` allows the reutilization of stages. When one stage is linked to another one the stage will inherit the ports, color, and name of the stage they are linked to. Once the code is generated, the executed code is reused from the original stage definition.



