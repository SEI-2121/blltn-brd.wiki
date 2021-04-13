# Environment Setup

If you wish to contribute to this project please fork and clone this repository and set up your local environment as follows:

## Back-end
 - `cd` into the `back-end` folder and run the `pipenv install` command. This will set up a virtual environment and install all the necessary dependencies listed in the Pipfile.

 - Run `pipenv shell` from your CLI to enter your virtual environment and the run the following command ```python3 settings.sql``` to set up 
   your psql database

 - Edit `back-end/blltn_brd/settings.py` so that the `DATABASES` dictionary looks as follows:

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': '<db_name>',
        'USER': '<user_name>',
        'PASSWORD': '<password>',
        'HOST': 'localhost'
    }
}
```

## Front-end

 - Install/verify you have NodeJs and NPM
 - `cd` into the `front-end` folder and run `npm install` to install all necessary dependencies.

