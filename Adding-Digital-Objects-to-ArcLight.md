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

## Changes to the Digital Object Model

### Override `app/models/concerns/arclight/solr_document.rb`

Change the `def digital_objects` function to load custom fields from the index:
```
def digital_objects
  return [] if fetch('dado_identifier_ssm', []).blank?

  [Arclight::DigitalObject.new(
	label: fetch('dado_label_tesim', []).first,
	href: fetch('dado_identifier_ssm', []).first,
	type: fetch('dado_type_ssm', []).first,
	action: fetch('dado_action_ssm', []).first,
	rights_statement: fetch('dado_rights_statement_ssim', []),
	subjects: fetch('dado_subjects_ssim', []),
	legacy_id: fetch('dado_legacy_id_ssim', []).first,
	resource_type: fetch('dado_resource_type_ssim', []).first,
	preservation_package: fetch('dado_preservation_package_ssim', []).first,
	description: fetch('dado_description_tesim', []).first,
	creator: fetch('dado_creator_ssim', []).first,
	contributor: fetch('dado_contributor_ssim', []).first,
	date_published: fetch('dado_date_published_ssm', []).first,
	thumbnail_path: fetch('thumbnail_path_ss', nil),
  )]
end
```

### Override `lib/arclight/digital_object.rb`

Add digital object fields to `attr_reader` and `def initialize`
```
  class DigitalObject
    attr_reader :label, :href, :type, :action,
                :rights_statement, :subjects,
                :legacy_id, :resource_type, :preservation_package,
                :description, :creator, :contributor,
                :date_published, :thumbnail_path

    def initialize(label:, href:, **kwargs)
      @label = label.presence || href
      @href = href

      @type = kwargs[:type]
      @action = kwargs[:action]
      @rights_statement = kwargs[:rights_statement]
      @subjects = kwargs[:subjects]
      @legacy_id = kwargs[:legacy_id]
      @resource_type = kwargs[:resource_type]
      @preservation_package = kwargs[:preservation_package]
      @description = kwargs[:description]
      @creator = kwargs[:creator]
      @contributor = kwargs[:contributor]
      @date_published = kwargs[:date_published]
      @thumbnail_path = kwargs[:thumbnail_path]
    end
```

### Add an initializer to load the correct `digital_object.rb`

Create a `digital_object_override.rb` in `app/config/initalizers`:
```
# Load local overrides after the gem
load Rails.root.join('lib/arclight/digital_object.rb')
```

## Changes to component view to display digital objects

* Override `app/components/arclight/oembed_viewer_component.rb`. This template doesn't need any changes it just enables the next template
* Override `app/components/arclight/oembed_viewer_component.html.erb`:
```
<% if @resource.respond_to?(:action) and @resource.action.downcase == "embed" %>
  <div class="mirador-container mb-3" id="mirador-container" style="height: 600px; position: relative; overflow: hidden;"></div>
<% else %>
  <a class="plain_link" href="<%= @resource.href %>"><%= @resource.label %></a>
<% end %>

<%= javascript_include_tag "https://media.archives.albany.edu/mirador.min.js" %>
<script>
  document.addEventListener('DOMContentLoaded', () => {
    const miradorContainer = document.getElementById('mirador-container');
    if (!miradorContainer) return;

    const viewer = Mirador.viewer({
      id: 'mirador-container',
      windows: [{
        loadedManifest: '<%= @resource.href %>',
        canvasIndex: 0
      }]
    });
  });
</script>
```

This should include your IIIF viewer implementation.