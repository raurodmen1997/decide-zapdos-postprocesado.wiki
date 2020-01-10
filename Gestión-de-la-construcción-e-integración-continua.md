### Proceso de integración utilizado

Los integrantes del grupo decide-zapdos trabajan en forks del repositorio principal de EGCETSII y a partir de ahi, cada grupo trabaja con sus propias ramas 

Una vez terminado de integrar la issue en la rama, se pide un pull request desde la rama hija a la rama padre del grupo, donde los encargados de revisarla verán si realizan el pull request o no.

En el pull request o el commit aparece un apartado que indica qué tests ha pasado y cuáles no. Si pasa todos los test, se realiza un build en travis para desplegar el proyecto en heroku.

Tambien tenemos en cuenta que tengamos un formato comun de entrada de cara a la integración con votacion y un concenso tambien del de salida para la integracion con visualizacion (partidos, votos y escaños obtenidos)


### Herramientas utilizadas 

Travis: Esta herramienta ejecutará las tareas (cuyo conjunto de tareas se llama build). Una vez se hayan ejecutado las tareas, el resultado verificará si las ha pasado o no. Si no ha pasado el build, el resultado será broken, en cambio, si pasa el build, recibiremos un passed. Si el grupo tiene configurado un servidor de despliegue, y el resultado es passed, Travis puede desplegar el proyecto en dicho servidor.

Codacy: Con esta herramienta, el grupo se asegurará de que la calidad del código de cada pull request esté dentro del marco de aceptación que ha decidido y especificado en el documento 

Flake8: Esta herramienta analiza el código fuente del pull request y comprueba la codificación frente au nas pautas de codificación, dando la oportunidad de que el grupo corrija errores antes de realizar el pull a la rama padre.

### Indicadores de calidad 

Para que se considere que el código realizado es de calidad, la build realizada por Travis CI debe señalar el resultado passed y en Codacy debe tener un 70% de aprobación en Codacy.