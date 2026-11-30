# Polis y Cacos — Simulador de tráfico y vigilancia urbana

Simulador de tráfico urbano con vehículos civiles, patrullas de la Guardia Civil, radares de velocidad y persecuciones. El proyecto se desarrolla sobre una **ESP32-2432S024R (CYD de 2,4", pantalla resistiva)** y evoluciona hacia una arquitectura distribuida con un **Arduino Uno R3** como controlador de infraestructura.

---

## Objetivo del proyecto

Construir una simulación urbana en dos microcontroladores, separados por responsabilidades y comunicados mediante UART.

### ESP32-2432S024R — Motor de simulación y visualización

La ESP32 se encarga del mundo simulado:

- Ejecutar la lógica de movimiento de los vehículos civiles y de las patrullas.
- Gestionar rutas, velocidades, ocupación de celdas y prevención de colisiones.
- Gestionar el comportamiento de los civiles, las patrullas y las persecuciones.
- Dibujar el mapa y los elementos móviles en la pantalla ILI9341 de `320 × 240` píxeles.
- Detectar eventos virtuales, como el paso de un vehículo por una zona de radar o el cruce de un semáforo.
- Comunicar esos eventos al Arduino y reaccionar a las decisiones que reciba de él.

### Arduino Uno R3 — Controlador de infraestructura

El Arduino será la autoridad sobre las reglas de la infraestructura urbana:

- Gestionar los ciclos y estados de los semáforos.
- Mantener los límites de velocidad asociados a cada radar o tramo controlado.
- Recibir eventos de paso detectados por la ESP32 y validar las posibles infracciones.
- Comprobar los cruces de semáforo en función del estado real que controla.
- Devolver a la ESP32 las decisiones y eventos confirmados para que esta actualice la simulación.

**Importante:** estas son las responsabilidades previstas para la arquitectura final. En la versión actual ya se ha probado la recepción de telemetría ESP32 → Arduino, pero la validación de radares y el control de semáforos todavía están pendientes de implementación e integración.

---

## Estado del desarrollo

### Alpha 1.0 — Primer mapa en la CYD

- Primera versión del simulador representada en la pantalla de la ESP32 CYD.
- Mapa de **16 × 16 celdas**.
- Los archivos HTML del proyecto sirvieron como referencia y base de diseño para el desarrollo posterior.
- Esta versión corresponde al primer prototipo visual sobre la CYD, no a una versión basada en una matriz LED 16 × 16.

### Alpha 2.0 — Ampliación del simulador

La simulación evoluciona a una cuadrícula de **32 × 24 celdas**, que sigue siendo la resolución lógica del mapa actual.

- **Pantalla:** ESP32-2432S024R con TFT ILI9341 de `320 × 240` píxeles.
- **Mapa:** cuadrícula lógica de `32 × 24` celdas, con celdas de `8 × 8` píxeles (`256 × 192` píxeles), más un panel lateral de control de `56` píxeles.
- **Renderizado incremental:** el fondo se dibuja inicialmente y después se actualizan las zonas modificadas, en lugar de redibujar toda la pantalla en cada ciclo.
  - Se restauran las celdas que han quedado libres tras el movimiento de vehículos.
  - Se dibujan los vehículos en sus nuevas posiciones, teniendo en cuenta las celdas ocupadas.
- **Red vial:** carreteras principales horizontales y verticales de doble carril, sentidos opuestos, intersecciones, retornos y callejones de sentido único.
- **Tráfico:** vehículos civiles con velocidades e intervalos de movimiento independientes.
- **Patrullas:** unidades de Guardia Civil con estados de patrulla, desplazamiento hacia una incidencia y persecución.
- **Radares virtuales:** detección local de pasos por posiciones de radar dentro de la simulación.
- **Persecuciones:** identificación visual del infractor y comportamiento posterior a la captura.

La versión actual mantiene el mapa en **32 × 24**. La referencia a otras dimensiones en conversaciones anteriores fue una confusión; no se ha cambiado a 40 × 32.

El renderizado se ha mantenido en torno a **5 FPS estables** en las pruebas realizadas. Alcanzar 10 FPS es un objetivo de optimización, no una capacidad que se dé por conseguida.

### Alpha 3.0 — Comunicación UART unidireccional

Primera integración funcional entre la ESP32 y el Arduino Uno.

- La ESP32 continúa ejecutando la simulación y generando la telemetría.
- Los mensajes que se muestran en el Monitor Serie USB de la ESP32 también se transmiten por el enlace UART.
- El Arduino Uno recibe los datos por su entrada RX y puede mostrarlos/decodificarlos en su propio Monitor Serie USB.
- Se ha probado la comunicación **ESP32 → Arduino Uno a 115200 baudios**.
- Se ha conectado una masa común entre ambas placas.
- La recepción de la telemetría se ha observado correctamente en ambos monitores, sin un retraso perceptible durante la prueba.

Esta versión demuestra que el enlace físico y la transmisión unidireccional funcionan. **Todavía no existe comunicación bidireccional validada:** el Arduino aún no devuelve decisiones a la ESP32.

### Alpha 3.1 — Comunicación UART bidireccional (siguiente hito)

El siguiente paso será habilitar el canal de retorno:

1. La ESP32 enviará eventos al Arduino.
2. El Arduino procesará esos eventos y aplicará las reglas de infraestructura que tenga implementadas.
3. El Arduino devolverá respuestas, confirmaciones o decisiones.
4. La ESP32 incorporará esas respuestas al comportamiento de la simulación.

Antes de probar la transmisión Arduino → ESP32, hay que revisar y verificar el divisor de tensión preparado para adaptar la señal TX de 5 V del Arduino a los 3,3 V admitidos por las entradas GPIO de la ESP32.

---

## Hardware y conexiones

### ESP32-2432S024R — CYD de 2,4"

Configuración de pantalla comprobada:

| Señal | GPIO |
|---|---:|
| TFT MOSI | 13 |
| TFT MISO | 12 |
| TFT SCLK | 14 |
| TFT CS | 15 |
| TFT DC | 2 |
| TFT RESET | -1 |
| Backlight (`TFT_BL`) | **27** |

El GPIO 27 está asociado al backlight de la pantalla en esta placa y no debe reutilizarse para UART.

### Enlace UART probado: ESP32 → Arduino Uno

| ESP32 CYD | Arduino Uno R3 | Estado |
|---|---|---|
| TX UART (conexión realizada en el pin de CN1 identificado como `IO22`) | Pin 10 (RX) | Recepción probada |
| GND | GND | Masa común conectada |

- Velocidad probada: **115200 baudios**.
- La identificación física exacta del pin de CN1 debe anotarse con cuidado: en la serigrafía de la placa se han observado referencias `IO22` repetidas. La prueba se realizó usando uno de esos contactos; conviene confirmar el pinout exacto antes de fijar la conexión como definitiva.
- La salida TX de 3,3 V de la ESP32 puede conectarse directamente a la entrada RX de 5 V del Arduino Uno.
- El GND de ambas placas debe estar conectado para compartir la misma referencia eléctrica.

### Canal de retorno pendiente: Arduino Uno → ESP32

La salida TX del Arduino Uno trabaja a 5 V y **no debe conectarse directamente a un GPIO de la ESP32**.

- Se ha preparado un divisor de tensión, pero todavía no se ha verificado eléctricamente ni probado en funcionamiento.
- El divisor debe reducir los 5 V del TX del Arduino a un nivel adecuado para la entrada de 3,3 V de la ESP32.
- La conexión de retorno prevista utilizará un GPIO de entrada de la ESP32 expuesto en el conector correspondiente, una vez confirmado el pinout de la revisión concreta de la CYD.
- No se debe dar por validada la comunicación bidireccional hasta comprobar tanto el divisor como la recepción de datos en la ESP32.

---

## Criterios de arquitectura

- **Separación de responsabilidades:** la ESP32 simula el comportamiento de los vehículos; el Arduino controla las reglas de la infraestructura.
- **Autoridad de los estados:** el Arduino será la fuente de verdad para los estados de los semáforos y los límites de velocidad que administra.
- **Comunicación por eventos:** transmitir cambios y eventos relevantes, evitando enviar innecesariamente el estado completo de la simulación en cada actualización de pantalla.
- **Ejecución no bloqueante:** utilizar máquinas de estados y temporización con `millis()` para que semáforos, radares y recepción UART puedan atenderse de forma concurrente.
- **Renderizado independiente de la simulación:** aumentar la frecuencia de refresco de pantalla no tiene por qué acelerar la lógica temporal del mundo simulado. La frecuencia de simulación y los FPS de renderizado deben poder ajustarse por separado.

---

## Próximos pasos

1. Revisar el divisor de tensión preparado para el canal Arduino TX → ESP32 RX y comprobar sus conexiones y valores.
2. Confirmar el pinout físico exacto del conector de la CYD utilizado para UART.
3. Implementar y probar la comunicación bidireccional (**Alpha 3.1**).
4. Diseñar el sketch del Arduino como controlador no bloqueante de semáforos y radares.
5. Definir los mensajes de evento y respuesta entre ambos microcontroladores.
6. Integrar la validación de velocidad y los estados de los semáforos en la simulación.
7. Mejorar el comportamiento de civiles y patrullas, incluyendo la gestión de persecuciones y el retorno de las unidades a patrulla.
8. Diseñar un mapa vial más claro y realista, manteniendo la cuadrícula lógica de `32 × 24` salvo que una revisión posterior justifique cambiarla.
9. Investigar la optimización necesaria para pasar de los **5 FPS actuales** a un objetivo de **10 FPS**.

---

## Historial resumido

| Versión | Hito |
|---|---|
| Alpha 1.0 | Primer mapa de 16 × 16 en la ESP32 CYD |
| Alpha 2.0 | Simulación ampliada a 32 × 24, tráfico, patrullas, radares virtuales y renderizado incremental |
| Alpha 3.0 | UART unidireccional ESP32 → Arduino Uno, probada a 115200 baudios |
| Alpha 3.1 | Objetivo: comunicación UART bidireccional |
