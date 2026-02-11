## Changes to the Solr Schema

The default Solr schema needs [[text](url)](https://github.com/UAlbanyArchives/arclight/blob/main/solr/conf/schema.xml#L333) to allow `_ss` dymamic fields.
* This is for thumbnail urls that are single strings that are stored, but not indexed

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

### Changing the Online Access facet (optional)
If you've opted to change the data in the has_online_content_ssim field via [description_harvester's online_content_label config](https://github.com/UAlbanyArchives/description_harvester?tab=readme-ov-file#installation), you need to change the facet for that:
```
#config.add_facet_field 'access', query: {
#  online: { label: 'Online access', fq: 'has_online_content_ssim:true' }
#}
config.add_facet_field 'has_online_content_ssim', collapse: false, label: 'Online access'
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

## Changes to the Digital Object Model

* Override `app/components/arclight/oembed_viewer_component.rb`. This template doesn't need any changes it just enables the next template
* Override `app/components/arclight/oembed_viewer_component.html.erb`:
```
<% manifest_url = @document['dado_identifier_ssm']&.first %>
<% action = @document['dado_action_ssm']&.first %>

<% if action&.downcase == "embed" && manifest_url.present? %>
  <div class="mirador-container mb-3" id="mirador-container" style="height: 600px; position: relative; overflow: hidden;"></div>
<% elsif manifest_url.present? %>
  <a class="plain_link" href="<%= manifest_url %>"><%= @resource.label %></a>
<% end %>

<%= javascript_include_tag "https://unpkg.com/mirador@4/dist/mirador.min.js" %>
<script>
  document.addEventListener('DOMContentLoaded', () => {
    const miradorContainer = document.getElementById('mirador-container');
    if (!miradorContainer) return;

    const viewer = Mirador.viewer({
      id: 'mirador-container',
      windows: [{
        loadedManifest: '<%= manifest_url %>',
        canvasIndex: 0
      }]
    });
  });
</script>
```

This should include your IIIF viewer implementation.