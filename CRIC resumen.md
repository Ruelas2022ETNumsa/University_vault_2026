# Construyendo Redes Inalámbricas Comunitarias — Resumen

# Tarea 1

**1. Una red que conozco**
La de mi casa: un router Huawei (ONT, router y punto de acceso) conectado por fibra óptica a Entel. Dos PC y la TV van por cable Ethernet y los celulares por Wi-Fi. Topología en estrella; el router es el punto único de falla.

**2. Organizaciones de estándares además del IEEE**
ISO, IETF, UIT, 3GPP y Wi-Fi Alliance (certifica equipos IEEE 802.11).

**3. Un estándar y un protocolo**
- **Estándar:** IEEE 802.11 (Wi-Fi).
- **Protocolo:** TCP.

**4. MAC vs. IP**

| | MAC | IP |
|---|---|---|
| Capa | 2 | 3 |
| Asignación | Fabricante | DHCP o manual |
| Permanencia | Fija | Variable |
| Tamaño | 48 bits | 32 bits (IPv4), 128 bits (IPv6) |
| Alcance | Local | Entre redes |

# Tarea 2

**1. Protocolo con y sin conexión**
- **Con conexión (TCP):** establece sesión, confirma y retransmite.
- **Sin conexión (UDP):** envía sin sesión ni confirmación.
- **Ventaja de TCP:** confiabilidad. **Desventaja:** más lento y con más sobrecarga.

**2. Espectro electromagnético**
Clasificación de las ondas electromagnéticas según frecuencia, longitud de onda y energía ($\lambda = c/f$).
- **Ondas de radio:** radio AM/FM y telefonía móvil.
- **Microondas:** Wi-Fi, enlaces satelitales y punto a punto.

**3. Fenómeno que más ayuda a la propagación**
La difracción: permite rodear obstáculos sin línea de vista, sobre todo en frecuencias bajas.

**4. FSL a 5.8 GHz y 80 km**
$$FSL = 20\log_{10}(80) + 20\log_{10}(5800) + 32.4 = 145.73\ dB$$

# Tarea 3

**1. ¿AP o router?**
Router inalámbrico: tiene puerto PON y puertos LAN, es la puerta de enlace (192.168.100.1), asigna IP por DHCP y hace NAT.

**2. Datos de la conexión (WiFiman)**
- **Estándar:** Wi-Fi 5 (802.11ac).
- **Canal:** 149.
- **Frecuencia:** 5 GHz (5745 MHz).
- **Seguridad:** WPA/WPA2-Personal.

**3. Configuración de seguridad**
- Cambiar la contraseña de administración.
- Activar WPA2 o WPA3 con clave segura.
- Actualizar el firmware.

**4. Enfoque de solución de problemas**
Del medio hacia abajo: un `ping` en la capa 3 indica si seguir hacia arriba (responde) o hacia abajo (falla), y descarta la mitad del modelo OSI.

# Tarea 4

**1. Qué agregaría al estudio de viabilidad**
Una proyección a 3-5 años con amortización y fondo de reserva para renovar equipos.

**2. Elementos marginales en equipos Ubiquiti o MikroTik**
Pérdidas en cable coaxial, pérdidas en conectores y pigtails, y amplificadores externos, porque la radio y la antena están integradas.

**3. Riesgos pese a un estudio favorable**
- Falta de apropiación de la comunidad y conflictos político-sociales.
- Falta de dinero para reemplazar equipos.
