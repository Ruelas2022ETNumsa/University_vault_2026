# Resumen 22 de noviembre de 2026: revisión y refinamiento de `informe.md`

**Hora de inicio de sesión:** 18:39 (sesión 1), 20:06 (sesión 2; los tokens se reestablecen a las 01:06) y 21:43 (sesión 3, worker `alx_gml`; los tokens se reestablecen a las 02:43) y 23:25 (sesión 4, skill 2 plan, worker `alx_hot`; los tokens se reestablecen a las 04:25) y 19:43 (sesión 5, 2-dic-2026, skill 2 plan, worker `alx_gml`; los tokens se reestablecen a las 00:43) y 20:14 (sesión 6, 2-dic-2026, skill 2 plan, worker `alx_hot`; los tokens se reestablecen a las 01:14) y 17:52 (sesión 7, 6-dic-2026, skill 2 plan, worker `alx_hot`; los tokens se reestablecen a las 22:52)
**Bitácora de pendientes:** `bitacora_22.md` (estado vigente de lo que falta)
**Objetivo del día:** refinar el primer borrador completo del informe (`informe.md`, secciones 1 a 6) y dejarlo listo como trabajo investigativo. Se corrige por una lista de pendientes ordenada por prioridad, de a uno.

---

## 1. Qué es este trabajo

Informe universitario de una materia investigativa:
**"Control de un brazo robótico educativo mediante visión por computadora e IA: revisión de antecedentes y propuesta de integración con un prototipo LEGO"**.

- Es un informe **puramente teórico / documental**. No presenta resultados de IA sobre el brazo.
- Se basa en otros papers y tesis del tema. El sustento del trabajo son esos antecedentes.
- El prototipo base (LEGO Inventor 51515 + Pybricks + ESP32 con página web servida por el propio ESP32) ya funciona y se entrega en otra materia. Es la base sobre la que se **propone** la arquitectura de IA: un módulo externo de visión que envía órdenes a las rutas web del ESP32.
- Idioma: español, directo. Si hay dudas, preguntar antes de escribir.

## 2. Esquema del docente (respetar orden y títulos)

1. **Introducción y antecedentes:** indicar brevemente los antecedentes y el propósito general del trabajo.
2. **Objetivo:** indicar el alcance o la profundidad del estudio y sus limitaciones.
3. **Justificación del proyecto:**
   - Por qué el estudio es importante para la institución y cuál es el escenario del proyecto.
   - Dice **por qué** se quiere hacer la investigación y **qué impacto** se busca lograr cuando termine (científico, tecnológico, económico, social, ambiental u otro).
   - Responde: **¿para qué servirá?**
4. **Desarrollo del proyecto:** incluye los conceptos teóricos en los que se fundamenta (**marco teórico**).
5. **Conclusiones y recomendaciones.**
6. **Referencias bibliográficas e internet.**
- **Al final:** nota o sección titulada **"Guía resumen del manual de publicaciones con normas APA"** y un **anexo** con la lista de acrónimos.

## 3. Cómo estamos trabajando (flujo de fuentes)

1. **Perplexity** (Deep Research, foco Académico) entregó las fuentes: tesis y papers.
2. Las fuentes se descargaron y se cargaron en **NotebookLM** (26 PDF), que es la base del informe. NotebookLM extrajo los puntos por tema y se hizo un inventario.
3. Con esas extracciones y el esquema del docente se escribió el **primer borrador completo** (`informe.md`).
4. Ahora se refina: revisión del borrador, lista de pendientes por prioridad y corrección uno por uno.
5. Antes de entregar hay que **verificar cada dato contra el PDF original** (hasta hoy las citas salen de extracciones de NotebookLM, no de una lectura completa).

**Reglas de trabajo**

- **No inventar datos.** Lo no verificado se marca `[verificar]`, `[pendiente]` o "s. f.".
- Estilo de citas: **APA 7**, `(Autor, año)`. Aún no es definitivo; confirmar con el docente.
- Antes de reescribir archivos grandes: avisar **"cambios masivos, bk necesario"** y esperar la copia de respaldo.
- Respaldos del informe: `informe 1.md` a `informe 9.md` (el 5 y el 6 son el estado al inicio de la sesión 2; el 7 es posterior al lote 1; el 9 es el estado justo antes del lote 4; el 10, justo antes del lote 5; el 11, justo antes de reordenar Pybricks; el 12, justo antes del lote 6 parcial). El 13 es el estado justo antes del lote 6 de verificación (V1 a V6) e `informe 14.md`, el estado justo antes del lote 6b de metadatos (V7 a V10 y extras) e `informe 15.md`, el estado justo antes del lote 6c (N1, N2 y N12). Antes de otro cambio masivo: `informe 16.md`.
- Las preguntas pendientes para NotebookLM (A1 a A18), Perplexity (B1 a B10) y las tareas propias (C1 a C6) están en el contexto de sesión; se irán trayendo de a poco según la prioridad. El estado vigente de lo que falta está en `bitacora_22.md`.

## 4. Decisión sobre "sustentar la implementación de IA"

La sección 3.2 dice que la materia "requiere sustentar la implementación de IA". Criterio actual (**a confirmar con el docente**): el sustento puede ser **teórico-documental**, nombrando los trabajos (papers y tesis) en los que se basa la propuesta, y adjuntando los **enlaces de los videos** de esos trabajos cuando existan. Por eso la sección 4.4 se renombraría a algo como "Estado del prototipo y plan de validación" y no se hace prueba de concepto, salvo que el docente la pida.

- Pendiente: encontrar y verificar los enlaces de video de los trabajos citados `[verificar]`.
- Opción de respaldo si el docente pide algo implementado: detección HSV de la pelota y el cubo desde foto o video, centroide y ángulos predichos por la tabla de calibración, sin mover el brazo.

## 5. Revisión del borrador (22-nov)

**Veredicto:** cumple el esquema (secciones 1 a 6 en orden, guía APA y anexo al final). Sólido en antecedentes y marco teórico. Flojo en: coherencia de la propuesta (4.3), metodología de la revisión, fundamentos de IA y datos sin verificar.

### Prioridad 1: errores de fondo o contradicciones (se corrigen primero, de a uno)

*Estado al 6-dic (sesión 9, tras leer `informe.md`): los puntos 1 a 7 están resueltos en el texto del informe; el punto 8 sigue parcial (V1 a V11 y N1 a N12 hechos; faltan los metadatos P-5 a P-12 de `pendientes.md`).*

1. **Cámara y módulo de IA: tres versiones distintas.** Tabla 1 (cámara = celular conectado al hub), sección 4.1.6 (versión con cámara de celular, tablas con interpolación) y sección 4.3 (cámara con PC o Raspberry Pi hacia el ESP32). Fijar una sola arquitectura y explicar cómo convive el Bluetooth del hub (emisión del ESP32 frente a la cámara del celular).
2. **Sección 4.1.8 dice que no hay mediciones de latencia BLE en las fuentes,** pero Tzompantzi et al. (2019) tiene una tabla de tiempos de respuesta (A4). Verificar. También aclarar si los 40 m son de Wi-Fi, BLE o ambos.
3. **Conclusión 1: rango de acierto 84 % a 94,6 %,** pero 4.1.7 y la Tabla 3 reportan 97,28 %; además el 84 % es "confiabilidad global" (otra métrica).
4. **Conclusión 3: dice "comparable"** a técnicas más pesadas, pero la Tabla 3 y las limitaciones dicen que las cifras no son comparables. Suavizar o quitar.
5. **Medición con sniffer (Pybricks, s. f.-e):** fue con un City Hub, firmware 4.1.0b2, no con el 51515. 4.3 la generaliza a "unos 10 mensajes por segundo". Aclarar.
6. **"Brecha" (1.1) demasiado fuerte:** el proyecto de Pybricks con SPIKE Prime y cámara de celular, y *smart sensors*, ya usan el celular como cámara de un hub LEGO. La novedad real es la página web del ESP32 más un módulo de IA externo.
7. **"La pelota y el cubo" aparecen en 4.3 y 5.3 sin haber presentado la tarea.** Describirla en 3.2 o 4.2.
8. **Verificar contra los PDF (C1, A1 a A14):** autores del JRC (B1), título y autores de Intisar, año de Aucapiña y Monroy Moya, revista de Gunardi, Fernández y Medel, páginas de Tzompantzi.

### Prioridad 2: rigor investigativo y esquema

- Datos de institución, carrera y asignatura (cabecera, 3.1 y 3.2) (C2).
- Subsección corta de **metodología de la revisión** (cómo se buscaron las fuentes y criterios). Conciliar "26 fuentes" con las 28 referencias (las dos tesis ESPE pueden contar como dos archivos, A2).
- **4.1.7:** definir IA, aprendizaje automático, red neuronal y detección de objetos (MobileNet, YOLO).
- Apoyos débiles: el PID y el control de posición (4.1.4) se apoyan en un robot de rehabilitación (Eiammanussakul) y falta cita para el término integral (usar B2); verificar que Pybricks (s. f.-b) respalde que el 51515 corre Pybricks (4.1.2); verificar "aprendizaje activo más efectivo" y "aforo reducido" (3.1 y 3.2).
- Costo real del montaje (C3) y fuente de "diseños modulares abiertos" (A18).

### Prioridad 3: formato APA y limpieza

- Letras de Pybricks (s. f.-a a s. f.-e) según el orden alfabético del título: BLE broadcast, Mediciones, Motor, Robotic arm, Use your phone.
- Fuentes sin autor (Tampere, JRC): título en la posición del autor; sin "[Autor pendiente]" (B10).
- Quitar material interno: bloque "Estado del borrador", notas "Verificar contra los trabajos completos", líneas meta de 3.3 (fila "Ambiental: omitir").
- Figuras 1 y 2 como diagramas reales; formato APA 7 de tablas y figuras.
- Confirmar con el docente el formato de la guía APA (C4).
- Anexo de acrónimos: agregar RGB, DC-DC; revisar los que sobran.

### Prioridad 4: opcional

- Medir el retraso orden-movimiento del prototipo (C5).
- Fuentes extra de Perplexity (B4 a B9): LEGO y BLE, comunicación de un solo sentido, detectores livianos, HSV con rojo y café.

## 6. Estado del prototipo (referencia, de `resumen_21.md`)

- Arquitectura: celular → Wi-Fi (red propia `BRAZO_LEGO`, página en `192.168.4.1`) → ESP32 (`esp32/web_control.py`, guardado como `main.py`) → BLE broadcast de Pybricks, canal 1, tupla `(articulacion, angulo, id_orden)` → hub (`ha9.py`, modo R) → motores.
- Un motor a la vez; vigilancia de voltaje (pausa bajo 5500 mV); límites de ángulo en el hub; órdenes durante un movimiento se descartan.
- Rutas web del ESP32: `/s` (slider), `/go` (accionar), `/pos`, `/cero`.
- Sin canal de vuelta hub → ESP32; retraso "mínimo" pero no medido; falta recalibrar ángulos negativos.

## 7. Registro de avance de la sesión

- [x] Lectura de `informe.md` y `resumen_21.md`.
- [x] Revisión contra el esquema y lista de prioridades (sección 5).
- [x] Decisión provisional sobre "sustentar" (sección 4).
- [x] Prioridad 1, punto 1: cámara y módulo de IA. **Decidido: opción A (PC + ESP32)**; Tabla 1, 4.1.6 y 4.3 reescritas (sección 9).
- [x] Prioridad 1, puntos 2 a 7 aplicados al informe (sección 9). El punto 8 (verificar contra los PDF, C1) sigue abierto.
- [~] Prioridad 2 parcial (conciliación de fuentes, método de la revisión, definiciones de IA con cita pendiente, aforo y aprendizaje activo corregidos); quedan datos de institución, costo real y citas de PID e IA. Prioridad 3 y 4 sin hacer (sección 9).
- [x] Lote 4: Dang, Capaldi y Shah integrados al informe, con la brecha reformulada (sección 9).
- [x] Bitácora de pendientes creada: `bitacora_22.md`.
- [ ] Verificación contra los PDF (C1), Perplexity A3 a A6 y B, prioridades 3 y 4, y prueba mínima para 4.4: ver `bitacora_22.md`.

## 8. Decisión: arquitectura de la propuesta = opción A (PC + ESP32)

**Arquitectura única para el informe:** cámara USB/webcam en la PC → módulo de visión/IA en la PC (Python + OpenCV, luego detector profundo) → Wi-Fi (HTTP, rutas `/s` y `/go`) → ESP32 → BLE broadcast Pybricks → hub 51515 → motores. Se descarta la cámara del celular conectada al hub (*smart sensors*, `ha7.py`) como parte de la propuesta; queda solo como antecedente del proyecto. El celular queda como interfaz manual (la página web).

**Resumen del prototipo `ha9.py` (palabras del usuario):** Pybricks + hub + ESP32 + celular. Desde la página web, con un slider, se manda al ESP32 cuándo y cuánto mover un motor; se mueve un motor a la vez; funciona bien; el ESP32 recuerda el ángulo anterior de cada motor al volver a una articulación (es el ángulo *ordenado*, no el alcanzado).

### Antecedentes encontrados para la opción A (web, 22-nov) `[verificar contra el PDF]`

**Estado (sesión 3):** Dang, Shah y Capaldi ya están cargados en NotebookLM, verificados en parte (N22 a N24) y citados en el informe (sección 9, lote 4). Bera y las dos fuentes "por revisar" no se citan.

1. **Dang, Van, Nguyen, Nguyen, Tran, Huynh, Phi, Vo y Vo (2026)** (orden de nombres vietnamitas por confirmar; autor de correspondencia Vo Duy Cong). *Development of an educational robotic platform with dual control interfaces and intelligent computer vision-based interaction*. FME Transactions, 54(1), 93-106. DOI en el PDF: 10.5937/fme2601093P. Brazo de 4 GDL con ESP32, YOLOv12 corriendo en una laptop (solo CPU), ángulos enviados al controlador. Interfaz web (el resumen dice MQTT; la sección 2 dice Blynk: contradicción interna del artículo). PDF: https://scindeks-clanci.ceon.rs/data/pdf/1451-2092/2026/1451-20922601093T.pdf
2. **Shah y Arockia Doss (2026).** *Development of service robot manipulator for pick and place applications in domestic environment*. EPJ Web of Conferences, 355, 01001. DOI: 10.1051/epjconf/202635501001. ESP32 como punto de acceso Wi-Fi con página de sliders (igual que el prototipo), latencia menor a 150 ms, parada de emergencia en el navegador, YOLOv8-OBB y ROS/MoveIt **en simulación**. Tiene un video del modelo físico (Fig. 6, archivo .mp4 dentro del artículo). PDF: https://www.epj-conferences.org/articles/epjconf/pdf/2026/11/epjconf_staaar2026_01001.pdf
3. **Capaldi (2024).** *A low-cost wireless extension for object detection and data logging for educational robotics using the ESP-NOW protocol*. PeerJ Computer Science, 10, e1826. DOI: 10.7717/peerj-cs.1826. Robótica educativa (VEX V5) + ESP32 + PC con visión (YOLOv8); mide distancia, tiempo de ida y vuelta y detección; incluye ajuste de PID. Análogo directo de hub cerrado + ESP32 + PC. https://peerj.com/articles/cs-1826
4. **Bera (2026, 1 de octubre).** *Computer-vision-based robotic arm*. Electronics For You (revista, no revisada por pares; parte del texto es de acceso con registro). Laptop, Raspberry Pi 5 o servidor GPU hacen la visión; el ESP32 hace el control en tiempo real; comunicación por Wi-Fi, Ethernet o serial (y ESP-NOW). **Video de la prueba de concepto:** https://www.youtube.com/watch?v=PHznMxfTjuo. Página: https://www.electronicsforu.com/electronics-projects/computer-vision-based-robotic-arm
5. Por revisar (no verificados): *Development and experimental validation of an educational robotic platform with machine vision and web-based monitoring for automation teaching*, Future Internet, 18(6), 325 (https://www.mdpi.com/1999-5903/18/6/325); TeleopLab (arXiv 2509.05547), interfaz de celular para laboratorios remotos (posible apoyo de la afirmación de "aforo reducido" de 3.2).

### Cambios previstos en `informe.md` (HECHOS: Tabla 1, 4.1.6 y 4.3 en la sesión 2; las filas de Dang, Shah y Capaldi en el lote 4 de la sesión 3, una vez cargadas las fuentes)

- **Tabla 1:** fila de LEGO Ideas y Pybricks sin "aquí la cámara es un celular"; agregar filas de Dang et al. (2026), Shah y Arockia Doss (2026) y Capaldi (2024).
- **4.1.6:** quitar el párrafo de "versión con cámara de celular" o pasarlo a una nota; el método de tablas con interpolación pasa a ser una opción de la PC.
- **4.3:** una sola arquitectura (cámara en PC); aclarar la convivencia del Bluetooth del hub (solo emisión del ESP32; el hub conectado a la PC degrada `observe` según Pybricks, s. f.-e) `[pregunta abierta]`.
- Referencias: agregar las fuentes nuevas en APA 7 una vez verificadas.

## 9. Registro de la sesión 2 (20:06; skill 2 plan, worker `alx-rul`)

**Herramientas.** NotebookLM se quedó sin tokens: se usa Gemini con el cuaderno `iaarm` (https://gemini.google.com/notebook/df4a68df-58fe-4c26-9070-2cfa24b4f409), que da menos metadatos (casi siempre sin autor ni año y con «Fuente N»). Pedirle siempre que identifique cada fuente por el nombre del archivo PDF; lo que salga de ahí se atribuye por inferencia y se marca `[verificar]`. Perplexity sigue para fuentes externas. Los cambios se hicieron con `edit_file` por lotes, cada uno tras un respaldo del usuario.

**Lote 1 (respuestas S0 a S8 de NotebookLM; bk `informe 6.md`).**
- Prioridad 1, puntos 1 a 7: arquitectura única (cámara USB en PC, Wi-Fi al ESP32, BLE de difusión al hub; celular solo manual); BLE medido solo con RSSI y 50 a 60 ms solo de Wi-Fi; conclusión 1 con 84 % a 97,28 % como métricas distintas; conclusión 3 sin «comparable»; sniffer con City Hub 4.1.0b2; brecha suavizada; tarea de pelota roja, base café y cubo descrita en 3.2.
- Nuevo: 2.5 método de la revisión; 28 trabajos distintos en 29 archivos; límites de alimentación en 4.1.4; definiciones de IA en 4.1.7 (cita pendiente); Kumar en 4.1.8; 4.1.9 con la Tabla 4 (visión separada del control); limitaciones pasan a Tabla 5; retorno, alimentación secuencial y parada por pérdida de enlace en 4.3; prueba preliminar en 2.4 y 4.4; agarre y cerrar el lazo en 5.3; diseños abiertos (Narmadha y Markvicka) en la Tabla 5; cinco referencias nuevas (Kumar, Narmadha, Ntambara, Oliveira, Zuiev) y acrónimos DC-DC, RGB, RSSI, UART, MQTT.

**Lote 2 (Perplexity A1, A2, A8; bk `informe 7.md`).**
- A1: solo la página del proyecto de Pybricks *Robotic arm with vision* (SPIKE Prime, celular como *smart sensor*, objeto rojo; autor Laurens Valk sin confirmar). No confirma batería ni motores simultáneos. Se quitó la frase de los videos con batería de 1.1 y 4.3 (queda `[pendiente]`).
- A2: sin tesis ni artículo arbitrado con la cadena completa. Cuatro proyectos abiertos con partes (Johnson 2026, osullivp 2021, GC-TO 2026, Anton's Mindstorms 2025) agregados a 1.1, Tabla 1, brecha, conclusión 1 y referencias. Verificar los README.
- A8: sin medición publicada de latencia de un paquete BLE en broadcast de ESP32; Cho et al. (2014) como modelo y Vieira y Rizzetti (2025, 44 y 85 ms, sistema en sentido contrario) agregados a 4.1.8 con títulos pendientes.

**Lote 3 (Gemini A3 a A7).**
- A3 y A4: no hay definición de PID ni de IA en las fuentes; solo definiciones parciales de aprendizaje automático, red neuronal y detección de objetos sin autor. Quedan como `[cita pendiente]`.
- A5: aforo limitado por pandemia en la UPS Guayaquil (Llerena y Salazar, 2022, por inferencia) y módulos limitados en la ESPE (Aucapiña e Iza, 2019). 3.2 y 3.3 corregidos; se quitó a Tzompantzi de esa afirmación.
- A6: sin meta-análisis. 3.1 reescrito y 1.1 corregido (Markvicka: 36 estudiantes, sin diferencia significativa en notas).
- A7: sin antecedente de tabla píxeles a ángulos con interpolación lineal; frase añadida en 4.1.6.

**Discrepancias abiertas (C1).** Suhaeb 85 a 92 ms frente a 85 a 110 ms; año de Monroy Moya (2024, 2025 o 2026); las dos tesis se mezclaron en NotebookLM y Gemini; Intisar sin sensores de agarre en las fuentes; metadatos sin verificar de Ntambara, Zuiev, Oliveira, Wu, Cho, Vieira, Kumar, Gunardi, Fernández Panadero y Medel.

**Pendientes.** (1) Perplexity: A3 (PID), A4 (definiciones de IA), A5 con *Benitez et al. (2020), HardwareX 8*, A6 (meta-análisis), metadatos B y opcionales; los prompts están en `contexto22.md`, sección A.6. (2) Usuario: C1 a C5, mirar el video o la página de Pybricks, verificar los README de los cuatro proyectos abiertos. (3) Prioridad 3 sin hacer: letras de Pybricks por título, material interno, figuras, formato de tablas, acrónimos y la frase repetida de *smart sensors* en 1.1. (4) Dang, Shah y Capaldi: resuelto en el lote 4 (más abajo).

**Lote 4 (sesión 3, worker `alx_gml`, inicio 21:43; NotebookLM N22 a N24 y N24b, Gemini N22b; bk `informe 9.md`).** NotebookLM llegó a su límite de consultas; N22b se corrió en Gemini (atribución por inferencia, `[verificar]`).
- **Dang et al. (2026)** (`1451-20922601093T.pdf`): nueve autores en el orden de la portada; FME Transactions 54, pp. 93-106, DOI 10.5937/fme2601093P; el número no aparece en el PDF. MQTT en el Abstract y en 3.3 (las órdenes de la web llegan al ESP32 como mensajes MQTT); Blynk solo en la sección 2. YOLOv12 corre en una laptop solo con CPU (el entrenamiento fue en Colab con GPU). Flujo: caja delimitadora, transformación calibrada de 2D al espacio del robot, cinemática inversa, ESP32, PCA9685 y servos MG996R. Gemini: sin mAP, sin tiempo de inferencia, sin tasa de éxito ni tiempo de ciclo (validación cualitativa), calibración solo mencionada como "transformación calibrada"; ruta de visión por USB (inferencia, `[verificar]`).
- **Capaldi (2024)** (`peerj-cs-10-1826.pdf`): VEX V5 con dos ESP32 (ESP-NOW) y RS-485; cámara OpenMV H7 por USB a una PC con YOLOv8 en Python. Pérdida de paquetes menor a 1 % de 0 a 40 m y 13,2 % a 60 m (recomienda 40 m o menos para lazo cerrado). Ida y vuelta de 187 ms (DE 57 ms); los segmentos 2 a 4 de la Tabla 2 no estaban en los fragmentos cargados, pero lo faltante cuadra con el total. 30 pruebas de clasificación (10 por condición). Inferencia de YOLOv8: 62,8 ms (Ryzen 9 5950X), 52,1 ms (Apple M2) y 8,41 ms (Quadro P2200). PID: interfaz con Kp, Ki y Kd y retorno del ángulo a 20 lecturas por segundo.
- **Shah y Arockia Doss (2026)** (`epjconf_staaar2026_01001.pdf`): WebSockets con ESP32 (ESPAsyncWebServer), latencia menor a 150 ms sin método de medición, parada de emergencia en el navegador (5.2.3); YOLOv8-OBB y ROS/MoveIt solo en simulación (Gazebo y RViz); el brazo físico (MG996R) es manual.
- **Cambios en `informe.md`:** 1.1 (visión con ESP32 y control remoto); brecha reformulada (la novedad no es la cámara, ni la PC con visión, ni el puente por separado, sino la combinación con el hub 51515 y Pybricks, la página del ESP32 y el módulo externo); Tablas 1, 3 y 4; 4.1.4 (PID de Capaldi), 4.1.7 (inferencia), 4.1.8 (187 ms, pérdida de paquetes, 150 ms) y 4.1.9; 4.3 (enlace inalámbrico y canal de vuelta); conclusiones 1, 3 y 5; recomendación 4; 2.3 (31 trabajos en 32 archivos) y 2.5 (Gemini); tres referencias y acrónimos CPU, GPU, ESP-NOW y RS-485.
- **Siguen `[verificar]`:** número y apellidos de Dang, ruta de visión por USB, revista y DOI de Capaldi y Shah, orden de autores de Shah, tamaño del modelo YOLOv8 y modelo de cámara de Dang.

## 10. Lo logrado hasta ahora (cierre parcial de la sesión 3)

- `informe.md` incorpora los lotes 1 a 4: arquitectura única (PC con visión, Wi-Fi al ESP32, BLE de difusión al hub), correcciones de fondo de la prioridad 1, método de la revisión, límites de alimentación, separación entre visión y control (Tabla 4), antecedentes de proyectos abiertos y los tres trabajos nuevos (Dang, Capaldi, Shah).
- La brecha se reformuló con cautela: ya existen PC con visión y ESP32 en plataformas educativas, hubs LEGO con cámara y ESP32 como puente hacia Pybricks; no se halló la cadena completa.
- Respaldos `informe 1.md` a `informe 12.md` y `resumen_22 1.md`; siguiente respaldo: `informe 13.md`.
- Bitácora de pendientes en `bitacora_22.md` (verificación en los PDF, Perplexity, tareas del usuario, discrepancias y ediciones).
- Lo más importante que falta: verificar los datos clave contra los PDF (C1: Suhaeb, Monroy Moya, las dos tesis, Intisar, Markvicka), cerrar los metadatos, datos de institución y costo, la prioridad 3 (formato y limpieza) y, si se puede, una prueba mínima o la medición del retraso para dar cifras propias al 4.4.

---

## 11. Registro de la sesión 4 (23-nov-2026; inicio 23:25; skill 2 plan; worker `alx_hot`): imágenes del informe

**Alcance.** Solo se trabajó la parte de imágenes. Claude no editó `informe.md` en esta sesión: el usuario insertó a mano las imágenes provisionales. No se creó `informe 10.md`. Se leyó `informe_img.md` (propuesta de 19 fichas con ubicación, fuente y pie APA) y no se modificó. Se comprobó que los 19 párrafos de anclaje de `informe_img.md` siguen siendo texto vigente de `informe.md`.

**Decisión del usuario al cierre:** por ahora no se aplica ninguno de los cambios señalados abajo; quedan como pendientes en `bitacora_22.md` (sección G y ediciones nuevas en A y E). Las imágenes quedan como provisionales: varias sin pie ni número.

### 11.1 Núcleo de figuras propuesto (de `informe_img.md`)

- **Núcleo (11):** fichas 2 (brecha), 3 (escena de la tarea), 4 (brazo rotulado), 9 (secuencia HSV), 13 (Capaldi, ida y vuelta y pérdida de paquetes), 15 (arquitecturas de Capaldi y Dang), 16a y 16b (prototipo base: diagrama y captura o foto), 17 (arquitectura propuesta), 18 (secuencia de la tarea) y 19 (prueba preliminar).
- **Opcionales:** 6 (cinemática, redibujo de Mohammed), 7 (PID de Capaldi), 14 (RSSI de Tzompantzi), 10 (montaje ArUco), 12 (red neuronal y YOLO), 5 (modo difusión de Pybricks). **Descartar:** 1, 8 y 11 (dependen de páginas web o PDF con licencia poco clara o aportan poco). **Idea nueva (no está en el archivo):** una ficha 20 con un diagrama de flujo del método de la revisión en 2.5.
- Las propias (3, 4, 16b, 19) salen de dos sesiones: una de fotos del montaje y una de capturas. Las fichas 9 y 19 dependen de la prueba mínima C-6.

### 11.2 Fuentes de figuras verificadas en la web (23-nov)

| Fuente | Figuras útiles | Licencia | Enlace |
| ------ | -------------- | -------- | ------ |
| Capaldi (2024), PeerJ CS 10:e1826 | Fig. 1A (cámara por USB a la PC y PC a VEX por ESP-NOW), Fig. 4A/B (camino del mensaje y osciloscopio), Tablas 2 y 3, Fig. 7B (detección YOLOv8), Fig. 14B (PID, objetivo de 45°) | CC BY 4.0 (PDF) | https://peerj.com/articles/cs-1826 ; copia: https://pmc.ncbi.nlm.nih.gov/articles/PMC10909231 |
| Mada Sanjaya et al. (2018), JPCS 1090, 012070 | Fig. 3 (captura, HSV, binaria y objeto marcado); otra figura con coordenadas por color; tabla de calibración y red de 20 neuronas (números de figura sin verificar) | CC BY 3.0 | https://iopscience.iop.org/article/10.1088/1742-6596/1090/1/012070 |
| Rangarajan y Bianchini (2026), AJSR 4(6), 74-88 | Fig. 1 (montaje con cámara cenital, ArUco y contenedores), Fig. 3 (pose del ArUco) | CC BY 4.0 (versión publicada; arXiv es el manuscrito aceptado) | https://arxiv.org/pdf/2608.15968 |
| Shah y Arockia Doss (2026), EPJ Web Conf. 355, 01001 | Fig. 7 (interfaz web con sliders); Fig. 3 (flujo, solo simulación); Fig. 6 es un video `Physical Model.mp4` | CC BY 4.0 | https://www.epj-conferences.org/articles/epjconf/pdf/2026/11/epjconf_staaar2026_01001.pdf |
| Mohammed et al. (2023), ETJ 41(6), 756-770 | Esquema geométrico y pasos HSV (números de figura sin verificar) | CC BY 4.0 | https://etj.uotechnology.edu.iq/article_176897_49464698aa46aa702ac4e4cd8207145d.pdf |
| Dang et al. (2026), FME Transactions 54(1), 93-106 | Fig. 1 (arquitectura), 10 (web MQTT), 16, 20 (montaje), 21 y 22 (YOLOv12), 23 (detección) | **«All rights reserved»: no copiar; redibujar** | https://scindeks-clanci.ceon.rs/data/pdf/1451-2092/2026/1451-20922601093T.pdf |
| Pybricks, *Robotic arm with vision* | Foto del brazo SPIKE con celular | Sin licencia clara; mejor solo cita con enlace | https://pybricks.com/project/robot-arm-camera-tracker/ ; imagen: https://pybricks.com/project/spike-prime/arm/camera-arm.jpg |
| LEGO Ideas, *VISION* | Brazo con PC y webcam que sigue una pelota roja en 3D | Sin licencia clara; solo cita con enlace. El sitio bloquea mi acceso (no se pudo abrir) | https://ideas.lego.com/challenges/339f0029-37b3-4dad-9dd2-6bcec3b93349/application/1099c817-11f6-4d42-8224-381674d1c749 (el usuario pasó la variante `/entries/…`) |
| Tzompantzi et al. (2019), IJSR 8(4) | Figs. 9 y 10 (RSSI frente a la distancia) | Sin verificar | https://www.ijsr.net/getabstract.php?paperid=ART20196990 (el PDF no se pudo abrir) |

**Figuras elegidas con el usuario:** Capaldi Fig. 1A recortada (en la imagen del usuario la configuración A del pie está en el panel rotulado «c»; se recorta solo ese panel, sin letra); Mada Sanjaya Fig. 3 en 4.1.5; Rangarajan Fig. 1 en 4.1.6 (la Fig. 3 de Rangarajan es opcional junto a ella); Shah Fig. 7 en 4.1.8 (alternativa: 4.2 junto a la captura propia); Dang solo como redibujo propio en 4.1.9; VISION solo con enlace. De Mada Sanjaya se vio también una segunda figura (rojo, verde, azul con coordenadas), posible apoyo de 4.1.6.

### 11.3 Hallazgos de la sesión que corrigen el informe (sin aplicar)

- **Tzompantzi (2019):** es *IJSR* 8(4), abril de 2019, pp. 775-780, DOI 10.21275/ART20196990. El informe y la ficha 14 dicen `8(8)`.
- **Capaldi (2024):** PeerJ Computer Science 10:e1826, DOI correcto, CC BY 4.0. La Tabla 2 completa: segmentos 2, 3 y 4 = 20,0, 2,01 y 1,56 ms; el resto cuadra con los 187 ms (n = 10, DE 57 ms; segmentos con n = 12; segmentos 1 y 11 calculados, 29,8 ms). El artículo no indica el tamaño del modelo YOLOv8 (116 imágenes, 50 épocas). Rango de inferencia en sus conclusiones: 10,8 a 64,4 ms. **Advertencia propia del artículo:** el Wi-Fi tiene demasiado retraso para control en tiempo real cuando la PC maneja el robot; la propuesta del informe usa Wi-Fi (HTTP) hasta el ESP32, así que conviene reconocerlo en 4.1.8 o en las limitaciones. Los valores de Kp, Ki y Kd de la ficha 7 no están en el texto: leerlos en la leyenda de la Fig. 14B.
- **Dang et al. (2026):** los nueve autores y su orden coinciden con la referencia; número 1 confirmado (VOL. 54, No 1). La portada trae «Dang Phuoc Thinh» primero, pero el encabezado del PDF dice «D.P. Thinh et al.» y el resumen en serbio usa «Тин»: **decidir si se cita «Dang» o «Thinh»**. La visión corre en un portátil con webcam integrada o cámara USB externa; la interfaz de escritorio va por USB y la web por MQTT (resumen y 3.3; la sección 2 dice Blynk). Dato nuevo: reconocimiento de gestos con latencia típica menor a 200 ms. El modelo de la cámara no se indica.
- **Shah y Arockia Doss (2026):** autores Ronit Shah y Arockia Selvakumar Arockia Doss, publicado el 3 de marzo de 2026, CC BY 4.0. Confirmados: punto de acceso «RobotArm», sliders, WebSockets, latencia menor a 150 ms sin método, parada de emergencia en el navegador y ROS/MoveIt solo en simulación. Dato nuevo para 4.1.7 o la Tabla 3: YOLOv8-OBB con 9086 imágenes anotadas, precisión 94,6 %, recall 92,1 % y mAP@0,5 de 95,3 %. Nota: los objetivos del artículo hablan de asistencia a pacientes y entornos hospitalarios aunque el título dice «domestic».
- **Rangarajan y Bianchini (2026):** *American Journal of Student Research* 4(6), 74-88. Es una revista de estudiantes (primer autor de un colegio secundario). YOLO11n-OBB con 540 imágenes: precisión 0,968, recall 0,985, mAP50 0,981; inferencia de 46,4 ms por cuadro en una CPU Xeon de 2 núcleos sin GPU; 176 de 196 pruebas (89,8 %). Los autores advierten que la división de datos fue por imagen y no por utensilio, así que no se mide cómo detecta utensilios nuevos.
- **Mohammed et al. (2023):** ETJ 41(6), 756-770, CC BY 4.0, 354 imágenes, 5 a 7000 lux, 93,83 %. La revista imprime el título corto *Smart Robot Vision for a Pick and Place Robotic System*; la referencia del informe agrega «under different illumination conditions»: revisar la primera página del PDF.
- **Pybricks, *Robotic arm with vision*:** autor Laurens Valk, publicado el 23 de marzo de 2026 (resuelve el `[verificar]` de la referencia).

### 11.4 Imágenes provisionales en `informe.md` (estado al revisar)

Embeds de Obsidian (`![[…]]`); no pude ver su contenido, se asumió que son las correspondientes.

| Sección | Imagen | Pie |
| ------- | ------ | --- |
| 1.1, tras «Plataformas LEGO con cámara» | `Pasted image 20261122233113.png` | No tiene |
| 1.1 | Línea suelta con la URL de `camera-arm.jpg` (no es una imagen embebida) | No aplica: borrarla o descargar la foto y embeberla |
| 1.1 | `informe-23-11-2026_00-10-13.png` | No tiene |
| 4.1.5 | `informe-23-11-2026_00-00-28.png` (Mada Sanjaya, Fig. 3) | Sí, sin número ni formato APA |
| 4.1.6 | `informe-23-11-2026_00-06-38.png` (Rangarajan, Fig. 1) | Sí, sin número ni formato APA |
| 4.1.6 | `informe-23-11-2026_00-07-42.png` (entre los dos párrafos) | No tiene |
| 4.1.8 | `informe-23-11-2026_00-03-52.png` (Shah, Fig. 7) | Sí, sin número ni formato APA |
| 4.1.9 | `informe-23-11-2026_00-12-18.png` e `informe-22-11-2026_23-53-06.png`, seguidas | No tienen |

**Problemas detectados:** cinco imágenes sin pie; los pies existentes son texto plano (el número debería ir en negrita y el título en cursiva, arriba de la figura, como las tablas) y dicen «Figura N»; ninguna figura nueva se cita en el texto (solo «Figura 1» en 4.2 y «Figura 2» en 4.3); la imagen sin pie de 4.1.6 debería ir después del segundo párrafo si es la tabla de calibración de Mada Sanjaya (o quedarse junto a la otra si es la Fig. 3 de Rangarajan); las dos de 4.1.9 conviene unirlas en una sola figura con paneles (a) y (b); la nota de Dang debe decir «redibujo propio». Las Figuras 1 y 2 de 4.2 y 4.3 siguen en ASCII. No aparecen aún las fichas 2, 3, 4, 16b, 18, 19 ni la 13 (Capaldi, Fig. 4 y Tabla 2).

**Numeración sugerida cuando estén todas (por orden de aparición):** 1.1 (1 y 2), 3.2 (3), 4.1.1 (4), 4.1.5 (5), 4.1.6 (6 y 7), 4.1.8 (8 y 9), 4.1.9 (10), 4.2 (11 y 12), 4.3 (13 y 14), 4.4 (15). Hay que cambiar las citas del texto «Figura 1» y «Figura 2» por sus números nuevos. Si el informe se exporta con otra herramienta, convertir los embeds a `![](ruta)`; en Obsidian se puede fijar el tamaño con `![[archivo.png|500]]`.

**Cierre de la sesión:** el usuario no hará ninguno de los cambios mencionados por ahora; todo quedó anotado en `bitacora_22.md`. (Actualizado en la sesión 5: ver sección 12; el siguiente respaldo es `informe 13.md`.)

---

## 12. Registro de la sesión 5 (2-dic-2026; inicio 19:43; skill 2 plan; worker `alx_gml`; tokens a las 00:43)

**Alcance.** Se leyó `_start.md`, se hizo la verificación MCP y se activó la skill 2 (plan); se leyeron `contexto22.md`, `bitacora_22.md` y `resumen_22.md`, se aplicó un lote de edición con datos ya verificados y se resolvieron dos decisiones consultando al cuaderno (Dang y Pybricks). Todo con `edit_file` por lotes, tras respaldo del usuario. Al cierre se actualizaron los tres archivos de trabajo.

**Lote 5 (bk `informe 10.md`).**
- Referencias: Tzompantzi (*IJSR* 8(4), pp. 775-780, DOI 10.21275/ART20196990; antes decía 8(8)); Rangarajan y Bianchini (4(6), 74-88); Capaldi y Shah sin `[verificar]`; Dang 54(1).
- 4.1.7: el tamaño del modelo YOLOv8 de Capaldi queda como «el artículo no indica».
- 4.1.8 y 4.3: Capaldi advierte que el Wi-Fi tiene demasiado retraso para control en tiempo real cuando una PC maneja el robot; la propuesta usa Wi-Fi (HTTP) hasta el ESP32, por lo que se reconoce y el retraso debe medirse. En 4.3 es una viñeta nueva de restricciones.
- Tablas 1 y 4 y 4.1.9: Dang con cámara integrada de la laptop o USB externa (modelo no indicado), interfaz local por USB y MQTT por Wi-Fi en la web.

**Decisión 1: Dang se cita como «Dang».** Respuesta del cuaderno: la portada trae los nueve nombres en el orden ya registrado; la correspondencia es de Vo Duy Cong (HCMUT, congvd@hcmut.edu.vn); no hay «Cite as»; no se halló el encabezado «D.P. Thinh et al.»; el resumen en serbio (p. 106) abrevia «Д.Ф. Тин» y la lista de referencias cita trabajos propios como «Phuong, L.H., Cong, V.D.». Razones para mantener «Dang»: la portada, la convención vietnamita (apellido primero) y que el PDF no marca otro apellido. En contra: la revista y los autores usan el último nombre como apellido. Si el docente lo pide, cambiar a «Thinh, D. P.» y «Thinh et al.».

**Decisión 2: Pybricks (bk `informe 11.md`).** La página agregada al cuaderno como fuente web (https://pybricks.com/project/robot-arm-camera-tracker/) muestra a Laurens Valk como autor (encabezado, sin «por»), «Updated: March 23, 2026», «© 2026 Pybricks», apartado Projects y el título exacto «Robotic arm with vision»; el feed del sitio da la misma fecha como publicada. Se cita **Valk (2026)**. Referencia: Valk, L. (2026, 23 de marzo). *Robotic arm with vision*. Pybricks. Las demás se reordenaron por título: a = BLE broadcast/observe, b = Mediciones con sniffer, c = Motor, d = Use your phone. Se actualizaron las citas en 1.1 (dos), Tabla 1, 3.2, 4.1.2 (cuatro), 4.1.8, 4.3 (dos) y la conclusión 1, que quedó en orden alfabético (Johnson, 2026; LEGO Ideas, s. f.; Valk, 2026). La página no dice nada de motores simultáneos ni de alimentación: el `[pendiente]` de 4.3 sigue abierto hasta ver el video (C-7).

**Estado al cierre.** `informe.md` incluye los lotes 1 a 5 y Pybricks reordenado. Las imágenes siguen provisionales (bitácora, sección G). Marcadores que aún quedan en el informe: `[verificar]` en Johnson (GATT o difusión), Intisar (Tabla 5), Markvicka (1.1 y 3.1), Cho y Vieira (4.1.8 y referencias), Oliveira, Wu, Monroy Moya (año), Ntambara, Zuiev, Kumar (páginas), el cubo y la base (3.2) y los README de los cuatro proyectos abiertos; `[pendiente]` en autores, institución, costo, fechas, vídeo de Pybricks (4.3), Fernández Panadero, Gunardi, Medel, JRC y Tampere; `[cita pendiente]` en PID (4.1.4), definiciones de IA (4.1.7), tabla de píxeles a ángulos (4.1.6) y documentación de Espressif (4.1.8). El bloque «Estado del borrador» del inicio ya se quitó en el lote 6 parcial.

**Lote 6 parcial (bk `informe 12.md`).** Se quitó el material interno del informe: el bloque «Estado del borrador» y el de «Citas y referencias» (que aún mencionaban `informe 1.md` a `informe 9.md`), la nota «Verificar contra los trabajos completos» de las Tablas 1 y 5, la línea meta de la sección 3 y la fila «Ambiental» de 3.3 (el esquema del docente lista el impacto ambiental como uno más; omitirlo es una decisión a confirmar con él). En 1.1 se eliminó la frase repetida de *smart sensors* y la mención que queda lleva su cita (Pybricks, s. f.-d). No se tocó: compactar 1.1, «Autor pendiente» de Tampere y JRC (esperar a Perplexity B-5), acrónimos, 4.1.3 y 2.3; ni las notas internas de la sección 6, de la guía APA y del anexo de acrónimos.

**Qué sigue (en este orden).**
1. **Verificación con el cuaderno** (prompts en `contexto22.md`, sección 7): V1 Suhaeb (85-92 o 85-110 ms), V2 Monroy Moya (año, revista, DOI), V3 y V4 (las dos tesis), V5 y V6 (Intisar y Markvicka), V7 a V10 (metadatos). El usuario pega cada respuesta y se decide y aplica por partes, con `informe 13.md`.
2. **Resto del lote 6:** compactar 1.1; «Autor pendiente» de Tampere y JRC (tras Perplexity B-5); acrónimos que sobran (ASEE y JRC solo aparecen en referencias); aclarar 4.1.3 (brazo sin hombro) y 2.3 (PDF frente a proyectos web).
3. **Perplexity** (A3 PID, A4 IA, A5 aforo, A6 aprendizaje activo, metadatos B).
4. **Tareas del usuario** (C-2 a C-9): institución, carrera, asignatura, docente y fecha; costo real; qué significa «sustentar»; ver el video de Pybricks; README de los cuatro proyectos; opcional la prueba mínima HSV o medir el retraso.
5. **Lote 7, imágenes** (pies APA, citas en el texto, unir las de 4.1.9, figuras propias, renumerar) y **lote 8, cierre** (E-16 con datos nuevos de Rangarajan y Shah, 4.4, revisión de coherencia).

---

## 13. Registro de la sesión 6 (2-dic-2026; inicio 20:14; skill 2 plan; worker `alx_hot`; tokens a las 01:14)

**Alcance.** Se leyó `_start.md`, se hizo la verificación MCP, se activó la skill 2 (plan) y se leyó `resumen_22.md`, `contexto22.md` y `bitacora_22.md`. El usuario corrió en NotebookLM los prompts V1 a V6 (de a uno) y se aplicó el resultado a `informe.md` con `edit_file`, con la copia de respaldo `informe 13.md` (estado previo al lote). Solo se editaron datos ya verificados contra el PDF; no se tocaron imágenes ni formato.

**Lote 6 de verificación (bk `informe 13.md`).**
- **V1, Suhaeb y Risal (2024)** (`(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf`): 85 a 92 ms son los botones de incremento y decremento (pruebas 1 a 6 de la Tabla 1); el rango general del texto es 85 a 110 ms (110 ms es solo *Reset All*; monitoreo 65 ms). Los 50 a 70 ms con 1 a 10 usuarios salen de la Fig. 6 (lectura de un gráfico, sin usar en el informe). Aplicado en 1.1, Tabla 1 y 4.1.8. Revista: *JESSI* vol. 5, n.º 3, pp. 249-254, 2024 (ya en la referencia; el cuaderno no la confirmó con pasaje).
- **V2, Monroy Moya et al.** (`118562-118562.pdf`): año **2026** (*Ingeniería e Investigación* 46(2), artículo e118562, edición de agosto; recibido el 29-ene-2025, aceptado el 6-abr-2026; DOI 10.15446/ing.investig.118562). Se unificó **(Monroy Moya et al., 2026)** en las 13 citas que decían 2024 y en la referencia (sin `[verificar]`). El título exacto no vino en la respuesta: sigue el de la referencia.
- **V3, tesis ESPE** (`T-ESPEL-MEC-0165.pdf` = tesis; `ESPEL-MEC-0165-P.pdf` = diapositivas): misma tesis, 2019, ESPE Latacunga, uArm Swift Pro; «número limitado de módulos» en p. 2 (sección 1.1); 97,28 % = identificación (pp. 146 y 165); 84,28 % = ensamblado (p. 153, Tabla 40); 2075 USD (p. 159, Tabla 45). **Los «38 a 50 ms» no están en ninguna de las dos fuentes**: se quitaron de 4.1.7.
- **V4, tesis UPS** (`UPS-GT003848.pdf`): Llerena Buenaño y Salazar Villamar, UPS Guayaquil, 2022; el aforo limitado por la pandemia y las prácticas en línea con dos KUKA KR AGILUS están en la **p. 3** (sección III). Se corrigió «p. 4» por «p. 3» en 3.2; deja de ser atribución por inferencia.
- **V5, Intisar et al. (2021)** (`TSP_IASC_15482.pdf`): referencia confirmada (*IASC* 27(2), 533-550, DOI 10.32604/iasc.2021.015482); el brazo ejecuta los movimientos aunque el objeto se caiga y no hay retroalimentación (p. 548); costo Tk. 6250, «menos de 80 dólares» (p. 535); la pinza no tiene sensores de fuerza ni de agarre. Aplicado: sin `[verificar]` en la Tabla 5 y «menos de 80 USD» en 3.3.
- **V6, Markvicka et al. (2023)** (`Markvicka_et_al-2023-asee.pdf`): 36 participantes (pp. 10 y 16); ANOVA de medidas repetidas sin efecto significativo del tipo de tarea (Wilks' Λ = 0,897, p > 0,05; p. 16); encuesta con n = 35 y 78 % (p. 11); 30 000 USD de robots industriales (p. 6); más de 1000 USD de kits comerciales (pp. 4 y 7). Es **artículo de congreso** (*2023 ASEE Annual Conference & Exposition*, Paper ID #37271), sin volumen, páginas ni DOI en el PDF. Aplicado en 1.1 (encuesta de fin de semestre, 35 respuestas, 78 %) y 3.1 (sin `[verificar]`).
- **2.4:** se agregó que ya se verificaron contra el PDF Suhaeb y Risal (2024), Monroy Moya et al. (2026) y las dos tesis ecuatorianas.

**Estado al cierre.** `informe.md` incluye los lotes 1 a 6 (verificación V1 a V6). Respaldos `informe 1.md` a `informe 13.md`; **siguiente respaldo: `informe 14.md`**. Las imágenes siguen provisionales (bitácora, sección G).

**Qué sigue (en este orden).**
1. **Prompts V7 a V10** (metadatos): archivos sin autor ni año (`2010S03C01.pdf`, `2402.17243v1.pdf`, `30-100-1-SP.pdf`, `978-3-642-32527-4_17.pdf`, `P-00W-KW7.pdf`), Ntambara, Zuiev, Kumar, Wu, Medel, Gunardi, Fernández Panadero y Narmadha. Los prompts están en `contexto22.md`, sección 7.
2. **Pequeños cabos de V1 a V6:** abrir la primera página del PDF de Suhaeb (revista); confirmar el título exacto de Monroy Moya; buscar de dónde salió el «38 a 50 ms» (quizá Kumar, 38 ms de ida y vuelta) si se quiere conservar; consulta corta a Markvicka por «menos de 200 USD» del kit propio y «servos de bajo costo limitan la carga» (1.1, Tabla 1 y Tabla 5); enlace de ASEE (peer.asee.org); el `[verificar]` suelto de 3.1 sobre holgura (Ntambara) y fricción (Intisar, Eiammanussakul).
3. **Resto del lote 6 de limpieza** (compactar 1.1, Tampere y JRC, acrónimos, 4.1.3 y 2.3), **Perplexity** (B-1 a B-5), **tareas del usuario** (C-2 a C-9), **lote 7 (imágenes)** y **lote 8 (cierre)**.

---

## 14. Registro de la sesión 7 (6-dic-2026; inicio 17:52; skill 2 plan; worker `alx_hot`; tokens a las 22:52)

**Alcance.** Se leyó `_start.md`, se hizo la verificación MCP, se activó la skill 2 (plan) y se leyeron `resumen_22.md`, `contexto22.md`, `bitacora_22.md` y las respuestas de NotebookLM del 2-dic (`respuestas para el informe 2 diciembre.md`: V7 a V10 y dos consultas extra). Se aplicaron dos lotes a `informe.md` con `edit_file` (6b: 16 ediciones, bk `informe 14.md`; 6c: 9 ediciones, bk `informe 15.md`) y se actualizaron los tres archivos de trabajo. No se tocaron imágenes ni formato de tablas.

**Resultados de V7 a V10 (NotebookLM, solo primera página de cada PDF).**
- **V7:** `30-100-1-SP.pdf` = Gunardi y Jumadri, título «Design color sorting with conveyor and robot arm using LEGO Mindstorm NXT» (en el PDF dice «MINDSTROOM»), © 2020 IJATEC-IRIS. `P-00W-KW7.pdf` = Oliveira, Tinoco, Magalhães, Santos y Silva, **2022** (© 2022 IEEE, ISBN 978-1-6654-8217-2), «End-Effectors for Harvesting Manipulators - State Of The Art Review», sin DOI (el informe decía 2021). `2402.17243v1.pdf`: *Proceedings of EDULEARN23* (3 a 5 de julio de 2023), sin autores ni título; no está claro qué trabajo del informe es. `2010S03C01.pdf`: sin autores en V7 (V9 los dio) ni año ni revista. `978-3-642-32527-4_17.pdf`: sin ningún dato.
- **V8 (Ntambara):** autores en el orden de la portada: Boniface Ntambara, Jean de Dieu Furaha, Gilbert Masengo, Jean Baptiste Niyigaba. Revista, volumen, artículo y DOI **no están en el PDF** (el nombre del archivo coincide con el DOI que dio Perplexity, 10.1007/s44430-026-00032-6, pero sigue sin confirmar).
- **V9:** Zuiev: Andrii Zuiev, Viktoriia Krylova, Anatolii Hapon, Stanislav Honcharov, 2024 (por el DOI); revista y páginas no están en el PDF. Kumar: Akash Kumar, Akshay Verma, Vikash Pal, Vishal Chaudhary, Ashish Tripathi; *International Journal of Current Engineering and Technology* 16(1), ene-feb de 2026; páginas no están. Wu: Yi (Elisa) Wu, Charlotte de Vries, Melanie Ford, Andres Herrera; informe de proyecto de Penn State Erie con subvención IEEE CSS 2014; **sin año de publicación**. Medel: Kim Gabriel G. Medel, Alexis J. Sevilla, Mariel P. Perez; páginas **78 a 88**; sin año ni revista. Gunardi: 2020, IJATEC-IRIS. Fernández Panadero: Carmen Fernández Panadero, Julio Villena Román, Carlos Delgado Kloos; sin año ni revista (Universidad Carlos III de Madrid).
- **V10 (Narmadha et al., 2022):** capítulo 15, «Composition of Robotic Arm Control and Color Identification Using Machine Learning Algorithm», **pp. 191 a 199** (el contexto decía 191 a 212), DOI 10.1007/978-981-16-8225-4_15; libro *Computer Vision and Robotics: Proceedings of CVR 2021*, editores Bansal, Engelbrecht y Shukla.
- **Extra 1 (Markvicka):** el kit cuesta menos de 200 USD, con total de 172 USD en la Tabla 1 del artículo (pp. 3 a 5). Que los servos de bajo costo limiten la carga útil **no está en las fuentes**.
- **Extra 2 («38 a 50 ms»):** sí están en la tesis de Aucapiña e Iza (2019), `T-ESPEL-MEC-0165.pdf`, p. 164, Cap. VI (Conclusiones): tiempo de inferencia (identificación de imágenes) del modelo MobileNet_0.5_224 con imágenes de 224×224 píxeles. No es latencia de comunicación y Kumar no era el origen. Esto contradice la respuesta de V3 (el cuaderno había dicho que no estaban); se toma el pasaje textual y se pide confirmar la página en el PDF.

**Lote 6b de metadatos (bk `informe 14.md`; 16 ediciones con `edit_file`).**
- 1.1: se quitó «carga o» y la cita de Markvicka de la limitación de los servos (queda «la alimentación de los servos es limitada», Llerena y Salazar, 2022); Wu et al. pasó a (s. f.).
- 4.1.7 y Tabla 3: se repuso el tiempo de inferencia de 38 a 50 ms de Aucapiña e Iza (MobileNet_0.5_224, 224×224 píxeles, p. 164).
- Tabla 5: la fila «Costo» ya no dice que los servos limiten la carga útil; ahora cita los 30 000 USD de un brazo industrial y los 1000 USD de los kits comerciales (Markvicka et al., 2023). Conclusión 3: «la iluminación, la calibración y la alimentación de los servos».
- Oliveira: 2021 pasó a **2022** en las dos citas (Tabla 5 y recomendación 6) y en la referencia, con los cinco autores, el título y el ISBN (congreso, páginas y DOI pendientes).
- Referencias: Narmadha (pp. 191-199 y DOI), Ntambara (iniciales B., J. D., G., J. B.), Medel (pp. 78-88), Gunardi (*IJATEC-IRIS*, «LEGO»), Wu (s. f.) y Fernández Panadero con `[verificar año]`.
- 2.4: se agregó lo verificado contra los PDF.

**Lote 6c (bk `informe 15.md`; N1, N2 y N12 del cuaderno; 9 ediciones).** Respuestas en `resp6dic.md` y `Untitled 10.md`.
- **N1:** los 38 a 50 ms están en `T-ESPEL-MEC-0165.pdf`, Cap. VI (6.1, Conclusiones), **p. 164 impresa = p. 187 del archivo PDF** (pasaje textual, MobileNet_0.5_224, 224×224 píxeles). Confirmado; el informe ya decía p. 164.
- **N2:** Dang et al. (2026): no declaran limitaciones propias; trabajo futuro: cinemática inversa para planificar trayectorias, sensores de profundidad, planificación de agarre con aprendizaje, voz y evaluaciones en aulas. Capaldi (2024): 187 ms de ida y vuelta (4 o 5 identificaciones por segundo), YOLOv8 omite objetos parcialmente tapados y duplica cajas, 40 m o menos para lazo cerrado; futuro: optimizar el protocolo y más imágenes de entrenamiento. Shah y Arockia Doss (2026): enfoque **doméstico** (pasaje del Abstract); calentamiento de los MG996R con carga sostenida (sección 5.2.4); futuro: cobots, base móvil con SLAM para hospitales y actuadores con retroalimentación de posición y fuerza (sección 5.3.1).
- **N12:** el sistema actual de Dang **sí usa cinemática inversa** (caja delimitadora de YOLOv12, posición 2D, «transformación calibrada», ángulos θ₀ a θ₃; sección 4.2, p. 5); lo que queda como trabajo futuro es la planificación automática de trayectorias.
- **Cambios:** Tabla 5: Precisión (Capaldi como limitación; Dang y Capaldi como trabajo futuro), Velocidad (187 ms y optimizar el protocolo), fila nueva «Actuadores» (Shah) y Uso educativo (aulas de Dang); recomendación 4 con Shah; 1.1: Dang con transformación calibrada y cinemática inversa, y Shah con enfoque doméstico. Cierran J-2, A-14 y E-17; E-5 queda parcial (falta 3.3 con Capaldi).

**Lote 6d (sesión 7, 18:34; bk `informe 16.md`; N3 a N11 de `Untitled 10.md`; 6 ediciones).** Mohammed: título de la referencia sin «under different illumination conditions»; Lim quitado de la confusión rojo/café (3.2 y 4.1.5); 3.1 reescrito con Ntambara (holgura no medida por separado) y Eiammanussakul (fricción minimizada, error por gravedad), sin Intisar y sin `[verificar]`; 4.1.3 aclara que la fórmula de Mohammed (Ec. 10, 5 GDL, a₂ = 105 y a₃ = 100 mm) es solo ilustrativa para este brazo sin hombro; 4.1.8 con las dos pruebas por distancia de Tzompantzi. Quedan sin cambiar por decisión del usuario: Dang MQTT/Blynk (verificar con Ctrl+F), el fusible de Yilmaz («4.2V» en la leyenda; confirmar) y el conteo de 2.3 (el cuaderno lista 34 fuentes: 32 PDF, 1 web y 1 nota de Gemini). Datos de figuras para el lote 7 en la bitácora (J-6).

**Estado al cierre.** `informe.md` incluye los lotes 1 a 6, 6b, 6c y 6d. Respaldos `informe 1.md` a `informe 16.md`; **siguiente respaldo: `informe 17.md`**. Las imágenes siguen provisionales (bitácora, sección G).

**Qué sigue (en este orden).**
1. **Metadatos que no están en los PDF** (búsqueda web o Perplexity, B-5): revista, volumen y DOI de Ntambara; revista y páginas de Zuiev; páginas de Kumar; revista y año de Medel, Fernández Panadero y Gunardi (nombre completo, volumen y páginas); congreso y DOI de Oliveira; la fuente `978-3-642-32527-4_17.pdf` (sin datos); y qué trabajo del informe es `2402.17243v1.pdf` (EDULEARN23).
2. **Preguntas N3 a N11 al cuaderno** (prompts en `contexto22.md`, sección 7; orden: N10, N5, N3, N4, N8, N11, N6, N7, N9), de a una, con el cierre común. Cierran, en ese orden: el conteo de fuentes de 2.3 (E-10); la fórmula y el brazo sin hombro de 4.1.3 (E-9, A-16); los datos de Lim y Yilmaz; los de Mohammed, Monroy Moya y la referencia de Anusha; el `[verificar]` suelto de 3.1 (E-18); las portadas de Suhaeb y Monroy Moya (A-21); las figuras de Mada Sanjaya (A-17); Tzompantzi (A-15); y la discrepancia MQTT/Blynk de Dang.
3. **Resto del lote 6 de limpieza** (compactar 1.1, Tampere y JRC, acrónimos, 4.1.3 y 2.3), **Perplexity** (B-1 a B-4), **tareas del usuario** (C-2 a C-9), **lote 7 (imágenes)** y **lote 8 (cierre)**.

---

## 15. Registro de la sesión 8 (6-dic-2026; inicio 19:13; skill 2 plan; worker `alx_gml`; tokens a las 00:13)

**Alcance.** Se leyó `_start.md`, se hizo la verificación MCP y se activó la skill 2 (plan). Se leyeron `contexto22.md` y `Untitled 11.md` (respuestas del cuaderno a P-1 a P-4 y a una consulta extra sobre la sección 2 de Dang), y luego `informe.md`, `pendientes.md`, `resumen_22.md` y `bitacora_22.md`. Con el respaldo `informe 17.md` hecho por el usuario (mismo tamaño que `informe.md`, 72 792 bytes, estado previo a este lote), se aplicaron **4 ediciones** (lote 6e). Según `pendientes.md`, F2, F6 y F7 ya se habían aplicado a las 19:08 a 19:11 (bk `informe de paso.md`), antes del respaldo.

**Resultados de P-1 a P-4 (NotebookLM; `Untitled 11.md`).**
- **P-1, Dang:** Blynk **sí aparece**, una sola vez, en la sección 2 (p. 3), como plataforma de la interfaz web; el primer intento del cuaderno dijo «no está» (error; el usuario pasó el párrafo). MQTT: Abstract (p. 1), sección 3.3 y pie de la Fig. 10 (p. 4) y abreviaturas (p. 9). La contradicción interna es real y no se pudo resolver.
- **P-2, Yilmaz:** la leyenda de la Fig. 5 (p. 6) dice «4.2V Glass Fuse»; las secciones 2.2.4 (p. 7) y 2.2.6 (p. 8) solo dicen «fusible de vidrio». El «fusible de 4,2 A» no tiene respaldo.
- **P-3, Suhaeb:** la Fig. 6 (p. 253) es lectura visual de un gráfico (50, 60 y 70 ms con 1, 5 y 10 usuarios); el texto no da esas cifras.
- **P-4, Capaldi:** Fig. 14B con Kp = 0,3 sola, con Ki = 0,003 y con Kd = 2 (objetivo de 45°; lectura de la leyenda); Fig. 4A camino del mensaje y 4B osciloscopio (p. 8); Fig. 1A en la p. 4. El cuaderno dijo que la Tabla 2 no existe en el PDF, lo que contradice la sesión 4: falta abrir el PDF.

**Lote 6e (bk `informe 17.md`; 4 ediciones).**
- **4.1.9:** Dang ofrece MQTT en su interfaz web, pero la sección 2 del artículo la describe como desarrollada con Blynk IoT (inconsistencia del propio artículo, sin resolver). **Tabla 1:** la celda de Dang agrega «(la sección 2 menciona Blynk IoT)».
- **4.1.4:** «fusible de 4,2 A» pasa a «fusible de vidrio contra sobrecorriente» (Yilmaz et al., 2025).
- **4.1.4:** Capaldi (2024) con los valores de la Fig. 14B (Kp = 0,3, Ki = 0,003, Kd = 2, objetivo de 45°, según la leyenda del gráfico).
- **Sin cambios:** Suhaeb (el informe no usa las cifras de la Fig. 6) y la Tabla 4 (sigue con MQTT).

**Estado al cierre.** `informe.md` incluye los lotes 1 a 6, 6b, 6c, 6d, 6e y 6f (el 6f se aplicó después con `informe 18.md`; ver abajo). Respaldos `informe 1.md` a `informe 18.md`; **siguiente respaldo: `informe 19.md`**. Los abiertos que figuraban aquí (F1, F3, F4 y F5) se cerraron en el lote 6f.

**Qué sigue (en este orden).**
1. (Hecho en el lote 6f, abajo) F1, F3, F4 y F5 (prompts en `pendientes.md`, sección 6), de a uno.
2. Abrir el PDF de Capaldi y ubicar la Tabla 2 (P-4).
3. Metadatos que no están en los PDF (P-5 a P-14), citas que faltan (P-15 a P-19), tareas del usuario (P-20 a P-26), limpieza (P-27), datos nuevos de Rangarajan y Shah (P-28), imágenes (P-29) y cierre (P-30).

**Lote 6f (bk `informe 18.md`; 6 ediciones; respuestas en `Untitled 12.md`).**
- **F3, Markvicka:** el artículo no usa cámara ni visión (laptop con Arduino IDE y MATLAB, USB serie al ATmega328; secciones 3.1 y 3.2, pp. 2-4). Se quitó su fila de la Tabla 4; 1.1 estaba bien.
- **F4, Intisar:** el 94,6 % es real pero es solo clasificación por forma (71/75); por color 93,33 % (70/75) y por tamaño 98,6 % (74/75); sin cifra global. Tabla 3 y conclusión 3 ahora dicen forma y color.
- **F1, Kumar:** usa Wi-Fi (IEEE 802.11b/g/n, ESP8266/ESP32); Bluetooth solo aparece como trabajos previos. Los 38, 62 y ~120 ms son de ida y vuelta con RSSI fuerte, moderado y débil, en 30 × 20 m; el instrumento no está en la fuente. 4.1.8 agrega esos datos.
- **F5, Rangarajan y Bianchini:** no mencionan naranja ni café; sí reportan brillo (p. 8), un bolígrafo azul marino clasificado como gris, un marcador rosa asignado al rojo y uno dorado y granate dividido entre rojo y gris (p. 5). 3.2 y 4.1.5 reescritos sin atribuirles la confusión rojo-café.
- Con esto quedan hechos F1 a F7.

---

## 16. Registro de la sesión 9 (6-dic-2026; inicio 22:51; skill 2 plan; tokens a las 03:51)

**Alcance.** Se leyó `_start.md`, se hizo la verificación MCP y se activó la skill 2 (plan). Se leyeron `contexto22.md`, `pendientes.md`, `resumen_22.md` y `bitacora_22.md` y se listó qué correcciones críticas seguían abiertas. Luego se leyó `informe.md` completo y se actualizaron esos cuatro archivos. **No se editó `informe.md` ni se hizo ningún respaldo.**

**Lo confirmado en `informe.md`.** Están aplicados los lotes 1 a 6f. Los siete puntos de Prioridad 1 de la sección 5 están resueltos en el texto (arquitectura única, sniffer con City Hub, brecha suavizada, tarea descrita en 3.2, BLE sin cifras de latencia, conclusiones 1 y 3). También existen 2.5 (método de la revisión) y 4.4 en versión mínima; no hay fila «Ambiental» ni bloques internos en 3.3. Las citas del texto y la lista de referencias coinciden entre sí.

**Hallazgos nuevos (R-1 a R-9, en `pendientes.md`, sección 7).** Línea suelta con una URL en 1.1; año 2010 de Fernández Panadero sin marca en el texto aunque la referencia lo marca `[verificar]`; «inferencia en CPU» de la conclusión 3 sin confirmar para el Apple M2 de Capaldi; frase sobre la revista de Kumar que es un juicio sin respaldo; nota de la sección 6 desactualizada; figuras y tabla de 3.3 sin numerar ni titular; conteo de 2.3 (29 citados) que no cuadra con 30 candidatas; `[verificar la descripción del cubo y de la base]` en 3.2 (tarea del usuario); `[cita pendiente]` de 4.1.6 sin búsqueda asignada.

**Cambios en los archivos de control.** `pendientes.md`: estado y respaldos, P-13 y P-25 limpios, F1 a F5 sin las frases previas a la verificación, P-28 parcial, P-30 con 4.4, sección 7 nueva. `contexto22.md`: encabezado, sección 3, respaldos y sección 6 al día. `bitacora_22.md`: K-4 hecho, K-7 (lote 6f) y sección L. Siguiente respaldo del informe: `informe 19.md`.

**Lote 6g (bk `informe 19.md`; 3 ediciones).** R-2: Fernández Panadero con referencia completa (*IEEE EDUCON 2010 Conference*, pp. 503-512), 1.1 con «98 % de los estudiantes encuestados (98 de 127), p. 508» y Tabla 5 con la atribución separada. R-1 lo quitó el usuario; R-3 no requirió cambio (Capaldi lista el M2 como CPU). El cuaderno dijo que el 98 % no estaba y sí estaba (III.B.4.d, p. 508).

**Qué sigue.** (1) Metadatos por web (P-5 a P-14, sin bk; siguiente respaldo `informe 20.md`). (2) Tareas del usuario (P-20 a P-24 y R-8). (3) Verificación R-7 (conteo de 2.3). (4) Lote 7 (imágenes, R-1 y R-6) y lote 8 (cierre, R-4 y R-5), con bk.

---

## 17. Registro de la sesión 10 (inicio 23:29 del 6-dic-2026; trabajo hasta el 7-dic; skill 2 plan; tokens a las 04:29)

**Alcance.** Se leyó `_start.md`, se hizo la verificación MCP y se activó la skill 2 (plan). Se leyeron `contexto22.md` y `pendientes.md` y se trabajó la **sección 7 de `pendientes.md`** (hallazgos R-1 a R-9 de la lectura completa de `informe.md`). El usuario creó el respaldo `informe 21.md` y autorizó editar `informe.md` con `edit_file`.

**Lote 6i (bk `informe 21.md`; 5 ediciones).**
- **R-4:** en 4.1.8, la frase sobre Kumar «revista de menor nivel y no es un brazo» pasó a «es evidencia complementaria, porque se trata de un vehículo y no de un brazo» (el juicio sobre la revista no tenía respaldo).
- **R-5:** nota de la sección 6 reducida a «Formato APA 7. Solo se listan las fuentes citadas…» más la aclaración de la IFR y la ISO (se quitó lo de NotebookLM y los catálogos); guía APA sin «Preliminar: contrastar con el texto que envió el docente…»; anexo de acrónimos sin «(Actualizar a medida que se redacte el texto final.)».
- **R-9:** en 4.1.6 se quitó el `[cita pendiente: no se identificó una fuente verificable]` y la frase termina con «Por eso esta opción se presenta como una propuesta propia de este trabajo y no como un método respaldado por la literatura revisada». Decisión: dejarlo como límite honesto de la revisión, sin una búsqueda nueva en Perplexity (para un trabajo teórico refuerza la novedad).

**Siguen abiertos (decisión del usuario: no se marcan como resueltos).**
- **R-6, figuras y tablas:** el usuario **planea agregar más imágenes** para que el informe no sea solo texto. Plan: (1) elegir y sumar las imágenes nuevas (fichas núcleo y opcionales de `informe_img.md` y las propias); (2) pie APA para todas (número en negrita, título en cursiva, nota «Adaptado de…» con licencia); (3) numerar por orden de aparición y actualizar las menciones de «Figura 1», «Figura 2» y de las Tablas 2 a 5 (pasarían a 3 a 6 si se numera la tabla de 3.3). Cada imagen nueva corre la numeración, por eso se numera al final. Decisiones pendientes: usar de terceros solo imágenes CC BY y si las Figuras 1 y 2 pasan de bloques de código a diagramas reales.
- **R-8, cubo y base:** faltan tres datos del usuario (color y material de la base; qué es el cubo, con tamaño y material; diámetro de la pelota) para reemplazar el `[verificar la descripción del cubo y de la base]` de 3.2.

**Estado al cierre.** `informe.md` incluye los lotes 1 a 6, 6b a 6i. Respaldos `informe 1.md` a `informe 21.md`; **siguiente respaldo: `informe 22.md`**. Del acrónimo ASEE (solo aparece en una referencia) queda para la limpieza P-27.

**Qué sigue.** (1) Lote 7 con las imágenes nuevas (R-6, P-29), con bk `informe 22.md`. (2) Datos del usuario: R-8, P-20, P-21, P-23 y P-24. (3) Cabos de metadatos (autor de Tampere, revista de Medel, página final de Kumar, decisión sobre Gunardi, enlaces de las tesis). (4) Lote 8 de cierre (4.4, coherencia y P-27).
