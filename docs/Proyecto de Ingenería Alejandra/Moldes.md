# Práctica: Fabricación de Moldes

**Materia:** Proyecto de Ingeniería I   
**Institución:** Universidad Iberoamericana Puebla

---

## Resumen del Proyecto
En esta práctica se aborda el proceso completo de manufactura para la reproducción de piezas tridimensionales mediante el uso de moldes flexibles de caucho de silicona y contramoldes rígidos impresos en resina. Como modelo base se utilizó una figura de un **pato de halloween**, enfrentando retos de salida de pieza (desmolde), prevención de candados geométricos y alineación entre caras del molde.

En una segunda parte se describe la elaboración de un **molde de arena verde** (que no es verde) para obtener piezas de metal. A diferencia del silicón que es el método más común para trabajar con metal fundido.

---

## 1. Fundamentos Teóricos: Contramoldes, Candados y Ensamble

Antes de diseñar el contramolde, es fundamental realizar un análisis geométrico de la pieza original para garantizar la correcta extracción de la réplica:

* **Identificación de Candados:** Se analizaron las protuberancias y cavidades del pato de Halloween que impiden la salida de la pieza sin romper o deformar permanentemente un molde rígido. La flexibilidad del silicón compensa ciertos candados, pero exige planificar la partición del molde en varias secciones (en este caso fueron 2).
* **Diseño del Contramolde Impreso en Resina:** Para la geometría del contramolde en **SolidWorks**, se tomó como referencia el modelo 3D del pato de Halloween cortado a la mitad, sobre el cual se adjuntó una caja por su perímetro para delimitar el volumen del silicón.
* **Registros de Alineación:** Se integraron pares de medias esferas macho-hembra en las caras de contacto del contramolde. Estos sistemas de encaje garantizan que las dos mitades del molde embonen perfectamente sin desplazamientos en la línea de partición.

---

## 2. Preparación y Mezcla del Molde de Caucho de Silicona

La formulación precisa de la mezcla es clave para garantizar fluidez, elasticidad y una buena replicación de los detalles del modelo.

### Tabla de Formulación de la Mezcla

| Componente | Proporción |
| ----- | ----- |
| **Caucho de Silicona** | 80% |
| **Diluyente** | 20% |
| **Catalizador Rápido** | 2% |

> **⚠️ Punto Crítico del Proceso (Catalizado):**  
> Al añadir el 2% de catalizador de secado rápido, el tiempo de trabajo se reduce significativamente. Es obligatorio incorporar y mezclar los componentes de forma vigorosa e inmediata, y verter la mezcla dentro del contramolde con rapidez para evitar que comience el proceso de gelificación (cuajado) dentro del contenedor de mezcla.

---

## 3. Proceso de Colado y Pieza Final en Yeso

1. **Alineación de Cavidades:** Se acoplaron las caras del molde utilizando los encajes de medias esferas como guía precisa.
2. **Sujeción de Molde:** Se apretaron y sujetaron las dos mitades del molde utilizando ligas elásticas para contrarrestar la presión del líquido y evitar filtraciones o rebabas.
3. **Vertido del Yeso:** Se preparó la mezcla de yeso en la consistencia requerida y se vertió por la boca de entrada del molde, dando pequeños golpes de asentamiento para liberar posibles microburbujas.
4. **Desmoldeo:** Transcurrido el tiempo de cuajado, se retiraron las ligas, se liberaron las caras del molde y se retiró el molde, obteniendo la figura del pato de Halloween con excelente nitidez en sus acabados.

---

## 4. Fundamentos del Molde de Arena Verde

La arena verde no se llama así por su color, sino porque se usa **húmeda**, tal como se mezcla, sin hornearla ni secarla. Con ella se forma una cavidad con la forma de la pieza dentro de una caja, y ahí se vierte el metal fundido. Cuando el metal se enfría, la arena se rompe para sacar la pieza, por lo que el molde es **desechable**, aunque el modelo y la arena se pueden volver a usar.

Antes de moldear hay que revisar algunos puntos del modelo y del molde:

* **Modelo:** Es una copia de la pieza que queremos obtener (puede ser impresa en 3D, de madera o incluso una pieza ya existente). Se hace un poco más grande que la medida final porque el metal se encoge al enfriarse; en el caso del aluminio se suele aumentar alrededor de 1.3%.
* **Ángulo de Salida:** Las paredes del modelo deben tener una ligera inclinación (de 1 a 3 grados) para que al sacarlo no arrastre la arena y no se deforme la cavidad.
* **Candados:** Aquí el análisis es todavía más importante que con el silicón. La arena no se dobla, así que cualquier candado rompe el molde al retirar el modelo. Por eso la línea de partición se coloca en la parte más ancha de la pieza.
* **Caja de Moldeo:** Son dos marcos sin fondo que se acomodan uno sobre otro: la **caja inferior** y la **caja superior**. Tienen pernos guía que cumplen la misma función que las medias esferas del contramolde, es decir, que las dos mitades del molde cierren siempre en la misma posición.

### Sistema de Llenado

Además de la cavidad de la pieza, el molde necesita "caminos" por donde entre el metal y salgan los gases:

| Parte | ¿Para qué sirve? |
| ----- | ----- |
| **Bebedero** | Conducto vertical por donde se vierte el metal. Arriba se abre en forma de embudo. |
| **Canal de Alimentación** | Canal horizontal que lleva el metal del bebedero hasta la cavidad de la pieza. |
| **Mazarota** | Depósito extra de metal que va "alimentando" a la pieza mientras se encoge al enfriarse, para que no queden huecos. |
| **Respiraderos** | Pequeños orificios que dejan escapar el aire y los gases cuando entra el metal. |

---

## 5. Preparación de la Arena Verde

La mezcla debe quedar lo bastante firme para conservar la forma del modelo, pero con la porosidad suficiente para que los gases puedan salir.

### Tabla de Formulación de la Mezcla

| Componente | Proporción aproximada |
| ----- | ----- |
| **Arena Sílica Fina** | 85 a 90% |
| **Bentonita (arcilla)** | 8 a 10% |
| **Agua** | 3 a 5% |

La bentonita funciona como el "pegamento" que mantiene unidos los granos de arena cuando se humedece. Primero se mezclan la arena y la bentonita en seco, después se agrega el agua de poco en poco y se revuelve y cierne la mezcla hasta que no queden grumos.

**Prueba del puño:** Se aprieta un puñado de arena con la mano. Si está bien preparada, conserva la forma y la marca de los dedos, y al partirla se rompe limpio en dos, sin desmoronarse ni dejar la mano mojada.

> **⚠️ Punto Crítico del Proceso (Humedad):**  
> Si la arena está muy seca, el molde se desmorona y no copia los detalles. Si está demasiado húmeda, el agua se convierte en vapor al contacto con el metal, lo que genera burbujas (porosidad) en la pieza e incluso puede hacer que el metal salpique. Por eso el agua se agrega poco a poco y siempre se hace la prueba del puño antes de empezar a moldear.

---

## 6. Proceso de Moldeo y Colado del Metal

1. **Preparación de la Caja Inferior:** Se coloca la caja inferior boca abajo sobre una tabla lisa y el modelo al centro, con su cara plana (la línea de partición) apoyada en la tabla. Se espolvorea polvo separador (talco o grafito) sobre el modelo para que la arena no se pegue.
2. **Llenado y Compactado:** Se cierne una primera capa de arena fina directamente sobre el modelo para copiar bien los detalles. Después se llena el resto de la caja por capas, compactando cada una con un pisón, y al final se enrasa (se quita el excedente con una regla) para dejar la superficie plana.
3. **Volteo y Caja Superior:** Se voltea la caja inferior junto con la tabla para dejar visible la cara plana del modelo. Si el modelo es de dos mitades, aquí se coloca la segunda mitad encima. Luego se monta la caja superior usando los pernos guía y se espolvorea separador sobre la arena para que las dos mitades del molde no se peguen entre sí.
4. **Bebedero y Mazarota:** Se colocan dos tubos o palitos verticales, uno para el bebedero y otro para la mazarota. Se llena y compacta la caja superior de la misma forma que la inferior, se enrasa y se retiran los tubos con cuidado. La parte de arriba del bebedero se abre en forma de embudo para facilitar el vertido.
5. **Respiraderos:** Con un alambre delgado se pica la arena de la caja superior desde arriba hasta quedar cerca del modelo, sin llegar a tocarlo, para abrir las salidas de gases.
6. **Retiro del Modelo:** Se levanta la caja superior de forma recta. El modelo se golpea suavemente por los lados para aflojarlo y se saca hacia arriba. Con una espátula se talla el canal de alimentación que une el bebedero con la cavidad, se reparan las partes que se hayan desmoronado y se sopla la arena suelta.
7. **Cierre del Molde:** Se vuelve a colocar la caja superior guiándose con los pernos y se pone peso encima o se sujeta con prensas. Igual que las ligas en el molde de silicón, esto evita que la presión del metal levante la tapa y se salga por la línea de partición.
8. **Fundición y Vertido:** El metal se funde en un crisol (el aluminio, por ejemplo, se funde a unos 660 °C), se retira la escoria que flota en la superficie y se vierte por el bebedero en un solo chorro continuo, sin detenerse, hasta que el metal aparezca por la mazarota.
9. **Enfriamiento y Desmoldeo:** Se deja enfriar la pieza, se rompe la arena para sacarla y se cortan el bebedero, la mazarota y las rebabas con segueta y lima. La arena se recupera, se vuelve a humedecer y queda lista para el siguiente molde.

> **⚠️ Seguridad Durante el Colado:**  
> El metal fundido puede causar quemaduras graves. Es obligatorio usar guantes de carnaza, careta, mandil de cuero, zapatos cerrados y ropa de algodón (las telas sintéticas se derriten). El crisol y todas las herramientas que toquen el metal deben estar completamente secos y precalentados, ya que cualquier rastro de humedad puede provocar salpicaduras.

---

## 7. Comparación entre Ambos Moldes

| Aspecto | Molde de Silicón | Molde de Arena Verde |
| ----- | ----- | ----- |
| **Material de la pieza** | Yeso o resina | Metal fundido (aluminio, latón, etc.) |
| **¿Se reutiliza el molde?** | Sí, varias veces | No, se rompe en cada colado (la arena sí se recicla) |
| **Candados** | El silicón flexible tolera algunos | No los tolera, la arena es rígida |
| **Alineación** | Medias esferas macho-hembra | Pernos guía de la caja de moldeo |
| **Temperatura de trabajo** | Ambiente | Cientos de grados |
| **Acabado de la pieza** | Liso y muy detallado | Textura arenosa, requiere limpieza |

---

## 8. Conclusiones y Aprendizajes

* La combinación de **contramoldes rígidos en resina 3D** y **moldes elastoméricos de silicona** permite replicar geometrías complejas con alto nivel de precisión dimensional.
* Los sistemas de encaje mediante **medias esferas de registro** eliminan los desfasamientos o descalibraciones en las líneas de junta de las piezas moldeadas.
* El control estricto del tiempo al trabajar con **catalizadores acelerados** determina el éxito del copiado y evita la oclusión de burbujas de aire dentro del molde.
* El **molde de arena verde** permite obtener piezas de metal a bajo costo, ya que solo se destruye el molde y tanto el modelo como la arena se pueden volver a usar.
* La **humedad de la arena** y la buena ubicación del **bebedero, la mazarota y los respiraderos** son lo que más influye en que la pieza salga completa y sin burbujas.
* Los conceptos de **candados, línea de partición y alineación** aprendidos con el molde de silicón aplican igual en la arena, pero con menos margen de error porque la arena no se deforma.
