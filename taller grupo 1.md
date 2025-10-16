
```bash
algoritmo CourseNave

    definir nombre, clasificacion como caracter
    definir edad, nivel, shuttle como entero 
    definir VO2_simple, Velocidad, VO2_leger, PromedioVO2_simple como real


    dimension VO2_simple[2], Velocidad[2], VO2_leger[2], edad[2], nivel[2], shuttle[2], nombre[2], clasificacion[2]

    para estudiante <- 1 hasta 2 hacer
        escribir "ingrese el nombre"
        leer nombre[estudiante]

        escribir "ingrese la edad (mayor a 0)"
        leer edad[estudiante]

        mientras edad[estudiante] <= 0 hacer
            escribir "Digite un numero valido mayor a 0"
            leer edad[estudiante]
        finmientras

        escribir "ingrese el nivel alcanzado"
        leer nivel[estudiante]

        mientras nivel[estudiante] <= 0 hacer
            escribir "Digite un nivel valido mayor a 0"
            leer nivel[estudiante]
        finmientras

        escribir "ingrese la cantidad de vueltas alcanzadas"
        leer shuttle[estudiante]

        mientras shuttle[estudiante] < 0 hacer
            escribir "Digite una cantidad de vueltas valida mayor a 0"
            leer shuttle[estudiante]
        finmientras

        Velocidad[estudiante] = 8 + 0.5 * nivel[estudiante]

        VO2_simple[estudiante] <- 3.46 * Velocidad[estudiante] + 12.2

        VO2_leger[estudiante] = 31.025 + (3.238 * Velocidad[estudiante]) - (3.248 * edad[estudiante]) + (0.1536 * Velocidad[estudiante] * edad[estudiante])

        si VO2_simple[estudiante] < 35 entonces
            clasificacion[estudiante] <- "Baja"
        sino
            si VO2_simple[estudiante] < 45 entonces
                clasificacion[estudiante] <- "Promedio"
            sino
                si VO2_simple[estudiante] < 55 entonces
                    clasificacion[estudiante] <- "Buena"
                sino 
                    clasificacion[estudiante] <- "excelente"
                finsi
            finsi
        finsi 

    PromedioVO2_simple = VO2_simple[estudiante] + PromedioVO2_simple
    PromedioVO2_leger = VO2_leger[estudiante] + PromedioVO2_leger

    finpara
    
    para estudiante desde 1 hasta 2 hacer
        ESCRIBIR "--------------------------------------------"
        escribir "nombre: ", nombre[estudiante]
        escribir "edad: ", edad[estudiante]
        escribir "nivel alcanzado: ", nivel[estudiante]
        escribir "velocidad maxima: ", Velocidad[estudiante], " km/h"
        escribir "VO2 simple: ", VO2_simple[estudiante], " ml/kg/min"
        escribir "VO2 leger: ", VO2_leger[estudiante], " ml/kg/min"
        escribir "clasificacion: ", clasificacion[estudiante]
    finpara

    escribir "=============================================="
    escribir "promedio vo2 simple grupo: ", PromedioVO2_simple / 2, " ml/kg/min"
    escribir "promedio VO2 leger grupo: ", PromedioVO2_leger / 2, " ml/kg/min"

finalgoritmo
```