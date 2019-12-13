The ontologies for the initial Loc-I datasets were developed by different teams spread over an extended period. 
As a consequence they follow a variety of design patterns and are highly uneven in their level of detail and the way in which they re-use standard elements from existing RDF vocabularies. Some ontology designers are comfortable borrowing a lot from existing RDF vocabularies, while others prefer to define most things fresh and then map to other RDF vocabularies later, or never. This is partly just a personal preference, but also reflects the level of trust for RDF vocabularies not under local control. 

This issue is particularly significant in the context of developing [rules for Loc-I dataset](Rules-for-Loc-I-datasets) where we want to include many datasets from multiple sources. Given the diversity of data sources, the use of common ontology elements make it easier to implement common query patterns. For this reason we recommend use of elements from a core set of existing RDF vocabularies _as much as possible_ including:

- [RDF](http://www.w3.org/1999/02/22-rdf-syntax-ns) and [RDFS](http://www.w3.org/2000/01/rdf-schema)
- [Dublin Core terms](http://purl.org/dc/terms/)
- [OWL2](http://www.w3.org/2002/07/owl)
- [GeoSPARQL](http://www.opengis.net/ont/geosparql) and [Simple Features](http://www.opengis.net/ont/sf)
- [AGLDWG Datatypes](http://linked.data.gov.au/def/datatype/) 