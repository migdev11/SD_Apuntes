# Semana 8: Sistemas Operativos de Tiempo Real (RTOS)

## ¿Qué es un RTOS?
* **Definición:** Un RTOS (*Real-Time Operating System*) es un sistema operativo muy ligero y de código abierto pensado para microcontroladores y dispositivos IoT como el ESP32, con soporte para más de 40 arquitecturas (incluidas RISC-V y ARMv8-M) [1], [2], [3].
* **Objetivo principal (determinismo):** Un RTOS **no busca ser más rápido en promedio**, sino **predecible (determinista)**. Su garantía es atender siempre lo más urgente respetando prioridades y fechas límite (*deadlines*), dentro de un tiempo máximo acotado [1], [4].
* **Tamaño y componentes del kernel:** El kernel suele ocupar entre **4 000 y 9 000 bytes** en su tamaño binario típico e incluye un planificador multitarea, primitivas de comunicación entre tareas y soporte para multiprocesamiento simétrico (SMP) [2].

## Pilares básicos
* **Multitarea y concurrencia (`Tasks`):** En lugar de un solo bloque gigante, el programa se divide en mini programas independientes (por ejemplo: leer un sensor, atender un botón y actualizar una pantalla), cada uno con su propio bucle infinito [1], [4].
* **Prioridades:** Cada tarea recibe un número asignado por el programador. A mayor número, mayor importancia ante el sistema [4].
* **Planificador (*Scheduler*):** Actúa como el "jefe" del RTOS: siempre concede el procesador a la tarea lista más prioritaria; si llega un evento urgente mientras corre algo menos importante, lo pausa para atender lo crítico primero [1], [4].

## SO de propósito general vs. RTOS
Comparación directa de enfoque y comportamiento [4]:

| Criterio | Propósito general (Windows, Linux) | RTOS (FreeRTOS) |
| :--- | :--- | :--- |
| **¿Qué le importa?** | Que todo funcione bien en promedio | Que lo urgente llegue a tiempo, siempre |
| **Reparte el trabajo** | Un poco de tiempo para cada programa | Por prioridades: lo urgente primero |
| **¿Predecible?** | No (no determinista) | Sí (determinista) |
| **Tiempo de respuesta** | Variable (hoy 1 ms, mañana 20 ms) | Acotado: un máximo que nunca se pasa |
| **¿Dónde se usa?** | Computadoras, celulares | ESP32, airbags, drones, marcapasos |
| **Analogía** | *Buffet* (todos comen un poco) | *Sala de urgencias* (el más grave primero) |

## Problemas del *Superloop* frente a un RTOS
Comparación entre el bucle tradicional (`setup()`/`loop()`) y el enfoque basado en tareas [4]:

| Problema en el *Superloop* | Cómo lo resuelve un RTOS |
| :--- | :--- |
| **Todo va en fila:** si una parte tarda (ej. conexión Wi-Fi), todas las demás esperan. | **Tareas independientes:** cada función corre en su propio bucle separado. |
| **`delay()` bloquea la CPU:** si se presiona un botón durante la pausa, la pulsación se pierde. | **Espera sin bloquear:** `vTaskDelay()` duerme únicamente a esa tarea; las demás siguen ejecutándose. |
| **Sin prioridades ni predictibilidad:** un botón crítico vale lo mismo que un LED. | **Planificador:** reparte el tiempo de CPU en milisegundos dando la ilusión de simultaneidad. |
| **Difícil de escalar:** cada función nueva alarga el ciclo y obliga a reorganizar el código. | **Prioridades:** si aparece algo urgente, pausa lo secundario y lo atiende de inmediato. |

* **Idea clave para el cuaderno:** en el *superloop* decide **el orden del código**; en un RTOS decide **la prioridad** [4].

## Ejemplo práctico: mismo problema, dos enfoques
En un programa tradicional con `delay()`, el botón queda desatendido mientras parpadea el LED; con tareas independientes en FreeRTOS, se revisa de forma periódica sin verse afectado por las esperas de otras partes [4]:

```c
// Superloop tradicional (bloqueante) — se ejecuta dentro de loopTask en el Core 1
void loop() {
  digitalWrite(LED, HIGH);
  delay(1000); // CPU detenida 1 s
  digitalWrite(LED, LOW);
  delay(1000); // CPU detenida otro segundo
  int valor = analogRead(SENSOR);
  Serial.println(valor);
  if (digitalRead(BOTON) == LOW)
    Serial.println("¡Botón!");
} // El botón solo se revisa ~1 vez cada 2 segundos: se pierden pulsaciones.

// Tarea independiente con FreeRTOS (no bloqueante)
void tareaBoton(void *p) {
  for (;;) {
    if (digitalRead(BOTON) == LOW) avisar();
    vTaskDelay(pdMS_TO_TICKS(20)); // Duermen solo esta tarea por 20 ms
  }
} // Botón revisado cada 20 ms de manera constante.
```

*(Las tareas `tareaLED` y `tareaSensor` se crean aparte en `setup()`, usando `xTaskCreate()` para dejarlas libres en un núcleo desocupado o `xTaskCreatePinnedToCore()` para fijarlas al Core 0 o Core 1)* [4].

## Puntos clave de repaso
* Un RTOS garantiza **tiempos de respuesta acotados**, no mayor velocidad bruta del reloj.
* Evitar `delay()` en aplicaciones con múltiples eventos concurrentes es la primera mejora al migrar de *superloop* a RTOS.
* Es ideal en sistemas donde el retraso compromete la seguridad o el funcionamiento correcto (ej. controladores automotrices, drones o equipos médicos).

## Referencias

[1] FreeRTOS, "RTOS Fundamentals," *FreeRTOS Documentation*. [En línea]. Disponible en: https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals. [Accedido: 19 dic. 2026].

[2] Amazon Web Services, "FreeRTOS kernel fundamentals," *AWS Documentation*. [En línea]. Disponible en: https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-kernel.html. [Accedido: 19 dic. 2026].

[3] Amazon Web Services, "Amazon FreeRTOS FAQs," *AWS*. [En línea]. Disponible en: https://aws.amazon.com/freertos/faqs/. [Accedido: 19 dic. 2026].

[4] Material de clase, "Sistemas Digitales · Semana 7 · ESP32: RTOS y Desarrollo de Proyectos Embebidos," presentación de diapositivas (`RTOS_ESP32_nueva_version_unificada (1).pptx`).