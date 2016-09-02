# Geoconcerns metadata

Property | Predicate (::RDF::Vocab) | Constraint | Applies to | Source
 ----- | ----- | ----- | ----- | ----- 
:title | DC.title | Required | Layer | curation_concerns/required_metadata.rb
:date_uploaded | DC.dateSubmitted | Required | Layer | curation_concerns/required_metadata.rb
:date_modified | DC.modified | Required | Layer | curation_concerns/required_metadata.rb
:coverage | DC11.coverage | Required | Layer | geo_concerns/basic_geo_metadata_required.rb
:provenance | DC.provenance | Required | Layer | geo_concerns/basic_geo_metadata_required.rb
:contributor | DC11.contributor | Optional | Layer | curation_concerns/basic_metadata.rb
:creator | DC11.creator | Optional | Layer | curation_concerns/basic_metadata.rb
:date_created | DC.created | Optional | Layer | curation_concerns/basic_metadata.rb
:description | DC11.description | Optional | Layer | curation_concerns/basic_metadata.rb
:identifier | DC.identifier | Optional | Layer | curation_concerns/basic_metadata.rb
:language | DC11.language | Optional | Layer | curation_concerns/basic_metadata.rb
:part_of | DC.isPartOf | Optional | Layer | curation_concerns/basic_metadata.rb
:publisher | DC11.publisher | Optional | Layer | curation_concerns/basic_metadata.rb
:resource_type | DC.type | Optional | Layer | curation_concerns/basic_metadata.rb
:rights | DC.rights | Optional | Layer | curation_concerns/basic_metadata.rb
:source | DC.source | Optional | Layer | curation_concerns/basic_metadata.rb
:subject | DC11.subject | Optional | Layer | curation_concerns/basic_metadata.rb
:tag * | DC11.relation | Optional | Layer | curation_concerns/basic_metadata.rb
:spatial | DC.spatial | Optional | Layer | geo_concerns/basic_geo_metadata_optional.rb
:temporal | DC.temporal | Optional | Layer | geo_concerns/basic_geo_metadata_optional.rb
:issued | DC.issued | Optional | Layer | geo_concerns/basic_geo_metadata_optional.rb
:geo_mime_type | EBUCore.hasMimeType | Required | FileSet | file_set_metadata_required.rb
 |  |  |  | 
* note: this property has been renamed `:keyword` in curation_concerns/basic_metadata |  |  |  | 