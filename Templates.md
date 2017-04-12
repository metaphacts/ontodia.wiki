# Elements and links customization

## Description

Ontodia library provides ability to change visual style of any element on the paper.
Not only color or icon can you change, but also any style or template of any element can be replaced by new one.
If you want to change any of Ontodia element, there are three main things for you. It is a LinkStyle, a ElementTemplate and a CustomTypeStyle.

### LinkStyle
The LinkStyle object describes the way how the link with specified type will be vizualized in the graph. You can change the thikness, color, type or even routing of the link.
A list of parameters is inherited from joint.js link element. (See details here: http://resources.jointjs.com/tutorial/link-styling)

### ElementTemplate
The ElementTemplate is the markup which describes how a diagram element with specified id will look like.
From code point of view the ElementTemplate is react component with a next object defined as a property of react component:
```
interface TemplateProps {
    types: string;
    label: string;
    color: any;
    icon: string;
    iri: string;
    imgUrl?: string;
    isExpanded?: boolean;
    propsAsList?: PropArray;
    props?: Dictionary<Property>;
}
```
The simplest Element Template can looks like:
#### template.tsx:
```
class CustomElementTemplate extends React.Component {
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
#### template.css:
```
.template-1-first-class {
  border-radius: 100px;
  background-color: white;
  border: 1px solid black;
  width: 200px;
  height: 200px;
}
```

### CustomTypeStyle
The CustomTypeStyle is an object which contains two fields - a color and an icon:
```
const customTypeStyle = {color: '#eaac77', icon: 'ontodia-person-icon'};
```
Both fields have string as type format. Color is represented as a value from css (for example: '#aaffbb' or 'rgb(100, 255, 50)'). The icon field represented as string as well, and actually it is a name of a css-class, which can looks like as:
```
.ontodia-person-icon::after {
  content: "\1F464";
  min-width: 10px;
  min-height: 10px;
  border-radius: 100px;
  overflow: hidden;
  font-style: normal;
}
```

## Applying templates

Ontodia already has number of default LinksStyles, ElementTemplates, CustomTypeStyle, and there are special rules for describing which template or style is for which types. These rulres are defined as a Resolvers. Resolver is a function which obtain a number of types, represented as an array of strings, and returns one of the objects we was talking about or can returns undefined value. 
(the LinkStyle, the ElementTemplate, CustomTypeStyle, undefined)

As far as we are talking about three things - the LinkStyle, the ElementTemplate and the CustomTypeStyle, there are three types of resolvers:

### LinkStyleResolver - rules for LinkStyles
```
function linkStyleResolver (types: string[]) {
    const LINK_TYPE_OF: LinkStyle = {
        connection: {
            stroke: '#8cd965',
            'stroke-width': 2,
        },
        markerTarget: {
            fill: '#8cd965',
            stroke: '#5b9a3b',
        },
    };
    if (types.indexOf('http://www.w3.org/1999/02/22-rdf-syntax-ns#type') !== -1) {
        return LINK_TYPE_OF;
    } else {
        return undefined;
    }
}
```
### TemplateResolver - rules for ElementTemplates
```
function templateResolver (types: string[]) {
    if (types.indexOf('http://www.w3.org/2000/01/rdf-schema#Class') !== -1) {
        return CustomElementTemplate;
    } else {
        return undefined;
    }
}
```
### TypeStyleResolver - rules for CustomTypeStyles
```
function typeStyleResolver (types: string[]) {
    if (types.indexOf('http://www.w3.org/2000/01/rdf-schema#Class') !== -1) {
        return { color: '#eaac77', icon: 'ontodia-class-icon' };
    } else {
        return undefined;
    }
}
```

There are default bundles for each type of resolvers.They provide templates for every element on the paper.   
When you place element on the graph, Ontodia's trying to get an ElementTemplate and a CustomTypeStyle for element, if it's node, or LinkStyle, if it's link (edge). When there isn't any special rules for some specific type, the element obtains a basic template and a default icon, or if we talking about link - a basic LinkStyle.

On the way of applying templates created by yourself you can chose two ways to go.

## Replacing the default bundle
The first way is to override the whole default bundle of resolvers, whether it's templateResolvers bundle or any of other resolver-bundles. You can do it during the initialization of ontodia, by passing the bundle as a part of viewOptions property for Workspace component.

    DiagramViewOptions: https://github.com/ontodia-org/ontodia/blob/master/src/ontodia/diagram/view.ts
    Workspace: https://github.com/ontodia-org/ontodia/blob/master/src/ontodia/workspace/workspace.ts

#### LinkStyle + ElementStyle example:
* css:
```
.ontodia-test-icon::after {
  content: "+";
  font-weight: bold;
  min-width: 10px;
  min-height: 10px;
  border-radius: 100px;
  overflow: hidden;
  font-style: normal;
}
```
* js:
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
}

 const CUSTOM_LINK_STYLE = {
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

const props = {
    ref: onWorkspaceMounted,
    viewOptions: {
        typeStyleResolvers: [
            types => {
              return {icon: 'ontodia-test-icon', color: 'red' };
          }
        ],
        linkStyleResolvers: [
            types => {
              return CUSTOM_LINK_STYLE;
          }
        ],
        templatesResolvers: [],
    }
};

const container = document.createElement('div');
container.id = 'root';
document.body.appendChild(container);
ReactDOM.render(React.createElement(Ontodia.Workspace, props), container)
```
[Run example](https://jsfiddle.net/yf8jg0k0/5/)

#### ElementTemplate example:
* css:
```
html, body, #root {
            height: 100%;
            overflow: hidden;
            margin: 0;
            padding: 0;
        }
        
.ontodia-test-icon::after {
  content: "+";
  font-weight: bold;
  min-width: 10px;
  min-height: 10px;
  border-radius: 100px;
  overflow: hidden;
  font-style: normal;
}

.example-template {
    border-radius: 100px;
    background-color: white;
    border: 1px solid black;
    width: 100px;
    height: 100px;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    white-space: nowrap;
}

.example-template label {
    overflow: hidden;
    text-overflow: ellipsis;
}
```
* js:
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
}

class ExampleTemplate extends React.Component {
    render() {
        return React.createElement('div', {className: 'example-template'},
            React.createElement('label', {}, this.props.label)
        );
    }
}

const props = {
    ref: onWorkspaceMounted,
    viewOptions: {
        typeStyleResolvers: [],
        linkStyleResolvers: [],
        templatesResolvers: [
            types => {
              return ExampleTemplate;
          }
        ],
    }
};

const container = document.createElement('div');
container.id = 'root';
document.body.appendChild(container);
ReactDOM.render(React.createElement(Ontodia.Workspace, props), container)

```
[Run example](https://jsfiddle.net/yf8jg0k0/6/)

## Extending the existing bundle
The second way is to extend bundle, which ontodia uses, by new resolvers. After the initialization of Ontodia, (you can subscribe on a specific events or just provide callBack into the workspace) use API of the DiagramView to extend the default bundles.
```
Workspace: {
    ...
    diagram: {
        ...
        registerElementStyleResolver(resolver: TypeStyleResolver): TypeStyleResolver,
        unregisterElementStyleResolver(resolver: TypeStyleResolver): TypeStyleResolver,
        
        registerTemplateResolver(resolver: TemplateResolver): TemplateResolver,
        unregisterTemplateResolver(resolver: TemplateResolver): TemplateResolver,
        
        registerLinkStyleResolver(resolver: LinkStyleResolver): LinkStyleResolver,
        unregisterLinkStyleResolver(resolver: LinkStyleResolver): LinkStyleResolver,
        ...
    }
    ...
}
```

#### ElementTemplate example:
* css:
```
html, body, #root {
            height: 100%;
            overflow: hidden;
            margin: 0;
            padding: 0;
        }
        
.ontodia-test-icon::after {
  content: "+";
  font-weight: bold;
  min-width: 10px;
  min-height: 10px;
  border-radius: 100px;
  overflow: hidden;
  font-style: normal;
}

.example-template {
    border-radius: 100px;
    background-color: white;
    border: 1px solid black;
    width: 100px;
    height: 100px;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    white-space: nowrap;
}

.example-template label {
    overflow: hidden;
    text-overflow: ellipsis;
}
```
* js:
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
    
    workspace.diagram.registerTemplateResolver(types => {
        return ExampleTemplate;
    });
}

class ExampleTemplate extends React.Component {
    render() {
        return React.createElement('div', {className: 'example-template'},
            React.createElement('label', {}, this.props.label)
        );
    }
}

const props = {
    ref: onWorkspaceMounted
};

const container = document.createElement('div');
container.id = 'root';
document.body.appendChild(container);
ReactDOM.render(React.createElement(Ontodia.Workspace, props), container)
```

[Run example](https://jsfiddle.net/yf8jg0k0/7/)