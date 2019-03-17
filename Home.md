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
* GPI (Botones)http://www.carloshttp://www.carlospes.com/curso_de_lenguaje_c/01_08_03_la_funcion_strcat.phppes.com/curso_de_lenguaje_c/01_08_03_la_funcion_strcat.php
* UART
* TIMER





![Perifericos](https://user-images.githubusercontent.com/23409417/54483783-b048db80-4827-11e9-94aa-87511892c0f0.png)




**SPI-GPO (Pantalla LCD - TFT)**

La pantalla es de tipo TFT- LCD (Thin Film Transistor-Liquid Crystal Display, Pantalla de cristal líquido de transistores de película fina)  tiene una resolución de 176px X 220px  y 6.7cm x 4.3cm de largo y de ancho respectivamente, se controla mediante el controlador ILI9225 el cual tiene una memoria gráfica RAM (GRAM) Interna de 87,120 bytes, y puede controlarse por varias interfaces, entre ellas SPI.

La pantalla se conecta mediante interfaz tipo SPI (Serial Peripheral Interface) y GPO (general purpose Output) las cuales están implementadas en Hardware, pero el control de los tiles y lo que se mostrará en pantalla se maneja mediante software, a continuación se muestra de el mapa de memoria de la pantalla.
