The OAI-PMH specification supports different XML metadata formats. These are the steps to add a new xml metadata format to the OAi-PMH service

1. Include the format in the [oai_config](https://github.com/nims-dpfc/nims-hyrax/blob/develop/hyrax/config/initializers/oai_config.rb#L12) file
    ```code
    OAI_CONFIG =
    {
       document: {
         supported_formats: %w(oai_dc jpcoar),
       }
    }
    ```
   For all of the available configuration options, see [Configuring-the-OAI-PMH-service](Configuring-the-OAI-PMH-service).

2. Add a file with the format definition in the app/models/metadata directory. <br/> Three properties are required for the new format
    * the prefix for the format
    * The URL of the xml schema of the metadata format
    * The xml namespace URI for the format <br/>

    [jpcoar.rb](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/metadata/jpcoar.rb) defines the jpcoar format. 

3. Instantiate the format in the catalog controller <br/>
    To instantiate the metadata format described in step 2
    ```code
    BlacklightOaiProvider::SolrDocumentProvider.register_format(Metadata::Jpcoar.instance)
    ```
    [catalog controller](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/controllers/catalog_controller.rb#L308).

4. Create a format file to render the fromat. This file needs to have two methods
    * `to_metadata_prefix` (for example [to_jpcoar](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/concerns/hyrax/solr_document/jpcoar.rb#L21)) which defines the function name for exporting
    * `export_as_function_name` (for example [export_as_jpcoar_xml](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/concerns/hyrax/solr_document/jpcoar.rb#L9) which renders the xml document corresponding to the format
    
   If you already have the xml data to be rendered, the format file could read this data and return it.

   If you would like to construct the xml data from the solr fields, see an example of how this is done in [solr_document/jpcoar.rb](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/concerns/hyrax/solr_document/jpcoar.rb).
    * This file has the hash [FORMAT_JPCOAR](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/concerns/hyrax/solr_document/jpcoar.rb#L25)  where the XML header tags and the field tags with the key and values are laid out. 
    * For the jpcoar format, most fields read from SOLR need further processing, as the mapping isn't one to one. 
        * This is done in a function call which takes the field_name and the xml document as arguments. 
        * The function returns a valid xml tag for the field. 
        * This function could be used to do custom edits to the data returned from SOLR.
    * As an example, the field [managing_organization](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/concerns/hyrax/solr_document/jpcoar.rb#L42) calls the function [jpcoar_managing_organization](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/metadata/jpcoar_mapping.rb#L4) to map the field _managing_organization_ to the jpcoar xml equivalent<br/> 
        * [jpcoar_mapping.rb](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/metadata/jpcoar_mapping.rb) is a convenience module that holds all the jpcoar mappings. 
    * The field [dc:language](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/concerns/hyrax/solr_document/jpcoar.rb#L56) is the only tag that has a direct mapping from the solr document to the jpcoar format. In such a case, we can just pass the solr field name directly to it. 

5. Include the format file in the [solr document model](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/solr_document.rb)
    ```
    include Hyrax::SolrDocument::Jpcoar
    ```
   [Example of including the JPCoar format file](https://github.com/nims-dpfc/nims-hyrax/blob/d8b6e6277467ba384d8b9d73b2fc0d9aa5213403/hyrax/app/models/solr_document.rb#L10)

Once all of these changes are done, restart the rails server. You should see the new format listed in the oai endpoint
 * ListMetadataFormats - /catalog/oai?verb=ListMetadataFormats
 * ListIdentifiers - /catalog/oai?verb=ListIdentifiers&metadataPrefix=jpcoar 
 * ListRecords - /catalog/oai?verb=ListRecords&metadataPrefix=jpcoar and 
 * GetRecord - /catalog/oai?verb=GetRecord&metadataPrefix=jpcoar&identifier=nims_mdr:h128nd689