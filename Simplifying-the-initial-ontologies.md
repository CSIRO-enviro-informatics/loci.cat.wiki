The ontologies for the initial Loc-I datasets were developed by different teams spread over an extended period. 
As a consequence they follow a variety of design patterns and are highly uneven in their level of detail and the way in which they re-use standard elements from existing RDF vocabularies. Some ontology designers are comfortable borrowing a lot from existing RDF vocabularies, while others prefer to define most things fresh and then map to other RDF vocabularies later, or never. This is partly just a personal preference, but also reflects the level of trust for RDF vocabularies not under local control. 

This is particularly significant in the context of developing [rules for Loc-I dataset](Rules-for-Loc-I-datasets) where we want to include many datasets from multiple sources. Given the diversity of data sources, the use of common ontology elements make it easier to implement common query patterns. For this reason we recommend use of elements from a core set of existing RDF vocabularies _as much as possible_ including:

- [RDF](http://www.w3.org/1999/02/22-rdf-syntax-ns) and [RDFS](http://www.w3.org/2000/01/rdf-schema)
- [Dublin Core terms](http://purl.org/dc/terms/)
- [OWL2](http://www.w3.org/2002/07/owl)
- [GeoSPARQL](http://www.opengis.net/ont/geosparql) and [Simple Features](http://www.opengis.net/ont/sf)
- [AGLDWG Datatypes](http://linked.data.gov.au/def/datatype/) 

and then
- [loc-i ontology](http://linked.data.gov.au/def/loci)
- [GeoSPARQL extensions](http://linked.data.gov.au/def/geox#)

It is proposed to revise the original ontologies to use elements from these vocabularies in preference to elements in local/new namespaces wherever possible, and in particular so that all Loc-I datasets can follow a common core model as described in https://github.com/CSIRO-enviro-informatics/loci.cat/wiki/Rules-for-Loc-I-datasets . We have started this process by refactoring the [ASGS Ontology](https://github.com/AGLDWG/asgs-ont) and making more minor adjustments to the [G-NAF Ontology](https://github.com/AGLDWG/gnaf-ont) and [Geofabric Ontology](http://linked.data.gov.au/def/geofabric#) or usage patterns. 

Conversion of the original data from the cache to the preferred pattern is illustrated by the examples below: 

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
5. `reg:register` &rarr; `loci:isMemberOf` and inverse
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
  loci:isMemberOf <http://linked.data.gov.au/dataset/asgs2016/meshblock/> ;
  geo:hasGeometry [
      rdf:type sf:MultiSurface ;
      geo:asGML """<gml:MultiSurface ..."""^^geo:gmlLiteral ;
    ] ;
.

<http://linked.data.gov.au/dataset/asgs2016/meshblock/> rdfs:member <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> .

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801>
  rdf:type asgs:StatisticalAreaLevel1 ;
  rdf:type geo:Feature ;
  asgs:code "20503108801"^^asgs-id:sa1Maincode2016 ;
  asgs:code "20503108801"^^asgs-id:statisticalArea1Sa111DigitCode ;
  asgs:contains <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> ;
  loci:isMemberOf <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/> ;
.

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/> rdfs:member <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801> .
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
  loci:isMemberOf <http://linked.data.gov.au/dataset/asgs2016/meshblock/> ;
  geo:hasGeometry [
      rdf:type sf:MultiSurface ;
      geo:asGML """<gml:MultiSurface ..."""^^geo:gmlLiteral ;
    ] ;
  geo:sfWithin <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801> ;
.

<http://linked.data.gov.au/dataset/asgs2016/meshblock/> rdfs:member <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> .

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801>
  rdf:type asgs:StatisticalAreaLevel1 ;
  rdf:type geo:Feature ;
  dcterms:identifier "20503108801"^^asgs-id:sa1Maincode2016 ;
  dcterms:identifier "20503108801"^^asgs-id:statisticalArea1Sa111DigitCode ;
  geo:sfContains <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> ;
  loci:isMemberOf <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/> ;
.

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/> rdfs:member <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801> .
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
  loci:isMemberOf <http://linked.data.gov.au/dataset/asgs2016/meshblock/> ;
  geo:hasGeometry <http://linked.data.gov.au/dataset/loci-geometry/asgs2016/20663970000> ;
  geo:sfWithin <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801> ;
.

<http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/20503108801>
  rdf:type asgs:StatisticalAreaLevel1 ;
  rdf:type geo:Feature ;
  dcterms:identifier "20503108801"^^asgs-id:sa1Maincode2016 ;
  dcterms:identifier "20503108801"^^asgs-id:statisticalArea1Sa111DigitCode ;
  geo:hasGeometry <http://linked.data.gov.au/dataset/loci-geometry/asgs2016/20503108801> ;
  geo:sfContains <http://linked.data.gov.au/dataset/asgs2016/meshblock/20663970000> ;
  loci:isMemberOf <http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel1/> ;
.
```

### G-NAF
#### Original from test dataset
```
<http://linked.data.gov.au/dataset/gnaf-2016-05/address/GAVIC411436309>
  rdf:type gnaf:Address ;
  gnaf:gnafType <http://gnafld.net/def/gnaf/code/AddressTypes#Rural> ;
  gnaf:hasAddressPrimary <http://linked.data.gov.au/dataset/gnaf-2016-05/address/GAVIC425683387> ;
  gnaf:hasAddressSite <http://linked.data.gov.au/dataset/gnaf-2016-05/addressSite/411591483> ;
  gnaf:hasDateCreated "2015-07-27"^^xsd:date ;
  gnaf:hasDateLastModified "2016-04-28"^^xsd:date ;
  gnaf:hasGnafConfidence <http://gnafld.net/def/gnaf/GnafConfidence_1> ;
  gnaf:hasLocality <http://linked.data.gov.au/dataset/gnaf-2016-05/locality/VIC943> ;
  gnaf:hasNumber [
      rdf:type gnaf:Number ;
      gnaf:gnafType <http://linked.data.gov.au/def/gnaf/code/NumberTypes#FirstStreet> ;
      prov:value 1 ;
    ] ;
  gnaf:hasPostcode 3921 ;
  gnaf:hasState <http://www.geonames.org/2145234> ;
  gnaf:hasStreetLocality <http://linked.data.gov.au/dataset/gnaf-2016-05/streetLocality/VIC2021622> ;
  geo:hasGeometry [
      rdf:type gnaf:Geocode ;
      gnaf:gnafType <http://gnafld.net/def/gnaf/code/GeocodeTypes#PropertyAccessPointSetback> ;
      geo:asWKT "<http://www.opengis.net/def/crs/EPSG/0/4283> POINT(145.35714361 -38.34785008)"^^geo:wktLiteral ;
      rdfs:label "Property Access Point Setback" ;
    ] ;
  rdfs:comment "1 Mcleod Road, French Island, VIC 3921" ;
  rdfs:label "Address GAVIC411436309 of Rural type" ;
.
```
#### Minor simplifications: 
1. `gnaf:gnafType` &rarr; `dcterms:type`
2. `gnaf:hasDateCreated` &rarr; `dcterms:created` and `gnaf:hasDateLastModified` &rarr; `dcterms:modified`
3. add `dcterms:identifier` for the G-NAF identifier
4. `gnaf:Geocode` &rarr; `sf:Point`
5. Add collection-membership triples
```
<http://linked.data.gov.au/dataset/gnaf-2016-05/address/GAVIC411436309>
  rdf:type gnaf:Address ;
  gnaf:hasAddressPrimary <http://linked.data.gov.au/dataset/gnaf-2016-05/address/GAVIC425683387> ;
  gnaf:hasAddressSite <http://linked.data.gov.au/dataset/gnaf-2016-05/addressSite/411591483> ;
  gnaf:hasGnafConfidence <http://gnafld.net/def/gnaf/GnafConfidence_1> ;
  gnaf:hasLocality <http://linked.data.gov.au/dataset/gnaf-2016-05/locality/VIC943> ;
  gnaf:hasNumber [
      rdf:type gnaf:Number ;
      gnaf:gnafType <http://linked.data.gov.au/def/gnaf/code/NumberTypes#FirstStreet> ;
      prov:value 1 ;
    ] ;
  gnaf:hasPostcode 3921 ;
  gnaf:hasState <http://www.geonames.org/2145234> ;
  gnaf:hasStreetLocality <http://linked.data.gov.au/dataset/gnaf-2016-05/streetLocality/VIC2021622> ;
  dcterms:created "2015-07-27"^^xsd:date ;
  dcterms:identifier "GAVIC411436309" ;
  dcterms:modified "2016-04-28"^^xsd:date ;
  dcterms:type <http://gnafld.net/def/gnaf/code/AddressTypes#Rural> ;
  geo:hasGeometry [
      rdf:type sf:Point ;
      gnaf:gnafType <http://gnafld.net/def/gnaf/code/GeocodeTypes#PropertyAccessPointSetback> ;
      geo:asWKT "<http://www.opengis.net/def/crs/EPSG/0/4283> POINT(145.35714361 -38.34785008)"^^geo:wktLiteral ;
      rdfs:label "Property Access Point Setback" ;
    ] ;
  loci:isMemberOf <http://linked.data.gov.au/dataset/gnaf-2016-05/address/> ;
  rdfs:comment "1 Mcleod Road, French Island, VIC 3921" ;
  rdfs:label "Address GAVIC411436309 of Rural type" ;
.
```
#### Externalize the geometry
6. geometry blank-node &rarr; URI 
```
<http://linked.data.gov.au/dataset/gnaf-2016-05/address/GAVIC411436309>
  rdf:type gnaf:Address ;
  gnaf:hasAddressPrimary <http://linked.data.gov.au/dataset/gnaf-2016-05/address/GAVIC425683387> ;
  gnaf:hasAddressSite <http://linked.data.gov.au/dataset/gnaf-2016-05/addressSite/411591483> ;
  gnaf:hasGnafConfidence <http://gnafld.net/def/gnaf/GnafConfidence_1> ;
  gnaf:hasLocality <http://linked.data.gov.au/dataset/gnaf-2016-05/locality/VIC943> ;
  gnaf:hasNumber [
      rdf:type gnaf:Number ;
      gnaf:gnafType <http://linked.data.gov.au/def/gnaf/code/NumberTypes#FirstStreet> ;
      prov:value 1 ;
    ] ;
  gnaf:hasPostcode 3921 ;
  gnaf:hasState <http://www.geonames.org/2145234> ;
  gnaf:hasStreetLocality <http://linked.data.gov.au/dataset/gnaf-2016-05/streetLocality/VIC2021622> ;
  dcterms:created "2015-07-27"^^xsd:date ;
  dcterms:identifier "GAVIC411436309" ;
  dcterms:modified "2016-04-28"^^xsd:date ;
  dcterms:type <http://gnafld.net/def/gnaf/code/AddressTypes#Rural> ;
  geo:hasGeometry <http://linked.data.gov.au/dataset/loci-geometry/gnaf/GAVIC411436309> ;
  loci:isMemberOf <http://linked.data.gov.au/dataset/gnaf-2016-05/address/> ;
  rdfs:comment "1 Mcleod Road, French Island, VIC 3921" ;
  rdfs:label "Address GAVIC411436309 of Rural type" ;
.
```
### Geofabric
#### Original format from test data
```
<http://linked.data.gov.au/dataset/geofabric/contractedcatchment/12101547>
  rdf:type geof:ContractedCatchment ;
  geof:perimeterLength [
      qudt:numericValue "0.839999999999691"^^xsd:float ;
      qudt:unit <http://qudt.org/vocab/unit/DEG> ;
    ] ;
  geof:shapeArea [
      qudt:numericValue "0.0179125000000005"^^xsd:float ;
      qudt:unit <http://qudt.org/vocab/unit/DEG2> ;
    ] ;
  geox:hasAreaM2 [
      data:value 173807875.618321 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/3577> ;
    ] ;
  geox:hasAreaM2 [
      data:value 173889207.14082238 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/4938> ;
    ] ;
  reg:register <http://linked.data.gov.au/dataset/geofabric/contractedcatchment/> ;
  dc:source "Bureau of Meteorology" ;
  geo:sfWithin <http://linked.data.gov.au/dataset/geofabric/drainagedivision/9400210> ;
  geo:sfWithin <http://linked.data.gov.au/dataset/geofabric/riverregion/9400345> ;
.
```
#### Minor regularization
1. `reg:register` &rarr; `loci:isMemberOf` and inverse 
2. add explicit `geo:hasGeometry` link to geometry service
```
<http://linked.data.gov.au/dataset/geofabric/contractedcatchment/12101547>
  rdf:type geof:ContractedCatchment ;
  geof:perimeterLength [
      qudt:numericValue "0.839999999999691"^^xsd:float ;
      qudt:unit <http://qudt.org/vocab/unit/DEG> ;
    ] ;
  geof:shapeArea [
      qudt:numericValue "0.0179125000000005"^^xsd:float ;
      qudt:unit <http://qudt.org/vocab/unit/DEG2> ;
    ] ;
  geox:hasAreaM2 [
      data:value 173807875.618321 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/3577> ;
    ] ;
  geox:hasAreaM2 [
      data:value 173889207.14082238 ;
      qb4st:crs <http://www.opengis.net/def/crs/EPSG/0/4938> ;
    ] ;
  loci:isMemberOf <http://linked.data.gov.au/dataset/geofabric/contractedcatchment/> ;
  dc:source "Bureau of Meteorology" ;
  geo:hasGeometry <http://linked.data.gov.au/dataset/loci-geometry/geofabric-contractedcatchment/12101547> ;
  geo:sfWithin <http://linked.data.gov.au/dataset/geofabric/drainagedivision/9400210> ;
  geo:sfWithin <http://linked.data.gov.au/dataset/geofabric/riverregion/9400345> ;
.

<http://linked.data.gov.au/dataset/geofabric/contractedcatchment/> rdfs:member <http://linked.data.gov.au/dataset/geofabric/contractedcatchment/12101547> .

```