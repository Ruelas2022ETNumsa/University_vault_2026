# Guion de exposición: Brazo robótico LEGO con visión

**Estudiante:** Mijahel Alexander Ruelas Machicado
**Duración estimada:** 19 a 21 minutos (15 diapositivas, unos 1 a 1,5 min cada una; el video suma unos 40 segundos)
**Glosario:** al final de cada diapositiva, encima de la línea separadora, hay una lista con los términos que aparecen por primera vez en ella.
**Cómo usarlo:** el texto está escrito para leerse en voz alta. Lo que va en *cursiva entre corchetes* es una indicación para vos, no se lee.

---

## Diapositiva 1. Portada (≈ 0:40)

Buenos días/tardes. Mi nombre es Mijahel Alexander Ruelas Machicado, soy estudiante de Ingeniería Electrónica de la Universidad Mayor de San Andrés.

Hoy les presento mi proyecto: un brazo robótico armado con LEGO, al que se le quiere agregar visión por computadora e inteligencia artificial, usando un ESP32 y el firmware Pybricks.

Antes de empezar, una aclaración importante: este es un trabajo principalmente documental. Reviso la literatura y propongo una arquitectura de integración. La IA todavía no está probada sobre el brazo; eso queda como trabajo futuro.

*[Señalar la foto: es el prototipo real.]*

**Glosario de esta diapositiva** *(no se lee)*
- **ESP32** = microcontrolador (chip) con Wi-Fi y Bluetooth, del fabricante Espressif
- **Pybricks** = firmware alternativo para hubs LEGO, se programa en MicroPython
- **Firmware** = programa interno que hace funcionar un dispositivo
- **IA** = inteligencia artificial

---

## Diapositiva 2. Contexto y antecedentes (≈ 1:30)

Empecemos por el contexto. Un brazo robótico que recoge un objeto y lo coloca en otro lugar, lo que se llama *pick and place*, es una de las aplicaciones más comunes de la robótica. Para que el brazo sepa dónde está el objeto, lo habitual es agregar una cámara. Esta foto muestra un montaje típico: una cámara fija sobre la zona de trabajo y una computadora que procesa la imagen.

Revisé la literatura y la agrupé en tres líneas.

La primera es la robótica educativa con LEGO. En el trabajo de Fernández Panadero se reportó que el 98 % de los estudiantes encuestados dijo haber aumentado sus conocimientos en robótica con kits LEGO.

La segunda es el control remoto con ESP32, casi siempre sin cámara. Por ejemplo, en el trabajo de Suhaeb y Risal se puso un servidor web en el ESP32 y se midieron entre 85 y 110 milisegundos de respuesta.

La tercera es la visión e inteligencia artificial. En el trabajo de Intisar se logró un 94,6 % de acierto con segmentación por color, y en el de Aucapiña e Iza se reportó un 97,28 % de acierto en la identificación de piezas con una red entrenada.

¿Por qué bajo costo? Porque un brazo industrial supera los 30 000 dólares y un kit educativo comercial, los 1000. Los montajes con visión que encontré cuestan desde menos de 80 hasta unos 164 dólares.

**Glosario de esta diapositiva** *(no se lee)*
- **Pick and place** = recoger y colocar: tomar un objeto y dejarlo en otro lugar
- **Servidor web** = programa que entrega páginas web a un navegador
- **Segmentación por color** = separar en la imagen los píxeles de un color determinado

---

## Diapositiva 3. La brecha (≈ 1:30)

Con esos antecedentes, ¿dónde está la brecha? Esta tabla compara los trabajos más cercanos en tres aspectos: si usan un hub LEGO con Pybricks, si usan un ESP32 como puente, y si tienen visión externa.

En los trabajos de Capaldi y de Dang ya se combinan una PC con visión y un ESP32, pero no usan hub LEGO. En LEGO Ideas y en el trabajo de Valk se da visión a un hub LEGO, pero sin ESP32. Y en el trabajo de Johnson se usa un ESP32 como puente hacia un hub Pybricks, pero en un tren, y solo transmite video, no lo procesa.

Cada trabajo tiene una parte de la cadena. Lo que no encontré documentado es la cadena completa: un brazo de cuatro grados de libertad, con hub LEGO 51515 y Pybricks, controlado desde una página web servida por un ESP32 y con un módulo de visión externo que le envíe las órdenes.

Por eso la novedad no es la cámara, ni la PC con visión, ni el puente por separado, sino unir todo. Y soy cauteloso: mi búsqueda no fue sistemática, y varios de estos proyectos son repositorios abiertos, no literatura arbitrada.

*[Señalar la última fila, la amarilla.]*

**Glosario de esta diapositiva** *(no se lee)*
- **Hub LEGO** = la caja programable del kit (el "cerebro"), con puertos para motores y sensores
- **PC** = computadora personal
- **Grados de libertad (GDL)** = movimientos independientes del brazo; aquí son cuatro: base, codo, muñeca y garra
- **Literatura arbitrada** = publicaciones revisadas por expertos antes de salir (revisión por pares)
- **Repositorio** = sitio en internet donde se guarda y comparte código (por ejemplo, GitHub)

---

## Diapositiva 4. Video de Valk (≈ 0:40)

*[Iniciar el video apenas aparezca la diapositiva. Dura unos 40 segundos: hablar durante los primeros 20 y dejar que termine.]*

Este es el trabajo de Valk, de Pybricks: un brazo LEGO, con la cámara de un celular, busca un objeto rojo, gira la base hasta centrarlo y lo toma.

Mi propuesta va en esa línea, pero con una cámara USB en una PC, el hub 51515 y el ESP32 enviando las órdenes.

*[Dejar que el video termine en silencio y pasar con: "Con esta idea en mente, veamos los objetivos".]*

**Glosario de esta diapositiva** *(no se lee)*
- **USB** = Universal Serial Bus (bus serie universal)

---

## Diapositiva 5. Objetivos y alcance (≈ 1:00)

El objetivo general es analizar las técnicas de visión e inteligencia artificial que se usan en brazos educativos de bajo costo, y proponer una arquitectura que las integre a mi prototipo LEGO con control remoto por ESP32.

Para lograrlo planteé cinco objetivos específicos: comparar los antecedentes; exponer los fundamentos teóricos; contrastar las técnicas según precisión, costo y requisitos; describir el prototipo como base experimental; y proponer la arquitectura con un plan de pruebas.

En cuanto al alcance: es una revisión documental, describo el prototipo ya implementado y propongo la arquitectura. Quedan fuera la validación experimental de la IA y la alimentación con batería.

**Glosario de esta diapositiva** *(no se lee)*
- **Validación experimental** = comprobar con pruebas reales que algo funciona

---

## Diapositiva 6. El hub LEGO y los motores (≈ 1:15)

Antes de entrar a la visión, quiero explicar las dos piezas del prototipo que quizás no todos conocen. La primera es el hub LEGO.

El hub LEGO Inventor 51515 es el cerebro del brazo: una caja con seis puertos donde se conectan motores y sensores. Tiene Bluetooth y, en mi caso, funciona con Pybricks, un firmware alternativo que se programa en MicroPython. En esta foto se ve el hub con los motores y sensores del kit. En el prototipo hay cuatro motores conectados.

Cada motor tiene un sensor de rotación. Eso significa que mide cuánto ha girado, así que el programa puede pedirle un ángulo y el motor llega a él, con una función llamada *run_target*. Esto es importante: el control de posición de los motores lo resuelve el propio firmware, no tuve que programar un controlador.

Y una limitación clave: en el prototipo el hub solo recibe. No procesa imágenes y no le responde al ESP32.

*[Señalar la foto del hub y luego la del motor.]*

**Glosario de esta diapositiva** *(no se lee)*
- **Bluetooth** = tecnología inalámbrica de corto alcance
- **MicroPython** = versión de Python para microcontroladores
- **Sensor de rotación** = mide cuánto ha girado el eje del motor, es decir, su ángulo
- **run_target** = función de Pybricks que lleva el motor a un ángulo pedido

---

## Diapositiva 7. El ESP32 (≈ 1:00)

La segunda pieza es el ESP32, un chip con Wi-Fi y Bluetooth de bajo consumo.

Funciona como puente entre el celular y el hub. Crea su propia red Wi-Fi y sirve una página web que el celular abre con el navegador, sin instalar ninguna aplicación. Cuando toco un botón, la página envía la orden al ESP32 por Wi-Fi, con HTTP. El ESP32 la traduce a una tupla, con articulación, ángulo e identificador de orden, y la emite por Bluetooth en modo difusión, sin conexión, hacia el hub. Es el esquema que se ve arriba: celular, ESP32 y hub.

¿Por qué importa esto para la propuesta? Porque la PC con visión va a usar esas mismas rutas web. Va a reemplazar al operador humano, y el hub no necesita cambios.

*[Señalar el esquema Celular, ESP32, Hub.]*

**Glosario de esta diapositiva** *(no se lee)*
- **Wi-Fi** = red inalámbrica local
- **HTTP** = HyperText Transfer Protocol (protocolo de transferencia de hipertexto): la forma en que el navegador pide páginas y envía órdenes
- **BLE** = Bluetooth Low Energy (Bluetooth de bajo consumo)
- **Tupla** = grupo ordenado de valores; aquí, (articulación, ángulo, id_orden)
- **Difusión (broadcast)** = enviar un mensaje a todos los que escuchan, sin establecer conexión
- **Rutas web** = direcciones del servidor a las que se envían las órdenes

---

## Diapositiva 8. Plataforma: comunicación y latencias (≈ 1:15)

Ahora veamos qué dicen las fuentes sobre la comunicación.

Pybricks permite recibir mensajes por Bluetooth sin establecer conexión, con las funciones *broadcast* y *observe*. En una medición con un City Hub, no con el 51515, esto dio del orden de 10 actualizaciones por segundo.

Del lado del ESP32, esta imagen es un ejemplo de una interfaz web de ese tipo, del trabajo de Shah y Arockia Doss.

Sobre latencia, en el trabajo de Tzompantzi se midieron entre 50 y 60 milisegundos con Wi-Fi, y en el de Suhaeb y Risal, entre 85 y 110. Pero ninguno de los estudios que revisé mide la latencia de Bluetooth de bajo consumo.

Y esto es importante: el retraso de mi prototipo todavía no lo he medido.

**Glosario de esta diapositiva** *(no se lee)*
- **Observe** = función de Pybricks que lee los mensajes difundidos
- **City Hub** = hub LEGO de trenes, usado en esa medición
- **Latencia** = retraso entre que se envía una orden y ocurre la respuesta
- **ms** = milisegundos (milésimas de segundo)
- **Interfaz web** = página con botones y controles que se abre en el navegador

---

## Diapositiva 9. Detección por color (HSV) (≈ 1:30)

Pasamos a la visión. La técnica más usada en brazos de bajo costo es la detección por color, y sigue cuatro pasos, que se ven en esta imagen del trabajo de Mada Sanjaya.

Primero, se convierte la imagen de RGB a HSV. HSV separa el tono, la pureza del color y el brillo, así que es menos sensible a los cambios de luz.

Segundo, la umbralización: se define un rango de tono, saturación y valor, y se obtiene una máscara binaria, como la tercera imagen.

Tercero, la segmentación: se limpia la máscara con erosión, dilatación y filtros, y se descartan las regiones pequeñas.

Cuarto, se extraen los contornos y se calcula el centroide, que da la posición del objeto en la imagen.

Los problemas frecuentes son las sombras, los brillos, los colores cercanos, el bajo contraste con el fondo y los objetos muy juntos. La iluminación es la limitación que más reportan las fuentes.

**Glosario de esta diapositiva** *(no se lee)*
- **RGB** = Red, Green, Blue (rojo, verde, azul)
- **HSV** = Hue, Saturation, Value: H = tono (qué color es), S = saturación (qué tan puro es), V = valor (el brillo)
- **Umbralización** = fijar un rango de valores para decidir qué píxeles son del color buscado
- **Máscara binaria** = imagen de unos y ceros: blanco es del color buscado, negro no
- **Segmentación (paso 3)** = limpiar la máscara y descartar regiones pequeñas
- **Erosión y dilatación** = achicar y agrandar las zonas blancas para quitar ruido
- **Contorno** = borde de la región detectada
- **Centroide** = centro de la región detectada

---

## Diapositiva 10. De la imagen a los ángulos (≈ 1:30)

Tener la posición en píxeles no basta. Hay que convertirla en ángulos para los motores. Las fuentes muestran varias formas.

Primero, calibrar la cámara con el plano de trabajo, con una homografía o con un marcador ArUco. Esta imagen, del trabajo de Rangarajan y Bianchini, muestra una cámara cenital con el marcador sobre la mesa.

Segundo, una tabla de calibración con interpolación lineal. Es la opción más simple, pero quiero ser claro: no encontré un antecedente exacto, así que es una propuesta propia de este trabajo.

Tercero, la cinemática inversa geométrica. Por ejemplo, el ángulo de la base se obtiene con el arcotangente de Py sobre Px. La fórmula es ilustrativa, porque mi brazo no tiene hombro y habría que medir las longitudes reales de los eslabones.

Y cuarto, una red neuronal. En el trabajo de Mada Sanjaya se usó una de veinte neuronas que recibe las coordenadas de la imagen y entrega los ángulos de cinco servos, con un error de 1,3 %.

**Glosario de esta diapositiva** *(no se lee)*
- **ArUco** = Augmented Reality University of Córdoba: marcador cuadrado blanco y negro, parecido a un código QR simple, que ubica la mesa respecto a la cámara *(el significado del nombre viene de fuentes externas, no del informe)*
- **Homografía** = matriz de 3×3 que relaciona puntos de la imagen con puntos del plano real
- **Cinemática inversa** = calcular los ángulos de las articulaciones a partir de la posición deseada
- **Interpolación lineal** = estimar valores intermedios entre dos puntos de la tabla, en línea recta
- **Cámara cenital** = cámara colocada arriba, mirando hacia abajo
- **Arcotangente** = función matemática que da un ángulo a partir de dos distancias (Py y Px)
- **Eslabones** = piezas rígidas del brazo entre articulaciones
- **Red neuronal** = modelo que aprende a partir de ejemplos; cada neurona suma sus entradas multiplicadas por pesos
- **Servo** = motor cuyo ángulo se controla con precisión

---

## Diapositiva 11. Técnicas de visión e IA (≈ 1:15)

Esta tabla resume las técnicas por nivel de complejidad.

La visión clásica, con HSV y cinemática inversa, reportó 94,6 % de acierto por forma y 93,83 % con luz entre 5 y 7000 lux. Su limitación son las sombras y los colores parecidos.

La combinación de HSV con red neuronal tuvo 1,3 % de error, pero hay que rehacer la tabla si cambia el montaje.

Y el aprendizaje profundo, como YOLO o MobileNet, alcanzó 97,28 % de identificación con 38 a 50 milisegundos por imagen en el trabajo de Aucapiña e Iza, y 89,8 % de éxito total en el de Rangarajan y Bianchini. Exige más datos y cómputo, aunque en el trabajo de Dang se ejecuta solo con CPU.

Una advertencia: estas cifras vienen de montajes distintos y no son comparables entre sí.

Mi lectura para este proyecto es empezar con HSV, que no necesita entrenamiento y llega a cerca de 94 % con luz controlada, y evaluar después el aprendizaje profundo.

**Glosario de esta diapositiva** *(no se lee)*
- **YOLO** = You Only Look Once: detector de objetos en tiempo real
- **MobileNet** = red neuronal liviana para clasificar imágenes
- **Aprendizaje profundo** = redes neuronales de muchas capas (*deep learning*)
- **CPU** = Central Processing Unit (unidad central de procesamiento, el procesador)
- **Lux** = unidad de iluminación

---

## Diapositiva 12. Prototipo base (≈ 1:15)

Ahora el prototipo que ya existe. Es un brazo LEGO de cuatro motores con el hub 51515 y Pybricks. El celular se conecta por Wi-Fi a la red del ESP32, el ESP32 sirve una página con botones de articulación y un control de ángulo, y emite cada orden por Bluetooth hacia el hub. El hub mueve los motores. Este es el esquema de abajo.

Cada orden es una tupla: articulación, ángulo e identificador de orden, en el canal 1.

Por la alimentación USB limitada, el hub mueve un solo motor a la vez, y hace una pausa si el voltaje baja de 5500 milivoltios. Las órdenes que llegan mientras el brazo se mueve se descartan, y si no hay señal del ESP32 no se mueve nada.

El prototipo se probó con el brazo real y funciona desde el celular. Su límite, otra vez: el retraso no se midió.

**Glosario de esta diapositiva** *(no se lee)*
- **mV** = milivoltios (milésimas de voltio)
- **Canal** = número que identifica el mensaje difundido, para que el hub lea solo los suyos
- **Alimentación USB** = energía que entrega el puerto USB, que es limitada

---

## Diapositiva 13. Propuesta de integración (≈ 1:30)

Esta es la propuesta. El hub no tiene capacidad para ejecutar visión ni redes neuronales, así que la idea es mantener el prototipo como está y agregar un módulo externo que haga el papel del operador humano.

Funciona en cuatro pasos. Uno: una cámara USB conectada a una PC, con Python y OpenCV, detecta la pelota y el cubo por color. Dos: se convierte la posición en ángulos, con una tabla, con cinemática inversa o con una red neuronal. Tres: la PC se conecta al Wi-Fi del ESP32 y envía las órdenes a las mismas rutas web que usa la página, así que el hub no necesita cambios. Y cuatro: se envían en secuencia, abrir la garra, mover base, codo y muñeca, cerrar, trasladar y soltar.

El esquema de PC con visión más ESP32 tiene antecedentes en los trabajos de Capaldi y de Dang.

Aclaro de nuevo: es una propuesta de diseño y no está validada sobre el brazo.

**Glosario de esta diapositiva** *(no se lee)*
- **OpenCV** = Open Source Computer Vision Library (biblioteca de visión por computadora de código abierto)
- **Python** = lenguaje de programación
- **Módulo de visión/IA** = programa en la PC que analiza la imagen y calcula las órdenes

---

## Diapositiva 13b. Ejemplo simple: de la imagen al movimiento (≈ 1:15)

Para que quede claro cómo funciona la propuesta, les muestro un ejemplo simple, paso a paso. Aclaro desde ya: los números son inventados, solo sirven para mostrar el mecanismo.

*[Señalar la fila de arriba: Cámara, Tabla, Ángulos, Órdenes.]*

Paso uno: la cámara ve la pelota. El programa detecta el objeto, con HSV o con YOLO, y entrega su centro en la imagen. En este ejemplo, el píxel (820, 410). Con HSV ese punto es el centroide de la región de color, y con YOLO es el centro de la caja que rodea al objeto.

Paso dos: la tabla de calibración convierte ese píxel en ángulos. Esa tabla se arma antes, midiendo en el montaje real, y se interpola linealmente entre sus puntos. Con la fórmula de la diapositiva, el píxel horizontal 820 da una base de unos 29 grados, y el píxel vertical 410 da un codo de unos 46 grados.

Paso tres: la PC envía las órdenes de a una, por HTTP al ESP32. Primero la base a 29 grados, y espera. ¿Cuánto? El motor gira a 200 grados por segundo, así que 29 grados toman unos 0,15 segundos; sumo medio segundo de margen y espero unos 0,65 segundos. Recién entonces mando el codo a 46 grados, y así sigue con el resto.

¿Por qué esperar? Porque, como vimos, el hub no avisa cuándo termina un movimiento: no hay canal de vuelta. Y además descarta las órdenes que llegan mientras se mueve.

Insisto: estos valores son un ejemplo, no resultados medidos. La tabla real se arma en el montaje, y la IA todavía no está validada sobre el brazo.

*[Señalar el aviso en letra chica al pie: "Valores de ejemplo, no medidos".]*

*[Nota para vos, no se lee: el 0,5 s de margen es un supuesto del ejemplo, no sale del informe; el informe solo dice "tiempo fijo calculado con la velocidad del motor (200 °/s)". Los puntos de la tabla y los rangos de ángulos también son inventados.]*

**Glosario de esta diapositiva** *(no se lee)*
- **Píxel** = cada punto de la imagen; (820, 410) es su posición horizontal y vertical
- **Caja delimitadora (bounding box)** = rectángulo que YOLO dibuja alrededor del objeto detectado; su centro es la posición
- **Tabla de calibración** = tabla armada midiendo en el montaje real que relaciona posiciones de la imagen con ángulos de los motores
- **Interpolación lineal** = estimar un valor entre dos puntos de la tabla en línea recta; por eso aparece (820 − 300) / (900 − 300)
- **200 °/s** = velocidad del motor, grados por segundo (dato del informe)

---

## Diapositiva 14. Restricciones y plan de pruebas (≈ 1:30)

El prototipo impone restricciones que el diseño debe respetar.

La primera: no hay canal de vuelta del hub al ESP32. El módulo de IA no sabe cuándo terminó un movimiento. Propongo esperar un tiempo fijo calculado con la velocidad del motor, de 200 grados por segundo, o agregar un canal de retorno como trabajo futuro.

La segunda: la difusión por Bluetooth permitió unos 10 mensajes por segundo en la referencia que usé. Sirve para órdenes puntuales, no para seguir un objetivo en tiempo real.

La tercera: el enlace de la PC al ESP32 es Wi-Fi, y en el trabajo de Capaldi se advierte que el Wi-Fi tiene demasiado retraso para control en tiempo real cuando una PC maneja el robot. Por eso hay que medirlo.

La cuarta: la alimentación USB obliga a mover un motor a la vez, y ninguna fuente mide cuánto alarga eso el ciclo.

El plan de pruebas, como trabajo futuro, tiene tres partes: medir el retraso entre la orden y el movimiento, medir la tasa de éxito de la toma y el depósito en un número fijo de repeticiones, y repetir con al menos dos condiciones de iluminación.

**Glosario de esta diapositiva** *(no se lee)*
- **Canal de vuelta** = comunicación del hub hacia el ESP32 (hoy no existe)
- **°/s** = grados por segundo (velocidad del motor)
- **Tiempo real** = respuesta casi inmediata, sin retrasos notables
- **Tasa de éxito** = porcentaje de intentos en que la tarea sale bien

---

## Diapositiva 15. Conclusiones y recomendaciones (≈ 1:30)

Para cerrar, las conclusiones.

Primera: la visión clásica con HSV alcanza cerca de 94 % con luz controlada y sin entrenamiento. La IA aporta robustez, pero exige datos y cómputo.

Segunda: el prototipo con ESP32 funciona con el brazo real, pero faltan un canal de vuelta y medir el retraso.

Tercera: la cadena completa de hub LEGO, ESP32 web y visión externa no aparece documentada en lo que revisé, con la cautela de que mi búsqueda no fue sistemática.

Y cuarta: la propuesta es viable por diseño, pero aún no está validada.

Mis recomendaciones son: empezar por HSV con un marcador ArUco; mantener luz constante y recalibrar cuando se mueva la cámara o la base; medir retraso y tasa de éxito antes de afirmar nada; y agregar un canal de vuelta, un botón de parada y un sensor de agarre.

Las referencias completas están en el informe, en formato APA 7.

Muchas gracias. Quedo atento a sus preguntas.

**Glosario de esta diapositiva** *(no se lee)*
- **APA 7** = normas de la American Psychological Association, 7.ª edición, para citar y listar referencias
- **Sensor de agarre** = sensor que confirma que la garra sujetó el objeto
- **Botón de parada** = parada de emergencia

---

## Posibles preguntas y respuestas cortas

**¿Por qué no probaron la IA en el brazo?**
Porque el trabajo es documental. La validación experimental quedó fuera del alcance y es el siguiente paso.

**¿Por qué una PC y no el celular como cámara?**
La función de cámara del celular de Pybricks está en versión beta y no existe un proyecto equivalente con el hub 51515. Con una PC se puede usar OpenCV y, después, aprendizaje profundo.

**¿El ESP32 no agrega retraso?**
Puede ser. Las fuentes reportan entre 50 y 110 milisegundos por Wi-Fi, pero el retraso de mi prototipo no se midió; es la primera prueba del plan.

**¿Qué es nuevo entonces?**
La combinación completa: hub LEGO 51515 con Pybricks, página web en un ESP32 y módulo de visión externo. Cada pieza existe por separado.

**¿Por qué un motor a la vez?**
Por la alimentación USB limitada. En el trabajo de Ntambara se hace algo parecido con una fuente de 12 V y 2 A.
