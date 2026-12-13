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

### 1. Describe alguna red que conozcas. Incluye los dispositivos que la conforman y cómo están conectados.

Describo la red de **mi casa**. Su centro es un **router Huawei** del proveedor (Entel), conectado por **fibra óptica**, que funciona como terminal óptico (ONT), router (DHCP y NAT, puerta de enlace 192.168.100.1) y punto de acceso Wi-Fi.

| Dispositivo | Conexión |
| --- | --- |
| Mi PC y la PC de mi hermana | Cable Ethernet |
| TV de la sala | Cable Ethernet |
| Teléfonos celulares | Wi-Fi (IEEE 802.11) |

La topología es en **estrella**: si falla un equipo, los demás siguen funcionando, pero el router es un **punto único de falla**.

![[informe EPRC-12-12-2026_19-04-52.png|320]]

### 2. ¿Conoces alguna organización además de la IEEE que desarrolla estándares de redes o telecomunicaciones?

- **ISO:** creó el modelo OSI de 7 capas.
- **IETF:** publica los estándares de Internet (RFC).
- **UIT:** emite recomendaciones y coordina el espectro a nivel mundial.
- **3GPP:** especifica las redes móviles.
- **Wi-Fi Alliance:** certifica la interoperabilidad de equipos IEEE 802.11.

### 3. Menciona un ejemplo de un estándar y otro de un protocolo.

- **Estándar: IEEE 802.11 (Wi-Fi).** Define frecuencias, modulación y acceso al medio, para que equipos de distintas marcas funcionen entre sí.
- **Protocolo: TCP.** Transmite datos de forma confiable: establece la sesión, ordena los segmentos y retransmite lo perdido.

### 4. ¿Cuáles son las diferencias entre una dirección MAC y una dirección IP?

| | MAC | IP |
| --- | --- | --- |
| Capa | Enlace de datos (2) | Red (3) |
| Quién la asigna | El fabricante | DHCP o configuración manual |
| Permanencia | Fija | Cambia según la red |
| Formato | 48 bits | 32 bits (IPv4) o 128 bits (IPv6) |
| Uso | Entregar tramas en la red local | Identificar y enrutar entre redes |

# Tarea 2

### 1. ¿Cuál es la diferencia entre un protocolo orientado a conexión y otro no orientado a conexión? Menciona una ventaja y una desventaja.

El **orientado a conexión** (TCP) establece una sesión antes de enviar, confirma la recepción y retransmite lo perdido. El **no orientado a conexión** (UDP) envía directamente, con "mejor esfuerzo" y sin confirmación.

- **Ventaja de TCP:** los datos llegan completos y en orden.
- **Desventaja de TCP:** más sobrecarga y latencia que UDP.

### 2. Describe el espectro electromagnético y menciona dos tipos de ondas y sus aplicaciones.

Es la clasificación de las ondas electromagnéticas según su **frecuencia**, **longitud de onda** y **energía**, desde las ondas de radio hasta los rayos gamma. A mayor frecuencia, menor longitud de onda: $\lambda = c/f$.

![[informe EPRC-12-12-2026_18-41-25.png|550]]

*Espectro electromagnético. Fuente: M05_Radiofísica.pdf, diapositiva 6.*

- **Ondas de radio:** radiodifusión AM y FM y telefonía móvil.
- **Microondas:** Wi-Fi (2.4, 5 y 6 GHz), enlaces satelitales y punto a punto.

### 3. Entre absorción, reflexión, difracción y refracción, ¿cuál puede ayudar mejor a la propagación y en qué circunstancia?

**La difracción**, porque permite que la señal rodee cerros o edificios y llegue a puntos **sin línea de vista**. Ayuda más con frecuencias bajas y cuando hay bordes o crestas en el camino.

![[informe EPRC-12-12-2026_19-17-24.png|450]]

*La señal rodea el cerro por difracción. Fuente: M05_Radiofísica.pdf, diapositiva 19.*

### 4. ¿Cuál será la pérdida en el espacio libre (FSL) de un enlace de 5.8 GHz a 80 km?

Con $d$ en km, $f$ en MHz y $K = 32.4$:

$$FSL = 20\log_{10}(d) + 20\log_{10}(f) + K$$

$$FSL = 20\log_{10}(80) + 20\log_{10}(5800) + 32.4 = 38.06 + 75.27 + 32.4$$

**FSL ≈ 145.7 dB**

# Tarea 3

### 1. ¿El dispositivo de tu red inalámbrica es un AP o un router? ¿Cómo te diste cuenta?

Es un **router inalámbrico**. Me di cuenta porque:

1. Tiene un puerto **PON** para el proveedor y puertos LAN separados.
2. `ipconfig` muestra que es la puerta de enlace (**192.168.100.1**).
3. Asigna las direcciones IP por **DHCP**.
4. Hace **NAT**: los equipos usan IP privadas y salen con una IP pública.

### 2. ¿Qué estándar Wi-Fi, canal, frecuencia y seguridad usa tu dispositivo móvil?

Lo consulté con **WiFiman** en mi celular (Realme 11 5G):

| Dato | Resultado |
| --- | --- |
| Estándar | Wi-Fi 5 (IEEE 802.11ac) |
| Canal | 149 |
| Frecuencia | 5 GHz (5745 MHz) |
| Seguridad | WPA/WPA2-Personal |

La señal fue de -72 dBm, con 41.1 Mbps de bajada y 9.1 Mbps de subida. Convendría dejar solo WPA2 o WPA3.

### 3. Sugiere al menos dos tareas de configuración para dar mayor seguridad a un router nuevo.

1. **Cambiar la contraseña de administración** de fábrica, para que nadie tome el control del equipo.
2. **Activar WPA2 o WPA3** con una clave segura, para impedir accesos no autorizados.
3. **Actualizar el firmware**, para corregir vulnerabilidades conocidas.

### 4. ¿Qué enfoque de solución de problemas prefieres y por qué?

**Del medio hacia abajo.** Empiezo en la capa 3 con un `ping`: si responde, sigo hacia las capas superiores; si falla, hacia las inferiores. Así descarto la mitad del modelo OSI con una sola prueba.

# Tarea 4

### 1. ¿Qué componente recomendarías incluir en el estudio de viabilidad?

Una **proyección financiera a 3-5 años con un fondo de reserva** para renovar equipos. El estudio llega solo a 24 meses, y los equipos de exterior pueden dañarse cuando ya no haya subvenciones.

### 2. ¿Qué elementos del presupuesto de enlace son marginales o inexistentes en equipos Ubiquiti o MikroTik?

Como la radio y la antena vienen integradas:

- **Pérdidas en cable coaxial:** no hay; el cable de la torre es Ethernet con PoE.
- **Pérdidas en conectores y pigtails:** la ruta de la señal es interna.
- **Amplificadores externos:** la radio ya incluye el suyo.

![[informe EPRC-12-12-2026_18-51-17.png|500]]

*Enlace clásico con cable entre equipo y antena, que no existe en equipos integrados. Fuente: M10_Presupuesto_de_enlace.pdf, diapositiva 3.*

### 3. Menciona dos ejemplos que podrían poner en riesgo el proyecto pese a un estudio de viabilidad favorable.

1. **Falta de apropiación y conflictos sociales:** si la comunidad lo siente impuesto o ligado a un grupo, no paga ni cuida la red. *Mitigación:* consultarla desde el inicio y definir una gobernanza clara.
2. **Falta de dinero para reponer equipos:** si las tarifas solo cubren la operación, una falla grave detiene la red. *Mitigación:* fondo de reserva obligatorio.
