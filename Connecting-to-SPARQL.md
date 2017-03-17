# Introduction
Though Ontodia can use almost any graph source to navigate through data and display diagrams, working with RDF graphs is where Ontodia started from.

Right now to operate with RDF data Ontodia needs to connect to SPARQL endpoint with the data. Ontodia fires SPARQL queries to extract data schema - classes, property types and data - elements and links.

Ontodia has a concept of Data Provider to connect to data sources, and there is SparqlDataProvider to connect to RDF/SPARQL data sources.

# Connecting to SPARQL endpoint in demos

Ontodia demos require setting URL of SPARQL endpoint in 'SPARQL_ENDPOINT' environment variable, it should be done before startup of the development server (see [[Quick start]] or [[Embedding examples|Embedding]]).

Default SparqlDataProvider settings will work with small datasets (up to ~50 000 triples), because data provider gathers statistics about class usage, and gathering this information on large data sets creates excessive loads on SPARQL server and will result in timeouts. Also, default full text search will traverse all the data and will be unrealistic with large data sets.

If you wish to browse large data sets, such as DBPedia, Wikidata or any dataset with large amount of triples, please read the SparqlDataProvider options and settings part.

# Ontodia, SPARQL and web browser security

Ontodia is a JavaScript library and all code is executed in a web browser. Since Ontodia accesses remote SPARQL endpoints from web browser, it is subject to security restrictions of modern browsers. Calls to web-servers that differs from web-server Ontodia is loaded from is forbidden by default by [same-origin security policy](https://en.wikipedia.org/wiki/Same-origin_policy).

To comply with this security restrictions, there are two ways:
1. Proxy all SPARQL request by the server Ontodia was run from (this is done by Ontodia development server, all embedding examples, it's approach used in ontodia.org)
2. Use Cross-origin resource sharing or [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) to allow such cross-domain requests.

This problem is not unique to Ontodia and all JavaScript developers calling third-party services encounter with it, documentation exist how to make CORS work on major web servers, or how to proxy requests.

How you will deal with this problem in your case depends on you environment and more than one option could be chosen. 

Some examples:
- SPARQL endpoint may have CORS enabled and you can specify endpoint URL directly with SparqlDataProvider. This is the case of DBPedia and Ontodia's DBPedia example uses it. (see src/examples/dbpedia.ts)
- Ontodia development server proxy all request through with forwarding requests from /sparql-endpoint to URL specified in SPARQL_ENDPOINT environment variable (see webpack.demo.config.js, devServer/proxy part)
- JSFiddle example of Ontodia use CORS-enabled SPARQL endpoint at https://library-ontodia-org.herokuapp.com/sparql

# SparqlDataProvider options and settings

SparqlDataProvider has two things to configure - options and settings. Options were designed to be runtime-focused parameters and settings ought to be changed less often. We understand the possible confusion and that separation could evolve over time.

SparqlDataProvider has following options:
- endpointUrl - sparql endpoint URL to use
- imagePropertyUris - properties to use as image URLs
- prepareImages - function to extract image URL from element model
- queryMethod - wether to use GET (more compatible (Virtuozo), more error-prone due to large request URLs) or POST(less compatible, better on large data sets)

SparqlDataProvider settings have the ability to tune it to particular type of schema or ontology definition (RDFS/ORL differ from Wikidata ontology and have different properties to use as subclass and instance-of relations). Also settings could define how to use full-text search functions of particular triplestore.

There are some preconfigured settings sets:
- OWLStatsSettings - settungs dataset expressed in RDFS/OWL with class usage statistics. This is the default settings Ontodia will use if you don't specify any specific one
- OWLRDFSSettings - same as above, but without class statistics. Suitable for large data sets without full-text function in triplestore
- WikidataSettings - settings for Wikidata with Blazegraph's full text search
- DBPediaSettings - settings for DBPedia, filtering out yago classes, with Virtuozo's full text search.

For more information on available settings please consult extensive JSDoc in the sources (src/ontodia/data/sparql/sparqlDataProviderSettings.ts) and it's use in examples (src/examples/*.ts)

# 