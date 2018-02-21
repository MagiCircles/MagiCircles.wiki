Requirements
------------

- Debian, Ubuntu, and variants:

  ```shell
  apt-get install libpython-dev libffi-dev python-virtualenv libmysqlclient-dev libssl-dev nodejs npm
  npm install lessc bower
  ```

- Arch:

  ```shell
  pacman -S libffi python-virtualenv libmysqlclient libssl nodejs npm
  npm install lessc bower
  ```

- OS X (install [brew](https://brew.sh/) if you don't have it):

  ```shell
  brew install python node
  sudo pip install virtualenv
  npm install lessc bower
  ```

Quick start
-----------

This section allows you to get a website up and running in a few minutes. If you'd like to get a better understanding of how MagiCircles is implemented behind the scenes, skip this section and follow [[Full starting guide]] instead.

1. Create a GitHub repository and copy the URL:

   ```shell
   GITHUB=git@github.com:SchoolIdolTomodachi/Hello.git
   ```

2. Pick a shortname for your website.

   ```shell
   PROJECTNAME='hello'
   ```

3. Copy the content of the folder called `sample_project` to your project:

```shell
git clone ${GITHUB}
git clone -b MagiCircles2 https://github.com/SchoolIdolTomodachi/MagiCircles.git
GITFOLDER=`echo ${GITHUB} | rev | cut -d/ -f1 | rev | cut -d. -f1`
cp -r MagiCircles/sample_project/* ${GITFOLDER}/
cp -r MagiCircles/sample_project/.bowerrc ${GITFOLDER}/
cp -r MagiCircles/sample_project/.gitignore ${GITFOLDER}/
cd ${GITFOLDER}/
```

4. Rename the files and recursively replace the string `sample` with your shortname:

   ```shell
   mv sample ${PROJECTNAME}
   mv sample_project ${PROJECTNAME}_project
   mv ${PROJECTNAME}/static/img/sample.png ${PROJECTNAME}/static/img/${PROJECTNAME}.png
   for f in `grep -rl sample . | \grep -v '.git/' | \grep -E '.py$|.json$|.bowerrc$|.gitignore$'`; do echo $f; sed -i '' -e "s/sample/${PROJECTNAME}/g" $f; done
   ```

5. Setup your local python working environment, install the dependencies and run your first website:

   ```shell
   virtualenv env
   source env/bin/activate
   pip install -r requirements.txt
   python manage.py makemigrations ${PROJECTNAME}
   python manage.py migrate
   bower install
   python manage.py generate_css
   python manage.py runserver
   ```
   Open http://localhost:8000/

   ![](http://i.imgur.com/8CfckKj.png)

Start coding!
------------

1. Initial commit

```
git add .gitignore .bowerrc bower.json manage.py requirements.txt ${PROJECTNAME} ${PROJECTNAME}_project
git commit -m "Getting started with MagiCircles2"
git push
```

2. Create an admin or staff

   All users, including administrators (= superuser) or staff, need to be created using the sign up form in the website: http://localhost:8000/signup/

   After your user has been created, you may change it to super administrator by doing so:

   ```shell
   python manage.py shell
   ```

   ```python
   from magi import models
   username='YOURUSERNAME'

   # Set as super user
   models.User.objects.filter(username=username).update(is_superuser=True, is_staff=True)

   # Or set as staff
   models.User.objects.filter(username=username).update(is_staff=True)
   ```

23. Start setting up your settings, custom pages and collections.
    - Follow the [[Tutorials]]

Frequent problems
-----------------

- **I can't install / get errors for some requirements**

  You may ignore the following requirements which are not needed in a development environment:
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
