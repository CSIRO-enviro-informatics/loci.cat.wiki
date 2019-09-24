# Rules for Loc-I datasets

This page describes rules for datasets to be Loc-I conformant. Conforming to these rules will enable datasets to be integrated in the Loc-I index.

# URI Naming conventions
## Conformance to AGLDWG guidelines

Loc-I names in the linked.data.gov.au domain should follow the [AGLDWG URI Guideline](https://github.com/AGLDWG/guidelines/blob/master/PID-URI-Guidelines-v2.0.md#61-dataset-pid-uri-pattern). 
The pattern for a dataset is:
```
http://linked.data.gov.au/dataset/{datasetID}
```
and for individual items in a dataset:
```
http://linked.data.gov.au/dataset/{datasetID}[/{class-path}](/#){resourceID}
```
Note that the 'class-path' element is optional, but if present is generally used for the resource _type_.  

Some resources have multiple types (at the very least they are also members of the superclass). And it is not impossible that the resource denoted by a URI could be re-classified. By embedding the type in the URI some workflows may be disabled, though it might be argued that re-classification necessarily implies a change of identity. 

## URIs for ASGS data

Ideal pattern: 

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




