# N3

### 1. Lim et al. $2021$

* **Archivo PDF exacto:** `Automatic_Control_of_Color_Sorting_and_P.pdf`
* **Autor(es):** Lim Wei Jie, Teoh Poh Sen, Nor Maniha Abdul Ghani y Mohammad Fadhil Abas $Lim et al., 2021$.
* **Año:** 2021.

1. **Número de GDL:**
   * **Dato:** El manipulador robótico posee **6 grados de libertad $6-DOF$**.
   * **Sección y página:** *Abstract* (pág. 435) y *Section 2: 6-DOF Robot Arm Development and Design* (pág. 435).

2. **Uso de Blynk:**
   * **Dato:** Se utiliza la aplicación **Blynk** (*Blynk apps / Blynk interface*) como interfaz gráfica de usuario en tiempo real para controlar manualmente las articulaciones mediante deslizadores (*sliders*) y activar el modo automático de clasificación por color.
   * **Sección y página:** *Abstract* (pág. 435) y *Section 2: 6-DOF Robot Arm Development and Design* (págs. 435–437).

3. **El «hasta 90 % de acierto»:**
   * **Dato:** El sistema alcanza una tasa de reconocimiento/clasificación correcta de color de hasta el **90 %** (*up to 90% of color recognization rate*).
   * **Sección y página:** *Section 4: Conclusion* (pág. 442).

4. **La confusión entre rojo y café:**
   * **Dato:** **no está en las fuentes** (el estudio realiza pruebas únicamente con objetos de color rojo, verde y azul; no menciona el color café ni confusión alguna entre rojo y café).

5. **La vibración de los servos con las librerías:**
   * **Dato:** Cada servomotor sufría una breve vibración/sacudida (*jittering and vibration*) cada 2 segundos causada por un conflicto e interrupción entre la librería `Servo.h` y la librería `SoftwareSerial`.
   * **Sección y página:** *Section 3: Results and Analysis* (pág. 441).

---

### 2. Yilmaz et al. $2025$

* **Archivo PDF exacto:** `electronics-14-04801.pdf`
* **Autor(es):** Serdar Yilmaz, Canan Akay y Feyzi Kaysi (Yilmaz et al., 2025).
* **Año:** 2025.

1. **4 GDL:**
   * **Dato:** El brazo robótico cuenta con **4 grados de libertad $4-DOF$** (rotación de base A1, inclinación de hombro A2, inclinación de codo A3 e inclinación de muñeca A4).
   * **Sección y página:** *Section 2.1: System Architecture* (pág. 3) y *Section 2.2.2: Mechanical Design of ARM* (pág. 5).

2. **Parada de emergencia por hardware:**
   * **Dato:** El botón de parada de emergencia (*E-Stop*) actúa abriendo el relé de potencia principal (*Main Power Relay*), lo que desenergiza físicamente los actuadores de manera directa e independiente del estado o lógica del microcontrolador/firmware.
   * **Sección y página:** *Section 2.1* (pág. 3), *Section 2.2.3: Electronics and Power* (págs. 5–6), *Section 2.2.4: Functional Safety and Interlocks* (pág. 7) y *Section 4: Conclusions* (pág. 16).

3. **Interfaz web guardada en la memoria flash:**
   * **Dato:** El código HTML de la interfaz web está almacenado en la memoria de programa/flash (*PROGMEM*) del ESP32 mediante cadenas en bruto (*raw literals*), lo que evita el consumo de memoria RAM y no requiere un sistema de archivos externo.
   * **Sección y página:** *Section 2.3: System Software* (pág. 9) y *Section 2.3.2: HMI Program* (pág. 10).

4. **Fusible de 4,2 A:**
   * **Dato:** Para la protección de línea contra sobrecorriente se integra un fusible de vidrio en la placa PCB de control, identificado en la leyenda de componentes como *4.2V Glass Fuse* (ítem 2).
   * **Sección y página:** *Section 2.2.3: Electronics and Power* (pág. 6, Figura 5, ítem 2) y *Section 2.2.5* (págs. 7–8).

5. **Sensor ACS712:**
   * **Dato:** Se utiliza el sensor de corriente **ACS712** para medir y monitorear la corriente del bus en tiempo real y detectar situaciones de sobrecorriente.
   * **Sección y página:** *Section 2.2.3: Electronics and Power* (págs. 5–6, Figura 5, ítem 3) y *Section 2.2.5* (pág. 8).

---
---

# N4

### 1. Mohammed et al. $2023$

* **Archivo PDF exacto:** `Smart_Robot_Vision_for_a_Pick_and_Place.pdf`
* **Autor(es):** Momena M. Mohammed, Mohanned M. H. Al-Khafaji y Tahseen F. Abbas (Mohammed et al., 2023).
* **Año:** 2023.
* **Precisión de 93,83 %:** 
  * **Sección y página:** *HIGHLIGHTS* (pág. 1), *Abstract* (pág. 1) y Sección 5: *Results and Discussion* (págs. 6–8).
* **Rango de 5 a 7000 lux:** 
  * **Sección y página:** *HIGHLIGHTS* (pág. 1), *Abstract* (pág. 1), Sección 5.1.1 (págs. 6–7) y Sección 5.3 (pág. 8).
* **Ciclo de 27 s por objeto:** 
  * **Sección y página:** Sección 5: *Results and Discussion* (pág. 8).

---

### 2. Monroy Moya et al. $2024$

* **Archivo PDF exacto:** `118562-118562.pdf`
* **Autor(es):** David Fernando Monroy Moya, Fabián Barrera Prieto y Diego Alfonso Rojas Sarmiento (Monroy Moya et al., 2024).
* **Año:** 2024.
* **Los 3 GDL (3 DOF):** 
  * **Sección y página:** Título, *Abstract* (pág. 1) y Sección *Methodology* (pág. 2).
* **El costo de 155 a 164 USD:** 
  * **Sección y página:** Costo aproximado de \$155 USD en la Sección *Methodology* (pág. 2); costo estimado de 164 USD en la Sección *Results and Discussion* (pág. 6).

---

### 3. Anusha et al. $2018$

* **Archivo PDF exacto:** `CSEIT1846140.pdf`
* **Autor(es):** Anusha G, Ganavi D, Revathi H, Sahana P, Mr. M V Sreenivas Rao y Mr. Basavanna M (Anusha et al., 2018).
* **Año:** 2018.
* **Revista:** *International Journal of Scientific Research in Computer Science, Engineering and Information Technology* $IJSRCSEIT$ 
  * **Sección y página:** Encabezado de la primera página del artículo (pág. 1 / pág. 733).
* **Volumen:** Volume 4 
  * **Sección y página:** Encabezado de la primera página del artículo (pág. 1 / pág. 733).
* **Número:** Issue 6 
  * **Sección y página:** Encabezado de la primera página del artículo (pág. 1 / pág. 733).
* **Páginas:** Págs. 733–739 
  * **Sección y página:** Pie de página / cita del artículo en la primera página (pág. 1 / pág. 733).

---
---

# N5

### 1. Título exacto en la primera página
* **Título exacto:** **Smart Robot Vision for a Pick and Place Robotic System**
* **Archivo PDF exacto:** `Smart_Robot_Vision_for_a_Pick_and_Place.pdf`
* **Autor(es):** Momena M. Mohammed, Mohanned M. H. Al-Khafaji y Tahseen F. Abbas (Mohammed et al., 2023)
* **Año:** 2023
* **Página y sección:** Página 1, Encabezado / Título principal.

---

### 2. Figura del esquema geométrico
* **Número y título:** **Figure 3: The 4-link articulated robot** *(esquema geométrico y cinemático del robot)* *(Nota: la **Figure 2: Coordinate Frame Assignment** ilustra la asignación de sistemas de coordenadas)*.
* **Archivo PDF exacto:** `Smart_Robot_Vision_for_a_Pick_and_Place.pdf`
* **Autor(es):** Mohammed et al., 2023
* **Año:** 2023
* **Página y sección:** Página 3, Sección 3.1.1 (*Inverse kinematic analysis*).

---

### 3. Figura de los pasos HSV
* **Número y título:** **Figure 8: The conversion from BGR to HSV color model** *(muestra la conversión del modelo BGR a HSV y los canales/componentes H, S y V)*.
* **Archivo PDF exacto:** `Smart_Robot_Vision_for_a_Pick_and_Place.pdf`
* **Autor(es):** Mohammed et al., 2023
* **Año:** 2023
* **Página y sección:** Página 5, Sección 4.1.2 (*Color Conversion*).

---

### 4. Variables $a_2$, $a_3$ y $N$ en la fórmula del ángulo del codo $$\theta_3$$
* **Fórmula del ángulo del codo $$\theta_3$$:**  
  
$$
\theta_3 = \pm \cos^{-1}\left(\frac{N^2 - a_2^2 - a_3^2}{2 a_2 a_3}\right) \quad \text{(Ecuación 10)} \text{}
$$

* **Explicación de los parámetros:**
  * **$a_2$:** Longitud física del segundo eslabón (*link 2*, eslabón del hombro), equivalente a $105\text{ mm}$.
  * **$a_3$:** Longitud física del tercer eslabón (*link 3*, eslabón del codo), equivalente a $100\text{ mm}$.
  * **$N$:** Distancia rectilínea (hipotenusa en el plano de movimiento) desde la articulación del hombro hasta la posición objetivo de la articulación de la muñeca $$P_w$$, calculada como $N = \sqrt{(P_{zw} - d_1)^2 + R_w^2}$ (Ecuación 5).
* **Archivo PDF exacto:** `Smart_Robot_Vision_for_a_Pick_and_Place.pdf`
* **Autor(es):** Mohammed et al., 2023
* **Año:** 2023
* **Página y sección:** Páginas 3–4, Sección 3.1 (*Table 1*) y Sección 3.1.1 (*Inverse kinematic analysis*, Ecuaciones 5 y 10).

---

### 5. Número de articulaciones y eslabones considerados
* **Número de articulaciones:** El brazo posee **5 articulaciones / 5 grados de libertad (5 DOF)**:
  1. $\theta_1$: Rotación de la base (eje $Z$).
  2. $\theta_2$: Ángulo en el plano vertical (hombro).
  3. $\theta_3$: Ángulo en el plano vertical (codo).
  4. $\theta_4$: Ángulo de la muñeca (*tool pitch*).
  5. $\theta_5$: Rotación del efector final (*tool roll / gripper*).
* **Eslabones (*links*) considerados:** Considera **5 eslabones** definidos por sus parámetros Denavit-Hartenberg $D-H$:
  * *Link 1:* $a_1 = 0\text{ mm}$, $d_1 = 105\text{ mm}$ (desfase vertical de base).
  * *Link 2:* $a_2 = 105\text{ mm}$ (longitud del eslabón del hombro).
  * *Link 3:* $a_3 = 100\text{ mm}$ (longitud del eslabón del codo).
  * *Link 4:* $a_4 = 0\text{ mm}$ (articulación de la muñeca).
  * *Link 5:* $a_5 = 0\text{ mm}$, $d_5 = 150\text{ mm}$ (desfase hacia la herramienta/efector final).
* **Archivo PDF exacto:** `Smart_Robot_Vision_for_a_Pick_and_Place.pdf`
* **Autor(es):** Mohammed et al., 2023
* **Año:** 2023
* **Página y sección:** Página 1 (*HIGHLIGHTS*) y Página 3, Sección 3.1 (*Pick and Place Robotic System*, Table 1).


---
---

# N6

### 1. Tabla / Figura de la tabla de calibración

* **Tipo, número y título:** En la fuente no aparece como «figura», sino como **Table 1**: **«The database of Inverse Kinematic Model to Control Robot Arm»**.
* **Detalle:** Corresponde a la base de datos de cinemática inversa que contiene la comparación entre los datos calculados de calibración (*Cal*) y los valores predichos por la red neuronal (*ANN*) para las coordenadas y ángulos de los servomotores.
* **Archivo PDF exacto:** `Mada_Sanjaya_2018_J._Phys.__Conf._Ser._1090_012070.pdf`.
* **Autor(es):** W. S. Mada Sanjaya, Dyah Anggraeni, Madinatul Munawwaroh, M. Yusuf S. Nurasyidiek, Darmawan Setia Rahayu, Ahmad Samsudin, Ikhsan Purnama Santika y Endah Kinarya Palupi (W. S. Mada Sanjaya et al.).
* **Año:** 2018.
* **Página y sección:** Página 4, Sección 5 (*Inverse Kinematic Model and Artificial Neural Network*).

---

### 2. Figura de la red neuronal con 20 neuronas

* **Número y título:** **Figure 7**: **«ANN with Hidden Layer illustration»**.
* **Detalle:** Muestra el diagrama de la red neuronal perceptrón multicapa (*MLP*), ilustrando las 2 entradas de coordenadas $(x, y)$, la capa oculta compuesta por **20 neuronas** ($a_1, a_2, a_3, \dots, a_{18}, a_{19}, a_{20}$) y la capa de salida con los 5 ángulos para los servomotores.
* **Archivo PDF exacto:** `Mada_Sanjaya_2018_J._Phys.__Conf._Ser._1090_012070.pdf`.
* **Autor(es):** W. S. Mada Sanjaya et al..
* **Año:** 2018.
* **Página y sección:** Página 4, Sección 5 (*Inverse Kinematic Model and Artificial Neural Network*).

---

### 3. Figura que muestra las coordenadas por color

* **Número y título:** **Figure 4**: **«Interface of Color Detection with Coordinate»**.
* **Detalle:** Muestra la interfaz de detección de objetos por color indicando sus coordenadas de seguimiento cartesianas: $a$ Rojo ($X: 125, Y: 199$), $b$ Verde ($X: 495, Y: 178$) y $c$ Azul ($X: 299, Y: 26$). *(Nota: En la página 5 figura también la **Figure 8**: «Interface of color detection with coordinate data and angle of servo prediction», pero la **Figure 4** es la que detalla las coordenadas específicas para cada objeto de color individual)*.
* **Archivo PDF exacto:** `Mada_Sanjaya_2018_J._Phys.__Conf._Ser._1090_012070.pdf`.
* **Autor(es):** W. S. Mada Sanjaya et al..
* **Año:** 2018.
* **Página y sección:** Página 3, Sección 4 (*Image Processing of Colored Object Detection*).

---

### 4. Confirmación del 1,3 % de error

* **Confirmación:** **Se confirma**. La fuente indica expresamente que las cifras resaltadas en negrita dentro de la Tabla 1 representan un valor de error del **1,3 %** (*«From the Table 1, the bold data is an error value between data of Calibration and ANN result is 1.3%»*).
* **Archivo PDF exacto:** `Mada_Sanjaya_2018_J._Phys.__Conf._Ser._1090_012070.pdf`.
* **Autor(es):** W. S. Mada Sanjaya et al..
* **Año:** 2018.
* **Página y sección:** Página 4, Sección 5 (*Inverse Kinematic Model and Artificial Neural Network*, párrafo sobre la Tabla 1).

---
---

# N7

### 1. Repeticiones de Wireshark por distancia

* **Respuesta:** En el texto no se especifica explícitamente un número total de repeticiones en palabras; sin embargo, en la **Tabla 1** se registran **2 instrucciones/pruebas por cada distancia** (una solicitud HTTP `bajarPinza` y una `subirPinza` para cada distancia probada de 1 m, 10 m, 20 m, 30 m y 40 m).
* **Archivo PDF exacto:** `ART20196990.pdf`.
* **Autor(es):** Ing. José Eduardo Tzompantzi Netzahual, M.D.S. Higinio Nava Bautista y M.C.C. María Janai Sánchez Hernández (Tzompantzi Netzahual et al.).
* **Año:** 2019.
* **Sección y página:** Sección 6: *Testing and Results*, Página 4 (pág. 37–38 del archivo PDF).

---

### 2. Qué muestran las Figuras 9 y 10 y en qué página están

* **Figura 9:**
  * **Título / Epígrafe:** *«Figure 9: Third-party Application showing the stats of the BLE beacons at 1 meter away.»*.
  * **Qué muestra:** Ilustra las estadísticas y estabilidad de las balizas Bluetooth Low Energy $BLE$ emitidas por el módulo ESP32 a **1 metro de distancia** registradas mediante una aplicación de terceros (*BLE Analyser*), mostrando un RSSI promedio de -47.8 dBm en un intervalo de 60 segundos.
  * **Sección y página:** Sección 6: *Testing and Results*, Página 5 (pág. 39–40 del archivo PDF).
* **Figura 10:**
  * **Título / Epígrafe:** *«Figure 10: RSSI Calculation at 40 meters distance by the application of the robotic arm and a third party application.»*.
  * **Qué muestra:** Muestra la intensidad de señal RSSI a **40 metros de distancia**, comparando la medición realizada por la aplicación propia del brazo robótico $-91 dBm$ con la aplicación de terceros *BLE Analyser* (promedio de -88.7 dBm, rango entre -95 dBm y -81 dBm).
  * **Sección y página:** Sección 6: *Testing and Results*, Página 5 (pág. 40–41 del archivo PDF).

---

### 3. Tabla de tiempos de respuesta de Wi-Fi (Copia exacta)

* **Archivo PDF exacto:** `ART20196990.pdf`.
* **Autor(es):** Tzompantzi Netzahual et al..
* **Año:** 2019.
* **Sección y página:** Sección 6: *Testing and Results*, **Table 1: Sending instructions in real time through Wi-Fi**, Página 4 (pág. 38 del archivo PDF).

**Table 1: Sending instructions in real time through Wi-Fi**

| *HTTP Instruction* | *Response time* | *Distance* |
| :--- | :--- | :--- |
| `192.168.4.1/bajarPinza` | 0.049912000 s | 1 m |
| `192.168.4.1/subirPinza` | 0.050899000 s | 1 m |
| `192.168.4.1/bajarPinza` | 0.053902000 s | 10 mts |
| `192.168.4.1/subirPinza` | 0.055742000 s | 10 mts |
| `192.168.4.1/bajarPinza` | 0.054044000 s | 20 mts |
| `192.168.4.1/subirPinza` | 0.051312000 s | 20 mts |
| `192.168.4.1/bajarPinza` | 0.056863000 s | 30 mts |
| `192.168.4.1/subirPinza` | 0.059534000 s | 30 mts |
| `192.168.4.1/bajarPinza` | 0.051645000 s | 40 mts |
| `192.168.4.1/subirPinza` | 0.057363000 s | 40 mts |

---
---

# N8

### 1. Intisar et al. (2021)

* **Archivo PDF exacto:** `TSP_IASC_15482.pdf`
* **Autor(es):** Muhatasim Intisar, Mohammad Monirujjaman Khan, Mohammad Rezaul Islam y Mehedi Masud
* **Año:** 2021
* **¿Menciona fricción, holgura o desgaste de las articulaciones?:** **no está en las fuentes** (el artículo aborda el diseño y control de un brazo robótico mediante GUI e interfaz de visión por computador, pero no hace mención a la fricción, la holgura ni al desgaste de las articulaciones).

---

### 2. Ntambara et al. (2026)

* **Archivo PDF exacto:** `s44430-026-00032-6.pdf`
* **Autor(es):** Boniface Ntambara, Jean de Dieu Furaha, Gilbert Masengo y Jean Baptiste Niyigaba
* **Año:** 2026
* **¿Menciona holgura (*backlash*) y qué mide?:**
  * **Sí la menciona:** En la **Sección 3.11.1: *Gear backlash consideration*** (pág. 15 del PDF) y en la **Tabla 4** (pág. 19 del PDF).
  * **Qué mide / Cómo se evalúa:** Los autores declaran expresamente que la holgura de los engranajes (*gear backlash*) **no se midió por separado** en el punto de contacto e interacción entre engranajes (*«It was not measured separately at the point of gear interaction»*). En su lugar, su efecto se determinó e incluyó dentro de la medición de la **repetibilidad del efector final** (*end-effector repeatability*, \\(2.47 \pm 0.58\text{ mm}\\)) y de la **repetibilidad angular** (*angle repeatability*, \\(0.41 \pm 0.23^\circ\\)).

---

### 3. Eiammanussakul y Sangveraphunsiri (2018)

* **Archivo PDF exacto:** `JHE2018-1927807.pdf`
* **Autor(es):** Trinnachoke Eiammanussakul y Viboon Sangveraphunsiri
* **Año:** 2018
* **Qué dice de la fricción:**
  * **Sección y página:** Sección 5 / 5.1 (*Results / Experimental Results*, pág. 7 del artículo PDF).
  * **Detalle:** Indica que la fricción en el mecanismo del robot se minimizó mediante el diseño mecánico y la fabricación de sus componentes; por ello, se concluye que los errores angulares remanentes tras las pruebas se deben principalmente a una compensación de gravedad imperfecta.
  * **Pasaje copiado textualmente:**
    > «Since friction in the robot mechanism is minimized by the robot design and the manufacturing of the robot parts, it is believed that the remaining angle errors are mainly due to the imperfect gravity compensation.»

---
---

# N9

### 1. Ubicación de MQTT en Dang et al. (2026)

* **Archivo PDF exacto:** `1451-20922601093T.pdf`
* **Autor(es):** Dang Phuoc Thinh, Van Thi Ngoc Han, Nguyen Nghiep Thinh, Nguyen Vu Duc Huy, Tran Quang Thuan, Huynh Nhat Duy, Phi Thanh Dat, Vo Cong Hieu y Vo Duy Cong (Dang et al., 2026).
* **Año:** 2026.
* **Sección y página:** 
  * *Abstract* (pág. 1).
  * **Sección 3.3: Control Interface Design** (pág. 4, texto explicativo y epígrafe de la *Figure 10: Web-Based Control Interface Using MQTT Protocol for Remote Robot Operation*).

---

### 2. Ubicación de Blynk en Dang et al. (2026)

* **Archivo PDF exacto:** `1451-20922601093T.pdf`
* **Autor(es):** Dang Phuoc Thinh et al. (Dang et al., 2026).
* **Año:** 2026.
* **Respuesta:** **no está en las fuentes** (el artículo de Dang et al. emplea una interfaz de escritorio en PyQt5 y una interfaz web mediante el protocolo MQTT; la aplicación Blynk no es mencionada en esta fuente, sino en el estudio de Lim et al., 2021).

---

### 3. Pasaje copiado de gestos con latencia típica menor a 200 ms

* **Archivo PDF exacto:** `1451-20922601093T.pdf`
* **Autor(es):** Dang Phuoc Thinh et al. (Dang et al., 2026).
* **Año:** 2026.
* **Sección y página:** **Sección 5: Results and Discussions** (págs. 5–6).
* **Pasaje copiado textualmente:**
  > «The gesture recognition was performed in real time with minimal latency (typically under 200 ms), and the system maintained high reliability under standard lighting conditions. The experimental results demonstrate that the hand gesture control module can be effectively used for intuitive, non-contact control of the robotic arm.»

---
---

# N10

A continuación se presenta la lista completa de las 34 fuentes cargadas en el cuaderno, con su nombre exacto y tipo:

1. `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf` - **PDF**
2. `05942ac1a528769c3002f715f757989da7e8.pdf` - **PDF**
3. `118562-118562.pdf` - **PDF**
4. `1451-20922601093T.pdf` - **PDF**
5. `1907.12425v1.pdf` - **PDF**
6. `2010S03C01.pdf` - **PDF**
7. `2402.17243v1.pdf` - **PDF**
8. `30-100-1-SP.pdf` - **PDF**
9. `7-MAJOR-COLOR-DETECTION-IN-ROBOT-VISION.pdf` - **PDF**
10. `872519a0fa329f8c0e976db1a5410809e3e4.pdf` - **PDF**
11. `978-3-642-32527-4_17.pdf` - **PDF**
12. `ART20196990.pdf` - **PDF**
13. `Análisis de YOLOv12 en Dang et al. (2026)` - **Chat / Nota guardada (GeminiChat)**
14. `Automatic_Control_of_Color_Sorting_and_P.pdf` - **PDF**
15. `CSEIT1846140.pdf` - **PDF**
16. `Computer Vision and Robotics - Proceedings of CVR 2021 -- Jagdish Chand Bansal Andries P Engelbrecht Praveen Kumar -- ( WeLib.gl ).pdf` - **PDF**
17. `ESPEL-MEC-0165-P.pdf` - **PDF**
18. `Enebuse_et_al_Comparative_Review_Hand_Eye_Calibration.pdf` - **PDF**
19. `Generic_Development_of_Bin_Pick_and_Plac.pdf` - **PDF**
20. `JHE2018-1927807.pdf` - **PDF**
21. `Mada_Sanjaya_2018_J._Phys.__Conf._Ser._1090_012070.pdf` - **PDF**
22. `Markvicka_et_al-2023-asee.pdf` - **PDF**
23. `P-00W-KW7.pdf` - **PDF**
24. `Robotic arm with vision - Pybricks` - **Página web (URL)**
25. `Smart_Robot_Vision_for_a_Pick_and_Place.pdf` - **PDF**
26. `T-ESPEL-MEC-0165.pdf` - **PDF**
27. `TSP_IASC_15482.pdf` - **PDF**
28. `UPS-GT003848.pdf` - **PDF**
29. `Using_Mindstorms_in_a_Control_Systems_Lab_to_Impact_Next_Generation_Engineers_Final_Report.pdf` - **PDF**
30. `ajsr2026_79gxSktt.pdf` - **PDF**
31. `electronics-14-04801.pdf` - **PDF**
32. `epjconf_staaar2026_01001.pdf` - **PDF**
33. `peerj-cs-10-1826.pdf` - **PDF**
34. `s44430-026-00032-6.pdf` - **PDF**

---

### Conteo por tipo de fuente:

* **Archivos PDF:** 32 fuentes
* **Páginas web (URL):** 1 fuente
* **Chat / Notas guardadas (GeminiChat):** 1 fuente
* **Diapositivas:** 0 fuentes

*(Total acumulado: 34 fuentes cargadas)*

---
---

# N11

### 1. Suhaeb y Risal (2024)

* **Archivo PDF exacto:** `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf`
* **Autor(es):** Sutarsi Suhaeb y Ahmad Risal
* **Año:** 2024
* **Revista:** **JESSI** (*Journal of Embedded System Security and Intelligent System*) (Suhaeb y Risal, 2024, `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf`, Página 1, Encabezado).
* **Volumen:** **Volume 5** (Suhaeb y Risal, 2024, `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf`, Página 1, Encabezado).
* **Número:** **No. 3** (Suhaeb y Risal, 2024, `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf`, Página 1, Encabezado).
* **Páginas:** **249–254** (Suhaeb y Risal, 2024, `(249-254)+Implementation+of+ESP32-Based+Web+Host.pdf`, Página 1, Encabezado).

---

### 2. Monroy Moya et al.

* **Archivo PDF exacto:** `118562-118562.pdf`
* **Autor(es):** David Fernando Monroy Moya, Fabián Barrera Prieto y Diego Alfonso Rojas Sarmiento
* **Año:** 2024
* **Título exacto del artículo:**
  * **Título principal (inglés):** **Computer Vision Implementation on Raspberry Pi 4 for a 3 DOF Robotic Arm in Object Classification by Shape and Color** (Monroy Moya et al., 2024, `118562-118562.pdf`, Página 1, Título).
  * **Título secundario (español):** **Implementación de visión por computador en Raspberry Pi 4 para un brazo robótico de 3 GDL en clasificación de objetos por forma y color** (Monroy Moya et al., 2024, `118562-118562.pdf`, Página 1, Título).
