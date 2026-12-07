### Clase 10: Interfaces en ESP32
**Fecha:** Martes, 2 de diciembre de 2026
# Interfaces Seriales en ESP32 (UART, I2C y SPI)

## 1. UART (Universal Asynchronous Receiver-Transmitter)
* **Tipo:** Comunicación **asíncrona** (sin reloj), **punto a punto** (2 equipos) y **Full-duplex**.
* **Sincronización:** Ambos equipos deben usar el mismo **Baud Rate** (ej. `9600` o `115200` bit/s).
* **Trama:** `Bit Start` $\rightarrow$ `8 bits de datos (LSB primero)` $\rightarrow$ `Paridad (opcional)` $\rightarrow$ `Bit Stop`.
* **Conexión:** Cables cruzados (**TX $\leftrightarrow$ RX**) + **GND** común obligatorio.
* **Pines ESP32 (reasignables por GPIO Matrix):**
  * **UART0 (GPIO 1/3):** Monitor Serie (reservado).
  * **UART1 (GPIO 9/10):** Choca con Flash (reasignar).
  * **UART2 (GPIO 16/17):** Libre para periféricos.
* **Uso:** Depuración, módulos GPS y comunicación entre 2 microcontroladores.

---

## 2. I2C (Inter-Integrated Circuit)
* **Tipo:** Bus **síncrono**, **Half-duplex** y **compartido** (múltiples equipos en los mismos 2 cables).
* **Líneas:**
  * **SDA:** Datos y direcciones (bidireccional).
  * **SCL:** Reloj generado por el controlador.
  * **GND:** Tierra común.
* **Arquitectura:** Un **Controller** (ESP32) dirige a varios **Targets** (sensores, OLED, RTC), cada uno con una **dirección única de 7 bits** (`0x00` a `0x7F`). Confirman recepción con **ACK**.
* **Hardware clave:** Bus **Open-Drain**; requiere **resistencias pull-up** (a 3.3 V) para mantener las líneas en estado ALTO en reposo.
* **Pines por defecto ESP32:** `SDA = GPIO 21`, `SCL = GPIO 22` (reasignables).
* **Pros y contras:** Ahorra muchos pines, pero es más lento (100–400 kHz) y sensible a cables largos.

---

## 3. SPI (Serial Peripheral Interface)
* **Tipo:** Bus **síncrono**, **Full-duplex** y de **alta velocidad** (1 MHz a 20+ MHz).
* **Líneas (3 compartidas + 1 individual por dispositivo):**
  * **SCLK:** Reloj del controlador.
  * **MOSI:** Datos del controlador al periférico.
  * **MISO:** Datos del periférico al controlador.
  * **CS / SS:** Selección de periférico (se activa en bajo: `CS = 0`).
* **Pines por defecto ESP32:**
  * **VSPI:** SCLK `18`, MISO `19`, MOSI `23`, CS `5`.
  * **HSPI:** SCLK `14`, MISO `12`, MOSI `13`, CS `15`.
* **Uso:** Tarjetas microSD, pantallas TFT, lectores RFID y sensores rápidos (IMU).

---

## Resumen Comparativo

| Característica | UART | I2C | SPI |
| :--- | :--- | :--- | :--- |
| **Cables (+ GND)** | 2 (TX, RX) | 2 (SDA, SCL) | 3 + 1 CS por módulo |
| **Reloj** | No (Asíncrono) | Sí (SCL) | Sí (SCLK) |
| **Velocidad** | Baja/Media (`115200` bps) | Media (`100–400` kHz) | Alta (`1–20` MHz) |
| **Dispositivos** | Solo 2 (Punto a punto) | Varios (por dirección) | Varios (por pin CS) |
| **Ideal para...** | Depurar, GPS | Varios sensores, OLED | Pantallas TFT, microSD |