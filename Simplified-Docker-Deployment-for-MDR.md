This is adapted from the Git repo ([NIMS-hyrax](https://github.com/antleaf/nims-hyrax)) README file
See also [wiki instructions](https://github.com/antleaf/nims-hyrax/wiki)

## Setup
1. Clone the [repository](https://github.com/antleaf/nims-hyrax)
1. Run `git flow init`
1. Create the environment file .env. You can start by copying the template file  [.env.template](https://github.com/antleaf/nims-hyrax/blob/develop/.env.template)  to .env and customising the values to your setup.
1. Make the local data directory: `mkdir -p /srv/ngdr/data/`
1. Make the other local data directory `mkdir -p /mnt/ngdr/`
1. Copy [sample datasets](https://github.com/antleaf/nims-mdr-development/tree/master/Sample_Datasets/2019-01-31) to `/srv/ngdr/data/sample_datasets`
1. If necessary, delete the volumes, and/or then create the volumes:
```
docker volume rm nims-hyrax_cache ; \
 docker volume rm nims-hyrax_db ; \
 docker volume rm nims-hyrax_derivatives ; \
 docker volume rm nims-hyrax_fcrepo ; \
 docker volume rm nims-hyrax_file_uploads ; \
 docker volume rm nims-hyrax_letsencrypt ; \
 docker volume rm nims-hyrax_redis ; \
 docker volume rm nims-hyrax_solr_home ;

docker volume create nims-hyrax_cache ; \
 docker volume create nims-hyrax_db ; \
 docker volume create nims-hyrax_derivatives ; \
 docker volume create nims-hyrax_fcrepo ; \
 docker volume create nims-hyrax_file_uploads ; \
 docker volume create nims-hyrax_letsencrypt ; \
 docker volume create nims-hyrax_redis ; \
 docker volume create nims-hyrax_solr_home ;
```

***

## Environment - configuration
Configuration should be done via the `.env` file

### Authentication method
```
# Choose one of the following authentication methods.
# (database_authenticatable is pre-configured and useful for a development environment)
MDR_DEVISE_AUTH_MODULE=ldap_authenticatable
# MDR_DEVISE_AUTH_MODULE=database_authenticatable
```

### Secret keys
Set `SECRET_KEY_BASE` and `DEVISE_SECRET_KEY` in `.env`

- - - -
## Build
#### Development
* `docker-compose build`

#### Production
* `docker-compose -f docker-compose.yml -f docker-compose-production.yml build`

## Run
#### Development
* `docker-compose up`

#### Production
* `docker-compose -f docker-compose.yml -f docker-compose-production.yml up`

## Console
`docker exec -it nims-hyrax_git_web_1 /bin/bash`
To interrogate the database:
`docker exec -it nims-hyrax_git_db_1 psql -U postgres`



## Importing Content

* [Instructions for importing test Data](https://github.com/antleaf/nims-hyrax/wiki/Import-dataset-data-in-batches)
* [Instructions for importing Images](https://github.com/antleaf/nims-hyrax/wiki/Import-image-data)
* [Instructions for importing Publications Data](https://github.com/antleaf/nims-hyrax/wiki/Import-publications-data)
