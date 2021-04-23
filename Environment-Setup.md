# Environment Setup

If you wish to contribute to this project please fork and clone this repository and set up your local environment as follows:

## Back-end
 - `cd` into the `back-end` folder and run the `pipenv install` command. This will set up a virtual environment and install all the necessary dependencies listed in the Pipfile.

 - Exit your virtual environment with the ```exit``` command
 - While still in the ```back-end``` folder run the following command to set up your database ```psql -f settings.sql```
   (PostgresQL will return three lines to assure the file executed properly: ```CREATE DATABASE``` ```CREATE ROLE``` ```GRANT```)

 - Edit `back-end/blltn_brd/settings.py` so that the `DATABASES` dictionary looks as follows:

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'blltn_brd',
        'USER': 'blltn_brd_admin',
        'PASSWORD': 'wakawaka',
        'HOST': 'localhost'
    }
}
```
- Create a '.env' file in the same folder as 'settings.py'

- Edit .env so it looks like the following:

```

SECRET_KEY=<PUT YOUR SECRET KEY FROM SETTINGS.PY HERE>
DATABASE_NAME=blltn_brd
DATABASE_USER=blltn_brd_admin
DATABASE_PASSWORD=wakawaka
DATABASE_HOST=localhost
DATABASE_PORT=5432
PY_ENV=development
```
- While in the `blltn_brd` path run the following command to install django environ ```pipenv install django-environ```

- Edit `back-end/blltn_brd/settings.py` with the following at the top:

```

import environ 

env = environ.Env()

environ.Env.read_env()

```
- Edit `back-end/blltn_brd/settings.py` so that the `DATABASES` dictionary looks as follows:

```
SECRET_KEY = env("SECRET_KEY")
DATABASES = {
    'default': {
        'ENGINE': "django.db.backends.postgresql_psycopg2",
        'NAME': env("DATABASE_NAME"),
        'USER': env("DATABASE_USER"),
        'PASSWORD': env("DATABASE_PASSWORD"),
        'HOST': env("DATABASE_HOST"),
        'PORT': env("DATABASE_PORT"),
    }
}

```



## Front-end

 - Install/verify you have NodeJs and NPM
 - `cd` into the `front-end/blltn-brd` folder and run `npm install` to install all necessary dependencies.

