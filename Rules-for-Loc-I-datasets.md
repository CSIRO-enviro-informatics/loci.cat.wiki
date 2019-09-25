# Rules for Loc-I datasets

This page describes rules for datasets to be Loc-I conformant. Conforming to these rules will enable datasets to be integrated in the Loc-I index.

# URI Naming conventions
## Conformance to AGLDWG guidelines

Loc-I names in the linked.data.gov.au domain should follow the [AGLDWG URI Guideline](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md). 

### Definitions
The [pattern for the URI for a definition](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md#Definitional) (class, concept, controlled-vocabulary or vocabulary item) is: 
```
http://linked.data.gov.au/def/{scope}(/#){defID}
```

### Datasets
The [pattern for the URI for a dataset](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md#61-dataset-pid-uri-pattern) is:
```
http://linked.data.gov.au/dataset/{datasetID}
```
and for individual items in a dataset:
```
http://linked.data.gov.au/dataset/{datasetID}[/{class}](/#){resourceID}
```
Note that the `{class}` element is optional, and either `/` or `#` separates the `{resourceID}`.  

Including the `{class}` in the URI means that the classification must be known when the identifier is assigned. 
Since (a) some resources have multiple types, and (b) a resource denoted by a URI may be re-classified after assignment of its identifier, the appearance of `{class}` in the identifier means that some workflows are disabled. 

## ASGS 
### Definitions
Classes and properties for ASGS are defined in the [ASGS Ontology](http://www.linked.data.gov.au/def/asgs). 
The base uri for this ontology is `http://www.linked.data.gov.au/def/asgs#`. 

The token for `{scope}` is `asgs`. 
The separator to the `{defID}` is `#`. 
The value for `{defID}` is the class- or property-name. 

### Data
ASGS is redefined following each Australian census, so the ASGS dataset is intrinsically timestamped. 

The token for `{datasetID}` for the 2016 ASGS is `asgs2016`. 
The token for `{class}` is the class-name from the [ASGS Ontology](http://www.linked.data.gov.au/def/asgs/), converted to all lower-case. 
The separator to the `{resourceID}` is `/`. 
The token for `{resourceID}` is the original identifier from the ASGS for each individual (feature).   

In addition, within the Loc-I cache all individuals from a class are allocated to a collection or register for that class. 
The register is denoted `http://linked.data.gov.au/dataset/asgs2016/{class-name}`. 

### ASGS Summary and examples

| Class | Register | Example individual |
| --- | --- | --- |
|  http://linked.data.gov.au/def/asgs#MeshBlock | http://linked.data.gov.au/dataset/asgs2016/meshblock |  http://linked.data.gov.au/dataset/asgs2016/meshblock/50259230000 |
| http://linked.data.gov.au/def/asgs#StatisticalAreaLevel1 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/50102100504 | 
| http://linked.data.gov.au/def/asgs#StatisticalAreaLevel2 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel2 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel2/308031218 |
| http://linked.data.gov.au/def/asgs#StatisticalAreaLevel3 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel3 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel3/80106 |
| http://linked.data.gov.au/def/asgs#StatisticalAreaLevel4 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel4 | http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel4/207 |
| http://linked.data.gov.au/def/asgs#StateOrTerritory | http://linked.data.gov.au/dataset/asgs2016/stateorterritory | http://linked.data.gov.au/dataset/asgs2016/stateorterritory/2 |
| http://linked.data.gov.au/def/asgs#Country | http://linked.data.gov.au/dataset/asgs2016/country | http://linked.data.gov.au/dataset/asgs2016/country/61 |

But in practice the last line is 

| Class | Register | Instance |
| --- | --- | --- |
| http://linked.data.gov.au/def/asgs#Country | http://linked.data.gov.au/dataset/asgs2016/australia | http://linked.data.gov.au/dataset/asgs2016/australia/036 |
TBC

## URIs for G-NAF data

## URIs for Geofabric data

## URIs in linksets



# Topology rules and standardisation

TBC




