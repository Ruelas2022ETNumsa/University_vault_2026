<div style="text-align:center; font-size:20pt; line-height:1.3;">

UNIVERSIDAD MAYOR DE SAN ANDRES<br>FACULTAD DE INGENIERIA

</div>

![[informe EPRC-12-12-2026_19-40-11.png|150]]

<br>

<div style="text-align:center; font-size:16pt;">

INGENIERIA ELECTRÓNICA

</div>

<div style="text-align:center; font-size:24pt; font-weight:bold; line-height:1.3;">

Evaluación de la Preparación<br>de Redes Comunitarias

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

> Como caso de referencia se considera una comunidad indígena aymara rural (hipotética) del altiplano de La Paz.

## Paso 1: Identificar a la comunidad y a los impulsores

### 1. ¿Cuáles crees que serían las ventajas de realizar una evaluación de la preparación antes de desarrollar una red comunitaria? y ¿Cuál crees que será la parte más difícil de realizar una evaluación de la preparación y por qué?

**Ventajas:**

- **Identificar las brechas reales:** permite definir los servicios que la comunidad necesita, por ejemplo priorizar educación, salud y venta de quinua o papa antes que el uso recreativo.
- **Reducir la politización del proyecto:** ayuda a encontrar impulsores neutrales y evita disputas, como las que surgirían si la antena se instala en el terreno de un solo grupo local.
- **Validar la sostenibilidad financiera:** permite proyectar costos e ingresos realistas y comprobar si las cuotas se ajustan a los ingresos de las familias agricultoras.
- **Construir consenso y apropiación:** involucrar a la población desde el inicio genera confianza y facilita la aprobación de las autoridades originarias y la asamblea comunal.

![[informe EPRC-12-12-2026_23-12-59.png]]

<div style="text-align:center; font-size:10pt;"><em>Figura 1. Hitos de la evaluación de la preparación. Fuente: material del curso, CN_T7 Evaluate Readiness, diapositiva 6.</em></div>

**Parte más difícil:** considero que es **lograr el consenso y el compromiso real de los actores locales sin conflictos**. Las dinámicas políticas y personales pueden generar disputas sobre quién opera la red o dónde se alojan los nodos, y eso divide a la población. Se puede enfrentar con reuniones públicas transparentes, presentando datos técnicos y económicos de forma neutral e incorporando los ajustes que pida la comunidad.

### 2. Sobre los niveles micro, meso y macro. Enumera ejemplos de organizaciones o instituciones micro y macro en tu contexto. Describe brevemente alguna organización meso (quiénes son, y si existe conexión con los niveles micro y macro objetivo).

- **Micro:** la comunidad local que opera, posee y usa la red.
- **Meso:** organizaciones que actúan como puente, con apoyo técnico, legal o de capacitación.
- **Macro:** entidades estatales, reguladoras o de la industria que definen políticas e influyen en el sector.

| Organización / Institución | Nivel | Rol |
| --- | --- | --- |
| Asamblea comunal y autoridades originarias (Mallkus) | Micro | Gobierno local, definición de necesidades y lugar de los nodos |
| Unidad educativa y junta escolar | Micro | Usuarios principales y posible punto de acceso |
| Posta de salud | Micro | Usuaria para comunicación y emergencias |
| Asociación local de productores | Micro | Usuaria para información de precios y venta de productos |
| ATT (Autoridad de Regulación y Fiscalización de Telecomunicaciones y Transportes) | Macro | Regula el sector y otorga licencias |
| Viceministerio de Telecomunicaciones | Macro | Formula las políticas públicas de telecomunicaciones |
| Entel | Macro | Operador estatal y posible proveedor del enlace a Internet |
| Gobierno Autónomo Departamental de La Paz | Macro | Autoridad departamental que puede apoyar el proyecto |

Otros ejemplos en Bolivia son, a nivel micro, la comunidad de los Mosetenes y las comunidades de Ixiamas; y a nivel meso, el Instituto Técnico Severiano Bermúdez (El Alto) y la Alcaldía de Ixiamas.

**Organización meso: Universidad Mayor de San Andrés (UMSA).** Es la universidad pública de La Paz, que puede participar mediante sus carreras y estudiantes voluntarios. Puede conectar los dos niveles:

- **Con el nivel micro:** apoyando con el diseño técnico y la capacitación de los comunarios, para que la red sea autónoma.
- **Con el nivel macro:** orientando a la comunidad para adecuar el proyecto a la normativa y relacionarse con la ATT y el Viceministerio.

### 3. Nos referimos a las redes comunitarias como una herramienta. ¿Qué significa esto para ti?

Para mí significa que la tecnología no es el objetivo final, sino un **medio** para reducir la brecha digital. Instalar antenas o routers no tiene sentido por sí solo: su valor está en satisfacer necesidades concretas de las personas. Con esta herramienta la comunidad podría:

1. **Impulsar la economía local:** vender quinua, chuño o artesanías y generar ingresos que reduzcan la migración a la ciudad.
2. **Mejorar la educación:** acceder a información para el aprendizaje escolar y la capacitación laboral.
3. **Fortalecer la cohesión social:** comunicarse fácilmente con familiares y seres queridos.

Para que realmente sirva hay una condición: los servicios y la infraestructura deben ajustarse a lo que la comunidad **valora, prioriza y puede pagar**.

## Paso 2: Definir funciones y servicios de la red comunitaria

### 1. Elabora un listado de necesidades y requerimientos de una comunidad indígena, para reducir la brecha digital.

| Código | Categoría | Necesidad | Requerimiento concreto |
| --- | --- | --- | --- |
| N1 | Conectividad | Acceder a la red troncal de Internet | Enlace troncal (radioenlace punto a punto o satelital) y distribución local Wi-Fi punto a multipunto |
| N2 | Organización | Gobernanza local transparente y con respaldo | Figura legal comunitaria validada por la asamblea y las autoridades originarias |
| N3 | Economía | Servicios de bajo costo, según la capacidad de pago | Tarifas asequibles con cupones o cuotas fijas |
| N4 | Energía | Suministro eléctrico continuo | Paneles solares con baterías para routers, antenas y nodos |
| N5 | Capacitación | Operar la red sin depender de técnicos de la ciudad | Formación práctica en instalación, configuración y reparación |
| N6 | Equipos | Hardware de red y dispositivos de acceso | Antenas receptoras (CPE), routers, puntos de acceso y computadoras en la escuela o centro comunal |
| N7 | Idioma y contenidos | Superar las barreras culturales y de idioma | Servidor local con contenidos y aplicaciones en aymara |
| N8 | Capacitación | Competencias digitales de la población | Talleres de alfabetización digital para estudiantes, productores y autoridades |
| N9 | Economía local | Dinamizar la producción y reducir la migración | Telefonía IP local y comercio electrónico de productos locales |

### 2. Con base a ese listado, propone los servicios que podrían ofrecerse desde una red comunitaria.

![[informe EPRC-12-12-2026_23-07-49.png]]

<div style="text-align:center; font-size:10pt;"><em>Figura 2. De las necesidades a los servicios de la red. Fuente: material del curso, CN_T2 Define Functions Services, diapositiva 2.</em></div>

| Servicio | Cubre | Beneficio | ¿Funciona sin Internet? | Prioridad |
| --- | --- | --- | --- | --- |
| Acceso a Internet con cupones asequibles | N1, N3, N6 | Conecta a las familias según su capacidad de gasto | No | Alta |
| Servidor local de contenidos educativos y culturales | N7, N8 | Bibliotecas, videos y manuales agrícolas, también en aymara, sin gastar ancho de banda externo | Sí | Alta |
| Alfabetización digital y soporte técnico local | N5, N8 | Autonomía para mantener y aprovechar la red | Sí | Alta |
| Telefonía IP local y comunicación de emergencias | N1, N9 | Llamadas entre hogares, escuela y posta de salud | Sí | Media |
| Centro comunal con computadoras e impresión | N6 | Apoyo a trámites y tareas escolares | Sí, excepto la navegación web | Media |
| Catálogo digital y comercio comunitario | N7, N9 | Promueve quinua, chuño y artesanías | Sí el catálogo; no las ventas externas | Media |

La gobernanza comunal (N2) y la energía solar con respaldo (N4) no son servicios para el usuario, sino **condiciones de base** para que todos los anteriores funcionen.

<div style="page-break-after: always;"></div>

# Tarea 2

## Paso 3: Identificar los requisitos tecnológicos

### 1. Con base al mapeo de servicios necesarios identificados en la Tarea semana 1, Paso 2, haz un listado de los equipos y otros servicios colaterales que podrías necesitar.

**Supuestos:** unas 80 familias (cerca de 350 habitantes), con un centro poblado (plaza, escuela y sede comunal) y viviendas dispersas en un radio de 1 a 3 km. El nodo central se ubica en la escuela o sede comunal. Las cantidades son estimadas. Cada usuario o cliente requiere su propia antena receptora y router; al inicio se consideran 40 hogares y 6 instituciones o comercios.

![[informe EPRC-12-12-2026_23-06-38.png]]

<div style="text-align:center; font-size:10pt;"><em>Figura 3. Arquitectura de una red comunitaria. Fuente: material del curso, CN_T3 Technology Requirements, diapositiva 3.</em></div>

| Equipo | Función | Servicio que soporta | Cantidad |
| --- | --- | --- | --- |
| Router gateway | DHCP, NAT, control de tráfico y gestión de cupones | Internet con cupones | 1 |
| Radios punto a punto | Enlace troncal hasta el punto de acceso a la red | Internet | 2 (un par) |
| Radios sectoriales punto a multipunto | Distribución desde el nodo central | Internet, contenidos, telefonía, comercio | 2 a 3 |
| Antenas receptoras (CPE) | Recepción en cada usuario o cliente | Internet, telefonía | 46 |
| Routers domésticos | Red interna de cada usuario o cliente | Internet, telefonía | 46 |
| Puntos de acceso Wi-Fi | Cobertura en plaza, escuela y posta | Internet, alfabetización, centro comunal | 3 a 4 |
| Servidor local | Contenidos en aymara y catálogo de productos | Contenidos, comercio | 1 |
| Central telefónica IP (PBX) | Llamadas internas y de emergencia | Telefonía IP | 1 (puede integrarse al servidor) |
| Switches Ethernet | Conexión cableada en el nodo y centro comunal | Todos | 2 |
| Computadoras de escritorio | Uso comunitario, capacitación y trámites | Alfabetización, centro comunal | 4 a 6 |
| Impresora multifuncional | Impresión, escaneo y fotocopias | Centro comunal | 1 |

| Servicio colateral | Descripción | Tipo de gasto |
| --- | --- | --- |
| Energía solar y respaldo | Paneles, reguladores, inversores y baterías | Inicial; recurrente por mantenimiento y reposición de baterías |
| Instalación física | Cableado, tubería de protección y gabinetes de intemperie | Inicial |
| Torres, mástiles y protección eléctrica | Altura para línea de vista, pararrayos, puesta a tierra y supresores de picos | Inicial; inspecciones periódicas |
| Enlace a Internet | Instalación y ancho de banda contratado | Inicial y pago mensual |
| Mantenimiento y administración | Estipendio del técnico local y del administrador | Recurrente |
| Capacitación | Formación de operadores y talleres para la comunidad | Inicial y recurrente |
| Licencias | Trámites y pagos ante la ATT | Inicial y recurrente, según la licencia |

## Paso 4: Identificar los requisitos de telecomunicaciones

### 1. ¿Cuáles son los factores más determinantes a la hora de identificar una banda de espectro adecuada para establecer una red comunitaria?

1. **Marco regulatorio:** define qué bandas se pueden usar legalmente y con qué trámites.
2. **Costo y disponibilidad de equipos:** el hardware debe ser asequible y fácil de conseguir, como los equipos Wi-Fi.
3. **Alcance y propagación:** las frecuencias bajas llegan más lejos y atraviesan mejor los obstáculos; las altas exigen línea de vista.
4. **Interferencia:** una banda saturada reduce el rendimiento, por lo que conviene medir su ocupación en la zona.
5. **Ancho de banda:** las frecuencias altas permiten canales más anchos y mayor velocidad.

| Banda | Condición en Bolivia | Alcance | Interferencia | Uso recomendado |
| --- | --- | --- | --- | --- |
| 2.4 GHz | Uso libre | Mayor | Alta | Acceso de los usuarios por Wi-Fi |
| 5 GHz (o 5.8 GHz) | Uso libre | Medio | Baja a moderada | Enlaces direccionales |
| TVWS (espacios libres de TV) | Requiere confirmación regulatoria | Muy alto | Baja | Terrenos accidentados |
| 6 GHz | Aún no liberada en Bolivia | Corto | Baja | No se considera |

**Elección para el altiplano de La Paz:** **2.4 GHz** para el acceso Wi-Fi de los usuarios, por su alcance y compatibilidad con casi todos los celulares; y **5 GHz** para el enlace troncal y la distribución punto a multipunto hacia las antenas receptoras, aprovechando que el terreno plano facilita la línea de vista.

### 2. ¿Averigua cuáles son los tipos de licencias más comunes que se requieren para establecer/operar una red comunitaria en tu país?

En Bolivia el ente regulador es la **ATT**. Según los componentes que se operen, las licencias más comunes son:

| Licencia                        | Para qué sirve                                     | Quién la otorga                               |
| ------------------------------- | -------------------------------------------------- | --------------------------------------------- |
| Servicios de telecomunicaciones | Prestar el servicio de conectividad a los usuarios | ATT                                           |
| Espectro                        | Transmitir en bandas reguladas                     | ATT                                           |
| Despliegue de infraestructura   | Instalar torres, mástiles y cableado               | Gobiernos locales u otra autoridad competente |

![[informe EPRC-12-12-2026_23-20-43.png]]

<div style="text-align:center; font-size:10pt;"><em>Figura 4. Factores que determinan el tipo de licencia. Fuente: material del curso, CN_T4 Telecom Requirements, diapositiva 10.</em></div>

Las bandas de 2.4 y 5 GHz son de uso libre y la red puede cobrar tarifas para cubrir su operación.

> **Nota complementaria (fuente externa a la materia):** el art. 12 del DS 1391, modificado por el DS 4286, permite cobrar por servicios en bandas libres solo en redes que operan exclusivamente en áreas rurales, y exige tramitar la licencia ante la ATT. Los requisitos vigentes deben confirmarse con la ATT.

<div style="page-break-after: always;"></div>

# Tarea 3

## Paso 5: Analizar la sostenibilidad financiera

### 1. En función de los requerimientos establecidos en la asignación de equipamientos y servicios colaterales, haz una estimación de los costos asociados, tanto iniciales (de inversión o capital) como recurrentes (de operación).

Los precios son referenciales y deben confirmarse con cotizaciones. Salvo el radioenlace punto a punto y la fibra óptica, los montos, usuarios y horas son **supuestos propios**. Tipo de cambio usado (dato externo): aproximadamente Bs 12 por dólar, diciembre de 2026.

| Inversión inicial (CAPEX) | Cantidad | Unitario (USD) | Subtotal (USD) |
| --- | --- | --- | --- |
| Router gateway | 1 | 150 | 150 |
| Radios punto a punto 5 GHz | 2 | 200 | 400 |
| Radios sectoriales | 3 | 250 | 750 |
| Antenas receptoras (CPE) | 46 | 80 | 3.680 |
| Routers domésticos | 46 | 30 | 1.380 |
| Puntos de acceso Wi-Fi | 4 | 120 | 480 |
| Servidor local con PBX | 1 | 500 | 500 |
| Switches Ethernet | 2 | 100 | 200 |
| Computadoras de escritorio | 5 | 450 | 2.250 |
| Impresora multifuncional | 1 | 300 | 300 |
| Sistema solar con baterías | 2 | 1.200 | 2.400 |
| Mástiles, protección eléctrica y tubería | 1 lote | 1.500 | 1.500 |
| Instalación y montaje | 1 lote | 800 | 800 |
| Capacitación inicial | 1 programa | 500 | 500 |
| Licencias y trámites | 1 gestión | 200 | 200 |
| **Total** |  |  | **15.490 (aprox. Bs 186.000)** |

| Operación mensual (OPEX) | Bs |
| --- | --- |
| Enlace a Internet (fibra óptica troncal de 200 Mbps) | 200 |
| Estipendio del técnico local (40 horas) | 1.000 |
| Estipendio del administrador (20 horas) | 500 |
| Consumibles e insumos | 300 |
| Fondo de reserva (15% de la operación) | 300 |
| **Total** | **2.300 (aprox. USD 192)** |

La opción principal es la fibra óptica troncal, cuyo ancho de banda la red redistribuye a la comunidad. Si no hubiera fibra ni radioenlace posible, la alternativa es el Internet satelital (Starlink), con un costo mayor y sujeto a cuota de datos.

### 2. Reflexiona sobre los probables servicios que podrías ofrecer y los precios que podrías proponer.

| Servicio | Precio | Usuarios estimados | Ingreso mensual (Bs) |
| --- | --- | --- | --- |
| Internet en el hogar | Bs 40 al mes | 40 familias | 1.600 |
| Cupones Wi-Fi en plaza y escuela | Bs 3 por día | 150 cupones | 450 |
| Instituciones y comercios | Bs 100 al mes | 6 | 600 |
| Impresiones | Bs 0,50 por página | 200 páginas | 100 |
| Telefonía local y contenidos en aymara | Gratuito | Toda la comunidad | 0 |
| **Total** |  |  | **2.750** |

Los ingresos cubren la operación y el fondo de reserva, con un margen de Bs 450, siempre que se logren estos usuarios. La proyección se debe revisar en un horizonte de 24 meses.

La reserva de Bs 300 **no alcanza para reponer todo el equipo**: suponiendo una renovación en cinco años, se requerirían cerca de Bs 2.800 al mes. Por eso la inversión inicial y los reemplazos grandes (baterías, paneles, computadoras) deberían apoyarse en subvenciones o cooperación, y las tarifas destinarse sobre todo a la operación. Las tarifas tienen que validarse con la comunidad.

## Paso 6: Definir la estructura organizativa

### 1. De acuerdo a las regulaciones locales de tu país, ¿cuál crees que es la figura legal que mejor se acomodaría para administrar una red comunitaria?


![[informe EPRC-12-12-2026_23-08-44.png]]

<div style="text-align:center; font-size:10pt;"><em>Figura 6. Vehículos legales según el curso; para este caso se propone además la cooperativa. Fuente: CN_T6 Organizational Structure, diapositiva 2.</em></div>

| Figura | Ventaja | Desventaja |
| --- | --- | --- |
| Organización indígena (ayllu) | Legitimidad y gobierno propio | Puede requerir otra figura para trámites y cobros |
| Cooperativa | Propiedad colectiva y decisión democrática | Trámites y fiscalización más complejos |
| Asociación civil sin fines de lucro | Útil para recibir donaciones | Menor participación económica de los usuarios |
| Empresa privada | Agilidad para operar | Puede priorizar el lucro |

Considero que la mejor figura es una **cooperativa**, respaldada por la asamblea del ayllu. Es una alternativa común y conveniente, sobre todo si ya existe una en la comunidad; si no, una asociación sin fines de lucro también es una buena opción. Además, el modelo de un socio, un voto es afín a las decisiones colectivas y permite reinvertir los excedentes en la red.

### 2. Ya sea que conozcas una comunidad indígena o te la imagines en el contexto de tu país, ¿qué estructura organizativa crees que se adecuaría para un funcionamiento eficiente, pero a la vez austero?

| Rol | Función | Quién lo asume | Condición |
| --- | --- | --- | --- |
| Responsable técnico | Mantenimiento, configuración y fallas | Joven capacitado de la comunidad | Estipendio, 40 horas al mes |
| Administrador | Cobros, contabilidad y pago del enlace | Comunario elegido por la asamblea | Estipendio, 20 horas al mes |
| Coordinador comunitario | Representación y nexo con entidades externas | Autoridad originaria por turno | Voluntario, 10 horas al mes |

Las decisiones importantes (tarifas, servicios e infraestructura) se aprueban en **asamblea comunal**, previa consulta con las autoridades originarias. El administrador rinde cuentas cada dos meses en asamblea abierta, con el libro de ingresos y gastos a disposición de todos.

## Paso 7: Evaluar el grado de preparación de la red e involucrar a las partes interesadas

### 1. Identifica cuáles serían las entidades o personas, y a qué partes interesadas perteneces, para ser tomadas en cuenta en las decisiones de la comunidad.

| Actor | Nivel | Influencia | Decisiones en las que participa |
| --- | --- | --- | --- |
| Asamblea comunal y autoridades originarias | Micro | Alta | Implementación, tarifas, sitios de antenas y gobierno |
| Familias usuarias | Micro | Alta | Necesidades, tarifas y adopción |
| Técnico y administrador local | Micro | Media | Mantenimiento, soporte y cupones |
| UMSA y otras organizaciones de apoyo | Meso | Media | Asesoría y capacitación |
| Estudiantes de Ingeniería Electrónica | Meso | Media | Diseño técnico, viabilidad y capacitación |
| Proveedor de Internet | Macro | Media | Punto de conexión y condiciones del enlace |
| ATT y Viceministerio de Telecomunicaciones | Macro | Alta | Licencias, frecuencias y políticas |

Como estudiante de Ingeniería Electrónica pertenezco al **nivel meso**: aporto conocimiento técnico y sirvo de puente entre la comunidad y el sector de telecomunicaciones, sin reemplazar las decisiones que corresponden a la asamblea.

### 2. Reflexiona y anota dos estrategias que utilizarías para socializar los resultados de la evaluación de la preparación a las partes interesadas que identificaste en el punto anterior.

![[informe EPRC-12-12-2026_23-09-56.png]]

<div style="text-align:center; font-size:10pt;"><em>Figura 7. Prueba de consenso previa al despliegue. Fuente: material del curso, CN_T7 Evaluate Readiness, diapositiva 8.</em></div>

**Estrategia 1: Asamblea comunal de validación**

- **Objetivo:** informar los resultados y lograr la aprobación de la comunidad.
- **Público:** autoridades originarias, familias y población en general.
- **Pasos:** coordinar con las autoridades, exponer servicios, costos y roles, debatir y firmar el acta.
- **Idioma y materiales:** principalmente aymara con apoyo en castellano; papelógrafos, mapas de cobertura y parlante.
- **Costo aproximado:** Bs 150.
- **Observaciones:** se registran en el libro de actas.

**Estrategia 2: Taller por grupos con demostración práctica**

- **Objetivo:** revisar en detalle tarifas, aspectos técnicos y organización.
- **Público:** jóvenes candidatos a técnicos, profesores, productores, comerciantes y entidades de apoyo.
- **Pasos:** convocar a cada grupo, mostrar una antena y un router, simular los cupones y el servidor local, y ajustar propuestas.
- **Idioma y materiales:** castellano con síntesis en aymara; cartillas ilustradas y equipos de muestra.
- **Costo aproximado:** Bs 200.
- **Observaciones:** formularios y fichas de grupo, que sirven para ajustar el diseño y el plan financiero.