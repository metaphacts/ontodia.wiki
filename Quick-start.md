# Ontodia quick start
To quickly start experimenting with Ontodia, there are two options:

- use prepared JSFiddle at https://jsfiddle.net/yf8jg0k0/2/
- clone sources, compile and run it

## Run it locally

Ontodia can be run on Linux, MacOS and Windows. You will need git, node.js 4+ and npm 3+ installed.
For help with installing node.js on your platform please consult [guide](http://stackoverflow.com/documentation/node.js/1294/installing-node-js#t=201703161251073146781)

When everything's installed, run these commands

    git clone https://github.com/ontodia-org/ontodia.git
    cd ontodia
    npm install
    
This will get you Ontodia sources, and install all of it's dependencies.

Ontodia needs data, you need to provide a SPARQL endpoint URL in environment property. We've set simple dataset at https://library-ontodia-org.herokuapp.com/sparql to use in demonstration purposes.

Then, for MacOS and Linux:
  SPARQL_ENDPOINT=https://library-ontodia-org.herokuapp.com/sparql npm run demo
For Windows:
  set SPARQL_ENDPOINT=https://library-ontodia-org.herokuapp.com/sparql
  npm run demo

Output should be as follows (truncated)
  
Point your browser to http://localhost:10444/sparql.html
and you should see following screen:

To modify calls to Ontodia API, change file src/examples/sparql.ts, it will be recompiled and browser code would be updated automatically.

To close development center, send interrupt Ctrl-C (Cmd-C) in the console.




