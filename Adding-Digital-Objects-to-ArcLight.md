## Changes to the Solr Schema

The default Solr schema needs [[text](url)](https://github.com/UAlbanyArchives/arclight/blob/main/solr/conf/schema.xml#L333) to allow `_ss` dymamic fields.

## Indexing data

Use [description_harvester](https://github.com/UAlbanyArchives/description_harvester) to index from EAD or the ASpace API.

* Set up a [plugin](https://github.com/UAlbanyArchives/description_harvester?tab=readme-ov-file#plugins) that you'll likely need to add custom logic that will allow the indexer to find IIIF manifests from your `<dao>`s or ASpace Digital Objects.
* [Add any custom metadata fields that are present in your IIIF manifests](https://github.com/UAlbanyArchives/description_harvester?tab=readme-ov-file#adding-custom-digital-object-metadata)

## Changes to catalog_controller
