* Download the [pubman metadata](https://github.com/antleaf/nims-ngdr-development-2018/blob/master/Metadata/Pubman/pubman_metadata.zip)
* Unzip the file 
* Add all the 4 files to /srv/ngdr/data/pubman_metadata
* You could copy a set of publication files from the nims server onto your local machine. For example scp all folders starting with 8* and 9* to your local dir
    ```
    scp -r nims:/mnt/ngdr/pubman/8* /srv/ngdr/data/pubman/
    scp -r nims:/mnt/ngdr/pubman/9* /srv/ngdr/data/pubman/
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
    ```
    # The files are listed here in order of size.
    # The last one is a large import, so try not to run that
    # The first one has only 21 publications, so a good one to test
    xml_files = [
      '/data/data/pubman_metadata/escidoc_dump_nnin.xml',
      '/data/data/pubman_metadata/escidoc_dump_materials.xml',
      '/data/data/pubman_metadata/escidoc_dump_nims_publications.xml',
      '/data/data/pubman_metadata/escidoc_dump_genso.xml'
    ]

    require 'importers/publication_importer'
    data_dir = '/data/data/pubman/'
    log_file = '/data/data/pubman_import_log_nnin.csv'

    # Run the import in debug mode
    # Produces a log file with the attributes and files
    debug = true
    p1 = Importers::PublicationImporter.new(d, xml_files[0], debug, log_file)
    p1.perform_create

    # Run the import
    # Produces a log file with the attributes and files
    debug = false
    p1 = Importers::PublicationImporter.new(d, xml_files[0], debug, log_file)
    p1.perform_create
    ```