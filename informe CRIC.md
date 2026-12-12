<div style="text-align:center; font-size:20pt; line-height:1.3;">

UNIVERSIDAD MAYOR DE SAN ANDRES<br>FACULTAD DE INGENIERIA

</div>

![[informe CRIC-12-12-2026_19-40-11.png]]

<br>

<div style="text-align:center; font-size:16pt;">

INGENIERIA ELECTRÓNICA

</div>

<div style="text-align:center; font-size:24pt; font-weight:bold; line-height:1.3;">

Construyendo Redes<br>Inalámbricas Comunitarias

</div>

<br>

<div style="text-align:center; font-size:14pt;">

Materia: Redes de Computadoras<br>Sigla: ETN 1050

</div>

<br>

<div style="font-size:13pt; line-height:2;">

**Estudiante:** Mijahel Alexander Ruelas Machicado<br>
**Fecha:** 13 de diciembre de 2026

</div>

<br><br>

<div style="text-align:center; font-size:11pt;">

LA PAZ – BOLIVIA

</div>

<div style="page-break-after: always;"></div>

# Tarea 1
## 1. Describe alguna red que conozcas, por ejemplo la red de tu casa, o del lugar donde trabajas o donde estudias. Incluye los dispositivos que la conforman y cómo están conectados.

---

La red que describo es la de **mi casa**. Está formada por un solo dispositivo central, un **router Huawei** entregado por el proveedor de Internet (ISP, Entel), conectado por **fibra óptica**, que integra tres funciones:

- **Módem / terminal óptico (ONT):** recibe la fibra óptica del ISP por su puerto **PON** y convierte las señales de luz en señales digitales utilizables por la red.
- **Router:** actúa como puerta de enlace (*gateway*) hacia Internet, asigna direcciones IP a los dispositivos mediante DHCP y realiza NAT. La red interna es la **192.168.100.0/24** y la puerta de enlace es **192.168.100.1**.
- **Punto de acceso (AP):** emite la señal Wi-Fi (IEEE 802.11) que cubre toda la casa.

**Dispositivos conectados y cómo se conectan:**

| Dispositivo                      | Medio de conexión                |
| -------------------------------- | -------------------------------- |
| PC de escritorio (mía)           | Cable Ethernet al router         |
| PC de escritorio (de mi hermana) | Cable Ethernet al router         |
| TV de la sala                    | Cable Ethernet al router         |
| Teléfonos celulares              | Inalámbrica, Wi-Fi (IEEE 802.11) |

**Cómo está organizada:** el cable de **fibra óptica** del ISP llega únicamente al router Huawei, por su puerto PON. Desde ahí, los tres equipos fijos (mi PC, la PC de mi hermana y la TV de la sala) se conectan por **cable Ethernet (UTP)** a los puertos LAN del router, que ofrece estabilidad y velocidad en distancias cortas, y los celulares se conectan por **Wi-Fi en modo infraestructura**, coordinados por el punto de acceso del propio router.

**Topología:** física en **estrella**, porque todos los dispositivos se conectan directamente a un nodo central (el router). Su ventaja es que si un equipo o cable falla, los demás siguen funcionando. Su desventaja es que el router es un **punto único de falla**: si se cae, toda la red queda sin servicio.

![[informe CRIC bk-12-12-2026_18-55-07.png|500]]

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>

# Tarea 2

## 1. ¿Cuál es la diferencia entre un protocolo orientado a conexión y otro no orientado a conexión?. Menciona una ventaja y una desventaja, de uno con relación al otro.

---

La diferencia está en si se establece o no una conexión antes de enviar los datos:

- **Protocolo orientado a conexión:** primero establece una conexión entre emisor y receptor (*handshake*) y recién después transmite. Durante la comunicación confirma la recepción con mensajes de acuse (**ACK**), controla el flujo, mantiene el orden de los datos, verifica errores y retransmite lo que se pierde. Ejemplo: **TCP**.
- **Protocolo no orientado a conexión:** envía los datos directamente, sin sesión previa y sin esperar confirmación, bajo el principio de **"mejor esfuerzo"** (*best effort*). No reordena ni retransmite: si un paquete se pierde o se daña, simplemente se descarta. Ejemplo: **UDP** (el protocolo **IP** de la capa de red también funciona sin conexión).

**Ventaja y desventaja (de TCP en relación con UDP):**

- **Ventaja:** **alta confiabilidad.** Los datos llegan completos, sin errores y en el orden correcto.
- **Desventaja:** **mayor sobrecarga y menor velocidad.** Establecer la conexión, enviar confirmaciones y controlar el flujo agrega latencia. UDP, en cambio, es más rápido y ligero, pero no garantiza la entrega.

![[informe CRIC bk-12-12-2026_18-58-55.png]]


## 2. En tus propias palabras, describe el Espectro Electromagnético. Además, menciona dos tipos de ondas y sus aplicaciones.

---

El **espectro electromagnético** es la escala que clasifica todas las ondas electromagnéticas según su **frecuencia**, su **longitud de onda** y su **energía**. Se ordena como una regla: a un extremo están las ondas de **mayor longitud de onda y menor frecuencia** (ondas de radio) y, a medida que se avanza, las ondas se vuelven más cortas, de mayor frecuencia y más energéticas: microondas, infrarrojo, luz visible, ultravioleta, rayos X y rayos gamma.

![[informe CRIC bk-12-12-2026_18-41-25.png]]

*Espectro electromagnético: de izquierda a derecha aumentan la frecuencia y la energía, y disminuye la longitud de onda. Fuente: M05_Radiofísica.pdf, diapositiva 6.*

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

![[informe CRIC-12-12-2026_19-17-24.png]]

*Difracción: la señal rodea el cerro y llega al receptor sin línea de vista directa. Fuente: M05_Radiofísica.pdf, diapositiva 19.*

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

<div style="page-break-after: always;"></div>

# Tarea 3

## 1. Investiga en la red de tu casa o en otro lugar, donde te conectas a una red inalámbrica, si el dispositivo es un punto de acceso inalámbrico (AP) o un router inalámbrico, y explica ¿cómo te diste cuenta?.

---

El equipo que entrega Internet y WiFi en mi casa es un **router inalámbrico** (un equipo Huawei del proveedor de Internet, Entel) y no un punto de acceso (AP). Un AP trabaja en la Capa 2 y solo conecta la red cableada con la inalámbrica, mientras que un router trabaja en la Capa 3, conecta redes distintas y entrega el acceso a Internet. Me di cuenta por estas cuatro comprobaciones:

1. **Puertos físicos:** al equipo llega un cable amarillo (fibra óptica) por un puerto marcado como **PON**, que es la entrada del proveedor (equivale al puerto WAN), y además tiene puertos LAN separados para los equipos de la casa. Un AP normalmente solo tiene un puerto Ethernet de enlace hacia un router.
2. **Puerta de enlace:** con el comando `ipconfig` en mi PC, la puerta de enlace predeterminada es **192.168.100.1**, que es la misma dirección del equipo (la aplicación WiFiman también la muestra como "portal"). Es decir, el equipo es la salida de toda la red hacia Internet. En un AP, la puerta de enlace sería otro dispositivo.
3. **DHCP:** mi PC (192.168.100.10) y mi celular (192.168.100.7) recibieron su dirección IP automáticamente, ambos en la misma red 192.168.100.0/24. Eso indica que el equipo tiene un servidor DHCP, función propia de un router y no de un AP.
4. **NAT:** los dispositivos de mi casa usan direcciones IP privadas (192.168.100.x), pero hacia Internet salen con una **IP pública del proveedor**, que WiFiman muestra por separado. Esa traducción de direcciones (NAT) solo la hace un router.

**Conclusión:** es un **router inalámbrico** que integra la conexión de fibra del proveedor y un punto de acceso WiFi.

## 2. Utilizando la aplicación móvil que te recomendaron en la sesión en vivo, identifica qué estándar WiFi está utilizando tu dispositivo móvil, con qué canal, a qué frecuencia y qué protocolo de seguridad tiene configurado?

---

Usé la aplicación **WiFiman** en mi celular (Realme 11 5G) conectado al WiFi de mi casa. Estos son los datos que mostró sobre mi conexión:

| Dato | Resultado |
|---|---|
| **Estándar WiFi** | Wi-Fi 5 (IEEE 802.11ac) |
| **Canal** | 149 |
| **Frecuencia** | 5 GHz (el canal 149 corresponde a 5745 MHz) |
| **Seguridad** | WPA/WPA2-Personal |

Los datos son coherentes entre sí: el estándar 802.11ac opera exclusivamente en la banda de 5 GHz, y el canal 149 pertenece a esa banda. Esta banda ofrece mayor velocidad y menos interferencia que la de 2.4 GHz, aunque la señal se debilita más con paredes y muebles. En la prueba obtuve una señal de **-72 dBm**, una velocidad de **41.1 Mbps de bajada y 9.1 Mbps de subida**, y una latencia de 88 ms.

Sobre la seguridad, **WPA/WPA2-Personal** significa que la red acepta ambos protocolos por compatibilidad con equipos antiguos. WPA2 es mucho más robusto que WPA (que usa TKIP), por lo que lo recomendable sería configurar el router solo en WPA2 o, mejor aún, en WPA3 si los equipos lo permiten.



## 3. Vamos a suponer que acabas de comprar un enrutador inalámbrico. Sugiere al menos dos tareas de configuración para brindar mayor seguridad al dispositivo.

---

Un enrutador es la puerta de enlace de la red y su primera línea de defensa, por eso lo primero que haría al configurarlo es lo siguiente:

1. **Cambiar la contraseña de administración que viene de fábrica** por una clave robusta (mayúsculas, minúsculas, números y símbolos). Con la clave por defecto, cualquiera que la conozca o la pruebe por fuerza bruta o diccionario podría entrar a la configuración y tomar el control del equipo.
2. **Activar el cifrado inalámbrico WPA2 o WPA3** (nunca WEP) con una contraseña WiFi segura. Así se evita que personas no autorizadas se conecten a la red o capturen el tráfico que viaja por el aire.
3. **Actualizar el firmware** del enrutador a la última versión. Los parches corrigen vulnerabilidades conocidas que un atacante podría aprovechar para tomar el control del equipo o dejarlo fuera de servicio.

Como medidas adicionales, desactivar la administración remota desde Internet, cambiar el nombre de red (SSID) de fábrica y desactivar WPS.

## 4. De los tres enfoques utilizados para la solución de problemas en la red: De arriba hacia abajo, de abajo hacia arriba o del medio hacia abajo, ¿cuál prefieres tú y por qué?

---

Prefiero el enfoque **del medio hacia abajo** (*divide y vencerás*). Consiste en empezar por la capa intermedia del modelo OSI, la **Capa 3 (Red)**, con una prueba de conectividad como un `ping`.

![[informe CRIC bk-12-12-2026_18-47-02.png]]

<div style="page-break-after: always;"></div>

 Según el resultado se decide hacia dónde seguir:

- Si el `ping` **responde**, la conectividad IP funciona y el problema está en las capas superiores (transporte, sesión, presentación o aplicación), así que se sigue **hacia arriba**.
- Si el `ping` **falla**, el problema está en las capas inferiores (enlace de datos o física: WiFi, cables, equipos), así que se sigue **hacia abajo**.

**Por qué lo prefiero:** porque con una sola prueba se descarta la mitad del modelo OSI, lo que lo hace el método más rápido cuando no se sabe de antemano si la falla es de hardware o de software. Los otros dos enfoques parten de un supuesto: el de abajo hacia arriba revisa primero cables y equipos aunque el problema sea una aplicación, y el de arriba hacia abajo revisa primero el software aunque el problema sea físico, y en ambos se puede perder tiempo.

**Ejemplo en mi casa:** si una página no abre, hago `ping` a la puerta de enlace (192.168.100.1). Si responde, mi red local está bien y busco el problema más allá (Internet, DNS o el sitio). Si no responde, reviso la conexión WiFi, el cable y el router.

**Limitación:** este enfoque ayuda a ubicar el tramo donde está la falla, pero después hay que hacer pruebas adicionales para encontrar y reparar la causa exacta.

<div style="page-break-after: always;"></div>

# Tarea 4

## 1. Después de conocer el Estudio de Viabilidad, ¿Hay algún componente o idea que recomendarías incluir en este estudio?

---

Recomendaría incluir una **proyección financiera a 3-5 años con un fondo de reserva para la renovación de equipos**.

El estudio de viabilidad analiza los ingresos y egresos (CAPEX y OPEX) solo hasta los 24 meses. En ese período la red puede funcionar con subvenciones o donaciones para comprar los equipos. Sin embargo, los equipos instalados a la intemperie (radios, fuentes de poder, baterías) tienen una vida útil limitada y pueden dañarse por descargas eléctricas o por el clima. Si la tarifa solo cubre los gastos de operación, cuando se acabe el subsidio y falle un equipo importante no habrá dinero para reemplazarlo y la red podría dejar de funcionar.

Por eso propondría:

- **Ampliar el horizonte de proyección** a 3-5 años, considerando también la inflación.
- **Incluir en la tarifa mensual una partida de amortización** de los equipos.
- **Crear un fondo de reserva obligatorio** para reponer equipos dañados o desgastados.

De esta forma, el proyecto sería sostenible más allá del período inicial y no dependería únicamente de subvenciones externas.

## 2. Habiendo aprendido a calcular el Presupuesto de Enlace en una conexión punto a punto. ¿Cuál de los elementos incluidos en el análisis, serían marginales o inexistentes en las redes inalámbricas modernas que utilizan equipos como Ubiquiti o Mikrotik?

---

En los equipos modernos como Ubiquiti (LiteBeam, PowerBeam, NanoStation) o MikroTik (LHG, SXT), la radio y la antena vienen integradas en una sola unidad. Por eso, los siguientes elementos del presupuesto de enlace son **marginales o inexistentes**:

1. **Pérdidas en el cable coaxial de RF:** la radio está conectada directamente a la antena dentro del mismo equipo, así que no hay metros de cable coaxial. El cable que baja de la torre es un cable de red Ethernet con alimentación PoE, que lleva datos y corriente, no señal de radiofrecuencia.
2. **Pérdidas en conectores y pigtails:** la ruta de la señal es interna y sellada. El único conector externo es el puerto RJ45 de datos, por lo que desaparece la pérdida de 0.25 a 0.5 dB por conector y de cerca de 1 dB por pararrayos de RF.
3. **Amplificadores externos:** la radio ya incorpora su propio amplificador, así que no se necesitan amplificadores externos (que además agregan ruido y pueden superar los límites legales de potencia).

![[informe CRIC bk-12-12-2026_18-51-17.png]]

*Esquema clásico de un enlace: hay un cable entre el equipo y la antena. En equipos integrados (Ubiquiti, MikroTik) ese cable no existe, por eso sus pérdidas desaparecen. Fuente: M10_Presupuesto_de_enlace.pdf, diapositiva 3.*


**Siguen siendo necesarios** en el cálculo: la potencia de transmisión, la ganancia de las antenas, la pérdida en el espacio libre (FSL), las pérdidas por obstáculos, la sensibilidad del receptor y el margen de enlace, porque dependen de la física del enlace y no del tipo de equipo.

Esto aplica a equipos **integrados**. Si se usa una radio con antena externa, los cables, pigtails y conectores sí deben incluirse en el cálculo.

## 3. En el marco del plan de implementación, menciona dos ejemplos que podrían poner en riesgo el éxito del proyecto, pese a que el estudio de viabilidad hubiera logrado resultados positivos y favorables para la ejecución del proyecto.

---

Un estudio de viabilidad favorable valida las condiciones iniciales (línea de vista, costos y ingresos proyectados), pero no garantiza el éxito durante la ejecución. Dos ejemplos de riesgos son:

**1. Falta de apropiación de la comunidad y conflictos político-sociales**

Aunque el proyecto sea técnica y financieramente viable, si la comunidad lo percibe como algo impuesto desde afuera, o si se asocia con un grupo político o un líder en particular, los usuarios no lo adoptan ni pagan las cuotas, y la infraestructura queda expuesta a rechazo, sabotaje o remoción de los equipos. El material cita el caso de los antiguos telecentros estatales, que fueron abandonados por no consultar a la comunidad desde el inicio.

*Mitigación:* realizar reuniones públicas transparentes desde la etapa inicial, someter las decisiones a una prueba de consenso, diversificar al grupo impulsor y establecer una estructura de gobernanza clara. También se puede involucrar a los miembros de la comunidad en la instalación y en el uso de espacios para los nodos, para que sientan la red como propia.

<div style="page-break-after: always;"></div>

**2. Falta de sostenibilidad financiera para reemplazar equipos**

El estudio proyecta ingresos y gastos a 24 meses. En ese período la red puede funcionar con donaciones o subsidios, pero los equipos de exterior se desgastan o se dañan con el tiempo. Si las tarifas solo cubren los gastos de operación y no se ahorró para reponer equipos, la red colapsa en la primera falla grave de hardware por falta de dinero, aunque el estudio inicial haya sido positivo.

*Mitigación:* diseñar un plan financiero con márgenes por encima del punto de equilibrio para formar un fondo de reserva obligatorio, incluir una partida mensual de amortización de equipos, exigir garantías y acuerdos de nivel de servicio (SLA) a los proveedores, y diversificar los ingresos (por ejemplo, cobrar a empresas locales para subsidiar el acceso público).



