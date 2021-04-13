# If you wish to contribute to this project please fork and clone this repository and set up your local environment as follows:

## For the Backend:

Install/verify you have Python version 3.9

create a virtual environment with ```pipenv install```

install necessary dependencies:
 ```pipenv install django psycopg2-binary django-cors-headers```

you will then need to add
 ```django```, ```psycopg2-binary```, & ```django-cors-headers``` to your ```INSTALLED_APPS``` in the settings.py file of your Django project.


enter you Postgres CLI with the ```psql``` command 
 - CREATE DATABASE <db_name>;
 - CREATE USER <user_name> WITH PASSWORD <password>;
 - GRANT ALL PRIVILEGES ON DATABASE <db_name> TO <user_name>;

Edit blltn-brd/back-end/blltn_brd/settings.py so that the DATABASE dictionary looks as follows:

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': '<db_name>',
        'USER': '<user_name>n',
        'PASSWORD': '<password>',
        'HOST': 'localhost'
    }
}

## For the Frontend:

Install/verify you have NodeJs and NPM

Install the following dependencies:
   ```npm install react react-dom react-router```
