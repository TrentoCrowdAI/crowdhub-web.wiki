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
This library defines different entities:

- Node
- Port: object that can have link to connect the port to other ports
- Link: connection between ports
- Graph

Eache ntity has a corrisponding Model, Factory and Widget class:

- Model: contains the data and the logic to update the view
- Widget: React component used to render the entity
- Factory: instantiates the Model and Widget for the corrisponding entity

The project extends the following entities:
- BlockNodeModel: extends DefaultNodeModel to add parameters and workflow run status;
- DefaultBlockNodeFactory;
- DoBlockNodeModel: extends BlockNodeModel to use the DoBlockRunAdapter;
- DoBlockNodeFactory;
- BlockPortModel: extends DefaultPortModel to block the user fromc reating recursive dependencies between the blocks
- BlockPortFactory
- WorkflowGraphModel: extends DefaultWorkflowGraphModel;
- WorkflowEngine: extends DefaultWorkflowEngine to register our factories;


Currently there are only two blocks (do and lambda) and lambda blocks use DefaultBlockNodeModel while do blocks use DoBlockNodeModel. This because the do block need to be change it's background color according to the blockingContext parmeter.

refs: [How to add new block types or parameters]()

## `sidebars/WorkflowSidebar`

This components contains the controls to edit properties of the workflow. It uses the RunControls component to show the state of the latest run.

## `sidebars/BlockSidebar`

This component shows the controls to edit properties of the selected block.

## `parameters`


