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

**Estado:** Versión **Beta 1 alcanzada, validada en hardware real y con estabilidad confirmada**. La arquitectura distribuida está plenamente operativa: el Arduino Uno controla tanto la validación de los 3 radares como los ciclos de semáforos de 5 estados, y la ESP32 ejecuta la simulación a 10 FPS estables con renderizado incremental y panel táctil de dos vistas.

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

### Alpha 3.1 — Comunicación UART bidireccional (validada)

Se habilitó y validó el canal de retorno usando únicamente el conector **`P3`** de la CYD 2,4" (`TX=GPIO 22`, `RX=GPIO 35` con divisor de tensión `5 V → 3,3 V`) y `SoftwareSerial` en el Arduino Uno (`Pin 10 RX`, `Pin 11 TX`) a `9600` baudios:

1. La ESP32 envía tramas al Arduino Uno.
2. El Arduino Uno las procesa y responde por el canal de retorno.
3. La ESP32 recibe las respuestas de forma no bloqueante sin afectar al renderizado.

### Alpha 4.0 — Control de radares en Arduino Uno, 3 radares y botón táctil

Primera versión funcional con delegación real de reglas de tráfico al Arduino Uno:

- **3 radares bidireccionales** vigilando ambos carriles de cada carretera horizontal y dibujados en el césped adyacente para no solaparse con los vehículos:
  - Radar 1 (`(10, 4..5)`, icono en `(10, 3)`): límite **70 km/h**
  - Radar 2 (`(20, 12..13)`, icono en `(20, 14)`): límite **60 km/h**
  - Radar 3 (`(10, 20..21)`, icono en `(10, 19)`): límite **50 km/h**
- **Autoridad en el Arduino Uno ([`arduino_uno_radares.ino`](arduino_uno_radares/arduino_uno_radares.ino)):** la ESP32 envía `RADAR,<id>,<vehiculoId>,<vel>` al detectar un paso y el Uno valida el límite, devolviendo `INFRACCION,...` u `OK,...`.
- **Botón táctil `FORZAR INFRACCION` (`XPT2046`, `CS=33`, `IRQ=36`):** selecciona al civil más cercano al **Radar 2** (central), lo acelera y lo dirige hacia el Radar 2 (sin teletransporte) para disparar el flujo completo `ESP32 → Arduino Uno → ESP32` y el despliegue de la Guardia Civil.

### Alpha 5.0 — Semáforos de 5 estados, 10 FPS y contraste de velocidades

- **Semáforos controlados por el Arduino Uno:** máquina de estados no bloqueante de 5 fases (`0: H-Verde/V-Rojo`, `1: H-Amarillo/V-Rojo`, `2: Todo Rojo`, `3: H-Rojo/V-Verde`, `4: H-Rojo/V-Amarillo`) enviada por UART (`SEM,<estado>`) y dibujada en las **9 intersecciones principales `2 × 2`**.
- **Comportamiento vial:** los civiles (y patrullas rutinarias) se detienen ante rojo y amarillo antes de entrar en el cruce; las patrullas en alerta (`ACUDIENDO` / `PERSIGUIENDO`) pueden saltarse el semáforo.
- **Renderizado a 10 FPS:** intervalo de refresco reducido de `200 ms` a `100 ms` manteniendo la estabilidad en pantalla.
- **Mayor rango visual de velocidades:** civiles entre `40 km/h` (`950 ms/celda`) y `130 km/h` (`180 ms/celda`), con patrullas de persecución a `160 ms/celda`.
- **Enlace UART:** preparado para operar a `9600` o `19200` baudios ajustando `UNO_UART_BAUD` / `ESP_UART_BAUD`.

### Beta 1 — Versión alcanzada, validada y estable

- **Corrección de carriles prohibidos en intersecciones:** al salir de cualquier cruce `TILE_INTERSECTION` hacia una carretera o callejón, solo se permite entrar si el carril destino coincide con la dirección de salida (`exitMask[ny][nx] & DIR_BIT[d]`), eliminando los giros en sentido contrario y los bucles.
- **Variación dinámica de velocidades en tiempo real:** cada `3,5 s` los civiles ajustan su velocidad (`40–125 km/h`), las patrullas rutinarias varían su ritmo (`380–580 ms/celda`) y el botón demo genera infractores aleatorios entre `110` y `140 km/h`.
- **Persecuciones más visibles:** duración mínima de `4 s` antes de permitir la captura para poder observar la huida y el despliegue policial completo.
- **Panel lateral `CONTROL` con 2 vistas táctiles:** tocando el panel lateral con el lápiz se alterna (sin reducir el mapa `32 × 24`) entre la **Vista 1 (Estado/Alertas/Guardias)** y la **Vista 2 (Velocidades en tiempo real de `C1`, `C2`, `C3`, `G1`, `G2` y estado del semáforo `SEM`)**.
- **Funcionamiento demostrado y estabilidad confirmada:**
  - Comunicación UART bidireccional estable entre ESP32 y Arduino Uno a `19200` baudios sobre `P3`.
  - Autoridad real comprobada en el Arduino Uno (sin el Arduino conectado/activo no se generan alertas de radar ni cambian los semáforos).
  - Prueba autónoma prolongada superada alimentando ambas placas desde *power bank*, sin reinicios, bloqueos ni caídas de FPS (`10 FPS` sostenidos).

---

## Hardware y conexiones

### ESP32-2432S024R — CYD de 2,4"

Configuración de pantalla y táctil comprobada:

| Señal | GPIO |
|---|---:|
| TFT MOSI | 13 |
| TFT MISO | 12 |
| TFT SCLK | 14 |
| TFT CS | 15 |
| TFT DC | 2 |
| TFT RESET | -1 |
| Backlight (`TFT_BL`) | **27** |
| Touch CS (`XPT2046`) | **33** |
| Touch IRQ (`XPT2046`) | **36** |

El GPIO 27 está asociado al backlight de la pantalla en esta placa y no debe reutilizarse para UART.

### Enlace UART bidireccional probado (solo conector `P3`)

| ESP32 CYD (`P3`) | Arduino Uno R3 | Estado |
|---|---|---|
| Pin 1 (`GND`) | `GND` | Masa común conectada |
| Pin 2 (`GPIO 35`, RX) | `Pin 11` (TX) vía divisor `5 V → 3,3 V` | Validado |
| Pin 3 (`GPIO 22`, TX) | `Pin 10` (RX) directo (`3,3 V → 5 V`) | Validado |
| Pin 4 (`GPIO 21`) | *(libre)* | Sin conectar |

- Velocidad del protocolo UART: **9600 / 19200 baudios** (configurable mediante `UNO_UART_BAUD` en la ESP32 y `ESP_UART_BAUD` en el Arduino Uno).

---

## Criterios de arquitectura

- **Separación de responsabilidades:** la ESP32 simula el comportamiento de los vehículos; el Arduino controla las reglas de la infraestructura.
- **Autoridad de los estados:** el Arduino será la fuente de verdad para los estados de los semáforos y los límites de velocidad que administra.
- **Comunicación por eventos:** transmitir cambios y eventos relevantes, evitando enviar innecesariamente el estado completo de la simulación en cada actualización de pantalla.
- **Ejecución no bloqueante:** utilizar máquinas de estados y temporización con `millis()` para que semáforos, radares y recepción UART puedan atenderse de forma concurrente.
- **Renderizado independiente de la simulación:** aumentar la frecuencia de refresco de pantalla no tiene por qué acelerar la lógica temporal del mundo simulado. La frecuencia de simulación y los FPS de renderizado deben poder ajustarse por separado.

---

## Posibles mejoras futuras (Beta 2+)

1. Evaluar nuevas reglas viales, más vehículos o intersecciones adicionales manteniendo la estabilidad actual.
2. Explorar un visor externo opcional por `Serial` USB o interfaz web si se requiere proyección en pantalla grande.

---

## Historial resumido

| Versión | Hito |
|---|---|
| Alpha 1.0 | Primer mapa de 16 × 16 en la ESP32 CYD |
| Alpha 2.0 | Simulación ampliada a 32 × 24, tráfico, patrullas, radares virtuales y renderizado incremental |
| Alpha 3.0 | UART unidireccional ESP32 → Arduino Uno |
| Alpha 3.1 | Comunicación UART bidireccional validada en conector `P3` |
| Alpha 4.0 | 3 radares bidireccionales controlados por Arduino Uno + botón táctil `FORZAR INFRACCION` |
| Alpha 5.0 | Semáforos de 5 estados controlados por Arduino Uno, renderizado a 10 FPS y contraste `40–130 km/h` |
| **Beta 1** | **Versión alcanzada y validada: carriles corregidos, velocidades dinámicas, panel táctil de 2 vistas y estabilidad confirmada** |
