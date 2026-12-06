# Anexo 3. Parámetros y configuraciones

Este anexo reúne los parámetros y umbrales de cada fase del estudio, con el criterio con que se fijaron. Todos se fijaron con pruebas sobre los datos y se registraron antes de aplicarse, y ninguno de los parámetros de los métodos se ajustó con la verdad terreno. La configuración completa de cada fase está en el archivo `dev/fase_N/config.yaml` del repositorio fq-routes, donde N es el número de la fase.

## Fase 1. Limpieza y caracterización de la muestra real

| Parámetro | Valor | Criterio |
|---|---|---|
| Velocidad máxima plausible entre puntos consecutivos | 160 km/h | Por encima de este valor el par de puntos se trata como pico o salto y se elimina el punto afectado |
| Intervalo mínimo para calcular la velocidad | 10 s | Con intervalos más cortos domina el error de posición del GPS, por lo que el intervalo se acota por abajo a este valor y no se descarta el punto |
| Umbrales de detención | Velocidad de hasta 2 km/h y desplazamiento menor que 30 m | Separan el tiempo detenido del tiempo en movimiento |
| Radio de giro máximo de un artefacto | 50 m | Viajes sin desplazamiento real |
| Velocidad pico máxima de una maniobra | 10 km/h, en viajes de hasta 0,5 km | Maniobras de parqueo o vueltas a la manzana |
| Razón máxima entre distancias reportada y reconstruida | 3,0, en viajes de al menos 0,5 km | Distancias incoherentes entre el odómetro y los puntos |
| Razón máxima entre la distancia en línea recta y la distancia recorrida | 1,5, con un margen de 0,2 km | El odómetro subestima el recorrido hasta cerca de un 13 % |
| Residuo máximo de la relación entre distancia y duración | 3,5 desviaciones absolutas medianas | Viajes con una relación físicamente imposible |
| Diámetro máximo de un lugar | 500 m | Agrupamiento jerárquico de enlace completo de los extremos de los viajes |
| Radio de un viaje circular | 250 m | Origen y destino en el mismo sitio |
| Mínimo de viajes de un par frecuente | 3 | Mínimo para medir cuánto varían entre sí los recorridos de una ruta |
| Puntos para medir el ruido espacial | Velocidad de al menos 10 km/h y hasta 60 m de la vía | Puntos en movimiento cercanos a una vía de OpenStreetMap |
| Separación mínima entre origen y destino | 0,28 km | Percentil 1 de la muestra real, que define el nivel B de filtro |
| Viaje mínimo útil | 300 m y 8 puntos, sin criterio de duración | Barrido de escenarios de distancia, duración y puntos, que define el nivel C de filtro |

## Fase 2. Generación de la muestra sintética

| Parámetro | Valor | Criterio |
|---|---|---|
| Flota | 20 vehículos con 2 bases en Bogotá | Diseño de una operación empresarial |
| Calendario | Año 2027 con sus festivos oficiales | Ventana de un año para cubrir un ciclo completo de operación |
| Actividad diaria | 8,5 viajes por vehículo en día laborable, el 60 % de la flota los sábados con 5 viajes y el 20 % los domingos y festivos con 4 viajes | Diseño de una flota con actividad concentrada en días laborables |
| Repeticiones de un par frecuente | Entre 9 y 51 viajes al año | Rutinas semanales, quincenales y mensuales |
| Distancia mínima de un lugar sintético a un lugar real habitual | 500 m | Protección de la privacidad de la muestra real |
| σ de perturbación | 0,6 en pares frecuentes y 0,8 en atípicos | Las rutas sintéticas se apartan de la óptima en la misma medida que los viajes reales |
| Variable de la perturbación | Normal estándar truncada entre -2 y 2 | Evita factores extremos sobre el tiempo de cada vía |
| Límite de las variantes de un par | El menor valor entre 0,59 veces la longitud de la ruta y 1.448 m | Percentiles 95 de la distancia de Fréchet relativa y absoluta entre viajes reales de un mismo par |
| σ del ruido GPS | 4,36 m | Mediana de la distancia al eje vial de la muestra real dividida por 0,6745 |
| Factor de duración en días no laborables | 1,10 | Único rasgo en el que difieren los viajes reales de esos días |
| Velocidad máxima dentro de un viaje | 120 km/h | Velocidad variable dentro del viaje |
| Inicio de la jornada y paradas | Cerca de las siete de la mañana en días laborables, con paradas reales de hasta dos horas | Diseño de la jornada de la flota |

## Fase 3. Limpieza de la muestra sintética y ámbitos de comparación

| Parámetro | Valor | Criterio |
|---|---|---|
| Limpieza y artefactos de nivel A | Los mismos umbrales de la Fase 1 | La muestra sintética se trata como si fuera real |
| Viaje mínimo de nivel C | 300 m y 8 puntos | Calibrado en la Fase 1 |
| Diámetros probados para las zonas | De 0,5 a 5 km | Barrido con una regla fijada antes de observar sus resultados |
| Regla de elección del diámetro | Menor diámetro sin pares frecuentes partidos, con la estabilidad en meseta, es decir, que el diámetro siguiente la mejore menos de 1 punto porcentual, y con un costo estimado de DTW de hasta 2 horas | Equilibrio entre estabilidad, mezcla y costo |
| Diámetro elegido | 2 km | Resultado de la regla |
| Agrupamiento previo de extremos | Extremos unidos a menos de 10 m | Cerca de dos veces la σ del ruido GPS, para que el agrupamiento jerárquico quepa en memoria |

## Fase 4. Desarrollo de los métodos

| Parámetro | Valor | Criterio |
|---|---|---|
| Mínimo de viajes de un ámbito procesado | 3 | Mínimo de un par frecuente |
| Mínimo de viajes de una ruta | 3 | El mismo en los tres métodos |
| Hilos de procesamiento | 4 | Mismo presupuesto para los tres métodos |
| Semilla | 42 | Reproducibilidad |
| Distancia de remuestreo de DTW con DBSCAN | 25 m | Mayor distancia que no cambia la k-distancia más que la σ del ruido GPS, entre 10, 25, 50 y 100 m |
| eps de DTW con DBSCAN | 70 m | Valle de la densidad del logaritmo de la k-distancia, redondeado a múltiplos de 5 m |
| Ancho del polígono de SPRV | 30 m | Percentil 75 del corte de esquinas de la polilínea cruda, redondeado a múltiplos de 5 m |
| Coincidencia mínima de SPRV | 0,40 | Codo de la curva de k-distancias, redondeado a múltiplos de 0,05 |
| Puntos por secuencia de DTCD | 64 | Menor número de puntos cuya polilínea se aparta de los puntos crudos menos que la σ del ruido GPS |
| Autoencoder de DTCD | LSTM con estado oculto de 128 y embedding de 32 | Menor error de reconstrucción entre las arquitecturas de 64 y 16 y de 128 y 32 |
| Entrenamiento de DTCD | Tasa de aprendizaje de 0,001 con Adam, lotes de 256, 10 % de validación, hasta 60 épocas y parada temprana tras 3 épocas sin mejorar al menos un 1 % | Fijado de antemano |
| eps de DTCD | 0,16 | El mismo criterio de valle que DTW con DBSCAN, redondeado a dos cifras significativas |

## Fase 5. Revisión de rutas y metadatos

| Parámetro | Valor | Criterio |
|---|---|---|
| Regla de red vial | Más del 5 % de los puntos del medoide a más de 60 m de la red | Rutas que se apartan de la red vial |
| Regla de longitud | Medoide 1,5 veces más largo o más corto que la mediana de su ruta | Medoide poco representativo |
| Regla de extremos | Ningún par de lugares reúne al menos la mitad de los viajes de la ruta | Rutas que juntan destinos distintos |
| Regla de variabilidad | Más del 10 % de los viajes más lejos del medoide que la tolerancia | Rutas con recorridos distintos |
| Tolerancia de variabilidad | Dos veces el límite de las variantes de la Fase 2 más un margen de 60 m por el corte de esquinas | Dos viajes legítimos de un par pueden seguir variantes distintas |
| Muestra visualizada | 30 ámbitos, con 11 marcados por la revisión y 3 de viajes circulares | Muestra estratificada con semilla fija |
| Reglas de metadatos | Desvío entre repeticiones de hasta un 10 %, uso de CPU de al menos el 75 % de los hilos y pico de RAM de hasta un 20 % sobre el percentil 95 | Comportamientos atípicos de la ejecución |

## Fase 6. Evaluación y medición del desempeño

| Parámetro | Valor | Criterio |
|---|---|---|
| Protocolo de medición | Detallado en el Anexo 2 | Mismas condiciones para los tres métodos |
| Ruta base | Variante más usada de cada par, con la primera variante generada como sensibilidad | Patrón dominante del par |
| Separación de referencia | 500 m | Mediana de la separación entre la ruta base y su variante más cercana, con el percentil 75 como sensibilidad |
| Distancia de remuestreo para la distancia de Fréchet | 50 m | Mayor distancia que no cambia la distancia de Fréchet más que la σ del ruido GPS |
| Tope de puntos para la silueta | 60 puntos por viaje | Menor tope cuya silueta por ámbito difiere de la de sin tope en hasta 0,01 |
| Visita repetida | Al menos 3 viajes al mismo par de lugares | Definición de par frecuente de la Fase 1 |
| Tramos de distancia del recorrido | Cortes en 0,85, 2,7 y 6 km | Cuartiles de la longitud de los pares frecuentes |
| Ventanas de escala | 3, 6, 9 y 12 meses, con extrapolación a dos y cinco veces los viajes del año | Volumen con la flota fija |
| Semillas adicionales de DTCD | 7 y 2027 | Variabilidad entre semillas |
| Muestra del costo incremental | 300 viajes, 75 por cuartil de tamaño del ámbito | Costo según el tamaño del ámbito |

## Fase 7. Comparación de los métodos

| Parámetro | Valor | Criterio |
|---|---|---|
| Remuestras del bootstrap pareado | 2.000 | Incertidumbre de cada métrica |
| Nivel de confianza | 95 %, con 90 % y 99 % como sensibilidad | Empates entre métodos |
| Pesos del costo en el índice generalizado | Entre 0 y 1 | Cambio del método más eficiente según el peso del costo |
| Mínimo de viajes de un par en la prueba real | 3 | Definición de par frecuente |
| Semillas de DTCD en la prueba real | 42, 7 y 2027 | Variabilidad del entrenamiento con pocos datos |
| Latencia máxima de asignación en el árbol | 31 s | Intervalo mediano de transmisión de la muestra |
| Coincidencia mínima con el reproceso | 90 %, con 85 % y 95 % como sensibilidad | La asignación en línea coincide con el reproceso en al menos 9 de cada 10 viajes |
| Error máximo de la ruta | 100 m, con 50, 150 y 250 m como sensibilidad | Una cuadra, porque un error mayor puede llevar a la vía paralela |
| Recorridos cortos y largos | Hasta 2,7 km y más de 6 km | Mitad inferior y cuartil superior de los pares frecuentes |
| Volumen grande | Más del doble de los viajes del año | Escala de la pregunta de volumen |
