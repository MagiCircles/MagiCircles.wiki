*← Previous: [[Join Circles]]*

# Starting your own website with MagiCircles?

### → [[Join Circles]] (or learn about restrictions if you don't).

Requirements
------------

See step 1 "Install pre-requirements" in [[Local setup]].

Quick start
-----------

This section allows you to get a website up and running in a few minutes. If you'd like to get a better understanding of how MagiCircles is implemented behind the scenes, skip this section and follow [[Full starting guide]] instead.

1. Create a GitHub repository and copy the URL:

   ```shell
   GITHUB=git@github.com:SchoolIdolTomodachi/Hello.git
   ```

2. Pick a shortname for your website.

   ```shell
   PROJECT='hello'
   ```

3. Copy the content of the folder called `sample_project` to your project:

```shell
git clone ${GITHUB}
git clone https://github.com/SchoolIdolTomodachi/MagiCircles.git _tmpMagiCircles
GITFOLDER=`echo ${GITHUB} | rev | cut -d/ -f1 | rev | cut -d. -f1`
cp -r _tmpMagiCircles/sample_project/* ${GITFOLDER}/
cp -r _tmpMagiCircles/sample_project/.bowerrc ${GITFOLDER}/
cp -r _tmpMagiCircles/sample_project/.gitignore ${GITFOLDER}/
rm -rf _tmpMagiCircles
cd ${GITFOLDER}/
```

4. Rename the files and recursively replace the string `sample` with your shortname:

   ```shell
   mv sample ${PROJECT}
   mv sample_project ${PROJECT}_project
   mv ${PROJECT}/static/img/sample.png ${PROJECT}/static/img/${PROJECT}.png
   for f in `grep -rl sample . | \grep -v '.git/' | \grep -E '.py$|.json$|.bowerrc$|.gitignore$'`; do echo $f; sed -i '' -e "s/sample/${PROJECT}/g" $f; done
   ```

5. Setup your local python working environment, install the dependencies and run your first website:

   ```shell
   virtualenv --python=`which python2` env
   source env/bin/activate
   pip install pip==9.0.1
   pip install -r requirements.txt
   python manage.py makemigrations ${PROJECT}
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

    1. If you want to have a separate repository for assets (recommended), create a static repo and push static files:
        ```shell
        echo -en "\n\n${PROJECT}/static/\n" >> .gitignore
        git clone `echo ${GITHUB} | sed s/\\.git/-Static.git/` _tmp_static
        rm -f ${PROJECT}/static/.DS_Store; mv ${PROJECT}/static/* _tmp_static/; mv ${PROJECT}/static/.gitignore _tmp_static/
        rmdir ${PROJECT}/static
        mv _tmp_static ${PROJECT}/static
        echo -en "bower/\nuploaded/\n*.css\nlocal.less\nprod.less\nchristmas_theme.less\nchristmas_theme_prod.less\npride_theme.less\npride_theme_prod.less\n" > ${PROJECT}/static/.gitignore
        cd ${PROJECT}/static/
        git add .gitignore img/avatar.png img/game.png img/${PROJECT}.png js/main.js less/style.less
        git commit -m "Getting started with MagiCircles"
        git push
        cd ../..
        ```
        If you don't want to use a separate repo:
        ```shell
        git add ${PROJECT}/static/img/avatar.png ${PROJECT}/static/img/game.png ${PROJECT}/static/img/sample.png ${PROJECT}/static/js/main.js ${PROJECT}/static/less/style.less
        ```

    2. Push initial files:

        ```shell
        git add .gitignore .bowerrc bower.json manage.py requirements.txt ${PROJECT}/*.py ${PROJECT}/locale ${PROJECT}/migrations ${PROJECT}/templates ${PROJECT}_project
        git commit -m "Getting started with MagiCircles"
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

# → Next: [[Tutorials]]

## Any issue?

See the list of frequent problems with MagiCircles and how to solve them on [[Frequent problems]].