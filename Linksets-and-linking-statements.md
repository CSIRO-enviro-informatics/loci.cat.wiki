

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

```
INSERT { ?l a loci:LinkingStatement , rdf:Statement . }
WHERE { ?l rdf:subject ?s . }

INSERT { ?l loci:isMemberOf ?ls . }
WHERE { ?l dcterms:isPartOf ?ls . }

DELETE { ?l dcterms:isPartOf ?ls . }
WHERE { ?l dcterms:isPartOf ?ls . }
```
