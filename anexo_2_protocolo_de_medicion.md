# Anexo 2. Protocolo de medición

Este anexo detalla cómo se midió el costo computacional de los tres métodos en la Fase 6. El protocolo reemplaza la medición preliminar de la Fase 4 y busca que las diferencias entre métodos se deban a los métodos y no al estado del equipo.

## Equipo y condiciones comunes

Todas las corridas se ejecutaron en el mismo equipo portátil, con procesador Intel Core i5-1145G7, 16 GB de RAM y sin GPU, conectado a la corriente y con el plan de energía equilibrado del sistema operativo. Cada corrida medida se ejecutó en un proceso nuevo, con un presupuesto común de 4 hilos para los tres métodos y con las operaciones costosas de cada método en código compilado. La medición abarca desde que el método recibe el conjunto de datos cargado hasta que entrega sus rutas representativas, en total y por etapa.

## Métricas

| Métrica | Cómo se obtiene |
|---|---|
| Tiempo de reloj | Tiempo transcurrido entre el inicio y el fin del bloque medido |
| Tiempo de CPU | Tiempo de procesador consumido por el proceso. Se prefiere al porcentaje de uso porque, con el mismo presupuesto de hilos, ese porcentaje casi no distingue entre métodos |
| RAM pico del proceso | Pico de memoria residente del proceso que registra el sistema operativo, leído al cerrar el bloque medido. No depende de un muestreo periódico, que puede perder los picos breves |
| RAM de la corrida nula | Pico de una corrida que carga el conjunto de datos, importa el método y lo prepara sin ejecutarlo. Mide cuánto de la RAM pico corresponde a la carga de datos y librerías |

El registro de memoria por muestreo cada 0,1 s se conservó solo para trazar el perfil de cada corrida, porque frente al pico del sistema operativo subestimaba la RAM de DTCD en un 15 %, la de SPRV en un 6,5 % y la de DTW con DBSCAN en un 0,6 %.

## Verificación de la medición

Antes de medir los métodos, la medición se verificó con dos controles de consumo conocido, cada uno con 3 repeticiones.

| Control | Consumo esperado | Pico del sistema operativo | Pico por muestreo |
|---|---|---|---|
| Método que reserva una cantidad fija de memoria | 500 MB | 500,1 MB en las 3 repeticiones | 500,1 MB en las 3 repeticiones |
| Cinco picos de memoria de pocas decenas de milisegundos | 300 MB | 300,1 MB en las 3 repeticiones | Entre 145 y 258 MB |

El pico del sistema operativo midió con exactitud los dos casos, mientras que el muestreo perdió entre el 14 % y el 52 % de los picos cortos.

## Repeticiones y orden de las corridas

Se realizaron 5 repeticiones de cada método con el año completo, que son las que alimentan la matriz y el índice de eficiencia, y 3 repeticiones en cada ventana de 3, 6 y 9 meses, que alimentan la curva de escala. Se reportan la mediana, el rango intercuartílico y el rango de las repeticiones.

Las corridas se organizaron en bloques de orden aleatorio, en los que cada combinación de método y ventana que aún necesitaba repeticiones corre una vez, en un orden sorteado con una semilla fija. Así, si el equipo se calienta o cambia algo durante la medición, el efecto se reparte entre los métodos. Las corridas nulas se ejecutaron en el primer bloque y las dos semillas adicionales de DTCD al final, fuera de las cifras principales.

## Chequeo previo y monitoreo del equipo

La medición no arranca si el equipo está a batería, si quedan menos de 4 GB de RAM libres o si hay abierta alguna aplicación que usa CPU de forma continua, como navegadores, videollamadas o reproductores. Mientras corre, el plan de medición evita que el sistema suspenda el equipo o apague la pantalla, sin cambiar su configuración.

Durante cada corrida se registran cada segundo el rendimiento del procesador, es decir, su frecuencia efectiva respecto a la nominal de 2,6 GHz, el uso de CPU de todo el equipo, la temperatura y el uso de CPU de los demás procesos.

## Esperas y pausas

Antes de cada corrida se espera a que el uso de CPU de los demás procesos, medido durante 10 s, vuelva a su nivel de reposo más el 25 % de un núcleo lógico, con un máximo de 30 minutos de espera. El nivel de reposo se mide durante 60 s antes de la primera corrida. Esta regla es necesaria porque, con 4 hilos en un procesador de 4 núcleos físicos de 2 hilos cada uno, cualquier carga sostenida comparte un núcleo con el método y lo frena sin bajar la frecuencia.

Después de una corrida de menos de 300 s se hace una pausa de 60 s. Después de una corrida más larga, la pausa dura al menos 180 s y continúa hasta que la temperatura vuelve a la de reposo más 1 K, con un máximo de 600 s.

## Reglas de descarte

Una repetición se marca y se vuelve a ejecutar una vez si cumple alguna de estas dos condiciones.

| Regla | Condición |
|---|---|
| Rendimiento | Su rendimiento mediano queda más de un 5 % por debajo de la mediana de su grupo de método y ventana |
| Otros procesos | El uso mediano de CPU de los demás procesos durante la corrida supera el de reposo más el 25 % de un núcleo lógico |

El umbral del 5 % equivale al triple de la variación máxima del rendimiento entre las corridas del método de control que ocupan los núcleos, con un mínimo de 5 %. La regla de otros procesos no se aplica a las corridas nulas, cuya cifra es la RAM y no depende del uso de CPU.

## Resultado de la medición

La medición comprendió 56 corridas en 4,2 horas, de las cuales 42 fueron medidas, 12 nulas y 2 de semillas adicionales de DTCD, todas con el equipo conectado. Una repetición superó el límite de uso de CPU de otros procesos, se marcó y se volvió a ejecutar en la misma medición, y ninguna fue marcada por rendimiento. Las repeticiones de cada método y ventana produjeron las mismas rutas, y con el año completo las mismas que la Fase 4.

## Escala y costo incremental

La escala de volumen se midió con la flota fija, mediante ventanas de tiempo anidadas con los primeros 3, 6, 9 y 12 meses del año simulado, sin recalibrar los parámetros y reentrenando DTCD en cada ventana. La viabilidad con dos y cinco veces los viajes del año se presenta como una extrapolación a partir de la pendiente con que crece el costo.

El costo de incorporar un viaje nuevo se midió en una muestra de 300 viajes procesados, 75 por cada cuartil de tamaño del ámbito, seleccionados con una semilla fija. Para cada viaje, con su ámbito ya agrupado sin él, se midió el tiempo de asignarlo a una ruta existente y el de reagrupar su ámbito, como mediana de 3 repeticiones con las mismas condiciones del resto de la medición. En DTCD la asignación usa el autoencoder ya entrenado y no incluye reentrenarlo.
