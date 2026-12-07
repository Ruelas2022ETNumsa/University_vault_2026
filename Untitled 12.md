Respecto a la fuente **`Markvicka_et_al-2023-asee.pdf`** (Markvicka et al., 2023), a continuación se responde a cada uno de los puntos solicitados:

1. **Uso de cámara o sistema de visión por computadora:**
**no está en las fuentes** (el artículo no menciona el uso de cámara ni de ningún sistema de visión por computadora para el brazo robótico de bajo costo).

2. **Equipo en el que corre el software de control y método de comunicación:**
   * **Equipo y software:** El software de control corre en una **laptop** (*laptop computer*) con el entorno **Arduino IDE** y **MATLAB**. Asimismo, la interfaz con la computadora permite utilizar lenguajes de programación como **MATLAB**, **Python**, **C++**, **Java**, entre otros.
   * **Comunicación:** Se comunica con el microcontrolador (ATmega328) mediante una conexión serial por cable **USB** (*USB cable* / *USB serial*).
   * **Fuente exactas:** `Markvicka_et_al-2023-asee.pdf`, autor: Markvicka et al. (2023), Sección 3.1 ("Hardware architecture"), Sección 3.2 ("Software architecture") y Figura 2 (páginas 2–4).

3. **Mención de cámara o visión en otros contextos:**
**no está en las fuentes** (el documento no menciona cámara ni visión por computadora en ningún otro contexto, como trabajo futuro ni en kits comparados).

---
---

Respecto al artículo **`TSP_IASC_15482.pdf`** (Intisar et al., 2021), a continuación se presenta la información extraída de la fuente:

### 1. ¿Aparece el valor 94,6 % en ese PDF y a qué se refiere?
* **Sí, aparece.** Aparece tanto en la **Table 4** (columna *Overall* de *Shape selection accuracy*) como en el texto descriptivo posterior a las tablas.
* **A qué se refiere:** Se refiere a la **tasa general de éxito en la clasificación por forma** (*success rate for shape sorting / shape selection accuracy*).
* **Ubicación:** `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales (*Results / Experimentation*), Table 4 y texto posterior a la Table 5.

---

### 2. Porcentajes de acierto reportados y qué miden exactamente
El estudio mide la exactitud de clasificación evaluando tres parámetros independientes (color, forma y tamaño):

* **Clasificación por Forma (*Shape selection accuracy*):**
  * **Porcentaje general:** **94,6 %** de acierto (71 éxitos en 75 ensayos).
  * **Desglose por categoría:** Cuadrado (*Square*) **96 %** (24/25), Rectángulo (*Rectangle*) **92 %** (23/25) y Triángulo (*Triangle*) **96 %** (24/25).
  * *Fuente:* `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales, Table 4.

* **Clasificación por Color (*Color selection accuracy*):**
  * **Porcentaje general:** **93,33 %** de acierto promedio (70 éxitos en 75 ensayos).
  * **Desglose por categoría:** Naranja (*Orange*) **96 %** (24/25), Verde (*Green*) **92 %** (23/25) y Azul (*Blue*) **92 %** (23/25).
  * *Fuente:* `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales, Table 3.

* **Clasificación por Tamaño (*Size selection accuracy*):**
  * **Porcentaje general:** **98,6 %** de acierto promedio (74 éxitos en 75 ensayos).
  * **Desglose por categoría:** Grande (*Large*, 6.25 cm²) **100 %** (25/25), Mediano (*Medium*, 4 cm²) **100 %** (25/25) y Pequeño (*Small*, 1 cm²) **96 %** (24/25).
  * *Fuente:* `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales, Table 5.

* **Ensayos totales:** Se realizaron **25 ensayos por cada categoría** dentro de cada parámetro (3 categorías × 25 = 75 intentos por parámetro), para un total de **225 ensayos de clasificación** en el sistema.
  * *Fuente:* `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales, texto explicativo anterior a Table 3.

---

### 3. Pasajes exactos con las cifras
* **Pasaje exacto de la cifra de forma (94,6 %):**
  > *"The success rate for shape sorting came out to be 94.6%."*
  * *Fuente:* `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales, párrafo posterior a Table 5.

* **Pasaje exacto de la cifra de color (93,33 %):**
  > *"For color sorting, we have a total of 75 attempts, of which 70 are successful, and 5 are considered failures. This gives us an average rate of success of 93.33%."*
  * *Fuente:* `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales, párrafo posterior a Table 5.

---

### 4. Otras cifras de precisión en el mismo PDF
* **Precisión de posicionamiento del brazo (*Arm positioning test*):** El artículo reporta un error medio de posicionamiento de la cinemática inversa de **1,63 cm** (*average mean error*), evaluado en 20 puntos del espacio de trabajo con 3 repeticiones por punto.
  * *Fuente:* `TSP_IASC_15482.pdf` (Intisar et al., 2021), Sección de Resultados / Pruebas Experimentales, Table 6.

* **Acierto global unificado (combinando color, forma y tamaño en una sola prueba simultánea):** **no está en las fuentes** (el trabajo evalúa y reporta los experimentos de clasificación separados por cada parámetro individual).

---
---

### 1. Tecnología Inalámbrica Utilizada

* **Tecnología del sistema propuesto:** El sistema robótico diseñado por Kumar et al. (2026) utiliza la tecnología **Wi-Fi** (estándares IEEE 802.11b/g/n) gestionada por un sistema en chip (SoC) **ESP8266/ESP32**.
* **Nota sobre Bluetooth:** Los módulos Bluetooth (HC-05 y HC-06) solo se mencionan en la revisión de literatura como tecnología de trabajos previos, señalando que mantenían el alcance operativo por debajo de los 10–15 metros en entornos típicos.
* **Pasaje copiado de la fuente donde se declara:**
  > *"This paper presents the conceptual framework, hardware architecture, software design, and performance evaluation of a Wi-Fi-controlled robotic system built around an ESP8266/ESP32 microcontroller. The platform communicates with a user device-smartphone, tablet, or laptop-via TCP/IP over a local wireless network, enabling low-latency directional control and optional live data streaming."*

*(Fuente: Kumar et al., 2026; Archivo PDF: `05942ac1a528769c3002f715f757989da7e8.pdf`, Abstract y Sección 5.1)*.

---

### 2. Medición y Detalle de la Latencia (38, 62 y ~120 ms)

* **Tecnología correspondiente:** Las tres cifras corresponden exclusivamente a **Wi-Fi** (IEEE 802.11b/g/n sobre ESP8266/ESP32).
* **Tipo de latencia:** Se midió la **latencia de ida y vuelta del comando** (*command round-trip latency / mean round-trip latency*).
* **Correspondencia de cada cifra y condiciones:**
  * **38 ms:** Latencia promedio de ida y vuelta en condiciones de **señal Wi-Fi fuerte** (*strong signal*, RSSI > −55 dBm), alcanzando un 99.6% de éxito en la ejecución de comandos.
  * **62 ms:** Latencia promedio de ida y vuelta en condiciones de **señal Wi-Fi moderada** (*moderate signal*, RSSI entre −55 y −70 dBm), con un 97.2% de éxito.
  * **~120 ms:** Latencia promedio de ida y vuelta en condiciones de **señal Wi-Fi débil** (*weak signal*, RSSI < −70 dBm), provocada por retransmisiones ocasionales de paquetes (alcanzando un 96.1% de éxito).
* **Condiciones, distancias e instrumento de medición:**
  * **Condiciones y distancias:** Pruebas estructuradas en interiores (*indoor conditions*) que demostraron un funcionamiento ininterrumpido en un área de **30 m × 20 m** servida por un único punto de acceso Wi-Fi de nivel de consumo.
  * **Instrumento de medición:** **no está en las fuentes** (el artículo describe el método de evaluación y registra los tiempos de ida y vuelta bajo tres niveles de RSSI, pero no especifica el instrumento hardware o software exacto utilizado para cronometrar/medir la latencia).

*(Fuente: Kumar et al., 2026; Archivo PDF: `05942ac1a528769c3002f715f757989da7e8.pdf`, Sección 8: "Results and Discussion" y Table 2)*.

---

### 3. Ficha de Referencia Exacta de la Fuente

* **Nombre exacto del archivo PDF:** `05942ac1a528769c3002f715f757989da7e8.pdf`.
* **Autores:** Akash Kumar, Akshay Verma, Vikash Pal, Vishal Chaudhary, Ashish Tripathi.
* **Año:** 2026.
* **Publicación:** *International Journal of Current Engineering and Technology* (IJCET), Vol. 16, No. 1 (Jan/Feb 2026).
* **Ubicación de cada dato por sección:**
  * Datos de publicación, título y autores: **Encabezado / Pág. 1**.
  * Declaración de Wi-Fi y pasaje textual: **Abstract** y **Sección 5.1 Hardware Architecture**.
  * Mención de módulos Bluetooth (HC-05, HC-06): **Sección 2. Literature Review**.
  * Latencias (38 ms, 62 ms, ~120 ms), latencia de ida y vuelta (*round-trip*), niveles de RSSI y área de prueba (30 m × 20 m): **Sección 8. Results and Discussion** y **Table 2: Summary of Performance Metrics**.
  * Instrumento específico de medición de latencia: **no está en las fuentes**.

🔍 Si te interesa comparar la latencia y rendimiento de este vehículo Wi-Fi con otros brazos robóticos o protocolos de comunicación (como ESP-NOW o S.BUS) presentados en tus fuentes, me indicas y los analizamos juntos.


---
---

### 1. Dificultades de Segmentación, Tonos Cercanos e Iluminación

* **Confusión entre tonos cercanos (rojo con naranja, café u otros):** **no está en las fuentes** (el artículo no menciona los colores naranja ni café, ni reporta confusiones de segmentación entre tonos cercanos como rojo con naranja).
* **Problemas de contraste con el fondo:** **no está en las fuentes** (los experimentos se realizaron sobre un tablero de madera pintado de gris claro liso (*smooth coat of light gray paint*), y no se reportan problemas de contraste con el fondo).
* **Problemas de iluminación o brillo (*glare*):** Sí se mencionan problemas causados por reflejos de luz o brillo (*glare*), los cuales redujeron la consistencia del color y la confianza de detección, haciendo que un bolígrafo dorado/granate se clasificara unas veces como rojo y otras como gris.

#### Pasajes textuales copiados de la fuente:
* **Pasaje 1 (Brillo e iluminación):**
  > *"Glare at times reduced both detection confidence and color consistency."*
  *(Rangarajan y Bianchini, 2026; Archivo PDF: `ajsr2026_79gxSktt.pdf`, Sección: **DISCUSSION**, subsección **Limitations**, pág. 8)*.

* **Pasaje 2 (Efecto del brillo y superficie oscura en la clasificación):**
  > *"the remaining three fell outside the four-bin color gamut and mapped systematically to the nearest bin (pink to red, navy to grayscale), with only the gold-and-maroon pen splitting between red and grayscale under glare. The navy pen’s dark surface reads as barely colorful (low chroma), so the classifier labeled it grayscale before its blue hue was ever checked."*
  *(Rangarajan y Bianchini, 2026; Archivo PDF: `ajsr2026_79gxSktt.pdf`, Sección: **RESULTS**, subsección **Quantitative Analysis**, pág. 5)*.

* **Pasaje 3 (Filtrado de brillo en la clasificación):**
  > *"Color is read from the pixels inside the detected box using a custom rule built on OpenCV’s color conversions. The system fills the oriented box into a mask and slightly shrinks it to exclude border pixels, which avoids errors at the box’s edges. It also drops pixels that are bright but washed out, since those are usually glare."*
  *(Rangarajan y Bianchini, 2026; Archivo PDF: `ajsr2026_79gxSktt.pdf`, Sección: **METHODS AND MATERIALS**, subsección **Estimating Pen Color**, pág. 3)*.

---

### 2. Utensilios / Colores que Fallaban y Método de Resolución

* **Utensilios y colores que fallaron o presentaron particularidades:**
  * **Marcador verde (*Green marker*):** Registró un único error de clasificación/enrutamiento en el que la regla de color lo etiquetó como azul y el brazo lo depositó en el contenedor azul *(Rangarajan y Bianchini, 2026; `ajsr2026_79gxSktt.pdf`, Sección: **RESULTS**, subsección **Quantitative Analysis**, pág. 5)*.
  * **Bolígrafo azul marino (*Navy pen*):** Debido a su superficie oscura y bajo croma (*low chroma*), el clasificador lo etiquetó directamente como gris (*grayscale*) antes de evaluar su tono azul *(Rangarajan y Bianchini, 2026; `ajsr2026_79gxSktt.pdf`, Sección: **RESULTS**, subsección **Quantitative Analysis**, pág. 5)*.
  * **Bolígrafo dorado y granate (*Gold-and-maroon pen*):** Debido al reflejo de luz (*glare*), se clasificó de forma dividida entre rojo y gris *(Rangarajan y Bianchini, 2026; `ajsr2026_79gxSktt.pdf`, Sección: **RESULTS**, subsección **Quantitative Analysis**, pág. 5)*.
  * **Marcador rosa (*Pink marker*):** Al estar fuera de la gama de 4 contenedores (*out-of-gamut*), el sistema lo mapeó de forma sistemática al contenedor rojo *(Rangarajan y Bianchini, 2026; `ajsr2026_79gxSktt.pdf`, Sección: **RESULTS**, subsección **Quantitative Analysis**, pág. 5)*.

* **Cómo lo resolvieron (Métodos utilizados):**
  * **Uso de YOLO en lugar de segmentación por color:** No se utilizó segmentación por color tradicional para ubicar las plumas. La detección espacial y la estimación de orientación angular se realizaron mediante un modelo de detección de objetos **YOLO11n-OBB** (*You Only Look Once, oriented bounding box*) entrenado con 540 imágenes *(Rangarajan y Bianchini, 2026; `ajsr2026_79gxSktt.pdf`, Sección: **INTRODUCTION** y **METHODS AND MATERIALS**, págs. 1–2)*.
  * **Uso de marcador ArUco:** La calibración extrínseca de coordenadas (mapeo del plano de imagen a coordenadas del robot) se resolvió utilizando un marcador de referencia **ArUco** (*ArUco reference pose / tag*) colocado en el área de trabajo *(Rangarajan y Bianchini, 2026; `ajsr2026_79gxSktt.pdf`, Sección: **ABSTRACT** y **METHODS AND MATERIALS**, págs. 1–2)*.
  * **Clasificación de color combinada:** Para clasificar el color sin confundir los bordes o el brillo, el sistema extrae el color **dentro de la caja delimitadora de YOLO**:
    1. Reduce ligeramente la máscara (*shrink mask*) para ignorar píxeles de borde.
    2. Elimina píxeles lavados por brillo (*glare*).
    3. Mide la croma mediana en espacio de color **CIELAB (LAB)**; si es muy baja, se asigna gris (*grayscale*).
    4. Si es de color, utiliza votación de tono en espacio **HSV** y niveles RGB *(Rangarajan y Bianchini, 2026; `ajsr2026_79gxSktt.pdf`, Sección: **METHODS AND MATERIALS**, subsección **Estimating Pen Color**, pág. 3)*.

---

### 3. Identificación Exacta de la Fuente

* **Nombre exacto del archivo PDF:** `ajsr2026_79gxSktt.pdf`.
* **Autores:** Anirudh Rangarajan, Bibit Bianchini.
* **Año:** 2026.
* **Título del artículo:** *Vision-Guided Reorientation and Color Sorting of Writing Utensils Using a Low-Cost 4-DoF Arm*, *American Journal of Student Research* (2026).
* **Secciones y Páginas:**
  * **ABSTRACT:** pág. 1.
  * **INTRODUCTION:** págs. 1–2.
  * **METHODS AND MATERIALS:** subsecciones *Real-Time Pen Detection*, *Estimating Pen Color* (pág. 3).
  * **RESULTS:** subsección *Quantitative Analysis* y *Table 1* (págs. 5–6).
  * **DISCUSSION:** subsección *Limitations* (pág. 8).
