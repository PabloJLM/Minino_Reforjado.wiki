# Tutorial: Conexión serial

Cómo conectarte a la camioneta por cable USB para ver sus mensajes y usar las terminales que van por Serial (PC-Mode, Terminal Avanzada, Ayuda).

## Qué necesitas

- Cable USB a la camioneta
- Un monitor serial: el de Arduino IDE, PuTTY, o `screen`/`minicom` en Linux.

## Velocidad

La camioneta habla a **115200 baudios**, 8N1 (8 bits, sin paridad, 1 bit de parada). 

*Esta velocidad aplica a todas las terminales por cable del dispositivo (PC-Mode, Terminal Avanzada)*

## Arduino IDE

1. Conecta el cable USB.
2. Herramientas -> Puerto -> selecciona el puerto de la camioneta (aparece como algo tipo `/dev/ttyUSB0`, `/dev/ttyACM0` en Linux, o `COMx` en Windows).
3. Herramientas -> Monitor Serie.
4. Abajo a la derecha del monitor, pon la velocidad en **115200 baud**.

![Seleccion de puerto y baudios en Arduino IDE](imgs/arduino-monitor-serial.png)

## PuTTY (Windows o Linux)

1. Abre PuTTY.
2. Tipo de conexión: **Serial**.
3. Serial line: el puerto (ej. `COM5` en Windows, `/dev/ttyUSB0` en Linux).
4. Speed: **115200**.
5. Open.

![Configuracion de sesion Serial en PuTTY](imgs/putty-serial-config.png)

## Linux (terminal, sin PuTTY)

Con `screen`:

```
screen /dev/ttyUSB0 115200
```

Para salir de `screen`: `Ctrl+A` seguido de `K`, y confirmar con `y`.

## Qué vas a ver

Al abrir el monitor vas a ver los mensajes que la camioneta imprime (banners, `help`, respuestas de comandos)

*Escribe `help` para ver los comandos disponibles de esa pantalla.*
