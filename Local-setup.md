*← Previous: [[Getting started with MagiCircles|Home]]*

#### Planning to contribute to a website made with MagiCircles?

If you didn't already, make sure you [join the developers team](https://github.com/MagiCircles/Circles/wiki/Developers-guide) before getting started.

## Local setup

You will need to follow these steps only the first time you install your local development environment.

1. Install pre-requirements

    - Debian, Ubuntu, and variants

      ```shell
      sudo apt-get install git gcc libpython-dev libffi-dev python-virtualenv libmysqlclient-dev nodejs
      apt-get install libpython-dev libffi-dev python-virtualenv libmysqlclient-dev nodejs
      ```

    - Arch

      ```shell
      pacman -S libffi python-virtualenv libmysqlclient nodejs
      ```

    - Windows

      - [Install Python 2 (not 3!)](https://www.python.org/downloads/)
      - [Install Bower](https://ruleoftech.com/2015/setting-up-bower-and-gulp-in-windows)
      - From this point on if you installed Git for Windows you can switch to using the Git BASH shell instead of the normal command line, there will be a few steps that are different for that, but mostly follow windows steps except that all `python manage.py` commands should be `winpty python manage.py` instead

    - OS X

        - [Install XCode Command line tools](https://developer.apple.com/download/all/)
        - [Install Brew](https://brew.sh/)
      ```shell
      brew install python
      pip3 install virtualenv
      brew install node
      npm install -g bower
      npm install -g less@3.9.0
      ```

2. Setup the project's variables

    Depending on the project you're working on, set up these variables to make sure the rest of the tutorial runs smoothly:

| Project | Commands |
|---------|----------|  
| [New version of School Idol Tomodachi](https://github.com/MagiCircles/SchoolIdolTomodachi/) | ```ORG='MagiCircles'; REPO=SchoolIdolTomodachi; PROJECT=sukutomo``` |
| [Cinderella Producers](https://github.com/MagiCircles/CinderellaProducers/) | ```ORG='MagiCircles'; REPO=CinderellaProducers; PROJECT=cpro``` |
| [Bandori Party](https://github.com/MagiCircles/BanGDream/) | ```ORG='MagiCircles'; REPO=BanGDream; PROJECT=bang``` |
| [Stardust Run](https://github.com/MagiCircles/StardustRun/) | ```ORG='MagiCircles'; REPO=StardustRun; PROJECT=stardustrun``` |
| [Maji Love](https://github.com/MagiCircles/MajiLove/) | ```ORG='MagiCircles'; REPO='MajiLove'; PROJECT='majilove'``` |
| [Revue Starlight](https://github.com/MagiCircles/RevueStarlight/) | ```ORG='MagiCircles'; REPO='RevueStarlight'; PROJECT='starlight'``` |
| [Idol Story](https://github.com/db0company/IdolStory/) | ```ORG='db0company'; REPO='IdolStory'; PROJECT='idolstory'```<br>Please note that Idol Story is currently not public and requires permissions. |
| [AC](https://github.com/db0company/ac/) | ```ORG='db0company'; REPO='ac'; PROJECT='ac'``` |
| [Starlet](https://github.com/db0company/Starlet/) | ```ORG='db0company'; REPO='Starlet'; PROJECT='starlet'```<br>Please note that Starlet is currently not public and requires permissions. |
| [EternalWish](https://github.com/db0company/EternalWish/) | ```ORG='db0company'; REPO='EternalWish'; PROJECT='eternalwish'```<br>Please note that Eternal Wish is currently not public and requires permissions. |

3. Clone the repository

    ```shell
    git clone https://github.com/$ORG/$REPO.git
    cd $REPO
    ```

    You can also use the [GitHub desktop client](https://desktop.github.com/) if you're not too familiar with Git.

4. Create a virtual environment to isolate the package dependencies locally

    - Any unix / linux system, including OS X:

      ```shell
      virtualenv --python=`which python2` env
      source env/bin/activate
      ```

    - Windows:

      ```shell
      pip install virtualenvwrapper-win
      mkvirtualenv env
      workon env
      ```

    - Git BASH

      ```shell
      pip install virtualenvwrapper
      source virtualenvwrapper.sh
      mkvirtualenv env
      workon env
      ```

5. Install packages (including [MagiCircles](https://github.com/MagiCircles/MagiCircles))

    ```shell
    pip install --upgrade setuptools
    pip install pip==9.0.1
    pip install -r requirements.txt
    ```

6. Create tables, initialize database (sqlite3)

    ```shell
    python manage.py migrate
    ```

7. Get the static files

    ```shell
    git clone https://github.com/$ORG/$REPO-Static.git
    mv $REPO-Static $PROJECT/static
    ```

8. Download front-end dependencies

    ```shell
    npm install -g bower
    bower install
    ```

9. Generate the generated settings and CSS

    ```shell
    python manage.py generate_settings
    python manage.py generate_css
    ```

10. Launch the server

    ```shell
    python manage.py runserver
    ```

11. Open your browser to [http://localhost:8000/](http://localhost:8000/) to see the website

12. Create an admin or staff

    All users, including administrators (= superuser) or staff, need to be created using the sign up form in the website: http://localhost:8000/signup/

    After your user has been created, you may change it to super administrator by doing so:

    Replace `YOURUSERNAME` with the username you used when signing up.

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

    quit()
    ```

13. What next?

    → If you didn't already, read the introduction to MagiCircles to better understand how the framework works:     [[Getting started with MagiCircles|Home]]

# → Next: Start reading the MagiCircles [[Tutorials]]

## Another issue?

See the list of frequent problems with MagiCircles and how to solve them on [[Frequent problems]].

# Coming back to the project later

After the first install, you don't need to re-do all the steps every time. You just need to:

1. Move back to the folder where the source code is with `cd`
2. Restart your environment:
    - Windows: `workon env`
    - Other: `source env/bin/activate`
3. Restart the server:
    - `python manage.py runserver`
4. If you copy commands from this documentation, make sure you set the environment variables again (see step 2).

I like to change my `~/.bashrc` config to setup aliases to setup the project again, open my editor, and run the server:

```shell
alias pm='python manage.py'
alias idolstory='cd ~/Documents/python/IdolStory/ && source env/bin/activate && export PROJECT=idolstory'
alias idolstoryt='idolstory && emacs idolstory/magicollections.py'
alias idolstoryr='ARR=(`ps aux | \grep python | \grep runserver | \grep IdolStory`); kill ${ARR[1]}; idolstory && pm runserver 0.0.0.0:4000'
```

# More

- Compile localized messages
    ```shell
    python manage.py compilemessages
    ```

- Enable & fill the map with User locations

    ```shell
    python manage.py latlong
    ```

- Force update MagiCircles to the latest commit

    ```shell
    pip install -r requirements.txt --upgrade
    ```

- When you add or modify models

    ```shell
    python manage.py makemigrations
    python manage.py migrate
    ```

    Note: this will generate a migration file. Do not commit the migration file and let the person who will merge to master generate it to avoid conflicts with sequential migrations.

# Commit your changes

When contributing to the project, make sure you follow our guidelines, including our [[Coding style]].

### **How to send your changes for review?**

- If the repository is public, you'll have to create a fork and submit a pull request to have it merged to the main repo's master by the main developer.
- If the repository is private, you can simply create a branch and make a pull request to have it merged to master by the main developer.

If you've never made a pull request, check [GitHub documentation on how to make a pull request](https://docs.github.com/en/pull-requests).

### **Commit messages**

Use the following emojis at the beginning of your commit messages:

- :file_cabinet: After pulling and before restarting, need to run “python manage.py migrate“

- :art: Assets have been updated (images, javascript, etc) so:
    - in dev env: pull the static files repository
    - in prod: S3 assets bucket needs to be updated

- :wrench: Extra manual work needs to be done after pulling (manual migration of some data, …). Details of which should be in commit message.

- :gear: After pulling and before restarting, need to run “python manage.py generate_settings”

- :globe_with_meridians: Translations need to be updated (new terms, modified terms, deleted terms)

- 💔 (For MagiCircles itself or libraries) Backwards incompatible API changes, ie any project that depend on this project will need to either make changes to match the new API or stick to the previous release.

### Database migration files

Applying Migrations and Cleaning Up:
    
1. Check if there are any pending migration files to be generated:

    ```bash
    python manage.py makemigrations
    ```

2. Apply migrations locally to make sure your **local database** is up-to-date:

    ```bash
    python manage.py migrate
    ```

3. Check which migration files are new:
    ```bash
    git status
    ```

4. Delete all the files you've created while working on your changes (replace `XXX` with the name of the new files):

    ```bash
    rm ${PROJECT}/migrations/XXX
    ```

    ⚠️ If you manually updated one of the migration files, that code will be lost when you delete the old migration files. Make sure you copy it somewhere before deleting the files. For example, it can happen [when adding `i_` choices](https://github.com/MagiCircles/MagiCircles/wiki/Save-choices-values-as-integer-rather-than-strings#adding-more-choices-in-the-future).

5. Generate a consolidated, clean migration file:

    ```bash
    python manage.py makemigrations
    ```

    ⚠️ If you had manually updated one of the migration files before, make sure you paste your changes in the new, clean migration file.

6. Since you already applied these migrations before (with the now deleted migration files), you won't be able to apply them again (with the new, clean migration file.) You still need to tell your local code base that the changes were applied. To do that, you need to mark the migration as done without actually applying changes (replace "XXX" with the newly created migration file):

    ```bash
    python manage.py migrate XXX --fake
    ```

# Populate the database with production data

**[ONLY IF THE ISSUE YOU'RE WORKING ON ABSOLUTELY REQUIRES REALISTIC DATA]**

If the website you're contributing to is already launched in production, you may want to consider populating your local database with the data from production to be able to work with realistic data.

To do so, you'll need to ask the system administrator (see about page to see who it is) to run the following command and send you the generated file `dump.py`:

| Project | Commands |
|---------|----------|  
| [New version of School Idol Tomodachi](https://github.com/MagiCircles/SchoolIdolTomodachi/) | n/a |
| [Cinderella Producers](https://github.com/MagiCircles/CinderellaProducers/) | n/a |
| [Bandori Party](https://github.com/MagiCircles/BanGDream/) | ```python manage.py dump_model_data_for_local_import Member Card Event Gacha Song Rerun Item Area Asset Costume Chibi DonationMonth Prize``` |
| [Stardust Run](https://github.com/MagiCircles/StardustRun/) | n/a |
| Maji Love | n/a |
| Revue Starlight | ```python manage.py dump_model_data_for_local_import Staff VoiceActress VoiceActressLink School StageGirl Act Card Memoir StaffConfiguration DonationMonth Prize``` |
| Idol Story | `python manage.py dump_model_data_for_local_import VoiceActress Idol Background Song ALLSTARSCardSkill ALLSTARSCard ALLSTARSCostume ALLSTARSChapter ALLSTARSEpisode ALLSTARSStill`

Once you get the file, run the following command on your local:

```shell
python manage.py shell < dump.py
```

The images will not be downloaded and will still link to the images in production. If you want to show the images from production but still use your local assets for Javascript, CSS, etc, you can edit `${PROJECT}_project/local_settings.py` to add:

```python
UPLOADED_FILES_URL = '//i.DOMAIN/'
```

Replace `DOMAIN` with the production domain, for example `bandori.party` becomes `//i.bandori.party/`.

⚠️ When using this hack, you should never attempt to upload files or images from your local environment, as they won't show up. If what you're working on requires uploads, make sure you comment this line in your local settings.


# Advanced developer

## Log queries or errors

Create or edit the file `${PROJECT}_project/local_settings.py` to add:

```python
# To log all the 500 errors in the terminal:
LOGGING = {
    'disable_existing_loggers': False,
    'version': 1,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
            'level': 'DEBUG',
        },
    },
    'loggers': {
        'django.request': {
            'handlers': ['console'],
            'level': 'DEBUG',
            'propagate': True,
        },
    },
}


# To log all the database queries (useful for optimization):
LOGGING = {
    'disable_existing_loggers': False,
    'version': 1,
    'handlers': {
        'console': {
                        # logging handler that outputs log messages to terminal
            'class': 'logging.StreamHandler',
            'level': 'DEBUG', # message level to be written to console
                    },
            },
    'loggers': {
        '': {
                        # this sets root level logger to log debug and higher level
                                    # logs to console. All other loggers inherit settings from
                                                # root level logger.
            'handlers': ['console'],
            'level': 'DEBUG',
            'propagate': False, # this tells logger to send logging message
                                            # to its parent (will send if set to True)
                                                    },
        'django.db': {
                        # django also has database level logging
                                },
            },
    }
```

## Figure out why a property doesn't work

```python
class Foo:
    @property
    def bar(self):
        return baz()
```

⇩

```python
class Foo:
    @property
    def bar(self):
        try:
            return baz()
        except:
            import traceback
            traceback.print_exc()
```

## Contribute to MagiCircles

You may also want to contribute to MagiCircles while contributing to one of our projects. Here's the recommended way to do so:

1. Clone the MagiCircles repository at the same level as the project you're working on:

    ```
    projects/
    -- SchoolIdolTomodachi/
    -- MagiCircles/
    ```

    ```shell
    cd .. # assuming you're in the project's folder
    git clone https://github.com/MagiCircles/MagiCircles.git
    ```

2. Remove the version installed via `pip`:

    ```shell
    cd - # coming back to the project's folder
    rm -r env/lib/python2.7/site-packages/magi
    ```

3. Add a symbolic link to MagiCircles repository in your project:
+ Unix
    ```shell
    ln -s ../MagiCircles/magi magi
    cd env/lib/python2.7/site-packages/
    ln -s ../../../../../MagiCircles/magi magi
    cd -
    ```
+ Windows
   ```shell
   mklink /d magi [full link from C: to Magicircles\magi]
   ```

## Use MySQL

OS X:

```shell
brew install mysql-client
echo 'export PATH="/usr/local/opt/mysql-client/bin:$PATH"' >> ~/.bashrc
cd /usr/local/opt/mysql-client/include/mysql/ && curl https://raw.githubusercontent.com/jacob5412/MySQL-Medium/main/my_config.h -o my_config.h
cd -
pip install mysql-python
```

Update `${PROJECT}_project/local_settings.py` to use MySQL database. See [[Production Environment]].

# What next?

→ If you didn't already, read the introduction to MagiCircles to better understand how the framework works:     [[Getting started with MagiCircles|Home]]

→ Start reading the MagiCircles [[Tutorials]]