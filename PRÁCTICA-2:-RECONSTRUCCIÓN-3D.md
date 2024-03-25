
<div align="center">
<img alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/a7101c06-ebb6-4163-a2e3-4ade06ca9de9">
</div> 


-----

# Objetivo

En esta nueva práctica, se plantea un problema de reconstrucción 3D 
a partir de dos imágenes estéreo. La motivación principal de este problema consiste en 
entender la teoría relacionada con la geometría y la restricción epipolar. En el siguiente [enlace](http://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/3d_reconstruction
) se encuentra el enunciado de la práctica y el software necesario para desarrollarla.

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
el proceso de matching, mientras que la segunda función se identifica el punto con mayor correlación respecto al punto de
interés.

## Triangulación y Representación






