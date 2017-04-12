Ontodia library provides ability to change visual style of any element on the paper.
Not only color or icon can you change, but also any style or template of any element can be replaced by new one.

## How to replace the default template bundles
To refplace any default bundle just pass the new one as a part of viewOptions property for Workspace component.

```
const NEW_LINK_STYLE_BUNDLE = [
    ...
    types => {
        return CUSTOM_LINK_STYLE;
    }
    ...
];

const NEW_TYPE_STYLE_BUNDLE = [
    ...
    types => {
        return { icon: 'custom-ontodia-icon', color: 'red' };
    }
    ...
];

const NEW_ELEMENT_TEMPLATE_BUNDLE = [
    ...
    types => {
        return CUSTOM_ELEMENT_TEMPLATE;
    }
    ...
];


const props = {
    ref: onWorkspaceMounted,
    viewOptions: {
        linkStyleResolvers: NEW_LINK_STYLE_BUNDLE,
        typeStyleResolvers: NEW_TYPE_STYLE_BUNDLE,
        templatesResolvers: NEW_ELEMENT_TEMPLATE_BUNDLE
    }
};

ReactDOM.render(React.createElement(Ontodia.Workspace, props), container)

```
[Run example](https://jsfiddle.net/yf8jg0k0/9/)

## How to add new template
To extend default bundles, use API of the DiagramView.

```
function onWorkspaceMounted(workspace) {
    if (!workspace) { return; }

    const model = workspace.getModel();
    
    model.importLayout({        
        dataProvider: new Ontodia.SparqlDataProvider({
            endpointUrl: 'https://library-ontodia-org.herokuapp.com/sparql',
            imagePropertyUris: [                
                'http://xmlns.com/foaf/0.1/img',
            ],
            queryMethod: Ontodia.SparqlQueryMethod.GET
        }, Ontodia.OWLStatsSettings),
    });
    
    workspace.diagram.registerLinkStyleResolver(types => {
    	return CUSTOM_LINK_STYLE;
    });
    
    workspace.diagram.registerElementStyleResolver(types => {
    	return {icon: 'ontodia-test-icon', color: 'red' };
    });
    
    workspace.diagram.registerTemplateResolver(types => {
    	return ExampleTemplate;
    });
}

const NEW_LINK_STYLE_BUNDLE = [
    ...
    types => {
        return CUSTOM_LINK_STYLE;
    }
    ...
];

const NEW_TYPE_STYLE_BUNDLE = [
    ...
    types => {
        return { icon: 'custom-ontodia-icon', color: 'red' };
    }
    ...
];

const NEW_ELEMENT_TEMPLATE_BUNDLE = [
    ...
    types => {
        return CUSTOM_ELEMENT_TEMPLATE;
    }
    ...
];


const props = {
    ref: onWorkspaceMounted
};

ReactDOM.render(React.createElement(Ontodia.Workspace, props), container)

```
[Run example](https://jsfiddle.net/yf8jg0k0/10/)
