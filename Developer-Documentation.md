> This is work in progress

# Description
Ontodia is a JavaScript library that allows to visualize, navigate and explore the data in the form of an interactive graph based on underlying data sources. The library is a major front-end component in ontodia.org web application that provides semantic data visualization services.

# Features

1. Ontodia JavaScript library with no back-end, easily embeddable in applications
2. Creation of nice-looking diagrams for any graph-like structures
3. Rich user interaction - zoom, pan, move elements and links
4. Layout algorithms to auto layout your diagram is in place
5. Support of rich customizable elements with labels, images, properties, connections
6. Simple navigation over the graph by traversing element connections
7. Multi-parameter search functionality, including full-text search on supported data sources
8. Support of extreme large data sources (100Mln+ nodes)
9. Loading/persisting of diagram layout to store and share diagrams
10. Provide a graph to visualize, Ontodia layouts it and fetches additional data 
11. Support multi-lingual data sets, switch languages on the fly
12. Support of SPARQL endpoint as datasource out-of-the-box
13. Supports up to 200+ elements on diagram with decent performance

# How it fits with other visualization solutions

There are graph visualization solutions, but they require for developer to prepare all the graph data themselves, and require much more efforts to provide navigation, filtering, visual customization, save/load functionality, support for large data sets, etc, when Ontodia has all of those features built-in.

# How to use

## Try it out

To try the library, there are number of options:

* register with Ontodia.org service, create your data source and try to navigate through your data
* check out our live example at http://embed.plnkr.co/YPDRsHPIpJqFD7xNnPs3/
* clone ontodia repository and run `npm install && npm run demo`, point your browser to http://localhost:10444/ and browse through examples. You can see source files at `src/examples/`, try to modify them to see demos recompiled on-the-fly.

## Bundling with your application

Ontodia is written in TypeScript language, uses npm dependencies and uses webpack to build JavaScript bundle. Ontodia builds is available in npm: https://www.npmjs.com/package/ontodia.

If you don't use TypeScript, you can still use Ontodia library without any functionality degradation. However, for TypeScript users all needed type definitions are provided along with the library to use type information for type checking.

Also, your options will vary on whether you use JavaScript modules/build tool.

TODO: Describe the options.

## Initialize Ontodia instance

    const props = {
      onSaveDiagram: workspace => {
        const layout = workspace.getModel().exportLayout();
        console.log(layout);
      },
      ref: workspace => {
        if (workspace) {
          const model = workspace.getModel();
          model.importLayout({
            dataProvider: new DemoDataProvider(),
            preloadedElements: {},
            preloadedLinks: [],
            layoutData: undefined,
          });
        }
      },
    };
    
    ReactDOM.render(
      React.createElement(Ontodia.Workspace, props),
      document.getElementById('root')
    );


## Specifying data source

Ontodia uses `data providers` to get the data into it's internal representation. Data providers are responsible to get graph structure from underlying storage and to get needed data on-the-fly for interactive navigation. For more information on data providers, address "How to write your own data provider".

There are some available data providers:

* sparql endpoint with OWL
* Wikidata provider

## Provide a graph to visualize

You can specify a graph to visualize.

## Saving and storing the diagram

There is an API of getting layout of a graph and initializing Ontodia instance with stored layout.

## Customizing elements

Ontodia has support for customization of elements, and some templates for RDF OWL vocabulary are built-in. However, developer has an option to discard predefined and create his own customization by providing Handlebars or React templates to render an element.

# Writing your own data provider

Please see interface of Provider and SparqlProvider or WikidataProvider.

# How to build the library

Library is built with webpack. To build library, execute `npm install` to get all the dependencies and `npm run build` to run webpack to build Ontodia from sources.

# How to contribute

Please create pull request describing changes
Please follow STYLEGUIDE
