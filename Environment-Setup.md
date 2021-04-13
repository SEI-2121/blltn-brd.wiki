# If you wish to contribute to this project please fork and clone this repository and set up your local environment as follows:

## For the Backend:
 - ```cd``` into the ```back-end``` folder
 - Run the ```pipenv install``` command from your CLI. This will set up a virtual environment and install all necessary dependencies listed in 
   the ```Pipfile```.

 - Run ```pipenv``` from your CLI to enter your virtual environment and the run the following command ```python3 settings.sql``` to set up 
   your psql database


Edit ```blltn-brd/back-end/blltn_brd/settings.py``` so that the DATABASE dictionary looks as follows:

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

## For the Frontend:

 - Install/verify you have NodeJs and NPM
 - ```cd``` into the ```front-end``` folder
 - Run ```npm install``` from your CLI to install all necessary dependencies listed in the ```package.json``` file.

