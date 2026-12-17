# Guion de exposición: Brazo robótico LEGO con visión

**Estudiante:** Mijahel Alexander Ruelas Machicado
**Duración estimada:** 19 a 21 minutos (15 diapositivas, unos 1 a 1,5 min cada una; el video suma unos 40 segundos)
**Cómo usarlo:** el texto está escrito para leerse en voz alta. Lo que va en *cursiva entre corchetes* es una indicación para vos, no se lee.

---

## Diapositiva 1. Portada (≈ 0:40)

Buenos días/tardes. Mi nombre es Mijahel Alexander Ruelas Machicado, soy estudiante de Ingeniería Electrónica de la Universidad Mayor de San Andrés.

Hoy les presento mi proyecto: un brazo robótico armado con LEGO, al que se le quiere agregar visión por computadora e inteligencia artificial, usando un ESP32 y el firmware Pybricks.

Antes de empezar, una aclaración importante: este es un trabajo principalmente documental. Reviso la literatura y propongo una arquitectura de integración. La IA todavía no está probada sobre el brazo; eso queda como trabajo futuro.

*[Señalar la foto: es el prototipo real.]*

---

## Diapositiva 2. Contexto y antecedentes (≈ 1:30)

Empecemos por el contexto. Un brazo robótico que recoge un objeto y lo coloca en otro lugar, lo que se llama *pick and place*, es una de las aplicaciones más comunes de la robótica. Para que el brazo sepa dónde está el objeto, lo habitual es agregar una cámara. Esta foto muestra un montaje típico: una cámara fija sobre la zona de trabajo y una computadora que procesa la imagen.

Revisé la literatura y la agrupé en tres líneas.

La primera es la robótica educativa con LEGO. En el trabajo de Fernández Panadero se reportó que el 98 % de los estudiantes encuestados dijo haber aumentado sus conocimientos en robótica con kits LEGO.

La segunda es el control remoto con ESP32, casi siempre sin cámara. Por ejemplo, en el trabajo de Suhaeb y Risal se puso un servidor web en el ESP32 y se midieron entre 85 y 110 milisegundos de respuesta.

La tercera es la visión e inteligencia artificial. En el trabajo de Intisar se logró un 94,6 % de acierto con segmentación por color, y en el de Aucapiña e Iza se reportó un 97,28 % de acierto en la identificación de piezas con una red entrenada.

¿Por qué bajo costo? Porque un brazo industrial supera los 30 000 dólares y un kit educativo comercial, los 1000. Los montajes con visión que encontré cuestan desde menos de 80 hasta unos 164 dólares.

---

## Diapositiva 3. La brecha (≈ 1:30)

Con esos antecedentes, ¿dónde está la brecha? Esta tabla compara los trabajos más cercanos en tres aspectos: si usan un hub LEGO con Pybricks, si usan un ESP32 como puente, y si tienen visión externa.

En los trabajos de Capaldi y de Dang ya se combinan una PC con visión y un ESP32, pero no usan hub LEGO. En LEGO Ideas y en el trabajo de Valk se da visión a un hub LEGO, pero sin ESP32. Y en el trabajo de Johnson se usa un ESP32 como puente hacia un hub Pybricks, pero en un tren, y solo transmite video, no lo procesa.

Cada trabajo tiene una parte de la cadena. Lo que no encontré documentado es la cadena completa: un brazo de cuatro grados de libertad, con hub LEGO 51515 y Pybricks, controlado desde una página web servida por un ESP32 y con un módulo de visión externo que le envíe las órdenes.

Por eso la novedad no es la cámara, ni la PC con visión, ni el puente por separado, sino unir todo. Y soy cauteloso: mi búsqueda no fue sistemática, y varios de estos proyectos son repositorios abiertos, no literatura arbitrada.

*[Señalar la última fila, la amarilla.]*

---

## Diapositiva 4. Video de Valk (≈ 0:40)

*[Iniciar el video apenas aparezca la diapositiva. Dura unos 40 segundos: hablar durante los primeros 20 y dejar que termine.]*

Este es el trabajo de Valk, de Pybricks: un brazo LEGO, con la cámara de un celular, busca un objeto rojo, gira la base hasta centrarlo y lo toma.

Mi propuesta va en esa línea, pero con una cámara USB en una PC, el hub 51515 y el ESP32 enviando las órdenes.

*[Dejar que el video termine en silencio y pasar con: "Con esta idea en mente, veamos los objetivos".]*

---

## Diapositiva 5. Objetivos y alcance (≈ 1:00)

El objetivo general es analizar las técnicas de visión e inteligencia artificial que se usan en brazos educativos de bajo costo, y proponer una arquitectura que las integre a mi prototipo LEGO con control remoto por ESP32.

Para lograrlo planteé cinco objetivos específicos: comparar los antecedentes; exponer los fundamentos teóricos; contrastar las técnicas según precisión, costo y requisitos; describir el prototipo como base experimental; y proponer la arquitectura con un plan de pruebas.

En cuanto al alcance: es una revisión documental, describo el prototipo ya implementado y propongo la arquitectura. Quedan fuera la validación experimental de la IA y la alimentación con batería.

---

## Diapositiva 6. El hub LEGO y los motores (≈ 1:15)

Antes de entrar a la visión, quiero explicar las dos piezas del prototipo que quizás no todos conocen. La primera es el hub LEGO.

El hub LEGO Inventor 51515 es el cerebro del brazo: una caja con seis puertos donde se conectan motores y sensores. Tiene Bluetooth y, en mi caso, funciona con Pybricks, un firmware alternativo que se programa en MicroPython. En esta foto se ve el hub con los motores y sensores del kit. En el prototipo hay cuatro motores conectados.

Cada motor tiene un sensor de rotación. Eso significa que mide cuánto ha girado, así que el programa puede pedirle un ángulo y el motor llega a él, con una función llamada *run_target*. Esto es importante: el control de posición de los motores lo resuelve el propio firmware, no tuve que programar un controlador.

Y una limitación clave: en el prototipo el hub solo recibe. No procesa imágenes y no le responde al ESP32.

*[Señalar la foto del hub y luego la del motor.]*

---

## Diapositiva 7. El ESP32 (≈ 1:00)

La segunda pieza es el ESP32, un chip con Wi-Fi y Bluetooth de bajo consumo.

Funciona como puente entre el celular y el hub. Crea su propia red Wi-Fi y sirve una página web que el celular abre con el navegador, sin instalar ninguna aplicación. Cuando toco un botón, la página envía la orden al ESP32 por Wi-Fi, con HTTP. El ESP32 la traduce a una tupla, con articulación, ángulo e identificador de orden, y la emite por Bluetooth en modo difusión, sin conexión, hacia el hub. Es el esquema que se ve arriba: celular, ESP32 y hub.

¿Por qué importa esto para la propuesta? Porque la PC con visión va a usar esas mismas rutas web. Va a reemplazar al operador humano, y el hub no necesita cambios.

*[Señalar el esquema Celular, ESP32, Hub.]*

---

## Diapositiva 8. Plataforma: comunicación y latencias (≈ 1:15)

Ahora veamos qué dicen las fuentes sobre la comunicación.

Pybricks permite recibir mensajes por Bluetooth sin establecer conexión, con las funciones *broadcast* y *observe*. En una medición con un City Hub, no con el 51515, esto dio del orden de 10 actualizaciones por segundo.

Del lado del ESP32, esta imagen es un ejemplo de una interfaz web de ese tipo, del trabajo de Shah y Arockia Doss.

Sobre latencia, en el trabajo de Tzompantzi se midieron entre 50 y 60 milisegundos con Wi-Fi, y en el de Suhaeb y Risal, entre 85 y 110. Pero ninguno de los estudios que revisé mide la latencia de Bluetooth de bajo consumo.

Y esto es importante: el retraso de mi prototipo todavía no lo he medido.

---

## Diapositiva 9. Detección por color (HSV) (≈ 1:30)

Pasamos a la visión. La técnica más usada en brazos de bajo costo es la detección por color, y sigue cuatro pasos, que se ven en esta imagen del trabajo de Mada Sanjaya.

Primero, se convierte la imagen de RGB a HSV. HSV separa el tono, la pureza del color y el brillo, así que es menos sensible a los cambios de luz.

Segundo, la umbralización: se define un rango de tono, saturación y valor, y se obtiene una máscara binaria, como la tercera imagen.

Tercero, la segmentación: se limpia la máscara con erosión, dilatación y filtros, y se descartan las regiones pequeñas.

Cuarto, se extraen los contornos y se calcula el centroide, que da la posición del objeto en la imagen.

Los problemas frecuentes son las sombras, los brillos, los colores cercanos, el bajo contraste con el fondo y los objetos muy juntos. La iluminación es la limitación que más reportan las fuentes.

---

## Diapositiva 10. De la imagen a los ángulos (≈ 1:30)

Tener la posición en píxeles no basta. Hay que convertirla en ángulos para los motores. Las fuentes muestran varias formas.

Primero, calibrar la cámara con el plano de trabajo, con una homografía o con un marcador ArUco. Esta imagen, del trabajo de Rangarajan y Bianchini, muestra una cámara cenital con el marcador sobre la mesa.

Segundo, una tabla de calibración con interpolación lineal. Es la opción más simple, pero quiero ser claro: no encontré un antecedente exacto, así que es una propuesta propia de este trabajo.

Tercero, la cinemática inversa geométrica. Por ejemplo, el ángulo de la base se obtiene con el arcotangente de Py sobre Px. La fórmula es ilustrativa, porque mi brazo no tiene hombro y habría que medir las longitudes reales de los eslabones.

Y cuarto, una red neuronal. En el trabajo de Mada Sanjaya se usó una de veinte neuronas que recibe las coordenadas de la imagen y entrega los ángulos de cinco servos, con un error de 1,3 %.

---

## Diapositiva 11. Técnicas de visión e IA (≈ 1:15)

Esta tabla resume las técnicas por nivel de complejidad.

La visión clásica, con HSV y cinemática inversa, reportó 94,6 % de acierto por forma y 93,83 % con luz entre 5 y 7000 lux. Su limitación son las sombras y los colores parecidos.

La combinación de HSV con red neuronal tuvo 1,3 % de error, pero hay que rehacer la tabla si cambia el montaje.

Y el aprendizaje profundo, como YOLO o MobileNet, alcanzó 97,28 % de identificación con 38 a 50 milisegundos por imagen en el trabajo de Aucapiña e Iza, y 89,8 % de éxito total en el de Rangarajan y Bianchini. Exige más datos y cómputo, aunque en el trabajo de Dang se ejecuta solo con CPU.

Una advertencia: estas cifras vienen de montajes distintos y no son comparables entre sí.

Mi lectura para este proyecto es empezar con HSV, que no necesita entrenamiento y llega a cerca de 94 % con luz controlada, y evaluar después el aprendizaje profundo.

---

## Diapositiva 12. Prototipo base (≈ 1:15)

Ahora el prototipo que ya existe. Es un brazo LEGO de cuatro motores con el hub 51515 y Pybricks. El celular se conecta por Wi-Fi a la red del ESP32, el ESP32 sirve una página con botones de articulación y un control de ángulo, y emite cada orden por Bluetooth hacia el hub. El hub mueve los motores. Este es el esquema de abajo.

Cada orden es una tupla: articulación, ángulo e identificador de orden, en el canal 1.

Por la alimentación USB limitada, el hub mueve un solo motor a la vez, y hace una pausa si el voltaje baja de 5500 milivoltios. Las órdenes que llegan mientras el brazo se mueve se descartan, y si no hay señal del ESP32 no se mueve nada.

El prototipo se probó con el brazo real y funciona desde el celular. Su límite, otra vez: el retraso no se midió.

---

## Diapositiva 13. Propuesta de integración (≈ 1:30)

Esta es la propuesta. El hub no tiene capacidad para ejecutar visión ni redes neuronales, así que la idea es mantener el prototipo como está y agregar un módulo externo que haga el papel del operador humano.

Funciona en cuatro pasos. Uno: una cámara USB conectada a una PC, con Python y OpenCV, detecta la pelota y el cubo por color. Dos: se convierte la posición en ángulos, con una tabla, con cinemática inversa o con una red neuronal. Tres: la PC se conecta al Wi-Fi del ESP32 y envía las órdenes a las mismas rutas web que usa la página, así que el hub no necesita cambios. Y cuatro: se envían en secuencia, abrir la garra, mover base, codo y muñeca, cerrar, trasladar y soltar.

El esquema de PC con visión más ESP32 tiene antecedentes en los trabajos de Capaldi y de Dang.

Aclaro de nuevo: es una propuesta de diseño y no está validada sobre el brazo.

---

## Diapositiva 14. Restricciones y plan de pruebas (≈ 1:30)

El prototipo impone restricciones que el diseño debe respetar.

La primera: no hay canal de vuelta del hub al ESP32. El módulo de IA no sabe cuándo terminó un movimiento. Propongo esperar un tiempo fijo calculado con la velocidad del motor, de 200 grados por segundo, o agregar un canal de retorno como trabajo futuro.

La segunda: la difusión por Bluetooth permitió unos 10 mensajes por segundo en la referencia que usé. Sirve para órdenes puntuales, no para seguir un objetivo en tiempo real.

La tercera: el enlace de la PC al ESP32 es Wi-Fi, y en el trabajo de Capaldi se advierte que el Wi-Fi tiene demasiado retraso para control en tiempo real cuando una PC maneja el robot. Por eso hay que medirlo.

La cuarta: la alimentación USB obliga a mover un motor a la vez, y ninguna fuente mide cuánto alarga eso el ciclo.

El plan de pruebas, como trabajo futuro, tiene tres partes: medir el retraso entre la orden y el movimiento, medir la tasa de éxito de la toma y el depósito en un número fijo de repeticiones, y repetir con al menos dos condiciones de iluminación.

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
