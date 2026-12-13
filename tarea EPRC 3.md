# Tarea 3

# P5_1
### Tabla 1: Gastos de Capital (CAPEX) — Inversión Inicial

| Ítem | Cantidad | Costo unitario (USD) | Subtotal (USD) |
| :--- | :---: | :---: | :---: |
| **Router Gateway Principal** | 1 un. | \$150 *(por verificar)* | \$150 |
| **Radios Punto a Punto (PtP 5 GHz)** | 2 un. | \$200 | \$400 |
| **Radios Sectoriales PtMP (Estación Base)** | 3 un. | \$250 *(por verificar)* | \$750 |
| **Antenas Receptoras CPE (Clientes)** | 20 un. | \$80 *(por verificar)* | \$1,600 |
| **Puntos de Acceso Wi-Fi (AP exterior/interior)** | 4 un. | \$120 *(por verificar)* | \$480 |
| **Servidor Local (con PBX VoIP e Intranet)** | 1 un. | \$500 *(por verificar)* | \$500 |
| **Switches Ethernet (Agregación local)** | 2 un. | \$100 *(por verificar)* | \$200 |
| **Computadoras de Escritorio (Centro Comunal)** | 5 un. | \$450 *(por verificar)* | \$2,250 |
| **Impresora Multifuncional Comunitaria** | 1 un. | \$300 *(por verificar)* | \$300 |
| **Sistema Solar Fotovoltaico y Baterías** | 2 sist. | \$1,200 *(por verificar)* | \$2,400 |
| **Mástiles/Torres, Protección Eléctrica y Tubos PVC** | 1 lote | \$1,500 *(por verificar)* | \$1,500 |
| **Instalación y Montaje Físico en Sitio** | 1 lote | \$800 *(por verificar)* | \$800 |
| **Capacitación Técnica Inicial y Alfabetización Digital** | 1 prog. | \$500 *(por verificar)* | \$500 |
| **Licencias y Tramitación Legal/Administrativa** | 1 gest. | \$200 *(por verificar)* | \$200 |
| **TOTAL CAPEX ESTIMADO** | | | **\$12,030 USD** |

---

### Tabla 2: Gastos Operativos (OPEX) — Recurrentes Mensuales

| Ítem | Cantidad / Detalle | Costo mensual (USD) | Subtotal (USD) |
| :--- | :--- | :---: | :---: |
| **Enlace Troncal a Internet (Backhaul Fibra 200 Mbps)** | 1 abono mensual (~200 BOB) | \$29 | \$29 |
| **Mantenimiento Técnico y Soporte Operativo Local** | 1 estipendio a técnico de la comunidad | \$150 *(por verificar)* | \$150 |
| **Consumibles e Insumos (Papel, tóner, energía auxiliar)** | 1 global mensual | \$40 *(por verificar)* | \$40 |
| **Fondo de Reserva (Mantenimiento preventivo y reemplazo)** | 1 reserva mensual (~12% del gasto) | \$35 *(por verificar)* | \$35 |
| **TOTAL OPEX MENSUAL ESTIMADO** | | | **\$254 USD / mes** |

---

### Clarificación de datos y marco referencial:

* **Datos provenientes estrictamente de las fuentes:**
  * El costo de equipamiento de radioenlace punto a punto (PtP) a \$200 USD por nodo (\$400 USD el par para distancias de hasta 15 km).
  * La tarifa del servicio troncal de fibra óptica de 200 Mbps en Bolivia (~200 BOB o ~\$29 USD mensuales). En caso de requerir respaldo satelital Starlink, la cuota base es de ~350 BOB/mes (~\$50 USD).
  * Las categorías formales de costos iniciales (CAPEX) y recurrentes (OPEX), así como la necesidad de constituir un fondo de reserva mensual para la sostenibilidad de la red.

* **Valores referenciales *(por verificar)*:**
  * Los precios unitarios de routers, radios sectoriales, CPEs, puntos de acceso, servidor PBX, switches, PCs, impresoras y paneles solares con baterías no figuran de forma explícita en los módulos para el mercado boliviano, por lo que se colocan costos referenciales promedio de tecnología inalámbrica rural para su validación en cotización real.

* **Inferencias aplicadas al caso aymara del altiplano de La Paz:**
  * El dimensionamiento a 20 CPEs y 5 PCs responde a la distribución geográfica de 80 familias en el ayllu.
  * El fondo OPEX de \$254 USD/mes equivaldría a una cuota media de ~\$3.18 USD (~22 BOB) por familia al mes, cifra que se mantiene dentro de los márgenes razonables de gasto socioeconómico de la zona.

# P5_2

### Tabla de oferta de servicios y proyecciones de ingresos

Tomando en cuenta la capacidad real de pago de las familias agrícolas del altiplano y el tope de gasto socioeconómico, se propone la siguiente estructura de servicios e ingresos para la comunidad aymara (~80 familias):

| Servicio | Precio (BOB) | Modalidad | Clientes / Usuarios estimados *(Inferencia)* | Ingreso mensual (BOB) |
| :--- | :---: | :---: | :---: | :---: |
| **1. Internet Fijo Residencial (CPE en hogar)** | 35 BOB / mes | Cuota mensual | 30 familias (adopción inicial de ~37.5%) | 1,050 BOB |
| **2. Cupones Wi-Fi Público (Plaza / Escuela)** | 2 BOB / cupón (4 hrs / 1 día) | Cupón prepago | 150 cupones vendidos / mes | 300 BOB |
| **3. Suscripción Comercial / Instituciones (Comercios, posta, ONG)** | 70 BOB / mes | Cuota mensual diferenciada | 6 entidades / comercios locales | 420 BOB |
| **4. Impresiones y Centro Comunal** | 0.50 BOB / página | Pago por uso | 200 impresiones / mes | 100 BOB |
| **5. Telefonía IP Local e Intranet Cultural (Aymara/Educación)** | 0 BOB | Gratuito (servicio social local) | 80 familias | 0 BOB |
| **TOTAL INGRESO MENSUAL ESTIMADO** | | | | **1,870 BOB (~\$268.6 USD)** |

---

### Evaluación financiera frente al OPEX anterior:

* **OPEX Base (calculado previamente):** \$254 USD / mes (~1,768 BOB / mes).
* **Ingreso mensual proyectado:** 1,870 BOB / mes (~\$268.6 USD / mes).
* **Resultado operativo diario:** Existe un superávit operativo de **102 BOB / mes (~\$14.6 USD)**, lo que confirma que los ingresos cubren ajustadamente el OPEX recurrente (salario técnico, banda ancha troncal e insumos).
* **Verificación del Fondo de Reposición (Depreciación CAPEX):** **NO alcanza.** Para constituir un fondo de reserva y reposición de activos de capital a largo plazo (reemplazo de baterías solares, antenas o routers dañados), se requiere entre \$70 y \$100 USD mensuales (~500 a 700 BOB/mes). El modelo inicial presenta un déficit de reposición de aproximadamente 400 a 600 BOB/mes.

---

### Propuestas de ajuste para lograr la sostenibilidad total:

1. **Planificar la curva de adopción a 24 meses:** A medida que la comunidad constante el valor de la red y las familias conectadas aumenten de 30 a 50 (62.5% de cobertura), los ingresos por cuota residencial subirán a 1,750 BOB, logrando un ingreso total de **2,570 BOB/mes (~\$369 USD)**. Esto cubrirá plenamente el OPEX y generará un fondo de reserva de ~800 BOB/mes.
2. **Aplicar tarifas comerciales y a visitantes:** Cobrar cupones a transportistas, visitantes o turistas de paso por el altiplano, y aumentar la cuota a instituciones externas que usen la red local.
3. **Gestionar subvenciones iniciales para reposición de CAPEX:** Siguiendo el modelo Zenzeleni para zonas rurales de bajos ingresos, los reemplazos de infraestructura pesada (paneles solares, baterías) deben respaldarse mediante subvenciones gubernamentales o de cooperación (Gobernación/Viceministerio), reservando las tarifas locales prioritariamente para el OPEX.

---

### Separación de fuentes e inferencias:

* **Proveniente de las fuentes cargadas:** Los conceptos tecnoeconómicos de flujo de caja, tope de gasto familiar, modelos de cupones prepago vs. suscripción fija, la necesidad de un fondo de reserva sobre el equilibrio estricto, el uso de subvenciones para cubrir brechas de CAPEX en zonas rurales de baja renta y el análisis proyectado a 24 meses.
* **Inferencia / Adaptación propia:** Los valores numéricos específicos en bolivianos (35 BOB por hogar, 2 BOB por cupón, 70 BOB comercial), la estimación de 30 familias iniciales y el cálculo exacto del déficit del fondo de reposición para el caso de estudio hipotético.

💡 *Podemos redactar la estructura del informe final o la presentación de gobernanza para la asamblea del ayllu si lo requieres.*


# P6_1

Las fuentes cargadas mencionan la intervención de entidades públicas bolivianas como la ATT y el Viceministerio de Telecomunicaciones, pero **no contienen artículos ni leyes específicas del marco normativo boliviano** para la constitución de cooperativas o asociaciones. Por ello, la comparación se basa en los principios generales de las fuentes y los requisitos legales de Bolivia se marcan como inferencias propias.

### Tabla comparativa de figuras legales

| Figura legal | Ventajas | Desventajas | Requisitos generales |
| :--- | :--- | :--- | :--- |
| **Organización Indígena (Ayllu / OTB)** | • Alineación total con la gobernanza tradicional y autoridades originarias (Mallkus).<br>• Genera un alto sentido psicoemocional de propiedad y legitimidad en asamblea. | • Las personería jurídica originaria no siempre está tipificada para tramitar licencias comerciales de telecomunicaciones. | • Reconocimiento formal de la asamblea comunal y acta de elección de autoridades originarias *(Inferencia)*. |
| **Cooperativa** | • Modelo de propiedad colectiva democrática (un socio, un voto) muy afín a la comunidad.<br>• Reinvierte excedentes en la red manteniendo tarifas asequibles. | • Trámites de constitución, registro y fiscalización administrativa complejos ante el Estado. | • Estructuración de estatutos orgánicos y número mínimo de socios fundadores *(Inferencia)*. |
| **Asociación Civil (Sin fines de lucro)** | • Ideal para recibir donaciones o subvenciones externas para el CAPEX inicial.<br>• Puede acceder a exenciones o facilidades tributarias. | • Riesgo de sostenibilidad si las cuotas locales no logran cubrir el OPEX a largo plazo. | • Acta de fundación, estatuto de asociación sin fines de lucro y personería jurídica *(Inferencia)*. |
| **Empresa Privada (S.R.L. / Pyme)** | • Agilidad en decisiones técnicas y facilidad para operar comercialmente ante el regulador. | • Riesgo de priorizar el lucro individual sobre las necesidades socioeconómicas locales. | • Registro comercial (SEPREC), NIT y capital social mínimo *(Inferencia)*. |

---

### Figura legal elegida y justificación

Para la comunidad aymara del altiplano de La Paz, la figura ideal es la **Organización Indígena (Ayllu) combinada formalmente con una Asociación Civil sin fines de lucro o Cooperativa comunitaria**.

**Justificación:**
1. **Legitimidad y gobernanza:** Las decisiones sobre la red deben respaldarse democráticamente en la **Asamblea Comunal del Ayllu** para evitar conflictos políticos o intereses personales de facciones.
2. **Sostenibilidad y licencias:** Para la gestión operativa ante el ente regulador y la administración de ingresos, formar una **Asociación Civil o Cooperativa** permite registrar los activos a nombre del colectivo, postular a subvenciones para financiar los equipos (CAPEX) y garantizar que el cobro de tarifas sea justo y de bajo costo.

---

### Separación de fuentes e inferencias:

* **Proveniente de las fuentes cargadas:** Las categorías de vehículos legales (cooperativas, asociaciones, empresas), cómo influye la figura legal en el acceso a licencias y tributación, los riesgos de la administración lucrativa o politizada, la distinción entre propiedad legal y psicoemocional y la importancia del respaldo en asamblea originaria.
* **Inferencia / Adaptación propia:** La mención de trámites ante SEPREC/NIT en Bolivia y la propuesta híbrida de respaldar legalmente al Ayllu mediante una figura asociativa/cooperativa no lucrativa para el altiplano paceño.

🤝 *Podemos estructurar el acta de la asamblea comunal o diseñar el estatuto básico de gobernanza si lo requieres para la tarea.*

# P6_2

**Estructura organizativa propuesta:**

1. **Responsable Técnico Local:** Mantenimiento preventivo, configuración de antenas y resolución de fallas en red. *(Quién)*: Joven formado de la comunidad. *(Condición)*: Remunerado con estipendio mensual. *(Dedicación)*: 40 hrs/mes *(Inferencia)*.
2. **Administrador y Gestor Financiero:** Gestión de cobros por cupones/cuotas, contabilidad básica y pago del enlace troncal. *(Quién)*: Comunario designado por la asamblea. *(Condición)*: Remunerado a tiempo parcial. *(Dedicación)*: 20 hrs/mes *(Inferencia)*.
3. **Coordinador Comunitario (Enlace):** Representación institucional y nexo entre el proyecto, entes externos y autoridades. *(Quién)*: Autoridad originaria (Mallku o Jilata) *(Inferencia)*. *(Condición)*: Voluntario (asumido por turno de servicio a la comunidad) *(Inferencia)*. *(Dedicación)*: 10 hrs/mes *(Inferencia)*.

**Toma de decisiones con la asamblea y autoridades originarias:**
Las decisiones clave (tarifas, servicios e infraestructura) se aprueban por consenso en **Asamblea Comunal** previa consulta con los **Mallkus**, evitando sesgos políticos o individuales.

**Rendición de cuentas:**
El administrador presenta informes de ingresos y gastos de forma bimensual en asamblea abierta, respaldados con libros contables físicos e impresos para acceso público.

---

**Separación de fuentes e inferencias:**
* **Proveniente de fuentes cargadas:** La necesidad de roles técnicos/administrativos, el pago de estipendios para asegurar la sostenibilidad operativa, la toma de decisiones por consenso en asamblea y la rendición de cuentas pública e impresa.
* **Inferencias propias:** La asignación del rol de enlace al Mallku/Jilata bajo el principio aymara de servicio rotativo (muyupacha), las horas específicas de dedicación mensual y la periodicidad bimensual de los informes.

🤝 *Si quieres, podemos redactar el borrador del reglamento interno de la red o la plantilla del informe bimensual para la asamblea.*

# P7_1

| Actor | Nivel (Micro / Meso / Macro) | Interés | Influencia | ¿En qué decisión participa? |
| :--- | :---: | :--- | :---: | :--- |
| **Asamblea Comunal y Autoridades Originarias (Mallkus / Jilatas)** | Micro | Gobernanza local, autonomía digital, beneficio social directo y resguardo territorial del ayllu. | **Alta** | Decisión final de implementación, aprobación de tarifas, designación de sitios para antenas y marco de gobernanza interna. |
| **Comunarios y Familias Locales (Usuarios finales)** | Micro | Acceso a Internet asequible, servicios educativos/agrícolas y canales de comunicación familiar. | **Alta** / **Media** | Validación de necesidades de conectividad, consenso sobre tarifas aceptables y adopción de servicios. |
| **Equipo Técnico y Administrador Local** | Micro | Operatividad técnica constante de la red, generación de estipendios e independencia tecnológica. | **Media** | Mantenimiento preventivo, soporte operativo diario, resolución de caídas de red y gestión de cupones. |
| **Estudiantes y Académicos de Ingeniería Electrónica (Tu rol)** | Meso | Transferencia de conocimientos, diseño técnico adecuado, viabilidad física y capacitación local. | **Media** | Selección de topología inalámbrica, estudio de viabilidad física, cálculo del presupuesto de enlace y formación técnica. |
| **Organizaciones Catalizadoras / ONGs (ej. Internet Society - ISOC)** | Meso | Reducción de la brecha digital, fortalecimiento de capacidades locales y sostenibilidad tecnoeconómica. | **Media** | Asesoría en modelos de negocio, capacitación estratégica y búsqueda de fondos o subvenciones. |
| **Proveedores Mayoristas de Internet (Backhaul / ISP)** | Meso / Macro | Venta de ancho de banda troncal y cumplimiento de contratos comercializados. | **Media** | Definición del punto de presencia (PoP), tecnología del enlace troncal (fibra/satelital) y acuerdos de servicio (SLA). |
| **Ente Regulador (ATT) y Viceministerio de Telecomunicaciones** | Macro | Cumplimiento del marco normativo nacional, asignación del espectro y políticas públicas. | **Alta** | Licencias de servicio e infraestructura, homologación de bandas de frecuencia e inclusión en programas estatales. |

---

### ¿A qué grupo perteneces como estudiante de Ingeniería Electrónica?

Perteneces al **nivel Meso**.

* **Justificación de tu rol:** Como estudiante que brinda apoyo técnico, te constituyes en un **mesoactor facilitador y catalizador**. Tu función principal es aportar conocimientos especializados (estudio de viabilidad, presupuesto de enlace, dimensionamiento de antenas y energía solar) y actuar como un **puente** entre las necesidades de la comunidad (nivel micro) y la realidad técnica y regulatoria del sector de telecomunicaciones (nivel macro). Participas en las decisiones de arquitectura técnica y capacitación, permitiendo que la comunidad asuma la gobernanza y operación autónoma sin imponer decisiones políticas que corresponden a la asamblea originaria.

---

### Separación de fuentes e inferencias:

* **Proveniente de las fuentes cargadas:** La clasificación teórica de los niveles micro, meso y macro, la ubicación de los académicos/estudiantes y facilitadores en el nivel meso, el rol del mesoactor como puente técnico e institucional, la propiedad comunitaria en asamblea y la identificación explícita de la ATT y el Viceministerio en el nivel macro en Bolivia.
* **Inferencia / Adaptación propia:** La inclusión explícita de las autoridades originarias del altiplano (Mallkus/Jilatas) y el desglose de decisiones en el contexto del ayllu paceño.

💡 *Si lo requieres para la entrega de tu tarea, podemos redactar la ficha de encuesta para el relevamiento de necesidades en campo o el esquema de capacitación técnica para los jóvenes comunarios.*

# P7_2


### Estrategia 1: Gran Asamblea Comunal de Validación (Tantachawi / Asamblea Originaria)

* **Objetivo:** Informar a la población y a sus líderes originarios los resultados de viabilidad del proyecto, poner a prueba los supuestos de costos/tarifas y obtener el consenso político-social y la aprobación formal de la comunidad.
* **Público:** Nivel Micro (Autoridades originarias Mallkus/Jilatas, cabezas de familia del ayllu y población en general).
* **Pasos:**
  1. *Coordinación previa:* Presentación del borrador a los Mallkus para incorporar la presentación en el orden del día de la asamblea general.
  2. *Exposición participativa:* Presentación gráfica y oral de los hallazgos (servicios, costos, esquema de cupones y roles) en la sede comunal.
  3. *Plenario de debate y resolución:* Discusión abierta, aclaración de dudas y firma del acta de aprobación comunitaria.
* **Idioma:** Bilingüe con uso prioritario del **aymara** para el debate de las autoridades y comunarios, apoyado en **castellano** para explicaciones técnicas de los estudiantes/facilitadores *(Inferencia)*.
* **Materiales:** Papelógrafos/rotafolios con mapas de cobertura e infografías sencillas, micrófono/parlante a batería y el libro de actas formal del ayllu *(Inferencia: uso de rotafolios y parlante)*.
* **Costo aproximado:** ~150 BOB (~\$21 USD) para papelógrafos, marcadores y refrigerio comunitario tradicional *(Inferencia: valor referencial)*.
* **Cómo se recogen las observaciones:** Registro oficial de acuerdos en el libro de actas firmado por las autoridades originarias y toma de notas en vivo por el estudiante para actualizar la herramienta tecnoeconómica.

---

### Estrategia 2: Taller de Trabajo Focalizado con Grupos de Interés y Demostración Práctica

* **Objetivo:** Discutir en detalle los aspectos técnicos, la asequibilidad de las tarifas y la organización operativa con los futuros usuarios clave y potenciales administradores locales.
* **Público:** Nivel Micro y Meso (Jóvenes candidatos a técnicos locales, profesores de la escuela, representantes de comerciantes de quinua/chuño y aliados locales).
* **Pasos:**
  1. *Convocatoria focalizada:* Reunión en el centro comunitario/escuela con grupos específicos.
  2. *Demostración y mesas de trabajo:* Exhibición física de equipos (antena, router) y simulación del uso del servidor local y los cupones.
  3. *Retroalimentación y compromisos:* Ajuste de las capacidades de pago proyectadas y registro de interesados para la capacitación técnica.
* **Idioma:** Predominantemente **castellano** con síntesis y glosario de términos clave explicados en **aymara** *(Inferencia)*.
* **Materiales:** Cartillas ilustradas del proyecto, muestra de equipos de red de prueba, laptops/tablas y hojas de encuesta de opinión *(Inferencia: cartillas e impresos)*.
* **Costo aproximado:** ~200 BOB (~\$28.5 USD) para impresión de cartillas, hojas de trabajo e insumos del taller *(Inferencia: valor referencial)*.
* **Cómo se recogen las observaciones:** Recopilación de formularios de sugerencias individuales y fichas de trabajo grupal, sistematizadas posteriormente en un documento de observaciones para refinar la arquitectura de red y el plan financiero.

---

### Separación de fuentes e inferencias:
* **Proveniente de las fuentes cargadas:** El procedimiento de socialización para informar resultados, la prueba de supuestos y consenso comunitario, la realización de reuniones públicas con actas de transparencia, la toma de decisiones por estructuras de gobernanza tradicionales, la participación de los niveles micro/meso y la actualización obligatoria de la herramienta tecnoeconómica tras recoger los comentarios.
* **Inferencia / Adaptación propia:** La traducción de las dinámicas al contexto aymara (asamblea del ayllu, Tantachawi, apthapi), la definición de idiomas castellano/aymara por tipo de taller, y los costos aproximados de los materiales en bolivianos.

📡 *Podemos redactar la estructura del acta de aprobación comunitaria o el guion bilingüe para la presentación en la asamblea si lo necesitas.*