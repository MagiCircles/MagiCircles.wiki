This guide is for developers who would like to contribute to one of the websites made with MagiCircles.

## How to join the team?

1. [Click here](https://discord.gg/mehDTsv) to join our discord server. Follow the instructions.
1. Once you get access to the private group, you will be mentioned in the developers channel. The team will be very happy to have you on board ^_^
1. In the meantime, setup your local environment by following the "Get started" guide below.

Thank you so much for your help!

# Get started

*You will need to follow these steps only the first time you install your local development environment.*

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

2. Setup the project's variables

    Depending on the project you're working on, set up these variables to make sure the rest of the tutorial runs smoothly:

    | Project | Commands |
    |---------|----------|  
    | [New version of School Idol Tomodachi](https://github.com/MagiCircles/SchoolIdolTomodachi/) | ```REPO=SchoolIdolTomodachi; PROJECT=sukutomo``` |
    | [Cinderella Producers](https://github.com/MagiCircles/CinderellaProducers/) | ```REPO=CinderellaProducers; PROJECT=cpro``` |
    | [Bandori Party](https://github.com/MagiCircles/BandoriParty/) | ```REPO=BandoriParty; PROJECT=bang``` |
    | [Stardust Run](https://github.com/MagiCircles/StardustRun/) | ```REPO=StardustRun; PROJECT=stardustrun``` |

3. Clone the repository

    ```shell
    git clone https://github.com/MagiCircles/$REPO.git
    cd $REPO
    ```

    You can also use the [GitHub desktop client](https://desktop.github.com/) if you're not too familiar with Git.

4. Create a virtual environment to isolate the package dependencies locally

    - Any unix / linux system:

      ```shell
      virtualenv env
      source env/bin/activate
      ```

    - Windows:

      ```shell
      pip install virtualenvwrapper-win
      mkvirtualenv env
      workon env
      ```

5. Install packages (including [MagiCircles](https://github.com/SchoolIdolTomodachi/MagiCircles))

    ```shell
    pip install --upgrade setuptools
    pip install -r requirements.txt
    ```

6. Create tables, initialize database (sqlite3)

    ```shell
    python manage.py migrate
    ```

7. Get the static files

    ```shell
    git clone https://github.com/MagiCircles/$REPO-Static.git
    mv $REPO-Static $PROJECT/static
    ```

8. Generate the generated settings and CSS

    ```shell
    python manage.py generate_settings # this is optional for some websites
    python manage.py generate_css
    ```

9. Download front-end dependencies

    ```shell
    npm install -g bower
    bower install
    ```

10. Launch the server

    ```shell
    python manage.py runserver
    ```

11. Open your browser to [http://localhost:8000/](http://localhost:8000/) to see the website

12. Create an admin or staff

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

    quit()
    ```

13. What next?

    [[Getting started with MagiCircles]]

## Another issue?

See the list of frequent problems with MagiCircles and how to solve them [here](https://github.com/MagiCircles/MagiCircles/blob/MagiCircles2/README.md#frequent-problems).

# Coming back to the project later

After the first install, you don't need to re-do all the steps every time. You just need to:

1. Move back to the folder where the source code is with `cd`
2. Restart your environment:
    - Windows: `workon env`
    - Other: `source env/bin/activate`
3. Restart the server:
    - `python manage.py runserver`

# More

- Compile localized messages
    ```shell
    python manage.py compilemessages
    ```

- Fill the map with users locations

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

# Advanced developer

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
    git clone -b MagiCircles2 https://github.com/MagiCircles/MagiCircles.git
    ```

2. Remove the version installed via `pip`:

    ```shell
    cd - # coming back to the project's folder
    rm -r env/lib/python2.7/site-packages/magi
    ```

3. Add a symbolic link to MagiCircles repository in your project:

    ```shell
    ln -s ../MagiCircles/magi magi
    ```