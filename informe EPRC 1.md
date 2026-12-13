<div style="text-align:center; font-size:20pt; line-height:1.3;">

UNIVERSIDAD MAYOR DE SAN ANDRES<br>FACULTAD DE INGENIERIA

</div>

![[informe EPRC-12-12-2026_19-40-11.png|150]]

<br>

<div style="text-align:center; font-size:16pt;">

INGENIERIA ELECTRÓNICA

</div>

<div style="text-align:center; font-size:24pt; font-weight:bold; line-height:1.3;">

C...<br>I...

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

**Organización meso: Internet Society, Capítulo Bolivia.** Es el capítulo local de una organización internacional sin fines de lucro que promueve un Internet abierto y accesible, y que apoya redes comunitarias. Sí existe conexión con los otros niveles:

- **Con el nivel micro:** puede capacitar a los comunarios en alfabetización digital y mantenimiento, para que la red sea autónoma. Ha trabajado en redes comunitarias en el país, como la documentada para la comunidad de Salinas.
- **Con el nivel macro:** puede dialogar con la ATT y el Viceministerio para adecuar los proyectos a la normativa. El capítulo implementó una red con apoyo de la ATT, junto a la Internet Society Foundation y voluntarios del Instituto Sebastián Obermaier.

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

**Supuestos:** unas 80 familias (cerca de 350 habitantes), con un centro poblado (plaza, escuela y sede comunal) y viviendas dispersas en un radio de 1 a 3 km. El nodo central se ubica en la escuela o sede comunal. Las cantidades son estimadas y las antenas receptoras cubren inicialmente solo viviendas o puntos alejados seleccionados.

| Equipo | Función | Servicio que soporta | Cantidad |
| --- | --- | --- | --- |
| Router gateway | DHCP, NAT, control de tráfico y gestión de cupones | Internet con cupones | 1 |
| Radios punto a punto | Enlace troncal hasta el punto de acceso a la red | Internet | 2 (un par) |
| Radios sectoriales punto a multipunto | Distribución desde el nodo central | Internet, contenidos, telefonía, comercio | 2 a 3 |
| Antenas receptoras (CPE) | Recepción en viviendas o nodos alejados | Internet, telefonía | 15 a 20 |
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
| Mantenimiento y soporte | Estipendio del técnico local | Recurrente |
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
| 2.4 GHz (2.400 a 2.483,5 MHz) | Uso libre, con condiciones | Mayor | Alta | Acceso de los usuarios por Wi-Fi |
| 5 GHz (5.250 a 5.350 y 5.725 a 5.850 MHz) | Uso libre, con condiciones | Medio | Baja a moderada | Enlaces direccionales |
| TVWS (espacios libres de TV) | Requiere confirmación regulatoria | Muy alto | Baja | Terrenos accidentados |

**Elección para el altiplano de La Paz:** **2.4 GHz** para el acceso Wi-Fi de los usuarios, por su alcance y compatibilidad con casi todos los celulares; y **5 GHz** para el enlace troncal y la distribución punto a multipunto hacia las antenas receptoras, aprovechando que el terreno plano facilita la línea de vista.

### 2. ¿Averigua cuáles son los tipos de licencias más comunes que se requieren para establecer/operar una red comunitaria en tu país?

En Bolivia el sector se rige por la **Ley 164** y su reglamento (**DS 1391**), y las licencias las otorga la **ATT**.

| Licencia | Para qué sirve | Norma |
| --- | --- | --- |
| Licencia única | Operar redes o prestar servicios de telecomunicaciones al público | Ley 164, art. 29; DS 1391, art. 37 |
| Licencia para uso de frecuencias | Usar frecuencias del espectro radioeléctrico | Ley 164, art. 32; DS 1391, art. 39 |
| Licencia de red privada | Redes propias que se extienden fuera del predio del propietario | Ley 164; DS 1391, art. 44 |
| Licencia de banda de uso libre en área rural | Prestar servicio al público con 2.4 o 5 GHz en zonas rurales | DS 1391, art. 12 (modificado por DS 4286) |

**Punto clave sobre las bandas libres:** el usuario común no necesita licencia, pero estas bandas no pueden usarse para prestar servicios al público con cobro. La excepción son los servicios prestados **exclusivamente en áreas rurales**, y aun así se debe tramitar la licencia ante la ATT. Estas licencias no dan exclusividad ni protección contra interferencias.

Por lo tanto, como la red propuesta cobra mediante cupones, necesitaría licencia de la ATT aunque use bandas libres. Los requisitos y plazos vigentes deben confirmarse directamente con la ATT.

<div style="page-break-after: always;"></div>

# Tarea 3

## Paso 5: Analizar la sostenibilidad financiera

### 1. En función de los requerimientos establecidos en la asignación de equipamientos y servicios colaterales, haz una estimación de los costos asociados, tanto iniciales (de inversión o capital) como recurrentes (de operación).

Los precios son referenciales y deben confirmarse con cotizaciones. Tipo de cambio usado: aproximadamente Bs 12 por dólar (diciembre de 2026).

| Inversión inicial (CAPEX) | Cantidad | Unitario (USD) | Subtotal (USD) |
| --- | --- | --- | --- |
| Router gateway | 1 | 150 | 150 |
| Radios punto a punto 5 GHz | 2 | 200 | 400 |
| Radios sectoriales | 3 | 250 | 750 |
| Antenas receptoras (CPE) | 20 | 80 | 1.600 |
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
| **Total** |  |  | **12.030 (aprox. Bs 144.000)** |

| Operación mensual (OPEX) | Bs |
| --- | --- |
| Enlace a Internet (referencia: plan satelital residencial) | 610 |
| Estipendio del técnico local (40 horas) | 1.000 |
| Estipendio del administrador (20 horas) | 500 |
| Consumibles e insumos | 300 |
| Fondo de reserva | 600 |
| **Total** | **3.010 (aprox. USD 250)** |

El plan de Internet que se contrate debe permitir compartir el servicio con la comunidad.

### 2. Reflexiona sobre los probables servicios que podrías ofrecer y los precios que podrías proponer.

| Servicio | Precio | Usuarios estimados | Ingreso mensual (Bs) |
| --- | --- | --- | --- |
| Internet en el hogar | Bs 50 al mes | 40 familias | 2.000 |
| Cupones Wi-Fi en plaza y escuela | Bs 3 por día | 150 cupones | 450 |
| Instituciones y comercios | Bs 100 al mes | 6 | 600 |
| Impresiones | Bs 0,50 por página | 200 páginas | 100 |
| Telefonía local y contenidos en aymara | Gratuito | Toda la comunidad | 0 |
| **Total** |  |  | **3.150** |

Para atender 40 hogares con 20 antenas, cada antena se comparte entre dos viviendas vecinas. Los ingresos cubren la operación con un margen pequeño (Bs 140), siempre que se logren estos usuarios.

La reserva de Bs 600 **no alcanza para reponer todo el equipo**: renovarlo en unos cinco años requeriría cerca de Bs 2.100 al mes. Por eso la inversión inicial y los reemplazos grandes (baterías, paneles, computadoras) deberían apoyarse en subvenciones o cooperación, y las tarifas destinarse sobre todo a la operación. Las tarifas tienen que validarse con la comunidad.

## Paso 6: Definir la estructura organizativa

### 1. De acuerdo a las regulaciones locales de tu país, ¿cuál crees que es la figura legal que mejor se acomodaría para administrar una red comunitaria?

| Figura | Ventaja | Desventaja |
| --- | --- | --- |
| Organización indígena (ayllu) | Legitimidad y gobierno propio | Puede requerir otra figura para trámites y cobros |
| Cooperativa | Propiedad colectiva y decisión democrática | Trámites y fiscalización más complejos |
| Asociación civil sin fines de lucro | Útil para recibir donaciones | Menor participación económica de los usuarios |
| Empresa privada | Agilidad para operar | Puede priorizar el lucro |

Considero que la mejor figura es una **cooperativa comunitaria de telecomunicaciones**, respaldada por la asamblea del ayllu. La Ley 164 reconoce expresamente a las entidades cooperativas y comunitarias como proveedoras de servicios de telecomunicaciones. Además, el modelo de un socio, un voto es afin a las decisiones colectivas y permite reinvertir los excedentes en la red.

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
| Internet Society y otras organizaciones de apoyo | Meso | Media | Asesoría, capacitación y financiamiento |
| Estudiantes de Ingeniería Electrónica | Meso | Media | Diseño técnico, viabilidad y capacitación |
| Proveedor de Internet | Macro | Media | Punto de conexión y condiciones del enlace |
| ATT y Viceministerio de Telecomunicaciones | Macro | Alta | Licencias, frecuencias y políticas |

Como estudiante de Ingeniería Electrónica pertenezco al **nivel meso**: aporto conocimiento técnico y sirvo de puente entre la comunidad y el sector de telecomunicaciones, sin reemplazar las decisiones que corresponden a la asamblea.

### 2. Reflexiona y anota dos estrategias que utilizarías para socializar los resultados de la evaluación de la preparación a las partes interesadas que identificaste en el punto anterior.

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