# Pendientes: `informe.md` (creado el 6-dic-2026, sesión 7)

**Para qué sirve:** lista corta de lo que falta por hacer, separada por quién lo hace y cómo se busca. El detalle histórico sigue en `bitacora_22.md`; el traspaso a un chat nuevo, en `contexto22.md`; el avance, en `resumen_22.md`.
**Estado:** `informe.md` incluye los lotes 1 a 6, 6b, 6c, 6d y 6e (F2, F6 y F7 de la sección 6 ya hechos, y P-1 a P-4 aplicados el 6-dic, 19:30). Respaldo `informe 17.md` = estado justo antes del lote 6e. Siguiente respaldo: `informe 18.md` (avisar «cambios masivos, bk necesario» antes de cada lote).
**Leyenda:** `[ ]` pendiente, `[x]` hecho, `[~]` parcial.

**Cierre común para NotebookLM y Gemini (pegar al final de cada prompt):** *Responde solo con lo que está en las fuentes. Indica el nombre exacto del archivo PDF (no «Fuente N»), autor, año y página o sección. Si no está o no lo puedes ver, escribe 'no está en las fuentes'. No inventes.*

**Qué herramienta usar:** primero NotebookLM (lee el texto del PDF). Si responde que no está, o si el dato está dentro de una figura o un gráfico, repetir en Gemini con el cuaderno `iaarm` (https://gemini.google.com/notebook/df4a68df-58fe-4c26-9070-2cfa24b4f409), que sí suele analizar imágenes. Lo que salga de una figura o de Gemini se atribuye por inferencia: **confirmarlo a ojo en el PDF antes de escribirlo en el informe.**

---

## 1. Revisión en los PDF (con ayuda de NotebookLM o Gemini)

- [x] **P-1 HECHO (6-dic, 19:30; lote 6e) Dang et al. (2026): MQTT y Blynk (cierra N9 y la discrepancia D).** Decisión del usuario: no cambiar el informe hasta verificar. Hoy el cuaderno dice que Blynk no aparece en ese PDF (sería de Lim et al., 2021) y que MQTT está en el Abstract y en la sección 3.3 (p. 4, Fig. 10). Gemini había dicho antes que Blynk estaba en la sección 2. Verificación manual: Ctrl+F «Blynk» y «MQTT» en `1451-20922601093T.pdf`. Si Blynk no está, el informe queda con solo MQTT (no cambia nada en el texto actual); si está, anotar sección y página.
  - **Prompt:** *Sobre `1451-20922601093T.pdf` (Dang et al., 2026): busca la palabra «Blynk» en todo el documento, incluida la lista de referencias y los pies de figura. Si aparece, dime en qué sección y página y copia la oración completa. Después haz lo mismo con «MQTT» y lista todas las apariciones con su sección y página. Dime también qué protocolo o aplicación usa la interfaz web para enviar las órdenes al ESP32 según la sección 2 (Related work o similar) y según la sección 3.3.* + cierre común.

- [x] **P-2 HECHO (6-dic, 19:30; lote 6e) Yilmaz et al. (2025): el fusible (Fig. 5, ítem 2).** El informe dice «fusible de 4,2 A» en 4.1.4; la leyenda de la figura dice «4.2V Glass Fuse». Falta ver si es 4,2 A (valor real del fusible) o un error de rotulado. Dejar el informe como está hasta confirmar.
  - **Prompt:** *Sobre `electronics-14-04801.pdf` (Yilmaz et al., 2025): mira la Figura 5 (placa de control, ítems numerados) y copia la leyenda completa de los ítems 1 a 5 tal como está escrita. Luego busca en todo el texto (secciones 2.2.3 y 2.2.5) cualquier mención del fusible: valor, unidad (A o V) y tipo, con página. Si el texto y la leyenda dicen cosas distintas, señálalo. Si no se ve bien la figura, dilo.* + cierre común.

- [x] **P-3 HECHO (6-dic, 19:30; sin cambios en el informe) Suhaeb y Risal (2024): Fig. 6 (usuarios simultáneos).** Es opcional. Hoy el informe no la usa. Datos previos (lectura de gráfico, sin confirmar): unos 50 ms con 1 usuario y 70 ms con 10 usuarios.
  - **Prompt:** *Sobre `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf` (Suhaeb y Risal, 2024): describe la Figura 6 (sección 3.2, estabilidad con varios usuarios): título y pie exactos, qué ejes tiene (variable y unidad de cada uno) y el valor de tiempo de respuesta que se lee en el gráfico para 1, 5 y 10 usuarios. Aclara cuáles valores están escritos en el texto o en una tabla y cuáles son solo lectura visual del gráfico. Copia el pasaje del texto que comenta esa figura, con su página.* + cierre común.

- [~] **P-4 PARCIAL (6-dic, 19:30; lote 6e: Kp, Ki y Kd en 4.1.4; falta ubicar la Tabla 2 en el PDF) Capaldi (2024): Fig. 14B y Fig. 4 (PID y camino del mensaje; fichas 7 y 13).** Faltan los valores de Kp, Ki y Kd del experimento (no están en el texto según la sesión 4) y confirmar qué muestran las figuras para decidir si se incluyen como figura propia (CC BY 4.0).
  - **Prompt:** *Sobre `peerj-cs-10-1826.pdf` (Capaldi, 2024): (a) en la Figura 14 (panel B, ajuste de PID con objetivo de 45°), dime los valores de Kp, Ki y Kd que aparecen en la leyenda o en el gráfico, y el tiempo de levantamiento y el sobreimpulso si están escritos. (b) En la Figura 4 (paneles A y B), describe qué muestra cada panel (camino del mensaje y osciloscopio) y copia el pie de figura. (c) Dime en qué páginas están la Tabla 2 (segmentos de tiempo) y la Figura 1A. Indica si lo que respondes viene del texto o de leer la imagen.* + cierre común.

**Regla para los cuatro:** anotar abajo el resultado (fecha, herramienta, dato y página) y recién después pedir el lote de edición.

**Resultados** (respuestas del cuaderno en `Untitled 11.md`; NotebookLM, 6-dic-2026)
- P-1: **Blynk sí aparece**, una sola vez, en la sección 2 (p. 3): «a web-based control interface developed using the Blynk IoT platform…» (el primer intento del cuaderno dijo «no está»: error; el usuario pegó el párrafo). MQTT: Abstract (p. 1), sección 3.3 y pie de la Fig. 10 (p. 4), abreviaturas (p. 9); la sección 2 no menciona MQTT. Contradicción interna del artículo, sin resolver. **Aplicado:** el informe mantiene MQTT y anota que la sección 2 menciona Blynk IoT (4.1.9 y Tabla 1).
- P-2: leyenda de la Fig. 5 (sección 2.2.3, p. 6): ítem 2 = «4.2V Glass Fuse»; sección 2.2.4 (p. 7) y 2.2.6 (p. 8): solo «fusible de vidrio» (protección contra sobrecorriente), sin cifra. «4,2 A» no tiene respaldo. **Aplicado:** 4.1.4 dice «fusible de vidrio contra sobrecorriente».
- P-3: Fig. 6 (sección 3.2, p. 253 del artículo = p. 5 del PDF), «System Latency vs Number of Users»: lectura visual 50, 60 y 70 ms con 1, 5 y 10 usuarios; 100, 120 y 140 ms con 15, 20 y 25. El texto solo da «hasta 10 usuarios sin degradación notable» y +20 a 30 ms con más. **Sin cambios:** el informe no usa esas cifras.
- P-4: Fig. 14B (p. 18 o 19; lectura de la leyenda): Kp = 0,3; Kp = 0,3 con Ki = 0,003; Kp = 0,3, Ki = 0,003 y Kd = 2, objetivo de 45°. Fig. 4 (p. 8): A = camino del mensaje PC a VEX V5 y de vuelta; B = osciloscopio de cuatro canales. Fig. 1A: p. 4. **Tabla 2:** el cuaderno dijo que el PDF no la tiene (contradice la sesión 4); abrir el PDF y ubicarla. **Aplicado:** 4.1.4 con Kp, Ki y Kd (según la leyenda del gráfico).

---

## 2. Metadatos que no están en los PDF (búsqueda web o Perplexity; la búsqueda web la puede hacer Claude en la sesión)

- [ ] **P-5 Ntambara et al. (2026):** revista, volumen, artículo y DOI (Perplexity dijo *Discover Robotics* 2, art. 17, DOI 10.1007/s44430-026-00032-6; sin confirmar).
- [ ] **P-6 Zuiev et al. (2024):** revista y páginas (el informe dice *Technology Audit and Production Reserves* 1(2(75)), 31-37, `[verificar]`).
- [ ] **P-7 Kumar et al. (2026):** páginas en *IJCET* 16(1) (Perplexity dijo 16-19; sin confirmar).
- [ ] **P-8 Gunardi y Jumadri (2020):** nombre completo de la revista IJATEC-IRIS, volumen y páginas.
- [ ] **P-9 Medel et al. y Fernández Panadero et al.:** año y revista o actas.
- [ ] **P-10 Oliveira et al. (2022):** nombre del congreso y DOI (IEEE, ISBN 978-1-6654-8217-2).
- [ ] **P-11 Cho et al. (2014, DOI 10.3390/s150100059) y Vieira y Rizzetti (2025, DOI 10.5753/errc.2025.17688):** títulos exactos.
- [ ] **P-12 Autores faltantes:** JRC 2026 («Low cost single camera robotic arm for vision guided pick and place») y el proyecto de Tampere («LEGO con Raspberry Pi y OpenCV»); después quitar el «Autor pendiente» del informe.
- [ ] **P-13 Archivos sin identificar:** `2402.17243v1.pdf` (*Proceedings of EDULEARN23*, 3 a 5 de julio de 2023: ¿qué trabajo del informe es?) y `978-3-642-32527-4_17.pdf` (el nombre parece el DOI 10.1007/978-3-642-32527-4_17; confirmar).
- [ ] **P-14 Enlace de ASEE** para la referencia de Markvicka (peer.asee.org).

## 3. Citas que faltan (Perplexity, de a una)

- [ ] **P-15 PID** (cierra el `[cita pendiente]` de 4.1.4): libro, apunte o revisión que defina PID y el término integral.
- [ ] **P-16 Definiciones de IA** (4.1.7): IA, aprendizaje automático, red neuronal y detección de objetos.
- [ ] **P-17 Aforo y práctica remota** (3.2): buscar *Benitez et al. (2020), HardwareX 8*.
- [ ] **P-18 Aprendizaje activo** (3.1): meta-análisis o estudios con cifras.
- [ ] **P-19 Cita de BLE** (4.1.8): documentación de Espressif sobre latencia de BLE sin conexión.

## 4. Tareas del usuario (sin IA)

- [ ] **P-20** Institución, carrera, asignatura, docente y fecha (portada, 3.1 y 3.2).
- [ ] **P-21** Costo real del montaje (3.3, fila Económico).
- [ ] **P-22** Confirmar con el docente: formato APA y qué significa «sustentar la implementación de IA»; si hace falta adjuntar enlaces de video.
- [ ] **P-23** Ver el video del proyecto de Valk (2026) y anotar si los motores se mueven a la vez y con qué alimentación (cierra un `[pendiente]` de 4.3).
- [ ] **P-24** Revisar los README de los cuatro proyectos abiertos: Johnson (GATT o difusión), osullivp (placa y firmware), GC-TO (función del ESP32), Anton's Mindstorms (título y autor).
- [ ] **P-25** Corregir 2.3 (conteo de fuentes): el cuaderno lista 34 = 32 PDF (la tesis ESPE está dos veces), 1 página web (Pybricks) y 1 nota de chat de Gemini (no es fuente citable). Decidir cómo redactarlo y cuántos son PDF frente a proyectos web.
- [ ] **P-26** Opcional recomendado: medir el retraso orden-movimiento (C-5) o hacer la prueba mínima de HSV de la pelota roja sobre la base café (C-6), para dar cifras propias a 4.4.

## 5. Ediciones que puede hacer Claude (sin consultas nuevas)

- [ ] **P-27** Limpieza: compactar 1.1, acrónimos que sobran (ASEE, JRC), notas internas de la sección 6, de la guía APA y del anexo, «Autor pendiente» (tras P-12).
- [ ] **P-28** Sumar datos ya verificados (E-16): Rangarajan y Shah (YOLO, imágenes, métricas, CPU) a 4.1.7 y la Tabla 3; Dang (gestos con latencia típica menor a 200 ms) a 4.1.8; Capaldi a 3.3 (Tecnológico). Decidir qué entra.
- [ ] **P-29** Lote 7, imágenes: pies APA, números, citas en el texto, unir las dos de 4.1.9, figuras propias, renumerar. Datos de figuras ya confirmados: Mada Sanjaya (Fig. 4 coordenadas por color p. 3; Fig. 7 red de 20 neuronas p. 4; Fig. 8 ángulos predichos p. 5; la tabla de calibración es la Tabla 1), Mohammed (Fig. 3 esquema del robot p. 3; Fig. 8 BGR a HSV p. 5), Tzompantzi (Fig. 9 a 1 m y Fig. 10 a 40 m, p. 5).
- [ ] **P-30** Lote 8, cierre: 4.4, revisión de coherencia (años, conteos, citas cruzadas) y actualizar `resumen_22.md`.

---

## 6. Correcciones críticas (F1 a F7; salen de la revisión completa de `informe.md` del 6-dic-2026, 19:00)

Son los siete puntos que más pueden dejar un error de fondo en la entrega. El resto de lo que se vio en esa revisión (acrónimos que faltan, enlaces de las tesis, número y título de la tabla de 3.3, fila «Ambiental», DOI de Eiammanussakul, frases de proceso en 4.1.6 y 2.2, 4 GDL frente a cuatro motores) queda para el cierre de formato (P-27 y P-30). Antes de editar el informe: avisar «cambios masivos, bk necesario» y esperar `informe 17.md`.

- [x] **F1 HECHO (6-dic, 19:50; lote 6f, bk `informe 18.md`) Kumar et al. (2026), ¿Wi-Fi o Bluetooth? (4.1.8).** Resultado (archivo `05942ac1a528769c3002f715f757989da7e8.pdf`): usa **Wi-Fi** (IEEE 802.11b/g/n, ESP8266/ESP32, TCP/IP; Abstract y sección 5.1); los HC-05 y HC-06 solo aparecen como trabajos previos (sección 2). Las tres cifras (38, 62 y ~120 ms) son de ida y vuelta por Wi-Fi con RSSI mayor a -55, entre -55 y -70 y menor a -70 dBm (sección 8 y Tabla 2), en interiores, área de 30 × 20 m con un punto de acceso; el instrumento de medición no está en la fuente. El informe ya lo tenía bien; se agregaron los umbrales de RSSI y el área. Las notas del contexto que decían «solo Bluetooth» eran incorrectas. El informe usa sus 38, 62 y unos 120 ms de ida y vuelta como evidencia de Wi-Fi, pero las notas del contexto dicen que solo usa Bluetooth clásico (HC-05 y HC-06). Si es Bluetooth, la frase de 4.1.8 se reescribe o se quita, y habría que revisar si el informe lo cita como Wi-Fi en otro lugar. **Cierre:** consulta al cuaderno.
  - **Prompt:** *Sobre Kumar et al. (2026), el trabajo del vehículo controlado de forma inalámbrica con ESP32 o microcontrolador y módulos HC-05 o HC-06: ¿qué tecnología inalámbrica usa (Wi-Fi, Bluetooth clásico, BLE u otra)? Copia el pasaje donde se declara. ¿Cómo se midió la latencia de 38, 62 y 120 ms (ida y vuelta o un solo sentido, con qué instrumento) y con qué tecnología? Indica la página o la sección de cada dato.* + cierre común.
- [x] **F2 (HECHO el 6-dic, 19:08, bk `informe de paso.md`: la conclusión 1 ahora dice «84,28 % (ensamblado)») El 84 % de Aucapiña e Iza (conclusión 1).** La conclusión 1 lo llama «confiabilidad global», pero 1.1 y V3 dicen que es el ensamblado (Tabla 40, p. 153). Dejar «ensamblado» en los dos sitios. **Cierre:** lo corrige Claude, sin consulta.
- [x] **F3 HECHO (6-dic, 19:50; lote 6f) Markvicka y la cámara (1.1 frente a la Tabla 4).** Resultado: el artículo no menciona cámara ni visión en ningún contexto; el control corre en una laptop (Arduino IDE, MATLAB; también Python o C++) y se comunica por USB serie con el ATmega328 (secciones 3.1 y 3.2, Fig. 2, pp. 2-4). 1.1 estaba bien; se quitó la fila de Markvicka de la Tabla 4 (que es de visión y control). 1.1 dice que ningún trabajo con LEGO usa cámara; la Tabla 4 le pone a Markvicka un «equipo de visión» (laptop con MATLAB, Python o C++) y 4.1.9 habla de trabajos que usan cámara. Una de las dos partes está mal. **Cierre:** consulta al cuaderno; según la respuesta, se quita la fila de la Tabla 4 o se ajusta 1.1.
  - **Prompt:** *Sobre `Markvicka_et_al-2023-asee.pdf` (Markvicka et al., 2023): ¿el brazo de bajo costo usa una cámara o algún sistema de visión por computadora? Si lo usa, copia el pasaje y dime la página. ¿En qué equipo corre el software de control (laptop, MATLAB, Python, C++) y cómo se comunica con el brazo? Si no menciona cámara ni visión, escribe 'no está en las fuentes'.* + cierre común.
- [x] **F4 HECHO (6-dic, 19:50; lote 6f) Intisar et al. (2021), 94,6 % (1.1, Tabla 3 y conclusión 3).** Resultado: el 94,6 % es real y mide solo la clasificación por forma (71 de 75 ensayos, Tabla 4 del artículo); por color 93,33 % (70/75, Tabla 3) y por tamaño 98,6 % (74/75, Tabla 5); 225 ensayos en total, sin cifra global; error medio de posicionamiento de 1,63 cm (Tabla 6). Aplicado: Tabla 3 y conclusión 3 indican forma y color; 1.1 ya decía «por forma». La cifra no está verificada contra el PDF y coincide con la precisión de Shah y Arockia Doss (94,6 %), así que puede estar mezclada. **Cierre:** consulta al cuaderno.
  - **Prompt:** *Sobre `TSP_IASC_15482.pdf` (Intisar et al., 2021): ¿qué porcentaje de acierto de clasificación reporta y qué mide exactamente (forma, color, ensayos totales)? Copia el pasaje con la cifra, con su sección y página. ¿Aparece el valor 94,6 % en ese PDF? Si aparece, dime dónde.* + cierre común.
- [x] **F5 HECHO (6-dic, 19:50; lote 6f) Rojo contra café (3.2 y 4.1.5).** Resultado: Rangarajan y Bianchini no mencionan naranja ni café; sí reportan brillo (p. 8), un bolígrafo azul marino clasificado como gris por bajo croma, un marcador rosa asignado al rojo y un bolígrafo dorado y granate dividido entre rojo y gris (p. 5), con tablero gris claro. Aplicado: 3.2 dice que ninguna fuente reporta confusión rojo-café y que debe probarse; 4.1.5 cita los casos reales. Al quitar a Lim (lote 6d) la afirmación queda apoyada solo en Rangarajan y Bianchini (2026), y eso no está verificado. Si no lo dice, se baja a una advertencia general de colores cercanos. **Cierre:** consulta al cuaderno.
  - **Prompt:** *Sobre `ajsr2026_79gxSktt.pdf` (Rangarajan y Bianchini, 2026): ¿mencionan confusiones o dificultades de la segmentación por color entre tonos cercanos (rojo con naranja, café u otros)? Copia el pasaje y dime la sección y la página. Dime qué colores o utensilios fallaban y cómo lo resolvieron.* + cierre común.
- [x] **F6 (HECHO el 6-dic, 19:08, bk `informe de paso.md`: la celda ahora dice «holgura de los engranajes, que no se midió por separado (Ntambara et al., 2026)»; se quitó «desgaste» porque no está verificado) Tabla 5, holgura atribuida a Mohammed (fila Calibración).** La holgura y el desgaste de engranajes que verificamos son de Ntambara et al. (2026) (sec. 3.11.1, p. 15), no de Mohammed. Cambiar la cita en esa celda. **Cierre:** lo corrige Claude, sin consulta.
- [x] **F7 (HECHO el 6-dic, 19:11, bk `informe de paso.md` actualizado: 4.1.2 ahora cita Pybricks, s. f.-e, «What do you need?», https://pybricks.com/learn/getting-started/what-do-you-need/, y se agregó la referencia; las otras citas a s. f.-d quedan; confirmar el título exacto de la página cuando se pueda) «El 51515 funciona con Pybricks» (4.1.2).** Se apoya en Pybricks (s. f.-d, «Use your phone as a smart sensor»), que probablemente no lo respalda. Esa página no está cargada en el cuaderno (solo está la de Valk), así que no sirve consultar allí. **Cierre:** búsqueda web de Claude en la documentación oficial de Pybricks (lista de hubs compatibles); si la confirma, se cambia o se agrega la cita (por ejemplo, Pybricks, s. f.-e: documentación oficial de hubs compatibles) y se suma a la lista de referencias.

**Resultados F1 a F7:** *(pegar aquí: fecha, herramienta, dato y página; luego pedir el lote de edición)*

**Estado a las 19:50 (6-dic):** hechos F1 a F7 (F1, F3, F4 y F5 en el lote 6f, bk `informe 18.md`). Quedan P-4 (Tabla 2 de Capaldi) y el resto de las secciones 2 a 5.
