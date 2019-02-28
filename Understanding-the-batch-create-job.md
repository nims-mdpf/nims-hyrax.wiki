1. [batch_uploads_controller calls BatchCreateJob](https://github.com/samvera/hyrax/blob/master/app/controllers/hyrax/batch_uploads_controller.rb#L75-L80)

2. [batch_create_job calls CreateWorkJob](https://github.com/samvera/hyrax/blob/master/app/jobs/batch_create_job.rb#L38) for each uploaded file

3. [CreateWorkJob](https://github.com/samvera/hyrax/blob/master/app/jobs/create_work_job.rb) calls the [actor stack](https://github.com/samvera/hyrax/blob/master/app/jobs/create_work_job.rb#L18-L21) to create the work