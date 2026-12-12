# Tarea 1
## 1. Describe alguna red que conozcas, por ejemplo la red de tu casa, o del lugar donde trabajas o donde estudias. Incluye los dispositivos que la conforman y cómo están conectados.

---

La red que describo es la de **mi casa**. Está formada por un solo dispositivo central, un **router Huawei** entregado por el proveedor de Internet (ISP), que integra tres funciones:

- **Módem:** recibe el cable de Internet del ISP y convierte la señal externa en señal digital utilizable por la red.
- **Router:** actúa como puerta de enlace (*gateway*) hacia Internet, asigna direcciones IP a los dispositivos mediante DHCP y realiza NAT.
- **Punto de acceso (AP):** emite la señal Wi-Fi que cubre toda la casa.

**Dispositivos conectados y cómo se conectan:**

| Dispositivo                      | Medio de conexión                |
| -------------------------------- | -------------------------------- |
| PC de escritorio (mía)           | Cable Ethernet al router         |
| PC de escritorio (de mi hermana) | Cable Ethernet al router         |
| TV de la sala                    | Cable Ethernet al router         |
| Teléfonos celulares              | Inalámbrica, Wi-Fi (IEEE 802.11) |

**Cómo está organizada:** el cable de Internet del ISP llega únicamente al router Huawei. Desde ahí, los tres equipos fijos se conectan por **cable Ethernet (UTP)**, que ofrece estabilidad y velocidad en distancias cortas, y los celulares se conectan por **Wi-Fi en modo infraestructura**, coordinados por el punto de acceso del propio router.

**Topología:** física en **estrella**, porque todos los dispositivos se conectan directamente a un nodo central (el router). Su ventaja es que si un equipo o cable falla, los demás siguen funcionando. Su desventaja es que el router es un **punto único de falla**: si se cae, toda la red queda sin servicio.

## 2. ¿Conoces alguna organización además de la IEEE que trabaja o desarrolla estándares de Redes o Telecomunicaciones?

---

Además del IEEE, otras organizaciones desarrollan estándares y recomendaciones de redes y telecomunicaciones:

- **ISO** (Organización Internacional de Normalización): creó el modelo OSI de 7 capas, referencia teórica de las funciones de red.
- **IETF** (Internet Engineering Task Force): publica los estándares de Internet mediante documentos RFC, como la arquitectura TCP/IP.
- **UIT / ITU** (Unión Internacional de Telecomunicaciones): organismo de la ONU que emite recomendaciones de telecomunicaciones y coordina la atribución global del espectro radioeléctrico.
- **3GPP**: define las especificaciones de las redes móviles (3G, 4G/LTE, 5G).
- **Wi-Fi Alliance**: consorcio que certifica que los equipos cumplan el estándar IEEE 802.11 y sean interoperables.

En Bolivia, la **ATT** regula las telecomunicaciones y otorga licencias, aunque no desarrolla estándares.

## 3. Menciona un ejemplo de un estándar que conozcas y otro ejemplo de un protocolo.

---

Un **estándar** es el marco general que garantiza compatibilidad entre equipos de distintos fabricantes (define *qué debe suceder*). Un **protocolo** es el conjunto de reglas concretas que gobiernan cómo se intercambian los datos (define *cómo se hace*).

- **Ejemplo de estándar: IEEE 802.11 (Wi-Fi).** Define el marco de las redes inalámbricas locales: frecuencias (2.4, 5 y 6 GHz), modulación, anchos de canal y acceso al medio (CSMA/CA), para que una tarjeta WiFi de cualquier marca funcione con cualquier punto de acceso.
- **Ejemplo de protocolo: TCP.** Opera en la capa de transporte y ofrece transmisión confiable y orientada a conexión: establece la sesión, segmenta los datos, los ordena, verifica errores y usa confirmaciones (ACK) para retransmitir lo perdido.

## 4. ¿Cuáles son las diferencias entre una dirección MAC y una dirección IP?

---

La **MAC** es como el número de casa grabado en la estructura de un edificio: no cambia. La **IP** es como la dirección postal del residente actual: cambia si se muda a otra red.

| | **MAC** | **IP** |
|---|---|---|
| **Capa** | Enlace de datos (Capa 2) | Red (Capa 3) |
| **Quién la asigna** | El fabricante, grabada en la NIC | La red (DHCP) o configuración manual |
| **Permanencia** | Fija | Variable, según la red |
| **Formato** | 48 bits, hexadecimal (`00-1B-63-84-45-E6`) | IPv4: 32 bits (`192.168.1.10`). IPv6: 128 bits |
| **Alcance** | Local (mismo segmento de red) | Global, permite enrutar entre redes |
| **Uso** | Entregar tramas entre dispositivos adyacentes | Identificar el dispositivo y enrutar paquetes entre redes |

---
---

# Tarea 2

## 1. ¿Cuál es la diferencia entre un protocolo orientado a conexión y otro no orientado a conexión?. Menciona una ventaja y una desventaja, de uno con relación al otro.

---

La diferencia está en si se establece o no una conexión antes de enviar los datos:

- **Protocolo orientado a conexión:** primero establece una conexión entre emisor y receptor (*handshake*) y recién después transmite. Durante la comunicación confirma la recepción con mensajes de acuse (**ACK**), controla el flujo, mantiene el orden de los datos, verifica errores y retransmite lo que se pierde. Ejemplo: **TCP**.
- **Protocolo no orientado a conexión:** envía los datos directamente, sin sesión previa y sin esperar confirmación, bajo el principio de **"mejor esfuerzo"** (*best effort*). No reordena ni retransmite: si un paquete se pierde o se daña, simplemente se descarta. Ejemplo: **UDP** (el protocolo **IP** de la capa de red también funciona sin conexión).

**Ventaja y desventaja (de TCP en relación con UDP):**

- **Ventaja:** **alta confiabilidad.** Los datos llegan completos, sin errores y en el orden correcto.
- **Desventaja:** **mayor sobrecarga y menor velocidad.** Establecer la conexión, enviar confirmaciones y controlar el flujo agrega latencia. UDP, en cambio, es más rápido y ligero, pero no garantiza la entrega.





## 2. En tus propias palabras, describe el Espectro Electromagnético. Además, menciona dos tipos de ondas y sus aplicaciones.

---

El **espectro electromagnético** es la escala que clasifica todas las ondas electromagnéticas según su **frecuencia**, su **longitud de onda** y su **energía**. Se ordena como una regla: a un extremo están las ondas de **mayor longitud de onda y menor frecuencia** (ondas de radio) y, a medida que se avanza, las ondas se vuelven más cortas, de mayor frecuencia y más energéticas: microondas, infrarrojo, luz visible, ultravioleta, rayos X y rayos gamma.

La frecuencia y la longitud de onda son **inversamente proporcionales**:

$$\lambda = \frac{c}{f}$$

donde $\lambda$ es la longitud de onda, $c$ la velocidad de la luz y $f$ la frecuencia. A mayor frecuencia, menor longitud de onda y más energía.

**Dos tipos de ondas y sus aplicaciones:**

1. **Ondas de radio:** viajan grandes distancias y se usan en radiodifusión AM y FM, telefonía móvil (bandas como 700 MHz, 850 MHz, 1800 MHz o 3.5 GHz) y enlaces de redes inalámbricas comunitarias. La información se transporta modulando la onda en amplitud, frecuencia o fase.
2. **Microondas:** se usan en redes inalámbricas locales (**Wi-Fi**), enlaces satelitales y enlaces punto a punto y punto a multipunto. El Wi-Fi opera en las bandas de **2.4 GHz**, **5 GHz** y **6 GHz** (Wi-Fi 6E). Los hornos microondas trabajan en una frecuencia cercana a los 2.4 GHz, por eso pueden interferir con el Wi-Fi.





## 3. Entre los fenómenos que hemos estudiado: absorción, reflexión, difracción y refracción, ¿cuál consideras que puede ayudar mejor a la propagación de las señales y por qué, o en qué circunstancia?

---

Primero, un resumen de los cuatro fenómenos:

| Fenómeno | En qué consiste | Efecto sobre la señal |
|---|---|---|
| **Absorción** | La onda cede energía al material que atraviesa (metal, agua, concreto, madera, árboles). | Debilita la señal. A mayor frecuencia (ej. 5 GHz), mayor absorción por paredes y muebles. |
| **Reflexión** | La onda rebota al chocar con una superficie (metal, agua, edificios). | Cambia su dirección y puede causar **multitrayectoria** (varias copias de la señal con interferencias). En antenas parabólicas se aprovecha para concentrar energía y ganar ganancia. |
| **Difracción** | La onda se desvía y bordea obstáculos como esquinas, edificios o cerros. | Curva la trayectoria y permite rodear el obstáculo. Ocurre más fácilmente con **mayor longitud de onda** (frecuencias bajas). |
| **Refracción** | La onda cambia de velocidad y dirección al pasar a un medio de distinta densidad (aire, agua, capas de la atmósfera). | Dobla la trayectoria de la señal. |

**Mi elección: la difracción.** Es la que mejor ayuda a la propagación porque permite que la señal llegue a lugares **sin línea de vista directa** (NLOS). Como las ondas de radio viajan en línea recta, un cerro o un edificio las bloquearía por completo, pero por difracción la onda se curva en los bordes del obstáculo y alcanza al receptor que queda detrás.

**Circunstancias en las que más ayuda:**

- Con **frecuencias bajas** (mayor longitud de onda), que rodean mejor los obstáculos. Por eso tecnologías como TVWS llegan a zonas con relieve.
- Cuando hay **bordes o crestas** en el camino, que generan nuevos frentes de onda detrás del obstáculo.

Cabe aclarar que la reflexión también puede ayudar: combinada con la difracción, el efecto multitrayectoria permite que algunas tecnologías modernas mantengan enlaces estables sin línea de vista.




## 4. Si tienes un enlace que usa una frecuencia de 5.8 Gigahertz, entre dos puntos situados a 80 kilómetros. ¿Cuál será la pérdida en el espacio libre (FSL)?

---

La **pérdida en el espacio libre (FSL)** es la pérdida de potencia de una onda al propagarse por el espacio sin obstáculos. Se calcula con:

$$FSL\ (dB) = 20\log_{10}(d) + 20\log_{10}(f) + K$$

- $d$: distancia en **km**.
- $f$: frecuencia en **MHz** (con $K = 32.4$) o en **GHz** (con $K = 92.4$).

**Datos:** $d = 80\ km$ y $f = 5.8\ GHz = 5800\ MHz$.

**Con la frecuencia en MHz ($K = 32.4$):**

$$FSL = 20\log_{10}(80) + 20\log_{10}(5800) + 32.4$$

$$FSL = 38.06 + 75.27 + 32.4 = 145.73\ dB$$

**Comprobación con la frecuencia en GHz ($K = 92.4$):**

$$FSL = 20\log_{10}(80) + 20\log_{10}(5.8) + 92.4 = 38.06 + 15.27 + 92.4 = 145.73\ dB$$

**Resultado: la pérdida en el espacio libre es de aproximadamente 145.7 dB.**

