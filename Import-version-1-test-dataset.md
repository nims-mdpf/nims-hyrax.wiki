* Git clone the [nims-ngdr](https://github.com/antleaf/nims-ngdr-development-2018) repo
* Copy the [Sample dataset](https://github.com/antleaf/nims-ngdr-development-2018/tree/master/Sample_Datasets/2018-11-19) to /srv/ngdr/data/2018-11-19 <br/>This will be available at /data/data/2018-11-19 within the docker web container
* Start bash in the web docker container
    ```
    $ docker-compose exec web /bin/bash
    ```
* Start a rails console
    ```
    bundle exec rails c
    ```
* Import the dataset
  * Require the importer code and set the values for collections and log_file <br/>
    __NOTE__ At this point set collections = nil until support for collections is improved
    ```
    import_dir = '/data/data/2018-11-19/'
    require 'importers/dataset_importer'
    collections = nil
    log_file = 'data/import_dataset_log.csv'
    ```
  * To run in debug mode <br/>
    __NOTE__ This will not import but produce the log file with the metadata attributes
    ```
    debug = true
    d = Importers::DatasetImporter.new(import_dir, 'mandatory.xml', collections, debug, log_file)
    d.perform_create
    ```
  * To import the datasets <br/>
    __NOTE__ This will import the datasets and produce the log file with the metadata attributes and errors, if any
    ```
    debug = false
    d = Importers::DatasetImporter.new(import_dir, 'mandatory.xml', collections, debug, log_file)
    d.perform_create
    ```