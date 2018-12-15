Heroku en un servicio similar a Travis, vinculándolo con Github podemos crear un pipeline de automatización que en cada commit detectado de nuestro proyecto, cree un nuevo desplegable.

Para ello, debemos configurar nuestro proyecto como se indica en la siguiente[ guía](https://devcenter.heroku.com/articles/django-app-configuration), además de desactivar los "static assets de Django" como se indica en esta otra[ guía](https://devcenter.heroku.com/articles/django-assets) o con el comando ```heroku config:set DISABLE_COLLECTSTATIC=1```.

* Para crear nuevas aplicaciones en heroku usaremos:

    ```heroku create "app name"```

* Añadiendo un nuevo remote para nuestra app:

    ```heroku git:remote -a "app name"```

*  Preparamos el repositorio para su despliegue. 

    ```release: sh -c 'cd decide && python manage.py migrate'```

* Especificamos el comando para lanzar Decide:

    ```web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'```

* Una vez tenemos una rama remota asociada a heroku, podemos hacer push a esta rama para que se considere una release:

    ```git push heroku master```

* El último paso es conectarnos a heroku y crear un super usuario para las votaciones:

    ```heroku run  -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"```


Heroku, una vez recibido el commit, hará la instalación de las dependencias, detectará la base de datos Postfix y la configurará automáticamente.





Refs.: [Heroku getting started with python](https://devcenter.heroku.com/articles/getting-started-with-python)

