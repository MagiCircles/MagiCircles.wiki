*↑ Parent: [[More]]*

*← Previous: [[Migrate from MagiCircles1 to MagiCircles2]]*

1. Create your production settings file in `sample_project/local_settings.py`:
   ```python
   SECRET_KEY = '#yt2*mvya*ulaxd+6jtr#%ouyco*2%3ngb=u-_$44j^86g0$$3'
   DEBUG = False

   AWS_ACCESS_KEY_ID = 'uTFJXQn9zZc9C93qy7rL'
   AWS_SECRET_ACCESS_KEY = 'XceSYgIhLgB1lDTB7T6IydFtK5SD5ZRfPr84syjD'

   DEFAULT_FILE_STORAGE = 'storages.backends.s3boto.S3BotoStorage'
   AWS_STORAGE_BUCKET_NAME = 'i.schoolido.lu'

   EMAIL_BACKEND = 'django_ses.SESBackend'
   AWS_SES_REGION_NAME = 'us-east-1'
   AWS_SES_REGION_ENDPOINT = 'email.us-east-1.amazonaws.com'
   from boto.s3.connection import OrdinaryCallingFormat
   AWS_S3_CALLING_FORMAT = OrdinaryCallingFormat()

   BASE_DIR = os.path.dirname(os.path.dirname(__file__))
   STATIC_ROOT = os.path.join(BASE_DIR, 'collected')
   ```

2. Edit your LESS file `sample/static/less/style.less` to use the full paths for dependencies:
   ```css
   @import "../../../env/lib/python2.7/site-packages/magi/static/less/main.less";
   @import "../../../env/lib/python2.7/site-packages/magi/static/less/mixins/buttons.less";
   @import "../../../env/lib/python2.7/site-packages/magi/static/less/mixins/a.less";
   ```

3. Compile the CSS:
   ```shell
   lessc sample/static/less/style.less sample/static/css/style.css
   ```

4. Collect all the static files:
   ```shell
   python manage.py collectstatic
   ```
   Upload the collected files (in `collected`) in your S3 bucket in a `static` folder.

5. Set up a MySQL database and edit your django settings file in `sample_project/local_settings.py`:
   ```python
   DATABASES = {'
       'default': {
           'ENGINE': 'django.db.backends.mysql',
           'NAME': 'sampledbname',
           'OPTIONS': {'charset': 'utf8mb4'},
           'USER': 'sampleuser',
           'PASSWORD': 'samplepassword',
           'HOST': 'sample.rds.amazonaws.com',
           'PORT': '3306',
       }
   }
       ```

6. Set up cron jobs

    - Send email for unread notifications, every 2 hours
    - Generate the map with locations of the users, every day at midnight
    - Generate settings, every day at midnight
    - Reload the website with the new generated settings, every day at midnight + 10 minutes

   ```shell
   crontab -e
   ```

   ```
   0 */2 * * * /home/ubuntu/SampleWebsite/env/bin/python /home/ubuntu/SampleWebsite/manage.py cron_notifications >> /home/ubuntu/cronjob.log 2>&1
   0 0 * * * /home/ubuntu/SampleWebsite/env/bin/python /home/ubuntu/SampleWebsite/manage.py latlong >> /home/ubuntu/latlong_cronjob.log 2>&1
   0 0 * * * /home/ubuntu/SampleWebsite/env/bin/python /home/ubuntu/SampleWebsite/manage.py generate_settings >> /home/ubuntu/settings_cronjob.log 2>&1
   10 0 * * * root service uwsgi reload
   ```

# → Next: [[Flaticon]]