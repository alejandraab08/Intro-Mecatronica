# Práctica: Automatización de un Carrito Robótico

**Materia:** Introducción a la Mecatrónica  
**Institución:** Universidad Iberoamericana Puebla  
**Proyecto:** Carro Miranda — Equipo Miranda's Team

---

## Resumen del Proyecto
Esta práctica documenta la automatización de un **carrito robótico autónomo para fútbol de robots**. La idea es que el carrito "vea" la cancha con una cámara, encuentre una pelota verde y la empuje hasta la portería rival sin que nadie lo controle manualmente. Para lograrlo se combinó visión por computadora, electrónica de control y un sistema mecánico de tracción diferencial con un mecanismo de patada.

---

## 1. Electrónica y Hardware

El cerebro del carrito es un microcontrolador **ESP32**, elegido porque ya trae Bluetooth integrado y es lo bastante rápido para recibir órdenes de movimiento muchas veces por segundo.

* **Comunicación:** El ESP32 se anuncia por Bluetooth clásico con el nombre `CARRO_VISION`. Si no recibe una orden de movimiento en 0.5 segundos, detiene los motores automáticamente (esto se llama *failsafe* y evita que el carrito salga disparado si se corta la conexión).
* **Control de Motores:** Se usó un driver **TB6612FNG**, que es el intermediario entre el ESP32 (que da señales de bajo voltaje) y los motores (que necesitan más corriente de la que el microcontrolador puede entregar directamente). Trabaja con PWM a 20 kHz, lo que permite variar la velocidad de cada rueda por separado.
* **Tracción:** Dos motores TT con **tracción diferencial**, es decir, para girar simplemente se hace que una rueda gire más rápido que la otra, igual que un tanque.
* **Mecanismo de Tiro:** Un servomotor **SG90** mueve una paleta que patea la pelota: gira 90° en 120 milisegundos y luego tarda 300 ms en "recargarse" antes de poder patear de nuevo.
* **Alimentación:** Dos baterías LiPo de 3.7 V (1200 mAh), que se cargan con un módulo TP4056 y se pueden apagar con un interruptor físico.
* **Visión:** Una cámara colocada arriba de la cancha (en un soporte de celular) detecta marcadores **ArUco** pegados al carrito para saber dónde está y hacia dónde apunta, y detecta una pelota verde de 8 cm por su color.

---

## 2. Mecánica y Armado

El diseño se hizo en **SolidWorks** y se imprimió en PLA:

* **Base:** 130 x 150 x 4 mm, donde se montan el ESP32, el driver y la electrónica.
* **Carrocería:** 193 x 111 x 131 mm, que cubre y protege los componentes.
* **Paleta de tiro:** 86 x 35 x 6 mm, unida al servo.
* **Pinza frontal en forma de V:** sostiene la pelota para que el carrito la pueda "atrapar" con precisión antes de patear.

El carrito completo mide 20 x 15 cm en la cancha. Varias piezas (el ESP32, el driver, los motores, el servo y la base) se reutilizaron de un proyecto anterior del curso, en lugar de fabricarlas desde cero.

---

## 3. Software y Lógica de Control

El programa que controla todo el sistema está escrito en **Python** con la librería **OpenCV** para procesar lo que ve la cámara, y se comunica con el ESP32 por Bluetooth usando la librería pySerial.

### Flujo de Procesamiento (por cada imagen de la cámara)

1. **Captura:** se toma una imagen de la cancha (640 x 360 px, 30 veces por segundo).
2. **Ubicación del carrito:** se detecta el marcador ArUco para saber dónde está y hacia dónde mira.
3. **Ubicación de la pelota:** se detecta la pelota verde por su color.
4. **Predicción:** se calcula hacia dónde se va a mover el carrito en los próximos instantes.
5. **Estrategia:** se decide si avanzar, girar o patear.
6. **Envío de orden:** la decisión se manda al ESP32 por Bluetooth.

### Tabla de Comandos Enviados al ESP32

| Comando | Función |
| ----- | ----- |
| `M,izq,der` | Mueve el carrito, indicando la velocidad de cada rueda (de -255 a 255) |
| `K` | Activa la patada |
| `S` | Detiene el carrito de inmediato |

> **⚠️ Punto Crítico del Proceso (Predicción de Movimiento):**  
> Entre el momento en que la cámara ve algo y el momento en que el carrito reacciona, pasan aproximadamente 0.13 segundos. Sin corregir este retraso, el carrito se pasaba de largo al girar, como un coche que frena tarde. Por eso el programa no solo usa la posición actual del carrito, sino que predice dónde va a estar un instante después y ajusta la orden con base en esa predicción. Esta corrección fue el cambio que más mejoró el control.

El programa pasó por **45 versiones**. En cierto punto, una versión llegó a tener casi 1,500 líneas de código, lo cual se volvió difícil de mantener, así que se reescribió usando unidades de medida más claras (todo en función del tamaño del marcador ArUco, para que el sistema funcionara sin importar qué cámara se usara).

También se hizo un **simulador** que reproduce al carrito y a la pelota en pantalla, para probar y ajustar la estrategia sin gastar baterías ni desgastar el carrito real.

---

## 4. Pruebas y Resultados

Se midió el tiempo que tardaba el carrito en anotar un gol, comparando una versión anterior del programa contra la versión final:

| Versión | Tiempo para anotar |
| ----- | ----- |
| Versión intermedia | 16.9 segundos |
| Versión final | 4.2 segundos |

También se corrieron simulaciones de 80 partidos completos para probar la estrategia sin usar el carrito físico:

| Versión | Goles anotados (de 80) | Balones perdidos |
| ----- | ----- | ----- |
| Intermedia | 71 | 421 |
| Final | 80 | 97 |

Durante las pruebas con el carrito real se detectaron algunos problemas: un autogol durante las pruebas, un atasco contra el tripié de la cámara (que el carrito interpretó como una pared), y que el carrito se pasara de velocidad al usar las baterías LiPo, lo que obligó a ajustar el frenado.

---

## 5. Costos

| Concepto | Costo aproximado |
| ----- | ----- |
| Soporte de cámara, pelota, pinza impresa, marcadores ArUco y cables | $300 MXN |
| Baterías LiPo | $220 MXN |
| Cargador TP4056 | $40 MXN |
| **Total** | **$560 MXN** |

---

## 6. Equipo de Trabajo

* **Roberto Alejandro Cruz Ortiz:** líder técnico; desarrolló el software de visión y control, el firmware del ESP32 y el simulador.
* **Alejandra Aguirre Beirana:** diseño mecánico y montaje del carrito.
* **Paola Ana Gómez Jaramillo:** armado de la cancha y las porterías, cámara e iluminación, y pruebas.
* **Belem Mixcoatl Palestino:** electrónica, soldadura, alimentación y documentación.

---

## 7. Conclusiones y Trabajo Futuro

* Medir bien las piezas y los tiempos antes de ajustar el programa evitó muchos errores: la mayoría de las fallas venían de medidas incorrectas, no de errores de lógica.
* En un carrito rápido, hasta un retraso pequeño entre lo que la cámara ve y lo que el carrito hace (0.13 s) afecta mucho el control, y corregirlo con predicción fue la mejora más importante.
* Simplificar el código, en lugar de seguir agregándole cosas, permitió avanzar más rápido.
* Probar primero en un simulador que se comporta como el carrito real ahorró baterías y tiempo de pruebas físicas.
* El diseño mecánico y el programa de control no se pueden pensar por separado: las decisiones de uno afectan directamente al otro.
* Como trabajo futuro, el equipo planea alargar los brazos de la pinza en V, inclinar más la cámara y agregar un modo de defensa para el carrito.
