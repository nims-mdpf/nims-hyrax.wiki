* Git clone the [nims-ngdr](https://github.com/antleaf/nims-ngdr-development-2018) repo
* Copy the [Sample dataset](https://github.com/antleaf/nims-ngdr-development-2018/tree/master/Sample_Datasets/2018-11-19) to /srv/ngdr/data/2018-11-19 <br/>This will be available at /data/data/2018-11-19 within the docker web container
* Start bash in the web docker container
    ```
    $ docker exec -it nimshyrax_web_1 /bin/bash
    ```
* Start a rails console
    ```
    bundle exec rails c
    ```
* Import the dataset
    ```
    import_dir = '/data/data/2018-11-19/'

    ## To run in debug mode
    require 'importers/dataset_importer'
    d = Importers::DatasetImporter.new(import_dir, 'mandatory.xml', true)
    d.perform_create
    # This will pollute your dataset with error.json files. 
    # Sorry! I'll fix the importer at some point to not do this.

    ## To run the importer
    require 'importers/dataset_importer'
    d = Importers::DatasetImporter.new(import_dir)
    d.perform_create
    ```