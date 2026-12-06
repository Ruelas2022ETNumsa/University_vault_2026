# N1

**Pasaje copiado textualmente:**

«Con todo esto presente, se recurrió al modelo MovileNet_0.5_224 debido a su alto grado de fiabilidad en comparación de otros con prestaciones similares, el cual con un dimensionamiento de imagen de 224x224 pixeles y un rango de entrenamiento de red de 0.5, da como resultado un tiempo de inferencia (identificación de imágenes) que oscila entre los 38 y 50 milisegundos (en otros modelos el tiempo incrementaba de manera drástica).»

---

**Detalles de ubicación y fuente:**

* **Archivo PDF exacto:** `T-ESPEL-MEC-0165.pdf`
* **Autor(es):** Ney Fernando Aucapiña Garnica y Brayan Iván Iza Guanochanga
* **Año:** 2019
* **Capítulo:** Capítulo VI: Conclusiones y Recomendaciones (Sección 6.1: Conclusiones)
* **Página impresa en la hoja:** 164
* **Página del archivo PDF:** Página 187 (correspondiente a la página impresa 164)

---
---

# N2

### 1. Dang et al. (2026)

* **Archivo PDF exacto:** `1451-20922601093T.pdf`.
* **Autor(es):** Dang Phuoc Thinh, Van Thi Ngoc Han, Nguyen Nghiep Thinh, Nguyen Vu Duc Huy, Tran Quang Thuan, Huynh Nhat Duy, Phi Thanh Dat, Vo Cong Hieu y Vo Duy Cong (Dang et al., 2026).
* **Año:** 2026.
* **Limitaciones reconocidas:** **No está en las fuentes** (el artículo analiza limitaciones generales de otros sistemas robóticos educativos existentes en la Sección 1: Introduction, pág. 2, pero los autores no declaran explícitamente una lista o sección de limitaciones sobre su propio prototipo).
* **Trabajo futuro propuesto:**
  * **Sección:** Sección 6: Conclusions (pág. 9).
  * **Detalles:** Los autores proponen implementar cinemática inversa para la planificación automatizada de trayectorias, añadir sensores de profundidad para percepción 3D, y extender los módulos de Inteligencia Artificial con planificación de agarre basada en aprendizaje o interacción por voz. Asimismo, plantean realizar evaluaciones adicionales en aulas en diferentes grupos de edad y entornos educativos para evaluar cuantitativamente el impacto de la plataforma en los resultados de aprendizaje y la participación.

---

### 2. Capaldi (2024)

* **Archivo PDF exacto:** `peerj-cs-10-1826.pdf`.
* **Autor(a):** Emma I. Capaldi (Capaldi, 2024).
* **Año:** 2024.
* **Limitaciones reconocidas:**
  * **Sección y página:** Sección *System Evaluation / Distance* (pág. 7, Fig. 5) y Sección *Results and Discussion* (págs. 11–12).
  * **Detalles:**
    1. *Rango de comunicación inalámbrica con ESP-NOW:* Para aplicaciones de control donde el computador está dentro del lazo de control, la distancia entre el transmisor y el receptor debe ser de 40 m o menos, dado que a distancias superiores (como 60 m) la pérdida de paquetes excede el 1%.
    2. *Latencia de mensaje:* El tiempo de mensaje de ida y vuelta (*round trip message time*) entre la computadora y el microprocesador VEX V5 requiere 187 ms, lo que limita el sistema a realizar entre 4 y 5 identificaciones secuenciales de objetos por segundo.
    3. *Errores de detección de visión con YOLOv8:* Se identifican fallos como la omisión de objetos (falsos negativos por oclusión parcial) o la asignación de delimitadores dobles (*double bounding boxes*) para un mismo objeto.
* **Trabajo futuro propuesto:**
  * **Sección y página:** Sección *Results and Discussion* (pág. 12).
  * **Detalles:** La autora propone optimizar el protocolo de transmisión para reducir aún más el tiempo de mensaje de ida y vuelta; extender la metodología a grupos de objetos más grandes y difíciles de distinguir mediante el incremento del número de imágenes de entrenamiento; y desarrollar aplicaciones para que los robots puedan buscar objetos particulares, evitarlos o manipularlos según la identificación del objeto.

---

### 3. Shah y Arockia Doss (2026)

* **Archivo PDF exacto:** `epjconf_staaar2026_01001.pdf`.
* **Autor(es):** Ronit Shah y Arockia Selvakumar Arockia Doss (Shah y Arockia Doss, 2026).
* **Año:** 2026.
* **Entorno del robot (doméstico u hospitalario):**
  * **Entorno:** El proyecto está enfocado principalmente en **entornos domésticos** (*domestic environments* / hogares), aunque los autores señalan que las limitaciones actuales ocurren también en entornos hospitalarios/de atención médica y contemplan su extensión a ambos campos.
  * **Pasaje copiado textualmente:**
    > «This project specifically focuses on applications within domestic environments, addressing those limitations by developing a service robot manipulator capable of both autonomous object handling and manual control via a user-friendly interface.» (Shah y Arockia Doss, 2026, `epjconf_staaar2026_01001.pdf`, Abstract, pág. 1).
* **Limitaciones reconocidas:**
  * **Sección y página:** Sección 5.2.4: System Limitations and Improvements (pág. 6).
  * **Detalles:** Se observó calentamiento en los servomotores (MG996R) durante la operación prolongada bajo carga continua, siendo esto más notorio durante tareas que requieren torque sostenido en las articulaciones del hombro y del codo.
* **Trabajo futuro propuesto:**
  * **Sección y página:** Sección 5.3.1: Future Work (págs. 6–7).
  * **Detalles:**
    1. *Cobots:* Avanzar hacia el desarrollo de cobots completos diseñados desde cero para la seguridad en la colaboración e interacción humano-robot en espacios de trabajo compartidos.
    2. *Manipulación móvil totalmente autónoma:* Expandir el sistema añadiendo una plataforma base móvil con funcionalidad SLAM (Localización y Mapeo Simultáneos) para otorgar locomoción autónoma en entornos hospitalarios (para tareas como la entrega autónoma de medicamentos o recogida de objetos).
    3. *Actuadores con retroalimentación para control en lazo cerrado:* Implementar actuadores que proporcionen retroalimentación de posición y fuerza para reemplazar los servomotores tradicionales y permitir control en lazo cerrado.

---
---

# N12

### 1. Cálculo de ángulos con cinemática inversa (sistema actual vs. trabajo futuro)

* **Respuesta:** **El sistema actual SÍ calcula los ángulos de las articulaciones con cinemática inversa**. Se formula la cinemática inversa (*inverse kinematics*) para mapear las coordenadas cartesianas del objetivo \\((x, y, z)\\) a los ángulos de las articulaciones \\((\theta_0, \theta_1, \theta_2, \theta_3)\\) necesarios para alcanzar el objeto o realizar el seguimiento.
* **Aclaración sobre el trabajo futuro:** En las conclusiones se propone como trabajo futuro implementar la cinemática inversa orientada a la *planificación automatizada de trayectorias* (*automated trajectory planning*), pero el cálculo de ángulos articulares por cinemática inversa para posicionamiento directo ya forma parte del sistema actual.
* **Ubicación en la fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 3.4: *Robot arm kinematics* (págs. 3–4); Sección 4.1: *Face tracking and hand gesture control* (pág. 5); Sección 4.2: *Object Detection for Robot Pick-and-Place Applications* (pág. 5).

---

### 2. De la caja delimitadora de YOLOv12 a las órdenes del brazo

* **Explicación del proceso:**
  1. Durante la operación en tiempo real, el modelo YOLOv12 detecta un objeto y extrae las coordenadas de su caja delimitadora (*bounding box*).
  2. Estas coordenadas se procesan para calcular la posición 2D del objeto respecto a la cámara.
  3. La información 2D se mapea al espacio de trabajo del robot mediante una **transformación calibrada** (*calibrated transformation*).
  4. Con esta ubicación espacial, el sistema calcula los ángulos articulares correspondientes mediante la cinemática inversa.
  5. Finalmente, dichos ángulos son enviados al sistema de control del brazo robótico para ejecutar el movimiento de alcance (*pick-and-place*).
* **Ubicación en la fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 4.2: *Object Detection for Robot Pick-and-Place Applications* (pág. 5).

---

### 3. Pasaje copiado textualmente («transformación calibrada»)

* **Pasaje en idioma original (inglés):**
  > «Once an object is detected, the bounding box coordinates are extracted and processed to compute the object's position relative to the camera. This 2D information is then mapped to the robot's workspace through a **calibrated transformation**, allowing the system to calculate the corresponding joint angles required to reach the object.»
* **Ubicación en la fuente:** Dang et al. (2026), `1451-20922601093T.pdf`, Sección 4.2: *Object Detection for Robot Pick-and-Place Applications* (pág. 5).

---

💡 ¿Te gustaría revisar más detalles sobre el hardware de control o la comunicación USB/MQTT empleada en este prototipo?