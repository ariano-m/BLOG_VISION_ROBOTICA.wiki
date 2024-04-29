<div align="center">
<img alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/d272caa7-806e-4fbb-814e-42783aa55317">
</div> 


-----

# Objetivo
Esta última práctica propone resolver un problema de autolocalización utilizando la cámara de nuestro 
dispositivo móvil a partir de marcadores ArUcO. Se trata de un proceso donde un  robot o un agente inteligente 
debe saber en qué parte del entorno se encuentra. Implícitamente, se tratará el problema del Perspective-n-Point 
donde se estimará la pose de la cámara a partir de N puntos 3D conocidos.


# Pasos a seguir
La resolución de este problema planteado consta de las siguientes etapas:
- Calibración cámara
- Proyección sistema de referencia. PnP
- Centro óptico y orientación. Autolocalización 3D

# Etapas
Durante esta sección se abordará cómo se ha desarrollado cada paso hasta obtener una solución. A continuación, se definen las etapas definidas:
- Calibración cámara
- Proyección sistema de referencia. PnP
- Centro óptico y orientación. Autolocalización 3D

## Calibración cámara
El primer paso consiste en la calibración de la cámara para poder asociar puntos del espacio 3D a píxeles
de la imagen. Para este caso, se ha seguido los apuntes de _José Buenaposada_ aportadas en la asignatura de
_Visión Tridimensional_, así como el tutorial de 
[OpenCV](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html). Por otra parte, se ha obtenido
un plantilla de un tablero de ajedrez con un tamaño de (8x12) y se han tomado un conjunto de tomas desde
diferentes posiciones y ángulos.

<div align="center">
<img width="971" alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/d830fc36-5263-4fce-b7f2-9153549e2ef0">
</div>

Tras obtener un conjunto de puntos 3D y un conjunto de puntos 2D de la imagen, se llama a la función de OpenCV
`cv2.calibrateCamera()` y se consigue la matriz de calibración: `K`,`R` y `T`. También, se obtiene la métrica
`RMS` que mide cómo de buena ha sido la calibración. La calibración para este caso no ha sido del todo buena
y se ha obtenido un valor de 5.08. 


## Proyección sistema de referencia. PnP
En esta fase, se quiere proyectar el sistema de referencia de la escena sobre la imagen. Este se trata
de un problema, conocido en inglés, como _Perspective-n-Point_. Se define los ejes de coordenadas del sistema
de referencia y, a través de `cv2.solvePnP(objectPoints, imgPoints, intrinsics, dist_coeffs)`, se obtienen
puntos 2D. A continuación, se pueden pintar sobre la imagen y obtener un resultado como el que se muestra abajo:

![imagen](https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/eab13e45-af53-4768-97d7-80faa64902ad)

## Centro óptico y orientación. Autolocalización 3D
Durante el movimiento de la cámara, siempre y cuando se detecte el marcador de la plantilla,
se puede extraer los vectores de rotación y traslación gracias al paso previo. Estas matrices, a partir
de la fórmula que se muestra abajo, permiten obtener el centro óptico en el escenario:

        C = -R.T @ tvec 

A partir de él, se puede pintar sobre un gráfico 3D. Asimismo, como por cada fotograma 
se obtiene una posición, se puede dibujar la trayectoria de la cámara durante una grabación o
emisión.

# Resultados
A continuación, se muestra el recorrido de la escena a partir del siguiente [vídeo](https://youtu.be/Nr4Ueu4xdpI):
<div align="center">
<img alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/e18ecd17-28fc-40fc-b941-b85c42130a37">
</div>


## Actualización
- Trazo del rayo y figura de la cámara. Vídeo en el siguiente [enlace](https://youtu.be/xppd6XPe234).

<div align="center">
<img alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/337310e6-2a12-4d58-adec-de80ae5f5d7b">
</div>

## Actualización 2
Estela del movimiento. Vídeo en el siguiente [enlace](https://youtu.be/QhDxjDM7vQk).


<div align="center">
<img alt="imagen" src="https://github.com/ariano-m/BLOG_VISION_ROBOTICA/assets/35432675/3eed28a8-79ff-4a3c-8b16-78159b3aad76">
</div>

