# Geoconcerns metadata 

Property | Predicate (::RDF::Vocab) | Constraint | Label (Public UI) | Label (Edit UI) | Applies to | Source
 ----- | ----- | ----- | ----- | ----- | ----- | ----- 
:title | DC.title | Required | [none] | Title | Layer | curation_concerns/required_metadata.rb
:date_uploaded | DC.dateSubmitted | Required |  |  | Layer | curation_concerns/required_metadata.rb
:date_modified | DC.modified | Required |  |  | Layer | curation_concerns/required_metadata.rb
:coverage * | DC11.coverage | Required | Coverage | [none] | Layer | geo_concerns/basic_geo_metadata_required.rb
:provenance | DC.provenance | Required | Provenance |  | Layer | geo_concerns/basic_geo_metadata_required.rb
:contributor | DC11.contributor | Optional | Contributors | Contributor | Layer | curation_concerns/basic_metadata.rb
:creator | DC11.creator | Optional | Creator | Creator | Layer | curation_concerns/basic_metadata.rb
:date_created | DC.created | Optional |  |  | Layer | curation_concerns/basic_metadata.rb
:description | DC11.description | Optional | Description | Description | Layer | curation_concerns/basic_metadata.rb
:identifier | DC.identifier | Optional |  |  | Layer | curation_concerns/basic_metadata.rb
:language | DC11.language | Optional | Language | Language | Layer | curation_concerns/basic_metadata.rb
:part_of | DC.isPartOf | Optional |  |  | Layer | curation_concerns/basic_metadata.rb
:publisher | DC11.publisher | Optional | Publisher | Publisher | Layer | curation_concerns/basic_metadata.rb
:resource_type | DC.type | Optional | Type of Work |  | Layer | curation_concerns/basic_metadata.rb
:rights | DC.rights | Optional | Rights | Rights | Layer | curation_concerns/basic_metadata.rb
:source | DC.source | Optional |  | Source | Layer | curation_concerns/basic_metadata.rb
:subject | DC11.subject | Optional | Subject | Subject | Layer | curation_concerns/basic_metadata.rb
:tag ** | DC11.relation | Optional |  |  | Layer | curation_concerns/basic_metadata.rb
:spatial | DC.spatial | Optional | Place Names | Spatial | Layer | geo_concerns/basic_geo_metadata_optional.rb
:temporal | DC.temporal | Optional | Time Periods | Temporal | Layer | geo_concerns/basic_geo_metadata_optional.rb
:issued | DC.issued | Optional | Issued | Issued | Layer | geo_concerns/basic_geo_metadata_optional.rb
:geo_mime_type | EBUCore.hasMimeType | Required |  |  | FileSet | file_set_metadata_required.rb

* *with [DCMI Bounding Box Encoding Scheme](http://dublincore.org/documents/dcmi-box/) 
* **this property has been renamed `:keyword` in curation_concerns/basic_metadata