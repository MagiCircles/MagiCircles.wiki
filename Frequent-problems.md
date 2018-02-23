*← Previous: [[Local setup]] or [[Start a new website]]*

Frequent problems
-----------------

- **I can't install / get errors for some requirements**

  ⚠️ Make sure you're using Python 2 and not Python 3.

  If you know for sure you're using Python 2, you may ignore the following requirements which are not needed in a development environment:
     - `mysql`: uses sqlite3 in development
     - `less`: compiling to `.css` is only needed in production, development environment will render the less file in the browser
     - `gettext`: only needed to generate translations
     - `boto`, `django-storages`, `django-ses`, `s3`: only used in production when using AWS
     - `djangorestframework`, `django-oauth-toolkit`: only needed if you provide a REST API
     - `geopy`: used to generate the lat/long of users' locations for the map
     - `tinify`: compress the images, only useful in production

- **I can't / don't want to use the port 8000**

  Create a file `sample_project/local_settings.py` with:
  ```python
  DEBUG_PORT = 1234
  ```

  Start the server with:
  ```python
  python manage.py runserver 0.0.0.0:1234
  ```

- **CSS not found or missing dependencies**

  Make sure you install the static files and install the dependencies with bower. See [[Start a new website]] and [[Local setup]] to check if you didn't forget any step.