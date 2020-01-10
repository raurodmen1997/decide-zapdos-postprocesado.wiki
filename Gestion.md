# Gestion de Incidencias

Las incidencias, tanto internas como externas, se crean con el consentimiento y en reunión presencial u online de
todos los miembros del equipo.
Solo si se produce contratiempos a la hora de elaborar una reunión y urge la creación de una incidencia se creará sin
necesidad de reunión, aun así esta decisión tendrá que ser notificada anteriormente a todo el grupo por medio de 
mensajería online.

Las incidencias externas se elaboran en reuniones periódicas, reuniendo todas las que han surgido entre reunión y reunión y,
siguiendo los pasos comentados anteriormente, se completa su creación siguiendo el procedimiento que el equipo ha considerado competente.

Las incidencias internas se elaboran de la misma forma, solo que son mas susceptibles a ser creadas sin una reunión.

Las incidencias son etiquetadas de la siguiente forma, con el fin de identificar fácilmente que hay que hacer en cada una:

- **[Bug]** : Establece que algo no esta funcionando correctamente, ya sea por un motivo desconocido o por algo ya sabido de antemano.
- **[Documentation]** : Establece la necesidad de modificar o crear una documentación ajena al código, en la gran mayoría de las veces
			necesaria para que el proyecto pueda ser correctamente aleccionado.
- **[Duplicate]** : Establece que una incidencia es redundante y ya existía otra igual anteriormente.
- **[Feature]** : Establece la implementación de una característica o funcionalidad en el proyecto.
- **[Test]** : Establece la implementación de tests de diferente índole relacionados con una o varias funcionalidades del proyecto.
- **[Help Wanted]** : Establece que se necesita ayuda de alguien mas del equipo o de alguien ajeno a este para finalizar la incidencia pertinente.
- **[Invalid]** : Establece que una incidencia puede ser innecesaria o que su creación a sido errada, y por lo tanto es necesario
		que se ignore y/o elimine.
- **[Question]** : Establece la necesidad de añadir información extra a la incidencia con el fin de evitar dudas o ambigüedades.
- **[Wont Fix]** : Establece que una incidencia, normalmente marcada con 'Bug', debe ser considerada como "inarreglable", ya
		sea por falta de conocimientos y/o incapacidad de encontrar solución con ayuda externa, o cuya
		solución puede llevar demasiado tiempo y esfuerzo, y es preferible buscar una alternativa.

Todos los commits realizados en el proyecto decide deberán seguir un formato acordado por consenso entre los miembros del grupo. Debe cumplir con la siguiente plantilla:

> **[TAG] - [#NN] - TITULO**   
> **Cuerpo**  
  
TAGS: FEAT, FIX, TEST, DOC, SYTLE, REFACTOR, REVIEW  
\#NN: numero de la incidencia (issue) que se trata en este commit  
TITULO en mayúsculas de no mas de 50 caracteres  
Cuerpo es opcional para explicar por que o como se ha realizado algo del commit. No mas de 72 caracteres.  

Esta plantilla es utilizada en todos los commit y el propio repositorio, junto con las herramientas de Github, esta preparado
para comparar tanto el TAG como el numero de incidencia del commit con el resto de incidencias, con el fin de que todo este enlazado.

Además, las incidencias están agrupadas en función de su estado de progreso, dividiéndose en:

- **To do**: Incluye toda incidencia que aun esta pendiente de asignación y/o aun no se ha trabajo en ella.
- **In progress**: Incluye toda incidencia que posee trabajo detrás pero que aun no se ha terminado.
- **To Review**: Incluye aquellos pull-request en los que es necesario la elaboración de una review antes de hacer el 'merge'.
- **Reviewed**: Incluye aquellos pull-request que han recibido todas las reviews necesarias.
- **Done**: Incluye toda incidencia resuelta.

Con respecto al tema de las reviews, el procedimiento a seguir si la incidencia consiste en la elaboración de un pull-request
es la siguiente:

- Una vez pedido un pull-request el jefe de proyecto asigna a un par de integrantes
(que no sean los mismo que han creado el pull-request) para comprobar que ese pull-request
contiene una feat funcional acompañada de sus tests y para resolver posibles conflictos derivados del merge entre ramas.

- Estos “tester” comentaran el pull-request dando su aprobación o rechazo sobre dicho pull-request.
Estos comentarios deberán tener una fecha de publicación anterior a la ejecución del pull para demostrar
que se ha seguido el procedimiento de forma fiable. Al realizar un comentario como “tester” uno se responsabiliza,
junto con el creador del pull-request, de todos los problemas que pueda causar dicho merge.

- Por último, el creador del pull-request podrá ejecutar el pull una vez vea que todos los “testers” le han dado
el visto bueno.

------
A continuación se mostrarán enlaces a distintas incidencias en las que se han seguido lo anterior explicado:

- Incidencia general de una Feature: https://github.com/raurodmen1997/decide/issues/9
- Incidencia de un commit: https://github.com/raurodmen1997/decide/commit/ad5cd6b0311c635cb878e72ea8a25491ad45eee7
- Incidencia de un pull-request: https://github.com/raurodmen1997/decide/pull/18

# Gestión de liberaciones, despliegue y entregas

Lo primero en la gestión de desplegables a implementar seria la utilización de Heroku, un proveedor de plataforma como servicio (PaaS) con la que podremos desplegar de forma sencilla nuestra aplicación. Crear una aplicación es prácticamente automático y requiere mucha complejidad.

Una vez este la aplicación preparada en Heroku será necesario modificar el "Procfile" para configurar los parámetros
que Heroku necesita para iniciar la aplicación. También es necesario modificar el "requirements.txt" para especificar que
versiónes utilizar.  
  
          Procfile:   
           
          % prepara el repositorio para su despliegue.     
          release: sh -c 'cd decide && python manage.py migrate'     
          % especifica el comando para lanzar Decide     
          web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'   
          
          Requirements.txt:        
        
          Django==2.0        
          django-heroku        
          gunicorn        
          pycryptodome==3.6.6        
          djangorestframework==3.7.7        
          django-cors-headers==2.1.0        
          requests==2.18.4        
          django-filter==1.1.0        
          psycopg2==2.8.4        
          django-rest-swagger==2.2.0        
          coverage==4.5.2        
          django-nose==1.4.6        
          jsonnet==0.12.1        

Una vez configurado se realizara el siguiente comando para aplicar los cambios.     
`git push heroku master`          

Para la automatización de los despliegue se utilizara Travis CI. Esta herramienta permite configurar el despliegue de
Heroku. Pero para ello sera necesario modificar el archivo ".travis.yml" de forma pertinente para que Travis conozca
los datos necesario para que Heroku pueda desplegar la aplicación.    

          dist: xenial     
          services:      
             - postgresql      
          addons:      
          postgresql: '9.4'      
          before_script:     
             - psql -U postgres -c "create user decide password 'decide'"         
             - psql -U postgres -c "create database test_decide owner decide"      
             - psql -U postgres -c "ALTER USER decide CREATEDB"        
          language: python       
          python:        
             - '3.6'     
          install:       
             - pip install -r requirements.txt       
             - pip install codacy-coverage         
          script:    
             - cd decide     
             - cp travis_local_settings.py local_settings.py      
             - coverage run --branch --source=. ./manage.py test postproc --keepdb     
             - coverage xml      
             - python-codacy-coverage -r coverage.xml      
             - rm local_settings.py      
          deploy:       
             provider: heroku     
             skip_cleanup: true      
             app: decide-post-proc-1920      
             strategy: git     
             api_key:     
                secure: k4S1s9iyFqnsz2CiNR0NAQqNC9TSGJPajMq9jbTK2EEn7E5Y9idO5MbxKAxqkxj918KSggPRdtuH4w079Snwq...

	
Cada vez que se realiza un Pull-Request Travis se encarga de analizarlo y comprobar que dicha rama de la cual se quiere
hacer el Pull-Request no tiene fallos y, al mismo tiempo, comprobar que el master no va a dar fallos 
provocados por el merge. Ademas de Travis CI es necesario la aprobación de varios miembros del equipo que se encargaran
de que el código a implantar en el master no posea fallas provocados por el proceso de resolución de conflictos de Git,
fallas que, a pesar de no provocar errores en un principio, pueden causar a desaparición de partes de código o test dando
como resultado la perdida de trabajo del resto del equipo.

Por ultimo los despliegues pasaran por Codacy, una herramienta de eficiencia de código, con el que podemos comprobar que
nuestro código cumple varios requisitos, ajenos al correcto funcionamiento, con los que guiarnos para mejorar la limpieza
y seguridad de nuestro código.

Las entregas son producidas siempre que se hayan cumplido los requisitos siguientes, correspondientes a los puntos anteriores:

- Toda funcionalidad debe ir acompañada de sus tests correspondientes y éstos deben dar el OK antes de poder considerar una issue de [TEST] como terminada.

- Los tests deben abarcar casos de prueba comunes y extremos. El número de tests por funcionalidad debe ser el necesario para asegurar una cobertura del 85% de la funcionalidad y nunca debe ser menor de 3.

- Para facilitar la legibilidad, se recomienda añadir un breve comentario explicativo al principio de cada test.
