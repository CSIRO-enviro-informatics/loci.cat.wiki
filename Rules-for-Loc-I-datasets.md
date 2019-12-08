# Rules for Loc-I datasets

This page describes rules for datasets to be Loc-I conformant. Conforming to these rules will enable datasets to be integrated in the Loc-I index.

Contents
* [URI Naming conventions](Loc-I-URI-conventions)
* [Fields to include for Loc-I feature instance](#fields-to-include-for-loc-i-feature-instances)
* [Topology rules and standardisation](#topology-rules-and-standardisation)

## Fields to include for Loc-I Feature instances

* geosparql:hasGeometry (even if it is just a point)
  * geosparql:defaultGeometry (probably a point or a bbox)
* rdfs:label
* rdfs:comment (optional)
* LocI Feature type (use rdf:type to indicate class from the relevant ontology, or dct:type otherwise)


## Topology rules and standardisation

TBC
