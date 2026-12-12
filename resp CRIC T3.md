# T3_1
### Investiga en la red de tu casa o en otro lugar, donde te conectas a una red inalámbrica, si el dispositivo es un punto de acceso inalámbrico (AP) o un router inalámbrico, y explica ¿cómo te diste cuenta?.

En las redes inalámbricas comunitarias y de telecomunicaciones, la distinción entre un punto de acceso (AP) y un router inalámbrico es fundamental para el diseño y la arquitectura de la red:

---

### 1. Capa del modelo en la que opera cada dispositivo

*   **Punto de Acceso Inalámbrico (AP):** Opera en la **Capa 2 (Capa de Enlace de Datos / Data Link)** del modelo OSI. Su función esencial es conectar un segmento de red cableado (Ethernet) con uno inalámbrico (Wi-Fi), actuando como un puente que reenvía tramas entre los dispositivos dentro del mismo segmento local.
*   **Router Inalámbrico:** Opera en la **Capa 3 (Capa de Red)** del modelo OSI / TCP-IP. Se encarga de conectar redes lógicas distintas (como la red local privada e Internet) y de dirigir paquetes de datos entre ellas mediante direcciones IP.

---

### 2. Comparación de funciones clave

| Función | Punto de Acceso Inalámbrico (AP) | Router Inalámbrico |
| :--- | :--- | :--- |
| **Enrutamiento (Routing)** | **No enruta.** Solo reenvía tramas de datos dentro de la misma subred o segmento físico/lógico. | **Enruta paquetes.** Calcula la mejor ruta entre diferentes redes (LAN y WAN) utilizando el protocolo IP. |
| **DHCP (Configuración Dinámica de Host)** | **No asigna direcciones IP.** Los clientes inalámbricos obtienen su IP desde el router de la red principal. | **Integra un servidor DHCP.** Asigna dinámicamente direcciones IP temporales, máscaras de subred, puerta de enlace y servidores DNS. |
| **NAT (Traducción de Direcciones de Red)** | **No realiza NAT.** Todos los clientes pertenecen al mismo espacio de direcciones que la red a la que se conecta el AP. | **Aplica NAT.** Permite que múltiples dispositivos con direcciones IP privadas (RFC 1918) compartan una única dirección IP pública hacia Internet. |
| **Cortafuegos (Firewall)** | **No incluye cortafuegos de red.** Trabaja de forma transparente en capa 2. | **Funciona como primera línea de defensa.** Filtra el tráfico entrante/saliente y bloquea puertos o paquetes maliciosos (ej. ICMP/SNMP). |
| **Conexión a Internet** | Interconecta la zona inalámbrica con la red cableada local, pero **depende de un router** para salir a Internet. | Actúa directamente como la **puerta de enlace (gateway)** a Internet para todos los dispositivos de la red. |
| **Puertos WAN / LAN** | Típicamente tiene **un solo puerto Ethernet (RJ45)** para su enlace ascendente (*uplink*) a un switch o router. | Posee una sección de **puertos LAN** (mini-switch) y un **puerto WAN/Internet** físicamente diferenciado por color o etiqueta. |

---

### 3. Pruebas y características para identificar cuál dispositivo tienes

Para determinar si un equipo físico es un **AP puro** o un **router inalámbrico**, se pueden realizar las siguientes observaciones y pruebas prácticas:

1.  **Inspección de puertos físicos (WAN vs. LAN):**
    *   *Prueba:* Revisa la parte posterior del equipo.
    *   *Resultado:* Si cuenta con un puerto marcado como **WAN** o **Internet** (frecuentemente de distinto color) separado de varios puertos LAN, es un **router inalámbrico**. Si únicamente posee un puerto Ethernet (o varios puertos sin diferenciación WAN/Internet), se trata de un **AP**.
2.  **Asignación de direcciones IP (Servidor DHCP):**
    *   *Prueba:* Conecta un equipo al puerto o a la señal Wi-Fi sin configurar una IP fija.
    *   *Resultado:* Si el dispositivo entrega automáticamente una dirección IP privada (ej. `192.168.1.X` o `10.0.0.X`), el equipo está funcionando como **router**. Si el dispositivo no asigna ninguna dirección IP y queda en un rango automático *Link-Local* (`169.254.X.X`) hasta que lo conectas a la red principal, es un **AP**.
3.  **Identificación de la Puerta de Enlace Predeterminada (Default Gateway):**
    *   *Prueba:* Consulta los detalles de la conexión en tu computadora o ejecuta la prueba de conectividad (`ping`) hacia la puerta de enlace.
    *   *Resultado:* Si la dirección IP a la que accedes para configurar el equipo coincide con la **puerta de enlace predeterminada** que te da salida a Internet, el equipo es el **router**. En un AP, la puerta de enlace apuntará a otro equipo en la red (el router principal), mientras que el AP solo posee una IP de administración en la misma subred.
4.  **Verificación de segmento de red y subredes:**
    *   *Prueba:* Compara la dirección IP de un cliente Wi-Fi con la de una computadora conectada por cable antes del dispositivo.
    *   *Resultado:* Si ambos están exactamente en la misma subred IP (sin traducir direcciones), el equipo opera como puente en **Capa 2 (AP)**. Si el Wi-Fi crea una subred aislada y aplica traducción de direcciones (NAT), es un **router de Capa 3**.

---

📡 Si deseas, podemos repasar los cálculos de presupuesto de enlace (*link budget*) o profundizar en las topologías punto a punto para conectar estos dispositivos en tu red comunitaria.


# T3_2
### Utilizando la aplicación móvil que te recomendaron en la sesión en vivo, identifica qué estándar WiFi está utilizando tu dispositivo móvil, con qué canal, a qué frecuencia y qué protocolo de seguridad tiene configurado?


Para responder a tu consulta, sintetizamos la información contenida en los materiales del estudio de viabilidad y los módulos de redes inalámbricas comunitarias:

---

### 1. Identificación del estándar Wi-Fi (IEEE 802.11a/b/g/n/ac/ax)

Los estándares de redes inalámbricas pertenecen a la familia **IEEE 802.11** (comercialmente denominados **Wi-Fi** por la *Wi-Fi Alliance*). Se identifican tradicionalmente por sufijos o letras (como 802.11b, 802.11a, 802.11g, 802.11n, 802.11ac, 802.11ax) y por sus **generaciones Wi-Fi** (Wi-Fi 4 para 802.11n, Wi-Fi 5 para 802.11ac, Wi-Fi 6/6E para 802.11ax y Wi-Fi 7). 

Cada estándar define las especificaciones técnicas de la conexión: la velocidad máxima de datos, las técnicas de modulación (como 256-QAM), las tecnologías multiusuario (MIMO, MU-MIMO, OFDMA), el ancho de banda del canal y las bandas de frecuencia en las que puede operar.

---

### 2. Relación entre estándar, banda de frecuencia (2.4, 5 y 6 GHz) y canal

*   **Banda de 2.4 GHz:**
    *   **Estándares que la utilizan:** 802.11b, 802.11g, 802.11n (Wi-Fi 4) y 802.11ax (Wi-Fi 6).
    *   **Características:** Brinda mayor alcance y mejor capacidad de penetración a través de paredes y obstáculos. Sin embargo, está muy saturada y sufre interferencias de otros dispositivos electrónicos (como hornos microondas, teléfonos inalámbricos y Bluetooth).
*   **Banda de 5 GHz:**
    *   **Estándares que la utilizan:** 802.11a, 802.11n, 802.11ac (Wi-Fi 5, que opera exclusivamente en 5 GHz) y 802.11ax (Wi-Fi 6).
    *   **Características:** Ofrece mayores velocidades de datos y menor interferencia o congestión. No obstante, sus ondas de radio de alta frecuencia son absorbidas más fácilmente por paredes y muebles, reduciendo la celda de cobertura y requiriendo una línea de visión más despejada.
*   **Banda de 6 GHz:**
    *   **Estándares que la utilizan:** Incorporada por **Wi-Fi 6E** (802.11ax extendido) y **Wi-Fi 7**.
    *   **Características:** Añade un rango de espectro exento de licencia adicional (de 5.925 a 7.125 GHz en regiones como EE. UU.) para ofrecer baja latencia, mayor ancho de banda y menos interferencias en entornos de alta densidad.
*   **Relación con los Canales:**
    *   Cada banda de frecuencia se divide en **canales** (rangos o bloques de frecuencia donde transmiten los dispositivos).
    *   Los estándares más recientes permiten agrupar canales (*channel bonding*) para formar **canales más anchos** (20 MHz, 40 MHz, 80 MHz y hasta 160 MHz) que incrementan la velocidad de transmisión, o subdividir un canal mediante **OFDMA** en subcanales más pequeños para que varios dispositivos transmitan en paralelo.

---

### 3. Canales no superpuestos de la banda de 2.4 GHz

En la banda de 2.4 GHz, los canales de radiofrecuencia están muy próximos y se traslapan entre sí. Para evitar la interferencia destructiva o de canal adyacente/co-canal, se deben seleccionar **canales no superpuestos** (frecuentemente los canales **1, 6 y 11**, separados por 25 MHz de espectro).

---

### 4. Protocolos de seguridad inalámbrica (ordenados del menos al más seguro)

Las fuentes ordenan cronológica y tecnológicamente los protocolos de cifrado de la siguiente manera:

1.  **WEP (Wired Equivalent Privacy - 1997) [El menos seguro]:**
    *   Primer estándar de seguridad inalámbrica. Usa claves de cifrado estáticas (64 o 128 bits) y el algoritmo RC4. Es altamente vulnerable, fácil de descifrar en cuestión de minutos y **ya no se considera seguro**.
2.  **WPA (Wi-Fi Protected Access - 2003):**
    *   Creado para reemplazar a WEP. Incorporó claves dinámicas mediante el protocolo **TKIP** (*Temporal Key Integrity Protocol*), solucionando gran parte de las vulnerabilidades de WEP.
3.  **WPA2 (2004):**
    *   Ofrece un nivel de cifrado y protección sustancialmente más fuerte y robusto para redes modernas.
4.  **WPA3 (2018) [El más seguro]:**
    *   Es el estándar más moderno y seguro citado en el material, ofreciendo las mejoras más avanzadas en cifrado, protección de datos y resistencia contra intromisiones no autorizadas.

> **Orden de seguridad:** **WEP < WPA < WPA2 < WPA3**.

---

### 5. Herramientas y aplicaciones para analizar redes Wi-Fi

Para realizar la evaluación del sitio y solucionar problemas en redes Wi-Fi, el material destaca las siguientes herramientas y aplicaciones:

*   **Dispositivos móviles en campo:** Se recomienda utilizar la función **GPS de los teléfonos móviles** para medir distancias exactas y registrar las coordenadas geográficas de las ubicaciones o torres.
*   **NetStumbler (para Windows):** Es una herramienta WLAN portátil que detecta redes inalámbricas (802.11a/b/g) y muestra datos clave como: **intensidad de la señal (RSSI)**, **nombre de la red (SSID)**, **dirección MAC del punto de acceso (BSSID)**, **canal utilizado**, **velocidad** y si el cifrado/seguridad está activado o desactivado. Se utiliza para verificar configuraciones, detectar interferencias de radio y hallar puntos de acceso no autorizados (*rogue APs*).
*   **Wavemon (para Linux):** Cumple una función equivalente a NetStumbler en entornos Linux para medir la potencia de la señal en visitas de inspección.
*   **Kismet:** Es un monitor de código abierto para la capa de enlace de datos que detecta tanto puntos de acceso como dispositivos cliente conectados, mostrando cómo interactúan y se asocian entre sí.

---

🔍 Si te interesa, podemos resolver algunos ejercicios de cálculo de pérdida en espacio libre (*FSPL*) para comparar el comportamiento de las señales de 2.4 GHz frente a las de 5.8 GHz en distintas distancias.


# T3_3
### Vamos a suponer que acabas de comprar un enrutador inalámbrico. Sugiere al menos dos tareas de configuración para brindar mayor seguridad al dispositivo.

A partir del material sobre protección de redes inalámbricas, el enrutador actúa como la puerta de enlace a Internet y la primera línea de defensa de la red. Para garantizar su seguridad, se recomiendan las siguientes tareas de configuración:

### 1. Tareas de configuración recomendadas y riesgos que evitan

1. **Cambiar la contraseña de administración predeterminada y aplicar políticas de contraseñas seguras:**
   * **En qué consiste:** Sustituir las credenciales de administración establecidas de fábrica por una clave compleja que combine letras mayúsculas, minúsculas, números y símbolos.
   * **Riesgo que evita:** Evita ataques de fuerza bruta y de diccionario en los que los ciberdelincuentes utilizan herramientas automatizadas para probar claves por defecto o sustituciones comunes de caracteres (como usar `p4ssw0rd`) y tomar el control del equipo.

2. **Activar cifrado inalámbrico robusto (WPA2 / WPA3):**
   * **En qué consiste:** Configurar la transmisión inalámbrica utilizando protocolos con claves de cifrado dinámicas como WPA2 o WPA3, descartando estándares obsoletos como WEP.
   * **Riesgo que evita:** Protege la red contra el acceso no autorizado y la interceptación o captura de tráfico (*sniffing*), impidiendo que terceros lean la información privada transmitida por el aire.

3. **Actualizar el firmware y aplicar parches del sistema operativo:**
   * **En qué consiste:** Instalar las últimas versiones del sistema operativo del enrutador y los parches de seguridad proporcionados por el fabricante.
   * **Riesgo que evita:** Elimina vulnerabilidades conocidas del software de servicio (como desbordamientos de búfer) que los atacantes podrían explotar para realizar ataques de denegación de servicio (DoS) o comprometer el dispositivo.

4. **Desactivar la administración remota (administración web desde la WAN):**
   * **En qué consiste:** Deshabilitar la interfaz de gestión orientada a Internet y restringir el acceso administrativo únicamente a conexiones internas o locales mediante listas de control de acceso (ACL).
   * **Riesgo que evita:** Impide que atacantes externos en Internet intenten conectarse a la interfaz de administración del enrutador y realicen secuestros de conexión (*connection hijacking*) o modificaciones no autorizadas.

5. **Desactivar servicios e interfaces no utilizadas:**
   * **En qué consiste:** Apagar las interfaces físicas que no se utilicen y deshabilitar servicios predeterminados secundarios que no sean necesarios (como *bootps* o *Finger*).
   * **Riesgo que evita:** Reduce la superficie de ataque del enrutador, evitando que puertos abiertos o servicios no supervisados y sin actualizar sean aprovechados por intrusos.

6. **Implementar filtrado de entrada y salida (*Ingress/Egress Filtering*):**
   * **En qué consiste:** Configurar el enrutador para verificar las direcciones IP de origen de los paquetes, rechazando paquetes entrantes con direcciones internas e imprevistas y asegurando que solo salgan paquetes con direcciones internas válidas.
   * **Riesgo que evita:** Previene ataques de suplantación de identidad IP (*IP spoofing*) y evita que la propia red interna sea manipulada para originar ataques de denegación de servicio hacia el exterior.

7. **Cambiar el nombre de la red inalámbrica (SSID) de fábrica:**
   * **En qué consiste:** Modificar el identificador del conjunto de servicios (SSID) predeterminado emitido por el equipo.
   * **Riesgo que evita:** Evita que atacantes identifiquen la marca, modelo o proveedor del equipo a través del nombre de fábrica, lo que les facilitaría usar vulnerabilidades específicas del modelo o probar contraseñas predeterminadas.

8. **Configurar el filtrado de direcciones MAC:**
   * **En qué consiste:** Definir una lista de direcciones físicas MAC autorizadas para restringir qué tarjetas de red específicas pueden conectarse.
   * **Riesgo que evita:** Añade un control de acceso adicional en la capa de enlace para evitar que dispositivos no autorizados o desconocidos se conecten a la red local.

9. **Filtrar o restringir el tráfico ICMP y deshabilitar funciones como WPS:**
   * **En qué consiste:** Bloquear o restringir el protocolo ICMP (limitándolo a respuestas de eco o bloqueando mensajes con TTL caducado) y desactivar servicios de emparejamiento automático vulnerables como WPS.
   * **Riesgo que evita:** Previene el mapeo o rastreo de la topología de la red mediante utilidades como *traceroute* y mitiga ataques de inundación de paquetes (*ping floods*) o accesos no autorizados.

---

### Configuraciones más importantes según el material

El material señala que de todas las medidas expuestas, se consideran **fundamentales e imprescindibles** tres pilares principales:

1. **Configurar el enrutador con un cifrado robusto (WPA2/WPA3)**.
2. **Mantener el firmware y el sistema operativo del enrutador parcheados y actualizados**.
3. **Utilizar credenciales de acceso administrativas seguras y restringir las interfaces de administración** (desactivando el acceso web desde Internet).

---

🛡️ Si lo deseas, podemos revisar cómo estructurar las reglas de un cortafuegos (*firewall*) perimetral o profundizar en las buenas prácticas para configurar un conmutador (*switch*) en tu red comunitaria.

# T3_4
### De los tres enfoques utilizados para la solución de problemas en la red: De arriba hacia abajo, de abajo hacia arriba o del medio hacia abajo, ¿cuál prefieres tú y por qué?

En el diagnóstico y resolución de problemas de redes inalámbricas comunitarias, el marco conceptual del modelo OSI se utiliza para aplicar tres metodologías estructuradas:

---

### 1. Enfoque de abajo hacia arriba (*Bottom-Up* / Ascendente)

*   **En qué consiste:** Comienza verificando el correcto funcionamiento de los equipos de radio, cables y componentes físicos de la red, y concluye comprobando la configuración de las aplicaciones del usuario.
*   **Capas del modelo OSI (orden de revisión):** Inicia en la **Capa Física (Capa 1)** y la **Capa de Enlace de Datos (Capa 2)**, pasa a la **Capa de Red (Capa 3)**, luego a la **Capa de Transporte (Capa 4)** y finaliza en las capas superiores: **Sesión (Capa 5)**, **Presentación (Capa 6)** y **Aplicación (Capa 7)**.
*   **Ventaja:** Asegura que la infraestructura física y el enlace de comunicación estén plenamente funcionales antes de invertir tiempo en configuraciones complejas de software.
*   **Desventaja:** Si la falla se debe únicamente a un problema de software o de una aplicación en particular, revisar minuciosamente el cableado, las tarjetas de radio y los conectores resulta lento e ineficiente.
*   **Situación recomendada:** Conviene utilizarlo cuando existe una falla física evidente o una caída generalizada de la red (por ejemplo, si un equipo de radio no es detectado por el sistema, no enciende o cuando se caen simultáneamente todos los servicios y aplicaciones).

---

### 2. Enfoque de arriba hacia abajo (*Top-Down* / Descendente)

*   **En qué consiste:** Inicia comprobando el funcionamiento de las aplicaciones y el software de usuario, para luego ir descendiendo progresivamente hasta verificar los equipos de radio y componentes físicos.
*   **Capas del modelo OSI (orden de revisión):** Comienza en las capas superiores (**Aplicación [Capa 7]**, **Presentación [Capa 6]** y **Sesión [Capa 5]**), desciende a la **Capa de Transporte (Capa 4)**, continúa en la **Capa de Red (Capa 3)** y concluye en la **Capa de Enlace de Datos (Capa 2)** y la **Capa Física (Capa 1)**.
*   **Ventaja:** Permite diagnosticar y resolver rápidamente problemas originados en el software o en la configuración de la interfaz de usuario sin necesidad de manipular ni revisar el hardware.
*   **Desventaja:** Si la causa raíz es una falla en la infraestructura física o de red, revisar los menús de la aplicación u opciones de software hace perder tiempo inútilmente.
*   **Situación recomendada:** Se recomienda cuando el fallo se manifiesta únicamente en un servicio o programa específico (por ejemplo, si una aplicación como Microsoft Outlook o Microsoft Teams agota su tiempo de espera o no inicia sesión, pero el resto de la red navega normalmente).

---

### 3. Enfoque del medio hacia abajo o hacia arriba (*Divide y vencerás* / Intermedio)

*   **En qué consiste:** Inicia en la capa intermedia del modelo (Capa de Red) verificando la conectividad IP inicial hacia el servicio solicitado o la puerta de enlace; según el resultado obtenido, se decide si el diagnóstico debe continuar hacia las capas superiores (hacia arriba) o hacia las inferiores (hacia abajo).
*   **Capas del modelo OSI (orden de revisión):** Inicia directamente en la **Capa de Red (Capa 3)**. Si la prueba de conectividad IP responde con éxito, se asciende a **Transporte (Capa 4)** y **Aplicación/Presentación/Sesión (Capas 5-7)**; si la prueba de conectividad falla, se desciende a **Enlace de Datos (Capa 2)** y **Física (Capa 1)**.
*   **Ventaja:** Es la metodología más rápida y popular, ya que una simple prueba de conectividad (como la ejecución de un comando `ping` al router de borde o al servidor) permite descartar de inmediato la mitad del modelo OSI.
*   **Desventaja:** Con frecuencia ayuda principalmente a identificar o descartar al tramo "culpable" del fallo (determinar si el problema proviene del proveedor de Internet WISP, del servidor de destino o del equipo del usuario) en lugar de reparar la causa raíz sin pruebas adicionales.
*   **Situación recomendada:** Es el método preferido para situaciones generales de resolución de problemas donde no hay claridad previa sobre si la falla es de hardware o de software (por ejemplo, cuando un usuario no puede acceder a un sitio web específico de la red comunitaria).

---

**Fuentes:** *M08_Resolución_de_problemas_en_una_red_inalámbrica.pdf* y *class 4.md*.

---

📋 Podríamos redactar una lista de comprobación (*checklist*) de resolución de problemas orientada a los usuarios no técnicos de tu red comunitaria, para que realicen las verificaciones básicas antes de contactar a los administradores.