# Technological overview

Ontodia is written in [TypeScript language](https://www.typescriptlang.org), uses [npm](https://www.npmjs.com/) package manager for dependencies and uses [webpack](https://webpack.js.org/) to build JavaScript bundle. 

Ontodia builds are available in npm repository: https://www.npmjs.com/package/ontodia.

The main integration scenario for Ontodia is to use it as an npm dependency in your project and package it along with other dependencies into your application by build and package system you use, however fallback to `<script>` loading also exists.

# Usage of TypeScript language

Though Ontodia is written in TypeScript, you can still use Ontodia library without any functionality degradation in JavaScript application, Ontodia build has JavaScript as well. 

However, for TypeScript users all needed type definitions are provided along with the library to use type information for code completing, documentation and type checks.

# Using Ontodia as npm dependency

You can reference Ontodia npm package in your `package.json` and use it through modules. Ontodia has the following dependencies:

name         | dependency type
-------------|----------------
`react` | peer dependency
`react-dom` | peer dependency
`@types/backbone` | peer dependency required only for TypeScript projects
`@types/react` | peer dependency required only for TypeScript projects
`jquery` | runtime dependency
[Bootstrap 3](http://getbootstrap.com/) | runtime dependency
[Font Awesome](http://fontawesome.io/) | runtime dependency

When engaging with Ontodia, you might want to take a look at a couple of example projects with sample html page and aligned build process:

- [TypeScript example](https://github.com/ontodia-org/ontodia-typescript-example)
- [JavaScript example](https://github.com/ontodia-org/ontodia-javascript-example) 

# Loading Ontodia via `<script>`

## Building Ontodia with all dependencies

Ontodia requires some dependencies to run, and default npm build of Ontodia does not contain all the dependencies, requiring application to provide those dependencies on build step. When using Ontodia without any build pipeline, you need to have all dependencies bundled with Ontodia. You can do this by building Ontodia with BUNDLE_PEERS environment variable set. This command will do it on Linux/MacOS:

    BUNDLE_PEERS=true npm run build

Bundle will be at dist/ontodia.js

## Including it into your project.

To bootstrap Ontodia, you will have to include some other dependencies by yourself:
- React
- React-DOM
- Bootstrap JS & CSS & Theme
- JQuery (dependency of Bootstrap JS)
- Font Awesome

We've created [JSFiddle example](https://jsfiddle.net/yf8jg0k0/2/).

The resulting code will look like this: 

    <html><head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">
    <script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.1/jquery.min.js"></script>
    <script type="text/javascript" src="https://library-ontodia-org.herokuapp.com/assets/0.4.0-dev.20170315/ontodia.js"></script>
    <link rel="stylesheet" type="text/css" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    <link rel="stylesheet" type="text/css" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css">
    <link rel="stylesheet" type="text/css" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css">
    <script type="text/javascript" src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/react/15.4.0/react.js"></script>
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/react/15.4.0/react-dom.js"></script>

    <style type="text/css">
        html, body, #root {
            height: 100%;
            overflow: hidden;
            margin: 0;
            padding: 0;
        }
    </style>

    <script type="text/javascript">//<![CDATA[
    window.onload=function(){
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

    const props = {
        ref: onWorkspaceMounted,
    };

    const container = document.createElement('div');
    container.id = 'root';
    document.body.appendChild(container);
    ReactDOM.render(React.createElement(Ontodia.Workspace, props), container)

    }//]]> 

    </script>

    
    </head>

    <body>
    <div id="container">

    </div>
    
    </body>
    </html>
