# Evaluation of Data Quality for Distributed Learning

## Introduction
Distributed learning using data from multiple hospitals.

Workflow:
* Per hospital
  * perform query on database 
  * train machine learning algorithm on collected data
* Collect and combine knowledge acquired in each hospital
_MdV: Same query performed in multiple hospitals?  Is this considered to be a ‘federated query’?_

We want reasoning over the data (super and subclasses) in order to derive a complete set of data from a query.

_MdV: Who creates these queries? How? How do these queries look like? Are these queries expected to be insufficient, such that additional reasoning is necessary?_

_MdV: Which reasoning is required? Is sub and superclass sufficient, or would other types be interesting as well (in future)?_


Three challenges: 
1)	privacy of the patients must be protected, so data cannot leave the hospitals. Therefore the algorithm should be sent to each hospital separately, instead of collecting data at once
2)	each hospital has a different way of storing patient data in databases, but it is not feasible to change this situation. So we consider this a precondition.
3)	as each hospital has its own approach for data storage, this requires a customized query for each hospital in order to obtain the desired set of data. If we want to have one single query, the data should be standardized across hospitals.

As we would like to conform to international standards for medical terminology and data management, we propose: to map hospital data to common vocabularies, and query data using sparql. 

We evaluate whether our proposed system provides the expected query results, and whether it performs well. 


## Methods
Evaluation of two different database systems:
1.Original dataset mapped to ontology; reasoning within sparql query
2.Dataset converted to RDF and stored in native triple store; reasoning within triple store

### Measures
Evaluation of the systems on two aspects:
1.Performance, i.e., resource footprint and time
2.Quality of query results, i.e., precision and recall compared to gold standard


### Data
Description of patient data 

### Gold Standard
_MdV: I think Shape Expressions are not the type of gold standard that we are looking for. As I understand, shape expressions are used to assess whether RDF data complies to  a schema, i.e., whether these are correctly and logically modeled. Whether this schema is suitable for the project is not relevant in this context.

What we are looking for in this project, is a way to assess whether the query we ask to our system returns the expected, i.e., a complete and correct, set of results. Therefore, I think we need a type of evaluation which is called ‘SPARQL benchmarking’. As there possibly is no suitable benchmark available, we may have to develop our own._

## Results
Precsison and recall (compared to benchmark) of query results for the two systems 
resource footprint and time of queries for the two systems

## Related Work
* Karma system
* From RDB to RDF: On directly mapping relational databases to rdf and owl (Sequeda 2012)
* From RDF to RDB: Ultrawrap sparql execution on relational data (Sequeda 2013)
* A pay as you go methodology for ontology based data access (Sequeda 2017)

## Discussion and Conclusion
