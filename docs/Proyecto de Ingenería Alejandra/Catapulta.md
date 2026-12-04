# Práctica: Catapulta y Escaneo 3D del Equipo

**Materia:** Proyecto de Ingeniería I  
**Institución:** Universidad Iberoamericana Puebla  
**Profesor:** Oliver Ochoa

---

## Resumen del Proyecto
Este proyecto final tuvo dos partes. La primera fue diseñar y fabricar una **catapulta impresa en 3D**, capaz de lanzar un proyectil al menos 12 metros usando solo la energía de unas ligas elásticas. La segunda fue hacer un **escaneo 3D del rostro** de cada uno de los 9 integrantes del equipo, para convertirlos en figuras impresas.

---

## 1. Diseño de la Catapulta

La catapulta se modeló en **SolidWorks** como un ensamble, es decir, en vez de dibujar una sola pieza sólida, se diseñó pieza por pieza para que encajaran entre sí. Esto tiene una ventaja importante: si una pieza se rompe durante las pruebas, solo hay que reimprimir esa pieza y no toda la catapulta completa. Las dimensiones de cada parte se tomaron de la caja que envuelve justo a cada pieza (su "caja envolvente"), para que todo calzara bien al ensamblarse.

El diseño final se exportó a formato STL para poder imprimirlo, y se puede ver también en un visor 3D interactivo dentro de la página del proyecto.

---

## 2. Materiales y Fabricación

La catapulta se construyó con una combinación de piezas impresas y refuerzos de otros materiales, elegidos para resolver problemas específicos:

| Componente | Material / Cantidad | ¿Para qué sirve? |
| ----- | ----- | ----- |
| Cuerpo de la catapulta | 6 piezas en PLA | Estructura principal, impresa por partes |
| Ligas elásticas | 4 piezas | Almacenan la energía que impulsa el lanzamiento |
| Ejes del cucharón y el seguro | Aluminio | Soportan el esfuerzo del disparo sin deformarse, a diferencia de un eje impreso |
| Refuerzo frontal de la base | Tabla de madera | Evita que la base se deforme por la tensión de las ligas |

Las piezas se imprimieron en una **Prusa Core One**, laminadas con el programa **PrusaSlicer**, usando un **relleno giroide al 30%**. Este tipo de relleno forma una estructura interna en forma de ondas entrelazadas, que resiste bien los golpes y la tensión sin importar desde qué dirección vengan, por lo que era ideal para una pieza que recibe tanto el jalón de las ligas como el golpe del disparo.

> **⚠️ Punto Crítico del Proceso (Deformación de la Base):**  
> La parte frontal de la base era la que más sufría, porque ahí se concentra toda la tensión de las ligas antes del disparo. Al principio se deformaba con el uso. La solución fue reforzarla con una tabla de madera, combinada con el relleno giroide al 30% en las piezas impresas de esa zona.

---

## 3. Mecanismo de Disparo

El disparo funciona con un sistema simple de seguro y cucharón:

1. El cucharón (donde va el proyectil) se jala hacia atrás, estirando las ligas elásticas.
2. Un **seguro** se traba contra el extremo del cucharón, manteniéndolo en esa posición bajo tensión.
3. Al soltar el seguro, las ligas regresan de golpe el cucharón a su posición original, lanzando el proyectil.

Tanto el cucharón como el seguro llevan ejes de aluminio, precisamente porque son las piezas que reciben el impacto directo del disparo una y otra vez.

---

## 4. Pruebas y Resultados

El requisito mínimo del proyecto era alcanzar **12 metros** de distancia. Se probó la catapulta con dos niveles de tensión en las ligas:

| Tensión de las ligas | Distancia alcanzada |
| ----- | ----- |
| Menor tensión | 18 metros |
| Mayor tensión | 30 metros |

En ambos casos se superó por mucho el mínimo pedido. La trayectoria que se muestra en la documentación del proyecto es solo ilustrativa, pero las distancias reportadas sí corresponden a mediciones reales de las pruebas.

---

## 5. Escaneo 3D del Equipo

La segunda parte del proyecto consistió en escanear el rostro de cada uno de los 9 integrantes del equipo y convertirlo en una figura impresa en 3D. El proceso se hizo en 4 pasos:

1. **Escaneo:** se capturó el rostro de cada integrante con un escáner **Creality Ferret 02**.
2. **Edición:** el escaneo (que llega como una malla con imperfecciones) se corrigió en **PrusaSlicer**, cerrando huecos y arreglando la geometría.
3. **Cuerpo 3D:** se completó la figura para que tuviera un cuerpo entero y no solo la cara.
4. **Impresión:** las figuras, de hasta 8 cm de altura, se imprimieron en una **Prusa MK4** usando PLA de color rojo.

> **⚠️ Punto Crítico del Proceso (Mallas con Huecos):**  
> Los escaneos siempre salían con huecos en zonas difíciles de capturar, como debajo de la barbilla, detrás de las orejas y entre el cabello. El problema es que el programa que prepara el modelo para imprimir (el laminador) necesita saber claramente qué es "adentro" y qué es "afuera" de la figura; si la malla tiene huecos, no puede distinguirlo y la pieza no se puede imprimir. Por eso cerrar esos huecos en la edición fue el paso que más trabajo costó de todo el proyecto.

Para que la página cargara rápido, el visor 3D muestra versiones simplificadas de las figuras, pero los archivos STL completos están disponibles para descargarse aparte.

---

## 6. Conclusiones y Aprendizajes

* La meta se superó ampliamente: se pedían 12 metros como mínimo y se llegó hasta 30 metros con mayor tensión en las ligas.
* Diseñar la catapulta como un ensamble de piezas separadas, en vez de una sola pieza, permitió imprimir cada una en la orientación que más convenía y reemplazar solo la pieza dañada cuando algo fallaba.
* Combinar materiales (madera para refuerzo, aluminio para los ejes, relleno giroide al 30% en el resto) resolvió los problemas de deformación sin necesidad de rediseñar toda la pieza.
* Limpiar las mallas del escaneo facial y asegurarse de que el modelo fuera un sólido imprimible fue, por mucho, la parte que más tiempo tomó del proyecto.
* Todo el proyecto conectó varias herramientas en una sola cadena de trabajo: diseño en CAD, escaneo 3D, laminado e impresión.
* Como siguiente paso, el equipo está diseñando otras dos catapultas distintas para compararlas con esta.
