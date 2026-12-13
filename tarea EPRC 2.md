# Tarea 2

# P3_1

**Supuestos para el diseño (Comunidad del altiplano de La Paz, ~80 familias):**
* La comunidad cuenta con aproximadamente 80 familias (~350 habitantes) con un núcleo central poblado (plaza, escuela y sede comunal) y viviendas dispersas en un radio de 1 a 3 km.
* El nodo central de agregación y el centro comunal se ubican en la escuela/sede del ayllu.
* Se asume una arquitectura híbrida: un nodo central inalámbrico punto a multipunto (PtMP) para la distribución general y conexiones cableadas dentro del centro comunal.

---

### Tabla 1: Listado de Equipos

| Nombre del equipo | Función | Servicio que soporta (1 a 6) | Cantidad estimada *(Inferencia)* |
| :--- | :--- | :--- | :--- |
| **Enrutador Gateway Principal** | Control de tráfico, servidor DHCP, traducción de direcciones NAT y gestión del sistema de cupones. | (1) | 1 unidad |
| **Servidor Local de Contenidos y Comercio** | Alojamiento offline de la Intranet con recursos educativos y la plataforma de catálogo/comercio comunal. *(Inferencia: Textos educativos en aymara y catálogo de quinua/chuño)*. | (2), (6) | 1 unidad |
| **Servidor / Conmutador PBX IP (VoIP)** | Gestión y conmutación de llamadas de voz internas y números de emergencia locales. | (4) | 1 unidad (o integrado en el servidor local) |
| **Radiobase Sectorial Punto a Multipunto (PtMP)** | Emisión de la señal inalámbrica desde el nodo central hacia las antenas remotas de la comunidad. | (1), (2), (4), (6) | 2 a 3 sectores |
| **Puntos de Acceso WiFi de intemperie / interior (AP)** | Cobertura inalámbrica directa para teléfonos y laptops en plaza pública, escuela y posta sanitaria. | (1), (3), (5) | 3 a 4 unidades |
| **Antenas Receptoras de Cliente (CPE / Estación)** | Recepción de la señal inalámbrica en viviendas o nodos comunitarios secundarios lejanos. | (1), (4) | 15 a 20 unidades |
| **Switch Ethernet de Agregación** | Interconexión cableada local de servidores, enrutador, APs y computadoras del centro comunal. | (1, 2, 3, 4, 5, 6) | 2 unidades |
| **Computadoras de Escritorio (PC terminales)** | Equipos terminales para uso comunitario, capacitaciones y trámites digitales en la escuela/sede. | (3), (5) | 4 a 6 unidades |
| **Impresora Multifuncional Comunitaria** | Servicio compartido de impresión, escaneo y fotocopiado de documentos. | (5) | 1 unidad |

---

### Tabla 2: Servicios Colaterales

| Servicio colateral | Descripción | Tipo de gasto (Inicial / Recurrente) |
| :--- | :--- | :--- |
| **Energía Solar Fotovoltaica y Respaldo (SAI/Baterías)** | Paneles solares, reguladores, inversores y banco de baterías / SAI para alimentar los nodos ante la falta o inestabilidad del suministro eléctrico comercial. | **Inicial** (adquisición e instalación) / **Recurrente** (mantenimiento y reposición de baterías). |
| **Instalación Física y Tubería de Protección** | Tendido de cables Ethernet/fibra, protección con tubos de PVC subterráneos o elevados y montaje de gabinetes de intemperie. | **Inicial** (CAPEX de instalación). |
| **Torres, Mástiles y Protección Eléctrica** | Construcción de mástiles/torres para altura de línea de vista, mástiles con pararrayos, mallas de tierra y supresores de picos contra descargas atmosféricas. | **Inicial** (CAPEX de construcción) / **Recurrente minoritario** (inspecciones periódicas). |
| **Enlace Troncal a Internet (Backhaul)** | Instalación y contratación del enlace principal desde la red troncal (radioenlace punto a punto, fibra o satelital). | **Inicial** (equipamiento de enlace) / **Recurrente** (pago mensual del servicio de ancho de banda). |
| **Mantenimiento Técnico y Soporte Operativo** | Pago de estipendio o salario al personal técnico local encargado del monitoreo, resolución de caídas y reparaciones. | **Recurrente** (OPEX operativo). |
| **Capacitación y Alfabetización Digital** | Formación técnica inicial para los operadores de la red y talleres continuos de competencias digitales para la comunidad. | **Inicial** (capacitación previa al despliegue) / **Recurrente** (talleres periódicos). |

---

### Separación de fuentes e inferencias:
* **Proveniente de las fuentes cargadas:** La clasificación de hardware (enrutadores, servidores, switches, APs, antenas CPE, impresoras), la metodología de costos iniciales (CAPEX) vs. operativos (OPEX), la necesidad de enlaces troncales, sistemas solares con baterías/SAI y esquemas de protección física y eléctrica.
* **Inferencia / Adaptación propia:** El dimensionamiento específico de cantidades (ej. 15-20 CPEs, 4-6 PCs, 2-3 sectores) ajustado a una población hipotética de 80 familias en el altiplano de La Paz, así como los contenidos específicos en aymara alojados en el servidor local.


# P4_1

**Factores determinantes para elegir la banda de espectro:**

1. **Marco regulatorio y licencias:** Determina la legalidad de transmisión. Las redes comunitarias priorizan bandas exentas de licencia para operar sin pagos ni trámites regulatorios complejos.
2. **Costo y disponibilidad de equipos:** El hardware compatible debe ser asequible y fácil de conseguir comercialmente. El uso de estándares masivos como Wi-Fi reduce drásticamente la inversión.
3. **Alcance y propagación radioeléctrica:** Las frecuencias bajas sufren menor atenuación en espacio libre (FSL) y penetran obstáculos, mientras que las altas exigen línea de vista despejada.
4. **Niveles de interferencia y saturación:** La presencia de otros dispositivos en el mismo rango degrada la calidad. Evaluar la ocupación local evita caídas severas de rendimiento.
5. **Capacidad de ancho de banda:** A mayor frecuencia, el espectro permite canalizaciones más anchas y mayor velocidad de transferencia de datos.

**Comparación de bandas de frecuencia:**

| Banda | Licencia | Alcance | Interferencia | Uso recomendado |
| :--- | :--- | :--- | :--- | :--- |
| **2.4 GHz** | Exenta (Libre) | Alto (mejor penetración de paredes) | Alta (saturada por redes Wi-Fi y microondas) | Cobertura de acceso local a usuarios finales. |
| **5 GHz** | Exenta (Libre) | Medio / Corto (se absorbe por obstáculos) | Baja / Moderada | Enlaces troncales direccionales punto a punto (PtP). |
| **TVWS** | Variable / No regulada | Muy alto (no exige línea de vista estricta) | Mínima | Cobertura en terrenos accidentados o con vegetación. |
| **6 GHz** | Exenta (No liberada en Bolivia) | Corto | Nula / Mínima | Redes locales en recintos de alta densidad. |

**Elección para el altiplano de La Paz:**
* **Acceso local (distribución):** **2.4 GHz**. *(Inferencia)*: Brinda cobertura Wi-Fi directa a los teléfonos y computadoras de las viviendas del ayllu gracias a su mayor alcance.
* **Enlace troncal (Backhaul):** **5 GHz**. Se implementa mediante un radioenlace direccional PtP con antenas en mástiles hacia la red de transporte más cercana. *(Inferencia)*: Aprovecha la geografía plana del altiplano para lograr línea de vista y transportar alto ancho de banda.

*(Nota: Los conceptos de espectro y radiofísica provienen de las fuentes [i]; la aplicación a la comunidad aymara es una inferencia propia).*

📡 Si deseas, podemos calcular el presupuesto de enlace (link budget) en 5 GHz para verificar el margen de fading frente a las lluvias del altiplano.
# P4_2

Las fuentes no detallan normas ni artículos legales específicos para Bolivia (solo identifican a la **ATT** como ente regulador y al **Viceministerio de Telecomunicaciones** como cabeza de sector). Por ello, se presentan los tipos de licencias del marco general de referencia:

| Licencia / Autorización | Para qué sirve | Entidad que la otorga | Norma que la respalda |
| :--- | :--- | :--- | :--- |
| **Servicios de telecomunicaciones** | Habilita la prestación o reventa de servicios de conectividad e Internet a los usuarios. | ATT (Bolivia) | No especificada en fuentes. |
| **Uso del espectro radioeléctrico** | Autoriza la transmisión en bandas de frecuencia reguladas con licencia exclusiva. | ATT (Bolivia) | Plan Nacional de Frecuencias. |
| **Despliegue de infraestructura** | Autoriza la construcción física de torres, mástiles o tendido de cables. | Gobiernos locales / ATT | Leyes de uso de suelo y ambientales. |

**Bandas exentas de licencia y condiciones:**
Las bandas de uso libre descritas son **2.4 GHz y 5 GHz**. *(Inferencia)*: Ideales para la red de acceso local y el enlace troncal en el altiplano aymara.

**Condiciones de uso:**
1. Limitar la potencia de transmisión a los máximos normativos permitidos.
2. Operar bajo esquema no exclusivo, aceptando interferencias compartidas.
3. Acatamiento al cuadro nacional de atribución (en Bolivia la banda de 6 GHz aún no está liberada).

*(Nota: Las clases de licencias provienen de las fuentes; la asignación a la ATT y la aplicación al altiplano corresponden a inferencias/adaptaciones mías).*

📡 *Podemos elaborar la propuesta de gobernanza local ante el ayllu o calcular el presupuesto del enlace troncal si lo necesitas para tu tarea.*