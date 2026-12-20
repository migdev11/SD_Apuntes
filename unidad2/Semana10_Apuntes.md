# Semana 10: Introducción a FreeRTOS

## Datos clave en ESP32
* **Origen:** Creado por Richard Barry (2003), mantenido por AWS (desde 2017) bajo licencia MIT gratuita; ocupa aprox. 5–10 KB y soporta más de 40 arquitecturas.
* **Integrado:** Viene incluido de forma nativa en el ESP32 y arranca automáticamente.
* **Arquitectura dual-core (ESP32 clásico):**
  * **Core 0 (`PRO_CPU`):** Protocolos inalámbricos (Wi-Fi, Bluetooth), sistema y tarea `IDLE0`.
  * **Core 1 (`APP_CPU`):** Programa del usuario (`loopTask = setup() + loop()`) y tarea `IDLE1`.
  * *(Nota: ESP32-S2 y C3 tienen un solo núcleo).*

## Estados de una tarea
* **Running:** Usando el procesador en este momento.
* **Ready:** Lista para ejecutarse, esperando turno.
* **Blocked:** Esperando un tiempo (`vTaskDelay()`) o la llegada de un dato/evento.
* **Suspended:** Pausada manualmente; fuera de la fila hasta que otra tarea la despierte.

## Memoria y funciones principales
* **Pila (*Stack*):** Memoria privada de cada tarea organizada en orden **LIFO**.
* **`xTaskCreate()`:** Crea una tarea libre (se ejecuta en un núcleo disponible).
* **`xTaskCreatePinnedToCore(..., 0 ó 1)`:** Fija una tarea al Core 0 o al Core 1.
* **`vTaskDelay(pdMS_TO_TICKS(ms))`:** Duerme solo esa tarea por un tiempo en milisegundos, dejando correr a las demás.

## Comunicación y protección entre tareas
* **Colas (*Queues*):** Envían copias de datos de forma segura entre tareas en orden **FIFO** usando memoria dinámica (*heap*).
  * `xQueueCreate(longitud, tamano_elemento)` → devuelve un `QueueHandle_t`.
  * `xQueueSend()` → envía/copia un dato a la cola.
  * `xQueueReceive()` → extrae el dato más antiguo.
* **Mutex:** Mecanismo de "llave" para evitar que dos tareas usen el mismo bus (ej. I2C o SPI) al mismo tiempo y corrompan los datos.
  * `xSemaphoreTake()` → toma la llave antes de usar el recurso.
  * `xSemaphoreGive()` → devuelve la llave al terminar.

## Referencias

[1] R. Barry, *Mastering the FreeRTOS Real Time Kernel*. [En línea]. Disponible en: https://www.freertos.org/Documentation/02-Kernel/07-Books-and-manual/01-RTOS_book. [Accedido: 19 dic. 2026].

[2] Material de clase, "Sistemas Digitales · Semana 7 · ESP32: RTOS y Desarrollo de Proyectos Embebidos," presentación de diapositivas (`RTOS_ESP32_nueva_version_unificada (1).pptx`).

[3] Espressif Systems, "FreeRTOS Overview," *ESP-IDF Programming Guide (stable)*. [En línea]. Disponible en: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos.html. [Accedido: 19 dic. 2026].

[4] Espressif Systems, "ESP-IDF FreeRTOS (SMP) v5.0," *ESP-IDF Programming Guide*. [En línea]. Disponible en: https://docs.espressif.com/projects/esp-idf/en/v5.0/esp32/api-guides/freertos-smp.html. [Accedido: 19 dic. 2026].

[5] FreeRTOS, "Task states," *FreeRTOS Documentation*. [En línea]. Disponible en: https://freertos.org/RTOS-task-states.html. [Accedido: 19 dic. 2026].