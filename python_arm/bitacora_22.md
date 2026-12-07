# Bitácora de pendientes: `informe.md` (22-nov-2026)

**Estado:** `informe.md` ya incluye los lotes 1 a 4 (lote 4 = Dang, Capaldi y Shah). Respaldo previo al lote 4: `informe 9.md`. Lote 5 aplicado (bk `informe 10.md`), Pybricks reordenado (bk `informe 11.md`), lote 6 parcial (bk `informe 12.md`) y lote 6 de verificación V1 a V6 (bk `informe 13.md`) y lote 6b de metadatos V7 a V10 y extras (bk `informe 14.md`) y lote 6c con N1, N2 y N12 (bk `informe 15.md`); siguiente respaldo: `informe 16.md`. Antes de otro cambio masivo: pedir `informe 16.md`. **Sesión 4 (23-nov, worker `alx_hot`):** el usuario insertó imágenes provisionales en `informe.md` (varias sin pie ni número) y decidió no aplicar por ahora los cambios hallados; todo lo pendiente de esa sesión está en la sección G y en las líneas marcadas «S4» de A y E. Detalle en `resumen_22.md`, sección 11. **Sesión 6 (2-dic, worker `alx_hot`, inicio 20:14, tokens a las 01:14):** se corrieron en NotebookLM los prompts V1 a V6 y se aplicó el resultado a `informe.md` (A-1 a A-6 resueltas); detalle en `resumen_22.md`, sección 13, y orden de lo que sigue en la sección I de esta bitácora. **Sesión 5 (2-dic, worker `alx_gml`, inicio 19:43, tokens a las 00:43):** lote 5 aplicado, Dang citado como «Dang», Pybricks reordenado con Valk (2026); detalle en `resumen_22.md`, sección 12, y orden de lo que sigue en la sección H de esta bitácora. **Sesión 7 (6-dic, worker `alx_hot`, inicio 17:52, tokens a las 22:52):** se aplicaron V7 a V10 y dos consultas extra a `informe.md` (lote 6b, 16 ediciones) y N1, N2 y N12 (lote 6c, 9 ediciones); detalle en `resumen_22.md`, sección 14, y orden de lo que sigue en la sección J de esta bitácora.
**Reglas:** no inventar datos; lo no verificado queda `[verificar]`, `[pendiente]` o "s. f."; avisar "cambios masivos, bk necesario" antes de editar.
**Cierre común para consultas a NotebookLM, Gemini o Perplexity:** *Responde solo con lo que está en las fuentes. Indica archivo PDF exacto (no «Fuente N»), autor, año y página o sección. Si no está, escribe 'no está en las fuentes'. No inventes.* Para Perplexity: *Para cada fuente dame autor(es), año, título, revista o editorial, DOI o URL, y página o sección. No inventes; si no puedes confirmar un dato, escribe no confirmado.*

Leyenda: `[ ]` pendiente, `[x]` hecho, `[~]` en curso o parcial.

---

## A. Verificación contra los PDF (NotebookLM o Gemini con el cuaderno `iaarm`)

- [x] A-1 RESUELTO (sesión 6): 85 a 92 ms son los botones de valor; 85 a 110 ms es el rango del texto (110 ms = Reset All); los 50 a 70 ms con 1 a 10 usuarios salen de la Fig. 6. Aplicado en 1.1, Tabla 1 y 4.1.8. Falta confirmar la revista en la portada (JESSI 5(3), 249-254). Pregunta original: **Suhaeb y Risal (2024):** ¿85 a 92 ms o 85 a 110 ms con hasta 10 usuarios? Revista, volumen, número y páginas.
- [x] A-2 RESUELTO (sesión 6): año 2026, *Ingeniería e Investigación* 46(2), e118562, DOI 10.15446/ing.investig.118562; unificado en 13 citas y en la referencia. Falta confirmar el título exacto. Pregunta original: **Monroy Moya et al.:** año real (2024, 2025 o 2026), revista, volumen, número, DOI. Unificar el año en todo el informe (hoy 1.1 dice 2026, el resto 2024).
- [x] A-3 RESUELTO (sesión 6): misma tesis (tesis y diapositivas), ESPE Latacunga 2019, uArm Swift Pro; p. 2, 97,28 % (pp. 146 y 165), 84,28 % (p. 153), 2075 USD (p. 159). Los 38 a 50 ms no están en la tesis según V3 y se quitaron de 4.1.7; en la sesión 7 se halló que sí están (p. 164) y se repusieron (ver I-1). Pregunta original: **`T-ESPEL-MEC-0165.pdf` (Aucapiña e Iza):** confirmar que es la tesis ESPE con el uArm. Página del «número limitado de módulos», 97,28 %, 84,28 %, 2075 USD, año.
- [x] A-4 RESUELTO (sesión 6): `UPS-GT003848.pdf`, UPS Guayaquil 2022, xArm 1S; aforo y KUKA KR AGILUS en la p. 3 (corregido de p. 4 en 3.2). Pregunta original: **Tesis UPS (Llerena y Salazar):** confirmar xArm 1S, aforo por pandemia con KUKA y la página (p. 4 está por inferencia).
- [x] A-5 RESUELTO (sesión 6): referencia confirmada; p. 548 (brazo sigue la rutina y sin retroalimentación); menos de 80 USD (p. 535); pinza sin sensores de fuerza ni agarre. Quitado el `[verificar]` de la Tabla 5 y ajustado 3.3. Pregunta original: **Intisar et al. (2021):** pasaje de «sigue la rutina aunque el objeto se caiga»; costo de unos 80 USD; que no mencione fuerza de agarre.
- [x] A-6 RESUELTO (sesión 6): 36 participantes (pp. 10 y 16), sin diferencia significativa (p. 16), encuesta n = 35 y 78 % (p. 11), 30 000 USD (p. 6), 1000 USD (pp. 4 y 7); es artículo de congreso (ASEE 2023, Paper ID #37271), sin volumen, páginas ni DOI. Quitados los `[verificar]` de 1.1 y 3.1. Pregunta original: **Markvicka et al. (2023):** 36 estudiantes, sin diferencia significativa, encuesta (n = 35, 78 %), 30 000 USD de un brazo industrial, 1000 USD de los kits.
- [~] A-7 PARCIAL (sesión 7): `30-100-1-SP.pdf` = Gunardi y Jumadri, 2020, IJATEC-IRIS (aplicado); `P-00W-KW7.pdf` = Oliveira et al., **2022**, IEEE, ISBN 978-1-6654-8217-2, sin DOI (aplicado; congreso y DOI pendientes); `2402.17243v1.pdf` = *Proceedings of EDULEARN23* (2023), sin autores ni título (falta saber qué trabajo del informe es); `2010S03C01.pdf` = Fernández Panadero et al., sin año ni revista; `978-3-642-32527-4_17.pdf` sin ningún dato. Pregunta original: **Archivos sin metadatos:** `2010S03C01.pdf`, `2402.17243v1.pdf`, `30-100-1-SP.pdf`, `978-3-642-32527-4_17.pdf`, `P-00W-KW7.pdf` (autores, año, título, revista o editorial, DOI).
- [~] A-8 PARCIAL (sesión 7): autores confirmados en el orden de la portada (Boniface Ntambara, Jean de Dieu Furaha, Gilbert Masengo, Jean Baptiste Niyigaba) y aplicados; revista, volumen, artículo y DOI **no están en el PDF** (Perplexity: *Discover Robotics* 2, art. 17, DOI 10.1007/s44430-026-00032-6, sin confirmar). Pregunta original: **`s44430-026-00032-6.pdf` (Ntambara):** revista, volumen, artículo, DOI, iniciales de los cuatro autores.
- [~] A-9 PARCIAL (sesión 7): autores completos de Zuiev (4), Kumar (5, *IJCET* 16(1), 2026), Wu (4; sin año: pasó a s. f.), Medel (3; pp. 78-88; sin año ni revista) y Fernández Panadero (3; sin año ni revista); Gunardi 2020 IJATEC-IRIS. Siguen sin estar en los PDF: revista y páginas de Zuiev, páginas de Kumar, revista y año de Medel y de Fernández Panadero. Pregunta original: **Zuiev, Kumar, Wu (Penn State Erie), Medel, Gunardi, Fernández Panadero:** revista o editorial, páginas, año, autores faltantes.
- [x] A-10 RESUELTO (sesión 7): cap. 15, pp. **191-199** (no 191-212), DOI 10.1007/978-981-16-8225-4_15; editores Bansal, Engelbrecht y Shukla; aplicado. Pregunta original: **Narmadha et al. (2022):** páginas exactas del cap. 15 y DOI.
- [x] A-11 **Dang et al. (2026):** autores (orden), volumen, número (1), páginas y DOI confirmados. Primer autor: se cita **Dang** (decidido en la sesión 5): la portada dice «Dang Phuoc Thinh», la convención vietnamita pone el apellido primero y el PDF no marca otro apellido. NotebookLM no encontró el encabezado «D.P. Thinh et al.»; solo el resumen en serbio abrevia «Д.Ф. Тин». Ruta de visión: portátil con webcam integrada o cámara USB externa, interfaz local por USB y web por MQTT; modelo de cámara no indicado.
- [x] A-12 **Capaldi (2024):** confirmado en la página de PeerJ (S4): *PeerJ Computer Science* 10:e1826, DOI 10.7717/peerj-cs.1826, CC BY 4.0. Tabla 2 completa (segmentos 2, 3 y 4 = 20,0, 2,01 y 1,56 ms). El artículo no indica el tamaño del modelo YOLOv8 (116 imágenes, 50 épocas): dejarlo como «no indicado». Quitar los `[verificar]` de la referencia y de 4.1.7.
- [x] A-13 **Shah y Arockia Doss (2026):** confirmado (S4): Ronit Shah y Arockia Selvakumar Arockia Doss, *EPJ Web of Conferences* 355, 01001, 3-mar-2026, DOI 10.1051/epjconf/202635501001, CC BY 4.0; el punto de acceso Wi-Fi, los sliders, los WebSockets, la latencia menor a 150 ms y la parada de emergencia aparecen en el PDF. Quitar el `[verificar]` de la referencia.
- [ ] A-15 **(S4) Tzompantzi et al. (2019):** abrir el PDF en IJSR (https://www.ijsr.net/getabstract.php?paperid=ART20196990) y confirmar las Figs. 9 y 10 (RSSI) y el número de repeticiones del Wireshark. Datos de la referencia ya confirmados: *IJSR* 8(4), abril de 2019, pp. 775-780, DOI 10.21275/ART20196990.
- [ ] A-16 **(S4) Mohammed et al. (2023):** confirmar en la primera página el título exacto (la revista imprime *Smart Robot Vision for a Pick and Place Robotic System*; el informe agrega «under different illumination conditions») y ubicar el número de las figuras del esquema geométrico y de los pasos HSV.
- [ ] A-17 **(S4) Mada Sanjaya et al. (2018):** ubicar el número de las figuras de la tabla de calibración y de la red neuronal (20 neuronas) y de la figura con las coordenadas por color; la Fig. 3 (pasos de detección) ya está usada en 4.1.5.
- [ ] A-18 **(S4) Rangarajan y Bianchini (2026):** completar la referencia con volumen, número y páginas (4(6), 74-88). Tomar la cita de la versión publicada, no la de arXiv.
- [x] A-14 Tabla 5 (limitaciones): hecho en la sesión 7 (lote 6c): Dang, Capaldi y Shah agregan limitaciones y trabajo futuro (ver E-5).

## B. Perplexity (fuentes externas y metadatos)

- [ ] B-1 **A3 (PID):** libros, apuntes o revisiones que definan PID y el término integral (efecto sobre el error en estado estacionario), de preferencia con servomotores o brazos educativos y acceso abierto. Cierra el `[cita pendiente]` de 4.1.4.
- [ ] B-2 **A4 (definiciones):** libro, survey u organismo reconocido que defina inteligencia artificial, aprendizaje automático, red neuronal artificial y detección de objetos. Cierra el `[cita pendiente]` de 4.1.7.
- [ ] B-3 **A5 (aforo y práctica remota):** laboratorios remotos con brazos o robots educativos que mencionen aforo o equipos limitados; buscar *Benitez et al. (2020), Design of an affordable IoT open-source robot arm for online teaching of robotics courses during the pandemic contingency, HardwareX 8*.
- [ ] B-4 **A6 (aprendizaje activo):** meta-análisis o estudios con cifras de aprendizaje activo frente a pasivo en ingeniería, y estudios de que los modelos físicos enseñan fricción u holgura.
- [ ] B-5 **Metadatos:** autores del JRC 2026 y del proyecto de Tampere; revista de Fernández Panadero 2010, Gunardi y Jumadri 2020 y Medel; autores de Wu et al. 2014 y de Oliveira et al. 2021; revista, volumen y DOI de Capaldi y de Shah; títulos de Cho et al. (2014) y de Vieira y Rizzetti (2025).
- [ ] B-6 **Opcionales:** detectores livianos (YOLO nano, MobileNet), rojo contra café en HSV, comunicación de un solo sentido.
- [ ] B-7 **Por revisar:** Future Internet 18(6), 325 (https://www.mdpi.com/1999-5903/18/6/325) y TeleopLab (arXiv 2509.05547). Bera (2026, Electronics For You) no se cita; decidir si se incluye como referencia de implementación.

## C. Tareas del usuario

- [ ] C-1 Abrir los PDF y confirmar autores, año, revista y páginas (cierra la mayoría de los `[verificar]`; empezar por A-1 a A-6).
- [ ] C-2 Institución, carrera, asignatura, docente y fecha (cabecera, 3.1 y 3.2).
- [ ] C-3 Costo real del montaje (3.3, fila Económico).
- [ ] C-4 Confirmar con el docente el formato de la guía APA y si APA 7 es definitivo.
- [ ] C-5 Medir el retraso orden-movimiento del prototipo (opcional, recomendado para el 4.4).
- [ ] C-6 Prueba mínima de HSV de la pelota roja sobre la base café desde foto o video, con ángulos predichos por la tabla de calibración (opcional, recomendado: 4.4 hoy no tiene cifras propias).
- [ ] C-7 Ver el video del proyecto de Valk (2026), *Robotic arm with vision* (la página no dice nada de motores simultáneos ni de alimentación; confirmado en la sesión 5) y anotar si los motores se mueven a la vez y con qué alimentación (cierra el `[pendiente]` de 4.3).
- [ ] C-8 Verificar los README de los cuatro proyectos abiertos: Johnson (GATT o difusión), osullivp (placa y firmware), GC-TO (función del ESP32), Anton's Mindstorms (título y autor).
- [ ] C-9 Confirmar con el docente cómo entender «sustentar la implementación de IA» (teórico-documental o con prueba de concepto) y si hace falta adjuntar enlaces de video.

## D. Discrepancias abiertas (resolver con los PDF, C-1)

- [x] (resuelto S6) Suhaeb: 85 a 92 ms (informe) frente a 85 a 110 ms (S4).
- [x] (resuelto S6: es 2026) Monroy Moya: 2024 (referencia y 4.x), 2025 (S4 y S5), 2026 (S0 y 1.1).
- [x] (resuelto S6) Las dos tesis (ESPE con uArm; UPS con xArm 1S) se mezclaron en NotebookLM y Gemini; se usó la atribución del informe.
- [~] Dang: MQTT en el Abstract y en 3.3, Blynk en la sección 2 (p. 3, confirmado en la sesión 8): contradicción interna del artículo, sin resolver; el informe mantiene MQTT y anota la mención de Blynk (4.1.9 y Tabla 1, lote 6e).
- [x] (resuelto S6: aforo en p. 3 y 36 participantes en pp. 10 y 16) Atribuciones por inferencia de Gemini: aforo de la UPS (Llerena y Salazar) y 36 participantes (Markvicka).

## E. Edición de `informe.md` (míos, con `edit_file`, previo bk `informe 10.md`)

- [~] E-1 Aplicar los resultados de A-1 a A-13 y B-1 a B-5 (quitar `[verificar]` y `[cita pendiente]` según corresponda). Parcial: A-11, A-12 y A-13 aplicados en el lote 5; A-1 a A-6 aplicados en la sesión 6 (bk `informe 13.md`); A-7 a A-10 aplicados en lo que estaba en los PDF en la sesión 7 (lote 6b, bk `informe 14.md`); faltan los metadatos que no están en los PDF (sección J) y B-1 a B-5.
- [x] E-2 **Prioridad 3, referencias:** hecho en la sesión 5 (bk `informe 11.md`). *Robotic arm with vision* pasó a **Valk (2026)** (Laurens Valk, «Updated: March 23, 2026», © 2026 Pybricks). Pybricks queda así: a = BLE broadcast/observe, b = Mediciones con sniffer, c = Motor, d = Use your phone. Citas del texto actualizadas.
- [x] E-3 Quitar material interno: hecho en la sesión 5 (lote 6 parcial; bk `informe 12.md`): bloque «Estado del borrador», notas «Verificar contra los trabajos completos» de las Tablas 1 y 5, línea meta de la sección 3 y fila «Ambiental». Siguen sin tocar las notas internas de la sección 6 (referencias), de la guía APA y del anexo de acrónimos («Actualizar a medida que se redacte…»); quitarlas al final, cuando se cierre la verificación.
- [ ] E-4 Figuras 1 y 2 como diagramas reales; formato APA 7 de tablas y figuras (ver sección G para el detalle de las imágenes).
- [~] E-5 PARCIAL (sesión 7, lote 6c, bk `informe 15.md`): Dang, Capaldi y Shah sumados a la Tabla 5 (Precisión, Velocidad, fila nueva «Actuadores» y Uso educativo) y Shah a la recomendación 4. Falta revisar 3.3 (Tecnológico) con Capaldi.
- [~] E-6 Compactar 1.1 (hoy repite la Tabla 1). Hecho en la sesión 5: se quitó la frase repetida de *smart sensors* (queda una sola mención con su cita, Pybricks, s. f.-d). Falta compactar el resto.
- [ ] E-7 «Autor pendiente» de Tampere y JRC: título en la posición del autor cuando no haya autor.
- [ ] E-8 Acrónimos: revisar los que sobran (p. ej. ASEE, JRC, MQTT si ya no se citan).
- [ ] E-9 4.1.3: aclarar cómo aplica la fórmula de cinemática inversa (a₂, a₃) a un brazo sin hombro (base, codo, muñeca, garra).
- [ ] E-10 2.3: aclarar cuántos de los 31 trabajos son PDF revisados y cuántos son proyectos web frente a las referencias listadas.
- [ ] E-11 4.4: si se hace C-5 o C-6, añadir sus resultados; si no, renombrarlo «Estado del prototipo y plan de validación».
- [ ] E-12 Revisión final de coherencia (años, conteos, citas cruzadas entre tablas, texto y referencias).
- [ ] E-13 Actualizar `resumen_22.md` al cerrar cada lote.
- [~] E-14 **(S4) Referencias que corregir con lo ya verificado.** Lote 5 aplicado: Tzompantzi, Rangarajan, Pybricks a, Capaldi, Shah y número de Dang. Faltan: Mohammed (A-16). Dang queda como «Dang» y Pybricks (s. f.-a) pasó a Valk (2026). Detalle original: Tzompantzi 8(8) → 8(4), pp. 775-780; Rangarajan agregar 4(6), 74-88; Capaldi y Shah sin `[verificar]`.
- [x] E-15 **(S4) Capaldi y el Wi-Fi:** aplicado en 4.1.8 y 4.3 (lote 5). El artículo dice que el Wi-Fi tiene demasiado retraso para control en tiempo real cuando la PC maneja el robot, y la propuesta usa Wi-Fi (HTTP) hasta el ESP32.
- [ ] E-16 **(S4) Datos nuevos para el texto:** Rangarajan y Bianchini (YOLO11n-OBB con 540 imágenes, precisión 0,968, recall 0,985, mAP50 0,981, 46,4 ms por cuadro en CPU de 2 núcleos sin GPU, división por imagen y no por utensilio) y Shah y Arockia Doss (YOLOv8-OBB con 9086 imágenes, precisión 94,6 %, recall 92,1 %, mAP@0,5 de 95,3 %) para 4.1.7 y la Tabla 3; Dang (gestos con latencia típica menor a 200 ms) para 4.1.8. Decidir si se agregan. Rangarajan es de una revista de estudiantes: mencionarlo en 2.5 o en las limitaciones.
- [x] E-17 RESUELTO (sesión 7, N2): Shah y Arockia Doss se centra en entornos domésticos (Abstract, p. 1); lo hospitalario es solo trabajo futuro (SLAM, sección 5.3.1). 1.1 ya lo dice. Pregunta original: **(S4) Nota de Shah:** sus objetivos hablan de asistencia a pacientes y hospitales aunque el título dice «domestic»; revisar que 1.1 no describa el trabajo con más alcance del que tiene.

## F. Hecho hasta ahora (referencia rápida)

- [x] Sesión 2: lotes 1 a 3 (respuestas S0 a S8, Perplexity A1, A2, A8, Gemini A3 a A7).
- [x] Lote 4: Dang, Capaldi y Shah integrados (1.1, brecha, Tablas 1, 3 y 4, 4.1.4, 4.1.7, 4.1.8, 4.1.9, 4.3, conclusiones 1, 3 y 5, recomendación 4, referencias, acrónimos, 2.3 y 2.5).
- [x] Opinión general del borrador y lista de pendientes (esta bitácora).

---

## G. Imágenes del informe (sesión 4, 23-nov; el usuario no aplicó cambios, queda todo pendiente)

Refs: `informe_img.md` (19 fichas; todas las anclas coinciden con el texto vigente) y `resumen_22.md` sección 11 (fuentes, licencias y estado). Las imágenes provisionales ya están en `informe.md` como embeds de Obsidian; no se vio su contenido.

**G-1. Pies y formato (imágenes ya insertadas)**
- [ ] G-1.1 Poner pie a las cinco imágenes que no lo tienen: dos en 1.1 (`Pasted image 20261122233113.png`, `informe-23-11-2026_00-10-13.png`), una en 4.1.6 (`…_00-07-42.png`) y dos en 4.1.9 (`…_00-12-18.png`, `informe-22-11-2026_23-53-06.png`).
- [ ] G-1.2 Dar formato APA 7 a todos los pies (como las tablas): arriba, `**Figura N**` en negrita y `*Título*` en cursiva; abajo, `*Nota.*`. Hoy los cuatro pies existentes son texto plano y dicen «Figura N».
- [ ] G-1.3 Borrar la línea suelta con la URL de `camera-arm.jpg` en 1.1 (no es una imagen), o descargar la foto y embeberla; la licencia de Pybricks no es clara, así que mejor solo la cita con enlace.
- [ ] G-1.4 Citar cada figura en el texto («Figura 5», etc.) en el párrafo anterior; hoy solo se citan «Figura 1» (4.2) y «Figura 2» (4.3).
- [ ] G-1.5 Revisar la imagen sin pie de 4.1.6: si es la tabla de calibración de Mada Sanjaya, moverla después del segundo párrafo (el de la calibración ojo-mano y la tabla); si es la Fig. 3 de Rangarajan, dejarla junto a la Fig. 1.
- [ ] G-1.6 Unir las dos imágenes de 4.1.9 en una figura con paneles (a) y (b) y pie único: (a) Capaldi, Fig. 1, configuración A (recorte del panel rotulado «c» de la imagen, sin letra); (b) Dang, redibujo propio (derechos reservados). Nota del pie: «Redibujo propio a partir de Dang et al., 2026, Fig. 1».
- [ ] G-1.7 Pies sugeridos ya redactados (ver `resumen_22.md` 11.2 y la conversación): Mada Sanjaya (Fig. 3, CC BY 3.0), Rangarajan (Fig. 1, CC BY 4.0), Shah (Fig. 7, CC BY 4.0), Capaldi (Fig. 1 configuración A, CC BY 4.0).
- [ ] G-1.8 Si el informe se exporta con otra herramienta, convertir `![[archivo.png]]` en `![](ruta)`; en Obsidian se puede fijar el ancho con `![[archivo.png|500]]`.

**G-2. Figuras que faltan (de `informe_img.md`)**
- [ ] G-2.1 **Propias de prioridad alta:** ficha 3 (foto de la escena: pelota roja, base café y cubo), ficha 4 (brazo real con F base, D codo, A muñeca, B garra rotulados), ficha 16 (diagrama del prototipo en lugar de la Figura 1 en ASCII, más captura de la página y foto del montaje), ficha 17 (diagrama de la arquitectura propuesta en lugar de la Figura 2 en ASCII) y ficha 19 (captura de la prueba preliminar de detección).
- [ ] G-2.2 **Propias de apoyo:** ficha 2 (cadena visión → ESP32 → hub y qué cubre cada antecedente), ficha 9 (secuencia HSV propia; depende de C-6) y ficha 18 (secuencia de los nueve pasos).
- [ ] G-2.3 **De fuente:** ficha 13 (Capaldi, Fig. 4 y Tabla 2 o 3; CC BY 4.0). Opcionales: fichas 6, 7, 14, 10, 12 y 5. Ficha 14 (Tzompantzi): primero abrir el PDF (A-15).
- [ ] G-2.4 **Idea nueva:** ficha 20, diagrama de flujo del método de la revisión para 2.5 (Perplexity → NotebookLM y Gemini → 31 trabajos en 32 archivos).
- [ ] G-2.5 Corregir `informe_img.md`: pie de la ficha 14 (IJSR 8(4), pp. 775-780, no 8(8)); cambiar el título de Mohammed según A-16; marcar como confirmados Capaldi (Figs. 1A, 4, 7B, 14B y Tablas 2 y 3, CC BY 4.0) y Dang (Figs. 1, 10, 20, 21, 22 y 23; derechos reservados, solo redibujo); quitar el `[verificar]` de la ficha 13 sobre los segmentos 2 a 4; leer en la Fig. 14B los valores de Kp, Ki y Kd de la ficha 7.
- [ ] G-2.6 Para la ficha 1(b), LEGO Ideas: la URL que pasó el usuario es `/entries/…` y la referencia usa `/application/…`; decidir cuál abre bien y dejar una sola. El sitio bloquea mi acceso. Sin licencia clara: solo cita con enlace.

**G-3. Numeración final (cuando estén todas)**
- [ ] G-3.1 Renumerar por orden de aparición: 1.1 (1 y 2), 3.2 (3), 4.1.1 (4), 4.1.5 (5), 4.1.6 (6 y 7), 4.1.8 (8 y 9), 4.1.9 (10), 4.2 (11 y 12), 4.3 (13 y 14), 4.4 (15), y cambiar las citas de texto «Figura 1» y «Figura 2» por los números nuevos.
- [ ] G-3.2 Agregar una lista de figuras si el docente la pide (ver E-4) y revisar el anexo de acrónimos por si aparecen siglas nuevas en los rótulos.
- [ ] G-3.3 Antes de insertar cualquier figura de fuente: abrir el PDF, confirmar número y página, revisar la licencia y decidir si se reproduce o se redibuja.

---

## H. Sesión 5 (2-dic-2026): lo hecho y el orden de lo que sigue

**Hecho**
- [x] Lote 5 (bk `informe 10.md`): Tzompantzi 8(4) pp. 775-780 y DOI; Rangarajan 4(6) 74-88; Capaldi y Shah sin `[verificar]`; Dang 54(1); 4.1.7 con «no indica el tamaño del modelo»; advertencia de Capaldi sobre el Wi-Fi en 4.1.8 y 4.3; Dang en Tablas 1 y 4 y 4.1.9 (interfaz local por USB, MQTT en la web, cámara no especificada).
- [x] Dang: se cita «Dang» (decisión sin certeza total; el resumen en serbio y las autocitas usan «Thinh» y «Cong» como apellido). Si el docente lo pide: «Thinh, D. P.» y «Thinh et al.».
- [x] Pybricks: *Robotic arm with vision* pasó a Valk (2026); letras a = BLE broadcast, b = Mediciones, c = Motor, d = Use your phone (bk `informe 11.md`).
- [x] Los tres archivos de trabajo (`contexto22.md`, `resumen_22.md` sección 12 y esta bitácora) quedaron actualizados.

**Lo que sigue, en orden** (siguiente respaldo: `informe 13.md`; avisar «cambios masivos, bk necesario» antes de cada lote)
- [~] H-1 (V1 a V6 hechos en la sesión 6; quedan V7 a V10) **Verificar con el cuaderno** (prompts V1 a V10 en `contexto22.md`, sección 7), de a una y pegando cada respuesta: V1 Suhaeb (A-1), V2 Monroy Moya (A-2), V3 y V4 tesis ESPE y UPS (A-3, A-4), V5 Intisar (A-5), V6 Markvicka (A-6), V7 a V10 metadatos (A-7 a A-10). Tras cada una, decidir y marcar la bitácora; aplicar en un lote.
- [~] H-2 **Resto del lote 6, limpieza interna** (E-6 en parte, E-7, E-8, E-9, E-10). Ya hecho: E-3 (bloque «Estado del borrador», notas «Verificar…», línea meta de la sección 3 y fila «Ambiental») y la frase repetida de *smart sensors*. Falta: compactar 1.1; «Autor pendiente» de Tampere y JRC (conviene esperar a B-5, por si Perplexity da los autores); acrónimos que sobran (ASEE y JRC solo aparecen en referencias; MQTT sí se usa); aclarar 4.1.3 (brazo sin hombro: se necesitan las longitudes reales de los eslabones) y 2.3 (cuántos de los 31 son PDF y cuántos proyectos web: se necesita el dato del usuario).
- [ ] H-3 **Perplexity** (B-1 a B-5; prompts en `contexto22.md`): PID, definiciones de IA, aforo, aprendizaje activo y metadatos.
- [ ] H-4 **Tareas del usuario** (C-2 a C-9): institución, carrera, asignatura, docente y fecha; costo real; formato APA y «sustentar» con el docente; video de Pybricks (C-7); README de los cuatro proyectos abiertos (C-8); opcional C-5 y C-6.
- [ ] H-5 **Lote 7, imágenes** (sección G) y **lote 8, cierre** (E-5, E-11, E-12, E-16, E-17 y revisión de coherencia).

**Marcadores que quedan en `informe.md`** (para buscar con Ctrl+F): `[verificar]`, `[pendiente]`, `[cita pendiente]`, `[Autor pendiente]`, `Autores pendientes` y `s. f.`.

---

## I. Sesión 6 (2-dic-2026): lo hecho y el orden de lo que sigue

**Hecho** (worker `alx_hot`, inicio 20:14, tokens a las 01:14; bk `informe 13.md`)
- [x] V1 a V6 respondidas por NotebookLM y aplicadas a `informe.md` (A-1 a A-6, D resuelta; detalle en `resumen_22.md`, sección 13): Suhaeb 85 a 110 ms según la acción; Monroy Moya (2026) en 13 citas y en la referencia; aforo UPS en la p. 3; 38 a 50 ms quitados de 4.1.7; Intisar y Markvicka sin `[verificar]`; «menos de 80 USD» en 3.3; línea nueva en 2.4.
- [x] `resumen_22.md` (sección 13), `contexto22.md` (secciones 1, 3, 4, 5, 6 y 7) y esta bitácora actualizados al cierre.

**Cabos sueltos de V1 a V6** (respaldo usado en la sesión 7: `informe 14.md`; siguiente: `informe 16.md`)
- [x] I-1 RESUELTO (sesión 7): los 38 a 50 ms **sí** están en Aucapiña e Iza (2019), `T-ESPEL-MEC-0165.pdf`, p. 164, Cap. VI: tiempo de inferencia de MobileNet_0.5_224 con imágenes de 224×224 píxeles (no es latencia de comunicación; Kumar no era el origen). Repuesto en 4.1.7 y en la Tabla 3. Página confirmada en N1 (p. 164 impresa = p. 187 del archivo PDF; J-2). Pregunta original: **A-19 (nuevo):** buscar de dónde salió el «38 a 50 ms» que se atribuía a Aucapiña e Iza (posible origen: Kumar et al., 38 ms de ida y vuelta, o una respuesta mezclada del cuaderno). Si se halla la fuente correcta, reponer la cifra en 4.1.7 con su cita.
- [x] I-2 RESUELTO (sesión 7): el kit de Markvicka cuesta menos de 200 USD (172 USD en total; pp. 3 a 5); que los servos de bajo costo limiten la carga útil **no está en las fuentes** y se quitó de 1.1, la Tabla 5 y la conclusión 3 (la Tabla 1 no la tenía). Pregunta original: **A-20 (nuevo):** consulta corta a NotebookLM sobre Markvicka et al. (2023): confirmar el «menos de 200 USD» del kit propio y que los servos de bajo costo limiten la carga útil (1.1, Tabla 1 y Tabla 5).
- [ ] I-3 **A-21 (nuevo):** abrir la primera página del PDF de Suhaeb y Risal (2024) y confirmar la revista (*JESSI* 5(3), pp. 249-254); confirmar el título exacto de Monroy Moya et al. (2026); buscar el enlace de ASEE (peer.asee.org) para la referencia de Markvicka.
- [ ] I-4 **E-18 (nuevo):** en 3.1 queda un `[verificar]` suelto después de holgura (Ntambara) y fricción (Intisar; Eiammanussakul y Sangveraphunsiri); revisar con V8 (Ntambara) y una consulta sobre fricción en Intisar.
- [ ] I-5 La Fig. 6 de Suhaeb (50 ms con 1 usuario y 70 ms con 10) no se usó en el informe; solo agregarla si se lee el gráfico en el PDF.

**Lo que sigue, en orden**
- [~] I-6 (V7 a V10 hechos en la sesión 7; ver sección J para lo que queda) **V7 a V10** (metadatos; prompts en `contexto22.md`, sección 7), de a uno: archivos sin autor y año (`2010S03C01.pdf`, `2402.17243v1.pdf`, `30-100-1-SP.pdf`, `978-3-642-32527-4_17.pdf`, `P-00W-KW7.pdf`), Ntambara, Zuiev, Kumar, Wu, Medel, Gunardi, Fernández Panadero y Narmadha (A-7 a A-10).
- [ ] I-7 Resto del lote 6 de limpieza (H-2): compactar 1.1, Tampere y JRC (tras B-5), acrónimos, 4.1.3 y 2.3.
- [ ] I-8 Perplexity (B-1 a B-5), tareas del usuario (C-2 a C-9), lote 7 (imágenes, sección G) y lote 8 (cierre: E-5, E-11, E-12, E-16, E-17).

---

## J. Sesión 7 (6-dic-2026): lo hecho y el orden de lo que sigue

**Hecho** (worker `alx_hot`, inicio 17:52, tokens a las 22:52; bk `informe 14.md`)
- [x] V7 a V10 y dos consultas extra (Markvicka y los 38 a 50 ms) aplicados a `informe.md` como lote 6b (16 ediciones; detalle en `resumen_22.md`, sección 14): Oliveira 2022 (citas y referencia); Narmadha pp. 191-199 y DOI; Ntambara con iniciales; Medel pp. 78-88; Gunardi *IJATEC-IRIS*; Wu (s. f.); Fernández Panadero con `[verificar año]`; 38 a 50 ms repuestos en 4.1.7 y Tabla 3; claim de carga útil de Markvicka quitado; 2.4 actualizado.
- [x] `resumen_22.md` (sección 14), `contexto22.md` (con los prompts N1 a N12 en la sección 7) y esta bitácora actualizados al cierre.
- [x] Lote 6c (bk `informe 15.md`; N1, N2 y N12; 9 ediciones): Tabla 5 con Capaldi, Dang y Shah (fila nueva «Actuadores»); recomendación 4 con Shah; 1.1: Dang con transformación calibrada y cinemática inversa (N12: el sistema actual sí la usa; el trabajo futuro es la planificación de trayectorias) y Shah con enfoque doméstico. Resuelven J-2, A-14 y E-17 y avanzan E-5.

**Lo que sigue, en orden** (siguiente respaldo: `informe 16.md`; avisar «cambios masivos, bk necesario» antes de cada lote)
- [ ] J-1 **Metadatos que no están en los PDF** (búsqueda web o Perplexity, B-5; A-7 a A-9 residuales): revista, volumen y DOI de Ntambara; revista y páginas de Zuiev; páginas de Kumar; revista y año de Medel, Fernández Panadero y Gunardi (nombre completo, volumen y páginas); congreso y DOI de Oliveira; qué es `978-3-642-32527-4_17.pdf` (sin datos); y qué trabajo del informe es `2402.17243v1.pdf` (EDULEARN23).
- [x] J-2 RESUELTO (N1): los 38 a 50 ms están en `T-ESPEL-MEC-0165.pdf`, Cap. VI (6.1), p. 164 impresa = p. 187 del archivo PDF. Ya estaba citado como p. 164.
- [ ] J-3 Cabos de la sesión 6 que siguen: I-3 (revista de Suhaeb, título de Monroy Moya, enlace de ASEE), I-4 (`[verificar]` suelto de 3.1), I-5 (Fig. 6 de Suhaeb, opcional).
- [ ] J-4 Resto del lote 6 de limpieza (H-2), Perplexity (B-1 a B-4), tareas del usuario (C-2 a C-9), lote 7 (imágenes, sección G) y lote 8 (cierre).
- [x] J-6 HECHO (sesión 7, lote 6d, bk `informe 16.md`; N3 a N11 respondidas, 6 ediciones): Mohammed sin «under different illumination conditions» en la referencia (título exacto del PDF); Lim quitado de la confusión rojo/café (3.2 y 4.1.5; no está en la fuente); 3.1 sin Intisar y sin `[verificar]` (Ntambara: la holgura no se midió por separado; Eiammanussakul: fricción minimizada y error por gravedad); 4.1.3 aclara que la fórmula (Ec. 10, a₂ = 105 mm, a₃ = 100 mm, brazo de 5 GDL) es solo ilustrativa para este brazo sin hombro (cierra E-9 y A-16 en parte); 4.1.8 con las 2 pruebas por distancia de Tzompantzi. Cierra I-4 y avanza A-15, A-16, A-17 (Mada Sanjaya: Tabla 1 de calibración, Fig. 4 coordenadas por color p. 3, Fig. 7 red de 20 neuronas p. 4, Fig. 8 ángulos predichos p. 5; Mohammed: Fig. 3 esquema del robot p. 3 y Fig. 8 BGR a HSV p. 5; Tzompantzi: Fig. 9 a 1 m y Fig. 10 a 40 m, p. 5) y la parte de portadas de I-3 (Suhaeb: *JESSI* 5(3), 249-254; título de Monroy Moya confirmado). **Decisiones del usuario:** NO cambiar todavía (a) Dang: MQTT/Blynk (N9: el cuaderno dice que Blynk no aparece en ese PDF; el usuario lo verifica luego con Ctrl+F), (b) Yilmaz: el fusible (la leyenda de la Fig. 5 dice «4.2V Glass Fuse», no 4,2 A; confirmar en la figura) y (c) 2.3 (conteo de fuentes: el cuaderno tiene 34 = 32 PDF, 1 página web y 1 nota de chat de Gemini; se corrige luego). Monroy Moya se mantiene en 2026 (el cuaderno repite 2024 por error). Siguiente respaldo: `informe 17.md`.
- [x] J-5 (hecho, ver J-6) **Preguntas N3 a N11 al cuaderno** (prompts en `contexto22.md`, sección 7; orden recomendado: N10, N5, N3, N4, N8, N11, N6, N7, N9; se pegan de a una con el cierre común). Qué cierra cada una: N10 → E-10 (conteo de 2.3); N5 → A-16 y E-9 (4.1.3, fórmula y brazo sin hombro); N3 → datos de Lim y Yilmaz (1.1, Tabla 1); N4 → Mohammed, Monroy Moya y referencia de Anusha; N8 → I-4 / E-18 (`[verificar]` suelto de 3.1); N11 → I-3 (portadas de Suhaeb y Monroy Moya); N6 → A-17 (figuras de Mada Sanjaya); N7 → A-15 (Tzompantzi); N9 → D (Dang: MQTT y Blynk) y E-16. Tras cada respuesta: decidir y aplicar con `informe 16.md`.

---

## K. Sesión 8 (6-dic-2026): lo hecho y el orden de lo que sigue

**Hecho** (worker `alx_gml`, inicio 19:13, tokens a las 00:13; bk `informe 17.md`)
- [x] K-1 **Lote 6e** (4 ediciones; detalle en `resumen_22.md`, sección 15): Dang con la mención de Blynk IoT (sección 2, p. 3) en 4.1.9 y la Tabla 1, manteniendo MQTT; Yilmaz sin «fusible de 4,2 A» (ahora «fusible de vidrio contra sobrecorriente», 4.1.4); Capaldi con Kp = 0,3, Ki = 0,003 y Kd = 2 de la Fig. 14B en 4.1.4 (lectura de la leyenda). Cierra P-1, P-2 y P-3 (sin cambios en el informe) y deja P-4 parcial.
- [x] K-2 Antes del respaldo (19:08 a 19:11, bk `informe de paso.md`) ya se habían aplicado F2 (84,28 % como ensamblado en la conclusión 1), F6 (holgura de la Tabla 5 atribuida a Ntambara) y F7 (4.1.2 con Pybricks, s. f.-e, y su referencia).
- [x] K-3 `pendientes.md` (P-1 a P-4 con resultados y estado), `resumen_22.md` (sección 15) y esta bitácora actualizados.

**Lo que sigue, en orden** (siguiente respaldo: `informe 18.md`; avisar «cambios masivos, bk necesario» antes de cada lote)
- [x] K-4 HECHO (lote 6f, bk `informe 18.md`; respuestas en `Untitled 12.md`) **F1, F3, F4 y F5** (sección 6 de `pendientes.md`, con sus prompts), de a uno al cuaderno: F1 Kumar (¿Wi-Fi o Bluetooth clásico? afecta 4.1.8), F3 Markvicka (¿usa cámara? afecta 1.1 y la Tabla 4), F4 Intisar (¿es 94,6 %? afecta 1.1, la Tabla 3 y la conclusión 3), F5 Rangarajan y Bianchini (¿rojo contra café? afecta 3.2 y 4.1.5).
- [ ] K-5 Abrir el PDF de Capaldi y ubicar la Tabla 2 (el cuaderno dijo que no existe; la sesión 4 la confirmó en PeerJ). Confirmar a ojo Kp, Ki y Kd de la Fig. 14B.
- [ ] K-6 Metadatos que no están en los PDF (J-1), cabos I-3 y I-5, limpieza (H-2), Perplexity (B-1 a B-4), tareas del usuario (C-2 a C-9), lote 7 (imágenes, sección G) y lote 8 (cierre).
- [x] K-7 **Lote 6f** (bk `informe 18.md`; 6 ediciones, a las 19:50): F3 Markvicka (no usa cámara; fila quitada de la Tabla 4), F4 Intisar (94,6 % es solo por forma; 93,33 % por color), F1 Kumar (Wi-Fi; umbrales de RSSI y área de 30 × 20 m en 4.1.8) y F5 Rangarajan y Bianchini (sin rojo-café; 3.2 y 4.1.5 reescritos). Con esto quedan hechos F1 a F7. También 2.3 reescrito (P-25: 32 trabajos distintos, 29 citados).

---

## L. Sesión 9 (6-dic-2026): lectura completa de `informe.md` y actualización de los archivos de control

**Hecho** (skill 2 plan; inicio 22:51, tokens a las 03:51; sin lote de edición al informe)
- [x] L-1 Se leyó `informe.md` completo y se cotejó con `contexto22.md`, `pendientes.md`, `resumen_22.md` y esta bitácora. Los puntos de Prioridad 1 de la revisión del 22-nov (resumen, sección 5) están todos resueltos en el texto del informe.
- [x] L-2 `pendientes.md`: estado y respaldos al día (6f hecho; siguiente `informe 19.md`); P-13 y P-25 limpios (se quitó el texto duplicado); F1, F3, F4 y F5 sin las frases anteriores a la verificación; P-28 como parcial; P-30 con 4.4 en versión mínima; sección 7 nueva con los hallazgos R-1 a R-9.
- [x] L-3 `contexto22.md` y `resumen_22.md` actualizados (sección 16 del resumen).
- [x] L-7 **Lote 6g** (bk `informe 19.md`; 3 ediciones): R-2 Fernández Panadero (referencia con *IEEE EDUCON 2010 Conference*, pp. 503-512; 1.1 con el 98 % de 98 encuestados, p. 508; Tabla 5 con la atribución separada). R-1 lo quitó el usuario. R-3 (Apple M2) resuelto sin cambios: la Tabla 6 de Capaldi lo lista como CPU. P-4: la Tabla 2 de Capaldi existe (falta su página en el PDF). NotebookLM se equivocó al decir que el 98 % no estaba en las fuentes.

**Lo que sigue, en orden** (siguiente respaldo: `informe 20.md`; avisar «cambios masivos, bk necesario» antes de cada lote)
- [ ] L-4 **Metadatos por web** (P-5 a P-14; no necesitan bk porque solo tocan referencias).
- [ ] L-5 Tareas del usuario: P-20 a P-24 y **R-8** (descripción del cubo y de la base en 3.2); opcional P-26.
- [ ] L-6 Cabos de `pendientes.md` sección 7 (R-1 a R-9): R-7 (conteo de 2.3) pide verificación; R-4, R-5 y R-6 son de edición (R-1, R-2 y R-3 ya cerrados).
- [ ] K-5 sigue abierto: ubicar la Tabla 2 de Capaldi en el PDF y confirmar a ojo Kp, Ki y Kd de la Fig. 14B.
- [ ] Lote 7 (imágenes, sección G) y lote 8 (cierre: 4.4 con cifras propias, coherencia de años, conteos y citas).
