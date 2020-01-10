Lo primero y lo mas importante es analizar si es posible integrarlo con el resto de los módulos y si además se puede integrar la propuesta sin necesidad de modificar o realizando algún cambio. Por ejemplo, para la mayoria de casos necesitamos recibir un JSON con los votos de cada partido y el numero de escaños a repartir

En el caso de se pueda integrar directamente se plantea, se asigna y se implementa. Pero en el caso de que se quiera implementar algo que no es posible integrar directamente, sería necesario simular los datos de entrada mediante un JSON, para al menos poder probar que funcione, es decir, forzar datos de entrada como si recibiéramos realmente lo que esperamos. Por ejemplo:

        data = {
            'type': 'HUNTINGTON_HILL',
            'options': [
                {'option':'PP','votes': 100000},
                {'option':'PSOE', 'votes': 80000},
                {'option':'Podemos', 'votes': 30000},
                {'option':'Cs', 'votes': 20000}
            ],
            'escaños': 8
        }

Una vez definido los datos requeridos para la implementación del nuevo post procesamiento habría que diseñar el propio método al mismo tiempo que se plantea un posible test principal para comprobar que se hace correctamente el post procesamiento, es decir, poner unos datos de entrada y esperar unos datos concreto de salida. Por ejemplo:

expected_result = [
            {'option':'PP','numEscaños': 4},
            {'option':'PSOE','numEscaños': 3},
            {'option':'Podemos','numEscaños': 1},
            {'option':'Cs','numEscaños': 0}
        ]

Una vez simulados los datos de entrada y de salida es importante conocer sobre lo que se trabaja,habrá que sumar la dificultad entonces de que posiblemente sea necesario hacer un método auxiliar, como en el método de Hare, que se usa  junto a un método auxiliar que tiene en cuenta los resiudos para la reparticion de los escaños:

   # Segunda repatición teniendo en cuenta el nº de escaños 
    # aún sin repartir y los votos residuos
    def residueDistribution(self, initalDist, numSeats):
        distSeats = 0
        n = 0
        residues = []
        finalDist = copy.deepcopy(initalDist)
        values = finalDist.values()

        for x in values:
            distSeats += x[0]
            residues.append(x[1])

        notDistributed = numSeats - distSeats
        sortedResidues = residues.copy()
        sortedResidues.sort(reverse = True)

        while notDistributed > 0:
            selected = sortedResidues[n]
            pos = residues.index(selected)

            notDistributed -= 1

            list(values)[pos][0] += 1

            n += 1

        return finalDist

Después es importante saber a quién asignárselo, para no hacer una carga excesiva de trabajo a algún miembro del equipo, de modo que dependiendo de la complejidad que requiera se le asignará a un miembro o a otro, normalmente se decide entre todos y si no se llega a ningún acuerdo el Project Manager decidirá quién se encarga de la tarea. Una vez decidido se creará la issue correspondiente a la implementación y se asignará al miembro correspondiente.

Cabe destacar que nuestro equipo se ha organizado de la siguiente manera en GiHub: Cada miembro del equipo tiene su rama concreta, llamada postproc-[uvus], y ahí cada uno va desarrollando su tarea correspondiente, por lo que se irán subiendo los push a esas ramas, y una vez que la tarea se finalice junto con al menos un test básico, se mergeará con la rama principal de postproc. Por lo tanto, es importante que cada uno tenga configurado su archivo de travis y su propio travis en cada rama, para comprobar al 100% de que no deja ningún test sin que funcione correctamente y que lógicamente, se mergee a la rama principal de postproc, y por ende a la develop con algún test sin funcionar. Por lo tanto, antes de mergear cada miembro del equipo debe revisar que los tests corran correctamente y que travis por lo tanto pase las pruebas automáticas.

De tal forma que siempre, antes de pasar cualquier implementación a Develop pasará antes por la rama de postproc. Y por lo tanto se comprobará antes de mergear con develop si existe algún fallo.

En el caso de se detecten bugs será conveniente arreglarlo cuanto antes, por lo tanto, se creará una issue definiendo el problema y asignando dicha issue (de fix en este caso) al responsable de la función en dónde se encuentre dicho bug. También es conveniente es conveniente el uso de prints de ciertas variables a lo largo de cada metodo para hacer "debug" si el método falla y poder localizar el error de donde llega y en que punto deja de funcionar correctamente

Para finalizar es importante documentar en el apartado de Descripción del sistema como funciona el método, para tener un código bien documentado y fácil de depurar en el caso de que sea necesario que otro usuario ajeno tenga que modificar dicho código por alguna razón en un futuro, o incluso otro miembro del equipo.