Scientia et Technica Año XVI,, Mes 05  de Año 25. Universidad Tecnológica de Pereira

1

Práctica 4- Osciloscopio (ADC) y Generador (DAC)
Lab 4 – Oscilloscope (ADC) and Signal Generator (DAC)

Miguel Angel Luna
miguel.luna@utp.edu.co

y

generación

Resumen—  En  esta  práctica  se  implementó  un  sistema  de
el
visualización
microcontrolador ESP32 y una pantalla OLED. Se desarrolló un
osciloscopio  básico  para  visualizar  señales  analógicas,  y  un
generador  de  funciones  capaz  de  emitir  señales  cuadradas,
senoidales  y  de  diente  de  sierra,  con  controles  de  frecuencia  y
amplitud mediante potenciómetros.

utilizando

señales

de

Palabras  clave—  ESP32,  OLED,  osciloscopio,  generador  de
funciones, señales analógicas.

Abstract—  In this practice, a signal visualization and generation
system were implemented using the ESP32 microcontroller and an
OLED  display.  A  basic  oscilloscope  was  developed  to  visualize
analog  signals,  along  with  a  function  generator  capable  of
producing square, sine, and sawtooth waves, with frequency and
amplitude controls using potentiometers.

Keywords—  ESP32,  OLED,  oscilloscope,  function  generator,
analog signals.

I.  INTRODUCCIÓN

La  visualización  de  señales  analógicas  y  la  generación  de
formas de onda son elementos fundamentales en el análisis y
desarrollo de sistemas electrónicos. En esta práctica se simuló
el funcionamiento de un osciloscopio y un generador de señales
básico, empleando una pantalla OLED para la representación
visual de las formas de onda. La adquisición de datos se realizó
mediante el convertidor analógico-digital (ADC), mientras que
la  generación de  señales  se  efectuó  utilizando  un  convertidor
digital-analógico (DAC), permitiendo experimentar conceptos
clave como la frecuencia, la amplitud y la resolución.

II. OBJETIVOS

Que el estudiante:

-

Implementar  un  sistema  con  ESP32  que  permita
forma  de
visualizar  una  señal  analógica  en
osciloscopio básico en una pantalla OLED SSD1306.
-  Construir  un  generador de  señales  (cuadrada,  seno  y
diente  de  sierra)  controlado por  potenciómetros  para
ajustar frecuencia y amplitud.

-  Analizar

las

limitaciones  de

adquisición  y

visualización en sistemas embebidos simples.

II.  MARCO TEÓRICO

En esta sección se explican los principios fundamentales detrás
del funcionamiento del osciloscopio y el generador de señales,
así  como
los  componentes  clave  utilizados  para  su
implementación:  el  convertidor  analógico-digital  (ADC),  el
convertidor digital-analógico (DAC) y la pantalla OLED. Estos
elementos  permiten  adquirir,  procesar  y  visualizar  señales  en
tiempo real dentro de un sistema embebido.

-  Osciloscopio y Conversión ADC

Un  osciloscopio  permite  observar  cómo  varía  una  señal
analógica en el tiempo. En esta práctica, su funcionamiento fue
simulado  mediante  la  lectura  periódica  de  valores  analógicos
con un convertidor analógico-digital (ADC) de 12 bits, lo que
proporciona  una  resolución  de  hasta  4096  niveles.  El  ADC
convierte  voltajes  continuos  en  datos  digitales  interpretables
por el microcontrolador.

Ilustración 1. -  Osciloscopio y Conversión ADC .[1] ,

-  Generador de Señales y Conversión DAC:

Un  generador  de  señales  produce  formas  de  onda  como  la
senoidal, cuadrada o diente de sierra. Se implementó usando un
convertidor digital-analógico (DAC), el cual genera una salida
de  voltaje  a  partir  de  valores  digitales.  Ajustando  el  tiempo
entre puntos generados se define la frecuencia, y modificando
el rango de los valores se ajusta la amplitud. Ambos parámetros
fueron manipulados con potenciómetros.

2

Scientia et Technica Año XVI, No xx, Mes XX  de Año XX. Universidad Tecnológica de Pereira

III.  METODOLOGÍA

Para  la  práctica  del  osciloscopio  y  generador  de  señales  con
pantalla OLED se nos pide:

Implementar un sistema que permita visualizar en tiempo real
una  señal  analógica  conectada  al  pin  ADC  del  ESP32,
graficándola  como  un  osciloscopio  básico  en  una  pantalla
OLED  SSD1306.  Asimismo,  se  construyó  un  generador  de
señales  controlado  mediante  potenciómetros  que  permiten
ajustar la frecuencia (~1 Hz a 100 Hz) y la amplitud (0–3.3 V)
de tres tipos de formas de onda: cuadrada, senoidal y diente de
sierra. El tipo de onda se selecciona a través de un botón físico.
Todo el sistema debe utilizar exclusivamente la pantalla OLED
para mostrar datos y gráficos.

Ilustración 2. Generador de señales.[2]

-  Montaje del circuito Osciloscopio con MicroPython:

-

Pantalla OLED

La pantalla OLED SSD1306 de 128x64 píxeles se utilizó para
mostrar  tanto  las  señales  adquiridas  como  las  generadas.
Aunque tiene buena legibilidad y bajo consumo, su capacidad
de  actualización  limitada  representa  un  reto  para  visualizar
señales rápidas.

Ilustración 3. Pantalla OLED[3]

Ilustración 4. -  Montaje del Osciloscopio en Wokwi

-  Montaje del circuito Osciloscopio con Arduino

Modo de Operación.

El  sistema  opera  en  dos  modos  principales:  adquisición  y
generación.  En  el  modo  osciloscopio,  el  ADC  toma  muestras
periódicas  de  una  señal  analógica  y  las  envía  a  la  pantalla
OLED  para  su  representación  en  tiempo  real.  En  el  modo
generador,  el  DAC  emite  señales  de  diferentes  formas
controladas  por  el  usuario  mediante  potenciómetros,  cuyos
valores son leídos también por el ADC para ajustar frecuencia
y amplitud. Toda la visualización se realiza en la OLED, lo que
permite  observar  tanto  las  señales  generadas  como  las
adquiridas.

Ilustración 5. Montaje del Osciloscopio en Wokwi

Scientia et Technica Año XVI,, Mes 05  de Año 25. Universidad Tecnológica de Pereira

3

-  Código implementado Osciloscopio:

-  Montaje del circuito físico:

Se  puede  encontrar  en  la  simulación  de  wokwi,  para
MicroPython:

https://wokwi.com/projects/427165464079172609

Para Arduino:

https://wokwi.com/projects/448599433019330561

-  Montaje del circuito DAC con MicroPython:

El circuito fue construido en protoboard conectando el ESP32,
los  potenciómetros,  un  botón  para  selección  de  onda  y  la
pantalla  OLED.  Se  cargó  el  programa  utilizando  VS  Code.
También se puede cargar usando Thonny.

Ilustración 6. -  Montaje del circuito en Wokwi

-  Montaje del circuito DAC con Arduino

Ilustración 8. Montaje físico

IV.  PREGUNTAS

1.  ¿Cuál  es  el  rango  útil  de  frecuencia  del  DAC  del

ESP32?

El rango útil del DAC del ESP32 es aproximadamente de DC
hasta 1-2 kHz para señales con buena calidad. Aunque puede
la  calidad  se  degrada
generar
significativamente.  Para
como
prácticas
generadores de funciones básicos, se recomienda trabajar entre
1 Hz y 100 Hz para obtener formas de onda aceptables.

frecuencias  más  altas,

aplicaciones

2.  ¿Qué  limitaciones  tiene  el  DAC  frente  a  una  señal

perfecta?

Las principales limitaciones son:

•  Resolución limitada: Solo 8 bits (256 niveles), lo que

genera cuantización visible en la señal

•  Escalones  discretos:  La  señal  no  es  continua  sino

escalonada

•  Velocidad  de  actualización  limitada:  Restringe  la

frecuencia máxima útil

•  Ruido y distorsión: Especialmente a frecuencias altas
•  Rango de voltaje fijo: 0-3.3V, sin valores negativos

3.  ¿Como  afecta  el  número  de  muestras  por  ciclo  a  la

Ilustración 7. Montaje del circuito en Wokwi

calidad de la señal?

-  Código implementado DAC:

Se puede encontrar en la simulación de wokwi, para Python:

https://wokwi.com/projects/427807702048624641

Para Arduino:

https://wokwi.com/projects/448598620626542593

A mayor número de muestras por ciclo, mejor es la calidad
de la señal, ya que:

•  La forma de onda se aproxima más fielmente a la señal

ideal

•  Se reducen los escalones visibles (mejor suavidad)
•  Disminuye la distorsión armónica

Con pocas muestras por ciclo (menos de 10-20), la señal se ve
muy  distorsionada  y  escalonada.  Para  señales  senoidales
aceptables se necesitan al menos 20-50 muestras por ciclo.

4

Scientia et Technica Año XVI, No xx, Mes XX  de Año XX. Universidad Tecnológica de Pereira

V.  CONCLUSIÓN

•  La práctica demostró que es posible construir un sistema
osciloscopio  básico  y  un  generador  de  funciones  con
ESP32 y pantalla OLED.

•  Las  señales  se  representaron  adecuadamente  a  bajas
frecuencias,  pero  a  frecuencias  altas  se  presentaron
errores visuales.

•  Las pantallas OLED permiten un nivel de visualización
educativos,  pero  no

adecuado  para  propósitos
reemplazan un osciloscopio de laboratorio.

•  La  implementación  del  control  de  señales  mediante
potenciómetros  fue  efectiva  y  demostró  la  aplicación
práctica de la lectura ADC.

V. REFERENCIAS

[1] «Documentación oficial del ESP32», Espressif Systems.
Accedido: 8 de mayo de 2025. [En línea]. Disponible en:
https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-
reference/peripherals/adc.html
[2] «SSD1306 OLED Display Driver», Adafruit Learning
System. Accedido: 8 de mayo de 2025. [En línea]. Disponible
en: https://learn.adafruit.com/monochrome-oled-breakouts
[3] «ESP32 DAC: How to Use the DAC Channels», Random
Nerd Tutorials. Accedido: 8 de mayo de 2025. [En línea].
Disponible en: https://randomnerdtutorials.com/esp32-dac-
arduino-ide/
[4] «MicroPython: Interfacing OLED Display with ESP32»,
Microcontrollers Lab. Accedido: 8 de mayo de 2025. [En
línea]. Disponible en:
https://microcontrollerslab.com/micropython-oled-esp32-
ssd1306/
[5] «Wokwi Simulator for Embedded Projects», Wokwi.com.
Accedido: 8 de mayo de 2025. [En línea]. Disponible en:
https://wokwi.com/
[6] «ESP32 DAC Signal Generator Example», Arduino
Forum. Accedido: 8 de mayo de 2025. [En línea]. Disponible
en: https://forum.arduino.cc/t/esp32-dac-signal-
generator/621176

