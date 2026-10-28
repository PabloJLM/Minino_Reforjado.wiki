# Tutorial: Conexión serial

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

Cómo conectarte al Minino Reforjado por cable USB para ver sus mensajes y usar las terminales que van por Serial (PC-Mode, Terminal Avanzada, Ayuda).

## Qué necesitas

- Cable USB al Minino Reforjado
- Un monitor serial: el de Arduino IDE, PuTTY, o `screen`/`minicom` en Linux.

## Velocidad

El Minino Reforjado funciona a **115200 baudios**, 8N1 (8 bits, sin paridad, 1 bit de parada). 

*Esta velocidad aplica a todas las terminales por cable del dispositivo (PC-Mode, Terminal Avanzada)*

## Arduino IDE

1. Conecta el cable USB.
2. Herramientas -> Puerto -> selecciona el puerto del Minino Reforjado (aparece como algo tipo `/dev/ttyUSB0`, `/dev/ttyACM0` en Linux, o `COMx` en Windows).
3. Herramientas -> Monitor Serie.
4. Abajo a la derecha del monitor, pon la velocidad en **115200 baud**.

![Seleccion de puerto y baudios en Arduino IDE](imgs/arduino.png)

## PuTTY (Windows o Linux)

1. Abre PuTTY.
2. Tipo de conexión: **Serial**.
3. Serial line: el puerto (ej. `COM5` en Windows, `/dev/ttyUSB0` en Linux).
4. Speed: **115200**.
![Configuracion de sesion Serial en PuTTY](imgs/configputty1.png)
![Configuracion de sesion Serial en PuTTY](imgs/configputty2.png)
5. Open.
![Conexion a Putty](imgs/putty.png)



## Linux (terminal, sin PuTTY)

Con `screen` y el puerto en el que se encuentre conectada:

```
screen /dev/ttyACM0 115200
```
![Config de screen 1](imgs/screen1.png)

![Config de screen 2](imgs/screen2.png)

## Qué vas a ver

Al abrir el monitor vas a ver los mensajes de bienvenida e instrucciones que el Minino Reforjado imprime

*Escribe `help` para ver los comandos disponibles de esa pantalla.*
![help](imgs/screen3.png)

Para mas informacion de los comandos disponibles visita la pagina de [PC-Mode](PC-Mode)

>Como podemos ver, todas las formas llevan al **mismo resultado**, poder interactuar con el Minino Reforjado por medio del puerto serial y su terminal.