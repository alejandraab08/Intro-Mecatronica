# Molding and Casting: Moldeo en Silicón y Vaciado en Resina

**Institución:** Universidad Iberoamericana Puebla (IBERO Puebla)  
**Asignatura:** Proyecto de Ingeniería I  
**Carrera:** Ingeniería Mecatrónica  
**Profesor:** Mtro. Oliver Ochoa  
**Integrantes:** Ana Paola Gómez Jaramillo y Carlos Mario  
**Práctica:** Manufactura Aditiva (MSLA), Moldeo en Silicón RTV y Vaciado de Resina Poliéster  

---

## Resumen Ejecutivo
El presente reporte documenta el proceso integral de manufactura indirecta para la reproducción de una geometría orgánica tridimensional ("Pato Alien"). El flujo de ingeniería abarcó desde la optimización topológica de mallas poligonales en **Blender** y el modelado paramétrico de contramoldes bipartitos en **SolidWorks**, hasta la fabricación aditiva mediante estereolitografía enmascarada (MSLA) en una impresora **Elegoo Saturn** utilizando resina *Anycubic ABS-Like Pro 2*. Posteriormente, se fabricó un molde flexible bipartito de caucho de silicón vulcanizado a temperatura ambiente (RTV) dosificado mediante cubicación volumétrica, finalizando con el vaciado de dos prototipos funcionales en resina poliéster (uno cristalino y otro pigmentado en azul translúcido), además de la observación comparativa de fundición de estaño en arena verde.

---

## 1. Fundamentos Teóricos: Moldeo vs. Vaciado
Aunque en la industria manufacturera suelen emplearse de forma complementaria, el moldeo (*Molding*) y el vaciado (*Casting*) responden a principios físicos y operacionales distintos:

| Criterio Técnico | Moldeo (*Molding*) | Vaciado (*Casting*) |
| :--- | :--- | :--- |
| **Definición del Proceso** | Un material líquido, viscoso o maleable es introducido en una cavidad para adoptar su geometría mediante enfriamiento o reticulación química. | Un material en estado líquido (metal fundido, resina termoestable o elastómero) se vierte por gravedad o presión en un molde previamente conformado. |
| **Naturaleza del Molde** | Generalmente rígido o semirrígido (acero, aluminio, resinas fotocuradas o cera maquinada). | Puede ser permanente (metal, silicón RTV) o desechable (arena sílica/verde, yeso, cerámica). |
| **Aplicación en Práctica** | Conformado del caucho de silicón líquido sobre el contramolde maestro impreso en 3D. | Vertido de resina poliéster catalizada dentro del molde flexible de silicón y colado de estaño fundido en arena verde. |

---

## 2. Comparativa de Referencia: Maquinado en Cera vs. Impresión 3D en Resina (MSLA)
En el contexto de la práctica y la referencia del curso, para obtener un contramolde se contrasta la ruta de impresión 3D en resina utilizada en este trabajo frente a la alternativa de maquinado en cera.

| Parámetro | Maquinado en Cera (Referencia) | Impresión 3D MSLA (Proceso Realizado) |
| :--- | :--- | :--- |
| **Equipo Utilizado** | Fresadora / Router CNC para cera de maquinado. | Impresora 3D **Elegoo Saturn** + Estación de lavado y curado UV. |
| **Software CAM / Slicer** | Software CAM (ej. VCarve 3D para trayectorias). | Software laminador (Chitubox / Lychee Slicer). |
| **Tiempo de Referencia** | ~1 hora 54 minutos. | ~1 hora 43 minutos de impresión (más lavado con IPA y curado UV). |
| **Ventajas Técnicas** | Material reutilizable (la viruta puede fundirse nuevamente) y no requiere desmoldante para el silicón. | Alta resolución en geometrías orgánicas complejas, socavados suaves y excelente acabado superficial. |
| **Limitaciones** | Restricción geométrica por el diámetro de la herramienta de corte. | Volumen de construcción limitado y necesidad de post-procesado químico con alcohol isopropílico (IPA). |

---

## 3. Parte I: Optimización Digital, Diseño CAD y Manufactura Aditiva

### 3.1. Reducción de Malla y Diseño del Contramolde
1. **Decimación Poligonal en Blender:** El archivo digital original del "Pato Alien" contaba con una malla excesivamente densa que saturaba la capacidad de cómputo al intentar convertirlo a un sólido paramétrico. Se importó el modelo en **Blender** y se aplicó la reducción de triángulos (*Decimate*), logrando disminuir significativamente el peso computacional sin comprometer los rasgos anatómicos de la figura, exportando el resultado en formato `.stl`.
2. **Modelado en SolidWorks:** El archivo `.stl` se importó en **SolidWorks** convirtiendo la malla superficial en un cuerpo sólido editable. A partir de esta geometría se diseñó el contramolde bipartito: dos cajas perimetrales abiertas con medio pato centrado en el fondo de cada una. En los bordes superiores de las paredes se integraron **registros hemisféricos** (llaves mecánicas de alineación) destinados a asegurar el ensamblaje exacto de las dos mitades del futuro molde de silicón.

### 3.2. Impresión 3D en Resina (Elegoo Saturn) y Post-Procesado
Para la fabricación física del contramolde se empleó la impresora de fotopolimerización **Elegoo Saturn** cargada con resina **Anycubic ABS-Like Resin Pro 2 (Gray)**, elegida por su estabilidad dimensional y resistencia mecánica frente a esfuerzos de desmolde.

![Resina utilizada para la impresión 3D](../Imagenesana/absresin.jpeg)

* **Orientación Estratégica a 45°:** En el software laminador, las piezas del contramolde se inclinaron a **45° respecto a la plataforma de impresión**. Esta orientación minimiza el área transversal impresa en cada capa, reduciendo drásticamente las fuerzas de succión contra la película FEP del tanque y previniendo el alabeo en las paredes de la caja.
* **Parámetros de Laminado de Referencia (MSLA):**
  * **Altura de capa:** $0.05\text{ mm}$ (alta definición superficial).
  * **Tiempo de exposición normal:** $2\text{ s}$ por capa.
  * **Capas base:** $6\text{ capas}$ a $23\text{ s}$ de exposición para máxima adherencia a la cama.
* **Lavado y Curado UV:** Al concluir la impresión, las piezas se retiraron de la plataforma con espátula y se sumergieron en **alcohol isopropílico (IPA)** para disolver toda la resina líquida no polimerizada. Posteriormente, se sometieron a un ciclo de post-curado en cámara de luz ultravioleta durante **10 minutos** (el protocolo estándar del laboratorio contempla entre 10 y 20 minutos según el espesor) para alcanzar la reticulación total y evitar que componentes residuales de la resina inhibieran la vulcanización del silicón.

![Contramolde impreso en resina gris](../Imagenesana/contramolde.jpeg)

---

## 4. Parte II: Cubicación Volumétrica y Fabricación del Molde de Silicón

### 4.1. Cubicación mediante Desplazamiento de Agua
Antes de preparar los polímeros, se realizó la cubicación exacta de la cavidad del contramolde llenándola con agua y midiendo el líquido desplazado en un vaso graduado. Este procedimiento permitió determinar el volumen real requerido para cubrir por completo la figura y garantizar un espesor de pared estructural en el molde, evitando desperdicios de material.

### 4.2. Formulación y Vulcanización del Caucho de Silicón (RTV)
Se utilizó caucho de silicón para moldes marca **Xper** (*Especialidades Químicas para el Poliéster, S.A. de C.V.*), formulado mediante pesado en báscula digital de precisión:

* **Preparación del Contramolde:** Se aplicó una película delgada de agente desmoldante (vaselina) en toda la superficie interna del contramolde de resina gris para prevenir la adhesión química o mecánica durante la extracción.
* **Proporciones Estequiométricas:** De acuerdo con la ficha técnica del fabricante (y tomando como referencia una mezcla estándar de $250\text{ g}$ utilizada en el taller para caucho P48/Xper), la formulación sigue la relación:
  * **Caucho de silicón base:** $70\% - 95\%$ en peso.
  * **Diluyente de silicón (opcional):** Hasta $5\%$ (o hasta $28\%$ en cauchos de alta viscosidad como el P48) para disminuir la viscosidad y facilitar la copia de microdetalles.
  * **Catalizador TP:** Dosificado estrictamente entre el **$2\%$ y el $3\%$** respecto al peso total de la mezcla.

![Especificaciones e instrucciones del caucho de silicón](../Imagenesana/silicon.jpeg)

* **Mezclado, Vertido y Desmolde:** Se integró el catalizador con movimientos envolventes lentos para minimizar la oclusión de aire. El vertido se ejecutó en un hilo fino y continuo desde una esquina del contramolde, dejando que el elastómero fluyera por gravedad cubriendo el modelo de abajo hacia arriba. Tras el tiempo de vulcanización a temperatura ambiente, se desmoldaron las dos mitades flexibles con sus respectivos registros de alineación.

![Molde de silicón obtenido tras el desmolde](../Imagenesana/molde.jpeg)

---

## 5. Parte III: Vaciado de Resina Poliéster y Análisis de Curado

Con el molde bipartito de silicón terminado, se ensamblaron ambas caras haciendo coincidir las llaves hemisféricas y se aseguraron perimetralmente con ligas elásticas de alta tensión para sellar la línea de partición y evitar fugas por presión hidrostática. Nuevamente se cubicó el volumen interno hueco con agua (secando perfectamente el interior con aire antes del vaciado).

### 5.1. Control de Catalizador y Reacción Exotérmica
Se fabricaron dos versiones del prototipo utilizando **resina poliéster cristal** activada con peróxido orgánico (catalizador para poliéster / MEKP):
1. **Ajuste de Dosificación del Catalizador:** En prácticas de vaciado de resina poliéster, una dosificación insuficiente (por ejemplo, al $1\%$) provoca que la polimerización quede incompleta, dejando la pieza viscosa o pegajosa. En nuestra primera mezcla, al notar que la resina tardaba en alcanzar la fase de gelificado rígido, se realizó una corrección agregando una ligera cantidad adicional de catalizador (llevándolo al rango efectivo del **$2\%$**), logrando un curado completo al $100\%$.
2. **Termodinámica del Curado:** La reticulación de la resina poliéster es una reacción **fuertemente exotérmica**. Al activarse el peróxido, la temperatura interna del molde se elevó considerablemente, disminuyendo momentáneamente la viscosidad de la resina y provocando la formación y ascenso de microburbujas de gas antes de solidificar por completo.

![Catalizador utilizado para la resina poliéster](../Imagenesana/catalizadore.jpeg)

![Proceso de vaciado y sujeción del molde con ligas](../Imagenesana/resinamolde.jpeg)

### 5.2. Prototipos Finales Obtenidos
* **Prototipo 1 (Resina Poliéster Cristalina):** Pieza totalmente transparente que permite inspeccionar el interior del sólido, evidenciando la distribución interna y el atrapamiento residual de microburbujas generadas durante el pico exotérmico.
* **Prototipo 2 (Resina Poliéster Pigmentada):** Pieza formulada con pigmento líquido azul translúcido integrado antes de catalizar. Presenta un acabado superficial brillante, coloración homogénea y una fiel reproducción de las alas y el pico del modelo CAD.

![Resultado final del pato en resina pigmentada azul](../Imagenesana/patalaz.jpeg)

![Resultado final del pato en resina transparente](../Imagenesana/patalcler.jpeg)

---

## 6. Evidencia Complementaria de Taller: Fundición de Estaño en Arena Verde
De manera paralela en el laboratorio de manufactura, se observó el proceso de fundición de metales de bajo punto de fusión mediante el vaciado de **estaño fundido** en moldes desechables de **arena verde** (arena sílica aglutinada con bentonita y humedad controlada):
1. **Compactación:** Apisonado manual de la arena verde alrededor del modelo dentro de cajas de moldeo bipartitas, tallando canales de alimentación (bebederos) y respiraderos.
2. **Fusión y Colado:** Calentamiento del estaño en crisol dentro del horno de fundición y vertido controlado en la cavidad de arena.
3. **Protocolo de Seguridad Industrial:** A diferencia del trabajo con polímeros (donde se requiere bata, guantes de nitrilo y mascarilla para vapores orgánicos), la fundición exige equipo aluminizado/térmico: guantes de carnaza, mandil de seguridad, calzado cerrado y careta facial completa, manipulando el crisol exclusivamente mediante pinzas metálicas de sujeción.

![Equipo de protección personal en el laboratorio](../Imagenesana/Materialcuidado.jpeg)

![Proceso complementario de fundición y moldeo en arena](../Imagenesana/arenaymetal.jpeg)

---

## 7. Análisis de Fallas Críticas y Lecciones de Diseño (DFM)

El análisis post-manufactura permitió identificar dos fallas críticas de ingeniería que condicionaron el desmolde y el acabado interno de las piezas:

1. **Formación de "Candados Mecánicos" en las Antenas (Error Geométrico):**
   * **Causa Raíz:** El modelo del "Pato Alien" poseía dos antenas superiores extremadamente delgadas rematadas con esferas en sus extremos. Al no contar con ángulos de salida positivos y quedar inmersas dentro de la masa de silicón, estas geometrías funcionaron como **candados mecánicos** (socavados severos).
   * **Consecuencia:** Al intentar separar el contramolde de resina rígida y posteriormente al extraer los patos de poliéster solidificado, el silicón quedó anclado en el cuello de las antenas, provocando el desgarre localizado del elastómero y la fractura de las antenas en las réplicas finales.
   * **Solución de Ingeniería:** Rediseñar el plano de partición del molde para que cruce exactamente por el eje longitudinal de las antenas, o bien incrementar el diámetro de sus bases incorporando un ángulo de desmoldeo mínimo de $2^\circ$ a $3^\circ$.

2. **Oclusión de Burbujas y Gestión Térmica:**
   * **Causa Raíz:** El ajuste manual de catalizador aceleró la cinética de reacción, incrementando el pico exotérmico y provocando micro-ebullición del estireno monómero antes de que las burbujas lograran escapar por el bebedero.
   * **Solución de Ingeniería:** Dosificar el catalizador exactamente al $2\%$ utilizando una báscula analítica ($0.01\text{ g}$), desgasificar la mezcla en cámara de vacío previo al vaciado y diseñar respiraderos (*vents*) en los puntos más altos de la cavidad (cabeza y cola del pato) para evacuar el aire desplazado.

---

## 8. Conclusiones
* La combinación de **Blender** (decimación de mallas) y **SolidWorks** (modelado paramétrico de cajas y registros) constituye un flujo robusto para preparar modelos orgánicos complejos hacia manufactura aditiva.
* La impresión 3D MSLA en **Elegoo Saturn** con inclinación a **45°** y curado UV de **10 minutos** proporciona modelos maestros dimensionalmente estables y con excelente resolución superficial.
* La **cubicación volumétrica con agua** es un método práctico, económico y exacto para calcular las masas de caucho de silicón y resina poliéster, optimizando el uso de insumos químicos.
* La dosificación precisa del catalizador (al **$2\%$** en resina poliéster y **$2\% - 3\%$** en silicón) es el parámetro crítico que gobierna la transición de fase: porcentajes menores inhiben el curado total, mientras que excesos desencadenan reacciones exotérmicas agresivas con atrapamiento de burbujas.
* Todo diseño destinado a moldeo debe someterse a una revisión de **Diseño para la Manufactura (DFM)** para eliminar socavados y candados mecánicos antes de fabricar el herramental.

