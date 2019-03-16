Universidad Nacional de Colombia 
Facultad de Ingeniería - Electrónica Digital ll
# Game Boy

Duvan Andres Agudelo Amado
Ricardo Andres Melo Lopez
Duban Fernando Rosero Meza

El proyecto se enfoca en crear una versión parecida al Game Boy en su versión original,el game boy es una consola de juegos creada por nintendo en el año de 1988, es una de las consolas más vendidas del mundo, este dispositivo utiliza un procesador Sharp LR35902 de 8 bits a 4.194304 MHz, una memoria RAM de 8 kB y una pantalla de 146px X 144px la cual es puede mostrar 4 tonos de gris, también cuenta con un sonido de 4 canales con 2 generadores de ondas de pulso.


**Planteamiento**

Para cumplir con el objetivo de recrear una versión similar al Game boy como se mencionó anteriormente, se planteó un System On Chip (SoC) como el que se muestra en la figura [2] en el cual observa que está compuesto por un procesador LM32, un bus de datos de tipo Wishbone y periféricos de entrada y salida de datos (GPO, GPI, SPI ,sdcard, timer).
A Continuación se analizará las distintas partes del Soc para entender mejor su funcionamiento y su unión.

**Periféricos**

Los periféricos que componen el game Boy son:

* SPI-GPO (Pantalla LCD - TFT)
* SD Card
* GPI (Botones)
* UART
* TIMER

