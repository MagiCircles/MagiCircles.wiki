*← Previous: [[Local setup]] or [[Start a new website]]*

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

  Create a file `${PROJECT}_project/local_settings.py` with:
  ```python
  DEBUG_PORT = 1234
  ```

  Start the server with:
  ```python
  python manage.py runserver 0.0.0.0:1234
  ```

- **CSS not found or missing dependencies**

  Make sure you install the static files and install the dependencies with bower. See [[Start a new website]] and [[Local setup]] to check if you didn't forget any step.

- **Issues with PIL or Pillow**

  1. Uninstall `Pillow`: `pip uninstall Pillow`
  2. Upgrade pip: `pip install --upgrade pip`
  3. Reinstall requirements: `pip install -r requirements.txt`

#### Windows 10 Specific Problems
- **I don't have the right permissions?**

  You might need to enable Developer Mode to gain these permissions! Head to Settings > Update & Security > For developers > Use developer features and select ``Developer mode``. Learn more about this in [Microsoft's official blog post](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development).