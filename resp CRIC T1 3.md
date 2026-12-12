# T1_1

### **1. Dispositivos que componen típicamente una red y sus funciones**

En el material del curso y las presentaciones, se detallan los siguientes componentes principales:

* **Router (Enrutador)**: Es la puerta de enlace (*gateway*) principal de la red hacia Internet ``. Su función es **dirigir el tráfico de datos y encaminar paquetes entre diferentes redes** (operando en la capa de red o Capa 3 del modelo OSI/TCP-IP) ``. Asigna direcciones IP dinámicas a través de un servidor DHCP integrado, ejecuta la traducción de direcciones de red (NAT) y actúa como primera línea de defensa ``. *(Documentos: M06_Componentes_de_una_red_inalámbrica.pdf ``, M07_Protección_una_red_inalámbrica.pdf ``, M03_La_capa_de_red_en_nuestra_vida_diaria.pdf ``, Clase 4 / class 4.md ``)*.
* **Switch (Conmutador)**: Opera en la capa de enlace de datos (Capa 2) ``. Su función es **gestionar las transferencias de datos entre dispositivos de la red local (LAN)** dirigiendo las tramas únicamente al dispositivo o puerto de destino específico, lo que evita colisiones e interceptación masiva ``. Además, permite la segmentación de redes mediante VLANs ``. *(Documentos: M07_Protección_una_red_inalámbrica.pdf ``, Clase 2 / class 2.md ``)*.
* **Punto de acceso inalámbrico (Access Point / AP)**: Dispositivo especializado equipado con antenas y transceptores de radiofrecuencia ``. Su función principal es **interconectar la red cableada (Ethernet) con dispositivos inalámbricos (Wi-Fi)** en el denominado modo infraestructura ``. *(Documentos: M06_Componentes_de_una_red_inalámbrica.pdf ``, Clase 4 / class 4.md ``)*.
* **Módem (Módem ADSL, GPON, HFC o módem de cable/DSL)**: Equipo habitualmente provisto por el proveedor de servicios de Internet (ISP) cuya función es **demodular y convertir las señales físicas externas** (luz en fibra óptica, impulsos eléctricos en coaxial o par telefónico) en señales digitales de red utilizables por el router o switch ``. *(Documentos: M06_Componentes_de_una_red_inalámbrica.pdf ``, Clase 2 / class 2.md ``, Clase 4 / class 4.md ``)*.
* **Firewall (Cortafuegos)**: Dispositivo de hardware o módulo de software que **actúa como barrera de seguridad analizando y filtrando el tráfico entrante y saliente** según reglas predefinidas, bloqueando accesos no autorizados e aislando zonas críticas ``. *(Documentos: M07_Protección_una_red_inalámbrica.pdf ``, M04_Capa_de_transporte_y_capa_de_aplicación.pdf ``)*.
* **Estaciones finales / Clientes inalámbricos / Hosts**: Son los **dispositivos de usuario final** (computadoras portátiles, teléfonos inteligentes, tabletas, servidores, impresoras de red, dispositivos IoT) que incorporan una tarjeta de interfaz de red (NIC) para generar, enviar y recibir datos ``. *(Documentos: M06_Componentes_de_una_red_inalámbrica.pdf ``, Clase 1 / class 1.md ``, M01_Fundamentos_de_Redes.pdf ``)*.
* **Repetidor (Repeater)**: Dispositivo que **recibe una señal debilitada por la distancia, la limpia, amplifica y vuelve a emitir** para extender la cobertura física de la red sin agregar lógica de enrutamiento ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.

---

### **2. Medios de conexión (Medios de transmisión)**

Los dispositivos se comunican entre sí mediante dos categorías de medios:

#### **Medios Cableados**
* **Cable Ethernet (Par trenzado / UTP / cobre)**: Conexión física estándar en redes de área local (LAN) ``. Ofrece gran estabilidad y velocidad, pero presenta limitaciones de atenuación y pérdida de señal en tramos superiores a 100 metros ``. *(Documentos: CN_T3_Technology Requirements(PPT)_ES_V01.pdf ``, M01_Fundamentos_de_Redes.pdf ``, Clase 1 / class 1.md ``)*.
* **Fibra óptica**: Transporta pulsos de luz a través de filamentos de vidrio ``. Proporciona el **mayor ancho de banda, máxima velocidad y mayor estabilidad a largas distancias**, sin interferencias electromagnéticas ni degradación climática, aunque con mayores costos de instalación (tendidos aéreos o subterráneos) ``. *(Documentos: CN_T3_Technology Requirements(PPT)_ES_V01.pdf ``, Clase 1 / class 1.md ``, M02_Estándares_y_Protocolos_de_red.pdf ``)*.
* **Cable Coaxial**: Utilizado en redes en bus o sistemas híbridos HFC ``. La señal experimenta atenuación (medida en dB/100m) dependiente del tipo de cable (e.g. LMR-400, RG-213) y de la frecuencia de operación ``. *(Documentos: M10_Presupuesto_de_enlace.pdf ``, Clase 2 / class 2.md ``)*.

#### **Medios Inalámbricos**
* **Radiofrecuencia / Wi-Fi (IEEE 802.11)**: Emplea ondas electromagnéticas en bandas de espectro exento sin licencia (2.4 GHz, 5 GHz y 6 GHz) para transmitir datos sin cables, brindando movilidad pero requiriendo gestión de interferencias ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, M02_Estándares_y_Protocolos_de_red.pdf ``, CN_T3_Technology Requirements(PPT)_ES_V01.pdf ``, Clase 3 / class 3.md ``)*.
* **Enlaces de Microondas / Radioenlaces en Línea de Visión (LOS)**: Antenas direccionales de alta potencia que interconectan nodos a varios kilómetros de distancia para redes troncales (*backhaul*) ``. *(Documentos: CN_T3_Technology Requirements(PPT)_ES_V01.pdf ``, M05_Radiofísica.pdf ``, Clase 1 / class 1.md ``)*.
* **Enlaces Satelitales (Geoestacionario y LEO / Starlink)**: Permiten conectar áreas rurales o remotas donde no existen tendidos terrestres ``. *(Documentos: Clase 1 / class 1.md ``)*.
* **Espacios Blancos de Televisión (TVWS)**: Tecnología que utiliza frecuencias libres del espectro de TV; no exige línea de visión directa (NLOS) y atraviesa obstáculos geográficos en zonas rurales dispersas ``. *(Documentos: CN_T3_Technology Requirements(PPT)_ES_V01.pdf ``, Clase 1 / class 1.md ``)*.
* **Bluetooth (IEEE 802.15) e Infrarrojos**: Para enlaces de corto alcance en redes de área personal (PAN) ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, M02_Estándares_y_Protocolos_de_red.pdf ``)*.

---

### **3. Formas de conexión (Topologías y Modos de red)**

#### **Diferencia entre Topología Física y Lógica**
* **Topología Física**: Es la **disposición física real y concreta** de los dispositivos, cables, conmutadores y enlaces en el espacio ``. *(M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.
* **Topología Lógica**: Define la **forma en que fluyen los datos dentro de la red** y la ruta que siguen las señales, independientemente de su estructura física ``. *(M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.

#### **Topologías de Red**
1. **Topología en Estrella (Star)**: Cada dispositivo se conecta directamente a un concentrador o conmutador central (Switch o AP) ``. **Ventaja**: Resiliencia (si un cable o dispositivo falla, el resto sigue operando) ``. **Desventaja**: Punto único de fallo en el nodo central ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.
2. **Topología en Bus**: Todos los nodos se conectan a un único cable central (*backbone*) compartido ``. Transmite datos en ambas direcciones y es común en redes LAN pequeñas o heredadas ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.
3. **Topología en Anillo (Ring)**: Cada nodo se conecta exactamente a dos nodos adyacentes formando un bucle cerrado ``. Cada dispositivo actúa como repetidor de señal ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.
4. **Topología en Árbol (Tree) / Estrella Extendida**: Configuración jerárquica con un nodo raíz central (núcleo) que se ramifica en conmutadores de distribución y posteriormente en conmutadores de acceso ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.
5. **Topología en Malla (Mesh)**: Los nodos están interconectados por múltiples caminos ``.
   * **Malla Completa**: Todos los nodos se conectan directamente entre sí, requiriendo \\(\frac{n(n-1)}{2}\\) conexiones ``. Ofrece máxima redundancia pero es difícilmente escalable ``.
   * **Malla Parcial**: Solo se interconectan nodos clave para equilibrar redundancia y costos ``. Es la estructura óptima para redes inalámbricas comunitarias o Wi-Fi urbanas ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.
6. **Topología en Línea (Lineal)**: Conexión en serie donde cada nodo se conecta a sus dos vecinos en cadena recta, salvo los extremos ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 2 / class 2.md ``)*.
7. **Topología Punto a Punto (Point-to-Point)**: Enlace dedicado exclusivo entre únicamente dos dispositivos (por ejemplo, una antena de transmisión troncal conectada a una receptora) ``. *(Documentos: M01_Fundamentos_de_Redes.pdf ``, Clase 1 / class 1.md ``, Clase 2 / class 2.md ``)*.
8. **Topología Punto a Multipunto (Point-to-Multipoint)**: Una estación base central emite señal hacia múltiples nodos o estaciones de usuario distribuidas ``. *(Documentos: Clase 1 / class 1.md ``)*.

#### **Modos de Operación Inalámbricos (IEEE 802.11)**
* **Modo Infraestructura**: Los dispositivos se comunican de forma centralizada coordinados por un punto de acceso (AP), compartiendo el mismo SSID y canal ``. *(Documentos: M06_Componentes_de_una_red_inalámbrica.pdf ``, Clase 4 / class 4.md ``)*.
* **Modo Ad-Hoc (IBSS - Independent Basic Service Set)**: Conexión peer-to-peer donde los dispositivos se conectan directamente entre sí sin necesidad de un punto de acceso central ``. *(Documentos: M06_Componentes_de_una_red_inalámbrica.pdf ``, Clase 4 / class 4.md ``)*.

---

📡 Si lo deseas, podemos profundizar en el **cálculo del Presupuesto de Enlace (*Link Budget*)** para un radioenlace comunitario o analizar los requerimientos de cálculo de las **zonas de Fresnel** y pérdidas en espacio libre (*FSL*).

# T1_2

Además del **IEEE** (*Institute of Electrical and Electronics Engineers*), en los PDFs y transcripciones de las clases se mencionan explícitamente las siguientes organizaciones dedicadas al desarrollo de estándares, modelos de referencia y recomendaciones de telecomunicaciones:

---

### **1. Organización Internacional de Normalización**
* **Nombre completo**: Organización Internacional de Normalización / Organización Internacional de Estandarización (*International Organization for Standardization*) ``.
* **Sigla**: **ISO** ``.
* **Estándares y recomendaciones**: Desarrolló el **Modelo OSI** (*Open Systems Interconnection*), un marco conceptual de 7 capas que estandariza y sirve de referencia teórica para las funciones de comunicación en red ``. En las clases también se mencionan sus familias de normas para sistemas de gestión de calidad (ISO 9000 / 9001) y seguridad de la información (ISO 27000) ``.
* **Fuentes**: *M02_Estándares_y_Protocolos_de_red.pdf* `` y *class 2.md* ``.

---

### **2. Fuerza de Tareas de Ingeniería de Internet**
* **Nombre completo**: Fuerza de Tareas de Ingeniería de Internet / Grupo de Trabajo de Ingeniería de Internet (*Internet Engineering Task Force*) ``.
* **Sigla**: **IETF** ``.
* **Estándares y recomendaciones**: Formula y publica los estándares fundamentales de Internet mediante documentos de solicitud de comentarios (**RFC** - *Request for Comments*) ``. Entre sus principales desarrollos están la arquitectura y conjunto de protocolos **TCP/IP** (incluyendo protocolos como TCP, IP, IPv6, HTTP, SMTP e ICMP) ``. Funciona en el marco institucional de *Internet Society* ``.
* **Fuentes**: *class 2.md* ``, *M03_La_capa_de_red_en_nuestra_vida_diaria.pdf* `` y *M07_Protección_una_red_inalámbrica.pdf* ``.

---

### **3. Unión Internacional de Telecomunicaciones**
* **Nombre completo**: Unión Internacional de Telecomunicaciones (*International Telecommunication Union*) ``.
* **Sigla**: **UIT** (o **ITU** en inglés) ``.
* **Estándares y recomendaciones**: Organismo especializado de las Naciones Unidas compuesto por delegados gubernamentales que establece acuerdos mundiales y recomendaciones de telecomunicaciones ``. Coordina la atribución y liberación de bandas del espectro radioeléctrico a nivel global (como las bandas de uso libre ISM en 2.4 GHz y 5 GHz, y las discusiones sobre la banda de 6 GHz) ``.
* **Fuentes**: *class 2.md* ``.

---

### **4. Proyecto de Alianza de Tercera Generación**
* **Nombre completo**: Proyecto de Alianza de Tercera Generación (*3rd Generation Partnership Project*) ``.
* **Sigla**: **3GPP** ``.
* **Estándares y recomendaciones**: Define las especificaciones técnicas y parámetros globales para las tecnologías de redes móviles y celular (tales como las normas 3G, 4G / LTE, 5G y futuras generaciones) ``.
* **Fuentes**: *class 2.md* ``.

---

### **5. Wi-Fi Alliance**
* **Nombre completo**: **Wi-Fi Alliance** ``.
* **Sigla**: No utiliza una sigla abreviada independiente; es la organización/consorcio comercial propietaria de la marca registrada "Wi-Fi" ``.
* **Estándares / Certificaciones**: Establece los requisitos de prueba y programas de certificación para productos comerciales, garantizando que el equipamiento de hardware cumpla rigurosamente con las especificaciones del estándar IEEE 802.11 e interopere de forma segura ``.
* **Fuentes**: *M02_Estándares_y_Protocolos_de_red.pdf* ``.

---

### **Otras entidades reguladoras locales / de apoyo mencionadas**
* **ATT (Autoridad de Regulación y Fiscalización de Telecomunicaciones y Transporte)**: Organismo regulador del Estado Plurinacional de Bolivia mencionado en las clases para la emisión de licencias y el cumplimiento del Plan Nacional de Frecuencias ``.

---

### **Organizaciones que NO aparecen en el material**
Las siguientes organizaciones internacionales de estandarización **no se mencionan** en las clases ni en los documentos del curso:
* **W3C** (*World Wide Web Consortium*) — *No figura en el material.*
* **ANSI** (*American National Standards Institute*) — *No figura en el material.*
* **ETSI** (*European Telecommunications Standards Institute*) — *No figura en el material.*
* **ICANN** (*Internet Corporation for Assigned Names and Numbers*) — *No figura en el material.*
* **FCC** (*Federal Communications Commission*) — *No figura en el material.*

---

🌐 Si te interesa, podemos repasar los protocolos específicos definidos en los documentos RFC del **IETF** para el direccionamiento IP o profundizar en las subcomisiones del **IEEE** (802.3, 802.11 y 802.15).
# T1_3

### **1. Diferencia entre un Estándar y un Protocolo de Red**

De acuerdo con las clases y los documentos del curso, la diferencia fundamental radica en el nivel de abstracción y en su función dentro de la comunicación digital:

* **Estándar de red (*Standard*)**: Es la **norma u oficialización del marco general** que garantiza la coherencia, compatibilidad e **interoperabilidad** entre hardware y software fabricados por distintas marcas o empresas. En el material se resume diciendo que **el estándar define *qué debe suceder***.
* **Protocolo de red (*Protocol*)**: Es el **conjunto específico de reglas, formatos y convenciones que rigen el flujo de datos**. Define minuciosamente la manera en que los dispositivos empaquetan, envían, reciben, interpretan y responden a la información en tiempo real. En el material se sintetiza diciendo que **el protocolo define *cómo se lleva a cabo*** la comunicación.

En palabras del material: *"Los estándares proporcionan el marco general, mientras que los protocolos se encargan de los detalles"*.

---

### **2. Ejemplo de Estándar de Red**

* **Ejemplo**: **IEEE 802.11 (Wi-Fi)**.
* **Organización / Origen**: Desarrollado por el *Institute of Electrical and Electronics Engineers* (IEEE).
* **¿Qué define / qué hace?**: Establece el **marco técnico para las redes de área local inalámbricas (WLAN)**. Define las frecuencias de radio utilizables (como 2.4 GHz, 5 GHz o 6 GHz), las tecnologías de modulación, los anchos de canal y las metodologías de acceso al medio compartido (como CSMA/CA) para que cualquier tarjeta inalámbrica de cualquier fabricante se conecte al mismo punto de acceso de forma segura e interoperable.
* **Fuentes**: *M02_Estándares_y_Protocolos_de_red.pdf*, *class 2.md* y *class 3.md*.

---

### **3. Ejemplo de Protocolo de Red**

* **Ejemplo**: **TCP (*Transmission Control Protocol* / Protocolo de Control de Transmisión)**.
* **Organización / Capa**: Definido en la arquitectura **TCP/IP** (dentro del trabajo de la IETF) en la **Capa de Transporte**.
* **¿Qué define / qué hace?**: Establece las **reglas para la transmisión confiable de datos orientada a conexión** entre emisor y receptor. Ejecuta los pasos concretos del intercambio: realiza el establecimiento de sesión, divide la información en segmentos, garantiza la entrega en el orden correcto mediante secuenciación, realiza comprobación/corrección de errores y exige acuses de recibo (**ACK**) para retransmitir paquetes perdidos o caídos.
* **Fuentes**: *M02_Estándares_y_Protocolos_de_red.pdf*, *M04_Capa_de_transporte_y_capa_de_aplicación.pdf*, *class 2.md* y *class 3.md*.

---

📡 Si te interesa, podemos revisar cómo interactúa este protocolo **TCP** con protocolos de la capa de aplicación (como **HTTP** o **SMTP**) o analizar en detalle los sufijos del estándar **IEEE 802.11** (a, b, g, n, ac, ax).



# T1_4

En las redes informáticas, la **dirección MAC** y la **dirección IP** forman un potente dúo que permite la identificación de los dispositivos y el flujo continuo de datos. El material del curso resume su relación con una clara analogía: la **dirección MAC** es como el número de casa grabado permanentemente en la estructura física de un edificio, mientras que la **dirección IP** es similar a la dirección postal asignada al residente actual, la cual puede cambiar si este se traslada a otra ubicación.

---

### **Tabla Comparativa: Dirección MAC vs. Dirección IP**

| Criterio de comparación | Dirección MAC (*Media Access Control*) | Dirección IP (*Internet Protocol*) |
| :--- | :--- | :--- |
| **Capa del modelo OSI / TCP-IP** | Capa de Enlace de Datos (Capa 2 del modelo OSI) / Capa de control de acceso al medio. | Capa de Red (Capa 3 del modelo OSI y TCP/IP). |
| **Quién la asigna** | El **fabricante**, grabada de origen en la tarjeta de interfaz de red (NIC). | La **red**, asignada de forma manual o automática (mediante un servidor DHCP o router). |
| **Permanencia (Fija o variable)** | **Fija y permanente**; está integrada físicamente en el hardware del dispositivo. | **Lógica y variable**; puede cambiar según la red a la que se conecte el dispositivo. |
| **Formato y longitud** | **48 bits**, representada en notación hexadecimal en 6 pares separados por guiones o dos puntos. | **IPv4**: **32 bits** (4 octetos decimales de 0 a 255).<br>**IPv6**: **128 bits** (8 grupos hexadecimales de 16 bits). |
| **Alcance** | **Local**: Solo tiene validez y sentido dentro del mismo segmento físico de red local (LAN). | **Global y local**: Guía los paquetes lógicamente dentro de la red local y a través de Internet. |
| **Función principal** | Identificar físicamente a la interfaz de red para la entrega de tramas entre dispositivos adyacentes. | Identificar lógicamente a un dispositivo y gestionar el enrutamiento de paquetes entre distintas redes e Internet. |

---

### **Explicación detallada de los aspectos comparados**

1. **Capa en la que opera**:
   * La **dirección MAC** pertenece a la Capa 2 (Enlace de Datos) del modelo OSI y se encarga del control de acceso al medio dentro del mismo canal o segmento físico.
   * La **dirección IP** opera en la Capa 3 (Capa de Red), donde actúa como el sistema de direccionamiento principal para calcular rutas a través de diferentes redes.

2. **Asignación y Permanencia**:
   * La **dirección MAC** la asigna el fabricante del hardware directamente en el chip de la tarjeta de red (NIC), por lo que es una dirección física que no cambia salvo casos excepcionales.
   * La **dirección IP** se administra por software de forma lógica; la asigna la red de manera dinámica (mediante DHCP al conectar el equipo) o de forma manual estática.

3. **Formato y Longitud**:
   * La **dirección MAC** utiliza 48 bits representados en 6 pares de valores hexadecimales (ejemplo: `00-1B-63-84-45-E6`).
   * La **dirección IP** se presenta en dos versiones: **IPv4** de 32 bits divididos en cuatro octetos expresados en decimal punteado (ejemplo: `192.168.1.10`) e **IPv6** de 128 bits expresados en ocho grupos hexadecimales separados por dos puntos.

4. **Alcance y Uso**:
   * La **dirección MAC** tiene un ámbito estrictamente local; sirve para garantizar que una trama de datos se entregue de un equipo a otro cuando ambos están en el mismo medio físico o switch.
   * La **dirección IP** tiene un alcance que trasciende la red local; permite a los routers determinar la trayectoria completa para transportar paquetes desde una red de origen a una red de destino lejana en Internet.

---

💡 Si te parece útil, podríamos explorar cómo el protocolo **ARP** (*Address Resolution Protocol*) realiza la traducción automática entre una dirección IP y una dirección MAC dentro de la red local.


# T1_4 extra
A continuación se presentan las diferencias clave entre la **dirección MAC** y la **dirección IP**, estructuradas punto por punto en una tabla comparativa con sus respectivas fuentes del material del curso:

### **Tabla Comparativa: Dirección MAC vs. Dirección IP**

| Criterio | Dirección MAC (*Media Access Control*) | Dirección IP (*Internet Protocol*) | Fuentes del material |
| :--- | :--- | :--- | :--- |
| **Capa OSI / TCP-IP** | **Capa 2 (Enlace de Datos)** / Capa de Control de Acceso al Medio. | **Capa 3 (Capa de Red)**. | *M02_Estándares_y_Protocolos_de_red.pdf*, *M03_La_capa_de_red...pdf*, *M08_Resolución_de_problemas...pdf* |
| **Asignación** | **El fabricante**, grabada directamente en la tarjeta de interfaz de red (NIC) del dispositivo. | **La red**, asignada de forma manual (estática) o automática por DHCP / enrutador. | *M03_La_capa_de_red...pdf*, *class 4.md* |
| **Permanencia** | **Fija y permanente**; integrada al hardware de la interfaz de red. | **Lógica y variable**; es temporal y cambia según la red a la que se conecte el equipo. | *M03_La_capa_de_red...pdf*, *class 3.md* |
| **Formato y Longitud** | **48 bits**, expresados en 6 pares de dígitos hexadecimales (separados por guiones o dos puntos). | **IPv4**: **32 bits** en 4 octetos decimales (0 a 255).<br>**IPv6**: **128 bits** en 8 grupos hexadecimales. | *M03_La_capa_de_red...pdf*, *class 3.md* |
| **Alcance** | **Local**: Solo tiene validez y sentido dentro del mismo segmento físico de red o enlace. | **Global y local**: Permite guiar los datos a través de diferentes redes e Internet. | *M02_Estándares_y_Protocolos_de_red.pdf*, *M03_La_capa_de_red...pdf*, *class 3.md* |
| **Uso principal** | Identificar físicamente la interfaz para la entrega de tramas entre dispositivos adyacentes. | Identificar lógicamente al dispositivo y gestionar el enrutamiento de paquetes origen/destino. | *M02_Estándares_y_Protocolos_de_red.pdf*, *M03_La_capa_de_red...pdf*, *class 3.md* |

---

### **Resumen conceptual del material**
Como analogía empleada en las lecciones: la **dirección MAC** equivale al número físico grabado en la estructura de un edificio (no cambia), mientras que la **dirección IP** es similar a la dirección postal asignada al residente actual (puede cambiar si el dispositivo se traslada de red). Ambas trabajan juntas para permitir que los datos se muevan sin interrupciones tanto a nivel local como global.

🔍 Si lo deseas, podemos revisar cómo funciona el protocolo **ARP** (*Address Resolution Protocol*) para asociar ambas direcciones dentro de la red local o profundizar en la estructura de **subredes y notación CIDR**.

---
---

# T2_1


