algoritmo CouseNave

    definir nombre como caracter
    definir edad, nivel, shuttle como entero 
    definir VO2_simple, Velocidad, VO2_leger como real

    para estudiante <- 1 hasta 10 hacer
        escribir "ingrese el nombre"
        leer nombre

        escribir "ingrese la edad (mayor a 0)"
        leer edad

        mientras edad <= 0 hacer
            escribir "Digite un numero valido mayor a 0"
            leer edad
        finmientras

        escribir "ingrese el nivel alcanzado"
        leer nivel

        mientras nivel <= 0 hacer
            escribir "Digite un nivel valido mayor a 0"
            leer nivel
        finmientras

        escribir "ingrese la cantidad de vueltas alcanzadas"
        leer shuttle

        mientras shuttle < 0 hacer
            escribir "Digite un nivel valido mayor a 0"
            leer shuttle
        finmientras

        Velocidad = 8 + 0.5 * nivel

        VO2_simple <- 3.46 * Velocidad + 12.2

        VO2_leger = 31.025 + (3.238 * Velocidad) - (3.248 * edad) + (0.1536 * Velocidad * edad)

        si VO2_simple < 0 entonces
            escribir "error"
        sino
            si VO2_simple < 35 entonces

                escribir "Clasificacion: Baja"
            sino
                si VO2_simple < 45 entonces
                    escribir "Clasificacion: Promedio"
                sino
                    si VO2_simple < 55 entonces
                        escribir "Clasificacion: Buena"
                    sino 
                        escribir "clasificacion: excelente"
                    finsi
                finsi
            finsi 
        finsi

    finpara


    




finalgoritmo