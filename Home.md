Universidad Nacional de Colombia 
Facultad de Ingeniería - Electrónica Digital ll - Proyecto Final
# Game Boy

Duvan Andres Agudelo Amado

Ricardo Andrés Melo López

Duban Fernando Rosero Meza

El game boy es una consola de juegos creada por nintendo en el año 1988, es una de las más vendidas del mundo, este dispositivo utiliza un procesador Sharp LR35902 de 8 bits a 4.194304 MHz, una memoria RAM de 8 kB y una pantalla de 146px X 144px la cual es puede mostrar 4 tonos de gris, también cuenta con un sonido de 4 canales con 2 generadores de ondas de pulso.


Objetivos:
 
* Objetivo General:
Implementar una consola portatil de videojuegos similar al Game Boy usando un system on chip, cargado en la FPGA Artix -7, que incluye el procesador LM32 con algunos perifericos y el bus wishbone.

* Objetivos Específicos: 

   1. Implementar estos perifericos funcionales: SPI, GPI, UART, TIMER, SD.

   2. Unir los perifericos en un Soc que cumpla las funciones de un gameboy.
   
   3. Con el soc creado emular el demo de un juego.
 

**Planteamiento**

Para cumplir con el objetivo de recrear una versión similar al Game boy como se mencionó anteriormente, se planteó un System On Chip (SoC) como el que se muestra en la figura [2] en el cual observa que está compuesto por un procesador LM32, un bus de datos de tipo Wishbone y periféricos de entrada y salida de datos (GPO, GPI, SPI ,sdcard, timer).
A Continuación se analizará las distintas partes del Soc para entender mejor su funcionamiento y su unión.

**Periféricos**
![soc](https://user-images.githubusercontent.com/31445996/54498570-0d4f9a80-48d7-11e9-98a6-c87dddbcb15c.png)

Los periféricos que componen el game Boy son:

* SPI-GPO (Pantalla LCD - TFT)
* SD Card
* GPI (Botones)
* UART
* TIMER

![Perifericos](https://user-images.githubusercontent.com/23409417/54483783-b048db80-4827-11e9-94aa-87511892c0f0.png)



## SPI-GPO (Pantalla LCD - TFT)

La pantalla es de tipo TFT- LCD (Thin Film Transistor-Liquid Crystal Display, Pantalla de cristal líquido de transistores de película fina)  tiene una resolución de 176px X 220px  y 6.7cm x 4.3cm de largo y de ancho respectivamente, se controla mediante el controlador ILI9225 el cual tiene una memoria gráfica RAM (GRAM) Interna de 87,120 bytes, y puede controlarse por varias interfaces, entre ellas SPI.

La pantalla se conecta mediante interfaz tipo SPI (Serial Peripheral Interface) y GPO (general purpose Output) las cuales están implementadas en Hardware, pero el control de los tiles y lo que se mostrará en pantalla se maneja mediante software, a continuación se muestra de el mapa de memoria de la pantalla.

![LCD](https://user-images.githubusercontent.com/31445996/54537988-711ea580-4961-11e9-82da-1ff71beaf061.png)

En la implementación en Hardware encontramos las siguientes señales de salida.

* mosi: 
Esta señal  envía toda la información necesaria mediante SPI a la pantalla, envía información de dirección y de escritura, se configura mediante las funciones de litex spi_config y spi_xfer como se muestra en la siguiente figura.

```
void spiInit(void){
	//Configuración SPI
	unsigned config = 0*OFFLINE;
        config |= 0*CS_POLARITY | 0*CLK_POLARITY | 0*CLK_PHASE;
        config |= 0*LSB_FIRST | 0*HALF_DUPLEX;
        config |= 16*DIV_READ | 16*DIV_WRITE;
	pantalla_spi_xfer_write( 0b1 | 16*WRITE_LENGTH);	
        pantalla_spi_config_write(config);
	printf("Configuración de SPI finalizada: %x\n", config );
}
```

* clk: 
La frecuencia del Reloj se definió con la configuración de la lcd_config como se explicó a en la anterior sección, hay que tener en cuenta que la frecuencia de la pantalla cumple con los requisitos que necesitamos para escribir.

* cs_n:
El pin de salida cs_n nos permite seleccionar el periférico el cual usaremos, el periférico SPI lo tiene por defecto por lo tanto cada vez que se escribe se activa automáticamente. El parámetro CS_POLARITY en 0 de la dirección de memoria 
config determina que para seleccionar un periférico la señal se pone en LOW o 0.


* rs:
Los siguientes pines se implementaron mediante GPO ya que el spi no viene por defecto con estos pines, en especial rs tiene una función importante, siempre que se quiere escribir un dato en la pantalla se debe enviar un 1 y un 0 cuando se desea escribir un comando.


* rst:
Al igual que rs, rst se implementó mediante GPO, y la función principal del rst es proveer un reset al periférico en uso. Durante el funcionamiento de la pantalla es rst debe estar en 1 y para reiniciar se debe poner en 0 a través de software.

* LED:
La función que cumple el Pin LED es de aumentar el brillo de la pantalla cuando este se encuentra en 1, se controla por GPO.

 **Inicialización Pantalla**

Al igual que muchos otros periféricos y dispositivos, la pantalla es necesario inicializarla, proporcionarle la información correcta para la secuencia de arranque,  esto se realiza por software definiendo una función void llamada lcd_init en el el script spiLCD.c que es llamada en el main.c, después de este proceso se procede a escribir.

```
void lcd_init(void){
	spiInit();	
	//Inicialización de la Pantalla
	escribirLCD(0,0x0000);
	escribirLCD(0,POWER_CTRL1);
	escribirLCD(1,0x0000);
	escribirLCD(0,POWER_CTRL2);
	escribirLCD(1,0x0000);
	escribirLCD(0,POWER_CTRL3);
	escribirLCD(1,0x0000);
	escribirLCD(0,POWER_CTRL4);
	escribirLCD(1,0x0000);
	escribirLCD(0,POWER_CTRL5);
	escribirLCD(1,0x0000);

	delay(0.4);

	//Power-on sequence
	escribirLCD(0,POWER_CTRL2);
escribirLCD(1,0x0018);...
```
Después de entender el funcionamiento de la pantalla y de realizar su inicialización el método de prueba fue el correcto encendido y el dibujo de un punto mediante la función dibujar punto `void dibujarPunto(unsigned int x, unsigned int y, uint16_t color)` la cual recibe como parámetros la dirección en x y la dirección en y y un color.

![helloworld](https://user-images.githubusercontent.com/23409417/54532669-5b57b300-4956-11e9-9daa-22f522fb730b.jpeg)

Es importante aclarar, que no todo el juego se encuentra en la Sd card y a que por su compleja escritura es demandaría mucho tiempo hacerlo así, por lo tanto se lee desde la Sdcard y desde la memoria del procesador.

## SD Card
Para la comunicación con la tarjeta sd inicialmente se trató de usar el módulo sd que trae incorporado litex llamado litexsdcard, este módulo usa comunicación sd, en la implementación de hardware, lastimosamente este módulo de litex no funcionó, y que presentó un problema con la configuración, y no generaba una señal de clock coherente y viable para una tarjeta SD.
Posteriormente se implementa un módulo sd card mediante SPI y GPO, de igual manera que con la pantalla SPI se configura config y xfer, posteriormente se debe inicializar.
![sd](https://user-images.githubusercontent.com/31445996/54530159-0749d000-4950-11e9-9728-825a8a2e5bdb.png)

El proceso de inicialización de la SDCard debe seguir el diagrama mostrado en la figura
![sd](https://user-images.githubusercontent.com/31445996/54497609-a4fabc00-48ca-11e9-82f6-a6c0e5ce2a30.png)
[1]

En la Sd Card se encuentra partes importantes del juego, en primer lugar se debió escribir en la Sd card, para escribir se utiliza la diferentes funciónes de software llamada, acontinuación podemos observar un fragmento de codigo donde se observa que se escribe en la Sd card el título del juego.
```
void escribirNombre(void){
	uint8_t resp = 0;	
	//CMD24    
	escribirSpi(0x58);
	escribirSpi(0x00);
	escribirSpi(0x00);
	escribirSpi(0x00);
	escribirSpi(0x01);
	escribirSpi(0xFF);

	do{
		escribirSpi(0xFF);
       		escribirSpi(0xFF);
		resp = leerSpi();
printf("Respuesta 1 CMD24: %x \n", resp);

```
Todo este codigo se encuentra en el archivo `spiSD.c` donde también encontramos funciones como leer desde Sd card, en el momento de realizar todo el cógido se debe probar que esté funcionando por esta razón inicialmente se usó el programa en linux llamado `Programa HDX pero de linux e imagen`, al observar y comparar las diferentes resultados se comprueba que lo que está escrito en la Sd es diferente a lo mostrado en el programa, por lo que deja de usar. Es importante resaltar que la Sd card se escribe y se leen a 512KB ya que esta esta velocidad cumple con los requisitos necesarios en nuestro SOC.

## GPI
![buttons](https://user-images.githubusercontent.com/31445996/54530205-29435280-4950-11e9-82e6-b11dfc4a246d.png)

El periférico de entrada general GPI se usa para leer datos enviados desde los 8 pulsadores que tenemos en nuestro Game Boy, para que estos cumplan su función de ejecutar una acción o hacer mover nuestra nave se crean interrupciones para cada pulsador para que el procesador no esté en constante lectura de los periféricos si nó que atienda este periférico cuando sea necesario, en este caso, cuando un botton se hay presionado. En primer lugar debemos crean en hardware la intrrupción, esto lo debemos hacer desde el archivo `base.py` de tal manera que nuestra interrupción se agregue a nuestro mapa de memoria, tal como se observa en la imagen.
![mapa de memoria](https://user-images.githubusercontent.com/31445996/54542173-4b959a00-4969-11e9-9ba7-8fc054e7a72d.png)
Posteriomente configuramos desde Software lo que hará cada boton, como se observa en el codigo siguiente
```
void botton_isr(void){
	// borrador por soft la interrupción del periferico
	unsigned int pednig = buttons_ev_pending_read();
	printf("%X\n", pednig);

	buttons_ev_pending_write (0xff);
  	buttons_ev_enable_write(0xff);
	

	if(pednig  & 1 ){
		if(juegoIniciado>0){
			dibujarTileColor(NEGRO,posNave1,pY-32,34);
			posNave1 = posNave1 - 5;
			dibujarNave1(posNave1,pY,2);
		}
}
```

## Uart
El módulo Uart es es un modulo que permite que el modulo funcional pueda ser conectado a diferentes buses sin tener que re-escribir todo el codigo

## Timer
Este módulo es el encargado de manejar el contador del LM32, con un registro de cuenta hacia atrás y con la capacidad de generar una interrupción cuando este registro llega a 0. La arquitectura del periférico es similar a la de los dos bloques anteriores. Este periférico posee 6 registros que pueden ser modificados: compare0, compare1, counter0, counter1, {trig0,irqen0,ar0,en0} y {trig1,irqen1,ar1,en1}. Como son6 los posibles registros a modificar, la señal de direccionamiento es wb_adr_i[5:3] tanto para lectura como escritura.

## Bibliografía
[1]kingston,inicialización sd card,recuperada de:https:/www.kingston.com/datasheets/SDCIT-specsheet-64gb_latam.pdf.


