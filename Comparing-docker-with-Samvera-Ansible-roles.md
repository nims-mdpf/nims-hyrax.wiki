Samvera-ansible - https://github.com/curationexperts/ansible-samvera <br/>
Nurax - https://github.com/curationexperts/nurax

### CLAMAV (only for production)
https://github.com/curationexperts/ansible-samvera/blob/master/roles/clamav/tasks/main.yml

https://github.com/tiredofit/docker-clamav

### Fedora _(done)_
https://github.com/curationexperts/ansible-samvera/blob/master/roles/fedora/templates/tomcat7.j2

Add opts for the following
 * Data directory
 * Postgres database
 * Memory settings

### ffmpeg _(done)_
* built with libraries enabled <br/>
  https://github.com/curationexperts/ansible-samvera/blob/master/roles/ffmpeg/tasks/main.yml

### Solr _(done)_
* Check config files <br/>
  https://github.com/curationexperts/ansible-samvera/blob/master/roles/first_deploy/tasks/main.yml#L78-L113
* Set min and max memory? <br/>
  https://github.com/curationexperts/ansible-samvera/blob/master/roles/solr/defaults/main.yml
* Set nofile and nproc limits? <br/>
  https://github.com/curationexperts/ansible-samvera/blob/master/roles/solr/files/solr_limits.conf

### Database _(done)_
* Check config <br/>
https://github.com/curationexperts/ansible-samvera/blob/master/roles/first_deploy/templates/database.yml.j2

### FITS _(done)_
https://github.com/curationexperts/ansible-samvera/blob/master/roles/fits/tasks/main.yml

_Note_ This install version 0.8.4 while we are installing fits 1.0.5, so ignoring.

### Imagemagick _(done)_
https://github.com/curationexperts/ansible-samvera/tree/master/roles/imagemagick/tasks

Useful to install packages installed above

### Nodejs
https://github.com/curationexperts/ansible-samvera/blob/master/roles/node/tasks/main.yml <br/>
https://github.com/nodejs/docker-node <br/>
If we want both rails and node image in the dockerfile, we could do a multi-stage build <br/>
https://docs.docker.com/develop/develop-images/multistage-build/

### RAILS
* Check all packages are installed <br/>
  https://github.com/curationexperts/ansible-samvera/blob/master/roles/packages/tasks/main.yml

### Postgres _(done)_
 * backup?  <br/>
   https://github.com/curationexperts/ansible-samvera/blob/master/roles/postgres/tasks/main.yml

### Sidekiq
* start in production mode <br/>
  https://github.com/curationexperts/ansible-samvera/blob/master/roles/sidekiq/templates/sidekiq.service.j2#L31-L45

### Log rotation in docker
https://medium.freecodecamp.org/how-to-setup-log-rotation-for-a-docker-container-a508093912b2

* Rails log rotation  <br/>
  https://github.com/curationexperts/ansible-samvera/tree/master/roles/setup_logrotation
* Fedora log rotation  <br/>
  https://github.com/curationexperts/ansible-samvera/blob/master/roles/fedora/
