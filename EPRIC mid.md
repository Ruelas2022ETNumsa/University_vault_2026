<div style="text-align:center; font-size:20pt; line-height:1.3;">

UNIVERSIDAD MAYOR DE SAN ANDRÉS<br>FACULTAD DE INGENIERÍA

</div>

![[informe EPRC-12-12-2026_19-40-11.png|150]]

<br>

<div style="text-align:center; font-size:16pt;">

INGENIERÍA ELECTRÓNICA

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

> Caso de referencia: comunidad indígena aymara rural (hipotética) del altiplano de La Paz.

## Paso 1: Identificar a la comunidad y a los impulsores

### 1. ¿Cuáles serían las ventajas de evaluar la preparación antes de desarrollar la red y cuál sería la parte más difícil?

- **Identificar brechas reales:** priorizar lo que la comunidad necesita.
- **Reducir la politización:** encontrar impulsores neutrales.
- **Validar la sostenibilidad:** ajustar las cuotas a los ingresos de las familias.
- **Construir consenso:** involucrar a la población y a sus autoridades.

**Lo más difícil** es lograr el consenso y compromiso sin conflictos, porque puede haber disputas sobre quién opera la red o dónde van los nodos.

### 2. Niveles micro, meso y macro: ejemplos y una organización meso.

| Nivel | Organizaciones |
| --- | --- |
| Micro | Asamblea comunal y Mallkus, escuela, posta de salud, productores |
| Meso | UMSA |
| Macro | ATT, Viceministerio de Telecomunicaciones, Entel, Gobierno Departamental |

**UMSA (meso):** apoya a la comunidad con diseño y capacitación (conexión micro) y la orienta ante la ATT y el Viceministerio (conexión macro).

### 3. ¿Qué significa que las redes comunitarias son una herramienta?

Que la tecnología es un **medio y no un fin**: sirve para impulsar la economía local, mejorar la educación y fortalecer la comunicación, según lo que la comunidad valora, prioriza y puede pagar.

## Paso 2: Definir funciones y servicios

### 1. Necesidades y requerimientos para reducir la brecha digital.

| Necesidad | Requerimiento |
| --- | --- |
| Conectividad | Enlace troncal y distribución Wi-Fi |
| Gobernanza | Figura legal validada por la asamblea |
| Bajo costo | Cupones o cuotas fijas |
| Energía continua | Paneles solares y baterías |
| Operación local | Técnicos formados en la comunidad |
| Equipos | CPE, routers, puntos de acceso y computadoras |
| Idioma | Contenidos en aymara |
| Competencias digitales | Talleres de alfabetización |
| Economía local | Telefonía IP y comercio electrónico |

### 2. Servicios que podrían ofrecerse.

| Servicio | Beneficio | ¿Sin Internet? |
| --- | --- | --- |
| Internet con cupones | Acceso según la capacidad de pago | No |
| Servidor local en aymara | Contenidos sin gastar ancho de banda externo | Sí |
| Alfabetización y soporte técnico | Autonomía de la comunidad | Sí |
| Telefonía IP y emergencias | Llamadas entre hogares, escuela y posta | Sí |
| Centro comunal | Computadoras e impresión | Parcial |
| Catálogo comunitario | Promoción de productos locales | Parcial |

# Tarea 2

## Paso 3: Requisitos tecnológicos

### 1. Equipos y servicios colaterales necesarios.

**Supuestos:** 80 familias; al inicio se conectan 40 hogares y 6 instituciones o comercios.

![[informe EPRC-12-12-2026_23-06-38.png|550]]

*Arquitectura de una red comunitaria. Fuente: CN_T3 Technology Requirements, diapositiva 3.*

| Grupo | Equipos (cantidad) |
| --- | --- |
| Red | Router gateway (1), radios punto a punto (2), sectoriales (2 a 3), switches (2) |
| Usuarios | Antenas CPE (46), routers (46), puntos de acceso (3 a 4) |
| Servicios | Servidor con PBX (1), computadoras (4 a 6), impresora (1) |

**Colaterales:** energía solar, instalación, mástiles y protección eléctrica, enlace a Internet, mantenimiento, capacitación y licencias.

## Paso 4: Requisitos de telecomunicaciones

### 1. Factores para elegir la banda de espectro.

Regulación, costo de los equipos, alcance, interferencia y ancho de banda.

**Elección:** **2.4 GHz** para el acceso de usuarios, por su alcance y compatibilidad; y **5 GHz** para los enlaces, porque el altiplano facilita la línea de vista.

### 2. Tipos de licencias más comunes en Bolivia.

| Licencia | Quién la otorga |
| --- | --- |
| Servicios de telecomunicaciones | ATT |
| Espectro (bandas reguladas) | ATT |
| Despliegue de infraestructura | Gobierno local u otra autoridad |

Las bandas de 2.4 y 5 GHz son de uso libre. Según una fuente externa a la materia (DS 1391, modificado por DS 4286), cobrar en bandas libres se permite en redes exclusivamente rurales, con licencia ante la ATT.

# Tarea 3

## Paso 5: Sostenibilidad financiera

### 1. Costos iniciales y recurrentes (referenciales).

| Inversión (CAPEX) | USD |
| --- | --- |
| Equipos de red y usuarios | 6.840 |
| Servidor, switches, computadoras e impresora | 3.250 |
| Energía solar, mástiles e instalación | 4.700 |
| Capacitación y licencias | 700 |
| **Total** | **15.490 (aprox. Bs 186.000)** |

| Operación mensual (OPEX) | Bs |
| --- | --- |
| Enlace a Internet (fibra, 200 Mbps) | 200 |
| Técnico y administrador | 1.500 |
| Consumibles | 300 |
| Fondo de reserva | 300 |
| **Total** | **2.300** |

### 2. Servicios y precios propuestos.

| Servicio | Precio | Ingreso mensual (Bs) |
| --- | --- | --- |
| Internet en 40 hogares | Bs 40 al mes | 1.600 |
| 150 cupones Wi-Fi | Bs 3 por día | 450 |
| 6 instituciones y comercios | Bs 100 al mes | 600 |
| 200 impresiones | Bs 0,50 por página | 100 |
| **Total** |  | **2.750** |

Queda un margen de Bs 450. La reserva no alcanza para renovar todo el equipo, por lo que los reemplazos grandes requieren subvenciones.

## Paso 6: Estructura organizativa

### 1. Figura legal más adecuada.

**Cooperativa** respaldada por la asamblea del ayllu: permite propiedad colectiva, un socio un voto y reinvertir los excedentes.

### 2. Estructura eficiente y austera.

| Rol | Función | Condición |
| --- | --- | --- |
| Responsable técnico | Mantenimiento y fallas | Estipendio, 40 h al mes |
| Administrador | Cobros y contabilidad | Estipendio, 20 h al mes |
| Coordinador comunitario | Representación | Voluntario, 10 h al mes |

Las decisiones importantes se aprueban en asamblea, y el administrador rinde cuentas cada dos meses.

## Paso 7: Partes interesadas

### 1. Actores a tomar en cuenta y a cuál perteneces.

- **Micro:** asamblea y autoridades, familias, técnico y administrador.
- **Meso:** UMSA y estudiantes de Ingeniería Electrónica.
- **Macro:** proveedor de Internet, ATT y Viceministerio.

Pertenezco al **nivel meso**: aporto conocimiento técnico y sirvo de puente.

### 2. Dos estrategias de socialización.

![[informe EPRC-12-12-2026_23-09-56.png|500]]

*Prueba de consenso. Fuente: CN_T7 Evaluate Readiness, diapositiva 8.*

1. **Asamblea comunal de validación:** en aymara y castellano, con papelógrafos y mapas, para aprobar servicios, costos y roles (aprox. Bs 150).
2. **Talleres por grupos:** demostración de antenas, router y cupones, para ajustar el diseño (aprox. Bs 200).
