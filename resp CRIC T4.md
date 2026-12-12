# T4_1
1. Después de conocer el Estudio de Viabilidad, ¿Hay algún componente o idea que recomendarías incluir en este estudio?

El **Estudio de Viabilidad** y la **Evaluación de la Preparación (Readiness Assessment)** para una red inalámbrica comunitaria comprenden un análisis multidimensional para determinar si el proyecto es factible y sostenible antes de su despliegue.

---

### $A$ Componentes del Estudio de Viabilidad según el material

El material de los módulos y sesiones formativas establece que un estudio integral abarca las siguientes secciones y componentes clave:

1. **Evaluación de la Infraestructura Física y del Emplazamiento (Site Evaluation)**:
   * **Qué abarca**: Revisa los edificios, torres, mástiles o estructuras elevadas (como tanques de agua) disponibles para soportar las instalaciones. Incluye la medición de distancias mediante GPS o mapas a escala, inspecciones en campo con prismáticos para verificar la línea de visión directa, uso de linternas o lámparas para pruebas visuales entre puntos, y mediciones de señal con herramientas inalámbricas portátiles (como Netstumbler o Wavemon).

2. **Evaluación de la Infraestructura Técnica Existente**:
   * **Qué abarca**: Examina los equipos, redes y software que ya operan en la zona para verificar la compatibilidad e identificar posibles fuentes de interferencia radioeléctrica, coordinando con vecinos e instituciones locales.

3. **Disponibilidad y Confiabilidad de Energía Eléctrica**:
   * **Qué abarca**: Identifica la fuente de alimentación más cercana, el nivel de voltaje y evalúa la continuidad del suministro eléctrico. En zonas con electricidad inestable o ausente, contempla la integración de Sistemas de Alimentación Ininterrumpida (SAI/UPS) o fuentes alternativas como paneles solares y turbinas eólicas.

4. **Estudio Técnico y Requisitos Tecnológicos**:
   * **Qué abarca**: Ubica el punto de presencia (PoP) o conexión a Internet más cercano. Define las opciones para la **red troncal o backhaul** (fibra óptica, enlaces inalámbricos punto a punto o conexión satelital) y para la **red de acceso local** (Wi-Fi o cableado Ethernet). Incluye el cálculo del **presupuesto de enlace** (link budget) y el despeje de la **zona de Fresnel** para garantizar la calidad del enlace radioeléctrico.

5. **Análisis de Necesidades y Brechas Sociales/Comunitarias**:
   * **Qué abarca**: Caracteriza a la población beneficiaria y mapea a los actores clave a nivel **micro** (comunidad), **meso** (organizaciones de apoyo/catalizadores) y **macro** (gobierno e industria). Analiza la brecha digital en sus dimensiones física, financiera y social, identificando grupos de usuarios (por edad, género u ocupación) y determinando los servicios prioritarios (puntos de acceso públicos, centros comunitarios o conexiones domiciliarias).

6. **Estudio Económico-Financiero y Sostenibilidad**:
   * **Qué abarca**: Determina los costos de inversión inicial (**CAPEX**) y los costos operativos recurrentes (**OPEX**), como pago de ancho de banda, salarios del personal local, mantenimiento y alquileres. Realiza estudios de mercado para evaluar la capacidad de pago y el límite máximo de gasto de los usuarios, utilizando una **herramienta tecnoeconómica** para proyectar ingresos y egresos a un horizonte de 24 meses.

7. **Marco Legal, Regulatorio y Licencias**:
   * **Qué abarca**: Determina los requisitos para operar legalmente, clasificando el tipo de licencias necesarias: **licencia de servicios de telecomunicaciones**, **licencia de uso del espectro** (frecuencias exentas o licenciadas) y **licencia de despliegue de infraestructura física**. Define la figura jurídica apropiada (cooperativa, ONG, asociación sin fines de lucro) y verifica el cumplimiento de leyes tributarias y laborales.

8. **Estructura Organizativa, Gobernanza y Alianzas**:
   * **Qué abarca**: Define la titularidad legal de los activos y fomenta el sentido psicoemocional de propiedad en la comunidad. Diseña la estructura del equipo de gestión y operaciones, establece mecanismos de gobernanza transparente y gestiona alianzas estratégicas con universidades, operadores u otras redes comunitarias.

9. **Involucramiento de Partes Interesadas y Prueba de Consenso**:
   * **Qué abarca**: Consiste en realizar reuniones comunitarias públicas para presentar el concepto, someter a prueba los supuestos de costos e ingresos, evaluar el respaldo de las autoridades locales y confirmar el compromiso de los líderes comunitarios antes de iniciar la ejecución.

---

### Aspectos NO cubiertos o tratados de forma superficial en el material

Al revisar las fuentes, se observa que ciertos aspectos fundamentales de la gestión de proyectos se abordan únicamente de forma superficial o quedan omitidos en la fase de estudio de viabilidad:

* **Gestión integral de riesgos y planes de contingencia operativa**: En el material de viabilidad $M09 y CN_T1–T7$, los riesgos solo se prueban cuantitativamente a través de la herramienta financiera (viabilidad sí/no). La evaluación formal de riesgos y mitigación se introduce brevemente recién en la etapa del Plan de Implementación (M11) con ejemplos puntuales (como respaldo solar ante cortes eléctricos), sin ofrecer una matriz de riesgos categorizada (técnicos, socio-políticos, climáticos) en el estudio preliminar.
* **Impacto ambiental y gestión de residuos electrónicos (E-waste)**: El material cita únicamente el cumplimiento genérico de "leyes ambientales" al solicitar licencias de infraestructura y los efectos del clima sobre la señal. No incluye una evaluación de impacto ambiental sobre la instalación de torres ni protocolos para la gestión o reciclaje de baterías (de sistemas solares) y equipos en desuso.
* **Plan detallado de mantenimiento a largo plazo y ciclo de vida de activos**: Aunque la herramienta financiera prevé fondos de aprovisionamiento para reemplazar equipos y se menciona la necesidad de capacitar personal, no se desarrolla un plan operativo de mantenimiento preventivo, gestión de repuestos críticos ni acuerdos de nivel de servicio $SLA$ para averías graves.
* **Currículo estructurado de capacitación comunitaria y alfabetización digital**: Se resalta la importancia de la alfabetización digital para la adopción, pero no se define un programa de formación o metodología formal de transferencia tecnológica para garantizar la autonomía técnica total de la comunidad a largo plazo.
* **Sostenibilidad financiera a mediano y largo plazo (> 24 meses)**: La herramienta tecnoeconómica y el modelo del curso limitan estrictamente las proyecciones financieras a un plazo de 24 meses, omitiendo la planificación a 3 o 5 años, el impacto inflacionario o esquemas de reinversión para la expansión de la red.

---

### $B$ Sugerencias adicionales para mejorar el Estudio de Viabilidad

A continuación, se presentan propuestas adicionales para fortalecer el estudio y asegurar la resiliencia del proyecto a largo plazo:

1. **Incorporación de una Matriz de Riesgos y Plan de Recuperación ante Desastres $DRP$**:
   * **Por qué mejoraría el estudio**: Las redes rurales están expuestas a tormentas, descargas eléctricas, vandalismo o cambios en el liderazgo local. Incorporar desde la fase de viabilidad una matriz que evalúe la probabilidad e impacto de estos eventos, junto con un procedimiento claro de respuesta a emergencias, evitará interrupciones prolongadas del servicio.

2. **Evaluación de Impacto Ambiental y Plan de Manejo de Baterías / Residuos Electrónicos**:
   * **Por qué mejoraría el estudio**: El uso de sistemas solares fotovoltaicos implica el manejo de baterías (plomo-ácido o litio) con vida útil limitada. Diseñar un protocolo de acopio y reciclaje seguro de baterías y componentes electrónicos degradados protegerá el entorno de la comunidad y garantizará la sostenibilidad ambiental de la infraestructura.

3. **Estrategia Modular de Transferencia Tecnológica y Capacitación Local**:
   * **Por qué mejoraría el estudio**: Para evitar la dependencia permanente de entidades externas (actores meso), el estudio de viabilidad debería incluir un programa de entrenamiento técnico por etapas (desde el cableado y alineación de antenas hasta la administración básica de enrutadores), asegurando que la comunidad adquiera competencias operativas propias.

4. **Modelado Financiero a 5 Años con Fondo de Reserva para Renovación de Activos**:
   * **Por qué mejoraría el estudio**: Dado que el equipamiento de telecomunicaciones se deprecia y suele requerir reemplazo en un plazo de 3 a 5 años, ampliar el horizonte financiero más allá de los 24 meses e instituir un fondo de reserva obligatorio evitará que la red colapse por obsolescencia tecnológica cuando finalice el periodo inicial de subvención.

5. **Protocolo de Ciberseguridad Comunitaria y Protección de Datos Personales**:
   * **Por qué mejoraría el estudio**: Incluir pautas sobre privacidad, aislamiento de tráfico de usuarios y protección de datos personales desde el diseño inicial fortalecerá la confianza comunitaria y protegerá la información sensible de los usuarios ante posibles accesos no autorizados.

---

💡 *Si deseas profundizar en alguno de estos puntos, puedo ayudarte a elaborar un borrador estructurado para el plan de gestión de riesgos o para la hoja de ruta de capacitación técnica de tu comunidad.*

# T4_2
2. Habiendo aprendido a calcular el Presupuesto de Enlace en una conexión punto a punto. ¿Cuál de los elementos incluidos en el análisis, serían marginales o inexistentes en las redes inalámbricas modernas que utilizan equipos como Ubiquiti o Mikrotik?

El cálculo del **presupuesto de enlace (link budget)** permite predecir la intensidad de la señal y evaluar matemáticamente si una conexión inalámbrica punto a punto será estable y viable antes de instalar los equipos.

---

### $A$ Componentes del cálculo punto a punto según el material

La fórmula ampliada del presupuesto de enlace contempla la suma de todas las ganancias y la resta de todas las pérdidas en el trayecto desde el transmisor hasta el receptor:


$$
\text{Potencia recibida (dBm)} = P_{tx} - L_{cable\_tx} + G_{tx} - FSL - L_{obst} + G_{rx} - L_{cable\_rx}
$$


Y el **Margen de Enlace** se obtiene comparando dicha potencia recibida con la sensibilidad del receptor:


$$
\text{Margen de enlace (dB)} = \text{Potencia recibida (dBm)} - \text{Sensibilidad del receptor (dBm)}
$$


A continuación se detallan los elementos contemplados en el material:

1. **Potencia de transmisión ($P_{tx}$ / Transmit Power)**:
   * **Función**: Es la cantidad de energía de radiofrecuencia que emite el radiotransmisor al generar la señal. Se mide en decibelios por milivatio (**dBm**) y constituye el nivel de potencia inicial de la cadena. Su valor máximo está regulado por normativas locales y suele fijarse de fábrica según la tarjeta de radio (por ejemplo, +18 dBm o +20 dBm).
   * **Fuente**: *M10_Presupuesto_de_enlace.pdf* y *class 5.md*.

2. **Ganancia de la antena transmisora ($G_{tx}$ / Transmit Antenna Gain)**:
   * **Función**: Mide la eficacia con la que la antena concentra la energía en una dirección determinada en lugar de dispersarla. Se expresa en decibelios isotrópicos (**dBi**). La antena no genera potencia adicional por sí misma, sino que modifica el enfoque del haz para alcanzar mayor distancia.
   * **Fuente**: *M10_Presupuesto_de_enlace.pdf* y *class 5.md*.

3. **Pérdidas en cables coaxiales de RF ($L_{cable}$ / Cable Loss)**:
   * **Función**: Es la atenuación de potencia (en **dB**) producida por la resistencia física del cable coaxial de radiofrecuencia que une el transmisor o receptor con su respective antena. Depende del tipo de cable (p. ej., RG-58, LMR-400, Flexline) y de la frecuencia de operación; a 5 GHz la pérdida en cable es aproximadamente el doble que a 2.4 GHz.
   * **Fuente**: *M10_Presupuesto_de_enlace.pdf* y *class 5.md*.

4. **Pérdidas en conectores, pigtails y elementos de protección ($L_{conn}$)**:
   * **Función**: Representa la pérdida puntual de señal (en **dB**) introducida por las uniones físicas (conectores RF como N-macho/SMA, cables adaptadores *pigtails*) y por los protectores contra descargas atmosféricas (pararrayos/lightning arrestors). Cada conector bien instalado agrega entre 0.25 y 0.5 dB de pérdida, mientras que un pararrayos suma aproximadamente 1 dB adicional.
   * **Fuente**: *M10_Presupuesto_de_enlace.pdf*.

5. **Amplificadores externos de radiofrecuencia (si aplican)**:
   * **Función**: Dispositivos opcionales que incrementan la potencia de transmisión o compensan pérdidas excesivas en cables largos. El material desaconseja su uso salvo como último recurso, ya que introducen ruido, ensanchan la frecuencia y pueden infringir los límites legales de emisión.
   * **Fuente**: *M10_Presupuesto_de_enlace.pdf* y *class 5.md*.

6. **Pérdida en el espacio libre (Free Space Loss / FSL / FSPL)**:
   * **Función**: Es la causa cuantitativa principal de atenuación de la señal, debida a la dispersión geométrica esférica de la onda electromagnética a medida que viaja por el aire o el vacío entre ambas antenas. Se calcula con la fórmula $FSL (\text{dB}) = 20\log_{10}(d) + 20\log_{10}(f) + K$, aumentando a razón de 6 dB cada vez que se duplica la distancia.
   * **Fuente**: *M05_Radiofísica.pdf*, *M10_Presupuesto_de_enlace.pdf*, *class 4.md* y *class 5.md*.

7. **Pérdidas por obstáculos y factores ambientales ($L_{obst}$)**:
   * **Función**: Atenuación adicional ocasionada por la absorción del terreno, follaje/árboles, muros o edificaciones que obstruyen la primera zona de Fresnel, así como por atenuación climática (lluvia intensa, neblina o humedad elevada).
   * **Fuente**: *CN_T3_Technology Requirements.pdf*, *M05_Radiofísica.pdf*, *M11_Plan_de_implementación.pdf* y *class 5.md*.

8. **Ganancia de la antena receptora ($G_{rx}$ / Receive Antenna Gain)**:
   * **Función**: Mide la capacidad de la antena en el extremo receptor para captar y enfocar la energía de la señal incidente entrante en **dBi**, sumándose al presupuesto recibido.
   * **Fuente**: *M10_Presupuesto_de_enlace.pdf*.

9. **Sensibilidad del receptor (Receiver Sensitivity / RS)**:
   * **Función**: Es el umbral mínimo de potencia de señal recibida (expresado en dBm negativos, como -82 dBm o -94 dBm) necesario para que la tarjeta de radio decodifique los datos sin errores a una velocidad o modulación determinada.
   * **Fuente**: *M10_Presupuesto_de_enlace.pdf* y *class 5.md*.

10. **Margen de enlace o desvanecimiento (Link Margin / Fade Margin)**:
    * **Función**: Es la diferencia en dB entre la potencia recibida real y la sensibilidad del receptor. Un margen positivo garantiza el funcionamiento del enlace; contar con un margen de reserva (por ejemplo, 10 dB) evita caídas de conexión ante lluvias, vientos o variaciones térmicas.
    * **Fuente**: *M10_Presupuesto_de_enlace.pdf* y *class 5.md*.

---

### $B$ Análisis en equipos modernos integrados tipo Ubiquiti o MikroTik (Inferencia)

En los despliegues de red inalámbrica actuales que utilizan unidades integradas (*outdoor CPEs* y puentes punto a punto como las líneas Ubiquiti LiteBeam/PowerBeam/airFiber o MikroTik LHG/SXT/DISC), la radiofrecuencia se procesa dentro del mismo chasis que contiene la antena o alimentación. La modificación del impacto de cada componente es la siguiente:

1. **Pérdidas en cables coaxiales de RF ($L_{cable}$)**:
   * **Estatus**: **Inexistentes o despreciables (0 dB)**.
   * **Razonamiento**: En equipos integrados, el transmisor de la placa electrónica (*SoC/RFIC*) está conectado de forma directa mediante pistas de circuito impreso o guías de onda internas de apenas unos milímetros al elemento radiante (*feedhorn* o panel). Los metros de cable coaxial rígido de radiofrecuencia (como LMR-400 o RG-213) desaparecen por completo. El cable que desciende por la torre hasta la red local es un cable de red Ethernet UTP/FTP con alimentación PoE (*Power over Ethernet*), el cual transporta impulsos eléctricos digitales y corriente continua, no señales de alta frecuencia. Por lo tanto, no existe atenuación de RF en la bajada.

2. **Pérdidas en conectores RF externos y pigtails ($L_{conn}$)**:
   * **Estatus**: **Inexistentes o despreciables (0 dB)**.
   * **Razonamiento**: En la arquitectura tradicional descrita en los textos antiguos, se requería un cable adaptador (*pigtail*) de la radio al conector N, más un pararrayos de RF pasante y el conector de la antena. En los puentes integrados modernos, la vía de señal es interna y sellada. El único conector expuesto al exterior es el puerto RJ45 de datos, eliminando la degradación de 0.5 a 2 dB que solía atribuirse a conectores y adaptadores mecánicos expuestos a la intemperie.

3. **Amplificadores externos de RF**:
   * **Estatus**: **Obsoletos e inexistentes**.
   * **Razonamiento**: Las radios modernas incorporan amplificadores de potencia (*PA*) y preamplificadores de bajo ruido (*LNA*) integrados a nivel de silicio dentro del propio chip de radio. El uso de amplificadores externos adicionales distorsionaría las modulaciones digitales avanzadas de alta velocidad (como 256-QAM o 1024-QAM) e incrementaría el piso de ruido. Además, la potencia de salida se ajusta electrónicamente por software (AirOS o RouterOS) para cumplir exactamente con la normativa de emisión legal $EIRP$.

4. **Elementos que PERMANECEN INTACTOS y vigentes en el cálculo**:
   * **Potencia de transmisión ($P_{tx}$)** y **Ganancia de antenas ($G_{tx}, G_{rx}$)**: Se siguen sumando exactamente igual. La ganancia viene fijada por el diseño del plato parabólico o panel integrado $p. ej., 23 dBi o 27 dBi$.
   * **Pérdida en el espacio libre $FSL$**: La física del espacio tridimensional no cambia; la señal sufre exactamente la misma atenuación por distancia y frecuencia ($f$).
   * **Pérdidas por obstáculos y Zona de Fresnel**: La presencia de árboles, construcciones o terreno dentro de la zona de Fresnel sigue degradando el enlace exactamente de la misma forma.
   * **Sensibilidad del receptor y Margen de enlace**: Se siguen evaluando respecto a la hoja de especificaciones del fabricante (*datasheet*) para el esquema de modulación $MCS$ objetivo, manteniendo el requisito de margen de seguridad para absorción por lluvia o variaciones térmicas.

---

📡 *Si lo requieres, podemos realizar un ejercicio práctico de presupuesto de enlace paso a paso aplicando distancias reales y frecuencias de 5.8 GHz.*


# T4_3
3. En el marco del plan de implementación, menciona dos ejemplos que podrían poner en riesgo el éxito del proyecto, pese a que el estudio de viabilidad hubiera logrado resultados positivos y favorables para la ejecución del proyecto.

El **Plan de Implementación** (*M11*) y los módulos de **Evaluación de la Preparación** (*CN_T1–T7*) destacan que un resultado positivo en el Estudio de Viabilidad no garantiza automáticamente la viabilidad operativa a largo plazo. El estudio de viabilidad valida premisas iniciales, pero la fase de ejecución enfrenta variables dinámicas y factores externos del entorno real.

---

### 1. Riesgos, obstáculos y factores externos explícitos en el material

A continuación se detallan los factores que el material señala de forma explícita como amenazas capaces de desestabilizar el proyecto, junto con su respectiva fuente:

1. **Condiciones climáticas y factores ambientales**:
   * **Lo que dice el material**: La lluvia intensa absorbe y dispersa la señal en frecuencias elevadas. Los vientos fuertes provocan desalineación física o daños en las estructuras de montaje de las antenas. Las temperaturas extremas afectan los componentes: el frío severo reduce el rendimiento de las baterías en sitios remotos, mientras que el calor excesivo degrada la electrónica de exterior. Además, la caída de rayos durante la época de lluvias representa un riesgo crítico de daño físico.
   * **Fuentes**: *M11_Plan_de_implementación.pdf* [105–108], *CN_T3_Technology Requirements.pdf* y *class 5.md*.

2. **Resistencia o falta de apropiación y conflictos político-sociales**:
   * **Lo que dice el material**: Si la comunidad no se involucra desde las etapas iniciales de planificación, no se logra el sentido psicoemocional de propiedad (*ownership*). En proyectos históricos (como los antiguos telecentros estatales), la falta de consulta inicial causó el abandono de las instalaciones [131–135]. Asimismo, la política local o la vinculación del proyecto con facciones particulares o líderes percibidos como egoístas genera rechazo, politización de la ubicación de los nodos, amenazas de sabotaje o remoción de la infraestructura.
   * **Fuentes**: *CN_T1_ID Community and Champion.pdf*, *CN_T6_Organizational Structure.pdf* y *class 1.md* [131–135].

3. **Falta de recursos para mantenimiento y falla de sostenibilidad financiera**:
   * **Lo que dice el material**: Desde el primer día de despliegue existen gastos operativos (**OPEX**). Si la red no genera ingresos constantes o si los usuarios no pueden/quieren pagar las cuotas aprobadas, la red acumula pérdidas rápidamente. Proyectos dependientes al 100% de subvenciones iniciales colapsan cuando se agotan los fondos si no previeron el costo de reemplazo de equipos desgastados o averiados (**CAPEX** diferido).
   * **Fuentes**: *CN_T5_Research Financial Stability.pdf*, *CN_T3_Technology Requirements.pdf* y *class 1.md*.

4. **Falta de capacitación técnica local y brecha de competencias**:
   * **Lo que dice el material**: En zonas rurales desconectadas, el personal formalmente capacitado en redes es escaso o inexistente. Si la comunidad depende exclusivamente de técnicos externos de las ciudades principales para resolver desconfiguraciones o fallas menores, los tiempos de interrupción se alargan y el servicio se degrada de forma irreversible.
   * **Fuentes**: *class 1.md* y *CN_T6_Organizational Structure.pdf*.

5. **Retrasos en permisos, licencias o barreras regulatorias**:
   * **Lo que dice el material**: El proyecto requiere múltiples autorizaciones: licencia de servicios de telecomunicaciones, concesión o uso de espectro exento, y licencias de despliegue de infraestructura física (permisos municipales para zanjado de fibra, torres o uso de suelos públicos/privados). En tecnologías específicas como *TVWS* (Espacios Blancos de TV), la falta de asignación regulatoria nacional impide su operación legal.
   * **Fuentes**: *CN_T4_Telecom Requirements.pdf*, *CN_T3_Technology Requirements.pdf* y *M11_Plan_de_implementación.pdf*.

6. **Robo, vandalismo o daño a equipos expuestos**:
   * **Lo que dice el material**: El cableado y los equipos de intemperie están expuestos al robo de materiales, acción de animales o vandalismo derivado de disputas comunitarias.
   * **Fuentes**: *M09_Estudio_de_viabilidad.pdf* y *CN_T1_ID Community and Champion.pdf*.

7. **Fallas de proveedores de ancho de banda o logística**:
   * **Lo que dice el material**: El proveedor comercial de la red troncal (*backhaul*) a quien se le compra el ancho de banda puede cerrar operaciones de manera imprevista, cambiar sus tarifas o incumplir los niveles de servicio. Además, ciertos repuestos o equipos especializados (como antenas específicas) pueden resultar inaccesibles en el mercado local tras sufrir una avería.
   * **Fuentes**: *class 5.md* y *CN_T3_Technology Requirements.pdf*.

---

### 2. Análisis de los DOS riesgos más críticos y sus medidas de mitigación

#### Riesgo 1: Falta de Apropiación Comunitaria y Conflictos Político-Sociales
* **Por qué puede paralizar el proyecto a pesar de un estudio favorable**: 
  Un estudio de viabilidad técnico-financiero puede calificar como "viable" en el papel porque los mapas muestran buena línea de vista y los cálculos teóricos de ingresos cubren los costos. Sin embargo, la conectividad en áreas rurales depende de la cohesión social. Si la comunidad percibe que la red es un proyecto impuesto por actores externos o manipulado por un grupo político local para su beneficio personal, la adopción se frena, los usuarios se niegan a pagar las cuotas tarifarias y la infraestructura expuesta se vuelve vulnerable al sabotaje físico o desacreditación pública.
* **Medidas de mitigación**:
  * *Recomendación del material*: Realizar **reuniones públicas transparentes** desde la fase cero y someter las decisiones a una **prueba de consenso y viabilidad** (*CN_T7*). Diversificar el grupo de impulsores para garantizar neutralidad y establecer una estructura de gobernanza transparente en la junta directiva (*CN_T6*).
  * *Recomendación adicional*: Implementar un modelo de co-diseño participativo donde los miembros locales aporten mano de obra o espacio para los nodos, transformando el sentido psicoemocional de "servicio externo" a "activo comunitario propio".

#### Riesgo 2: Falta de Sostenibilidad Financiera para Reemplazo de Equipos (Fondo de Reserva Inexistente)
* **Por qué puede paralizar el proyecto a pesar de un estudio favorable**:
  Las herramientas financieras de viabilidad suelen proyectar ingresos y egresos a 24 meses (*CN_T7*). En ese periodo inicial, la red puede ser funcional mediante donaciones o subsidios para la compra de equipos (**CAPEX**). Sin embargo, los equipos expuestos a la intemperie (radios, fuentes de poder, baterías) sufren desgaste o averías por descargas eléctricas en un horizonte de 2 a 4 años. Si el modelo tarifario solo cubría el "punto de equilibrio" operativo (**OPEX**) sin acumular fondos para reposición, la red colapsa definitivamente ante la primera falla grave de hardware por falta de liquidez.
* **Medidas de mitigación**:
  * *Recomendación del material*: Diseñar un plan financiero que contemple márgenes superiores al equilibrio estricto para alimentar un **fondo de reserva obligatorio**. Exigir contratos con **Acuerdos de Nivel de Servicio (SLA)** y garantías vigentes con los proveedores de hardware.
  * *Recomendación adicional*: Diversificar la oferta de servicios mediante esquemas mixtos (por ejemplo, subsidiar el acceso público mediante cuotas comerciales a empresas locales, centros de salud u organizaciones en horario de oficina) e integrar desde el inicio una partida de amortización de activos en la estructura tarifaria mensual.

---

🛠️ *Si lo deseas, podemos diseñar un formato de Matriz de Riesgos y Plan de Contingencia con indicadores claros para evaluar estos factores en tu proyecto.*