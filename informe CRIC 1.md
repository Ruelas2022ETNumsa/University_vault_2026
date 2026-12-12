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

***===

# Tarea 2

## 1. ¿Cuál es la diferencia entre un protocolo orientado a conexión y otro no orientado a conexión?. Menciona una ventaja y una desventaja, de uno con relación al otro.

---





## 2. En tus propias palabras, describe el Espectro Electromagnético. Además, menciona dos tipos de ondas y sus aplicaciones.





## 3. Entre los fenómenos que hemos estudiado: absorción, reflexión, difracción y refracción, ¿cuál consideras que puede ayudar mejor a la propagación de las señales y por qué, o en qué circunstancia?




## 4. Si tienes un enlace que usa una frecuencia de 5.8 Gigahertz, entre dos puntos situados a 80 kilómetros. ¿Cuál será la pérdida en el espacio libre (FSL)?

