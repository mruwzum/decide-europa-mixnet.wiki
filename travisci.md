
La idea es despreocuparnos de la ejecución manual de las pruebas y que haya un sistema automatizado ejecutándolas de manera periódica o ante ciertos eventos clave. Integrado dentro de un sistema que genere las builds de nuestro proyecto, conformaría un entorno de Integración Continua.


Travis CI es muy sencillo de configurar. Para empezar, no hay más que entrar en su web con las credenciales de GitHub, darle al botón “+” (Add New Repository) y seleccionar los repositorios que queremos empezar a activar del listado de repositorios públicos.

Una vez activado, si hacemos click en el símbolo de llave inglesa junto al interruptor, accederemos a los Settings del repositorio en Travis.

Para la creación del proceso automatizado con [Travis.ci](https://travis-ci.com/), hemos vinculado nuestro repositorio de Github y hemos 
añadido el siguiente archivo de configuración:

```
language: python
python:
- "3.6"
env:
- DJANGO=2.0 DB=postgres
before_install:
- cd decide
install:
- pip install -r ../requirements.txt
script:
 - cd mixnet
 - python3 zkp.py
 - cd ..
services:
  - postgresql
addons:
  postgresql: "9.6"
global:
  - PGPORT=5432
before_script:
 - cd .. cp local_settings.travis.py local_settings.py
 - cd decide
 - psql -c "create user decide with password 'decide'"
 - psql -c "create database decide owner decide"
 - python3 manage.py migrate
```
Este archivo indica a Travis que el lenguaje a usar es Python3.6, y configura el entorno de Django además de instalar todas las dependencias necesarias para el correcto despliegue y ejecución de nuestro proyecto.

Al terminar de configurar el proyecto, crea un usuario Postgres llamado Decide, que gestiona la base de datos Decide y migra los datos de prueba del proyecto.

Travis está configurado para que en cada push de nuestro proyecto en la rama Master realice un despliegue nuevo.