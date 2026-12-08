



# Estadística


## Comparación sobre el número de alumnos matriculados en Bachillerato del curso 2019-2020 y del 2023-2024.




### índice

[1. Introducción](#introducción)
-  [1.1 Contexto](#11-contexto)
-  [1.2 Objetivos](#12-objetivo)

-  [1.3 Alcance](#13-alcance)

[2. Metodología](#2-metodología)

-  [2.1 Poblaciones y propiedad estudiada](#21-poblaciones-y-propiedad-estudiada)
-  [2.2 Herramientas](#22-herramientas)
-  [2.3 Muestra y origen de los datos](#23-muestra-y-origen-de-los-datos)
-  [2.4 Normalidad de los datos](#24-normalidad-de-los-datos)
-  [2.5 Homogeneidad de las varianzas](#25-homogeneidad-de-las-varianzas)
-  [2.6 Hipótesistos](#26-hipótesis)

[3. Resultados](#3-resultados)
-  [3.1 Normalidad de las muestras pequeñas](#31-normalidad-de-las-muestras-pequeñas)
-  [3.2 Análisis de homogeneidad de varianzas (muestras pequeñas)](#32-análisis-de-homogeneidad-de-varianzas)
-  [3.3 Intervalos de confianza](#33-intervalos-de-confianza)
-  [3.3.1 Intervalos de confianza para medias poblacionales](#331-intervalos-de-confianza-para-medias-poblacionales)
-  [3.3.2 Intervalos de confianza para las diferencias de medias poblacionales](#332-intervalos-de-confianza-para-las-diferencias-de-medias-poblacionales)
-  [3.3.3 Intervalos de confianza para proporciones](#333-intervalos-de-confianza-para-proporciones)
-  [3.3.4 Intervalos de confianza para la diferencia de proporciones en muestras grandes](#334-intervalos-de-confianza-para-la-diferencia-de-proporciones-en-muestras-grandes)
-  [3.4 Contraste de hipótesis](#34-contraste-de-hipótesis)
-  [3.4.1 Contraste de hipótesis sobre la diferencia de medias poblacionales](#341-contraste-de-hipótesis-sobre-la-diferencia-de-medias-poblacionales)
-  [3.4.2 Contraste de hipótesis(no paramétrico) sobre la diferencia de medianas poblacionales](#342-contraste-de-hipótesis-sobre-la-diferencia-de-medianas-poblacionales)
-  [3.4.3 Contraste de hipótesis sobre la diferencia de proporciones poblacionales](#343-contraste-de-hipótesis-sobre-la-diferencia-de-proporciones-poblacionales)
-  [4. Análisis](#4-análisis)
-  [4.1 Diferencias de medias poblacionales](#41-diferencias-de-medias-poblacionales)
-  [4.2 Diferencias de medianas poblacionales](#42-diferencias-de-medianas-poblacionales)
-  [4.3 Diferencias de proporciones poblacionales](#43-diferencias-de-proporciones-poblacionales)
-  [5.Conclusión](#5-conclusión)
-  [6. Referencias](#6-referencias)
-  [3. Resultados](#24-normalidad-de-los-datos)



### Introducción

#### 1.1 Contexto 

En 1970, se aprobó el sistema educativo LGE, donde muchos jóvenes abandonan sus estudios a la edad de 14 años, puesto que a esa edad terminaba la educación obligatoria y por la situación de España . Entonces se aprobó un nuevo sistema educativo en 1990, LOGSE, donde hubo estancamiento y decrecimiento en alumnos. El crecimiento no se produjo hasta a principios de los 2000 's, en donde hubo un crecimiento considerable en el número de alumnos, pasando por otros sistemas como LOCE, LOE, LOMCE y la que tenemos, LOMLOE. 
Cada año, los números de alumnos que se matriculan en Bachillerato son similares, con pequeñas variaciones que pueden verse alteradas según la situación de España, como el protagonismo de los Grados Medios o Superiores (FP) en los últimos años

#### 1.2 Objetivo

El enfoque se centra en la “Comparación sobre los números de alumnos matriculados en Bachillerato en 2019-2020 y 2023-2024”, tomando de ejemplo los centros públicos de la Comunidad de Madrid.

#### 1.3 Alcance

En este informe se comparan dos cursos académicos, el de 2019-2020 y 2023-2024, en donde se investigará cuántos alumnos se han matriculado dentro de la Comunidad de Madrid en centros públicos.









### 2. Metodología

#### 2.1 Poblaciones y propiedad estudiada

Las poblaciones en que se va a realizar la inferencia son:
Alumnos matriculados en Bachillerato del curso 2019-2020
Alumnos matriculados en Bachillerato del curso 2023-2024
Se desconoce su tamaño y la propiedad seleccionada para el estudio es la columna “n.matriculados”, que tiene valores positivos mayores o iguales a 43.

#### 2.2 Herramientas

Para procesar los datos, se ha utilizado RStudios versión 4.6.1 para windows 64 bits junto con los paquetes adicionales “plotly” y “ggplot2”, para la creación de los diagramas junto con “car” para la diagrama Q-Q y el test de Levene para la comprobación de la normalidad de los datos, “writexl”, para guardar en csv las muestras escogidas, y  “BSDA”  y “Binom” para calcular el intervalo de confianza.

#### 2.3 Muestra y origen de los datos

La estructura se divide en:
Organización de los datos: Se ha eliminado del archivo “alumnos_regimen_general_por_titularidad_y_financiacion.csv” las siguientes columnas: “SUBDIVTERR”, “ACOD_MUNICIPIO”, “ ADES_MUNICIPIO”, “DISTRITO_MUNICIPAL”, “ENSENANZA_ORDEN”, “ADESCRIPCION” y se ha cambiado el nombre de la columna de “datos”, por “n.matriculados”, para facilitar la interpretación. 
Muestra grande: 
Del archivo “hojafinal.csv”, un archivo csv sacado en la página de los catálogos abiertos de la Comunidad de Madrid, se han elegido una muestra con 173 valores totales, 86 muestras del curso 2019-2020 y otras 87 del curso 2019-2020 cuyos centros son públicos.
Muestra pequeña:
Para poder realizar una comparación con los resultados de la muestra pequeña, de los datos de las muestras grandes, se han extraído 20 datos aleatoriamente en los dos cursos y se ha guardado en csv, cuyo nombre es “muestra2019seleccionado.csv” y “muestra2023seleccionado.csv”.
Las muestras son las que se encuentran en la tabla 1.
Tabla 1. Muestras utilizadas en el uniforme.

| Cursos | Tamaño de la muestra | Muestra |
| --- | --- | --- |
| 2019-2020 | Grande (86) | 1416 458 151 169 522 1309 785<br>548 118 173 304 2508 1284 860<br>570 141 134 781 164 117 268 623<br>1004 368 655 85 179 198 129<br>1095 901 3557 1150 347 736 1062<br>190 920 1479 188 999 206 752<br>365 57 1828 43 412 195 1807 315<br>1732 150 141 154 697 979 191<br>136 1288 468 2359 343 145 652<br>699 89 445 3130 112 172 1140 1374<br>273 3282 266 199 193 3214 1132<br>99 1577 726 1442 379 155 |
| 2019-2020 | Pequeña (20) | 726 1732 129 736 1442 347 1140<br>195 1284 1132 1828 145 1288 1374<br>1062 118 1004 266 468 379 |
| 2023-2024 | Grande (87) | 401 259 1194 340 516 637 188 661<br>1097 172 714 789 1056 657 575<br>841 987 1091 266 177 172 186<br>123 269 501 901 466 1517 704 72<br>418 1599 1056<br>632 654 137 297 536 1154 51 258<br>211 231 461 1139 142 223 691<br>2687 165 2732 409 276 1597 94<br>145 212 168 127 1711 166 329 370<br>2625 1021 158 204 1372 163 175<br>1134 1127 2491 130 122 145 107<br>415 2287 3187 1361 1834 245 1360<br>129 191 314 |
| 2023-2024 | Pequeña (20) | 1599 129 789 418 1360 177 901<br>314 1134 1517 704 2287 172 2687<br>145 1194 632 637 1056 841 |


#### 2.4 Normalidad de los datos

Tras sacar aleatoriamente las muestras pequeñas, se ha realizado una prueba de normalidad y en ambas muestras pequeñas se ha superado la prueba. En el caso de las muestras grandes, al ser mayores que 30, no hace falta comprobar la normalidad para los contrastes paramétricos, de acuerdo al Teorema Central del Límite.

#### 2.5 Homogeneidad de las varianzas

Dado que, tanto el cálculo de intervalos de confianza para la diferencia de medias poblacionales, como el contraste de hipótesis para la diferencia de medias poblacionales, cuando se utilizan muestras pequeñas, se realiza de forma diferente, en función de si las varianzas de las dos poblaciones son iguales o no, se ha realizado una comprobación de homogeneidad de las varianzas, a partir de los datos de las muestras pequeñas, obteniéndose que son varianzas homogéneas 

#### 2.6 Hipótesis
La investigación tiene como objetivo verificar si se cumple las siguientes hipótesis:

- Hipótesis: Existe una diferencia significativa entre la media de los matriculados del curso 2019-2020 y los matriculados del curso 2023-2024 en Bachillerato.

- Hipótesis: Existe una diferencia significativa entre la mediana de los matriculados del curso 2019-2020 y los matriculados del curso 2023-2024 en Bachillerato.

- Hipótesis: Existe una diferencia significativa entre la proporción de los institutos que estén en el rango de “Pocos” de matriculados en el curso 2019-2020 y del 2023-2024.

- Hipótesis: Existe una diferencia significativa entre la proporción de institutos que están en el rango de “Normal”  de matriculados en el curso 2019-2020 y la proporción de institutos que están en el rango de “Normal” de matriculados en el curso 2023-2024.

- Hipótesis: Existe una diferencia significativa entre la proporción de institutos que están en el rango de “Muchos” de matriculados en el curso 2019-2020 y la proporción de institutos que están en el rango de “Muchos” de matriculados en el curso 2023-2024. 












### 3. Resultados

#### 3.1 Normalidad de las muestras pequeñas
Se ha realizado una comprobación  visual de los datos para cada muestra pequeña con un tamaño de 20 valores en la figura 1 que se aproximan a la distribución normal.

![alt text](image.png)

Figura 1. Histograma de las muestras pequeñas.

También se han obtenido los diagramas Q-Q (Wikipedia, 2020), con región de aceptación del 95%, que se representan en la figura 2 

![alt text](image-1.png)
Figura 2. Histograma de las muestras pequeñas.

En la tabla 2, se muestran los resultados al realizar el test de normalidad con el método de Shapiro-Wilk.

Tabla 2. Test de normalidad

| Test de normalidad | 2019-2020 | 2023-2024 |
| ---- | ---- | ---- |
| Shapiro-Wilk | p-value = 0.1156 | p-value = 0.0646 |

En el caso de las muestras pequeñas, como el p-value obtenida tras el test de Shapiro-Wilk de ambas muestras es superior al nivel de significación 0.05, podemos asumir que los datos tienen una distribución normal.


#### 3.2 Análisis de homogeneidad de varianzas 

Para la comprobación de si las varianzas poblacionales son distintas o iguales, se ha realizado un test de levene de homogeneidad con las muestras pequeñas, dando un valor de p-valor= 0,7749, superior al nivel de significación del 0.05, por lo que podemos afirmar que tienen varianzas iguales tanto del curso 2019-2020 como 2023-2024.   

#### 3.3 Intervalos de confianza 

Aunque puede haber otros métodos, en este informe se ha usado el cálculo de los intervalos se ha realizado aplicando las fórmulas descritas en (Baron, 2014). 

##### 3.3.1 Intervalos de confianza para medias poblacionales

En las tablas 3 y 4 se muestran los resultados del cálculo de los intervalos de confianza utilizando las muestras grandes y pequeñas, con un nivel de confianza del 95%, tanto del curso 2019-2020 como del 2023-2024 .

Tabla 3. Intervalo de confianza para la media poblacional con muestras grandes.

| Medidas | 2019-2020 | 2023-2024 |
| --- | --- | --- |
| Tamaño muestra | 86 institutos | 87 institutos |
| Media muestral | 746.02 matriculados | 700.05 matriculados |
| Intervalo de confianza (95%) para media poblacional | [579.18 - 912.86] matriculados | [551.85 - 848.25] matriculados |


Tabla 4. Intervalo de confianza para la media poblacional con muestras pequeñas.

| Medidas muestra pequeña | 2019-2020 | 2023-2024 |
| --- | --- | --- |
| Tamaño muestra | 20 institutos | 20 institutos |
| Media muestral | 839.75 matriculados | 934.65 matriculados |
| Intervalo de confianza (95%) para media poblacional | [594.67 - 1084.83] matriculados | [627.58 - 1241.72] matriculados |

En la figura 3, están los intervalos de confianza para las medias poblacionales de los cursos 2019-2020 y 2023-2024 para cada muestra utilizada.

![alt text](image-2.png)
Figura 3. Intervalos de confianza para la media poblacional de cada curso.



















##### 3.3.2 Intervalos de confianza para las diferencias de medias poblacionales

En la tabla 5 se muestran los resultados del cálculo de los intervalos de confianza para la diferencia de la media poblacional de las notas del turno de mañana frente a la media de las notas del turno de tarde, con un nivel de confianza del 95%, utilizando las muestras grandes y utilizando las muestras pequeñas. 
Tabla 5. Intervalo de confianza para la diferencia de medias 

| Medidas | Muestras grandes | Muestras pequeñas |
| --- | --- | --- |
| Tamaño de muestra | **2019-2020 = 86 institutos**<br>**2023-2024 = 87 institutos** | **2019-2020 = 20 institutos**<br>**2023-2024 = 20 institutos** |
| Diferencia de media muestrales | **0.69 matriculados** | **0.64 matriculados** |
| Intervalo de confianza para la diferencia de medias poblacionales | **[-177.18, 269.13] matriculados** | **[-487.79, 297.99] matriculados** |

En la figura 4 aparecen los intervalos de confianza para la diferencia de medias de los cursos 2019-2020 y 2023-2024, en función de las muestras utilizadas 

![alt text](image-3.png)

Figura 4. Intervalos de confianza para la diferencia de medias según la muestra.


##### 3.3.3 Intervalos de confianza para proporciones
Para poder agrupar los datos, lo hemos dividido en 3, según la cantidad de alumnos matriculados en cada instituto en: “Pocos”, “Normal” y “,Muchos”. 
“Pocos” = matriculados en rango [0, 100)
“Normal” = matriculados en rango [100, 900)
“Muchos” = matriculados en rango [900, 3800]

En la tabla 6 se muestran los resultados del cálculo de los intervalos de confianza para proporciones utilizando las muestras grandes, con una confianza del 95%.

Tabla 6. Intervalos de confianza para proporciones usando muestras grandes.

| Medidas | 2019-2020 | 2023-2024 |
| --- | --- | --- |
| Tamaño de muestra | **86 institutos** | **87 institutos** |
| proporción de la muestra del intervalo “Pocos” | **0.06** | **0.03** |
| Intervalo de confianza para proporción poblacional del intervalo “Pocos” | **(0.01, 0.11)** | **(-0.01, 0.07)** |
| proporción de la muestra del intervalo “Normal” | **0.63** | **0.67** |
| Intervalo de confianza para proporción poblacional del intervalo “Normal” | **(0.53, 0.73)** | **(0.57, 0.77)** |
| proporción de la muestra del intervalo “Muchos” | **0.31** | **0.3** |
| Intervalo de confianza para proporción poblacional del intervalo “Muchos” | **(0.22, 0.41)** | **(0.2, 0.4)** |


El método aplicado aquí es el que se describe en (Baron, 2014) para muestras grandes, conocido como método de Wald. Existen otros métodos para calcular intervalos de confianza para muestras pequeñas, como el método de Wilson (ProbLab, 2026), que no se han utilizado en este informe. 

En la figura 5 aparecen los intervalos de confianza para las proporciones de matriculados en los rangos  “Pocos”, “Normal” y “Muchos” de los cursos 2019-2020 y 2023-2024.

![alt text](image-4.png)
Figura 5. Intervalos de confianza para las proporciones





















##### 3.3.4 Intervalos de confianza para la diferencia de proporciones en muestras grandes

En la tabla 7 se muestran los resultados del cálculo de los intervalos de confianza para la diferencia de proporciones poblaciones de institutos con matriculados en rango de “Pocos”, “Normal” y “Muchos”, entre los cursos 2019-2020 y 2023-2024, con una confianza del 95%, utilizando las muestras pequeñas. 

Tabla 7. Intervalo de confianza para la diferencia de proporciones 

| Medidas | Pocos | Normal | Muchos |
| --- | --- | --- | --- |
| Diferencia de proporciones | **0.02** | **-0.04** | **0.02** |
| Intervalo de confianza para la diferencia de proporciones | **(-0.11, 0.15)** | **(-0.33, 0.26)** | **(-0.27, 0.3)** |




En la figura 6 aparecen los intervalos de confianza para la diferencia de proporciones de los turnos de mañana y tarde, en función de la calificación 

![alt text](image-5.png)
Figura 6. Intervalos de confianza para la diferencia de proporciones según calificación 


#### 3.4 Contraste de hipótesis

Aunque puede haber otros métodos, en este informe los contrastes de hipótesis se han realizado aplicando las fórmulas descritas en (Baron, 2014). 

##### 3.4.1 Contraste de hipótesis sobre la diferencia de medias poblacionales

En la tabla 8 se muestran los resultados que se han obtenido en el contraste de hipótesis que se ha planteado sobre la diferencia entre las medias poblacionales de los cursos 2019-2020 y 2023-2024, tanto en el caso de utilizar muestras grandes como pequeñas. 

Tabla 8. Contraste de hipótesis sobre la diferencia de medias poblacionales 

| Hipótesis nula | Hipótesis alternativa | Tamaño muestras | Valor observado del estadístico de contraste | Región de aceptación | P-value |
| --- | --- | --- | --- | --- | --- |
| Media poblacional del curso 2019-2020 igual que la media poblacional del curso 2023-2024. | Media poblacional del curso 2019-2020 mayor que la media poblacional del curso 2023-2024. | **Muestras Grandes**<br>**2019-2020 = 86**<br>**2023-2024 = 87** | **Zo = 0.4** | **$(-\infty, 1.64)$** | **0.34** |
| | | **Muestras Pequeñas**<br>**2019-2020 = 20**<br>**2023-2024 = 20** | **To = -0.47** | **$(-\infty, 1.69)$** | **0.68** |



Para el cálculo del to, se ha realizado teniendo en cuenta que las varianzas de las dos poblaciones son iguales demostrado mediante un test de Levene (apartado 3.2).







##### 3.4.2 Contraste de hipótesis sobre la diferencia de medianas poblacionales

En la tabla 9 se muestran los resultados que se han obtenido en el contraste de hipótesis que se ha planteado sobre la diferencia entre las medianas poblacionales de los turnos de mañana y tarde, tanto en el caso de utilizar muestras grandes como pequeñas.

Tabla 9. Contraste de hipótesis sobre la diferencia de medianas poblacionales 

| Hipótesis nula | Hipótesis alternativa | Medianas muestrales | Tamaño muestras | Valor observado del estadístico de contraste | Región de aceptación | P-value |
| --- | --- | --- | --- | --- | --- | --- |
| Mediana poblacional del curso 2019-2020 <u>igual</u> que la mediana poblacional del curso 2023-2024. | Mediana poblacional del curso 2019-2020 <u>distinto</u> que la mediana poblacional del curso 2023-2024. | m.2019= 451.5 matriculados<br>m.2023= 415 matriculados | **Muestras Grandes**<br>**2019-2020 = 86 institutos**<br>**2023-2024 = 87 institutos** | **Uo = 7505.5**<br>Como n>10, se puede aproximar por la normal<br>**Zo = 0.07** | **(-1.96, +1.96)** | **0.94** |
| | | m.2019= 870 matriculados<br>m.2023= 815 matriculados | **Muestras Pequeñas**<br>**2019-2020 = 20 institutos**<br>**2023-2024 = 20 institutos** | **Uo = 404**<br>Como n>10, se puede aproximar por la normal<br>**Zo = -0.16** | **(-1.96, +1.96)** | **0.88** |



##### 3.4.3 Contraste de hipótesis sobre la diferencia de proporciones poblacionales

En la tabla 10 se muestran los resultados obtenidos, utilizando las muestras grandes, en el contraste de hipótesis sobre la diferencia de las proporciones de institutos con los matriculados en rango de “Pocos”, “Normal” y “Muchos” en los cursos de 2019-2020 y 2023-2024.

Tabla 10. Contrastes de hipótesis sobre la diferencia de proporciones 

| Hipótesis nula | Hipótesis alternativa | Valor observado del estadístico de contraste | Región de aceptación | P-value |
| --- | --- | --- | --- | --- |
| Proporción de matriculados “pocos” del curso 2019-2020 <u>igual</u> que la del 2023-2024 | Proporción de matriculados “pocos” del curso 2019-2020 <u>distinto</u> que la del 2023-2024 | **Zo = 0.16** | **(-1.96, +1.96)** | **0.46** |
| Proporción de matriculados “normal” del curso 2019-2020 <u>igual</u> que la del 2023-2024 | Proporción de matriculados “normal” del curso 2019-2020 <u>distinto</u> que la del 2023-2024 | **Zo = -0.43** | **(-1.96, +1.96)** | **0.59** |
| Proporción de matriculados “muchos” del curso 2019-2020 <u>igual</u> que la del 2023-2024 | Proporción de matriculados “muchos” del curso 2019-2020 <u>distinto</u> que la del 2023-2024 | **Zo = 0.12** | **(-1.96, +1.96)** | **0.83** |


### 4. Análisis
#### 4.1 Diferencias de medias poblacionales
Como se puede observar, tanto en la muestra grande como en la pequeña hay solapamiento entre ambos curso como se puede ver en la tabla 3 y 4 y en la figura figura 3 y 4, en donde, en las muestras grandes la media del curso 2019-2020 es de 746.02 y el de 2023-2024 700.05 matriculados. Por otro lado, en la muestra pequeña la media del curso 2019-2020 es de 839.75 matriculados  y el de 2023-2024 934.65 matriculados. Por lo tanto, es necesario comprobarlos con intervalos de confianza para la diferencia de medias y mediante un contraste de hipótesis sobre esa diferencia. 

Observando el intervalo de confianza para las diferencias de las medias con un nivel de confianza del 95%(figura 4 y tabla 5), tanto en la muestra grande como en la pequeña, no se puede afirmar con seguridad de que haya una diferencia real entre las medias poblacionales, ya que en el intervalo de confianza, incluyen el 0.

Mediante el contraste de hipótesis, se plantea que la hipótesis nula de que ambas medias sean iguales, frente a la hipótesis alternativa de que la media del curso 2019-2020 sea mayor que la de 2023-2024. Como resultado, en ambas muestras el p-value es superior a 0.05  (P-value = 0.34 y P-value = 0.68 respectivamente de la tabla 8), no podemos afirmar que la media del curso 2019-2020 sea myor que la media del curso 2023-2024. Esto se ve reforzado puesto que el valor observado (Zo = 0.4 y To = -0.47)  en ambos tamaño de la muestra está incluido en la región de aceptación (−∞, 1.65) (tabla 8), por lo que no se puede afirmar de que la media del curso 2019-2020 sea mayor que la de 2023-2024.

En relación al intervalo de confianza, podemos afirmar con un 95% de confianza de que  la media poblacional del curso 2019-2020 está entre [579.18 - 912.86] matriculados y el del 2023-2024 [551.85 - 848.25] matriculados (figura 3, tabla 3). Se utilizan las muestras grandes para ser más preciso al contener todas las muestras, incluidas las pequeñas, puesto que son parte de ellas. 


#### 4.2 Diferencias de medianas poblacionales
En las muestras grandes, se observa una mediana muestral del curso 2019-2020 de 451.5 matriculados, y el de 2023-2024 415 matriculados. Por otro lado, en las muestras pequeñas, la mediana muestral del curso 2019-2020 es de 870 matriculados frente a 815 matriculados del curso 2023-2024 (tabla 9). Con los datos mencionados, podemos intuir que no hay una diferencia significativa entre las medianas poblacionales, por lo que se ha realizado un contraste de hipótesis. 

En el contraste de hipótesis, se plantea la hipótesis nula de que ambas medianas son iguales, frente a la hipótesis alternativa de que ambas medianas son distintas, obteniendo un p-value de 0.94 de la muestra grande y 0.88 de la muestra pequeña (tabla 9). Como consecuencia, no hay evidencia estadísticamente significativa de diferencia entre ambas medianas poblacionales de los matriculados. 

Esto se ve reforzado puesto que el valor observado de la muestra grande (Zo = 0.07) y el de la muestra pequeña (Zo = -0.16) ambas aproximadas mediante una distribución normal al tener una muestra mayor que 10, están dentro de la región de aceptación de (-1.96, +1.96) (tabla 9), por lo que se llega a la misma conclusión de que no hay evidencia estadísticamente significativa de diferencia entre ambas medianas poblacionales de los matriculados. Por lo tanto, se acepta la hipótesis nula.

Cabe destacar que se ha planteado un contraste de la suma de rangos de Mann-Whitney Wilcoxon para la diferencia de medianas poblacionales. Para comparar los resultados, se ha realizado tanto con muestras grandes (86 institutos del curso 2019-2020 y 87 institutos del curso 2023-2024), como con muestras pequeñas (ambos con 20 institutos).
Para concluir, se puede afirmar con una confianza del 95% que no exista una diferencia significativa de las medianas poblacional de ambos cursos.


#### 4.3 Diferencias de proporciones poblacionales
En las proporciones de tamaño según el rango de matriculados “Pocos” ([0, 100) matriculados), “Normal” ([100, 900) matriculados) y  “Muchos” ([900, 3800] matriculados), se observan que tanto en la muestra pequeña como en la grande, los intervalos de confianza se solapan entre sí. Por lo que se procede a al cálculo de la diferencia de proporciones para la comprobación de la similitud de las proporciones, y se verifica que el valor “0” está contenido en los rangos Pocos, Normal y Muchos (tabla 7, figura 6), por lo que podemos afirmar que no hay una diferencia significativa.

Al realizar un contraste de hipótesis de las proporciones, planteando la hipótesis nula como la proporción de matriculados “pocos”, “Normal” y muchos del curso 2019-2020 igual que la del 2023-2024 y la hipótesis alternativa como proporción de matriculados “pocos”, “Normal” y “Muchos” del curso 2019-2020 distinto que la del 2023-2024, se ha obtenido un p-value de 0.46, 0.59 y 0.83, los tres siendo superiores al nivel de significación 0.05 (tabla 10), por lo que se acepta la hipótesis nula y por lo tanto, podemos afirmar con una confianza del 95% que no exista una diferencia significativa de las diferencias de proporciones de ambos cursos en los tres rangos.

En relación con los intervalos de confianza, podemos afirmar con un nivel de confianza del 95% que el porcentaje de los matriculados en rango “Pocos” del curso 2019-2020 está entre 1% y 11%, mientras que el del curso 2023-2024 está entre 0% y 7%. En el caso del rango “Normal”, del curso 2019-2020 está entre 53% y 73% y el del curso 2023-2024 está entre 57% y 77%. En cuanto al rango “Muchos”, el curso 2019-2020 está entre 22% y 41%, mientras que el del curso 2023-2024 está entre 20% y 40%. 


### 5. Conclusión
Tras el análisis de los resultados podemos concluir que no existe una diferencia significativa en los matriculados del curso 2019-2020 y del curso 2023-2024, puesto que se ha comprobado que no existen evidencias estadísticamente significativas para afirmar que la media o la mediana de los matriculados del curso 2019-2020 sean superiores o inferiores a los del curso 2023-2024.

En el caso de las proporciones de los rangos “Pocos”, “Normal” y “Muchos”, tampoco existen evidencias estadísticamente significativas para afirmar que los matriculados en cada uno de esos rangos del curso 2019-2020 sean superiores que al del curso 2023-2024.

Por lo tanto, podemos concluir que no se ha podido demostrar ninguna hipótesis planteada sobre la existencia de diferencias significativas entre la mediana y la media de los matriculados  y entre las proporciones de los tres rangos.


### 6. Referencias
Baron, M. (2014). Probability and statistics for computer scientists (2nd ed.). CRC Press.

Hilera, J. R. (2026). Inferencia estadística. Universidad de Alcalá. https://hilera.web.uah.es/estadistica/teoria/t4/index.html

Manuel T. Valdés. (2025). Indicadores comentados sobre el estado del sistema educativo español. Observatorio de la Infancia. https://www.observatoriodelainfancia.es/oia/esp/descargar.aspx?id=9110&tipo=documento

TodoFP. (2025). La cifra de alumnado matriculado en Bachillerato y Formación Profesional sigue creciendo mientras se reduce el abandono. https://www.todofp.es/comunes/noticias/2025/aumenta-matriculacion-bachillerato-fp.html

ProbLab. (2026). Intervalo de confianza para una proporción. https://problabtools.com/intervalo-confianza-proporcion.html

Wikipedia. (2020). Gráfico Q-Q. 
            https://es.wikipedia.org/wiki/Gr%C3%A1fico_Q-Q 

Wikipedia. (2022). Prueba de Levene. 
            https://es.wikipedia.org/wiki/Prueba_de_Levene 

Wikipedia. (2024). Pueba de Shapiro-Wilk. 
            https://es.wikipedia.org/wiki/Prueba_de_Shapiro-Wilk
            


