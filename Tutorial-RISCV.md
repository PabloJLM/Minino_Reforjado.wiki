# Tutorial: Demo de ALU en RISC V

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

Como utilizar y como funciona la demostracion de como correr programas en ensamblador [RISC V](https://riscv.org/) desde la ESP32 (valido unicamente para ESP32 que esten hechas en arquitectura RISC V como la C6, C5, C3, H2, P4, S31)

Existen 2 formas para poder ejecutar el Demo de RISC V:
1. Desde las apps del Minino Reforjado
2. Desde la terminal serial

## Usando la aplicacion en pantalla 
### Qué necesitas
Solamente necesitas el Minino Reforjado, ya que corre RISC V nativamente 

### Pasos
1. Desde apps seleccionamos `ALU RISC V`
    ![Apps ALU](imgs/alu3.jpeg)
    Una vez dentro configuramos los parametros para hacer una operacion
     ![Menu alu](imgs/alu4.jpeg)
2. Configuramos el primer operando (A)
    ![OP A](imgs/alu5.jpeg)
3. Configuramos el segundo operando (B)
    ![OP B](imgs/alu6.jpeg)

4. Presionamos listo y vemos el resultado 
    ![OP B](imgs/alu7.jpeg)


## Usando el puerto serial 

### Qué necesitas

- Cable USB al Minino Reforjado o su conexion remota
- Un monitor serial: el de Arduino IDE, PuTTY, o `screen`/`minicom` en Linux.
### Velocidad

El Minino Reforjado funciona a **115200 baudios**, 8N1 (8 bits, sin paridad, 1 bit de parada). 

*Esta velocidad aplica a todas las terminales por cable del dispositivo*

### Pasos
1. Conecta el cable USB.
2. Utiliza el puerto serial que prefieras (en este ejemplo se usara *PUTTY* )
3. Configura el puerto serial como se menciona anteriormente, tomando en cuenta la velocidad y el puerto seleccionado
![Configuracion de sesion Serial en PuTTY](imgs/configputty1.png)
![Configuracion de sesion Serial en PuTTY](imgs/configputty2.png)

4. Una vez abierto el puerto serial, en el Minino Reforjado vamos a la seccion de **ajustes** y seleccionamos la **Terminal avanzada** ya que ahi se encuentra la funcionalidad de ALU por medio del puerto serial 
![Terminal de alu](imgs/alu1.png)

    En este caso por la complejidad de utilizar una ALU y los parametros que tiene, el demo de ALU tiene su propia seccion de ayuda que se invoca con el siguiente comando:

    ```
    alu help
    ```

    De ahi tenemos disponibles varios comandos para poder utilizar la ALU de 8 bits programada en RISC V 
    | Comando | Qué hace |
    |---|---|
    | `alu help` | esta ayuda |
    | `alu a <0-255> ` |fija el operando A|
    | `alu b <0-255> ` |fija el operando B |
    | `alu op <operacion> ` |add, sub, and, or, xor, sll, srl, sltu|
    | `alu run ` |ejecuta la operacion actual |
    | `alu all` |corre las 8 operaciones con A y B actuales |
    | `alu show ` |muestra A, B, OP y el ultimo resultado |


5. Para este ejemplo ejecutaremos el comando `alu all` ya que este incluye a todas las operaciones disponibles, utilizaremos valores al azar para los operandos A y B 

    En este caso usaremos `A = 57` y `B = 101`
    ![Terminal de alu](imgs/alu2.png)

    Como podemos ver los resultados y respectivas flags vemos que la ALU funciona 

Tambien existe una [GUI de Python](Tutorial-GUI-ALU) para manejar la ALU sin escribir los comandos a mano.
