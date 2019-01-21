* Clone the [nims-ngdr](https://github.com/antleaf/nims-ngdr-development-2018) repo
* Copy the [Imeji metadata](https://github.com/antleaf/nims-ngdr-development-2018/tree/master/Metadata/imeji) to /srv/ngdr/data/imeji
* make sure you can access the imeji files. For example: <br/>
  http://imeji.nims.go.jp/imeji/imeji/file/8/b0/5a/ac/b0-72da-4a56-833a-15c403f1d344/0/original/b08e0dbe1c3e8dc7bdcdc8ca88623a1f.mp4 <br/>
  http://imeji.nims.go.jp/imeji/imeji/file/16/37/22/2d/d0-423e-440b-82d0-8b129d11e9aa/0/original/c15ad3e864209971d7060b1c542204c2.tif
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
    # The first 2 or 3 files are not that big
    xml_files = [
      '/data/data/imeji/_Mon_Nov_05_17-32-35_JST_2018.rdf',
      '/data/data/imeji/_Mon_Nov_05_17-32-44_JST_2018.rdf',
      '/data/data/imeji/_Mon_Nov_05_17-32-54_JST_2018.rdf',
      '/data/data/imeji/_Mon_Nov_05_17-32-01_JST_2018.rdf',
      '/data/data/imeji/_Mon_Nov_05_17-33-00_JST_2018.rdf'
    ]

    require 'importers/image_import'

    # To import the first of the metadata files
    metadata_file = xml_files[0]
    log_file = '/data/data/imeji_import_log_1.csv'

    # Run the import in debug mode
    # Produces a log file with the attributes and files
    # Create a collection in Hyrax, if not available
    # The images are not imported into Hyrax
    debug = true
    p = Importers::ImageImporter.new(metadata_file, debug, log_file)
    p.perform_create

    # Run the import
    # Produces a log file with the attributes and files
    # Create a collection in Hyrax, if not available
    # Import the images into Hyrax
    debug = false
    p = Importers::ImageImporter.new(metadata_file, debug, log_file)
    p1.perform_create
    ```