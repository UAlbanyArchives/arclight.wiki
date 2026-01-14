## Changes to the Solr Schema

The default Solr schema needs [[text](url)](https://github.com/UAlbanyArchives/arclight/blob/main/solr/conf/schema.xml#L333) to allow `_ss` dymamic fields.

## Indexing data

Use [description_harvester](https://github.com/UAlbanyArchives/description_harvester) to index from EAD or the ASpace API.

* Set up a [plugin](https://github.com/UAlbanyArchives/description_harvester?tab=readme-ov-file#plugins) that you'll likely need to add custom logic that will allow the indexer to find IIIF manifests from your `<dao>`s or ASpace Digital Objects.
* [Add any custom metadata fields that are present in your IIIF manifests](https://github.com/UAlbanyArchives/description_harvester?tab=readme-ov-file#adding-custom-digital-object-metadata)

## Changes to catalog_controller

Add digital object fields as facets:
```
config.add_facet_field 'resource_type', field: 'dado_resource_type_ssim', limit: 10
config.add_facet_field 'subjects', field: 'dado_subjects_ssim', limit: 10
config.add_facet_field 'rights', field: 'dado_rights_statement_ssim', limit: 10
config.add_facet_field 'legacy_id', field: 'dado_legacy_id_ssim', limit: 10
config.add_facet_field 'preservation_package', field: 'dado_preservation_package_ssim', limit: 10
```

Add digital object fields to the Component show page fields
```
# DadoCM fields
config.add_component_field 'resource_type', field: 'dado_resource_type_ssim', link_to_facet: true
config.add_component_field 'creator', field: 'dado_creator_ssim', link_to_facet: true
config.add_component_field 'description', field: 'dado_description_tesim', helper_method: :render_html_tags
config.add_component_field 'subjects', field: 'dado_subjects_ssim', link_to_facet: true, helper_method: :render_list
config.add_component_field 'rights', field: 'dado_rights_statement_ssim', helper_method: :render_rights
config.add_component_field 'contributor', field: 'dado_contributor_ssim', helper_method: :render_html_tags
config.add_component_field 'date_uploaded', field: 'dado_date_uploaded_ssi', helper_method: :render_date
```
We added [some helpers](https://github.com/UAlbanyArchives/arclight-UAlbany/blob/main/app/helpers/application_helper.rb#L57-L87) to display fields differently but this is optional.

Optionally add and relevant sort fields:
```
config.add_sort_field 'dado_date_uploaded_ssi asc', label: 'uploaded (ascending)'
config.add_sort_field 'dado_date_uploaded_ssi desc', label: 'uploaded (descending)'
```

## Changes to component view to display digital objects

Create a `app/components/arclight` folder. Find the `oembed_viewer_component.html.erb` and `oembed_viewer_component.rb` templates from the [relevant version of ArcLight](https://github.com/projectblacklight/arclight/tree/release-1.x/app/components/arclight) and add them to `app/components/arclight` to override them.