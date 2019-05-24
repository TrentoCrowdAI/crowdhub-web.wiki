To configure a block just select it. The sidebar on the right will change to show the controls to edit the properties of the block.

Example with a lambda block:
![Lambda block selected](https://raw.githubusercontent.com/wiki/TrentoCrowdAI/servant-web/images/workflow-lambda-block-selected.png)


### Label of a block
Each block as a label (which is unique) and that it's used to identify the block in the lambda code. When you drag a new block, the editor automatically assigns a label, but you're free to customize it using the corresponding input field.

### Cache results of a block
Currently ll the blocks have a cache checkbox as parameter. If the checkbox is checked, when the block is successfully ran the result will be cached and if the workflow will be started again in the future, the block will not start but the result will be loaded from the cache.

## Configuring a do block
The property that a do block has it the code property. If you press the "Open editor" button on block sidebar you'll see a dialog that show the current code of the lambda block.
You can upload a file contianing JavaScript source code insert driectly the code in the small editor.

The code you write will receive a global object called `input` that associates the label of the blocks connected to the input port of the block with the items their returned as output.
To return items from your code just use `return` keyword.

TODO: Document how to return items as output (structure of the object to return).

## Configuring a lambda block

A lambda block has several properties, but they are all documented by a short text that precedes the input control of the property.
Most of the properties are simple number or texts, but there are you properties that are more advanced: The job design and the blocking context.

### Job design

![Do block selected](https://raw.githubusercontent.com/wiki/TrentoCrowdAI/servant-web/images/workflow-do-block-selected.png)

When you drag a do block on the graph the do block doesn't have a design job. You can decide to create the design starting from scratch or using a predefined template.

![Do block selected](https://raw.githubusercontent.com/wiki/TrentoCrowdAI/servant-web/images/pick-do-design-template.png)

Independently from what you choose, you'll then open the design editor, which is also based on drag and drop.

Example of the job design editor having chosen the Text highlight template:

![Job design editor](https://raw.githubusercontent.com/wiki/TrentoCrowdAI/servant-web/images/job-design-editor.png)


TODO: Explain how to use


### Blcoking contexts

TODO: Explain how to use
