# Práctica: Catapulta y Escaneo 3D 

**Materia:** Proyecto de Ingeniería I  
**Institución:** Universidad Iberoamericana Puebla  

---

## Resumen del Proyecto
Este proyecto final tuvo dos actividades principales:

1. **Catapulta impresa en 3D:** Diseñamos y armamos una catapulta capaz de aventar un proyectil mínimo 12 metros usando solo la fuerza de ligas elásticas.
2. **Escaneo 3D del equipo:** Escaneamos la cara de los 9 integrantes del equipo para convertirlas en figuritas impresas en 3D.

---

## 1. Cómo Diseñamos la Catapulta

La catapulta la armamos en **SolidWorks**, nos guiamos por el espacio exacto que ocupa cada una (una especie de cajita imaginaria alrededor de la pieza) para que todas encajaran bien al armarlas. Al terminar, guardamos los archivos en formato **STL** para mandar a imprimir y también los subimos a la página del proyecto para que se puedan girar y ver en 3D.

---

## 2. Qué Materiales Usamos y Cómo la Fabricamos

No todo se podía hacer solo con plástico impreso, así que mezclamos materiales para que aguantara bien los jalones y los golpes:

| Parte de la catapulta | Qué usamos / Cuánto | Para qué nos sirvió |
| ----- | ----- | ----- |
| Cuerpo principal | 6 piezas de plástico PLA | Es la estructura base de la catapulta, hecha en partes |
| Ligas | 4 ligas elásticas | Guardan la energía al estirarse para aventar el proyectil |
| Ejes del cucharón y del seguro | Varillas o ejes de aluminio | Aguantan los golpes y el jalón sin doblarse ni romperse como el plástico |
| Refuerzo al frente de la base | Una tabla de madera | Evita que la parte de enfrente se doble por la fuerza de las ligas |

Las piezas de plástico las imprimimos en una impresora **Prusa Core One**, preparando los archivos en **PrusaSlicer** con un **relleno giroide al 30%**. Este tipo de relleno hace que por dentro el plástico tenga ondas cruzadas (como un panal o red ondulada), lo que le da mucha resistencia ante jalones y golpes desde cualquier lado sin gastar tanto material ni hacer la pieza súper pesada.

> **⚠️ NOTA:**  
> Al jalar las ligas antes de disparar, toda la fuerza se cargaba en la parte de enfrente de la base y al principio se empezaba a doblar. Para arreglarlo, le pusimos un refuerzo y usamos el relleno giroide al 30% en las piezas de plástico de esa zona.

---

## 3. Cómo Funciona el Disparo

El mecanismo para lanzar es muy sencillo:

1. **Cargar:** Jalas hacia atrás el cucharón (donde va el proyectil) y con eso estiras las ligas.
2. **Trabar:** Enganchas un **seguro** contra la orilla del cucharón para que se quede tenso y no se suelte antes de tiempo.
3. **Disparar:** Sueltas el seguro, las ligas regresan rápido a su lugar y avientan el cucharón hacia adelante para lanzar el proyectil.

En el cucharón y en el seguro pusimos ejes de aluminio porque son los puntos donde pega más fuerte el movimiento cada vez que disparamos.

---

## 4. Qué Tan Lejos Llegó en las Pruebas

El proyecto pedía como mínimo **12 metros**. Hicimos pruebas poniendo las ligas con poca fuerza y con más fuerza:

| Fuerza de las ligas | Distancia que alcanzó |
| ----- | ----- |
| Menor tensión | 18 metros |
| Mayor tensión | 30 metros |

En las dos pruebas pasamos por mucho los 12 metros que nos pedían. El dibujito de la trayectoria que aparece en la página es solo para ilustrar cómo vuela, pero las distancias de 18 y 30 metros sí son reales de las pruebas que hicimos.

---

## 5. Cómo Hicimos el Escaneo 3D de los 9 Integrantes

Para convertir el rostro de cada persona del equipo en una figurita impresa en 3D, seguimos estos 4 pasos:

1. **Escanear la cara:** Tomamos el escaneo del rostro de cada integrante usando un escáner **Creality Ferret 02**.
2. **Arreglar el escaneo:** El escaneo sale como una red de triangulitos (malla) con partes chuecas o incompletas, así que lo revisamos y corregimos en **PrusaSlicer** para tapar huecos y mejorar la forma.
3. **Completar el cuerpo:** Le agregamos un cuerpo a la cara para que quedara como una figura completa y no solo un rostro flotando.
4. **Imprimir la figura:** Imprimimos las figuritas (de hasta 8 cm de alto) en una **Prusa MK4** usando plástico PLA rojo.

> **⚠️ NOTA:**  
> Al escanear siempre quedaban huecos en lugares difíciles, como debajo de la barbilla, detrás de las orejas o entre el cabello. El programa que prepara la impresión necesita saber bien qué es "por dentro" y qué es "por fuera" de la figura; si hay huecos abiertos, no lo entiende bien y no deja imprimir bien la pieza. Tapar y arreglar esos huecos fue lo que más paciencia y tiempo nos tomó de todo el proyecto.

En la página pusimos versiones más ligeras de las figuras para que cargue rápido, pero si alguien quiere los archivos completos para imprimir, ahí mismo puede descargar los **STL** aparte.

---
## Fotos
![Foto2](../imagenes/ca (1).png){loading=lazy}
![Foto3](../imagenes/ca (2).png){loading=lazy}
![Foto3](../imagenes/ca (3).png){loading=lazy}
![Foto3](../imagenes/plop.jpg){loading=lazy}
![Foto3](../imagenes/monigotes.png){loading=lazy}

---

## 6. Conclusion

- Cumplimos y superamos la meta: pedían 12 metros y llegamos hasta 30 metros tensando más las ligas.
- Hacer la catapulta por piezas separadas en vez de una sola fue un acierto porque pudimos imprimir cada parte en la mejor posición y cambiar solo la pieza que fallaba.
- Mezclar materiales (madera al frente, aluminio en los ejes y relleno giroide al 30% en el plástico) quitó el problema de que se doblara sin tener que volver a dibujar toda la pieza.
- Limpiar los escaneos de las caras y dejarlos cerrados para poder imprimir fue, por mucho, la tarea más tardada del proyecto.
- Con este proyecto juntamos todo el flujo de trabajo: diseñar en 3D, escanear, preparar para imprimir e imprimir.
- Como siguiente paso, en el equipo estamos diseñando dos catapultas diferentes más para compararlas con esta.