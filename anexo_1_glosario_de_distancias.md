# Anexo 1. Glosario de distancias

En el estudio conviven varias medidas de distancia, cada una con un propósito distinto. Por eso, en el documento principal ninguna se nombra simplemente como distancia, sino con el nombre que aparece en este glosario. La tabla presenta cada medida, qué mide y en qué parte del estudio se usa.

| Medida | Qué mide | Dónde se usa |
|---|---|---|
| Distancia haversine | Longitud del arco sobre la superficie terrestre entre dos coordenadas, con un radio terrestre de 6.371.008,8 m | Limpieza de puntos, velocidades entre puntos consecutivos y todas las medidas que parten de coordenadas geográficas |
| Distancia recorrida | Kilómetros que avanza el odómetro durante un viaje, tal como los reporta la plataforma telemática | Caracterización de los viajes, calibración y validación de la muestra sintética |
| Distancia en línea recta entre origen y destino | Longitud de la recta entre el punto de inicio y el punto de fin de un viaje | Coherencia del odómetro, separación mínima entre origen y destino y medida del rodeo |
| Distancia línea aire | Suma de las distancias en línea recta entre puntos consecutivos de una polilínea, es decir, su longitud reconstruida con los puntos. No es la recta entre origen y destino | Revisión de las rutas, al comparar la longitud del medoide con la de los viajes de su ruta |
| Distancia por la red | Longitud de la ruta sobre la red vial de OpenStreetMap | Generación de la muestra sintética y calibración de la longitud de los tramos |
| Distancia al eje vial | Distancia perpendicular de un punto GPS a la vía más cercana de OpenStreetMap | Estimación de la σ del ruido GPS, de 4,36 m, como la mediana de esta distancia dividida por 0,6745 |
| Distancia de remuestreo | Separación fija entre puntos consecutivos de una trayectoria remuestreada | DTW con DBSCAN, con 25 m, y precisión y silueta, con 50 m |
| Distancia DTW normalizada | Costo del camino óptimo de alineación de Dynamic Time Warping dividido por el número de pasos del camino, de modo que expresa la separación media en metros entre puntos alineados | DTW con DBSCAN, como medida de similitud entre viajes de un mismo ámbito |
| Uno menos la coincidencia | Distancia de SPRV, donde la coincidencia es el índice de Jaccard entre los polígonos de dos viajes, es decir, el área que comparten dividida por el área que cubren entre los dos | SPRV, como medida de similitud y en su agrupamiento por enlace completo |
| Distancia euclidiana entre embeddings | Distancia entre los vectores de 32 números que el autoencoder asigna a cada viaje | DTCD, como medida de similitud sobre la que opera DBSCAN |
| k-distancia | Distancia de cada viaje a su k-ésimo vecino más cercano, con k igual a 2, medida con la distancia propia de cada método | Calibración del eps de DTW con DBSCAN y de DTCD, y de la coincidencia mínima de SPRV |
| Distancia de Fréchet discreta | Menor longitud de correa necesaria para recorrer dos polilíneas punto a punto, siempre hacia adelante | Variabilidad de ruta de la muestra real, límite de las variantes sintéticas, revisión de las rutas, precisión geométrica y coeficiente de silueta |
| Distancia de Hausdorff | Mayor distancia de un punto de una curva a la curva más cercana, sin tener en cuenta el orden de recorrido | Calibración del viaje mínimo útil para los métodos, a partir de la muestra real |

## Medidas derivadas de la distancia de Fréchet

La precisión geométrica no usa la distancia de Fréchet directamente, sino tres medidas derivadas de ella.

| Medida | Definición |
|---|---|
| Piso de ruido del par | Mediana de la distancia de Fréchet entre los viajes de un par frecuente y su ruta base. Representa la separación que se espera solo por el ruido GPS |
| Exceso sobre el piso | Distancia de Fréchet entre el medoide de una ruta y la ruta base de su par, menos el piso de ruido del par, con un mínimo de cero |
| Separación de referencia | Mediana de la distancia de Fréchet entre la ruta base y su variante más cercana, en los pares con más de una variante. Vale 500 m y define el exceso con el que el puntaje de precisión llega a cero |

## Medidas de dispersión

El estudio usa también la letra σ para varias magnitudes distintas, que se nombran siempre de forma completa.

| Nombre | Qué representa |
|---|---|
| σ del ruido GPS | Desviación del error de posición de los puntos GPS, de 4,36 m en la muestra real |
| σ de perturbación | Intensidad con que se altera el tiempo de recorrido de cada vía antes de calcular una ruta sintética, de 0,6 en los pares frecuentes y de 0,8 en los atípicos |
| σ de la lognormal | Parámetro de forma de las distribuciones lognormales de distancia recorrida y duración ajustadas a la muestra real |
