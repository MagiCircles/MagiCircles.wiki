This guide is for developers who would like to contribute to one of the websites made with MagiCircles.

Get Started
-----------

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

2. Open a terminal (command line prompt)

    Depending on the project you're working on, set up these variables to make sure the rest of the tutorial runs smoothly:

    | Project | Commands |
    |---------|----------|  
    | [New version of School Idol Tomodachi](https://github.com/MagiCircles/SchoolIdolTomodachi/) | ```REPO=SchoolIdolTomodachi; PROJECT=sukutomo``` |
    | [Cinderella Producers](https://github.com/MagiCircles/CinderellaProducers/) | ```REPO=CinderellaProducers; PROJECT=cpro``` |
    | [Bandori Party](https://github.com/MagiCircles/BandoriParty/) | ```REPO=BandoriParty; PROJECT=bang``` |
    | [Stardust Run](https://github.com/MagiCircles/StardustRun/) | ```REPO=StardustRun; PROJECT= stardustrun``` |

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

    Common issues:

    - Fail to install MySQL → open the `requirements.txt` file and remove the line for the `MySQL-python` dependency. We don't need it for development anyway (only for production).

6. Create tables, initialize database (sqlite3)

    ```shell
    python manage.py migrate
    ```

7. Generate the generated settings

    ```shell
    python manage.py generate_settings
    ```

8. Get the static files

    ```shell
    git clone https://github.com/MagiCircles/$REPO-Static.git
    mv $REPO-Static $PROJECT/static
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

## More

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

## Another issue?

See the list of frequent problems with MagiCircles and how to solve them [here](https://github.com/MagiCircles/MagiCircles/blob/MagiCircles2/README.md#frequent-problems).