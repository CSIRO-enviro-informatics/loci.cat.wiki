# Rules for Loc-I datasets

This page describes rules for datasets to be Loc-I conformant. Conforming to these rules will enable datasets to be integrated in the Loc-I index.

Contents
* [URI Naming conventions](#uri-naming-conventions)
  * [ASGS Data](#asgs-data)
  * [G-NAF Data](#g-naf-data)
  * [Hydrologic Geofabric Data](#hydrologic-geofabric-data)
* [Fields to include for Loc-I feature instance](#fields-to-include-for-loc-i-feature-instances)
* [Topology rules and standardisation](#topology-rules-and-standardisation)

# URI Naming conventions

## Conformance to AGLDWG guidelines

Loc-I names in the linked.data.gov.au domain must follow the [AGLDWG URI Guideline](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md).

### Definitions

The [URI pattern for a _definition_](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md#Definitional) (i.e. a class, concept, controlled-vocabulary or vocabulary item) is:
```
http://linked.data.gov.au/def/{scope}(/#){defID}
```

### Datasets

The URI pattern for a [dataset as a whole](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md#61-dataset-pid-uri-pattern) is:
```
http://linked.data.gov.au/dataset/{datasetID}
```
Individual [items in a dataset](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md#61-dataset-pid-uri-pattern) (such as geographic features or entities) are denoted by a URI which is an extension of the dataset      URI, following the pattern:
```
http://linked.data.gov.au/dataset/{datasetID}[/{class}](/#){individualID}
```
Note that the `/{class}` path element is optional.

Note that either `/` or `#` separates the base URI from the `{individualID}`.

_If `{class}` is included within the URI then the classification of the item must be known when the identifier is assigned.
Some individuals are members of more than one class, so the appearance of a single `{class}` in the identifier means that the identifier might be ambiguous.
An individual may be re-classified after assignment of its identifier, so this may impact URI assignment for some lifecycle transitions._

## ASGS data

### Definitions

Classes and properties for ASGS are defined in the [ASGS Ontology](http://www.linked.data.gov.au/def/asgs). 
The base uri for this ontology is `http://www.linked.data.gov.au/def/asgs#`. 

The token for `{scope}` is `asgs`. 

The separator to the `{defID}` is `#`. 

The value for `{defID}` is the class- or property-name. 

### Data

ASGS is redefined following each Australian census, so the ASGS dataset is intrinsically timestamped. 
Therefore the relevant census **year**  is included in the dataset identifier. 
The period of validity of each ASGS release is 

The token for `{datasetID}` for the 2016 ASGS is `asgs2016`. 

The token for `{class}` is the class-name from the [ASGS Ontology](http://www.linked.data.gov.au/def/asgs/), converted to **all lower-case**. 

The separator to the `{individualID}` is `/`. 

The token for `{individualID}` is the original identifier from the ASGS for each individual (feature).   

In addition, within the Loc-I cache all individuals from a class are allocated to a collection or register for that class. 
The ASGS registers are denoted `http://linked.data.gov.au/dataset/asgs2016/{class-name}`. 
The membership predicate is `reg:register`. 

### ASGS Summary and examples

 Example individual | Class | Register 
 --- | --- | --- 
 http://linked.data.gov.au/dataset/asgs2016/meshblock/50259230000 |  http://linked.data.gov.au/def/asgs#MeshBlock | http://linked.data.gov.au/dataset/asgs2016/meshblock 
 http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/50102100504 | http://linked.data.gov.au/def/asgs#StatisticalAreaLevel1 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1  
 http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel2/308031218 | http://linked.data.gov.au/def/asgs#StatisticalAreaLevel2 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel2 
 http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel3/80106 | http://linked.data.gov.au/def/asgs#StatisticalAreaLevel3 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel3 
 http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel4/207 | http://linked.data.gov.au/def/asgs#StatisticalAreaLevel4 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel4 
 http://linked.data.gov.au/dataset/asgs2016/stateorterritory/2 | http://linked.data.gov.au/def/asgs#StateOrTerritory | http://linked.data.gov.au/dataset/asgs2016/stateorterritory 
 http://linked.data.gov.au/dataset/asgs2016/australia/036 | http://linked.data.gov.au/def/asgs#Country | http://linked.data.gov.au/dataset/asgs2016/australia  

Note: in the last line, for the SAL6 'Australia' the _individual_ and _register_ URIs use /australia/ rather than the _class name_ i.e. /country/ . This follows a pattern inherited from the ASGS reference. 

## G-NAF data

### Definitions

Classes and properties for G-NAF are defined in the [G-NAF Ontology](http://www.linked.data.gov.au/def/gnaf). 
The base uri for this ontology is `http://www.linked.data.gov.au/def/gnaf#`. 

The token for `{scope}` is `gnaf`. 

The separator to the `{defID}` is `#`. 

The value for `{defID}` is the class- or property-name. 

### Data

G-NAF is continuously updated, but identifiers within Open-G-NAF are maintained across updates, or retired and not re-used.  

The token for `{datasetID}` is `gnaf`. 

The token for `{class}` is the class-name from the [G-NAF Ontology](http://www.linked.data.gov.au/def/gnaf/), converted to **lowerCamelCase**. 

The separator to the `{individualID}` is `/`. 

The token for `{individualID}` is the original identifier from Open-G-NAF for each individual (feature).   

In addition, within the Loc-I cache all individuals from a class are allocated to a collection or register for that class. 
The G-NAF registers are denoted `http://linked.data.gov.au/dataset/gnaf/{class-name}`. 
The membership predicate is `reg:register`. 

### G-NAF Summary and examples

 Example individual | Class | Register |
 --- | --- | --- |
 http://linked.data.gov.au/dataset/gnaf/address/GAACT714845933 | http://linked.data.gov.au/def/gnaf#Address| http://linked.data.gov.au/dataset/gnaf/address 
 http://linked.data.gov.au/dataset/gnaf/streetLocality/NSW2856338 | http://linked.data.gov.au/def/gnaf#StreetLocality | http://linked.data.gov.au/dataset/gnaf/streetLocality 
 http://linked.data.gov.au/dataset/gnaf/locality/198023 | http://linked.data.gov.au/def/asgs#Locality| http://linked.data.gov.au/dataset/gnaf/locality 

## Hydrologic Geofabric data

### Definitions

Classes and properties for Hydrologic Geofabric are defined in the [Geofabric Ontology](http://www.linked.data.gov.au/def/geofabric). 
The base uri for this ontology is `http://www.linked.data.gov.au/def/geofabric#`. 

The token for `{scope}` is `geofabric`. 

The separator to the `{defID}` is `#`. 

The value for `{defID}` is the class- or property-name. 

### Data

GeoFabric is updated at irregular intervals, but identifiers within Geofabric are maintained across updates, or retired and not re-used.  

The token for `{datasetID}` is `geofabric`. 

The token for `{class}` is the class-name from the [Geofabric Ontology](http://www.linked.data.gov.au/def/geofabric/), converted to **all lower case**. 

The separator to the `{individualID}` is `/`. 

The token for `{individualID}` is the original identifier from the Geofabric data for each individual (feature).   

In addition, within the Loc-I cache all individuals from a class are allocated to a collection or register for that class. 
The Geofabric registers are denoted `http://linked.data.gov.au/dataset/geofabric/{class-name}`. 
The membership predicate is `reg:register`. 

### Geofabric Summary and examples

 Example individual | Class | Register |
 --- | --- | --- |
  http://linked.data.gov.au/dataset/geofabric/contractedcatchment/9550009 | http://linked.data.gov.au/def/geofabric#ContractedCatchment | http://linked.data.gov.au/dataset/geofabric/contractedcatchment 
 http://linked.data.gov.au/dataset/geofabric/drainagedivision/9400214 | http://linked.data.gov.au/def/geofabric#DrainageDivision | http://linked.data.gov.au/dataset/geofabric/drainagedivision 
 http://linked.data.gov.au/dataset/geofabric/riverregion/9400228 | http://linked.data.gov.au/def/geofabric#RiverRegion | http://linked.data.gov.au/dataset/geofabric/riverregion |

## Linksets

What's required for Linksets.

### Definitions

Classes and properties for Loc-I linksets are defined in the [Loc-I Ontology](http://www.linked.data.gov.au/def/loci). 
The base uri for this ontology is `http://www.linked.data.gov.au/def/loci#`. The token for `{scope}` is `loci`. 

The separator to the `{defID}` is `#`. 

The value for `{defID}` is the class- or property-name. 

### Data 

A `loci:Linkset` is composed of a set of `loci:DatasetLinkingStatement` individuals. 
Each `loci:DatasetLinkingStatement` describes a relationship between a two features from different datasets. 
All of the statements relating a particular pair of datasets are members of single linkset. 
The membership predicate is `dct:isPartOf`. 

TBC

### Linkset summary and example

TBC

# Fields to include for Loc-I Feature instances

* geosparql:hasGeometry (even if it is just a point)
  * geosparql:defaultGeometry (probably a point or a bbox)
* rdfs:label
* rdfs:comment (optional)
* LocI Feature type (use rdf:type to indicate class from the relevant ontology, or dct:type otherwise)


# Topology rules and standardisation

TBC
