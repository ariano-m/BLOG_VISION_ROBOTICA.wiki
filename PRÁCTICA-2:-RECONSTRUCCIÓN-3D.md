
<div align="center">
<img alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/a7101c06-ebb6-4163-a2e3-4ade06ca9de9">
</div> 


-----

# Objetivo

En esta nueva práctica, se plantea un problema de reconstrucción 3D 
a partir de dos imágenes estéreo. La motivación principal de este problema consiste en 
entender la teoría relacionada con la geometría y la restricción epipolar. En el siguiente [enlace](http://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/3d_reconstruction
), se encuentra el enunciado de la práctica y el software necesario para desarrollarla.

---

# ¿Cómo se va a abordar el problema?
Para la resolución de la práctica, se va a seguir la estrategia de 4 pasos vista en clase:
1. Obtención de puntos de interés
2. Búsqueda del punto homólogo o _Feature Point Extraction_
3. Triangulación y Representación

------

# Etapas
A lo largo de esta sección se va a describir las diferentes técnicas utilizadas para
resolver cada uno de los pasos del algoritmo.

## Obtención de puntos de interés
Los puntos de interés se trata de localizaciones dentro de la imagen que destacan dentro de ella.
Generalmente, estos puntos pertenecen a los bordes de las figuras o formas
que hay presente en las imágenes. Existen muchas técnicas para extraerlos, pero
para este propósito se ha optado por la detección de bordes de Canny: `cv.Canny(img,100,200)`. 

<div align="center">
<img width="798" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/cfdb0fbf-f15d-4e77-972c-4c6107f47649">
<div><span style="color: skyblue;">Resultado fruto de la aplicación de la detectión de bordes de Canny</span></div>
</div> 

Por último, como existe una correlación directa entre la cantidad de puntos de interés y el coste computacional, 
se realiza un proceso de reducción de puntos seleccionando de manera aleatoria una determinada cantidad.


## Búsqueda del punto homólogo
En esta etapa, se pretede buscar los puntos de interés localizados en la imagen 
izquierda sobre la imagen derecha. Inicialmente, se lleva los puntos de interés de la 
imagen izquierda a la  escena de la cámara y se retroproyectan al escenario 3D. 
Para ello, hacemos uso de las funciones `HAL.graficToOptical()` 
y `HAL.backproject()`. A continuación, por la literatura matemática, 
se sabe que cada punto retroproyectado se va a encontrar sobre la imagen derecha 
dentro de su correspondiente línea epipolar. Además, dicha epilinea ha de pasar por el epipolo de la cámara derecha 
(esto se representa con `e'` en la figura mostrada abajo).
Por tanto, primero se calcula el epipolo proyectando la posición de la cámara izquierda sobre el sistema de referencia 
de la imagen derecha. A continuación, se proyecta el punto de interés 3d sobre la cámara derecha y 
se obtiene sus coordenadas sobre el sistema de la imagen. A partir de estos dos puntos, se puede obtener la ecuación
de la recta de la epilinea `y = mx + b`, y con él, todos los posibles puntos homólogos.

<div align="center">
<img width="798" alt="imagen" src="https://docs.opencv.org/4.x/epipolar.jpg">
<div><span style="color: skyblue;">Representación de la geometría epipolar en un escenario con dos cámaras</span></div>
</div> 


A continuación, se realiza el proceso de matching. Se genera una plantilla tomando como punto central el punto 
de interés de la imagen izquierda. Por otro lado, teniendo el máximo y el míninimo de la coordenada Y de la epilinea dentro
del rango de la imagen, se recorta un fragmento para reducir el espacio de búsqueda. A continución, 
se hace uso de las librería aportadas  por OpenCV: `cv.matchTemplate` y `cv.minMaxLoc`. La primera función permite realizar
el proceso de matching, mientras que la segunda función, se identifica el punto con mayor correlación respecto al punto de
interés.


<div align="center">
<img width="798" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/b1a7c41a-c818-451d-adaf-45cfc907f12e">
<div>
<span style="color: skyblue;">Matching de los puntos de interés.</span>
<a href="https://youtu.be/zOoYIj35B-U">Vídeo</a>
</div>
</div> 


<div align="center">
<img width="798" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/a3bb157f-e9b9-4450-8b4a-0943a30f20b5">
<div><span style="color: skyblue;">Matching de los puntos de interés a través de los kernels creados. Los puntos azules de la imagen derecha se corresponden con los puntos de interés tratados. En la imagen derecha, se dibuja la proyección de la línea proyectada del punto de interés de la imagen izquierda. Lo recuadros negros se tratan de los kernels generados para el proceso del matching.</span>
<a href="https://youtu.be/0jq9JAIA7S4">Vídeo</a>
</div>
</div> 


## Triangulación y Representación
Se trata de la última fase del algoritmo de reconstrucción 3D. El objetivo consiste en computar el punto 3D fruto de la intersección entre las proyecciones de los puntos de interés sobre el sistema de referencia de la escena. El primer paso consiste en retroproyectar cada punto de interés de cada sistema imagen a la escena. A partir de aquí, tendríamos 4 puntos sobre el sistema de referencia de la escena:
- A: Posición de la cámara izquierda
- B: Posición del punto de interés de la imagen izquierda
- C: Posición de la cámara derecha
- D: Posición del punto de interés de la imagen derecha

A partir de estos puntos, se pueden generar un sistema de ecuaciones lineales como se muestra a continuación:

<div align="center">

$`\left(\begin{array}{c}x\\y\\z\end{array}\right) = A + t(B-A) = \left(\begin{array}{c}a_1\\a_2\\a_3\end{array}\right) + t\left(\begin{array}{c}b_1-a_1\\b_2-a_2\\b_3-a_3\end{array}\right),\quad t\in\mathbb{R}`$

$`\left(\begin{array}{c}x\\y\\z\end{array}\right) = C + s(D-C) = \left(\begin{array}{c}c_1\\c_2\\c_3\end{array}\right) + s\left(\begin{array}{c}d_1-c_1\\d_2-c_2\\d_3-c_3\end{array}\right),\quad s\in\mathbb{R}.`$

$`
\begin{array}{rcl}
a_1 + t(b_1-a_1) &= c_1 + s(d_1-c_1)\\
a_2 + t(b_2-a_2) &= c_2 + s(d_2-c_2)\\
a_3 + t(b_3-a_3) &= c_3 + s(d_3-c_3).
\end{array}
`$

<div>
<span style="color: skyblue;">
Sistema de ecuaciones inspirado en el usuario 
<a href="https://math.stackexchange.com/questions/28503/how-to-find-intersection-of-two-lines-in-3d">Arturo Magidin</a>
</span>
</div>

</div>

Se resuelve el sistema a través de numpy con `np.linalg.lstsq` y se obtiene el punto 3D fruto de la intersección. Después se proyecta sobre el escenario con `HAL.project3DScene(point3d)`. Por último, una vez se ha realizado este proceso con todos los puntos de interés, se utiliza `GUI.ShowAllPoints(points)` para mostrar todos los puntos proyectados


# Actualizaciones
## Nuevo punto
En la búsqueda de la epilinea, se propuso dos puntos iniciales: el punto de interés proyectado y el epipolo. Esto puede suponer un problema 
porque la cámaras no tienen por qué estar simétricas de manera horizontal. Por tanto, se ha buscado un punto nuevo a partir de la proyección
del punto de interés. Se obtiene a partir de `punto = cámara + (punto_interés - cámara) * t`, donde t es una constante.

## Matching
En el proceso de matching, sobre la imagen derecha se recortaba generando una franja. Esa lógica se ha sustituido de la siguiente manera. A partir del punto de interés, nos vamos a la otra imagen y generemos 20 puntos a la derecha e izquierda. En esa franja, se supone que el punto homólogo se va a encontrar, por tanto se genera un kernel sobre esos puntos y se va acumulando la confianza. Una vez recorrido todos los puntos, se devuelve aquel punto con mejor confianza. Cabe mencionar que ahora este proceso se realiza sobre un formato basado en HS.


# Resultados y Conclusiones
A través de los diferentes algoritmos desarrollados a lo largo de la práctica, se consigue representar la figura, pero con problemas.
Los principales problemas de la representación es que hay una parte que parece que no se representa bien. Además, parece como que la figura
se dibuja en el infinito. A pesar de esto, sí se ve cómo la representación es en 3D debido a la distancia entre los puntos:
[![vídeo 1]()](https://youtu.be/pZagpMImcqE).


Imágenes con 3000 y 5000 puntos de interés:
<div align="center">
<img width="480" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/5602f954-81d5-4e2f-87ab-79d0e41c3dc7">
<img width="480" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/7a31c61b-0909-4c8d-9c02-6076a866c7dc">
<div><span style="color: skyblue;">Reconstrucción 3D. Figuras</span></div>
</div> 

## Actualización
Se ha mejorado el código con el fin de mejorar los problemas mencionado anteriormente: punto de nubes en el infinito y parte del dibujo sin representar. Este nuevo código introduce la corrección de unos pequeños bugs que afectaban al funcionamiento. Dejo otro [fragmento](https://youtu.be/Q3EfJ6ktP1s) con la nueva algoritmia.


<div align="center">
<img width="480" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/7a06f1be-518a-4017-9f7a-53c58fffd404">
<img width="480" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/deba394d-e7cb-4469-b885-bf25da732af3">
<img width="480" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/8f52028d-bba0-4438-92db-bb1b9151b91d">
<img width="480" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/5021cd59-f10b-482e-b9ca-c37f53e04849">
<img width="480" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/08dd0a90-5e63-40df-9a3a-b4f99ef91178">
<div><span style="color: skyblue;">Reconstrucción 3D. Figuras</span></div>
</div> 

