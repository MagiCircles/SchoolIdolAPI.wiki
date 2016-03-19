Our project is **open-source** and open for contributions. We would be more than happy to accept your **pull-requests** on GitHub.

The website has been made using [Django](https://docs.djangoproject.com/), the facemash has been made using [Pyramid](http://www.pylonsproject.org/), and the public API has been made using [Django-Rest-Framework](http://www.django-rest-framework.org/), so in Python 2. We also use [LESS CSS](http://lesscss.org/), [Bootstrap](http://getbootstrap.com/), [JQuery](http://jquery.com/) and [Bower](http://bower.io/) for the front-end of the website.

If you wish to contribute but you don't know what to do, feel free to [browse tasks that are ready to be implemented](https://waffle.io/schoolidoltomodachi/schoolidolapi): [![Stories in Ready](https://badge.waffle.io/schoolidoltomodachi/schoolidolapi.png?label=ready&title=Ready)](https://waffle.io/schoolidoltomodachi/schoolidolapi)

<small>Main contributors are [db0](http://github.com/db0company/) and [Lamagicien](http://github.com/Engil/).</small>

## School Idol Contest

### Repository

[SchoolIdolTomodachi/SchoolIdolContest](https://github.com/SchoolIdolTomodachi/SchoolIdolContest)

### Contributors Guide

See [School Idol Contest repo README](https://github.com/SchoolIdolTomodachi/SchoolIdolContest#readme)

## School Idol Tomodachi Website & API

### Repository

[SchoolIdolTomodachi/SchoolIdolAPI](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI)

### Contributors Guide
#### Install the 1st time

```shell
# Install pre-requirements
# Debian, Ubuntu, and variants
apt-get install libpython-dev libffi-dev python-virtualenv libmysqlclient-dev nodejs
# Arch
pacman -S libffi python-virtualenv libmysqlclient nodejs

# Clone the repo
git clone https://github.com/SchoolIdolTomodachi/SchoolIdolAPI.git
cd SchoolIdolAPI

# Create a virtualenv to isolate the package dependencies locally
virtualenv env
source env/bin/activate

# Install packages, no need to be root
pip install -r requirements.txt

# Create tables, initialize database
python manage.py migrate

# Fill database with cards
python manage.py importcards noimages
# The `noimages` option will prevent downloading all the images, which may take hours.
# You can omit this option if what you're doing requires images.

# Compile localized messages
python manage.py compilemessages

# Download front-end dependencies
npm install -g bower less
bower install

# Compile LESS to CSS
lessc -x web/static/less/style.less web/static/css/style.css

# Launch the server
python manage.py runserver

# Then open your browser to http://localhost:8000 to see the website
```

#### Anytime

##### Reactivate the environment
```shell
source env/bin/activate
```

##### Launch the server

```shell
python manage.py runserver
```
If you want it to be externally visible, add an extra argument `0.0.0.0:8000`.

No need to restart it to see your modifications, the server reloads itself automatically.

##### Whenever you change the models

```shell
python manage.py makemigrations
python manage.py migrate
```

##### Whenever you add messages that should be translated

Generate terms:
```shell
python manage.py makemessages -l ja --ignore=env/* --ignore=schoolidolapi/settings.py --ignore=api/models_languages.py --ignore=web/templates/registration/*
```

Then go to [POEditor](https://poeditor.com/projects/view?id=29518) and import the tems. When the new terms are translated in all languages, generate the new files and put them in the repo. Either manually or using the [POEditor integration](https://poeditor.com/github/projects).

Compile all languages
```shell
python manage.py compilemessages
```

#### Go further

- More commands available to manage your instance of the website: [[Django Commands]]
- Configure your instance of the website: [[Django Configuration]]

