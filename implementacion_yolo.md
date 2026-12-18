# Borrador: 4.3.1 Implementación del módulo de IA con YOLO

> Texto para pegar en la sección 4.3 del informe. Lo que viene de las fuentes lleva autor y año. Lo marcado **[PROPUESTA]** es diseño propio y no está probado sobre el brazo. Al final hay una lista de datos por verificar contra los PDF antes de incluirlo.

---

## Qué papel cumple YOLO en el proyecto

YOLO (*You Only Look Once*) es un detector de objetos basado en una red neuronal convolucional: con una sola pasada por la imagen entrega, para cada objeto, su clase, una caja delimitadora y un nivel de confianza [cita pendiente: definición general de YOLO]. Es la etapa de IA propiamente dicha de la propuesta. La segmentación HSV (sección 4.1.5) queda como línea base sin entrenamiento y como punto de comparación.

El modelo corre en la PC, no en el ESP32 ni en el hub. El ESP32 solo recibe las órdenes por Wi-Fi y las emite por BLE (sección 4.2).

## Cómo lo implementan las fuentes

**Tabla A**

*Implementaciones con YOLO en las fuentes revisadas*

| Trabajo | Versión | Imágenes de entrenamiento | Épocas | Dónde corre | Inferencia | Enlace con el microcontrolador |
| ------- | ------- | ------------------------- | ------ | ----------- | ---------- | ------------------------------ |
| Rangarajan y Bianchini (2026) | YOLO11n-OBB | 540 (362 entrenamiento, 124 validación, 54 prueba), con aumento de datos en Roboflow | 100 | CPU Intel Xeon de 2 núcleos | 46,4 ms por fotograma de 1280×720 | Cable USB, comandos serie al brazo |
| Dang et al. (2026) | YOLOv12 | Unas 200 por clase (total no indicado) | 100 en las curvas | Unidad de cómputo local | No reporta | ESP32 con PCA9685 (I2C); MQTT en la interfaz web |
| Capaldi (2024) | YOLOv8 | 116 (86, 14 y 16), 6 clases | 50 | PC | 8,41 ms (GPU), 52,1 ms (Apple M2) y 62,8 ms (Ryzen 9, CPU) | ESP-NOW mediante dos ESP32 |
| Shah y Arockia Doss (2026) | YOLOv8-OBB | 9086 (80 % entrenamiento, 20 % validación) | 100 | ROS 2, en simulación | No reporta | Wi-Fi con WebSockets hacia el ESP32 |

*Nota.* Elaboración propia a partir de las fuentes citadas. Los tamaños del modelo (n, s, m) solo se indican en Rangarajan y Bianchini (2026).

Tres hechos de las fuentes que orientan el diseño:

- Un conjunto pequeño alcanza para una escena controlada: en el trabajo de Capaldi (2024) bastaron 116 imágenes y 50 épocas, con mAP50 de 0,955; en el de Rangarajan y Bianchini (2026), 540 imágenes con aumento de datos (precisión de 0,968 y recall de 0,985 en validación).
- Todos los trabajos entrenan con la herramienta Ultralytics o equivalente, partiendo de pesos preentrenados (confirmado en Rangarajan y Bianchini, 2026, y en Capaldi, 2024), y etiquetan con Roboflow o LabelStudio.
- La inferencia en CPU es viable: 46,4 ms por fotograma en el trabajo de Rangarajan y Bianchini (2026) y 52,1 a 62,8 ms en el de Capaldi (2024).

## Propuesta paso a paso para el brazo LEGO

1. **Montaje de la cámara. [PROPUESTA]** Una cámara USB fija sobre el área de trabajo, apuntando hacia la mesa, con un marcador ArUco como referencia, como en el montaje de Rangarajan y Bianchini (2026). La posición queda fija para no descalibrar.

2. **Clases a detectar. [PROPUESTA]** Dos: `pelota` y `cubo` (destino). Con una clase por objeto el detector entrega directamente la posición de origen y la de destino. Se puede agregar `base` si hace falta.

3. **Conjunto de imágenes. [PROPUESTA con base en las fuentes]** Fotografiar la escena real con la cámara del montaje, con la pelota y el cubo en distintas posiciones y con al menos dos condiciones de luz (la iluminación es la limitación más reportada). Etiquetar con Roboflow, como en Rangarajan y Bianchini (2026) y Dang et al. (2026). Como orden de magnitud, las fuentes usan desde 116 imágenes (Capaldi, 2024) hasta unas 200 por clase (Dang et al., 2026). Dividir en entrenamiento, validación y prueba con proporciones parecidas a las de Rangarajan y Bianchini (2026): cerca de 67 %, 23 % y 10 %.

4. **Entrenamiento. [PROPUESTA]** Un modelo YOLO de tamaño nano (YOLOv8n o YOLO11n) a partir de pesos preentrenados, con Ultralytics en Google Colab con GPU, como en Rangarajan y Bianchini (2026). De 50 a 100 épocas, que es el rango de las cuatro fuentes. Se usan cajas normales y no orientadas (OBB), porque la pelota es redonda y no hace falta conocer su ángulo; Rangarajan y Bianchini (2026) usaron OBB porque necesitaban la orientación de un bolígrafo.

5. **Inferencia en la PC. [PROPUESTA]** Cada fotograma pasa por el modelo con un umbral de confianza (Rangarajan y Bianchini, 2026, usaron 0,70 como umbral). De cada detección se toma el centro de la caja (cx, cy) en píxeles. Para evitar cajas duplicadas sobre el mismo objeto, un problema reportado por Capaldi (2024), se aplica la supresión de no máximos que ya incluye YOLO y se conserva la detección de mayor confianza por clase.

6. **De píxeles a posición en la mesa.** Dos caminos que dan las fuentes:
   - Homografía con el marcador ArUco (Rangarajan y Bianchini, 2026), que lleva el píxel a coordenadas de la mesa.
   - Proyección con la cámara calibrada. En el trabajo de Shah y Arockia Doss (2026) se usan las ecuaciones $A = -c\,\frac{v - c_y}{f_y} + \Delta x$ y $B = -c\,\frac{u - c_x}{f_x} + \Delta y$, donde $(u, v)$ es el píxel, $(c_x, c_y)$ el centro óptico, $(f_x, f_y)$ las distancias focales, $c$ la profundidad y $(\Delta x, \Delta y)$ el desplazamiento respecto a la base del robot **[verificar las ecuaciones contra el PDF]**. Con la cámara fija sobre una mesa plana, la profundidad $c$ es constante.

7. **De posición a ángulos. [PROPUESTA]** Tabla de calibración con interpolación lineal: se coloca la pelota en varios puntos conocidos, se lleva el brazo a cada uno con la página del ESP32, se anotan los ángulos de base, codo y muñeca y se interpola para los puntos intermedios. Es la opción más simple para el hub. Alternativas: cinemática inversa geométrica (sección 4.1.3) o una red neuronal entrenada con esa misma tabla (Mada Sanjaya et al., 2018).

8. **Envío de órdenes. [PROPUESTA]** El módulo usa las mismas rutas HTTP de la página web (una para fijar el ángulo y otra para accionar) **[rutas y parámetros reales por confirmar con el código del ESP32]**. Ninguna de las cuatro fuentes describe el formato exacto de sus comandos con el detalle necesario para copiarlo, así que el formato se diseña a partir del prototipo.

9. **Secuencia y espera. [PROPUESTA]** Como el hub mueve una articulación por orden y no devuelve confirmación, el módulo envía una orden, espera un tiempo igual al desplazamiento angular dividido entre 200 °/s más un margen, y recién entonces envía la siguiente. Secuencia: garra abre, base, codo, muñeca, garra cierra, retirada, traslado al cubo, garra abre y regreso a cero.

## Pseudocódigo del módulo (ilustrativo, no probado)

```python
# [PROPUESTA] El uso de la API de Ultralytics es conocimiento externo al informe.
from ultralytics import YOLO
import cv2, requests, time

model = YOLO("best.pt")            # entrenado con las clases: pelota, cubo
cam = cv2.VideoCapture(0)
ESP32 = "http://192.168.4.1"       # [confirmar dirección y rutas con el código del ESP32]

def detectar(frame):
    r = model(frame, conf=0.70)[0]
    centros = {}
    for caja, cls in zip(r.boxes.xywh, r.boxes.cls):
        cx, cy = float(caja[0]), float(caja[1])
        centros[model.names[int(cls)]] = (cx, cy)
    return centros

def pixel_a_angulos(cx, cy):
    ...                            # tabla con interpolación, o cinemática inversa

def mover(articulacion, angulo, angulo_actual):
    requests.get(f"{ESP32}/...", params={"j": articulacion, "a": angulo})   # [ruta por confirmar]
    time.sleep(abs(angulo - angulo_actual) / 200 + 0.5)   # 200 °/s + margen de ejemplo

ok, frame = cam.read()
objetos = detectar(frame)
if "pelota" in objetos and "cubo" in objetos:
    angulos_pelota = pixel_a_angulos(*objetos["pelota"])
    angulos_cubo = pixel_a_angulos(*objetos["cubo"])
    # ejecutar la secuencia de la tarea en orden, una articulación por orden
```

## Qué es de las fuentes y qué es propuesta propia

| Elemento | Origen |
| -------- | ------ |
| Entrenar YOLO nano con pesos preentrenados, 50 a 100 épocas, Ultralytics y Colab | Fuentes (Rangarajan y Bianchini, 2026; Capaldi, 2024; Shah y Arockia Doss, 2026) |
| Etiquetado en Roboflow o LabelStudio | Fuentes |
| Inferencia en CPU de 46,4 a 62,8 ms | Fuentes (Rangarajan y Bianchini, 2026; Capaldi, 2024) |
| PC con YOLO y ESP32 como enlace inalámbrico | Fuentes (Capaldi, 2024; Dang et al., 2026; Shah y Arockia Doss, 2026) |
| Homografía con ArUco | Fuente (Rangarajan y Bianchini, 2026) |
| Clases pelota y cubo, cajas normales | Propuesta propia |
| Tabla con interpolación lineal | Propuesta propia (sin antecedente exacto) |
| Enviar órdenes a las rutas HTTP del ESP32 y esperar por tiempo fijo | Propuesta propia (el hub no devuelve confirmación) |
| Hub LEGO 51515 como receptor final | Propuesta propia (ninguna fuente usa YOLO con este hub) |

## Limitaciones y mitigaciones reportadas

- **Lazo abierto.** El sistema detecta una vez y ejecuta toda la secuencia sin retroalimentación visual, igual que en Rangarajan y Bianchini (2026). No corrige un agarre fallido.
- **Brillos y luz.** En Rangarajan y Bianchini (2026), los destellos retrasaron la clasificación de color; mitigaron con redetección cuando la confianza era baja. Se recomienda luz constante y probar en al menos dos condiciones.
- **Deriva de calibración.** Un pequeño desplazamiento de la cámara o de la base acumula errores; Rangarajan y Bianchini (2026) recalibran el ArUco antes de cada sesión.
- **Objetos tapados o duplicados.** Capaldi (2024) reporta que YOLOv8 omite objetos parcialmente tapados y duplica cajas; se mitiga con la supresión de no máximos y manteniendo la escena despejada.
- **Retraso del enlace.** Capaldi (2024) advierte que el Wi-Fi tiene demasiado retraso para control en tiempo real con una PC; por eso el diseño envía órdenes puntuales por etapas, no seguimiento continuo.
- **Sin validación.** Nada de esto se probó sobre el brazo. La tasa de éxito, el retraso real y el efecto de la luz quedan como trabajo futuro (plan de pruebas de la sección 4.3).

---

## Verificar antes de pegar en el informe

1. **Dang et al. (2026).** El informe dice que no reporta precisión y que YOLOv12 corre solo con CPU. NotebookLM indica que las curvas de la Fig. 21 muestran valores aproximados (precisión ~0,96, recall ~0,94, mAP50 ~0,96), que no reportan tiempo de inferencia ni tasa de éxito numérica, y que el tipo de procesamiento (CPU o GPU) **no está en la fuente**. Revisar el PDF y corregir la frase del informe y la Tabla 1 si hace falta.
2. **Capaldi (2024).** NotebookLM da un mAP50 global de 0,955 pero 0,995 en cada clase, lo cual no cuadra, y escribe el mAP50-95 como "924 %" (sería 0,924). Revisar la Tabla 5 del PDF antes de citar el 0,955.
3. **Rangarajan y Bianchini (2026).** Los conteos de imágenes no cuadran del todo (118 descargadas más 10 propias frente a 101 fotos fuente, y 330 preliminares frente a 540 finales). Verificar en el PDF antes de citar el origen del conjunto; la división 362/124/54 y las 100 épocas se ven consistentes.
4. **Ecuaciones de Shah y Arockia Doss (2026).** Transcritas por NotebookLM; comprobar con el PDF (Sección 4.2.1, Figs. 1 y 2).
5. **Nuevo dato útil.** Rangarajan y Bianchini (2026) reportan 46,4 ms por fotograma en CPU con YOLO11n-OBB; el informe actual solo cita los tiempos de Capaldi (2024). Agregarlo a la sección 4.1.7 y a la Tabla 3.
6. **Rangarajan en la Tabla 4.** Su enlace es USB serie a la tarjeta del brazo; se puede añadir como fila.
7. **Formato de comandos.** Rangarajan y Bianchini (2026) y Capaldi (2024) no detallan el formato exacto de los mensajes; no afirmar lo contrario.
