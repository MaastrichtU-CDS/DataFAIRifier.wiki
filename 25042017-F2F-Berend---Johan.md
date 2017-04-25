# Agenda
* Status CWL
* Status query expansion
* Lunch 12:30
* Update Adriënne (13:30)
* Discuss continuing plan & hack hack hack....

## Status CWL
CWLTool works under ubuntu, only pentaho has an issue finding the starting point.
D2r works as well, only needs an extra curl step and a workflow to orchestrate everything
curl: needs `-d @filename` to work, will try this during hack hack hack
CWL documentation can be found [here](http://www.commonwl.org/v1.0/)

### Todo CWL
* [DONE] Pentaho check why it fails on execution in cmdline
* curl adding file contents in CWL ==> $(self.basename) could maybe help
* [DONE] Make workflow which does all steps
* put complete workflow (including tools) in docker container

## Status query expansion
Attempted dive in Java code, but looks like reasoning already happens in-memory. Secondly, ontop translates SPARQL queries into sql queries. It could replace d2r as a mapping tool (using R2RML), and have a sparql-endpoint on the staging db. Furthermore, it performs the reasoning on the query level, maps it to the database, and performs the database queries. Therefore the performance of this system might not be this bad after all (as reasoning is not done on the data, but on the queries; as far as we understand it now).
Ontop talks about Tbox and OBDA (Ontology based data access), Tbox is the terminology (what we call ontology). OBDA is functionality what we currently have in d2r mappings. But it can also work with Abox data (instance data based on a Tbox), for more information see [link](http://www.mkbergman.com/489/ontology-best-practices-for-data-driven-applications-part-2/).

### TODO Query expansion: 
* Load ROO ontology (http://bioportal.bioontology.org/ontologies/ROO) in ontop
* Map/query csv data (https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/data/original/thunderSubSet.csv) and map using R2RML
* Try building a query which demands reasoning (subclass-of)