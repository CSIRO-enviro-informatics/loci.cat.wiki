The recently released [OGC API - Features - Part 1: Core](http://www.opengis.net/doc/IS/ogcapi-features-1/1.0) specifies a set of URI patterns for accessing features.

## Terminology
feature = individual item

collection = dataset

## URI patterns
 Item | relative URI | returns
 --- | --- | --- 
[Overall service](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_api_landing_page) | `/` | Landing page 
[API description](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_api_definition_2) | `/api` | API details 
[Conformance](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_declaration_of_conformance_classes) | `/conformance` | Explanation of service profile
[Collections](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_collections_) | `/collections` | List of available collections
[Specific collection](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_collection_) | `/collections/{collectionId}` | 
[Features](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_items_) | `/collections/{collectionId}/items` | 
[Specific feature](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_feature_) | `/collections/{collectionId}/items/{featureId}` |
