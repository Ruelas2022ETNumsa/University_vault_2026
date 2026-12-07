# limpio.md: plan para generar el informe en Word, por partes

**Creado:** 7-dic-2026 (sesión 11).
**Qué es:** guía de trabajo para pasar `informe.md` a archivos Word (.docx), una sección por vez. Este archivo no es el informe: dice cómo se genera y con qué estilo, para que todas las partes salgan iguales.

---

## 1. Reglas de trabajo

- **La base es `informe.md`.** El texto se toma de ahí, tal cual. Al pasar a Word se cambia el formato, no el contenido.
- **Se va por partes:** sección 1, luego 2, 3, 4, 5 y 6, y al final la portada, la guía APA y el anexo. Un archivo Word por parte (`informe_s1.docx`, `informe_s2.docx`, etc.). No se pasa a la siguiente hasta que el usuario confirme la anterior.
- **Si en el texto se ve un error, un dato dudoso o algo que falta**, Claude lo avisa en el chat y no lo corrige en el Word por su cuenta. Las correcciones de contenido se hacen primero en `informe.md` (con el aviso «cambios masivos, bk necesario» y el respaldo `informe 22.md`) y después se regenera el Word.
- **Marcas pendientes:** todo lo que va entre corchetes (`[verificar]`, `[pendiente]`, `[cita pendiente]`, `[Autor pendiente]`, etc.) se mantiene en el Word, resaltado en amarillo, para que no se pasen por alto. No se borran ni se rellenan con datos inventados. El «s. f.» es APA válido y no se resalta; solo queda resaltado donde acompaña a «[pendiente]».
- **Al final, el usuario junta todo** en un solo documento. Por eso cada parte debe salir con el mismo estilo (sección 3) y sin portada, índice ni numeración de página propia.

## 2. Imágenes

- **Las imágenes que ya están puestas en `informe.md`** (los embeds de Obsidian como `![[informe de paso-….png]]`): las pega el usuario. En el Word se deja un recuadro visible con el texto `[PEGAR IMAGEN: nombre-del-archivo.png]`, con su pie ya escrito debajo.
- **Imágenes nuevas desde la web:** si Claude puede obtenerlas, las coloca. Solo se usan imágenes con licencia abierta (CC BY, CC BY-SA o similar), nunca de páginas con derechos reservados (por ejemplo, la página de Pybricks, © 2026, o LEGO Ideas). Cada una lleva su pie APA con la nota «Adaptado de…», autores, año, revista, DOI y licencia. Antes de usarla se confirma la licencia en el artículo.
- **Si Claude no puede descargarla** (el entorno solo permite algunos dominios), deja el recuadro `[PEGAR IMAGEN: …]` con la fuente exacta (artículo, figura y página) y el pie ya escrito, para que el usuario la pegue. Otra vía: que el usuario indique la ruta del PDF en su equipo y Claude extraiga la figura de ahí.
- **Imágenes propias** (fotos, capturas, diagramas): pie «Elaboración propia». Los diagramas simples los puede generar Claude.
- **Numeración:** mientras se genera por partes, los pies llevan «Figura N.» (sin número), como ya está en `informe.md`. Los números se asignan al final, por orden de aparición, cuando el usuario junte todo (lote 7 de `pendientes.md`). Las tablas conservan su número actual (Tabla 1 a 5); la tabla de 3.3 no tiene número ni título y queda marcada `[pendiente: número y título]`. Al numerarla, las Tablas 2 a 5 pasan a 3 a 6.

## 3. Estilo del informe

Estilo tomado de cómo está escrito `informe.md`; se aplica igual en todas las partes.

### 3.1 Normas

- **APA 7** en citas, referencias, tablas y figuras.
- **Idioma:** español, redacción impersonal o en tercera persona (sin «yo»), tono académico y directo. Los términos en inglés van en cursiva la primera vez (*pick and place*, *broadcast*, *smart sensors*).
- **Acrónimos:** se definen en el texto la primera vez y se listan en el Anexo A.

### 3.2 Citas y referencias

- **En el texto:** `(Autor, año)`. Con dos autores se unen con «y» (Suhaeb y Risal, 2024); con tres o más, «et al.» (Dang et al., 2026). Con página: `(Autor, año, p. 508)`.
- **Sin fecha:** «s. f.»; si hay varias del mismo autor, s. f.-a, s. f.-b, etc. (Pybricks).
- **Citado en otra fuente:** se nombra el original y quien lo recoge.
- **Lista de referencias:** orden alfabético, sangría francesa, solo las fuentes citadas. Los DOI van como enlace (`https://doi.org/…`).

### 3.3 Números y símbolos

- Coma decimal y espacio antes del %: `84,28 %`, `97,28 %`.
- Espacio entre cifra y unidad: `85 ms`, `5500 mV`, `40 m`, `200 °/s`. Los ángulos sin espacio: `45°`.
- Miles de 5 cifras en adelante con espacio fino (`30 000 USD`); de 4 cifras sin espacio (`1000 USD`, `2075 USD`).
- Rangos con «a» en el texto (`de 85 a 110 ms`) y guion en las referencias (`pp. 503-512`).
- Ecuaciones en formato de ecuación de Word (en `informe.md` están como LaTeX en 4.1.3), centradas y con la variable en cursiva.
- GDL = grados de libertad; USD para dinero.

### 3.4 Estructura y títulos

- Numeración decimal igual a `informe.md`: 1, 1.1, 1.2; 4.1.1, 4.1.2, etc. No se cambia el orden ni los títulos (los fijó el docente).
- Niveles: título del informe; secciones (Título 1); subsecciones como 1.1 (Título 2); 4.1.1 (Título 3).
- **Subtítulos en negrita dentro de un párrafo** (por ejemplo «**Robótica educativa con LEGO y brazos de bajo costo.**»): se mantienen como texto en negrita al inicio del párrafo, no como títulos.
- Listas con viñetas o numeradas como en `informe.md`.

### 3.5 Tablas

- Encima: **Tabla N** en negrita, y debajo, el título en cursiva (*Antecedentes más cercanos al proyecto*).
- Debajo: `*Nota.*` en cursiva y el texto de la nota («Elaboración propia a partir de las fuentes citadas.»).
- Estilo APA: sin líneas verticales; línea horizontal arriba, bajo el encabezado y al final. Texto de la tabla más pequeño que el cuerpo. Encabezados en negrita.
- La tabla debe caber en el ancho de la página; si no, en horizontal solo esa página.

### 3.6 Figuras

- **Encima** de la imagen: **Figura N** en negrita y, debajo, el título en cursiva. (Provisionalmente, mientras no se numera: «Figura N.».)
- **Debajo:** `*Nota.*` con «Adaptado de «título» (Fig. X), por Autores, año, revista, volumen (DOI). Licencia.» o «Elaboración propia».
- Imagen centrada, con ancho máximo del texto. Los diagramas de bloques de 4.2 y 4.3 (hoy bloques de código) pasan a diagramas reales cuando el usuario lo decida (R-6).

### 3.7 Formato de página y tipografía (propuesta, confirmar con el docente: P-22)

- Hoja A4 o Carta según pida el docente (por defecto A4), márgenes de 2,54 cm.
- Letra: Times New Roman 12 pt (la de APA 7 para trabajos de estudiante; alternativa admitida: Calibri 11).
- Interlineado doble y sin espacio extra entre párrafos, con sangría de 1,27 cm en la primera línea de cada párrafo; en tablas y notas, interlineado sencillo.
- Alineación a la izquierda (no justificada). Referencias con sangría francesa.
- Títulos: Título 1 centrado en negrita; Título 2 a la izquierda en negrita; Título 3 a la izquierda en negrita cursiva. Mismo tamaño que el cuerpo.
- Número de página arriba a la derecha (lo agrega el usuario al juntar todo).

## 4. Flujo por sección

1. El usuario indica la sección («vamos con la sección 1»).
2. Claude lee esa sección en `informe.md` y avisa de errores o dudas que vea (sin cambiarlos).
3. Claude genera el Word de esa parte con el estilo de la sección 3 y deja los recuadros de imagen según la sección 2.
4. Claude entrega el archivo y dice, en una línea, qué imágenes hay que pegar y qué marcas pendientes quedan.
5. El usuario revisa, pega sus imágenes y confirma; se pasa a la sección siguiente.
6. Al terminar todas, el usuario junta los archivos, numera figuras y tablas y agrega portada y numeración de página.

## 5. Orden de las partes

| Parte | Contenido en `informe.md` | Archivo Word | Estado |
| ----- | ------------------------- | ------------ | ------ |
| 1 | 1. Introducción y antecedentes (1.1, 1.2, Tabla 1) | `informe_s1.docx` | **generado (7-dic, sesión 11)**; falta que el usuario pegue las imágenes y revise |
| 2 | 2. Objetivo (2.1 a 2.5) | `informe_s2.docx` | **generado (7-dic, sesión 11)**; sin imágenes |
| 3 | 3. Justificación (3.1 a 3.3) | `informe_s3.docx` | **generado (7-dic, sesión 11)**; sin imágenes |
| 4 | 4. Desarrollo (4.1.1 a 4.4, Tablas 2 a 4) | `informe_s4.docx` | pendiente |
| 5 | 5. Conclusiones y recomendaciones (Tabla 5) | `informe_s5.docx` | pendiente |
| 6 | 6. Referencias, guía APA y Anexo A | `informe_s6.docx` | pendiente |
| 0 | Portada (autores, institución, docente, fecha: P-20) | lo arma el usuario al final | pendiente |

## 6. Registro de partes generadas

**Parte 1 (`informe_s1.docx`, 7-dic-2026):** texto de 1.1 y 1.2 igual a `informe.md`; Tabla 1 en estilo APA (sin líneas verticales, letra de 10 pt, encabezado repetido si pasa de página); Times New Roman 12 pt, interlineado doble, A4 con márgenes de 2,54 cm; títulos de nivel 1 centrados y de nivel 2 a la izquierda, ambos en negrita. Se ve en unas 6 páginas.
- **Imágenes a pegar (2):** `informe de paso-22-11-2026_23-31-13.png` (brazo LEGO con el celular como cámara) e `informe de paso-23-11-2026_00-10-13.png` (brazo con el hub 51515). Cada una tiene un recuadro amarillo, y su título y fuente quedan como `[pendiente]` porque en `informe.md` estas dos imágenes no tienen pie. El usuario debe dar el título y la fuente (o decir que son propias) para completarlos.
- **Imágenes nuevas de la web:** no se colocó ninguna. El entorno de Claude no puede descargar imágenes de las revistas, y el usuario aún no eligió la figura del punto 4 (brazo con cámara y segmentación por color: Hossain et al., 2026, o Intisar et al., 2021). Si la elige, va al final del primer párrafo de 1.1.
- **Cambios de formato respecto a `informe.md`:** los pies de figura van arriba de la imagen («Figura N» en negrita y el título en cursiva) y la nota debajo, según el punto 3.6. La referencia «Autor [pendiente], s. f.» queda con el corchete resaltado.
- **Sin cambios de contenido.** Pendientes de esta parte que siguen en `informe.md`: `[verificar en cada README]` (P-24), `[verificar GATT o difusión]` en la fila de Johnson de la Tabla 1 y «Autor [pendiente]» del proyecto de Tampere (P-12).

**Parte 2 (`informe_s2.docx`, 7-dic-2026):** texto de 2.1 a 2.5 igual a `informe.md`; objetivos específicos con lista numerada; alcance y limitaciones con viñetas (los encabezados en negrita de 2.4 se mantienen); unas 3 páginas.
- **Sin imágenes:** `informe.md` no tiene ninguna en la sección 2 y el usuario no eligió las propuestas (captura de la página web del prototipo en 2.3 y diagrama del flujo de la revisión en 2.5), así que quedan guardadas para después.
- **Dos ajustes menores de formato:** en el objetivo específico 5 la nota «Las pruebas de la IA sobre el brazo quedan como trabajo futuro» va en cursiva con sus corchetes, sin resaltar (es una aclaración, no una marca pendiente); en 2.5 se quitaron las comillas de código de «[verificar]» y «[pendiente]» y se dejó «“s. f.”» con comillas tipográficas, sin resaltar, porque ahí solo se explica qué marcas se usan.
- **Posibles ajustes de contenido que Claude vio y no tocó** (decidir antes de unir todo): 2.4 dice que los datos salen de consultas a NotebookLM y que «la verificación contra el texto completo de cada PDF está en curso», y el nombre NotebookLM aparece también en 2.3; el docente podría preferir una redacción menos ligada a herramientas. También 2.3 y 2.4 mencionan «otra materia» sin nombrarla (P-20).

**Parte 3 (`informe_s3.docx`, 7-dic-2026):** texto de 3.1 a 3.3 igual a `informe.md`; tabla de 3.3 en estilo APA (dos columnas, sin líneas verticales); unas 2 páginas.
- **Sin imágenes:** el usuario dejó para después las propuestas (foto de la tarea de referencia y captura de la prueba de detección en 3.2, y gráfico de costos en 3.3). Si las quiere, la foto va tras la frase «[verificar la descripción del cubo y de la base]» y el gráfico antes de la tabla de 3.3.
- **Marcas pendientes resaltadas (5):** `[cita pendiente: meta-análisis]` y el párrafo `[pendiente: nombre de la institución…]` en 3.1; `[pendiente: institución y asignatura]` y `[verificar la descripción del cubo y de la base]` en 3.2; `[Pendiente: sumar el costo real del montaje.]` en la fila Económico (P-20, P-21, R-8 y P-18).
- **Tabla de 3.3:** no tiene número ni título en `informe.md`; en el Word queda una línea resaltada `[pendiente: número y título de la tabla]` encima. Al numerarla, las Tablas 2 a 5 pasan a 3 a 6 (lote 7). Sin nota debajo, como en `informe.md`.
- **Sin cambios de contenido.** Cosas que Claude vio y no tocó: el párrafo de 3.1 que empieza «Los brazos robóticos de bajo costo…» es largo (se ve en una sola página de texto seguido) y 3.2 repite la idea de «otra materia» de 2.3; la frase «una materia de carácter investigativo que requiere sustentar la implementación de IA» depende de cómo la pida el docente (P-22).

## 7. Imágenes ya decididas o propuestas (resumen de la sesión 11)

- **Sección 1:** ya están las dos imágenes de los brazos LEGO (una con celular montado y otra del 51515); el usuario las pega. La foto de internet del 51515 cubre el punto del esquema propio. Pendiente: figura del punto 4 (brazo con cámara y segmentación por color; Hossain et al., 2026, o Intisar et al., 2021) al final del primer párrafo de 1.1; y, opcionales, Capaldi (2024) Fig. 4A y una figura general de Yilmaz et al. (2025).
- **Sección 2:** propuestas guardadas para después (captura de la página web del prototipo en 2.3; diagrama del flujo de la revisión en 2.5).
- **Sección 3:** propuestas guardadas para después (foto de la tarea de referencia y gráfico de costos).
- **Sección 4:** propuestas: Mohammed et al. (2023) Fig. 3 en 4.1.3; Capaldi (2024) Fig. 14B en 4.1.4; Mada Sanjaya et al. (2018) Fig. 7 en 4.1.7; diagramas propios en 4.2 y 4.3. Antes hay que identificar las tres imágenes sin pie de 4.1.6 y 4.1.9.
