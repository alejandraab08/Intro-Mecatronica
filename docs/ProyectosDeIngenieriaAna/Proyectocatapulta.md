# Reporte de Proyecto Final: Diseño, Fabricación y Pruebas de Catapulta Impresa en 3D con Escaneo 3D

**Institución:** Universidad Iberoamericana Puebla (IBERO Puebla)  
**Asignatura:** Proyecto de Ingeniería I  
**Carrera:** Ingeniería Mecatrónica  
**Profesor:** Mtro. Oliver Ochoa  
**Proyecto:** Catapulta en PLA tensada con ligas, evolución con base giratoria/rondana (Catapulta 2) y flujo de escaneo 3D  

---

## Resumen Ejecutivo
El presente reporte documenta el desarrollo completo del proyecto final de **Proyecto de Ingeniería I**, centrado en el diseño mecánico modular en **SolidWorks**, la fabricación aditiva en **PLA** y la experimentación balística de una catapulta impulsada por la energía elástica acumulada en **ligas**. Mientras el requisito mínimo de alcance establecido para la prueba era de **12 metros**, las mediciones experimentales con distintos niveles de tensión alcanzaron **18 metros** (menor tensión) y hasta **30 metros** (mayor tensión), documentando además el reforzamiento estructural de la base, el uso de ejes de aluminio y la iteración hacia una segunda versión (**Catapulta 2**) equipada con una **rondana inferior** para mejorar el giro y la precisión de puntería. Asimismo, el documento integra el flujo de trabajo complementario del curso basado en **escaneo 3D** con **Creality Ferret**, edición y cierre de mallas en **PrusaSlicer**, e impresión de figuras en **Prusa MK4**.

---

## 1. Desempeño Balístico y Resultados de Alcance
El sistema de lanzamiento convierte la energía potencial elástica almacenada en las ligas tensadas en energía cinética del brazo/cucharón y del proyectil al liberarse el seguro de disparo.

| Condición / Métrica de Prueba | Valor / Resultado Registrado | Observación Técnica |
| :--- | :--- | :--- |
| **Alcance mínimo requerido** | **12 m** | Requisito base de la prueba de desempeño. |
| **Alcance con menor tensión** | **18 m** | Supera el umbral mínimo mediante configuración de tensión moderada en ligas. |
| **Alcance con mayor tensión (mejor tiro)** | **30 m** | Mayor acumulación de energía elástica al incrementar la tensión de las ligas. |
| **Configuración base del mecanismo** | 6 piezas modulares en PLA + 4 ligas + refuerzos | Almacenamiento de energía en ligas y liberación controlada mediante seguro y cordón. |

* **Relación tensión–alcance:** Al aumentar la tensión aplicada a las ligas, se incrementa la energía elástica disponible para impulsar el cucharón, lo que se traduce directamente en un mayor alcance horizontal del disparo (de 18 m hasta 30 m).

---

## 2. Arquitectura Mecánica, Diseño CAD y Evolución (Catapulta Base vs. Catapulta 2)

### 2.1. Diseño Modular en SolidWorks
La catapulta se modeló en **SolidWorks** como un **ensamble de seis piezas** exportadas de forma independiente a formato `.stl`. Diseñar la estructura como un ensamble de componentes separados ofrece dos ventajas operativas claras:
* Permite orientar cada pieza en la posición de impresión más favorable según su geometría y esfuerzos.
* Facilita el mantenimiento y reemplazo individual de cualquier pieza que sufra desgaste o fractura sin reimprimir toda la estructura.

### 2.2. Subensambles y Funciones Mecánicas
* **Bastidor y base estructural:** Soporta las cargas de reacción generadas al tensar las ligas y al detener el brazo en el disparo.
* **Brazo y cucharón:** Aloja el proyectil y gira para transferirlo hacia la trayectoria de lanzamiento.
* **Seguro de disparo y cordón:** Retiene el brazo/cucharón en posición cargada y permite liberarlo de forma controlada al accionar el cordón/mecanismo de disparo.
* **Ejes de aluminio:** El cucharón y el seguro giran sobre **ejes metálicos de aluminio**, elegidos por ofrecer mayor resistencia mecánica y al corte/desgaste que un perno o eje impreso en plástico.
* **Ligas de tensión:** Cuatro ligas (y configuraciones de tensión ajustables) acumulan la energía elástica necesaria para impulsar el disparo, superando los 12 m exigidos y alcanzando hasta 30 m.
* **Refuerzo de madera:** Debido a que la parte frontal de la base presentaba tendencia a deformarse bajo la carga de las ligas, se incorporó un **refuerzo de madera** en el frente para frenar esa deformación y estabilizar la estructura.

![Vista de la catapulta con refuerzo y sistema de tensión](../Imagenesana/catapulta1.png)

![Perfil lateral de la catapulta ensamblada](../Imagenesana/Catapultalado.png)

### 2.3. Segunda Versión: Catapulta 2 con Rondana Inferior
Se desarrolló una segunda versión (**Catapulta 2**) incorporando una **rondana en la parte inferior** para permitir el giro del conjunto y mejorar la **precisión** al orientar el disparo. En las fotografías de esta iteración se aprecia la estructura en PLA rojo, el cucharón, el eje metálico del mecanismo, el soporte/herraje inferior y el apoyo giratorio con rondana diseñado para facilitar la rotación y el ajuste fino de puntería.

![Versión Catapulta 2 con rondana inferior para giro y precisión](../Imagenesana/catapulta2.jpeg)

![Vista superior/frontal de la Catapulta 2 y su mecanismo](../Imagenesana/catapulta22.jpeg)

---

## 3. Fabricación Aditiva en PLA (Prusa Core One y PrusaSlicer)
Las piezas impresas de la catapulta se fabricaron en **PLA** utilizando la impresora **Prusa Core One** y se prepararon mediante laminado en **PrusaSlicer**.

* **Material:** Filamento **PLA** para las piezas estructurales y funcionales impresas.
* **Impresora de la catapulta:** **Prusa Core One**.
* **Software de laminado:** **PrusaSlicer**.
* **Patrón y porcentaje de relleno:** Relleno **giroide al 30%** (*30% gyroid infill*), seleccionado para resistir los esfuerzos del disparo y la tensión de las ligas de manera equilibrada en múltiples direcciones.
* **Refuerzo híbrido:** Combinación de piezas impresas en PLA (relleno giroide al 30%), ejes metálicos de aluminio y refuerzo de madera frontal para controlar la flexión de la base.

---

## 4. Flujo Complementario de Escaneo 3D y Manufactura de Figuras
Como parte del proyecto final y el flujo de trabajo de laboratorio del equipo, se ejecutó un proceso de **escaneo 3D** para capturar rostros y generar figuras tridimensionales impresas:

| Etapa / Herramienta | Función Principal en el Flujo | Detalle Técnico / Parámetro |
| :--- | :--- | :--- |
| **Creality Ferret** | Escáner 3D para capturar el rostro de cada integrante. | Captura geométrica inicial del rostro a partir del modelo real. |
| **PrusaSlicer** | Cierre de huecos, edición de geometría y laminado. | Reparación de mallas abiertas y preparación para impresión 3D. |
| **Prusa MK4** | Impresión de las figuras del equipo. | Figuras impresas con altura máxima de **8 cm**. |
| **Prusa Core One** | Impresión de las piezas de la catapulta. | Laminado con **PrusaSlicer** y relleno **giroide al 30%**. |

### Importancia del Cierre de Huecos en Mallas Escaneadas
Un escaneo facial rara vez produce una malla cerrada de forma automática, ya que quedan zonas sin cubrir por el ángulo de captura del escáner (por ejemplo, debajo de la barbilla, detrás de las orejas o en el cabello). Si una malla conserva huecos o aberturas, el software laminador no puede distinguir con certeza qué corresponde al interior sólido y qué al exterior, impidiendo una impresión correcta; por ello es indispensable **cerrar huecos y corregir la geometría** en **PrusaSlicer** antes de laminar e imprimir.

---

## 5. Conclusiones y Trabajo Futuro
* **Desempeño superior al mínimo:** La catapulta superó ampliamente los **12 m** requeridos, alcanzando **18 m** con menor tensión y **30 m** con mayor tensión en las ligas.
* **Modularidad y reparabilidad:** Modelar en **SolidWorks** como un ensamble de **seis piezas** en `.stl` permitió imprimir cada componente según sus requerimientos y sustituir piezas individuales ante fallas.
* **Refuerzo mecánico efectivo:** Combinar **PLA** con **relleno giroide al 30%**, **ejes de aluminio** y un **refuerzo de madera** en la parte frontal controló la deformación de la base bajo tensión.
* **Mejora de puntería en Catapulta 2:** La incorporación de la **rondana inferior** aporta capacidad de giro para mejorar la precisión del apuntamiento.
* **Limpieza de mallas en escaneo 3D:** Capturar con **Creality Ferret** es solo el inicio; cerrar huecos y validar la geometría en **PrusaSlicer** antes de imprimir en **Prusa MK4** (hasta **8 cm** de alto) es clave para obtener sólidos imprimibles.
* **Próximos pasos:** Continuar comparando iteraciones y diseños adicionales de catapultas para evaluar repetibilidad, precisión y alcance bajo distintas configuraciones.
[zipcatapulta](../Imagenesana/Catapulta.zip)
[zipballezippersonitas](../Imagenesana/Figuras_equipo.zip)