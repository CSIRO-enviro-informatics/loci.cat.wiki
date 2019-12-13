# Rules for Loc-I datasets

This page describes rules for datasets to be Loc-I conformant. 
Conforming to these rules will enable datasets to be integrated in the Loc-I index.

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

## Examples
### ASGS
#### Original ontology
```
<http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000>
  rdf:type asgs:MeshBlock ;
  rdf:type geo:Feature ;
  asgs:category "Primary Production" ;
  asgs:mbCode2016 "20663970000" ;
  geox:hasAreaM2 [
      data:value 58387600.000000007450580596923828125 ;
      ns21:crs <http://www.opengis.net/def/crs/EPSG/0/3577> ;
    ] ;
  geox:hasAreaM2 [
      data:value 95157257.606680378 ;
      ns21:crs <http://www.opengis.net/def/crs/EPSG/0/3857> ;
    ] ;
  reg:register <http://linked.data.gov.au/dataset/asgs2016/meshblock/> ;
  geo:hasGeometry [
      rdf:type geo:Geometry ;
      geo:asGML """<gml:MultiSurface ..."""^^geo:gmlLiteral ;
    ] ;
.

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801>
  rdf:type asgs:StatisticalAreaLevel1 ;
  rdf:type geo:Feature ;
  asgs:isStatisticalAreaLevel1Of <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> ;
  asgs:sa1Maincode2016 "20503108801" ;
  asgs:statisticalArea1Sa111DigitCode "20503108801" ;
.
```

#### Initial simplification
1. `asgs:category` changed to a `owl:ObjectProperty` whose object is a URI denoting a concept
2. `asgs:mbCode2016` replaced by generic `asgs:code` with a string datatype
3. `asgs:isStatisticalAreaLevel1Of` replaced by a `asgs:contains` and matching `asgs:within` 
4. type of geometry is explicit
```

<http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000>
  rdf:type asgs:MeshBlock ;
  rdf:type geo:Feature ;
  asgs:category mbcat:primary-production ;
  asgs:code "20663970000"^^asgs-id:mbCode2016 ;
  asgs:within <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801> ;
  geox:hasAreaM2 [
      data:value 58387600.000000007450580596923828125 ;
      ns21:crs <http://www.opengis.net/def/crs/EPSG/0/3577> ;
    ] ;
  geox:hasAreaM2 [
      data:value 95157257.606680378 ;
      ns21:crs <http://www.opengis.net/def/crs/EPSG/0/3857> ;
    ] ;
  geo:hasGeometry [
      rdf:type sf:MultiSurface ;
      geo:asGML """<gml:MultiSurface ..."""^^geo:gmlLiteral ;
    ] ;
.

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801>
  rdf:type asgs:StatisticalAreaLevel1 ;
  rdf:type geo:Feature ;
  asgs:code "20503108801"^^asgs-id:sa1Maincode2016 ;
  asgs:code "20503108801"^^asgs-id:statisticalArea1Sa111DigitCode ;
  asgs:contains <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> ;
.
```

#### replace ASGS properties with generic ones
1. `asgs:category` &rarr; `dcterms:type`
2. `asgs:code` &rarr; `dcterms:identifier`
3. `asgs:contains` and `asgs:within` &rarr; `geo:sfContains` and `geo:sfWithin`

```
<http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000>
  rdf:type asgs:MeshBlock ;
  rdf:type geo:Feature ;
  geox:hasAreaM2 [
      data:value 58387600.000000007450580596923828125 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/3577> ;
    ] ;
  geox:hasAreaM2 [
      data:value 95157257.606680378 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/3857> ;
    ] ;
  dcterms:identifier "20663970000"^^asgs-id:mbCode2016 ;
  dcterms:type mbcat:primary-production ;
  geo:hasGeometry [
      rdf:type sf:MultiSurface ;
      geo:asGML """<gml:MultiSurface ..."""^^geo:gmlLiteral ;
    ] ;
  geo:sfWithin <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801> ;
.

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801>
  rdf:type asgs:StatisticalAreaLevel1 ;
  rdf:type geo:Feature ;
  dcterms:identifier "20503108801"^^asgs-id:sa1Maincode2016 ;
  dcterms:identifier "20503108801"^^asgs-id:statisticalArea1Sa111DigitCode ;
  geo:sfContains <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> ;
.
```
#### Externalize the geometry
4. geometry blank-node &rarr; URI 
```
<http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000>
  rdf:type asgs:MeshBlock ;
  rdf:type geo:Feature ;
  geox:hasAreaM2 [
      data:value 58387600.000000007450580596923828125 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/3577> ;
    ] ;
  geox:hasAreaM2 [
      data:value 95157257.606680378 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/3857> ;
    ] ;
  dcterms:identifier "20663970000"^^asgs-id:mbCode2016 ;
  dcterms:type mbcat:primary-production ;
  geo:hasGeometry <http://linked.data.gov.au/dataset/asgs2016-geometry/20663970000> ;
  geo:sfWithin <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801> ;
.

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801>
  rdf:type asgs:StatisticalAreaLevel1 ;
  rdf:type geo:Feature ;
  dcterms:identifier "20503108801"^^asgs-id:sa1Maincode2016 ;
  dcterms:identifier "20503108801"^^asgs-id:statisticalArea1Sa111DigitCode ;
  geo:hasGeometry <http://linked.data.gov.au/dataset/asgs2016-geometry/20503108801> ;
  geo:sfContains <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> ;
.
```

## Topology rules and standardisation

TBC
