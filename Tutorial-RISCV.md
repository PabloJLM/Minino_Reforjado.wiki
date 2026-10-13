# Tutorial: Demo de ALU en RISC V
Como utilizar y como funciona la demostracion de como correr programas en ensamblador [RISC V](https://riscv.org/) desde la ESP32 (valido unicamente para ESP32 que esten hechas en arquitectura RISC V como la C6, C5, C3, H2, P4, S31)

## Qué necesitas

- Cable USB a la camioneta o su conexion remota
- Un monitor serial: el de Arduino IDE, PuTTY, o `screen`/`minicom` en Linux.
## Velocidad

La camioneta funciona a **115200 baudios**, 8N1 (8 bits, sin paridad, 1 bit de parada). 

*Esta velocidad aplica a todas las terminales por cable del dispositivo*

## Usando el puerto serial 
1. Conecta el cable USB.
2. Utiliza el puerto serial que prefieras (en este ejemplo se usara *PUTTY* )
3. Configura el puerto serial como se menciona anteriormente, tomando en cuenta la velocidad y el puerto seleccionado
![Configuracion de sesion Serial en PuTTY](imgs/configputty1.png)
![Configuracion de sesion Serial en PuTTY](imgs/configputty2.png)

4. Open.

