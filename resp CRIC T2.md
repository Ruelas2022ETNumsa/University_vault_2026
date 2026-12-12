# T2_1

### Diferencia entre protocolos orientados a conexión y no orientados a conexión

* **Protocolo orientado a conexión**: Es aquel que **establece una conexión previa entre el emisor y el receptor** antes de comenzar a transmitir cualquier paquete de datos. Durante la comunicación, mantiene un seguimiento constante mediante mensajes de acuse de recibo $ACK$, control de flujo, ordenamiento de secuencia y verificación de errores para garantizar que la información llegue completa y ordenada.
* **Protocolo no orientado a conexión (sin conexión)**: Transmite los datos de forma directa **sin establecer una sesión previa entre emisor y receptor** ni requerir confirmación de recepción. Funciona bajo el principio de **"mejor esfuerzo"** (*best effort*), lo que significa que envía la información rápidamente sin implementar control de flujo, reordenamiento ni retransmisión en caso de pérdida o duplicación de paquetes.

---

### Ejemplos en el material

* **Ejemplo de protocolo orientado a conexión**: **TCP** (*Transmission Control Protocol* / Protocolo de Control de Transmisión).
* **Ejemplo de protocolo no orientado a conexión**: **UDP** (*User Datagram Protocol* / Protocolo de Datagramas de Usuario). *(El protocolo **IP** en la capa de red también se describe como no orientado a conexión, ya que transmite paquetes sin garantía integrada de entrega).*

---

### Ventaja y desventaja comparativa

* **Ventaja de TCP (orientado a conexión) frente a UDP**: **Alta confiabilidad**. Asegura que los datos se entreguen sin errores, completos y en el orden correcto, volviendo a solicitar o enviar las partes que se hayan perdido durante el trayecto.
* **Desventaja de TCP frente a UDP**: **Mayor sobrecarga y menor velocidad**. El proceso de establecer la conexión (*handshake*), gestionar las confirmaciones y controlar el flujo añade latencia y reduce la velocidad de transferencia (por ejemplo, disminuyendo la ventana de envío si detecta pérdidas de paquetes).

En contraparte, **UDP** destaca por su **alta velocidad y agilidad** al eliminar la sobrecarga de control, pero su principal desventaja es la **falta de fiabilidad**, ya que los paquetes dañados o perdidos simplemente se descartan sin aviso.

💡 Si deseas profundizar en cómo afectan estos protocolos al rendimiento de redes inalámbricas comunitarias (como el estándar IEEE 802.11), podemos explorar ese apartado técnico detalladamente.


# T2_2

### El Espectro Electromagnético

* **Qué representa**: El espectro electromagnético es una escala que clasifica y describe todas las ondas electromagnéticas en función de su longitud de onda y su nivel de energía.
* **Cómo se ordena**: Se concibe como una regla donde, **a la izquierda, se ubican las ondas de mayor longitud de onda y menor frecuencia** (donde se encuentran las ondas de radio). A medida que se avanza hacia la derecha, las ondas se vuelven **más cortas, de mayor frecuencia y más energéticas**: primero las microondas, luego los infrarrojos, la luz visible, los rayos ultravioleta, los rayos X y, finalmente, los rayos gamma en el extremo derecho.
* **Relación entre frecuencia y longitud de onda**: Se relacionan de forma **inversamente proporcional** mediante la fórmula $\lambda = c / f$ (donde $\lambda$ es la longitud de onda, $c$ es la velocidad de la luz y $f$ es la frecuencia). Esto significa que a mayor frecuencia, menor es la longitud de onda y mayor es la energía transportada; mientras que a menor frecuencia, mayor es la longitud de onda y menor la energía.

---

### Tipos de ondas y sus aplicaciones en redes y telecomunicaciones

#### 1. Ondas de Radio
* **Aplicaciones en redes y telecomunicaciones**: Se utilizan para enviar señales a largas distancias en radiodifusión de audio, redes de telefonía móvil y redes inalámbricas comunitarias o enlaces de transmisión. La información se transporta en estas ondas mediante técnicas de modulación en amplitud, frecuencia o fase.
* **Frecuencias y bandas citadas**: Radiodifusión en AM (como 580 kHz) y FM (como 88 MHz o 97,3 MHz); redes móviles en bandas como 600 MHz, 700 MHz, 850 MHz, 1800 MHz $1,8 GHz$, 2300 MHz, 3,5 GHz y 28 GHz.

#### 2. Microondas
* **Aplicaciones en redes y telecomunicaciones**: Se emplean principalmente en redes de área local inalámbricas (WLAN / Wi-Fi), enlaces troncales por satélite y conexiones inalámbricas punto a punto y multipunto. El material señala también que aparatos como los hornos microondas operan en esta región del espectro y pueden causar interferencias en las comunicaciones Wi-Fi.
* **Frecuencias y bandas citadas**: Banda de **2,4 GHz** (utilizada por los estándares IEEE 802.11b, 802.11g y 802.11n), banda de **5 GHz** (utilizada por 802.11a, 802.11n y 802.11ac / Wi-Fi 5), y la banda de **6 GHz** (Wi-Fi 6E, entre 5,925 GHz y 7,125 GHz).

*(Nota: El material también menciona brevemente el uso de **infrarrojos** en la versión original del estándar IEEE 802.11 de 1997 para transmitir datos a 1 y 2 Mbps).*

📡 Si lo deseas, podemos analizar cómo se calcula la pérdida en el espacio libre $FSL$ para los enlaces inalámbricos en las bandas de 2,4 GHz y 5 GHz.
# T2_3

### Fenómenos de propagación de señales

#### 1. Absorción
* **En qué consiste**: Es el proceso en el cual **las ondas de radio pierden intensidad o energía (se atenúan)** al atravesar materiales, ya que la energía de la onda se transfiere al medio por el que viaja.
* **Obstáculos o condiciones**: Ocurre al atravesar materiales del entorno como **metal, agua, piedra, ladrillo, concreto, madera o árboles**. Las ondas de mayor frecuencia (como las de 5 GHz) sufren una absorción significativamente mayor ante obstáculos como paredes y muebles en comparación con las frecuencias más bajas.
* **Efecto sobre la señal**: **Debilita o atenuúa la potencia de la señal** de forma proporcional al coeficiente de absorción del material.

#### 2. Reflexión
* **En qué consiste**: Ocurre cuando una onda electromagnética choca contra una superficie y **rebota**. Puede presentarse como **reflexión plana** (rebota en el mismo ángulo de incidencia respecto a la perpendicular) o **reflexión parabólica** (las ondas rebotan en una superficie curva concentrándose en un punto focal).
* **Obstáculos o condiciones**: Se produce principalmente en superficies planas o curvas de materiales como **metal, agua, espejos, edificios con revestimiento metálico, puentes, grandes almacenes o aviones**.
* **Efecto sobre la señal**: **Cambia la dirección de propagación**. Puede generar el **efecto multitrayectoria** (*multipath*), donde múltiples copias de la señal llegan al receptor por distintas rutas causando interferencias (constructivas o destructivas) o retrasos. La reflexión parabólica se aprovecha intencionalmente en antenas para **concentrar la energía y aumentar la ganancia**.

#### 3. Difracción
* **En qué consiste**: Es el fenómeno en el cual las ondas de radio no se propagan únicamente en línea recta, sino que **se ramifican en haces más amplios y se desvían bordeando o rodeando obstáculos**.
* **Obstáculos o condiciones**: Ocurre cuando la señal choca o pasa cerca de **esquinas, bordes rectos, edificios, colinas o montañas**. Ocurre con **mayor facilidad cuanto mayor sea la longitud de onda** (frecuencias más bajas).
* **Efecto sobre la señal**: **Desvía o "curva" la trayectoria original** de la onda, permitiendo que bordee los bordes físicos del obstáculo en lugar de quedar bloqueada por completo.

#### 4. Refracción
* **En qué consiste**: Es el cambio aparente en la **velocidad y dirección de la onda** cuando pasa de un medio a otro con diferente densidad.
* **Obstáculos o condiciones**: Se produce al cruzar o ingresar en materiales o capas atmosféricas de **diferente densidad** (como variaciones entre el aire y el agua, árboles, metal o variaciones de humedad y temperatura en la atmósfera).
* **Efecto sobre la señal**: **Altera la velocidad y dobla/desvía la trayectoria** de la señal electromagnética al penetrar en el nuevo medio.

---

### Fenómeno que ayuda a llegar a lugares sin línea de vista directa $NLOS$

Según las explicaciones de las clases y documentos, **la difracción** es el fenómeno físico fundamental que permite a las ondas de radio curvarse y llegar a lugares donde no existe línea de vista directa (*Non-Line-of-Sight* / NLOS).

* **Circunstancias en las que ayuda**:
  1. **Uso de bajas frecuencias (mayor longitud de onda)**: La difracción se aprovecha muy bien en **señales de menor frecuencia**, ya que al tener una mayor longitud de onda poseen una capacidad superior para bordear los obstáculos físicos (como cerros o construcciones) sin perder del todo su propagación.
  2. **Bordeo de bordes u obstáculos físicos**: Debido a que las ondas de radio viajan mayoritariamente en línea recta y solo se "curvan" por difracción, la presencia de bordes o crestas en el camino genera nuevos frentes de onda que permiten a la señal "doblar" el obstáculo y alcanzar un receptor situado detrás de él.

*(Nota: El material menciona también que el **efecto multitrayectoria** —generado por la combinación de reflexiones y difracciones— puede ser aprovechado por tecnologías inalámbricas avanzadas para procesar las señales dispersas y mantener enlaces estables sin línea de vista directa).*

📡 Si lo deseas, podemos calcular el radio de la primera zona de Fresnel para un enlace específico y verificar qué porcentaje de despeje se requiere para evitar pérdidas de señal.

# T2_4


### Fórmula de la Pérdida en el Espacio Libre $FSL$ y sus Unidades

La pérdida en el espacio libre (FSL, por sus siglas en inglés *Free Space Loss*) mide la pérdida de potencia que experimenta una onda electromagnética al propagarse a través del espacio sin obstáculos.

Según el material de estudio, la fórmula para calcular la FSL en decibelios (dB) se expresa como:


$$
\text{FSL (dB)} = 20 \log_{10}(d) + 20 \log_{10}(f) + K
$$


**Las unidades de cada variable son las siguientes:**
* **$d$ (Distancia)**: Se mide en kilómetros (**km**).
* **$f$ (Frecuencia)**: Puede medirse en megahercios (**MHz**) o gigahercios (**GHz**).
* **$K$ (Constante de unidades)**: Su valor cambia dependiendo de la unidad en la que se ingrese la frecuencia:
  * Si la frecuencia $f$ se expresa en **MHz**, la constante es **$K = 32.4$**.
  * Si la frecuencia $f$ se expresa en **GHz**, la constante es **$K = 92.4$**.

---

### Cálculo paso a paso para el enlace de 5.8 GHz a 80 km

**Datos del problema:**
* Distancia ($d$) = $80 \text{ km}$
* Frecuencia ($f$) = $5.8 \text{ GHz}$ (equivalente a $5800 \text{ MHz}$)

---

#### Opción 1: Cálculo utilizando la frecuencia en GHz ($K = 92.4$)

1. **Sustitución de valores en la fórmula:**
   
$$
\text{FSL} = 20 \log_{10}(80) + 20 \log_{10}(5.8) + 92.4
$$


2. **Cálculo de cada componente logarítmico:**
   * $\log_{10}(80) \approx 1.9031 \implies 20 \times 1.9031 = 38.062 \text{ dB}$
   * $\log_{10}(5.8) \approx 0.7634 \implies 20 \times 0.7634 = 15.268 \text{ dB}$

3. **Suma de los componentes:**
   
$$
\text{FSL} = 38.062 \text{ dB} + 15.268 \text{ dB} + 92.4 = \mathbf{145.73 \text{ dB}}
$$


---

#### Opción 2: Cálculo utilizando la frecuencia en MHz ($K = 32.4$)

1. **Conversión de frecuencia y sustitución:**
   $5.8 \text{ GHz} = 5800 \text{ MHz}$
   
$$
\text{FSL} = 20 \log_{10}(80) + 20 \log_{10}(5800) + 32.4
$$


2. **Cálculo de cada componente logarítmico:**
   * $\log_{10}(80) \approx 1.9031 \implies 20 \times 1.9031 = 38.062 \text{ dB}$
   * $\log_{10}(5800) \approx 3.7634 \implies 20 \times 3.7634 = 75.268 \text{ dB}$

3. **Suma de los componentes:**
   
$$
\text{FSL} = 38.062 \text{ dB} + 75.268 \text{ dB} + 32.4 = \mathbf{145.73 \text{ dB}}
$$


**Resultado:** La pérdida en el espacio libre para este enlace de 80 km a 5.8 GHz es de **145.73 dB**.

---

### Fuentes citadas
* **`M10_Presupuesto_de_enlace.pdf`** (Páginas de FSL, constantes $K=32.4$ y $K=92.4$).
* **`M05_Radiofísica.pdf`** (Concepto de FSL y constante $K=32.4$).
* **`class 4.md`** (Explicación de la fórmula en clase y constantes según unidades).

📡 Si te interesa, podemos calcular el presupuesto de enlace completo introduciendo las ganancias de las antenas transmisora y receptora para evaluar si este enlace mantendría un margen suficiente frente a la sensibilidad del receptor.
