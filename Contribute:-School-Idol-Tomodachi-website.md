If you wish to contribute but you don't know what to do, feel free to [browse tasks that are ready to be implemented](https://waffle.io/schoolidoltomodachi/schoolidolapi): [![Stories in Ready](https://badge.waffle.io/schoolidoltomodachi/schoolidolapi.png?label=ready&title=Ready)](https://waffle.io/schoolidoltomodachi/schoolidolapi)

### Repository

[SchoolIdolTomodachi/SchoolIdolAPI](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI)

This repository contains the sources of:
- [School Idol Tomodachi website](http://schoolido.lu/)
- [School Idol API](http://schoolido.lu/api/)
- [School Idol Contest](http://schoolido.lu/contest/)

_See [[the contributors guide|Contribute]] for the other projects._

## Getting started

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

# Fill database with data from the prod site
python manage.py quickupdate idols
python manage.py quickupdate events
python manage.py quickupdate songs
python manage.py quickupdate cards
python manage.py update_cards_join_cache

# Generate the generated settings
python manage.py generate_settings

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

## Create your own page

Want to provide a LP manager, a random idol of the day, a custom card game, an event manager, a cards generator, ...? We accept anything related to LoveLive! that corresponds to what people would expect in our website :)

It's very easy to create your own page, and don't forget that you can [[Contact us]] and we will always be happy to help you and talk to you about your ideas or how you can help~

_In this example let's say we can't to create a page that shows all the URs. That's dumb, it's just an example._

1. Open the file `web/urls.py` and add the URL of your page

```python
    url(r'^listofurs[/]+$', views.listofurs, name='listofurs')
```

2. Open the file `web/views.py` and scroll to the end of the file. Create a new function that will handle the logic and database interactions of your new page.

```python
def listofurs(request):
    return render(request, 'listofurs.html')
```

3. Create a new file `web/templates/listofurs.html`:

```html
{% extends "base.html" %}
{% load i18n %}

{% block title %}{% trans 'List of URs' %}{% endblock %}

{% block content %}
<p>Hello world</p>
{% endblock %}
```

#### Go further

- More commands available to manage your instance of the website: [[Django Commands]]
- Configure your instance of the website: [[Django Configuration]]

