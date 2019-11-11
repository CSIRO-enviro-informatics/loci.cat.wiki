The recently released [OGC API - Features - Part 1: Core](http://www.opengis.net/doc/IS/ogcapi-features-1/1.0) specifies a set of URI patterns for accessing features.

## Terminology
* feature = individual item
* collection = dataset

## Schemas
Response structure is defined in a [set of YAML patterns](http://schemas.opengis.net/ogcapi/features/part1/1.0/openapi/schemas/)

## URI patterns
 Item | relative URI | response
 --- | --- | --- 
[Overall service](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_api_landing_page) | `/` | Landing page 
[API description](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_api_definition_2) | `/api` | API details 
[Conformance](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_declaration_of_conformance_classes) | `/conformance` | List of conformance classes implemented by this service
[Collections](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_collections_) | `/collections` | List of collections available from this service
[Specific collection](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_collection_) | `/collections/{collectionId}` | Description of a collection (but not including the members)
[Features](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_items_) | `/collections/{collectionId}/items` | List of members of a collection
[Specific feature](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_feature_) | `/collections/{collectionId}/items/{featureId}` | Description of a feature

Note that the response must be provided in HTML and JSON, other formats optional. 

[Canada Met Service](https://geo.weather.gc.ca/geomet/features/) provides a good example. 