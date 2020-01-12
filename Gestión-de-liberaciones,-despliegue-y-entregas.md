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
