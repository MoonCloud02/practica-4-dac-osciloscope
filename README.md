# Practica 4 — DAC / Osciloscopio (ESP32)

Resumen
-------
Este repositorio contiene el material para la Práctica 4: implementación de un generador de señal y un osciloscopio básico usando un ESP32. Incluye sketches para la plataforma Arduino (ESP32) y scripts en Python para visualización y utilidades.

Video del montaje físico: https://www.youtube.com/watch?v=Tjys7M0jkrA

Estructura del repositorio
--------------------------
- `Osciloscopio_ESP32.ino` — Sketch principal (Arduino) que implementa el comportamiento tipo osciloscopio en el ESP32.
- `Osciloscopio_ESP32.py` — Script Python alternativo. Requiere dependencias de Python.
- `signalGenerator.ino` — Sketch Arduino para generar señales de prueba (seno, triangular, etc.).
- `signalGenerator.py` — Script Python alternativo que puede generar o enviar señales por serial (opcional/PC).
- `ssd1306.py` — Driver / utilitario para pantallas OLED basadas en SSD1306 (I2C).
- `Practica4.pdf` — Enunciado y documentación de la práctica.

Hardware (resumen)
-------------------
Este proyecto está pensado para ejecutarse en un ESP32 con:
- Salida DAC del ESP32 para generar señales analógicas (p. ej. GPIO25 = DAC1, GPIO26 = DAC2).
- Pantalla OLED SSD1306 en I2C para mostrar información (opcional).

Nota importante: He usado valores y pines típicos (I2C: SDA=21, SCL=22; DAC: GPIO25/26).

Cómo usar
---------
1) Subir el sketch al ESP32 (Arduino IDE)
- Abre `Osciloscopio_ESP32.ino` (o `signalGenerator.ino`) en el Arduino IDE.
- Selecciona la placa `ESP32 Dev Module` (u otra según tu placa) y el puerto COM correspondiente.
- Pulsa "Upload" para grabar el binario en el ESP32.

Qué hace cada script / sketch
-----------------------------
- `Osciloscopio_ESP32.ino`: Lee entradas (o genera datos) y muestra/analiza señal en la pantalla OLED y/o por serial para visualización en PC.
- `Osciloscopio_ESP32.py`: Lo mismo del sketch Arduino pero para MicroPython.
- `signalGenerator.ino` / `signalGenerator.py`: Generadores de señal.
- `ssd1306.py`: Driver para OLED (si usas MicroPython/esp32 o para referencia en PC).

Documentación de la práctica
----------------------------
Consulta `Practica4.pdf` para el enunciado de la práctica.
