* Download the [pubman metadata](https://github.com/antleaf/nims-ngdr-development-2018/blob/master/Metadata/Pubman/pubman_metadata.zip)
* Unzip the file 
* Add all the 4 files to /srv/ngdr/data/pubman_metadata
* You could copy a set of publication files from the nims server onto your local machine. The following are the files needed to import the NNIN collection
    ```
    scp -r nims:/mnt/ngdr/pubman/18662* /srv/ngdr/data/pubman/
    scp -r nims:/mnt/ngdr/pubman/18661* /srv/ngdr/data/pubman/
    ```
* /srv/ngdr/data is mounted into docker at /data/data
* SSH into docker
    ```
    docker exec -it nimshyrax_web_1 /bin/bash
    ```
* Start the rails console
    ```
    bundle exec rails c
    ```
* Run the importer
  * Define the metadata file and require the importer
    ```
    # The files are listed here in order of size.
    # The last one is a large import, so try not to run that
    # The first one has only 21 publications, so a good one to start with
    xml_files = [
      '/data/data/pubman_metadata/escidoc_dump_nnin.xml',
      '/data/data/pubman_metadata/escidoc_dump_materials.xml',
      '/data/data/pubman_metadata/escidoc_dump_nims_publications.xml',
      '/data/data/pubman_metadata/escidoc_dump_genso.xml'
    ]

    require 'importers/publication_importer/importer'
    import_dir = 'data/pubman'
    # To import the first of the metadata files
    metadata_file = xml_files[0]
    ```
  * To Run the import in debug mode <br/>
    This will produces a log file with the attributes and files <br/>
    The log file can be found in /srv/ngdr/data/ and is time stamped. <br/>
    The publications are not imported into Hyrax
    ```
    debug = true
    p = Importers::PublicationImporter::Importer.new(import_dir, metadata_file, debug)
    p.perform_create
    ```
  * To import the publications <br/>
    This will produces a log file with the attributes, files and error, if any <br/>
    The log file can be found in /srv/ngdr/data/ and is time stamped. <br/>
    The publications are imported into Hyrax
    ```
    debug = false
    p = Importers::PublicationImporter::Importer.new(import_dir, metadata_file, debug)
    p.perform_create
    ```