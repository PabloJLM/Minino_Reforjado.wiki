# Tutorial: Demo de cifrado y descifrado AES en ESP32 

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

## Qué necesitas
- Una ESP32 con unidad criptografica de hardware
- Cable USB al Minino Reforjado o su conexion remota
- Un monitor serial: el de Arduino IDE, PuTTY, o `screen`/`minicom` en Linux.
## Velocidad

El Minino Reforjado funciona a **115200 baudios**, 8N1 (8 bits, sin paridad, 1 bit de parada). 

*Esta velocidad aplica a todas las terminales por cable del dispositivo*

## Usando el puerto serial 
1. Conecta el cable USB.
2. Utiliza el puerto serial que prefieras (en este ejemplo se usara *PUTTY* )
3. Configura el puerto serial como se menciona anteriormente, tomando en cuenta la velocidad y el puerto seleccionado
![Configuracion de sesion Serial en PuTTY](imgs/configputty1.png)
![Configuracion de sesion Serial en PuTTY](imgs/configputty2.png)

4. Open.
![Conexion a Putty](imgs/aes1.png)

5. Escribe `help` para ver todos los comandos disponibles.
![Comandos](imgs/aes2.png)

6. Escribe el comando que desees usar

## Comandos disponibles

| Comando | Qué hace |
|---|---|
| `aes help` | esta ayuda |
| `aes msg <texto>` | mensaje a cifrar (hasta 16 caracteres) |
| `aes key 0\|1\|<hex>` | clave: preset 0/1, o 32 hex (16 bytes) |
| `aes show` | mensaje y clave actuales |
| `aes run` | cifra y descifra el mensaje actual (resumen) |
| `aes steps` | cifrado ronda por ronda: SubBytes/ShiftRows/MixColumns/AddRoundKey |
| `aes keysteps` | expansión de la clave (key schedule) paso a paso |
| `aes attempts` | intentos con claves casi correctas (se ve el texto que dan, todo mal) |
| `aes avalanche` | mismo mensaje, 1 bit distinto -> cifrado totalmente distinto |
| `clear` | limpiar pantalla |



## Demo de cifrado paso a paso 
Para esta demostracion vamos a cifrar el mensaje `Hola mundo!` y veremos como es que paso a paso se va cifrando segun el cifrado [AES](https://www.geeksforgeeks.org/computer-networks/advanced-encryption-standard-aes/) 

Primero debemos definir el mensaje que queremos cifrar, luego podemos ver tanto el mensaje como la clave que cifro 
![Comandos](imgs/aes3.png)

Luego corremos el comando `aes steps`, este comando enseña como es el cifrado paso a paso mostrando las operaciones matriciales necesarias 
![pasos cifrado aes](imgs/aes4.png)
![pasos cifrado aes](imgs/aes5.png)
![pasos cifrado aes](imgs/aes6.png)
![pasos cifrado aes](imgs/aes7.png)
![pasos cifrado aes](imgs/aes8.png)
![pasos cifrado aes](imgs/aes9.png)
![pasos cifrado aes](imgs/aes10.png)
![pasos cifrado aes](imgs/aes11.png)
![pasos cifrado aes](imgs/aes12.png)
![pasos cifrado aes](imgs/aes13.png)
![pasos cifrado aes](imgs/aes14.png)
![pasos cifrado aes](imgs/aes15.png)

## Demo de verificacion de claves

Usaremos el comando `aes attempts` para ilustrar como el tener una clave incorrecta por mas minimo que sea la diferencia no podra descifrar el mensaje.

Para este ejemplo se haran varios intentos con claves que son similares y solo cambian en algunos bits
![aes attempts](imgs/aes16.png)
![aes attempts](imgs/aes17.png)


## Demo de cifrado y descifrado
Ya que conocemos la clave y el mensaje cifrado podemos hacer el proceso inverso y volver al mensaje original `Hola mundo!`

Para esto utilizamos el comando `aes run`

![aes run](imgs/aes18.png)







