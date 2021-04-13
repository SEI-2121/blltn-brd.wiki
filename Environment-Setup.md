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

## Front-end

 - Install/verify you have NodeJs and NPM
 - `cd` into the `front-end` folder and run `npm install` to install all necessary dependencies.

