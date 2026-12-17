# Preguntas y respuestas para la defensa

**Proyecto:** Brazo robótico LEGO con visión: propuesta de integración de IA mediante ESP32 y Pybricks
**Estudiante:** Mijahel Alexander Ruelas Machicado, Ingeniería Electrónica, UMSA
**Fuente:** informe.md y guion de la exposición. Las cifras son las del informe.

**Cómo usarlo:** 25 preguntas ordenadas de fácil a difícil. Cada una tiene la respuesta corta y, desde la pregunta 6, una *frase lista para decir en voz alta*.

**Recordatorio de cautelas (válidas para todas las respuestas):**
- Trabajo documental: la IA NO está validada sobre el brazo.
- El retraso del prototipo NO se midió.
- La búsqueda de antecedentes NO fue sistemática.
- Las cifras de distintas fuentes NO son comparables entre sí.
- Varios antecedentes son repositorios abiertos, no literatura arbitrada.
- Siguen sin resolverse los marcadores [pendiente] y [verificar].

---

## Nivel 1: Fáciles (1 a 5)

### 1. ¿De qué trata tu proyecto?
Es un trabajo principalmente documental. Reviso la literatura sobre cómo se usan visión por computadora e inteligencia artificial (IA) en brazos robóticos educativos de bajo costo, y propongo una arquitectura para integrarlas a un prototipo de brazo LEGO que ya se controla desde el celular mediante un ESP32.

### 2. ¿Qué es *pick and place*?
Es "recoger y colocar": el brazo toma un objeto y lo deja en otro lugar. Es una de las aplicaciones más comunes de la robótica de manipulación. En este proyecto la tarea de referencia es tomar una pelota roja apoyada sobre una base café y depositarla en un cubo que marca el destino [verificar la descripción del cubo y de la base].

### 3. ¿Qué es el hub LEGO Inventor 51515 y qué es Pybricks?
El hub es el "cerebro" del kit: una caja con puertos para motores y sensores, y con Bluetooth. Pybricks es un firmware alternativo (el programa interno del hub) que se programa en MicroPython. Cada motor del kit trae un sensor de rotación, así que se le puede pedir un ángulo con la función `run_target`.

### 4. ¿Qué hace el ESP32 en tu prototipo?
Es el puente entre el celular y el hub. Crea su propia red Wi-Fi y sirve una página web con botones de articulación (F base, D codo, A muñeca, B garra), un control deslizante de ángulo y un botón de accionar. Cuando se acciona, emite la orden por Bluetooth hacia el hub.

### 5. ¿Probaste la IA en el brazo?
No. La integración con IA es una propuesta de arquitectura y no se evaluó sobre el brazo. La única prueba con visión fue preliminar: con la cámara del celular y Pybricks se comprobó que la pelota roja se detecta sobre la base café, sin calibración y sin integrarla al brazo. Las pruebas de la IA quedan como trabajo futuro.

---

## Nivel 2: Básicas (6 a 10)

### 6. ¿Qué es HSV y por qué se usa en lugar de RGB?
HSV son las siglas de *hue, saturation, value*: tono, saturación (pureza del color) y valor (brillo). En RGB la luz afecta a los tres canales a la vez; en HSV el tono queda separado del brillo, por eso la selección de color es menos sensible a variaciones moderadas de luz.
*Ejemplo:* una pelota roja a la sombra cambia mucho en RGB, pero su tono sigue siendo casi el mismo en HSV.
**Frase para decir:** "Uso HSV porque separa el color del brillo, y así la detección se afecta menos cuando cambia la luz."

### 7. ¿Cuáles son los cuatro pasos de la detección por color y qué es el centroide?
(1) Convertir de RGB a HSV. (2) Umbralizar: definir un rango de H, S y V, de modo que los píxeles dentro del rango pasan a 1 y el resto a 0. (3) Segmentar: limpiar la máscara con erosión, dilatación y filtros, y descartar regiones pequeñas. (4) Extraer contornos y calcular el centroide.
El **centroide** es el centro de la región detectada; da la posición del objeto en la imagen.
**Frase para decir:** "El centroide es el punto central de la mancha de color detectada, y es lo que me dice dónde está la pelota en la imagen."

### 8. ¿Cuáles son tus objetivos específicos?
Son cinco: (1) identificar y comparar antecedentes; (2) exponer los fundamentos teóricos; (3) comparar las técnicas de IA y visión según precisión, costo, requisitos y limitaciones; (4) describir el prototipo LEGO como base experimental; (5) proponer una arquitectura de integración y un plan de pruebas. Las pruebas de la IA sobre el brazo quedan como trabajo futuro.

### 9. ¿Qué son *broadcast* y *observe* en Pybricks?
Es la forma en que un hub recibe mensajes por Bluetooth sin establecer conexión. El emisor difunde (*broadcast*) un mensaje en un canal y el hub lo lee con `observe`. Es la vía que usa el prototipo: el ESP32 emite la tupla `(articulación, ángulo, id_orden)` en el canal 1.
*Ejemplo:* es como una radio: el ESP32 transmite en una frecuencia (el canal) y el hub solo sintoniza esa.
**Frase para decir:** "El ESP32 no se conecta al hub: difunde la orden por Bluetooth y el hub la escucha en el canal 1."

### 10. ¿Por qué un brazo de bajo costo?
Porque un brazo industrial supera habitualmente los 30 000 USD y los kits comerciales de robótica educativa suelen costar más de 1000 USD (Markvicka et al., 2023). Los montajes con visión que reportan las fuentes cuestan menos de 80 USD (Intisar et al., 2021), de 155 a 164 USD (Monroy Moya et al., 2026) y 2075 USD con un uArm Swift Pro (Aucapiña e Iza, 2019). El costo real de mi montaje está pendiente de sumar.

---

## Nivel 3: Intermedias (11 a 15)

### 11. ¿Cuál es la brecha y qué es lo nuevo de tu trabajo?
La novedad no es la cámara, ni la PC con visión, ni el puente ESP32 por separado, porque cada pieza ya existe en otros trabajos. En la literatura académica revisada no aparece la cadena completa: brazo de 4 GDL con hub LEGO 51515 y Pybricks, control desde una página web servida por un ESP32 y un módulo de visión o IA externo que le envíe las órdenes. Los proyectos abiertos encontrados tienen solo partes de esa cadena.
**Frase para decir:** "Cada pieza existe por separado; lo que no encontré documentado es la cadena completa, y lo digo con la cautela de que mi búsqueda no fue sistemática."

### 12. ¿Qué es una homografía y qué es ArUco?
La **homografía** es una matriz de 3×3 que relaciona directamente los puntos de la imagen con los del plano real de la mesa; se calcula a partir de pares de puntos conocidos. **ArUco** es un marcador cuadrado en blanco y negro, parecido a un código QR simple, que se coloca en la mesa para definir el plano de trabajo (en el trabajo de Rangarajan y Bianchini, 2026, con cámara cenital). El significado del nombre ArUco viene de conocimiento externo, no del informe.
*Ejemplo:* si sé en qué píxel está una esquina de la mesa y dónde está en centímetros, la homografía traduce cualquier píxel a una posición real.

### 13. ¿Qué es la cinemática inversa y la aplicas a tu brazo?
Es calcular los ángulos de las articulaciones a partir de la posición que se quiere alcanzar. Para el ángulo de la base se usa θ₁ = arctan(Py/Px); para el codo, la ley de cosenos (Mohammed et al., 2023, Ec. 10). En mi informe la fórmula es **solo ilustrativa**: esa fuente la aplica a un brazo de 5 GDL con hombro y codo, y mi brazo no tiene hombro; habría que medir las longitudes reales de los eslabones.
**Frase para decir:** "La cinemática inversa es una de las tres opciones que propongo; la fórmula que muestro es ilustrativa porque mi brazo no tiene hombro."

### 14. ¿Qué es una red neuronal y cómo se usó en las fuentes?
Es un modelo de aprendizaje automático formado por capas de unidades que combinan sus entradas con pesos ajustables, y que aprende a partir de ejemplos. En el trabajo de Mada Sanjaya et al. (2018) se entrenó una red con una capa oculta de 20 neuronas que recibe las coordenadas (x, y) de la imagen y entrega los ángulos de cinco servos, con un error de 1,3 % entre los datos de calibración y la salida de la red. Hay que rehacer la tabla de calibración si cambia el montaje. Nota: la definición formal de red neuronal en el informe tiene [cita pendiente].

### 15. ¿Qué latencias reportan las fuentes?
- Tzompantzi Netzahual et al. (2019), Wi-Fi: unos 50 a 60 ms (solo dos pruebas por distancia). No midieron latencia de BLE.
- Suhaeb y Risal (2024), servidor web en ESP32: de 85 a 110 ms según la acción (85 a 92 ms en los botones de valor y 110 ms al reiniciar).
- Shah y Arockia Doss (2026): menos de 150 ms, sin precisar cómo se midió.
- Capaldi (2024), ESP-NOW: 187 ms de ida y vuelta (desviación estándar de 57 ms).
- Ninguna fuente revisada mide la latencia de BLE en modo de difusión.

Son métodos distintos y no son comparables. El retraso de mi prototipo no se midió.
**Frase para decir:** "Las fuentes reportan entre 50 y 187 ms con métodos distintos; el retraso de mi prototipo no lo medí y es la primera prueba del plan."

---

## Nivel 4: Avanzadas (16 a 20)

### 16. ¿Qué restricciones impone el prototipo al diseño de la IA?
1. **Sin canal de vuelta:** el hub solo recibe; el módulo de IA no sabe cuándo terminó un movimiento ni dónde quedó el motor (la página muestra el último ángulo *ordenado*, no el alcanzado).
2. **Unos 10 mensajes por segundo** en la emisión BLE, según una medición de Pybricks con otro hub.
3. **Alimentación USB sin batería:** se mueve un motor a la vez y se vigila el voltaje, con pausa si baja de 5500 mV.
4. **Una articulación por orden:** las órdenes que llegan mientras el brazo se mueve se descartan, y sin señal del ESP32 no se mueve nada.

**Frase para decir:** "El diseño tiene que enviar las órdenes en secuencia y esperar a que cada movimiento termine, porque el hub solo recibe y mueve un motor a la vez."

### 17. Si no hay canal de vuelta, ¿cómo sabe la PC que el movimiento terminó?
En la propuesta, esperando un tiempo fijo calculado con la velocidad del motor (200 °/s). No es una solución robusta: es una limitación declarada. Como trabajo futuro se propone añadir un canal de vuelta del hub al ESP32. Otras fuentes sí lo implementan, con confirmaciones por serie (Aucapiña e Iza, 2019), consulta periódica en JSON (Suhaeb y Risal, 2024) o lecturas del ángulo, 20 por segundo, por el mismo enlace ESP-NOW (Capaldi, 2024); ninguna se aplica tal cual a un hub que solo recibe.

### 18. ¿Por qué los ~10 mensajes por segundo no sirven para seguir un objetivo en tiempo real, y qué tan confiable es esa cifra?
Porque seguir un objeto que se mueve requiere actualizar la posición muchas veces por segundo y con baja latencia; 10 mensajes por segundo alcanzan para órdenes puntuales por etapas. La cifra viene de una medición con sniffer hecha por Pybricks con un **City Hub y el firmware 4.1.0b2**, no con el hub 51515; además, esa medición indica que el hub observa peor cuando está conectado a una computadora. Se toma como referencia y debe medirse en el prototipo.
**Frase para decir:** "Esa cifra viene de otro hub, así que la uso solo como referencia; mi propuesta son órdenes puntuales, no seguimiento en tiempo real."

### 19. ¿Qué advierte Capaldi sobre el Wi-Fi y por qué te afecta?
En el trabajo de Capaldi (2024) se advierte que el Wi-Fi tiene demasiado retraso para el control en tiempo real cuando una PC maneja el robot. Mi propuesta usa Wi-Fi (HTTP) entre la PC y el ESP32, así que la advertencia aplica. Por eso el retraso orden-movimiento debe medirse antes de afirmar que el sistema sirve para algo más que órdenes puntuales por etapas.
Matiz importante: Capaldi usó ESP-NOW, no Wi-Fi más BLE; midió 187 ms de ida y vuelta, pérdida de paquetes menor a 1 % hasta 40 m y 13,2 % a 60 m, y recomienda 40 m o menos para lazo cerrado. Su actuador es un brazo barredor, no articulado.

### 20. ¿Por qué empezar con HSV y no con aprendizaje profundo?
Porque HSV no necesita entrenamiento y las fuentes reportan aciertos cercanos a 94 % con luz controlada: 94,6 % por forma y 93,33 % por color (Intisar et al., 2021) y 93,83 % entre 5 y 7000 lux (Mohammed et al., 2023). El aprendizaje profundo (YOLO, MobileNet) aporta robustez ante formas irregulares y orientación (89,8 % de éxito total en Rangarajan y Bianchini, 2026; 97,28 % de identificación y 38 a 50 ms por imagen en Aucapiña e Iza, 2019), pero exige datos, entrenamiento y más cómputo. Aun así, Dang et al. (2026) ejecutan YOLOv12 solo con CPU, y Capaldi (2024) midió inferencia de YOLOv8 de 52,1 ms (Apple M2) y 62,8 ms (Ryzen 9 5950X) en CPU, y 8,41 ms en una GPU.
**Frase para decir:** "Empiezo con HSV porque es simple y no requiere entrenamiento, y dejo el aprendizaje profundo como una etapa posterior si hace falta más robustez."

---

## Nivel 5: Difíciles, tipo jurado (21 a 25)

### 21. Comparas 94 %, 97 % y 89,8 %. ¿Son comparables?
No. Cada trabajo usó brazos, cámaras, piezas, condiciones de luz y métricas distintas: 97,28 % es identificación de piezas y 84,28 % es el ensamblado, en el mismo trabajo (Aucapiña e Iza, 2019); 89,8 % es éxito de la tarea completa; 94,6 % es clasificación por forma. Las cifras solo muestran órdenes de magnitud reportados, no un ranking de métodos. El informe no hizo comparación experimental entre métodos: quedó fuera del alcance.
**Frase para decir:** "Esas cifras no se pueden poner en un ranking: miden cosas distintas en montajes distintos; las uso para dar una idea del rango, no para decir que un método es mejor."

### 22. ¿Qué tan sólida es tu afirmación de que nadie hizo esta combinación?
Es una afirmación acotada. La búsqueda no fue sistemática: se hizo con una herramienta de búsqueda asistida por IA con filtro académico (Perplexity), las fuentes se reunieron en NotebookLM (y Gemini, con atribución por inferencia cuando se agotó el límite) y se consultaron por tema, sin criterios formales de inclusión. Se revisaron 32 trabajos distintos de 33 fuentes cargadas y se citan 29. La verificación contra el texto completo de cada PDF está en curso. Varios antecedentes de implementación son repositorios y tutoriales, no literatura arbitrada, y llevan [verificar en cada README]. Lo correcto es decir: "en lo que revisé no aparece", no "no existe".
**Frase para decir:** "No afirmo que no exista; afirmo que en la literatura que revisé no aparece documentada la cadena completa, y reconozco que mi búsqueda no fue sistemática."

### 23. Propones una tabla con interpolación lineal que no tiene antecedente. ¿Por qué la incluyes?
Porque es la opción más simple para pasar de píxeles a ángulos sin modelo geométrico ni entrenamiento. El informe es explícito: no se encontró tal cual en las fuentes revisadas, y una búsqueda adicional en la web tampoco halló un trabajo que use una tabla con interpolación lineal de píxeles a ángulos; el antecedente más cercano es la tabla de calibración de Mada Sanjaya et al. (2018), que se usa para entrenar una red. Se presenta como **propuesta propia**, no como método respaldado por la literatura. Su debilidad conocida: hay que rehacer la tabla si cambia el montaje, y no se ha probado.

### 24. ¿Cómo sabes que tu detección de la pelota roja sobre la base café va a funcionar?
No lo sé todavía. La única evidencia es una prueba preliminar con la cámara del celular y Pybricks, sin calibración ni integración con el brazo, y ni siquiera es la cámara USB de la propuesta. Ninguna fuente revisada reporta una confusión específica entre rojo y café, pero Rangarajan y Bianchini (2026) sí reportan errores de clasificación de color por brillo y por superficies oscuras o fuera de la gama definida. Por eso la separación debe probarse con luz variable, en al menos dos condiciones de iluminación.
**Frase para decir:** "Fue una prueba preliminar, no una validación; antes de afirmar que funciona hay que medirlo con luz variable."

### 25. Si tuvieras que validar tu propuesta, ¿qué harías y qué NO puedes afirmar hoy?
**Plan de pruebas (trabajo futuro):**
1. Medir el retraso entre la orden y el movimiento.
2. Medir la tasa de éxito de la toma y el depósito en un número fijo de repeticiones.
3. Repetir con al menos dos condiciones de iluminación.

**Recomendaciones asociadas:** empezar con HSV y un marcador de referencia; controlar la luz y recalibrar cuando se mueva la cámara o la base; añadir un canal de vuelta; agregar un botón de parada (como en Yilmaz et al., 2025) y definir qué hace el hub ante voltaje bajo sin computadora; y considerar un sensor de agarre.

**Lo que NO puedo afirmar hoy:** que la IA funcione sobre el brazo, cuál es su tasa de éxito, cuál es el retraso real del prototipo, ni cuánto alarga el ciclo el movimiento de un motor a la vez. La conclusión 5 del informe es de diseño: es viable por diseño, no validada.
**Frase para decir:** "Mi aporte es una propuesta fundamentada en la literatura y un plan de pruebas concreto; los resultados experimentales son el siguiente paso, y no los afirmo hoy."
