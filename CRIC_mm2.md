<div style="text-align:center; font-size:20pt; line-height:1.3;">

UNIVERSIDAD MAYOR DE SAN ANDRÉS<br>FACULTAD DE INGENIERÍA

</div>

![[informe EPRC-12-12-2026_19-40-11.png|150]]

<br>

<div style="text-align:center; font-size:16pt;">

INGENIERÍA ELECTRÓNICA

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

<br>

<div style="text-align:center; font-size:11pt;">

LA PAZ – BOLIVIA

</div>

<div style="page-break-after: always;"></div>

# Tarea 1

### 1. Describe alguna red que conozcas, por ejemplo la red de tu casa, o del lugar donde trabajas o donde estudias. Incluye los dispositivos que la conforman y cómo están conectados.

La red que describo es la de **mi casa**. Su centro es un **router Huawei** del proveedor (Entel), conectado por **fibra óptica**, que integra tres funciones:

- **Terminal óptico (ONT):** recibe la fibra por el puerto **PON** y convierte la luz en señales digitales.
- **Router:** es la puerta de enlace (**192.168.100.1**), asigna direcciones por DHCP y realiza NAT.
- **Punto de acceso:** emite la señal Wi-Fi (IEEE 802.11).

| Dispositivo | Medio de conexión |
| --- | --- |
| PC de escritorio (mía) | Cable Ethernet al router |
| PC de escritorio (de mi hermana) | Cable Ethernet al router |
| TV de la sala | Cable Ethernet al router |
| Teléfonos celulares | Wi-Fi (IEEE 802.11) |

La topología física es en **estrella**: si falla un equipo o cable, los demás siguen funcionando, pero el router es un **punto único de falla**.

![[informe EPRC-12-12-2026_19-04-52.png|320]]

### 2. ¿Conoces alguna organización además de la IEEE que trabaja o desarrolla estándares de Redes o Telecomunicaciones?

- **ISO** (Organización Internacional de Normalización): creó el modelo OSI de 7 capas.
- **IETF** (Internet Engineering Task Force): publica los estándares de Internet mediante documentos RFC, como TCP/IP.
- **UIT / ITU** (Unión Internacional de Telecomunicaciones): organismo de la ONU que emite recomendaciones y coordina la atribución global del espectro.
- **3GPP:** define las especificaciones de las redes móviles (3G, 4G/LTE, 5G).
- **Wi-Fi Alliance:** certifica que los equipos cumplan IEEE 802.11 y sean interoperables.

### 3. Menciona un ejemplo de un estándar que conozcas y otro ejemplo de un protocolo.

Un **estándar** define *qué debe suceder* para que los equipos sean compatibles; un **protocolo** define *cómo se hace* el intercambio de datos.

- **Estándar: IEEE 802.11 (Wi-Fi).** Define las frecuencias (2.4, 5 y 6 GHz), la modulación y el acceso al medio (CSMA/CA) de las redes inalámbricas locales, para que equipos de distintas marcas funcionen entre sí.
- **Protocolo: TCP.** Opera en la capa de transporte y transmite de forma confiable y orientada a conexión: ordena los datos, verifica errores y retransmite lo perdido mediante confirmaciones (ACK).

### 4. ¿Cuáles son las diferencias entre una dirección MAC y una dirección IP?

La **MAC** es como el número de casa grabado en la estructura de un edificio: no cambia. La **IP** es como la dirección postal del residente actual: cambia si se muda a otra red.

| | **MAC** | **IP** |
| --- | --- | --- |
| **Capa** | Enlace de datos (Capa 2) | Red (Capa 3) |
| **Quién la asigna** | El fabricante, grabada en la NIC | La red (DHCP) o configuración manual |
| **Permanencia** | Fija | Variable, según la red |
| **Formato** | 48 bits, hexadecimal (`00-1B-63-84-45-E6`) | IPv4: 32 bits (`192.168.1.10`). IPv6: 128 bits |
| **Alcance** | Local (mismo segmento de red) | Global, permite enrutar entre redes |
| **Uso** | Entregar tramas entre dispositivos adyacentes | Identificar el dispositivo y enrutar paquetes entre redes |

# Tarea 2

### 1. ¿Cuál es la diferencia entre un protocolo orientado a conexión y otro no orientado a conexión? Menciona una ventaja y una desventaja, de uno con relación al otro.

La diferencia está en si se establece o no una conexión antes de enviar los datos:

- **Orientado a conexión:** primero establece una conexión (*handshake*) y luego transmite. Confirma la recepción (**ACK**), controla el flujo, mantiene el orden y retransmite lo que se pierde. Ejemplo: **TCP**.
- **No orientado a conexión:** envía directamente, sin sesión ni confirmación, con **"mejor esfuerzo"** (*best effort*). Si un paquete se pierde o se daña, se descarta. Ejemplo: **UDP** (el protocolo **IP** también funciona sin conexión).

**De TCP en relación con UDP:**

- **Ventaja:** **alta confiabilidad.** Los datos llegan completos, sin errores y en orden.
- **Desventaja:** **mayor sobrecarga y menor velocidad.** La conexión, las confirmaciones y el control de flujo agregan latencia.

![[informe EPRC-12-12-2026_18-58-55.png|500]]

### 2. En tus propias palabras, describe el Espectro Electromagnético. Además, menciona dos tipos de ondas y sus aplicaciones.

Es la clasificación de las ondas electromagnéticas según su **frecuencia**, **longitud de onda** y **energía**, desde las ondas de radio hasta los rayos gamma. A mayor frecuencia, menor longitud de onda y más energía: $\lambda = c/f$.

![[informe EPRC-12-12-2026_18-41-25.png|550]]

*Espectro electromagnético. Fuente: M05_Radiofísica.pdf, diapositiva 6.*

1. **Ondas de radio:** viajan grandes distancias y se usan en radiodifusión AM y FM, telefonía móvil (700 MHz, 850 MHz, 1800 MHz o 3.5 GHz) y enlaces de redes inalámbricas comunitarias. La información se transporta modulando la amplitud, frecuencia o fase.
2. **Microondas:** se usan en redes inalámbricas locales (**Wi-Fi**: 2.4, 5 y 6 GHz), enlaces satelitales y enlaces punto a punto y punto a multipunto. Los hornos microondas trabajan cerca de 2.4 GHz, por eso pueden interferir con el Wi-Fi.

### 3. Entre los fenómenos que hemos estudiado: absorción, reflexión, difracción y refracción, ¿cuál consideras que puede ayudar mejor a la propagación de las señales y por qué, o en qué circunstancia?

**La difracción**, porque permite que la señal llegue a lugares **sin línea de vista directa** (NLOS). Un cerro o un edificio bloquearía por completo una onda que viaja en línea recta, pero por difracción la onda se curva en los bordes y alcanza al receptor que está detrás.

![[informe EPRC-12-12-2026_19-17-24.png|450]]

*La señal rodea el cerro y llega al receptor sin línea de vista. Fuente: M05_Radiofísica.pdf, diapositiva 19.*

**Circunstancias en las que más ayuda:**

- Con **frecuencias bajas** (mayor longitud de onda), que rodean mejor los obstáculos. Por eso TVWS llega a zonas con relieve.
- Cuando hay **bordes o crestas** en el camino, que generan nuevos frentes de onda detrás del obstáculo.

### 4. Si tienes un enlace que usa una frecuencia de 5.8 GHz, entre dos puntos situados a 80 kilómetros. ¿Cuál será la pérdida en el espacio libre (FSL)?

Con $d$ en km, $f$ en MHz y $K = 32.4$:

$$FSL = 20\log_{10}(d) + 20\log_{10}(f) + K$$

$$FSL = 20\log_{10}(80) + 20\log_{10}(5800) + 32.4 = 38.06 + 75.27 + 32.4$$

**FSL ≈ 145.7 dB**

# Tarea 3

### 1. Investiga en la red de tu casa o en otro lugar, donde te conectas a una red inalámbrica, si el dispositivo es un punto de acceso inalámbrico (AP) o un router inalámbrico, y explica ¿cómo te diste cuenta?

El equipo que entrega Internet y Wi-Fi en mi casa (un Huawei del proveedor, Entel) es un **router inalámbrico** y no un punto de acceso (AP). Un AP trabaja en la Capa 2 y solo conecta la red cableada con la inalámbrica, mientras que un router trabaja en la Capa 3, conecta redes distintas y entrega el acceso a Internet. Me di cuenta por estas cuatro comprobaciones:

1. **Puertos físicos:** el cable de fibra óptica llega a un puerto marcado como **PON**, que es la entrada del proveedor (equivale al puerto WAN), y además tiene puertos LAN separados para los equipos de la casa. Un AP normalmente solo tiene un puerto Ethernet para enlazarse con un router.
2. **Puerta de enlace:** con el comando `ipconfig` en mi PC vi que la puerta de enlace predeterminada es **192.168.100.1**, la misma dirección del equipo (WiFiman la muestra como "portal"). Es decir, toda la red sale a Internet a través de él; en un AP, la puerta de enlace sería otro dispositivo.
3. **DHCP:** mi PC (192.168.100.10) y mi celular (192.168.100.7) recibieron su dirección IP automáticamente, ambos en la red 192.168.100.0/24. Esto indica que el equipo tiene un servidor DHCP, una función típica de un router.
4. **NAT:** los dispositivos de mi casa usan direcciones IP privadas, pero salen a Internet con una **IP pública** del proveedor, que WiFiman muestra por separado. Esa traducción de direcciones la realiza el router.

**Conclusión:** es un router inalámbrico que integra la conexión de fibra del proveedor y un punto de acceso Wi-Fi.
### 2. Utilizando la aplicación móvil que te recomendaron en la sesión en vivo, identifica qué estándar WiFi está utilizando tu dispositivo móvil, con qué canal, a qué frecuencia y qué protocolo de seguridad tiene configurado.

Usé **WiFiman** en mi celular (Realme 11 5G):

| Dato | Resultado |
| --- | --- |
| **Estándar WiFi** | Wi-Fi 5 (IEEE 802.11ac) |
| **Canal** | 149 |
| **Frecuencia** | 5 GHz (5745 MHz) |
| **Seguridad** | WPA/WPA2-Personal |

La banda de 5 GHz ofrece más velocidad y menos interferencia que la de 2.4 GHz, aunque las paredes la debilitan más. La prueba dio **-72 dBm**, **41.1 Mbps** de bajada, **9.1 Mbps** de subida y 88 ms de latencia. **WPA/WPA2** admite equipos antiguos, pero conviene dejar solo WPA2 o usar WPA3.

### 3. Vamos a suponer que acabas de comprar un enrutador inalámbrico. Sugiere al menos dos tareas de configuración para brindar mayor seguridad al dispositivo.

1. **Cambiar la contraseña de administración de fábrica** por una robusta, para que nadie tome el control del equipo probando la clave por defecto.
2. **Activar el cifrado WPA2 o WPA3** (nunca WEP) con una clave segura, para evitar conexiones no autorizadas y la captura del tráfico.
3. **Actualizar el firmware**, porque los parches corrigen vulnerabilidades conocidas.

Además: desactivar la administración remota y WPS, y cambiar el SSID de fábrica.

### 4. De los tres enfoques utilizados para la solución de problemas en la red: de arriba hacia abajo, de abajo hacia arriba o del medio hacia abajo, ¿cuál prefieres tú y por qué?

Prefiero el enfoque **del medio hacia abajo** (*divide y vencerás*): empiezo en la **Capa 3** del modelo OSI con un `ping`.

![[informe EPRC-12-12-2026_18-47-02.png|500]]

- Si el `ping` **responde**, el problema está en las capas superiores y sigo **hacia arriba**.
- Si el `ping` **falla**, está en las capas inferiores (enlace o física) y sigo **hacia abajo**.

**Por qué:** con una sola prueba descarto la mitad del modelo OSI, sin suponer de antemano si la falla es de hardware o de software. Por ejemplo, si una página no abre, hago `ping` a 192.168.100.1: si responde, mi red local está bien; si no, reviso Wi-Fi, cable y router. Después hacen falta más pruebas para hallar la causa exacta.

# Tarea 4

### 1. Después de conocer el Estudio de Viabilidad, ¿hay algún componente o idea que recomendarías incluir en este estudio?

Recomendaría una **proyección financiera a 3-5 años con un fondo de reserva para renovar equipos**. El estudio llega solo a 24 meses; los equipos de intemperie se dañan con el tiempo, y si la tarifa solo cubre la operación, al terminar el subsidio no habrá dinero para reemplazarlos.

Propondría:

- Ampliar la proyección a **3-5 años**, considerando la inflación.
- Incluir en la tarifa una **amortización** de los equipos.
- Crear un **fondo de reserva obligatorio**.

### 2. Habiendo aprendido a calcular el Presupuesto de Enlace en una conexión punto a punto. ¿Cuál de los elementos incluidos en el análisis serían marginales o inexistentes en las redes inalámbricas modernas que utilizan equipos como Ubiquiti o Mikrotik?

Como la radio y la antena vienen integradas:

1. **Pérdidas en el cable coaxial de RF:** no hay; el cable de la torre es Ethernet con PoE.
2. **Pérdidas en conectores y pigtails:** la ruta de la señal es interna y sellada.
3. **Amplificadores externos:** la radio ya incorpora el suyo.

![[informe EPRC-12-12-2026_18-51-17.png|500]]

*Enlace clásico con cable entre equipo y antena, que no existe en equipos integrados. Fuente: M10_Presupuesto_de_enlace.pdf, diapositiva 3.*

### 3. En el marco del plan de implementación, menciona dos ejemplos que podrían poner en riesgo el éxito del proyecto, pese a que el estudio de viabilidad hubiera logrado resultados positivos y favorables.

**1. Falta de apropiación y conflictos político-sociales.** Si la comunidad percibe la red como impuesta o ligada a un grupo, no la adopta ni paga, y los equipos quedan expuestos a sabotaje o remoción. El material cita los antiguos telecentros estatales, abandonados por no consultar a la comunidad.

*Mitigación:* reuniones públicas transparentes, prueba de consenso, grupo impulsor diverso y gobernanza clara.

**2. Falta de sostenibilidad para reemplazar equipos.** La red puede funcionar al inicio con subsidios, pero si las tarifas solo cubren la operación, la primera falla grave de hardware la detiene.

*Mitigación:* fondo de reserva obligatorio, amortización mensual, garantías del proveedor e ingresos diversificados.
