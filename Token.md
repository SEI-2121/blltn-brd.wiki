create a super user

`python manage.py createsuperuser`

login with the superuser credentials you just created on the aforementioned step at the path /login/

you will then receive a token, store that token in local storage ie xxx=<the token>

you will need to use that token to crud projects 

 in the local host it will look similar to this=>
 http POST http://127.0.0.1:8000/projects/  project_name="<name>" (follow suit for other fields) Authentication: Bearer <TOKEN>

the token needs to be added to the requests




