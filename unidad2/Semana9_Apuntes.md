# Semana 9: Procesos y Threads – Conceptos de planificación

## Proceso vs. Thread (Hilo)
Los sistemas operativos virtualizan la CPU y gestionan la memoria y la concurrencia apoyándose en la distinción entre procesos e hilos [1], [2]:

| Característica | Proceso | Thread (Hilo) |
| :--- | :--- | :--- |
| **Definición** | Programa en ejecución completo e independiente | Unidad básica de ejecución dentro de un proceso |
| **Espacio de memoria** | Propio y aislado (código, datos, *heap* y pila) | Comparte el código, datos y *heap* del proceso; solo tiene su propia pila (*stack*) y registros |
| **Comunicación** | Más costosa y compleja (aislamiento entre procesos) | Directa mediante memoria compartida |
| **Riesgo principal** | Mayor sobrecarga y consumo al crear o alternar | Condiciones de carrera (*race conditions*) si varios hilos modifican un mismo dato sin control |
| **Cambio de contexto** | Más pesado (requiere cambiar el espacio de memoria) | Más ligero y rápido |
| **Equivalente en FreeRTOS** | Suele haber un único espacio de memoria para todo el firmware | Corresponde conceptualmente a cada tarea (*Task*) |

## Concurrencia, paralelismo y cambio de contexto
* **Concurrencia vs. paralelismo:** La **concurrencia** permite que varias tareas avancen alternándose en un mismo núcleo; el **paralelismo** ocurre cuando varias tareas se ejecutan literalmente al mismo instante en múltiples núcleos [2].
* **Cambio de contexto (*Context Switch*):** Cuando el sistema alterna entre dos hilos, guarda el estado actual del primero (registros de CPU, contador de programa y puntero de pila) y carga el estado guardado del siguiente para que ambos retomen exactamente donde se quedaron [2].
* **Condiciones de carrera (*Race conditions*):** Surgen cuando dos o más hilos acceden simultáneamente a una variable o recurso compartido y el resultado final depende del orden impredecible en que el planificador los intercale [2]. Para evitarlo se requieren mecanismos de sincronización (como bloqueos o *mutex*).

## Conceptos de planificación (*Scheduling*)
* **Planificador (*Scheduler*):** Componente encargado de decidir qué proceso o hilo toma el control de la CPU en cada momento [1], [3].
* **Planificación expropiativa (*Preemptive*):** El sistema operativo puede interrumpir un hilo en ejecución (por ejemplo, mediante una interrupción de temporizador o por la llegada de una tarea más urgente) para ceder la CPU a otro hilo.
* **Planificación cooperativa (no expropiativa):** El hilo conserva la CPU hasta que termina su trabajo, se bloquea o la libera voluntariamente. Si entra en un bucle infinito sin ceder control, puede detener al resto del sistema.

## Políticas (algoritmos) de planificación
Resumen de las políticas clásicas analizadas para ordenar la ejecución en la CPU [3]:

| Política | Tipo | Cómo funciona | Ventaja / Desventaja |
| :--- | :--- | :--- | :--- |
| **FIFO / FCFS** (*First-In, First-Out*) | No expropiativa | Ejecuta los trabajos en estricto orden de llegada. | Muy simple; sufre el **efecto convoy** (un trabajo muy largo retrasa a varios cortos que llegan detrás). |
| **SJF** (*Shortest Job First*) | No expropiativa | Elige el trabajo disponible con menor duración total. | Minimiza el tiempo medio de retorno si todos llegan juntos; un trabajo corto que llega después debe esperar al largo en curso. |
| **STCF** (*Shortest Time-to-Completion First*) | Expropiativa | Variante de SJF: si llega un trabajo más corto que el tiempo restante del actual, lo interrumpe. | Mejora el tiempo de retorno frente a SJF cuando los trabajos llegan en distintos instantes; requiere estimar duraciones. |
| **Round Robin** (*Time-slicing*) | Expropiativa | Asigna un turno fijo (*quantum*) a cada hilo listo de forma circular. | Excelente tiempo de respuesta e interactividad; si el *quantum* es demasiado corto, aumenta la sobrecarga por cambios de contexto. |
| **Por prioridades** | Generalmente expropiativa | Ejecuta siempre la tarea lista de mayor prioridad. | Indispensable en sistemas de tiempo real; puede causar **inanición** (*starvation*) en tareas de baja prioridad si nunca les toca turno. |

## Métricas clave de evaluación
Para comparar qué tan bien funciona una política de planificación se emplean principalmente dos métricas [3]:
* **Tiempo de retorno (*Turnaround time*):** Mide cuánto tarda en completarse un trabajo desde que entra al sistema.
  * `T_turnaround = T_finalización - T_llegada`
* **Tiempo de respuesta (*Response time*):** Mide qué tan rápido empieza a atenderse un trabajo por primera vez (crucial en sistemas interactivos y embebidos).
  * `T_response = T_primera_ejecución - T_llegada`
* **Compromiso (*Trade-off*):** Políticas orientadas a finalizar lotes rápido (como SJF y STCF) optimizan el *turnaround time*; políticas orientadas a la fluidez y reactividad (como *Round Robin*) optimizan el *response time* [3].

## Mini guía para el control de aprendizaje
* **¿Qué comparte un hilo con otros hilos del mismo proceso y qué conserva propio?** Comparte código, datos globales y *heap*; conserva su pila (*stack*) y registros.
* **¿Por qué elegir *Round Robin* en lugar de FIFO?** Para reducir el tiempo de respuesta y evitar que una tarea larga bloquee a las cortas (*efecto convoy*).
* **¿Qué causa una condición de carrera?** Acceder sin sincronización a datos compartidos cuando ocurre un cambio de contexto en medio de una operación.

## Referencias

[1] R. H. Arpaci-Dusseau y A. C. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, v. 1.10, nov. 2023. [En línea]. Disponible en: https://pages.cs.wisc.edu/~remzi/OSTEP/. [Accedido: 19 dic. 2026].

[2] R. H. Arpaci-Dusseau y A. C. Arpaci-Dusseau, "Concurrency: An Introduction," en *Operating Systems: Three Easy Pieces*, cap. 26, v. 1.10, nov. 2023. [En línea]. Disponible en: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf. [Accedido: 19 dic. 2026].

[3] R. H. Arpaci-Dusseau y A. C. Arpaci-Dusseau, "Scheduling: Introduction," en *Operating Systems: Three Easy Pieces*, cap. 7, v. 1.10, nov. 2023. [En línea]. Disponible en: https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf. [Accedido: 19 dic. 2026].