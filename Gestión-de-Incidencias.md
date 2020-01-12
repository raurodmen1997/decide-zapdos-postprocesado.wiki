# Gestión de Incidencias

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
- **[Refactor]** : Establece la necesidad de rehacer o modificar algo con el fin de arreglar problemas, mejorar las
características actuales o añadir características necesarias.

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

- Incidencia general de una Feature: https://github.com/raurodmen1997/decide-zapdos-postprocesado/issues/9
- Incidencia de un commit: https://github.com/raurodmen1997/decide-zapdos-postprocesado/commit/ad5cd6b0311c635cb878e72ea8a25491ad45eee7
- Incidencia de un pull-request: https://github.com/raurodmen1997/decide-zapdos-postprocesado/pull/18
