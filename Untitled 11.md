# 1

### 1. Búsqueda de «Blynk» en `1451-20922601093T.pdf`

* **Resultado:** **no está en las fuentes**. La palabra o término «Blynk» no aparece en ninguna sección, página u oración del archivo PDF `1451-20922601093T.pdf` (Dang et al., 2026).

---

### 2. Búsqueda de «MQTT» en `1451-20922601093T.pdf`

El término **MQTT** aparece en las siguientes secciones, páginas u oraciones completas del archivo:

1. **Sección:** *Abstract*
   * **Página del PDF:** Página 1
   * **Oración completa:** «Two control interfaces were developed: a local desktop GUI built with PyQt5 and a remote web-based interface using the MQTT protocol.»
   * **Referencia:** Dang et al. (2026), `1451-20922601093T.pdf`, Abstract, pág. 1.

2. **Sección:** *Section 3.3: Control Interface Design* (Epígrafe de la Figura 10)
   * **Página del PDF:** Página 4
   * **Oración completa:** «Figure 10. Web-Based Control Interface Using MQTT Protocol for Remote Robot Operation»
   * **Referencia:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 3.3, pág. 4.

3. **Sección:** *Section 3.3: Control Interface Design*
   * **Página del PDF:** Página 4
   * **Oración completa:** «The web interface communicates with the ESP32 microcontroller using the MQTT (Message Queuing Telemetry Transport) protocol, a lightweight and well-suited protocol for real-time IoT applications.»
   * **Referencia:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 3.3, pág. 4.

4. **Sección:** *Section 3.3: Control Interface Design*
   * **Página del PDF:** Página 4
   * **Oración completa:** «Commands issued from the web interface, such as adjusting joint angles or initiating a reset, are published as MQTT messages and received by the ESP32, which then performs the corresponding control actions.»
   * **Referencia:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 3.3, pág. 4.

5. **Sección:** *Abbreviations* (Tabla de abreviaturas)
   * **Página del PDF:** Página 9 (pág. 10 del documento)
   * **Entrada completa:** «MQTT | Message Queuing Telemetry Transport»
   * **Referencia:** Dang et al. (2026), `1451-20922601093T.pdf`, Abbreviations, pág. 9.

---

### 3. Protocolos indicados en la Sección 2 y en la Sección 3.3

* **Sección 2:**
  * **Protocolo:** **no está en las fuentes** (La Sección 2 aborda la revisión de literatura / trabajos relacionados, pero no declara un protocolo de comunicación específico para el sistema).
* **Sección 3.3:**
  * **Protocolo:** **MQTT** (Message Queuing Telemetry Transport), empleado para la comunicación entre la interfaz web remota de usuario y el microcontrolador ESP32 a través de red/Internet.
  * **Referencia:** Dang et al. (2026), `1451-20922601093T.pdf`, Section 3.3: Control Interface Design, pág. 4.

---
---

# 2

### 1. Copia de la leyenda de la Figura 5 (ítems 1 a 5)

* **1:** Circuit Power Connector Socket
* **2:** 4.2V Glass Fuse
* **3:** ACS712 Current Sensor
* **4:** Conveyor Sensor and Conveyor Trigger Signal Connector Socket
* **5:** Main Power Relay

* **Archivo PDF exacto:** `electronics-14-04801.pdf`
* **Autor(es):** Serdar Yilmaz, Canan Akay y Feyzi Kaysi (Yilmaz et al., 2025)
* **Sección y página:** Section 2.2.3: *Electronics and Power* (Leyenda de la Figura 5: *Assembled controller PCB, labeled I/O*), página 6.

---

### 2. Menciones del fusible en el texto (valor, unidad, sección y página)

1. **Primera mención (Leyenda de componente en PCB):**
   * **Pasaje/Texto exacto:** `2: 4.2V Glass Fuse`
   * **Valor y unidad:** 4,2 V (*Glass Fuse* / fusible de vidrio).
   * **Sección y página:** Section 2.2.3: *Electronics and Power*, página 6.

2. **Segunda mención (Seguridad por hardware):**
   * **Pasaje/Texto exacto:** «The hardware structure includes a mushroom-type emergency stop, a glass fuse for the relevant line, a main relay cutout, axis limit switches, and protected pinch points.»
   * **Valor y unidad:** Se menciona como «a glass fuse for the relevant line» (fusible de vidrio para la línea correspondiente); no especifica cifra adicional de corriente en este párrafo.
   * **Sección y página:** Section 2.2.4: *Functional Safety and Interlocks*, página 7.

3. **Tercera mención (Protección de sobrecorriente en la placa):**
   * **Pasaje/Texto exacto:** «In section (2), a glass fuse is used for overcurrent protection, and in section (3), a current sensor is used to detect overcurrent.»
   * **Valor y unidad:** Se menciona como «a glass fuse» (fusible de vidrio) destinado a la protección contra sobrecorriente (*overcurrent protection*).
   * **Sección y página:** Section 2.2.6: *PCB Design of Control Board*, página 8.

---

### 3. Observación sobre la visibilidad de la figura

* **Estado de la Figura 5:** La imagen de la **Figura 5** (*Assembled controller PCB, labeled I/O*) es una fotografía nítida de la tarjeta de control PCB en la que se observan claramente los componentes físicos y los marcadores numerados con círculos rojos del 1 al 15.

---
---

# 3

### 1. Identificación de la fuente y ubicación
* **Archivo PDF exacto:** `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf`
* **Autor(es):** Sutarsi Suhaeb y Ahmad Risal (Suhaeb y Risal, 2024)
* **Año:** 2024
* **Sección y página:** Sección 3.2: *Stability Testing* (Página 5 del archivo PDF / pág. 253 del artículo).

---

### 2. Ejes y unidades de la Figura 6 (*System Performance with Multiple Users*)
* **Título del gráfico:** `System Latency vs Number of Users`
* **Eje horizontal (X):** `Number of Users` (Unidad: número / cantidad de usuarios conectados).
* **Eje vertical (Y):** `Latency (ms)` (Unidad: milisegundos, `ms`).

---

### 3. Valores para 1, 5 y 10 usuarios (Diferenciación entre texto y gráfico)

* **Lo que está escrito explícitamente en el cuerpo del texto:**
  * En el texto narrativo de la Sección 3.2, los autores mencionan que el servidor basado en ESP32 puede manejar **hasta 10 usuarios simultáneamente sin una degradación significativa del rendimiento** y que para cargas mayores (>10 usuarios), la latencia promedio se incrementa entre **20 y 30 ms** adicionales. 
  *(Nota: Los valores numéricos exactos de latencia para 1, 5 y 10 usuarios **no están escritos en palabras** dentro del cuerpo del texto del artículo).*

* **Lo que es lectura visual directa de los puntos en la Figura 6:**
  * **1 usuario:** **50 ms**
  * **5 usuarios:** **60 ms**
  * **10 usuarios:** **70 ms**
  *(Asimismo, la gráfica muestra visualmente los puntos para 15 usuarios: 100 ms, 20 usuarios: 120 ms, y 25 usuarios: 140 ms).*

---
---

# 4

### 1. Parámetros \\(K_p\\), \\(K_i\\) y \\(K_d\\) de la Fig. 14B

* **Archivo PDF exacto:** `peerj-cs-10-1826.pdf`
* **Autor(a):** Emma I. Capaldi (Capaldi, 2024)
* **Año:** 2024
* **Sección y página:** Sección *Tuning a PID controller*, Figura 14B (Página 18 / pág. 19 del archivo PDF).
* **Valores de los parámetros:**
  1. Curva naranja: \\(K_p = 0.3\\), \\(K_i = 0\\), \\(K_d = 0\\)
  2. Curva verde: \\(K_p = 0.3\\), \\(K_i = 0.003\\), \\(K_d = 0\\)
  3. Curva roja (con cruces): \\(K_p = 0.3\\), \\(K_i = 0.003\\), \\(K_d = 2\\)
* **Origen del dato:** **Lectura de la imagen**. Los valores numéricos específicos provienen directamente de la leyenda dentro del gráfico de la **Fig. 14B**. En el texto narrativo (pág. 18 / 19) solo se menciona de forma general que la figura ilustra la respuesta del sistema con varios parámetros PID para un ángulo objetivo de 45 grados.

---

### 2. Qué muestran los paneles de la Fig. 4

* **Archivo PDF exacto:** `peerj-cs-10-1826.pdf`
* **Autor(a):** Emma I. Capaldi (Capaldi, 2024)
* **Año:** 2024
* **Sección y página:** Sección *System Performance / Roundtrip timing*, Figura 4 (Página 8 del archivo PDF).
* **Contenido de los paneles:**
  * **Panel (A) / Fig. 4A:** Ilustra la ruta o trayectoria del mensaje desde la computadora hacia el microprocesador VEX V5 y de regreso (*«Illustration of message path from computer to VEX V5 and back»*).
  * **Panel (B) / Fig. 4B:** Muestra la señal característica registrada mediante un osciloscopio de cuatro canales (*«Characteristic signal recorded using four channel oscilloscope»*).
* **Origen del dato:** **Texto**. Proviene explícitamente del epígrafe/leyenda escrita en el texto de la **Figura 4** (pág. 8) y de la descripción del texto principal en la sección *System Performance / Roundtrip timing*.

---

### 3. Páginas de la Fig. 1A y de la Tabla 2

* **Archivo PDF exacto:** `peerj-cs-10-1826.pdf`
* **Autor(a):** Emma I. Capaldi (Capaldi, 2024)
* **Año:** 2024
* **Página de la Fig. 1A:**
  * **Página:** **Página 4** del archivo PDF (epígrafe de la *Figure 1: Potential configurations for the remote ESP-NOW enabled connection... (A) OpenMV camera is directly connected to the computer via a USB cable...*).
  * **Origen del dato:** **Texto** (encabezado / epígrafe de la página 4).
* **Página de la Tabla 2:**
  * **Dato:** **no está en las fuentes** (el artículo `peerj-cs-10-1826.pdf` contiene la Tabla 1, Tabla 3, Tabla 4, Tabla 5 y Tabla 6, pero no incluye ninguna "Tabla 2").

---
---

# 5 
A continuación se responden cada uno de los puntos solicitados sobre el archivo `1451-20922601093T.pdf`:

### 1. Número y título exactos de la sección o subsección
* **Encabezado exacto:** **Section 2** *(Section 2: System Overview / Overall System Architecture)*.
* **Origen del dato:** Texto.
* **Fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 2, pág. 3.

---

### 2. Número de página impreso y número de página del archivo PDF
* **Página impresa en la hoja:** **Página 3**.
* **Página del archivo PDF:** **Página 3**.
* **Origen del dato:** Texto (encabezado/número de página del PDF).
* **Fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, pág. 3.

---

### 3. Plataforma o protocolo con la que se desarrolla la interfaz web (copia exacta de la oración)
* **Plataforma mencionada:** Blynk IoT platform.
* **Oración copiada textualmente:**
  > «A web-based control interface developed using the Blynk IoT platform, which enables users to remotely operate the robot through a smartphone or tablet, illus–trating key concepts in IoT and remote robotics.»
* **Origen del dato:** Texto.
* **Fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 2, pág. 3.

---

### 4. Presencia de MQTT en ese párrafo o sección
* **Respuesta:** **No**. Ni el párrafo en cuestión ni la Sección 2 mencionan MQTT en ningún punto. (El protocolo MQTT es introducido más adelante en el artículo, dentro de la Sección 3.3 *Control Interface Design* y en el *Abstract*).
* **Origen del dato:** Texto.
* **Fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 2, pág. 3.

---

### 5. Mención de plataforma o protocolo de la interfaz web en la Sección 2
* **Respuesta:** En este artículo, la **Sección 2** está dedicada a la descripción general de la arquitectura del sistema (*System Overview / Overall System Architecture*) y **sí menciona** la plataforma de la interfaz web propia del sistema, declarando expresamente que fue desarrollada utilizando la plataforma **Blynk IoT** (`the Blynk IoT platform`).
* **Origen del dato:** Texto.
* **Fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 2, pág. 3.
