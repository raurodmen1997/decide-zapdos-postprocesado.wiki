## Preparativos

Para el desarrollo de este proyecto, todos los integrantes del equipo han usado una máquina virtual de Ubuntu ya que hemos visto que era una manera más cómoda a la hora de trabajar puesto que tiene una mayor compatibilidad con las tecnologías usadas. 
Para ello, han utilizado la versión 6.0.12 de VirtualBox la cual se puede encontrar [aquí](https://www.virtualbox.org/) y la imagen de Ubuntu que podemos obtener desde [aquí](https://ubuntu.com/download/desktop).

Una vez ejecutada la máquina virtual y montada la imagen de Ubuntu, dentro de la máquina virtual hemos usado:
- Visual Studio Code como nuestro IDE, el cual se puede instalar ejecutando el comando **sudo snap install code --classic** desde la terminal. Más información [aquí](https://code.visualstudio.com/).
- Python 3.6.9, necesario ya que es el lenguaje de programación sobre el que se base el proyecto de decide (puede obtener más información [aquí])(https://www.python.org/)
- Django 2.0, como nuestro framework de desarrollo (puede obtener más información [aquí])(https://www.djangoproject.com/)
- PostgresSQL 10.10 como base de datos (puede obtener más información [aquí](https://www.postgresql.org/)). Para instalarlo tendremos que ejecutar el comando **sudo apt-get install postgresql**.

Una vez tengamos estas tecnologías en funcionamiento, podremos pasar al siguiente paso donde hablaremos de la instalación de **decide** en nuestros dispositivos.

## Instalación
Para la correcta instalación de decide, deberemos realizar los siguientes pasos:

> **Nota:** Si queremos aislar un poco más los recursos utilizados para la instalación de decide del sistema principal, Tenemos la opción de usar un entorno virtual en python. Para ello, tendremos que ejucutar el comando **sudo apt-get install python-virtualenv** dentro de la terminal. Una vez instalado el paquete procederemos a crear el entorno virtual mediante el comando **python3 -m venv "NOMBRE DEL ENTORNO"** para posteriormente activarlo mediante el comando **source bin/activate** dentro de la carpeta que se haya creado al ejecutar el comando de creación del entorno, la cual tendrá el mismo nombre que nosotros le hayamos puesto al entorno.

1. Instalar todos los paquetes necesarios para el correcto funcionamiento de decide. Para ello, desde la carpeta donde se encuentre el fichero **requirements.txt**, deberemos ejecutar en la términal, el comando **pip3 install -r requirements.txt**. Si no tenemos ningun problema durante la instalación, tendremos todos los paquetes necesarios y podremos pasar al siguiente paso.

2. Lo siguiente que debemos hacer es configurar nuestra base de datos postgreSQL con un usuario y una base da datos. Para ello deberemos ejecutar el comando **sudo su - postgres** desde la terminal. Una ver ejecutado este comando estaremos dentro de nuestra base de datos.

3. Para crear un usuario deberemos ejecutar la siguiente sentencia SQL: **psql -c "create user decide with password 'decide'"**. Si todo ha ido bien obtendremos el mensaje "CREATE ROLE".

4. Para crear nuesta base de datos, deberemos ejecutar la siguiente sentencia SQL: **psql -c "create database decide owner decide"**. Si todo ha ido bien obtendremos el mensaje "CREATE DATABASE".
 > **Nota:** Con esta configuración actual ya basta para poder instalar y desplegar correctamente decide. Sin embargo, si deseamos lanzar los test que aparecen en nuestro proyecto será necesario ejecutar la siguiente sentencia SQL **psql -c "ALTER ROLE decide WITH CREATEDB"** Si el comando se ejecutó correctamente obtendremos el mensaje "ALTER ROLE". Este comando permite al usuario "decide" crear bases de datos para almacenar los datos temporalmente y así no afecte a los datos reales del proyecto.
 > Para ejecutar los test de los módulos, deberemos ejecutar el comando **python3 ./manage.py test** desde la terminal estando en la carpeta decide. 
Si por el contrario, queremos ejecutar los teste de un módulo en especifico bastara con especificar el módulo en el comando. Un ejemplo puede ser "python3 ./manage.py test postproc", el cual ejecutará solo los test del módulo de postprocesado.
5. Ahora crearemos el archivo **local_settings.py** a partir del archivo local_settings.example.py el cual se encuentra dentro de la carpeta decide de nuestro proyecto. Este archivo deberá crearse en la misma ruta y se encarga de manejar la configuración en los proyectos de Django.

6. Editar los valores de las variables que se encuentran dentro del archivo **local_settings.py**. Los cambios a realizar serán:
	- Cambiar las direcciones donde se encuentras las APIS, 	las cuales todas pasaran a ser "http://localhost:8000".
	- Editar la constante BASEURL por la misma dirección que antes, "http://localhost:8000"
	- Editar los datos de la base de datos modificando el HOST, que será "120.0.0.1" y cambiando USER Y PASSWORD por "decide".
7. Una vez realizado estos pasos, estando dentro de la carpeta "decide", ejecutaremos el comando **python3 ./manage.py migrate** desde la terminal para realizar la migración para preparar la base de datos que utilizaremos.
8. Una vez realizado esto, ejecutaremos el comando **python3 ./manage.py createsuperuser** desde la terminal. Esto nos permitirá crearnos un usuario para que más tarde nos permita entrar como administrador a Django.
9. Por último, ejecutaremos el comando **python3 ./manage.py runserver** con el cual se lanzará decide y se ejecutarán sus módulos.

Una vez realizados estos pasos, podremos acceder a nuestra aplicación desde la URL http://localhost:8000 y realizar nuestras pruebas. 
