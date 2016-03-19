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

#### Configure

To use your own configuration values, create a file `schoolidolapi/local_settings.py` and never commit it to the repo.

You may need to override those values:

###### In a production environment

```python
# Production Basics
SECRET_KEY = 'random generated string to change in production'
TRANSFER_CODE_SECRET_KEY = 'random generated string used to encrypt transfer codes'
DEBUG = False
TEMPLATE_DEBUG = False
ALLOWED_HOSTS = ['schoolido.lu']

# Production S3 (file storage)
DEFAULT_FILE_STORAGE = 'storages.backends.s3boto.S3BotoStorage'
AWS_ACCESS_KEY_ID = ''
AWS_SECRET_ACCESS_KEY = ''
AWS_STORAGE_BUCKET_NAME = 'schoolido.lu-assets'
IMAGES_HOSTING_PATH = 'http://s3-ap-northeast-1.amazonaws.com/schoolido.lu-assets/'

# Production SES (emails)
EMAIL_BACKEND = 'django_ses.SESBackend'
AWS_SES_REGION_NAME = 'us-east-1'
AWS_SES_REGION_ENDPOINT = 'email.us-east-1.amazonaws.com'
AWS_SES_RETURN_PATH = 'contact@schoolido.lu'
AWS_PASSWORD_EMAIL = 'password@schoolido.lu'

# Shrink images using tinypng API
TINYPNG_API_KEY = ''

# Use MySQL database (and not sqlite by default)
DATABASES = {
    'default': {
                    'ENGINE': 'django.db.backends.mysql',
                    'NAME': 'schoolidolu',
                    'OPTIONS': {'charset': 'utf8mb4'},
                    'USER': 'root',
                    'PASSWORD': '',
                    'HOST': 'localhost',
                    'PORT': '3306',
                }
}
```

###### In a testing environment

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
```


# Commands

### Commands to import games data from various websites

See all the sources used here: http://schoolido.lu/about/

Command line arguments available in almost all import scripts:

- `local` Use local files instead of dowloading web pages (for development only)
- `redownload` Will download the images (or details pages such as idols descriptions), even when they already have been downloaded and set in the database
- `noimages` Do not download the images

All import commands when they succeed also update the raw information 

##### Initial basic import

```shell
python manage.py importcards
```

Will call some of the commands below: importcards_stats, import_jp_events, import_en_events, import_idols and import_songs

Extra command line arguments:
- `delete` Delete all cards, idols, songs and events

##### Import Cards stats

```shell
python manage.py importcardstats
```

- Will import cards with their ids, rarity, attribute, is_promo, promo_item, is_special, hp, all statistics (smile, pure, cool for minimum, non-idolized maximum (set to 0 for N and promos) and idolized maximum), skill, skill_details (special cards only), center_skill, idol, event
- Will create events objects if they don't exist, with just the English + Japanese name
- Will create idols objects if they don't exist, with just the name of the idol
- _Local file_: `decaf.html`

##### Import Japanese events information

```shell
python manage.py import_jp_events
```

- Will import events with their beginning, end, t1 points + rank, t2 points + rank, note, Japanese image
- _Local file_: `events.html`

##### Import English events information (+ set japan_only to False for worldwide available cards)

```shell
python manage.py import_en_events
```

- Will set cards as worldwide available if they appear in the list of cards
- Will import English events with their beginning, end, t1 points + rank, t2 points + rank
- __Note__: English banners currently can't be imported from any known website and are uploaded manually in production
- __Note__: English and Japanese events info are stored in the same event object
- _Local file_: `eventsEN.html`

##### Import idols

```shell
python manage.py import_idols
```

- Will update the idols objects with the raw information specified in `raw_information` in `api/raw.py`
- Will import idols trivia info (see full object in `api/models.py`)
- Will save translated collection in cards for each idol.
- __Local file__: None. Will not import idols trivia and translated collection when specified.

##### Import songs

```shell
python manage.py import_songs
```

- Will create objects for each songs with all their info (see full object in `api/models.py`)
- Will save the event in the same order than the beginning of each event, skipping medleys and score matches
- Will call the iTunes API to find a preview of the song (set to 0 when not found, `redownload` to retry)
- Will import song images
- __Local file__: `songs.html`

##### Import not documented
   
-     import_icons
-     import_transparent
-     import_transparent_images
-     import_video_stories
-     import_wikia
-     importcards_japanese

### Commands related to the site itself

##### Fill the database with users' location

To show locations on the map at `/map/` (http://schoolido.lu/map/)

```shell
python manage.py latlong
```

Extra command line arguments:
- `reload` will force reload all the locations in the database, even the ones already in. This is not recommended since OpenStreetMap has service restrictions.

##### Delete a user

Will delete a user, their accounts, the owned cards of their accounts, their activities, their event participations, and everything else associated with that user.

```shell
python manage.py deleteuser
```

##### Generate cached data to use in the website

###### Database cache

```shell
python manage.py update_cached_objects
```

- Update total number of cards owner and people who have the card in their wishlist inside each card object
- Update ranking positions of each card compared to each others (best of each attribute)

###### Settings cache

```shell
python manage.py generate_settings
```

- Total donators, current contest, ages of users, cards statistics

###### In production, should be in a crontab together:

```
python manage.py update_cached_objects && python manage.py generate_settings
```

##### Get the list of usernames for a given email address

```shell
python manage.py getusername deby@schoolido.lu
```

##### Commands not documented

-     importcontest
-     importvotes
-     migrate_activities
-     migratelinks
-     verifyuser
