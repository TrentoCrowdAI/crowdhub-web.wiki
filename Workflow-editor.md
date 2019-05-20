Folder structure
```
WorkflowEditor
├── ParametersEngine
    ├── parameters
        ├── DesignEditor
        ├── DesignBlockModel.js
        ├── DesignBlocksModel.js
        ├── DoDesignModel.js
        └── index.js
    └── AbstractParameterModel.js
    └── ParametersEngine.js
├── sidebars
    ├── BlockSidebar
    ├── WorkflowSidebar
    └── DraggableBlockTypesListSidebar.js
├── WorkflowGraphEditor
    ├── factories
    ├── models
    ├── widgets
    └── WorkflowGraphEditor.js
├── WorkflowEditor.js
└── WorkflowEditorContainer.js
```

The workflow editor is composed of three sections: a sidebar on the left, the graph editor on the center and a sidebar on the right.
The sidebar on the right contains blocks that can be dragged on the graph editor. The sidebar on the right contains workflow properties or block properties (if one is selected).

**NOTE**: unlke the rest of the application, all the components in this directory don't work as usual React components: they use props and state, but they don't get updated. Instead, there are classes (which name ends with the Model word) that hold the state. The WorkflowEditor component handles the logic to update React when a model changes (calling the `forceUpdate` method).
This approach is used because the library used for the graph editor uses this pattern to allow customization.

Below you can find a brief description of the differen components, ordered like they are used in the application.

## `WorkflowEditorContainer.js`

Blocks listed in the left sidebar and block type definitions used in across the editor are dynamically loaded from the server. This component takes care of loading them (using the BlockTypesService) and renders the WorkflowEditor when they are fetched.

## `WorkflowEditor.js`

This component contains the three different sections of the editor and coordinates the communication between them. This component also contains the reference to the WorkflowGraphModel and causes the update of the view through the call to `forceUpdate`.

## `sidebars/DraggableBlockTypesListSidebar.js`

Shows the list of block types. Every block type corrisponds to a div that can be dragged away.

## `WorkflowGraphEditor`

This folder contains the actual graph editor, which is based on [react-diagrams](https://github.com/projectstorm/react-diagrams).

- how block works and how many are defined
- models/factories/widgets folders


## `sidebars/WorkflowSidebar`


## `sidebars/BlockSidebar`


## `parameters`


