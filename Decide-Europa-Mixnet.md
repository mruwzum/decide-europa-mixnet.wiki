# Wiki de Decide-Europa-Mixnet
### Estructura del repositorio
Este repositorio es un fork de decide-Europa, del cual hemos creado Decide-Europa-Mixnet en este se encuentran todos los miembros del equipo de Mixnet. La coordinación del grupo se llevará a cabo en el grupo de Whatsapp del equipo.
Dentro de Decide-Europa-Mixnet se ha creado un entorno virtual para hacer nuestras pruebas con la finalidad de estar aislados.

## Gestion del código
### Objetivo del documento:
Este documento se crea con la finalidad de establecer la forma en la que se gestionará el código en el repositorio de Decide-Europa-Mixnet.

### Normas de los commits
* Los commits contendran una etiqueta en el título que describirá el tipo de cambio que se ha realizado, estos estados han sido obtenidos de http://udacity.github.io/git-styleguide/
> * **Feat:** Una nueva caracteristica.
> * **Fix:** Se soluciono un bug.
> * **Docs:** Se realizaron cambios en la documentacion.
> * **Style:** Se aplico formato, comas y puntos faltantes, etc; Sin cambios en el codigo.
> * **Refactor:** Refactorizacion del codigo en produccion.
> * **Test:** Se añadieron pruebas, refactorizacion de pruebas; Sin cambios en el codigo.
> * **Chore:** Actualizacion de tareas de build, configuracion del admin. de paquetes; Sin cambios en el codigo.

* Los commits deben de tener un título descriptivo y además adjuntar una breve descripción con el cambio que se ha añadido. Si el commit realizado arregla una funcionalidad anteriormente creada, el título del commit deberá ser el mismo pero con un identificador númerico.
Por ejemplo si se ha subido el archivo zkp.py al repositorio con el commit "pruebas de cero conocimiento", la siguiente versión de deberá ser "pruebas de cero conocimiento **1**". De esta manera se podrá localizar con facilidad la versión del código. 

* Al realizar un commit, el miembro del equipo que lo realice debe asegurarse de que el código que va a subir funciona y compila sin errores. Si un miembro del equipo sube un código con errores debe ser el que arregle esa parte del código.

* En el caso de haber un merge se deberá de poner en contacto con el miembro que ha tenido el conflicto para llegar a un acuerdo. Si no se llegara a una conclusión se dialogaría con el jefe del proyecto. 

***

## Gestión de las _issues_
### Etiquetado de las _issues_
* Se deberá incluir una de las siguientes etiquetas proporcionadas por git a la hora de crear una incidencia con la finalidad de localizar rápidamente de que error se trata.
> * **Bug:** La incidencia describe un fallo de programación en el software.
> * **Duplicate:** Ya existe otra incidencia que describe los mismo que esta.
> * **Enhancement:** Una solicitud de mejora en el software.
> * **Help wanted:** Esta incidencia describe una petición de ayuda.
> * **Invalid:** Esta incidencia es incorrecta, refleja una petición que no tiene sentido.
> * **Question:** Esta incidencia describe una pregunta a responder para el equipo de desarrollo.
> * **Wontfix:** Esta incidencia no tiene solución posible. Se emplea cuando se describe como incidencia un comportamiento que parece ser defectuoso, pero que en realidad es una funcionalidad. También se puede emplear para una incidencia que describe un problema, para la que no existe solución posible. Hay que tener una buena razón para etiquetar una incidencia de esta manera.

* Se ha establecido unos niveles de prioridades de las incidencias según la urgencia a resolver estas para el correcto funcionamiento del proyecto:
> * **Low** Problema leve, resolverlo cuando las _issues_ de más rango esten resueltas. Por ejemplo fallos de visualización, faltas de ortografía etc.
> * **Medium** Problema que afecta a la funcionalidad de la aplicación pero con el cual la aplicación sigue funcionando.
> * **High** Problema que afecta a gran parte de las funcionalidades creadas. Arreglar con la mayor rapidez posible. 
> * **Critical** Problema que rompe las funcionalidades del proyecto. Arreglar con urgencia. Todo el equipo se deberá de poner a trabajar para arreglar este tipo de _issues_

* Cuando un miembro del equipo crea una issue deberá de reflejarla en la pestaña de 'Projects' de github (https://github.com/mruwzum/decide-europa-mixnet/projects/1) de esta manera todos los miembros del equipo sabrán issues se deben arreglar y en el estado que están: 
> * **To do:** En esta columna se escribirán las _issues_ a realizar
> * **In progress:** En esta columna se escribirán las _isues_ en las que se está trabajando en este momento
> * **Revision:** En esta columna se escribirán las _issues_ que están siendo revisadas.
> * **Done:** En esta columna se escribiran las _issues_ finalizadas.

***

Toda la información de como se realizarán los pull request se encuentra en la wiki de Decide-Europa.


