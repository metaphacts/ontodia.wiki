# Changing element and link templates

Ontodia library provides ability to change visual style of any element on the paper.
Not only color or icon can you change, but also any style or template of any element can be replaced by new one.

## Template examples

### Element template
```
class ELEMENT_TEMPLATE extends React.Component {
    render() {
        return React.createElement(
        	'div', {
          	className: 'example-template',
            style: {borderColor: this.props.color}
          },
       		React.createElement('div', {className: this.props.icon}),
        	React.createElement('label', {}, this.props.label)
        );
    }
}
```

### Link template
```
const LINK_STYLE = {
  connection: {
    stroke: '#3c4260',
    'stroke-width': 2,
  },
  markerSource: {
    fill: '#4b4a67',
    stroke: '#4b4a67',
    d: 'M0,3a3,3 0 1,0 6,0a3,3 0 1,0 -6,0',
    width: 6,
    height: 6,
  },
  markerTarget: {
    fill: '#4b4a67',
    stroke: '#4b4a67',
    d: 'm 20,5.88 -10.3,-5.95 0,5.6 -9.7,-5.6 0,11.82 9.7,-5.53 0,5.6 z',
    width: 20,
    height: 12,
  },
  labels: [{
    attrs: {
      text: {fill: '#3c4260'},
    },
  }],
  connector: {name: 'rounded'},
  router: {name: 'orthogonal'},
};
```

### Element style
```
const ELEMENT_STYLE = { icon: 'ontodia-test-icon', color: 'red' };
```

## How to replace the default template bundles
To refplace any default bundle just pass the new one as a part of viewOptions property for Workspace component.

```
const NEW_LINK_STYLE_BUNDLE = [
    ...
    types => {
        return LINK_STYLE;
    }
    ...
];

const NEW_TYPE_STYLE_BUNDLE = [
    ...
    types => {
        return ELEMENT_STYLE;
    }
    ...
];

const NEW_ELEMENT_TEMPLATE_BUNDLE = [
    ...
    types => {
        return ELEMENT_TEMPLATE;
    }
    ...
];


const props = {
    ref: onWorkspaceMounted,
    viewOptions: {
        linkStyleResolvers: NEW_LINK_STYLE_BUNDLE,
        typeStyleResolvers: NEW_ELEMENT_STYLE_BUNDLE,
        templatesResolvers: NEW_ELEMENT_TEMPLATE_BUNDLE
    }
};

ReactDOM.render(React.createElement(Ontodia.Workspace, props), container)

```
[Run example](https://jsfiddle.net/yf8jg0k0/12/)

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
    	return LINK_STYLE;
    });
    
    workspace.diagram.registerElementStyleResolver(types => {
    	return ELEMENT_STYLE;
    });
    
    workspace.diagram.registerTemplateResolver(types => {
    	return ELEMENT_TEMPLATE;
    });
}

```
[Run example](https://jsfiddle.net/yf8jg0k0/11/)
