

![imagen](https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/1717de48-b6f3-4a52-96b7-66bb066536d0)


----- 

# Introducción del problema
Se trata de un desafío de la plataforma [unibotics](https://unibotics.org/academy/follow_line_newmanager/) que plantea un problema donde un
coche de F1 debe recorrer un circuito siguiendo una línea roja a partir de técnicas de procesamiento de imagen. La práctica presenta los siguientes requisitos:
1. Recorrido lo más suave posible sin muchas oscilaciones (sin zigs-zags)
2. Tiempo máximo del recorrido entre un minuto y minuto y medio
3. Controladores para el giro y la aceleración
4. Mismo rendimiento en todos los circuitos

-----
# ¿Cómo se va abordar el problema?
Se tiene como objetivo abordar el problema desde dos puntos de vista: una estrategia basada en casos y una estrategia basada en controladores PID. Independientemente de la solución planteada, es necesario aplicar un conjunto de técnicas de procesamiento de imagen para conseguir aislar la línea roja y extraer información para la lógica de la solución. A continuación se muestra un esquema de los objetivos planteados:


<div align="center">
<img width="798" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/e19bb415-5bca-45ef-b2d5-33ea7efb7248">
   <div>Esquema de las tareas</div>
</div> 

# Procesamiento de imagen


Independientemente de las estrategias, hay una fase inicial común a todas las posibles soluciones. Esta fase se trata del procesamiento de la imagen y parte de un conjunto de técnicas que permiten aislar el recorrido del robot. A partir de una vista en formato RGB, se realiza un 
cambio de formato a HSV. En dicho formato, los cambios o variaciones de luminosidad suave no se aprecian sobre la imagen. Aunque es cierto que se va a trabajar sobre un entorno simulado donde los cambios de luminosidad no existen, no está de más imitar un escenario real. El resultado se puede ver en la siguiente comparación:

RGB image             |  HSV image
:-------------------------:|:-------------------------:
![imagen](https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/eb4d49b5-8400-4591-9e9a-282acc80a01e)  |  ![imagen](https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/39722558-9d5d-41bc-9e65-d4a04fb3b845)



----------

A continuación, se realiza una binarización de la imagen para aislar el carril
del robot. Para ello, se obtiene los rangos de color rojo del formato HSV, se genera una máscara en base a ella y se aplica sobre
la imagen HSV. El resultado es una imagen binarizada como la que se muestra abajo:

<div align="center">
    <img src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/36e811c9-12fc-4d64-8842-4132aedfe63d" width="450">
   <div>Imagen binarizada</div>
</div> 

----------

En la imagen binarizada se detectan píxeles sueltos dentro de la "mancha" blanca uniforme. Entonces, se decide realizar una operación de dilatación sobre la imagen para eliminar los artefactos descritos. No obstante, otro de los motivos por el que se aplica una técnica de dilatación se encuentra relacionado con la reconstrucción de los contornos. La aplicación de esta técnica se ha llevado a cabo de la misma forma que se realiza en el siguiente [enlace](https://stackoverflow.com/questions/58247563/middle-line-between-2-contour-lines-in-opencv-python):

<div align="center">
    <img src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/fc99d9c8-370b-46b0-adbd-0e19bd7ff336" width="450">
   <div>Imagen dilatada</div>
</div> 

-----

En cuanto a la extracción de información, se va a tratar de obtener un centro de masas por cada _frame_. El centro de masas va a permitir
obtener un punto de referencia que el fórmula uno deberá seguir para no salirse de la pista. Este punto se va a obtener
a través de la función _moments_ de _opencv_.


<div align="center">
    <img src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/b1efff58-8c47-427f-8fdd-4d31e3962cad" width="450">
   <div>Imagen con centro de masas en color rojo</div>
</div> 


# Estrategia por casos
La primera estrategia que se propone se trata de una lógica por casos. Se plantea un conjunto de diferentes causísticas en base 
al estado actual del coche: velocidad, rotación o distancia con respecto a la línea. Por cada caso, se realiza una serie de decisiones
que actuarán sobre los grados de libertad del coche. 

## Versión 1.0
Para esta primera versión, se generan dos vectores a partir del centro de masas calculado previamente:
* Vector central: nace desde el inferior central de la imagen y acaba a la altura del centro de masas. Este vector va a servir para situar la posición del coche dentro de la figura.
* Vector masa: vector que parte desde el inferior central de la imagen y termina en el centro de masas.

Los dos vectores, que comparten un punto, va a permitir obtener cómo de desviado se encuentra el coche con respecto a la línea.
Para ello, se calcula el ángulo que forman los dos segmentos con la aplicación de la siguiente expresión:  **θ = cos-1[(a · b)/ (|a| |b|)]**.
Los casos que se planteaban según el ángulo que se formara eran los siguientes:
- Un ángulo menor de 20º indicaba que el coche estaba correctamente situado.
- Un ángulo comprendido entre 20º y 35º indicaba que el coche debía ajustar su velocidad y giro debido a que estaría saliéndose de la pista.
- Un ángulo superior a 35º indicaba que el coche estaba fuera de pista y era necesario tomar decisiones.

Entonces, dada una velocidad angular y lineal constantes, por cada caso, se multiplicaba por un factor para reducir o aumentar los grados de libertad mencionados. 

## Versión 2.0

En esta segunda versión, se ajusta algún parámetro y se añaden dos causísticas más. Se calcula un tercer vector que une el centro de masas con el punto destino del vector central. La situación ideal es que la norma de dicho vector sea 0 porque significará que el coche se encuentra 
en la posición correcta. Por tanto, antes de pasar a toma de decisiones por ángulos, se antepone dos casos según el tamaño del vector. Dependiendo de esta, se pasará a los casos de ángulos mencionados anteriormente. Los dos nuevos casos se definieron de la siguiente manera:
- Si la norma arrojaba un valor menor de 95 unidades, el coche estaba bien situado y no hacía falta modificar su estado
- Si la norma comprendía un rango entre 95 unidades y 120 unidades, indicaba que se estaba desviando  y dependiendo del ángulo se tendría que modificar el estado
- Si la norma era mayor a 120 unidades, el F1 se encontraba en una curva y era necesario bajar la velocidad y modificar la angular drásticamente.
______

## Resultados
El resultado obtenido fue un coche que a velocidades muy bajas funciona bien pero según se va aumentando la velocidad, el coche presenta muchas oscilaciones hasta el punto de salirse de la pista. Aún así, en una prueba el tiempo que tardó el coche en completar el circuito fue de 5 minutos.
_____

# Estrategia por controladores PD
La anterior estrategia no generaba buenos resultados, pero ha servido 
para conseguir una base para la segunda propuesta. Se parte 
del mismo procesamiento de imagen para la detección de la pista. En cuanto al
centro de masas, ahora se computa en un punto más lejano con respecto a la
cámara del coche para evitar oscilaciones y conseguir anticiparse a futuros
giros.

Para la definición de los controladores PD, se ha seguido los apuntes
de la asignatura. Este proceso (véase la imagen de la fórmula) implica el cálculo de un error para cuantificar
cuánto está fallando nuestro coche, el almacenamiento del estado anterior
para la derivación y el control de los instantes de tiempos cuando se calcula
el error.

<div align="center">
    <img src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/00e78dc6-97c5-4584-8f47-92552c373d6a" width="450">
   <div>Gráfica que muestra el objetivo de un controlador PD</div>
</div> 


<div align="center">
    <img src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/f5182c3b-5da1-41ac-b335-e7ede9c2ffaf" width="450">
   <div>Fórmula del controlador PD</div>
</div> 


_____

## Versión 1.0
La primera versión trata sobre la implementación de un controlador PD dedicado a la velocidad angular. El error, va a estar definido a partir de la norma de un vector generado por: el punto del centro de masas y el punto central colocado a la altura del centro de masas. De esta manera, se plantea que un vector con una norma distinto a 0, es un error.  Por otro lado, se definen las constantes K<sub>p</sub> y K<sub>d</sub>, cuyos valores se ajustarán manualmente siguiendo esta [guía](https://es.wikipedia.org/wiki/Controlador_PID#Ajuste_manual).
No obstante, hay que tener en cuenta cómo de alto o bajo son los valores. El coche podrá oscilar mucho o ni siquiera 
corregir. Hasta aquí, el coche es capaz de realizar una vuelta completa en un tiempo de 222 segundos a 3 unidades de velocidad.


## Versión 2.0
En esta actualización se detectó un error en el controlador D, se corrigió y se
aumentó la velocidad a 5 unidades. El resultado fue exitoso en cuanto a que
el coche completó una vuelta entera en 138 segundos. No obstante, cabe mencionar
que el coche casi se va de la pista hasta en dos ocasiones. K<sub>p</sub> fue definido a 0.0015 y 
K<sub>d</sub> fue definido a 0.008.

## Versión 3.0
Se ha introducido un controlador PD para regular la velocidad lineal. Este controlador
se ha inspirado en varias técnicas aportadas por [@SeXde](https://github.com/SeXde) y [@jamarma](https://github.com/jamarma) 
para sus respectivas soluciones. Al igual que en el anterior PD, hay que definir un error. En este caso, el error propuesto parte
de la velocidad angular. Si tenemos una velocidad angular nula significa que el F1
se encuentra en el centro de la línea y, por tanto, se puede acelerar lo máximo posible. En el caso contrario,
una velocidad angular alta indicará que estamos atravesando una curva y se debe reducir la velocidad. Con respecto a las 
constantes K<sub>p</sub> y K<sub>d</sub> se definieron a 0.7 y 1 respectivamente a través de la estrategia manual.

Tras el cálculo del PD, el valor se sustituye en una función recíproca [*f(x) = 1 / |X|*] centrada en el cuadrante positivo de los ejes X e Y
para obtener:
- Velocidades muy altas para cuando el error es muy pequeño.
- Velocidades muy bajas para velocidades angulares muy altas.

<div align="center">
    <img src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/3d407670-2015-47f4-8f9e-1093248d3e5f" width="450">
   <div>f(x) = 1 / |X|</div>
</div> 


Por último, se acota la velocidad máxima. Esto se realiza eligiendo el máximo entre la velocidad del PD y
una velocidad máxima. En este caso, dicho máximo se estableció a 8 unidades. Tras la implementación
de esta lógica, se consiguió recorrer el circuito en 120 segundos.

# Histórico de resultados
<div align="center">
<table>
  <thead>
    <tr>
      <th style="text-align:center;">Estrategia</th>
      <th style="text-align:center;">versión</th>
      <th style="text-align:center;">Tiempo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align:center;">casos</td>
      <td style="text-align:center;">1.0</td>
      <td style="text-align:center;">sin registro</td>
    </tr>
    <tr>
      <td style="text-align:center;">casos</td>
      <td style="text-align:center;">2.0</td>
      <td style="text-align:center;">300 segundos</td>
    </tr>
    <tr>
      <td style="text-align:center;">PD</td>
      <td style="text-align:center;">1.0</td>
      <td style="text-align:center;">222 segundos</td>
    </tr>
    <tr>
      <td style="text-align:center;">PD</td>
      <td style="text-align:center;">2.0</td>
      <td style="text-align:center;">138 segundos</td>
    </tr>
    <tr>
      <td style="text-align:center;">PD</td>
      <td style="text-align:center;">3.0</td>
      <td style="text-align:center;">120 segundos</td>
    </tr>
  </tbody>
</table>
</div>


# Conclusiones y problemas
A lo largo de este post, se ha ido plasmando las diferentes técnicas y mejoras que se han ido desarrollando. No obstante, hemos visto que el paso más difícil de todos es el ajuste de los parámetros PD. A pesar de que hay métodos para acortar el tiempo de búsqueda, en mi caso, el 80% empleado en esta práctica se ha destinado a dicha tarea. A pesar de todos los esfuerzos realizados, no se ha podido obtener un resultado competitivo como el que se pedía. Hay varias causas que pueden explicar este hecho:
- Los parámetros no están optimizados. La introducción de nuevos PD o una nueva lógica provocaba el constante ajuste.
- Algún bug que se no se haya detectado y esté causando el rendimiento arrojado.

Por último, mencionar los problemas que he tenido a la hora de desarrollar la práctica. El ordenador se quedaba pillado y, en muchas ocasiones, se guardaba el estado anterior del programa en la ejecución actual. 


# Vídeo
[Enlace vídeo](https://youtu.be/at3UsEPl5wE)




