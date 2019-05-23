## Steps to do before importing the datasets
* Clone the [nims-mdr](https://github.com/antleaf/nims-mdr-development) repo

* Copy the [sample datasets](https://github.com/antleaf/nims-mdr-development/tree/master/Sample_Datasets/2019-01-31) to /srv/ngdr/data/sample_datasets <br><br>
  NOTE: /srv/ngdr/data is mounted into docker at /data/data

* SSH into docker
    ```
    docker exec -it nimshyrax_web_1 /bin/bash
    ```

* Start the rails console
    ```
    bundle exec rails c
    ```

## Run the importer and import a directory of datasets

### The bulk importer takes the following input values

 * _import_dir_ <br>
   The import directory containing the dataset directories to import. The path needs to be relative to the rails application or an absolute path
 * _metadata_filename_ <br>
   Default is nil. It assumes there is just one xml file in the import directory and uses that as the metadata file <br>
   If a filename is given, it looks for an xml file with that name in the import directory
 * _collection_ids_ <br>
   Default is nil. We are not using this feature until the issue with collections is resolved. <br>
   collection_ids expects an array of collection ids (['qweq323', 'qwe422']). The dataset will be made a member of the collections
 * _debug_ <br>
   Default is false. <br>
   If set to true, a dry run of the import will take place. The dataset is not imported into Hyrax, but all of the processing is done and you can see the dataset attributes parsed, the list of files to be imported and errors, if any.

### To run the bulk importer in debug mode

```
require 'importers/dataset_importer'
import_dir = '/data/data/sample_datasets/characterization'
metadata_filename = nil
collection_ids = nil
debug = true
i = Importers::DatasetImporter::BulkImporter.new(import_dir, metadata_filename, collection_ids, debug)
i.perform_create
```

This performs just a dry run of the bulk import <br/>
The datasets are not imported into Hyrax, but all of the processing is done <br/>
The outcomes are written to a log file <br/>
The log file can be found in /srv/ngdr/data/ and is timestamped. <br>
The log file will containe the following columns: <br>
 * Current time <br>
 * Datsaet directory - the name of the directory being imported<br>
 * attributes - the dataset attributes parsed from the xml file<br>
 * files - the list of files to be imported <br/>
 * errors - the list of errors from the import, if any <br/>
 * time taken - the time taken to do the import 

### To bulk import the datasets

```
require 'importers/dataset_importer'
import_dir = '/data/data/sample_datasets/characterization'
i = Importers::DatasetImporter::BulkImporter.new(import_dir)
i.perform_create
```
The outcomes are written to a log file <br/>
The log file can be found in /srv/ngdr/data/ and is timestamped. <br>
The log file will containe the following columns: <br>
 * Current time <br>
 * Datsaet directory - the name of the directory being imported<br>
 * attributes - the dataset attributes parsed from the xml file<br>
 * files - the list of files to be imported <br/>
 * errors - the list of errors from the import, if any <br/>
 * time taken - the time taken to do the import 
