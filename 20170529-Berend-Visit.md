## RML
Makes queries, which are "logicalTable"  objects. LogicalTable objects are afterwards used in the actual mapping.
In the mapping, RML defines subjects, and Predicate-Object representations (encapsulated in a TriplesMap).
There is no option of mapping tables, however this can be done in the SQL query (with case switches), or better in a view.

## Ontop in Protege
Protege converts r2rml into obda format (stored next to the ontology), which works with ontop. After enabling the ontop reasoner, you can use the Ontop sparql query tab to query the sources, including owl2-QL reasoning.
Furthermore, you can materialize the mappings, which means that the individuals are added into Protege (including the complete reasoning hierarchy).

## Ontop in Sesame / RDF4J
The same library as used in Protege is also available in Sesame/RDF4J. They have a pre-built package (including tomcat/jetty) available.
In this Sesame instance, you can select Ontop RDF as a store type, and provide the ontology and obda mapping file. Afterwards, you can query the sparql endpoint, similar to regular endpoints and the query tab in Protege.