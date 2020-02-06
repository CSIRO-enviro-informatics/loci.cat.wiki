# Rules for Loc-I datasets

This page describes rules for datasets to be Loc-I conformant. 
Conforming to these rules will enable datasets to be integrated in the Loc-I index.

Essential content model for a Loc-I spatial dataset
- geometry (expressed as a point, line, line, polygon, set of pixels or DGGS cells, etc)
- identity (expressed as a URI)
- classification (the type of the feature from the context in which it was defined, e.g. MeshBlock, Address, Catchment) 
- properties/attributes required to support queries related to spatial linking

Loc-I datasets focus on spatial indexing and linking. 
No application-oriented properties or attributes should be associated with a Loc-I feature. 
Application-datasets can refer to Loc-I features to support their spatial indexing. 


Contents
* [Fields to include for Loc-I feature instance](#required-fields-for-loc-i-feature-instances)
* [Topology rules and standardisation](#topology-rules-and-standardisation)
See also
* [URI Naming conventions](Loc-I-URI-conventions)

## Required fields for Loc-I Feature instances
### Mandatory properties

* `rdf:type` whose value should be a sub-class of `geo:Feature`
* `geo:hasGeometry` whose value is a `geo:Geometry` - but it is recommended that a specific geometry type from SF, such as `sf:Point`, `sf:LineString`, `sf:MultiSurface` etc be used to help client applications 

### Optional but recommended properties

* `rdfs:label` 
* `geo:defaultGeometry` for portrayal
* `dct:identifier` for the localName, which will typically be the last piece of the URI
* `geo:sfWithin` `geo:sfContains` `geo:sfOverlaps` for spatial relationships to other features in the same dataset
* `geox:hasArea` to support re-apportionment operations

See [Simplifying the initial ontologies](Simplifying-the-initial-ontologies) for a discussion on migrating the prototype ontologies to conform to the general rules. 

## Topology rules and standardisation

TBC
