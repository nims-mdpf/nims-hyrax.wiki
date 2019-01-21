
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