Ontodia has an API for storing and loading a diagram. Since Ontodia builds diagrams over existing graph data, the library 
 honors this data and when diagram is stored only geometry of diagram is stored in fact - positions of elements, links. Each time diagram is loaded the actual data (classes, labels, properties) is retrieved from underlying data source to ensure the current data is being displayed.

Diagram layout data is an object that is safely serializable to JSON.

## Using the API ## 

Please see examples and usage in https://github.com/ontodia-org/ontodia/blob/master/src/examples/demo.ts

### Saving the diagram ###

You can store diagram by providing onSaveDiagram handler to Workspace properties. It's called when the user clicked "Save Diagram" button. You can access current diagram geometry with `workspace.getModel().exportLayout()`.

```
const props: WorkspaceProps & ClassAttributes<Workspace> = {
    ref: onWorkspaceMounted,
    onSaveDiagram: workspace => {
        const {layoutData} = workspace.getModel().exportLayout();
        window.location.hash = saveLayoutToLocalStorage(layoutData);
        window.location.reload();
    },
};
```

### Loading the diagram ###

Diagram can be loaded by passing stored layout when initializing the diagram. There is validateLinks option that will force Ontodia to check all the links in the diagram for existence before displaying it to the user.

```
const layoutData = ...;
model.importLayout(
{layoutData, dataProvider: new DemoDataProvider(), validateLinks: true});
```

